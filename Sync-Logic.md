# 同步逻辑

本文面向开发者，描述 LANSyncBox 的同步逻辑实现。同步目录由程序固定为 `~/LANSyncBox/SyncFolder/<房间号>`（Windows 为用户主目录，Linux/macOS 同为 `~/LANSyncBox`），创建或加入房间时自动创建。

仓库同时包含**标准版**与 **Pro** 两个产品，同步逻辑按版本分别实现：

- **标准版 = 中心化**：主机裁定文件，全部同步数据经主机转发；
- **Pro = 分布式去中心化**：端与端直接交换状态与数据，主机不参与同步数据中继。

## 一、标准版：主机裁定

### 同步目录

- 固定路径 `~/LANSyncBox/SyncFolder/<房间号>`，由 `Config.get_room_folder(room_code)` 创建；
- 不支持手动选择目录；设置页仅能查看占用、清空缓存、打开 SyncFolder 根目录。

### 同步流程

1. **认证**：连接端以 `AUTH_REQ` 上报 `sync_version:room_code:password_hash`，主机校验房间号与密码；
2. **上报列表**：连接端经 `FILE_LIST_REQ` / `FILE_LIST_RESP` 上报本地文件列表；
3. **主机比对**：`_compare_file_lists()` 按 `filename / size / mtime` 与主机本地列表比对，判定三类差异：
   - 主机缺失：主机向连接端请求该文件（`FILE_REQUEST_FORWARD`）；
   - 连接端缺失或更旧：主机向连接端下发文件；
   - 连接端更新：主机拉取后以主机版本为权威再下发。
4. **文件裁定**：对同一文件出现 mtime/size 不一致时，**主机版本胜出**；连接端更新的文件由主机拉取吸收后统一分发。
5. **差异分发**：主机与连接端之间的文件传输复用同一套流式协议 `FILE_BEGIN` / `FILE_DATA` / `FILE_END`（分块 64KB）；目录用 `DIR_CREATE`，删除用 `DELETE`。
6. **同步结果**：主机比对完成后回 `SYNC_RESULT`，content `'1'` 表示存在差异（UI 提示"正在补齐差异项"），`'0'` 表示一致（UI 提示"列表一致，无需同步"）。

### 定时与重试

- 定时同步间隔 `SYNC_INTERVAL = 1.0s`（`config.py`）；
- 传输失败重试 `MAX_RETRY_COUNT = 3`，重试间隔 `RETRY_DELAY = 2.0s`；
- 手动同步由 UI 按钮触发，模式切换时主机也会广播 `SYNC_REQUEST` 触发各连接端重新上报。

### 删除传播

- 连接端删除文件 → 发送 `DELETE` 到主机 → 主机广播 `FILE_NOTIFY` 通知其余连接端执行删除；
- 主机删除 → 直接向各连接端下发删除指令。

### 收集模式

- 收集模式属于同步逻辑的一部分：连接端认证成功后发送 `MODE_REQ` 请求当前模式；
- 只读端（`PERM_UPDATE` 为 `ro`）在收集模式下同样不能提交文件，主机拒绝其上传；
- 收集的文件落在主机同步列表下对应连接端 IP 的文件夹（`SyncFolder/<房间号>/<连接端IP>`），不广播给其它端。

### 主机离线

- 数据经主机转发，主机离线期间**同步停止**，房间不可用；
- 连接端进入静默待机，仅提示一次"主机离线，静默待机"，不无限重连刷屏。

### 断点续传

- 标准版同样支持断点续传：传输中断且有真实进度时保留临时文件，恢复后按 `offset` 续传（`fh.seek(offset)`）；
- 数据路径经主机转发。

## 二、Pro：端到端 mesh

### 状态模型

每个文件在每端维护一条状态记录 `FileState`（`sync/vector.py`）：

```text
FileState = {
    name, op_no, state, exists,
    clock, ts, vv,
    bytes_vv, bytes_clock, bytes_ts,
}
```

- `op_no / clock`：端内单调递增的版本号与全局序号；
- `vv`：版本向量（每端一份计数），用于判断"我见过的状态是否已覆盖你"；
- `exists=False`：表达删除，即**删除墓碑**，在端间随状态一起传播，避免已删除文件被旧状态复活；
- `bytes_*`：记录文件字节层面的版本，用于冲突裁决后的拉取判定。

