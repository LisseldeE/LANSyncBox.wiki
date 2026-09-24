# 架构

本文面向开发者，描述 LANSyncBox 的整体架构与关键设计。技术选型见[技术栈](Tech-Stack)，同步细节见[同步逻辑](Sync-Logic)。

## 一、标准版：中心化架构

### 拓扑

```text
              ┌─────────┐
              │   主机   │  ← 唯一中心：裁定 + 转发
              └────┬────┘
      ┌────────────┼────────────┐
      ▼            ▼            ▼
  连接端 A      连接端 B      连接端 C
```

- 星型拓扑，主机为唯一中心；
- **所有文件数据经主机转发**：连接端之间的同步、投递均以主机为中继；
- 主机承担**文件裁定**：文件新增/修改/删除以主机判定为准。

### 主机职责

- 房间创建与成员管理；
- 文件数据中继；
- 文件裁定（同步差异以主机为准）。

### 主机离线

- **同步停止**：数据经主机转发，主机离线期间无法继续同步；
- 房间在主机离线期间不可用，需主机恢复后重建连接。

### 适用

- 拓扑简单、规模较小的房间；
- 以主机为信任中心的场景。

## 二、Pro：分布式去中心化架构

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
- 同步仲裁在**端与端之间**进行（四层仲裁），主机不参与文件裁定。

### 主机职责（仅管理）

- 房间发现与加入引导（HOST_INFO 重定向、MESH_PEER_LIST/JOIN/LEAVE）；
- 剪贴板文本广播；
- 权限（PERM_UPDATE）与模式（MODE_SWITCH）下发；
- 公告与版本检查。

### 数据面（mesh 直连）

- 文件/图片投递：会话元数据经主机转发，**文件数据设备间端到端 TCP 直连**；
- 同步数据：端间直连交换状态，差异文件端到端拉取（断点续传）。

### 主机离线

- 连接端进入**静默待机**：每 10 秒回探主机，不叠退避；
- 权限保持主机最后下发的档位（只读不放松）；
- **已连接设备间的数据面 mesh 直连不受影响**，文件状态交换与同步继续。

### 适用

- 多设备、追求吞吐与去中心化的场景；
- 主机不作为单点依赖的信任模型。

## 三、两版共同的管理机制

以下机制两版均存在且行为一致（均为主机中心）：

| 功能 | 说明 |
| --- | --- |
| 加入房间 | HOST_INFO 重定向到真主机，连接端只连接主机 |
| 成员引导 | 主机下发 MESH_PEER_LIST / JOIN / LEAVE |
| 剪贴板文本 | 经主机广播，写入各端系统剪贴板 |
| 权限 / 模式 | 主机下发 PERM_UPDATE / MODE_SWITCH |
| 公告 / 版本 | 主机或外网拉取 |

## 四、配置与持久化

- `config.json`：界面风格、暗色模式、语言等（自动保存）；
- 房间权限：`UserConfig.get_room_perm / set_room_perm` 按房间持久化权限档位；
- 同步状态：`FileStateStore` 负责状态存储与对账（见[同步逻辑](Sync-Logic)）。

## 五、设计取舍

| 决策 | 理由 |
| --- | --- |
| 标准版主机裁定 + 转发 | 中心化简单可靠，适合小规模、信任中心场景 |
| Pro 端间仲裁 + mesh 直连 | 去中心化吞吐优先，主机不成为瓶颈/单点 |
| 两版不互通 | 架构与同步逻辑完全不同，无法加入同一房间 |
| Pro 主机离线静默待机 | 不打扰用户，回探恢复后自动回到房间 |
| Pro 权限只作用于同步 | 投递独立于同步逻辑，权限/模式不干预复制粘贴 |
| Pro 跨通道互斥让位 | 防止同一文件被两个通道重复投递，收敛确定 |

---

# Architecture (English)

