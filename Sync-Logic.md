# 同步逻辑

本文面向开发者，描述 LANSyncBox 的同步逻辑实现。同步目录位于缓存根目录下的 `SyncFolder/<房间号>`：缓存根目录默认是 `~/LANSyncBox`（Windows 为用户主目录），可在首次启动向导或设置中改为 `<所选目录>/LANSyncBox_Files`；同步目录在创建或加入房间时自动创建。

## 一、端到端 mesh

### 状态模型

每个文件在每端维护一条状态记录 `FileState`（`sync/vector.py`）：

```text
FileState = {
    name, file_id, is_dir, op_no, state, exists,
    clock, ts, vv,
    bytes_vv, bytes_clock, bytes_ts,
}
```

- `file_id`：对象身份，全局唯一。`name` 只是当前路径，改名/移动不改变身份；
- `is_dir`：目录标记。目录与文件一样拥有身份、版本与墓碑，是一等对象；
- `op_no / clock`：端内单调递增的版本号与全局序号；
- `vv`：版本向量（每端一份计数），用于判断"我见过的状态是否已覆盖你"；
- `exists=False`：表达删除，即**删除墓碑**，在端间随状态一起传播，避免已删除文件被旧状态复活；
- `bytes_*`：记录文件字节层面的版本，用于冲突裁决后的拉取判定。

### 对象身份

- 文件与目录都由创建方分配 `file_id`；接收端沿用信号里的身份，绝不自行补发新身份；
- 本地添加文件夹时，`emit()` 把「`add` 且磁盘上是目录」规范化为 `dir_create`，保证**文件夹根目录**也登记身份；子目录由 `rglob('*')` 逐个发 `dir_create`，遍历不含根目录，不会重复登记；
- 接收端 `_apply()` 对不含 `file_id` 的分发信号**整条拒收**并记录日志（旧通道不带身份），避免新旧版本混跑时凭空生成分叉身份；
- 目录改名 = 整棵子树路径迁移 + 每个子项版本递增；快照采纳改名时同样迁移子树状态，防止回归端把旧路径重新拉回。

### 四层仲裁

端与端对比同一文件的先后关系时，按固定顺序裁决（`compare_states()`）：

1. **vv**：若一方版本向量覆盖另一方（`vv_covers`），被覆盖方直接认输；
2. **clock**：vv 无法判断时，序号大的胜出；
3. **ts**：序号相同则比较修改时间，mtime 新的胜出；
4. **end_id**：以上均相同则按 `end_id` 字典序兜底，保证收敛确定。

该裁决在 `Distributor._apply()` 应用远端信号、`FileStateStore._enqueue_pull()` 排队拉取时反复使用，全链路同一套规则。

### 状态分发

- 本地文件/目录新增、修改、删除、改名 → `Distributor.emit()` 递增 `op_no / clock`、构造 `vv`，生成 `DISTRIBUTE_SIGNAL`（content 含 `src_id, op_no, op, file, state, clock, ts, vv, id, is_dir?`）向 mesh 直连对端广播；`op` 取 `add/change/delete/rename/move/dir_create`，`id` 为对象身份；
- 对端 `_apply()`：先按四层仲裁裁决，胜出则覆盖本地状态并**防回声转发**给其它对端，败则忽略；裁决需要拉取对方文件时上报 `conflict_pull_requested`；
- `emit_pulled()`：自同步拉取完成后记录本地状态，更新 `bytes_vv / bytes_clock / bytes_ts` 并广播回执；
- **计数单调性（26.9C2）**：应用远端版本时 `_clocks` 步进到已应用版本（Lamport 收信步进），且按路径的操作计数与时钟在条目收敛清理（`remove_state`）时保留、不归零。否则删除后同名重建会复用过低版本号，被对端墓碑去重丢弃或反向删除，形成删除-重建震荡。

### 目录的创建、改名与删除