### 四层仲裁

端与端对比同一文件的先后关系时，按固定顺序裁决（`compare_states()`）：

1. **vv**：若一方版本向量覆盖另一方（`vv_covers`），被覆盖方直接认输；
2. **clock**：vv 无法判断时，序号大的胜出；
3. **ts**：序号相同则比较修改时间，mtime 新的胜出；
4. **end_id**：以上均相同则按 `end_id` 字典序兜底，保证收敛确定。

该裁决在 `Distributor._apply()` 应用远端信号、`FileStateStore._enqueue_pull()` 排队拉取时反复使用，全链路同一套规则。

### 状态分发

- 本地文件新增/修改/删除 → `Distributor.emit()` 递增 `op_no / clock`、构造 `vv`，生成 `DISTRIBUTE_SIGNAL`（content 含 `src_id, op_no, op, file, state, clock, ts, vv`）向 mesh 直连对端广播；
- 对端 `_apply()`：先按四层仲裁裁决，胜出则覆盖本地状态并**防回声转发**给其它对端，败则忽略；裁决需要拉取对方文件时上报 `conflict_pull_requested`；
- `emit_pulled()`：自同步拉取完成后记录本地状态，更新 `bytes_vv / bytes_clock / bytes_ts` 并广播回执；
- **计数单调性（26.9C2）**：应用远端版本时 `_clocks` 步进到已应用版本（Lamport 收信步进），且按路径的操作计数与时钟在条目收敛清理（`remove_state`）时保留、不归零。否则删除后同名重建会复用过低版本号，被对端墓碑去重丢弃或反向删除，形成删除-重建震荡。

### 对账

- 端间经 `FILE_STATE_REQ` / `FILE_STATE_RESP` 周期性或按需交换状态清单（`handle_state_resp()`）；
- 对账处理四类结果：冲突覆盖拉取、本地缺失文件拉取、补收删除墓碑、墓碑收敛清理；
- **墓碑收敛清理走在线闸门**：清理不随单条对账即时执行，而是收口到本轮末尾——`_finish_round()` 判定所有直连端均已应答后调用 `_cleanup_converged()`。三条件同时成立才移除删除条目：本轮所有直连端均已应答、无人声明该路径仍存在、本端磁盘已删。缺席端（未直连/未应答）回归前一律保留墓碑，使其陈旧 `add` 继续被删除版本压制，不复活已删内容；
- **补删磁盘残留**：墓碑已记但磁盘删除曾失败（句柄占用等）的路径，由对账线程每拍调用一次 `Distributor.retry_pending_deletes(limit=1)` 重试删除，限速处理防止长阻塞与日志刷屏；
- **启动清扫**：`FileStateStore.__init__` 在创建拉取 worker 池前调用 `sweep_transient_temp()`，删除同步目录内遗留的传输临时文件（`.tcp_<名>.part`），跳过点号开头目录、不碰用户自有的 `.tmp` 等文件；
- 空目录兜底（26.9C2）：`exists` 且为目录的条目不进快照，故它们仅靠 `dir_create` 信号同步，信号丢失即永久分叉。对账时 `FILE_STATE_REQ` 附带本端目录名清单、`FILE_STATE_RESP` 回「对端有而请求方无」的差异集，请求方据此补建并扩散；判定全在请求方本地（已有条目/删除墓碑/祖先已删/同名文件占位 → 跳过），故不会复活已删目录；
- 对账只发生在 mesh 直连端之间，**不依赖主机**。

### 差异拉取与断点续传

- 差异文件经 `SYNC_PULL_REQ` 发起端到端拉取，请求体携带 `offset` 字段；
- 发送端 `_stream_file()` 解析 `offset` 后 `fh.seek(offset)` 从断点续发；
- 接收端 `pull_file()`：临时文件前缀 `.tcp_`、后缀 `.part`，中断且有真实进度时保留临时文件，下次带 `offset` 重连续传，最多 `MAX_RESUME_ATTEMPTS = 3` 次，用尽后 UI 轻提示"未完成，可手动重试"；
- 拉取会话空闲 `PULL_IDLE_TIMEOUT = 30.0s` 后回收；并发拉取受 `PULL_CONCURRENCY` 限制。

