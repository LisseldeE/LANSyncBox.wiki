# 架构

本文面向开发者，描述 LANSyncBox 的整体架构与关键设计。技术选型见[技术栈](Tech-Stack)，同步细节见[同步逻辑](Sync-Logic)。

## 一、分布式去中心化架构

### 拓扑

```text
        A ────────── B
        │ \        / │
        │   ┌────┐   │
        │   │主机 │   │  ← 特权管理节点（不中继数据）
        │   └────┘   │
        │ /        \ │
        D ────────── C
```

- 全 mesh 拓扑，设备间两两直连；
- 主机是**特权管理节点**：负责房间发现、成员引导、权限/模式下发，**不承担任何文件数据中继**；
- 同步仲裁在**端与端之间**进行（四层仲裁），主机不参与文件裁定；
- 全部 TCP 链路自 R1.2.2.0 起启用 TLS 1.2+（自签证书 + TOFU 指纹固定 + 每连接签名），握手失败直接断开、不回退明文。

### 主机职责（仅管理）

- 房间发现与加入引导（HOST_INFO 重定向、MESH_PEER_LIST/JOIN/LEAVE）；
- 权限（PERM_UPDATE）与模式（MODE_SWITCH）下发；
- 公告与版本检查。

### 数据面（mesh 直连）

- 文件/图片投递：投递通知沿 mesh 直连广播（`CLIPBOARD_NOTIFY_SIGNAL` 0x28，不经主机），**文件数据设备间端到端 TCP 直连**；
- 文本投递：沿 mesh 直连广播（`CLIPBOARD_TEXT_SIGNAL` 0x2C），不经主机中继；主机离线时仍可发出；
- 同步数据：端间直连交换状态，差异文件端到端拉取（断点续传）。

### 端列表与对端发现（1.1）

- **端列表由各端自维护、脱离主机**：每端仅维护「当前活跃直连快照」（连接建立进表、断开出表），不再依赖主机下发的成员清单；主机仅是清单置顶的一条特权条目；
- **去中心化对端发现**：端间在建连 gossip 中互换对端清单（`MESH_PEER_LIST` 0x25），并以 UDP 应答扩展（`ROOM_PEER_QUERY` 0x2D / `ROOM_PEER_LIST` 0x2E）定向取回清单，主机不参与对端发现；
- **网状准入校验**：mesh 握手 `END_INFO` 携带房间号 `room_code` 与准入凭据 `auth`（`sha256(房间号:sha256(密码))`，无密码房为空串）；房间号或凭据不符即静默关闭、不注册、不发断开事件。凭据取房间密码而非主机下发 token——后一种会让主机离线时新链路全部失效，等于收回去中心化；
- **房间密码为房间属性**：与主机无关，创建与加入成功均记录；仅内存持有 SHA256 摘要，不存明文、不写 `config.json`，重启后失忆需连存活主机服务重新校验。

### 主机离线

- 连接端进入**静默待机**：每 10 秒回探主机；若刚挂上即被断开（存活不足 2 秒）连续 3 次，则暂停 10 秒再试，避免无间隔重连空转；
- 权限按主机下发的策略保持（按端覆盖 > 新端默认档位；策略未知回退只读）；
- **已连接设备间的数据面 mesh 直连不受影响**，文件状态交换与同步继续。

### 适用

- 多设备、追求吞吐与去中心化的场景；
- 主机不作为单点依赖的信任模型。

## 二、管理机制

以下机制以主机为中心：

| 功能 | 说明 |
| --- | --- |
| 加入房间 | HOST_INFO 重定向到真主机，连接端只连接主机 |
| 成员引导 | 主机下发 MESH_PEER_LIST / JOIN / LEAVE |
| 权限 / 模式 | 主机下发 PERM_UPDATE / MODE_SWITCH |
| 公告 / 版本 | 主机或外网拉取 |

剪贴板文本投递沿 mesh 直连广播（`CLIPBOARD_TEXT_SIGNAL` 0x2C），不经主机中继。

## 三、配置与持久化