- 目录创建走 `dir_create`，接收端建目录并登记 `is_dir=True` 的身份；**空目录不做内容拉取**，因此目录身份完全依赖该信号与对账补齐；
- 目录改名只发一条带 `old/new` 的 `rename`，接收端整棵子树迁移路径，子项版本递增；
- 目录删除只发一条带 `is_dir` 的目录删除信号，接收端**只对空目录执行 `rmdir`，绝不 `rmtree`**；子项由各自的删除信号删除；
- 空目录清理分两层：文件删空后 `_prune_empty_dirs()` 自底向上收敛；目录删除信号由 `_prune_deleted_dir_tree()` 后序遍历清空壳。两者遇到「版本比删除信号更新」的活目录（删除后并发新建）一律保留；
- 信号顺序不敏感：目录删除根会登记在内存中，后续子项删除到达时重试清理，因此目录信号先到、文件信号后到也能收敛；
- Windows 只读属性会让 `rmdir` / `rename` 报 `WinError 5`，两处清理均先清只读位再重试；POSIX 上改为在原有权限上叠加属主写位，保留原 `r/x`。

### 对账

- 端间经 `FILE_STATE_REQ` / `FILE_STATE_RESP` 周期性或按需交换状态清单（`handle_state_resp()`）；
- **墓碑是「路径 + `file_id`」双键**：身份或路径不匹配时只记删除知识、不动磁盘，防止按路径误删同名新文件。代价是离线期间「先改名/移动、后删除」的对象，回归端旧路径上的副本不会被自动回收——这是已确认的取舍：宁留副本，不追着删。身份的唯一依据仍是 `file_id`，路径只负责定位与防误删；
- 对账处理四类结果：冲突覆盖拉取、本地缺失文件拉取、补收删除墓碑、墓碑收敛清理；
- **墓碑收敛清理走在线闸门**：清理不随单条对账即时执行，而是收口到本轮末尾——`_finish_round()` 判定所有直连端均已应答后调用 `_cleanup_converged()`。三条件同时成立才移除删除条目：本轮所有直连端均已应答、无人声明该路径仍存在、本端磁盘已删。缺席端（未直连/未应答）回归前一律保留墓碑，使其陈旧 `add` 继续被删除版本压制，不复活已删内容；
- **补删磁盘残留**：墓碑已记但磁盘删除曾失败（句柄占用等）的路径，由对账线程每拍调用一次 `Distributor.retry_pending_deletes(limit=1)` 重试删除，限速处理防止长阻塞与日志刷屏；
- **启动清扫**：`FileStateStore.__init__` 在创建拉取 worker 池前调用 `sweep_transient_temp()`，删除同步目录内遗留的传输临时文件（`.tcp_<名>.part`），跳过点号开头目录、不碰用户自有的 `.tmp` 等文件；
- 空目录对账（26.11C3）：显式目录身份（`is_dir=True`）同样进入 `FILE_STATE_RESP` 快照，不再只依赖 `dir_create` 信号；`FILE_STATE_REQ` 另附本端目录名清单、`FILE_STATE_RESP` 回「对端有而请求方无」的差异集作为兜底。判定全在请求方本地（已有条目/删除墓碑/祖先已删/同名文件占位 → 跳过），故不会复活已删目录；
- 对账只发生在 mesh 直连端之间，**不依赖主机**。

### 差异拉取与断点续传

- 差异文件经 `SYNC_PULL_REQ` 发起端到端拉取，请求体携带 `offset` 字段；
- 发送端 `_stream_file()` 解析 `offset` 后 `fh.seek(offset)` 从断点续发；
- 接收端 `pull_file()`：临时文件前缀 `.tcp_`、后缀 `.part`，中断且有真实进度时保留临时文件，下次带 `offset` 重连续传，最多 `MAX_RESUME_ATTEMPTS = 3` 次，用尽后 UI 轻提示"未完成，可手动重试"；
- 拉取会话空闲 `PULL_IDLE_TIMEOUT = 30.0s` 后回收；并发拉取受 `PULL_CONCURRENCY` 限制；
- **在途拉取去重**：同一文件的重复拉取按内容版本裁决——本端已持有该版本字节（`bytes_clock == clock` 且与候选的 `clock / ts` 一致）且磁盘存在时直接跳过，避免新端加入或回归端被多个对端各拉一次。