### 跨通道互斥

同一端对同一文件只允许一个投递通道：

- 接收端侧：自同步拉取（B 通道，`SYNC_PULL_REQ`）给主机直推投递（A 通道）让位；
- 发送端侧：`_stream_file()` 中自同步会话登记为 `'B'`，使主机直推通道对该文件让位；
- 谁先启动谁独享投递，另一通道让位；重连时优先保 B 续传。由此保证同端同文件不会被双通道重复投递。

### 主机离线

- 连接端进入**静默待机**：每 10 秒回探主机一次，不叠加退避；
- 权限保持主机最后下发的档位（只读不放松）；
- 已连接设备间的**数据面 mesh 直连不受影响**：状态交换、对账、差异拉取继续执行。

### 收集模式

- 收集同样属于同步逻辑：只读端在收集模式下不能提交内容；
- 收集的文件存入主机同步列表对应连接端 IP 的文件夹，不广播。

## 三、两版对照

| 维度 | 标准版 | Pro |
| --- | --- | --- |
| 拓扑 | 星型，主机唯一中心 | 全 mesh，两两直连 |
| 数据路径 | 全部经主机转发 | 端到端直连，主机不中继 |
| 文件裁定 | 主机裁定（主机版本胜出） | 端间四层仲裁（vv→clock→ts→end_id） |
| 删除 | `DELETE` / `FILE_NOTIFY` 主机广播 | 删除墓碑 `exists=False` 端间传播 |
| 断点续传 | 支持，经主机转发 | 支持，端到端直连 |
| 主机离线 | 同步停止，房间不可用 | 静默待机回探，数据面 mesh 不受影响 |
| 收集模式 | 属同步逻辑，存主机 IP 目录 | 同左 |
| 同步版本校验 | `SYNC_LOGIC_VERSION` 一致性校验 | 同左 |

## 四、共同要点

- 同步目录固定，创建/加入房间时自动创建，无需手动选择；
- 收集模式属于同步逻辑，权限档位（rw/ro）对收集同样生效；
- 断点续传两版均支持，仅数据路径不同（标准版经主机，Pro 端到端）；
- 加入房间时仅比对 `SYNC_LOGIC_VERSION`（当前 `26.9C2`），版本不一致拒绝加入，防止不同逻辑版本间状态错乱。

---

# Sync Logic (English)

This page is for developers and describes how LANSyncBox implements syncing. The sync folder is fixed at `~/LANSyncBox/SyncFolder/<room_code>` (Windows and Linux/macOS both use the home directory), created automatically when creating or joining a room.

The repository contains two products — **Standard** and **Pro** — with different sync implementations:

- **Standard = centralized**: the host arbitrates files, and all sync data flows through the host;
- **Pro = distributed decentralized**: ends exchange states and data directly; the host never relays sync data.

The two editions are described separately below; do not apply one edition's behavior to the other.

## 1. Standard: Host Arbitration

### Sync Folder

- Fixed path `~/LANSyncBox/SyncFolder/<room_code>`, created by `Config.get_room_folder(room_code)`;
- Manual selection is not supported; the settings page only shows usage, clears cache, and opens the SyncFolder root.

### Sync Flow

1. **Auth**: the client reports `sync_version:room_code:password_hash` via `AUTH_REQ`; the host validates room and password;
2. **Report**: the client reports its file list via `FILE_LIST_REQ` / `FILE_LIST_RESP`;
3. **Compare**: `_compare_file_lists()` diffs against the host's local list by `filename / size / mtime`, classifying:
   - Host-missing: host requests the file from the client (`FILE_REQUEST_FORWARD`);
   - Client-missing or older: host pushes the file to the client;
   - Client-newer: host pulls it, then treats the host copy as authoritative and re-distributes.
4. **Arbitration**: on an mtime/size mismatch, **the host version wins**; newer client files are absorbed by the host and then distributed uniformly.
5. **Distribution**: host–client transfers reuse the streaming protocol `FILE_BEGIN` / `FILE_DATA` / `FILE_END` (64KB chunks); directories use `DIR_CREATE`, deletion uses `DELETE`.
6. **Result**: after comparing, the host replies `SYNC_RESULT`; content `'1'` means there are differences (UI: "补齐差异项"), `'0'` means consistent (UI: "列表一致，无需同步").