This page is for developers and describes the overall architecture and key designs of LANSyncBox. For technology choices see [Tech-Stack](Tech-Stack); for sync details see [Sync-Logic](Sync-Logic).

> **Important**: the repository contains two products — **Standard** and **Pro** — with **completely different architectures**:
>
> - **Standard = centralized**: the host arbitrates files, and all data flows through the host;
> - **Pro = distributed decentralized**: the host exists only as a privileged management node and never relays data; devices connect end-to-end.
>
> The two editions are described separately below; do not apply one edition's behavior to the other.

## 1. Standard: Centralized Architecture

### Topology

```text
              ┌─────────┐
              │   Host   │  ← single center: arbitrate + relay
              └────┬────┘
      ┌────────────┼────────────┐
      ▼            ▼            ▼
   End A        End B        End C
```

- Star topology with the host as the single center;
- **All file data passes through the host**: sync and delivery between ends are relayed by the host;
- The host performs **file arbitration**: file add/modify/delete decisions are made by the host.

### Host Responsibilities

- Room creation and member management;
- File data relay;
- File arbitration (sync differences settled by the host).

### Host Offline

- **Syncing stops**: data flows through the host, so syncing cannot continue while the host is offline;
- The room is unavailable while the host is offline and needs the host to recover.

### Use Cases

- Simple, small-scale rooms;
- Scenarios where the host is the trust center.

## 2. Pro: Distributed Decentralized Architecture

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
- Sync arbitration happens **end-to-end** (four-layer arbitration); the host does not arbitrate files.

### Host Responsibilities (Management Only)

- Room discovery and join guidance (HOST_INFO redirect, MESH_PEER_LIST/JOIN/LEAVE);
- Clipboard text broadcast;
- Permission (PERM_UPDATE) and mode (MODE_SWITCH) issuance;
- Announcements and version checks.

### Data Plane (Mesh Direct)

- File/image delivery: session metadata via host, **file data end-to-end TCP between devices**;
- Sync data: direct state exchange between ends; diff files pulled end-to-end (resumable).

### Host Offline

- Connected ends enter **silent standby**: probe the host every 10 seconds, no backoff;
- Permissions keep the last level issued by the host (read-only is not relaxed);
- **Direct data-plane mesh links between connected devices stay unaffected**; state exchange and syncing continue.

### Use Cases

- Multi-device scenarios prioritizing throughput and decentralization;
- Trust models where the host is not a single point of dependency.

## 3. Management Mechanisms Shared by Both Editions

The following mechanisms exist and behave identically in both editions (both host-centric):

| Function | Description |
| --- | --- |
| Join room | HOST_INFO redirect to the real host; ends connect to the host only |
| Member guidance | Host sends MESH_PEER_LIST / JOIN / LEAVE |
| Clipboard text | Broadcast via host, written to each device's clipboard |
| Permissions / modes | Host issues PERM_UPDATE / MODE_SWITCH |
| Announcements / versions | Host or remote fetch |

## 4. Configuration & Persistence

- `config.json`: UI style, dark mode, language, etc. (auto-saved);
- Room permissions: `UserConfig.get_room_perm / set_room_perm` persist permission levels per room;
- Sync state: `FileStateStore` handles state storage and reconciliation (see [Sync-Logic](Sync-Logic)).

## 5. Design Trade-offs

| Decision | Rationale |
| --- | --- |
| Standard: host arbitrates + relays | Centralized simplicity, fits small trust-center rooms |
| Pro: end-to-end arbitration + mesh direct | Decentralized throughput first; host is not a bottleneck/single point |
| The two editions are not interoperable | Architectures and sync logic are fundamentally different |
| Pro: silent standby on host offline | Non-intrusive; probing recovers automatically |
| Pro: permissions apply to sync only | Delivery is independent of sync; permissions/modes never block copy-paste |
| Pro: cross-channel mutex yield | Prevents double delivery of the same file; deterministic convergence |