### 跨通道互斥

同一端对同一文件只允许一个投递通道：

- 接收端侧：自同步拉取（B 通道，`SYNC_PULL_REQ`）给主机直推投递（A 通道）让位；
- 发送端侧：`_stream_file()` 中自同步会话登记为 `'B'`，使主机直推通道对该文件让位；
- 谁先启动谁独享投递，另一通道让位；重连时优先保 B 续传。由此保证同端同文件不会被双通道重复投递。

### 主机离线

- 连接端进入**静默待机**：每 10 秒回探主机一次；若刚挂上即被断开（存活不足 2 秒）连续 3 次，暂停 10 秒再试，避免无间隔重连空转；
- 权限按主机下发的策略保持：按端（`end_id`）手动覆盖优先，其次主机「新端默认权限」；策略未知时回退只读。策略表随房间会话在各端内存中传播，主机回归时从端回传恢复；所有端退出即消失，不写 `config.json`；
- 已连接设备间的**数据面 mesh 直连不受影响**：状态交换、对账、差异拉取继续执行。

### 收集模式

- 收集同样属于同步逻辑：只读端在收集模式下不能提交内容；
- 收集的文件存入主机同步列表对应连接端 IP 的文件夹，不广播。

## 二、共同要点

- 同步目录位于缓存根目录下，创建/加入房间时自动创建；缓存位置可更换，已有缓存会整体迁移；
- 收集模式属于同步逻辑，权限档位（rw/ro）对收集同样生效；
- 断点续传端到端直连；
- 加入房间时仅比对 `SYNC_LOGIC_VERSION`（当前 `26.11C3`），版本不一致拒绝加入，防止不同逻辑版本间状态错乱。

---

# Sync Logic (English)

This page is for developers and describes how LANSyncBox implements syncing. The sync folder is `SyncFolder/<room_code>` under the cache root: by default `~/LANSyncBox` under the user's home directory (on Windows, `C:\Users\<username>\LANSyncBox`), or `<chosen folder>/LANSyncBox_Files` after customization in the first-launch wizard or Settings; it is created automatically when creating or joining a room.

## 1. End-to-End Mesh

### State Model

Each file has a state record `FileState` per end (`sync/vector.py`):

```text
FileState = {
    name, file_id, is_dir, op_no, state, exists,
    clock, ts, vv,
    bytes_vv, bytes_clock, bytes_ts,
}
```

- `file_id`: the object identity, globally unique. `name` is only the current path; renames/moves do not change identity;
- `is_dir`: directory marker. Directories carry identity, versions and tombstones just like files and are first-class objects;
- `op_no / clock`: monotonically increasing per-end version number and global sequence;
- `vv`: version vector (one counter per end) used to tell whether a state seen locally already covers yours;
- `exists=False`: expresses deletion — a **tombstone**, propagated with states between ends so deleted files are not resurrected by stale states;
- `bytes_*`: record byte-level versions for pull decisions after arbitration.

### Object Identity

- Both files and directories are assigned a `file_id` by their creator; receivers always adopt the identity carried by the signal and never mint a new one on their own;
- When a folder is added locally, `emit()` normalizes "`add` whose on-disk target is a directory" into `dir_create`, guaranteeing the **folder root** is registered too; subdirectories are emitted one by one via `rglob('*')`, which excludes the root and never registers it twice;
- `_apply()` rejects any distribution signal without a `file_id` outright and logs it (legacy channels carry no identity), preventing forked identities when old and new versions run side by side;
- A directory rename migrates the whole subtree's paths and bumps every child's version; adopting a rename during reconciliation migrates subtree states as well, so a returning end cannot pull the old path back.

### Four-Layer Arbitration