### Interval & Retry

- Scheduled sync interval `SYNC_INTERVAL = 1.0s` (`config.py`);
- Transfer retries `MAX_RETRY_COUNT = 3`, delay `RETRY_DELAY = 2.0s`;
- Manual sync is triggered by the UI button; on mode switch the host also broadcasts `SYNC_REQUEST` to ask every client to re-report.

### Deletion Propagation

- A client deleting a file sends `DELETE` to the host, which broadcasts `FILE_NOTIFY` so the other clients delete it too;
- Host-side deletion is pushed to every client directly.

### Collect Mode

- Collect mode is part of the sync logic: after auth the client sends `MODE_REQ` to request the current mode;
- Read-only ends (`PERM_UPDATE` = `ro`) cannot submit files in collect mode; the host rejects their uploads;
- Collected files land in the host's per-client folder (`SyncFolder/<room_code>/<client-IP>`), not broadcast to other ends.

### Host Offline

- Data flows through the host, so **syncing stops** while the host is offline and the room is unavailable;
- The client enters silent standby, prompting once "host offline, silent standby", without spamming reconnect attempts.

### Resume

- Standard also supports resumable transfer: on an interrupted transfer with real progress, the temp file is kept and resumed with `offset` (`fh.seek(offset)`) later;
- The data path goes through the host.

## 2. Pro: End-to-End Mesh

### State Model

Each file has a state record `FileState` per end (`sync/vector.py`):

```text
FileState = {
    name, op_no, state, exists,
    clock, ts, vv,
    bytes_vv, bytes_clock, bytes_ts,
}
```

- `op_no / clock`: monotonically increasing per-end version number and global sequence;
- `vv`: version vector (one counter per end) used to tell whether a state seen locally already covers yours;
- `exists=False`: expresses deletion — a **tombstone**, propagated with states between ends so deleted files are not resurrected by stale states;
- `bytes_*`: record byte-level versions for pull decisions after arbitration.

### Four-Layer Arbitration

When two ends compare versions of the same file, the decision order is fixed (`compare_states()`):

1. **vv**: if one side's vector covers the other (`vv_covers`), the covered side loses directly;
2. **clock**: if vv is inconclusive, the larger sequence number wins;
3. **ts**: if equal, compare mtime — the newer mtime wins;
4. **end_id**: if still tied, the lexicographic order of `end_id` breaks the tie so convergence is deterministic.

The same rule is applied in `Distributor._apply()` when applying remote signals and in `FileStateStore._enqueue_pull()` when queuing pulls.

### State Distribution

- A local add/modify/delete → `Distributor.emit()` bumps `op_no / clock`, builds `vv`, and broadcasts a `DISTRIBUTE_SIGNAL` (content: `src_id, op_no, op, file, state, clock, ts, vv`) to direct mesh peers;
- On the receiving side, `_apply()` arbitrates first; on a win it overwrites the local state and re-forwards (**anti-echo**) to other peers; on a loss it ignores; if arbitration requires pulling the peer's file it raises `conflict_pull_requested`;
- `emit_pulled()` records the local state after a self-sync pull, updates `bytes_vv / bytes_clock / bytes_ts`, and broadcasts the receipt;
- **Counter monotonicity (26.9C2)**: applying a remote version steps `_clocks` up to the applied version (Lamport receive-step), and the per-path operation counter and clock are retained — not reset — when a converged entry is pruned (`remove_state`). Otherwise a same-name recreate after deletion reuses an overly low version number, is dropped by a peer's tombstone dedup or deleted back, and causes delete–recreate oscillation.

### Reconciliation