- `config.json`：界面风格、暗色模式、语言、缓存位置（`storage_root`）等（自动保存）；
- 房间权限：连接端自身档位由 `UserConfig.get_room_perm / set_room_perm` 按房间持久化，仅作接入前初值；主机侧「新端默认档位 + 按端覆盖表」只存内存，随房间会话存在，主机回归时从端回传恢复，不写 `config.json`；
- 房间密码：仅内存持有 SHA256 摘要（`UserConfig.set_room_password / verify_room_password`），不写 `config.json`；
- 同步状态：`FileStateStore` 负责状态存储与对账（见[同步逻辑](Sync-Logic)）；
- 对象身份：文件与目录都以 `file_id` 作为唯一身份，路径只是位置；目录可独立创建、改名、删除，细节见[同步逻辑](Sync-Logic)；
- 缓存根目录：默认 `~/LANSyncBox`，自定义时为 `<所选目录>/LANSyncBox_Files`；`SyncFolder`、`db`、`updates`、`web-cache` 统一存放在根目录下。更换位置由 `utils/storage_migration.py` 在后台复制这四个条目，复制完成才写入配置并清理旧数据，失败回滚、旧数据保留；
- 房间缓存：同步目录 `SyncFolder/<房间号>` 与状态库 `db/<房间号>.db` 成对存在。「设置 → 缓存 → 清空」与「退出房间时清理缓存」都会同时删除目录和状态库；先删状态库，删成功才清目录，状态库删不掉则两者原样保留——避免库残留把全目录缺失判成本地删除并广播墓碑。

## 四、设计取舍

| 决策 | 理由 |
| --- | --- |
| 端间仲裁 + mesh 直连 | 去中心化吞吐优先，主机不成为瓶颈/单点 |
| 主机离线静默待机 | 不打扰用户，回探恢复后自动回到房间 |
| 权限只作用于同步 | 投递独立于同步逻辑，权限/模式不干预复制粘贴 |
| 跨通道互斥让位 | 防止同一文件被两个通道重复投递，收敛确定 |
| 文件与目录同为一等身份 | 目录需要独立创建、改名、删除；路径会变，身份不变 |
| 墓碑按「路径 + 身份」双键判定 | 宁可保留副本，也不按路径误删同名新文件 |

---

# Architecture (English)

This page is for developers and describes the overall architecture and key designs of LANSyncBox. For technology choices see [Tech-Stack](Tech-Stack); for sync details see [Sync-Logic](Sync-Logic).

## 1. Distributed Decentralized Architecture

### Topology

```text
        A ────────── B
        │ \        / │
        │   ┌────┐   │
        │   │Host│   │  ← privileged management node (no data relay)
        │   └────┘   │
        │ /        \ │
        D ────────── C
```

- Full-mesh topology with direct links between every pair of devices;
- The host is a **privileged management node**: room discovery, member guidance, permission/mode issuance — **no file data relay at all**;
- Sync arbitration happens **end-to-end** (four-layer arbitration); the host does not arbitrate files;
- Since R1.2.2.0 every TCP link uses TLS 1.2+ (self-signed cert + TOFU fingerprint pinning + per-connection signature); a failed handshake drops the connection and never falls back to plaintext.

### Host Responsibilities (Management Only)

- Room discovery and join guidance (HOST_INFO redirect, MESH_PEER_LIST/JOIN/LEAVE);
- Permission (PERM_UPDATE) and mode (MODE_SWITCH) issuance;
- Announcements and version checks.

### Data Plane (Mesh Direct)

- File/image delivery: the notify is broadcast directly over the mesh (`CLIPBOARD_NOTIFY_SIGNAL` 0x28, not via the host), while **file data goes end-to-end TCP between devices**;
- Text delivery: broadcast directly over the mesh (`CLIPBOARD_TEXT_SIGNAL` 0x2C), never relayed by the host; it still goes out while the host is offline;
- Sync data: direct state exchange between ends; diff files pulled end-to-end (resumable).

### Peer List & Peer Discovery (1.1)