When two ends compare versions of the same file, the decision order is fixed (`compare_states()`):

1. **vv**: if one side's vector covers the other (`vv_covers`), the covered side loses directly;
2. **clock**: if vv is inconclusive, the larger sequence number wins;
3. **ts**: if equal, compare mtime — the newer mtime wins;
4. **end_id**: if still tied, the lexicographic order of `end_id` breaks the tie so convergence is deterministic.

The same rule is applied in `Distributor._apply()` when applying remote signals and in `FileStateStore._enqueue_pull()` when queuing pulls.

### State Distribution

- A local add/modify/delete/rename of a file or directory → `Distributor.emit()` bumps `op_no / clock`, builds `vv`, and broadcasts a `DISTRIBUTE_SIGNAL` (content: `src_id, op_no, op, file, state, clock, ts, vv, id, is_dir?`) to direct mesh peers; `op` is one of `add/change/delete/rename/move/dir_create`, and `id` is the object identity;
- On the receiving side, `_apply()` arbitrates first; on a win it overwrites the local state and re-forwards (**anti-echo**) to other peers; on a loss it ignores; if arbitration requires pulling the peer's file it raises `conflict_pull_requested`;
- `emit_pulled()` records the local state after a self-sync pull, updates `bytes_vv / bytes_clock / bytes_ts`, and broadcasts the receipt;
- **Counter monotonicity (26.9C2)**: applying a remote version steps `_clocks` up to the applied version (Lamport receive-step), and the per-path operation counter and clock are retained — not reset — when a converged entry is pruned (`remove_state`). Otherwise a same-name recreate after deletion reuses an overly low version number, is dropped by a peer's tombstone dedup or deleted back, and causes delete–recreate oscillation.

### Directory Create, Rename and Delete

- Directories are created via `dir_create`; the receiver creates the directory and registers an identity with `is_dir=True`. **Empty directories are never content-pulled**, so their identity relies entirely on this signal plus reconciliation backfill;
- A directory rename sends a single `rename` carrying `old/new`; the receiver migrates the whole subtree's paths and bumps each child's version;
- A directory delete sends a single signal carrying `is_dir`; the receiver **only calls `rmdir` on empty directories and never `rmtree`** — children are removed by their own delete signals;
- Empty-directory cleanup has two layers: after files are removed, `_prune_empty_dirs()` converges bottom-up; directory delete signals are handled by `_prune_deleted_dir_tree()` sweeping shells in post-order. Both preserve any live directory whose version is newer than the delete signal (concurrently re-created after deletion);
- Signal order does not matter: a directory delete root is registered in memory and cleanup is retried when later child deletes arrive, so "directory signal first, file signals later" still converges;
- On Windows the read-only attribute makes `rmdir` / `rename` fail with `WinError 5`; both cleanup paths clear the read-only bit and retry. On POSIX the owner write bit is added while preserving the original `r/x`.

### Reconciliation