- Ends exchange state lists via `FILE_STATE_REQ` / `FILE_STATE_RESP`, periodically or on demand (`handle_state_resp()`);
- Reconciliation handles four outcomes: conflict-overwrite pull, missing-file pull, tombstone backfill, and tombstone convergence pruning;
- **Tombstone convergence pruning goes through an online gate**: pruning is not done per individual reconciliation, but closed at the end of a round — `_finish_round()` calls `_cleanup_converged()` once every direct peer has answered. A delete entry is removed only when three conditions hold together: every direct peer answered this round, nobody claimed the path still exists, and the local disk copy is gone. Until an absent peer (not directly linked / not answering) returns, its tombstone is always kept so that the peer's stale `add` stays suppressed by the delete version and cannot resurrect deleted content;
- **Pending-delete retry**: when a tombstone is recorded but the on-disk delete once failed (handle in use, etc.), the reconcile thread calls `Distributor.retry_pending_deletes(limit=1)` once per tick to retry, rate-limited to avoid long blocking and log spam;
- **Startup sweep**: `FileStateStore.__init__` calls `sweep_transient_temp()` before creating the pull worker pool, deleting leftover transfer temp files (`.tcp_<name>.part`) inside the sync folder, skipping dot-prefixed directories and leaving user files such as `.tmp` untouched;
- Empty-directory fallback (26.9C2): entries that `exists` and are directories are excluded from the snapshot, so they rely solely on `dir_create` signals and diverge permanently once a signal is lost. During reconciliation `FILE_STATE_REQ` carries the local directory-name list and `FILE_STATE_RESP` returns the difference set of directories the peer has but the requester lacks; the requester backfills them and propagates the creation. All decisions are made locally on the requester (existing entry / delete tombstone / deleted ancestor / name taken by a file → skip), so deleted directories are never resurrected;
- Reconciliation runs only between direct mesh peers, **without the host**.

### Diff Pull & Resume

- Diff files are pulled end-to-end via `SYNC_PULL_REQ`, whose body carries an `offset` field;
- The sender `_stream_file()` parses `offset` and calls `fh.seek(offset)` to resume;
- The receiver `pull_file()` uses temp files prefixed `.tcp_` and suffixed `.part`; on an interrupted transfer with real progress the temp file is kept and reconnected with `offset`, up to `MAX_RESUME_ATTEMPTS = 3`; when exhausted, the UI shows a light hint "incomplete, retry manually";
- Idle pull sessions are reaped after `PULL_IDLE_TIMEOUT = 30.0s`; concurrent pulls are capped by `PULL_CONCURRENCY`.

### Cross-Channel Mutex

Only one delivery channel is allowed per end per file:

- Receiver side: the self-sync pull (channel B, `SYNC_PULL_REQ`) yields to the host-push delivery (channel A);
- Sender side: in `_stream_file()` the self-sync session registers as `'B'`, making the host-push channel yield for that file;
- Whoever starts first owns the delivery; the other channel yields; on reconnect, channel B resume is preferred. This guarantees the same end cannot receive the same file twice through two channels.

### Host Offline

- Connected ends enter **silent standby**: probing the host every 10 seconds, no backoff;
- Permissions keep the last level issued by the host (read-only is not relaxed);
- **Direct data-plane mesh links between connected devices stay unaffected**: state exchange, reconciliation, and diff pulls continue.

### Collect Mode

- Collect is part of the sync logic: read-only ends cannot submit content in collect mode;
- Collected files are stored in the host's per-client folder and not broadcast.

## 3. Standard vs Pro

| Dimension | Standard | Pro |
| --- | --- | --- |
| Topology | Star, host is the single center | Full mesh, direct links |
| Data path | All through the host | End-to-end direct; host never relays |
| File arbitration | Host arbitrates (host version wins) | Four-layer arbitration (vv→clock→ts→end_id) |
| Deletion | `DELETE` / `FILE_NOTIFY` host broadcast | Tombstone `exists=False` propagated between ends |
| Resume | Supported, via host | Supported, end-to-end direct |
| Host offline | Sync stops, room unavailable | Silent standby + probe; mesh data plane unaffected |
| Collect mode | Part of sync logic; stored in host IP folder | Same |
| Version check | `SYNC_LOGIC_VERSION` consistency check | Same |

## 4. Common Points

- The sync folder is fixed and auto-created on room create/join; no manual selection;
- Collect mode belongs to the sync logic; permission levels (rw/ro) apply to collecting as well;
- Resumable transfer is supported in both editions; only the data path differs (Standard via host, Pro end-to-end);
- On joining a room only `SYNC_LOGIC_VERSION` (currently `26.9C2`) is compared; a mismatch rejects the join to avoid state corruption between different logic versions.