- **The peer list is self-maintained by each end, decoupled from the host**: each end keeps only a "currently active direct-link snapshot" (a connection enters the table when established and leaves when dropped) and no longer relies on a host-issued member list; the host is merely a privileged entry pinned at the top of the list;
- **Decentralized peer discovery**: ends exchange peer lists in the connection gossip (`MESH_PEER_LIST` 0x25) and fetch lists on demand via the UDP response extension (`ROOM_PEER_QUERY` 0x2D / `ROOM_PEER_LIST` 0x2E); the host takes no part in peer discovery;
- **Mesh admission check**: the mesh handshake `END_INFO` carries the room code `room_code` and the admission credential `auth` (`sha256(room_code:sha256(password))`, empty string for a password-less room); if the room code or credential mismatches, the connection is closed silently — not registered, no disconnect event. The credential is the room password rather than a host-issued token: the latter would invalidate every new link while the host is offline, effectively taking decentralization back;
- **The room password is a room attribute**: unrelated to the host, recorded on both room creation and a successful join; only its SHA256 digest is held in memory — never plaintext, never written to `config.json` — so a restart loses it and re-validation needs a live host service.

### Host Offline

- Connected ends enter **silent standby**: probe the host every 10 seconds; if an attach is dropped immediately (survives less than 2 seconds) three times in a row, pause for 10 seconds before retrying, avoiding a no-gap reconnect spin;
- Permissions follow the host-issued policy (per-end override > new-end default; read-only when no policy is known);
- **Direct data-plane mesh links between connected devices stay unaffected**; state exchange and syncing continue.

### Use Cases

- Multi-device scenarios prioritizing throughput and decentralization;
- Trust models where the host is not a single point of dependency.

## 2. Management Mechanisms

The following mechanisms are host-centric:

| Function | Description |
| --- | --- |
| Join room | HOST_INFO redirect to the real host; ends connect to the host only |
| Member guidance | Host sends MESH_PEER_LIST / JOIN / LEAVE |
| Permissions / modes | Host issues PERM_UPDATE / MODE_SWITCH |
| Announcements / versions | Host or remote fetch |

Clipboard text delivery is broadcast directly over the mesh (`CLIPBOARD_TEXT_SIGNAL` 0x2C), never relayed by the host.

## 3. Configuration & Persistence

- `config.json`: UI style, dark mode, language, cache location (`storage_root`), etc. (auto-saved);
- Room permissions: each end's own level is persisted per room by `UserConfig.get_room_perm / set_room_perm` as an initial value only; the host-side "new-end default + per-end override table" lives in memory for the room session, is recovered from ends when the host returns, and is never written to `config.json`;
- Room password: only its SHA256 digest is held in memory (`UserConfig.set_room_password / verify_room_password`), never written to `config.json`;
- Sync state: `FileStateStore` handles state storage and reconciliation (see [Sync-Logic](Sync-Logic));
- Object identity: both files and directories use `file_id` as their unique identity while the path is only a location; directories can be created, renamed and deleted on their own — see [Sync-Logic](Sync-Logic);
- Cache root: `~/LANSyncBox` by default, or `<chosen folder>/LANSyncBox_Files` when customized; `SyncFolder`, `db`, `updates`, and `web-cache` all live under it. Changing the location is handled by `utils/storage_migration.py`, which copies these four entries in the background, writes the config only after copying completes, then cleans the old data; on failure it rolls back and keeps the old data;
- Room cache: the sync folder `SyncFolder/<room_code>` and the state database `db/<room_code>.db` exist as a pair. Both "Settings → Cache → Clear" and "clear cache on room exit" remove the directory and the database together; the database is removed first and the directory only after that succeeds — if the database cannot be removed, both are kept, so a stale database never treats the whole missing directory as local deletions and broadcasts tombstones.

## 4. Design Trade-offs

| Decision | Rationale |
| --- | --- |
| End-to-end arbitration + mesh direct | Decentralized throughput first; host is not a bottleneck/single point |
| Silent standby on host offline | Non-intrusive; probing recovers automatically |
| Permissions apply to sync only | Delivery is independent of sync; permissions/modes never block copy-paste |
| Cross-channel mutex yield | Prevents double delivery of the same file; deterministic convergence |
| Files and directories are both first-class identities | Directories need independent create/rename/delete; the path changes, the identity does not |
| Tombstones keyed by "path + identity" | Prefer keeping a copy over deleting a same-named new file by path |