- Ends exchange state lists via `FILE_STATE_REQ` / `FILE_STATE_RESP`, periodically or on demand (`handle_state_resp()`);
- **A tombstone is keyed by "path + `file_id`"**: when either the identity or the path does not match, the end only records the delete knowledge and leaves the disk untouched, so a same-named new file is never deleted by path. The trade-off: an object renamed/moved and then deleted while the peer was offline leaves a copy at the old path on a returning end, which is not reclaimed automatically — a confirmed decision: keep the copy rather than chase and delete it. Identity is still determined solely by `file_id`; the path only locates and guards against misdeletion;
- Reconciliation handles four outcomes: conflict-overwrite pull, missing-file pull, tombstone backfill, and tombstone convergence pruning;
- **Tombstone convergence pruning goes through an online gate**: pruning is not done per individual reconciliation, but closed at the end of a round — `_finish_round()` calls `_cleanup_converged()` once every direct peer has answered. A delete entry is removed only when three conditions hold together: every direct peer answered this round, nobody claimed the path still exists, and the local disk copy is gone. Until an absent peer (not directly linked / not answering) returns, its tombstone is always kept so that the peer's stale `add` stays suppressed by the delete version and cannot resurrect deleted content;
- **Pending-delete retry**: when a tombstone is recorded but the on-disk delete once failed (handle in use, etc.), the reconcile thread calls `Distributor.retry_pending_deletes(limit=1)` once per tick to retry, rate-limited to avoid long blocking and log spam;
- **Startup sweep**: `FileStateStore.__init__` calls `sweep_transient_temp()` before creating the pull worker pool, deleting leftover transfer temp files (`.tcp_<name>.part`) inside the sync folder, skipping dot-prefixed directories and leaving user files such as `.tmp` untouched;
- Empty-directory reconciliation (26.11C3): explicit directory identities (`is_dir=True`) now also appear in the `FILE_STATE_RESP` snapshot and no longer rely solely on `dir_create` signals. `FILE_STATE_REQ` still carries the local directory-name list and `FILE_STATE_RESP` returns the difference set of directories the peer has but the requester lacks as a fallback. All decisions are made locally on the requester (existing entry / delete tombstone / deleted ancestor / name taken by a file → skip), so deleted directories are never resurrected;
- Reconciliation runs only between direct mesh peers, **without the host**.

### Diff Pull & Resume

- Diff files are pulled end-to-end via `SYNC_PULL_REQ`, whose body carries an `offset` field;
- The sender `_stream_file()` parses `offset` and calls `fh.seek(offset)` to resume;
- The receiver `pull_file()` uses temp files prefixed `.tcp_` and suffixed `.part`; on an interrupted transfer with real progress the temp file is kept and reconnected with `offset`, up to `MAX_RESUME_ATTEMPTS = 3`; when exhausted, the UI shows a light hint "incomplete, retry manually";
- Idle pull sessions are reaped after `PULL_IDLE_TIMEOUT = 30.0s`; concurrent pulls are capped by `PULL_CONCURRENCY`;
- **In-flight pull dedup**: duplicate pulls of the same file are settled by content version — if this end already holds that version's bytes (`bytes_clock == clock` and the candidate's `clock / ts` match) and the file exists on disk, the pull is skipped, so a newly joined or returning end is not pulled once by every peer.

### Cross-Channel Mutex

Only one delivery channel is allowed per end per file:

- Receiver side: the self-sync pull (channel B, `SYNC_PULL_REQ`) yields to the host-push delivery (channel A);
- Sender side: in `_stream_file()` the self-sync session registers as `'B'`, making the host-push channel yield for that file;
- Whoever starts first owns the delivery; the other channel yields; on reconnect, channel B resume is preferred. This guarantees the same end cannot receive the same file twice through two channels.

### Host Offline

- Connected ends enter **silent standby**: probe the host every 10 seconds; if an attach is dropped immediately (survives less than 2 seconds) three times in a row, pause for 10 seconds before retrying, avoiding a no-gap reconnect spin;
- Permissions follow the policy issued by the host: a per-end (`end_id`) manual override wins, then the host's "default permission for new ends"; an end with no policy falls back to read-only. The policy table lives in each end's memory for the room session and is recovered from ends when the host returns; it disappears once all ends are gone and is never written to `config.json`;
- **Direct data-plane mesh links between connected devices stay unaffected**: state exchange, reconciliation, and diff pulls continue.

### Collect Mode

- Collect is part of the sync logic: read-only ends cannot submit content in collect mode;
- Collected files are stored in the host's per-client folder and not broadcast.

## 2. Common Points

- The sync folder lives under the cache root and is auto-created on room create/join; the cache location can be changed and existing cache is migrated as a whole;
- Collect mode belongs to the sync logic; permission levels (rw/ro) apply to collecting as well;
- Resumable transfer runs end-to-end directly;
- On joining a room only `SYNC_LOGIC_VERSION` (currently `26.11C3`) is compared; a mismatch rejects the join to avoid state corruption between different logic versions.
