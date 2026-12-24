# 投递与收集

投递与收集是本程序的核心能力。**投递独立于同步逻辑**，不受权限（只读/读写）与模式（同步/收集）管控；**收集属于同步逻辑的一部分**，权限档位对收集同样生效。投递只要求双方处于同一房间且目标在线。

涉及权限与模式的说明见[首页](Home)。

## 一、跨设备复制粘贴（投递）

### 支持的内容

| 内容 | 传输方式 | 接收方式 |
| --- | --- | --- |
| 文本 | 广播写入各端系统剪贴板 | 在目标设备任意位置粘贴（Windows / Linux 为 `Ctrl+V`，macOS 为 `Cmd+V`） |
| 图片 | 视为文件，经胶囊栏投递 | Windows：目标位置 `Ctrl+V`；Linux / macOS：点击胶囊栏「接收」并选择保存位置 |
| 文件（可多选） | 经胶囊栏投递，端到端 TCP 直连 | 同上 |

### 行为说明

- 文本复制后会广播至房间内**全部在线设备**（含主机），源设备不回写；
- 投递全面去中心化：文本（0x2C）与文件会话通知（0x28）均沿 mesh 直连广播，**不经过主机中继**，主机仅作为 mesh 对端之一接收；主机离线不影响各端之间的投递（文件字节本就是端到端 TCP 直连）；
- 投递独立于同步逻辑，不受权限与模式管控：只读端同样可以发起或接收投递；
- 接收端必须在线，离线时无法送达；
- 接收端主动取消会显示「已取消」，属正常行为，并非网络故障；
- 出现新的投递提示时会播放简短提示音，约 1 秒冷却避免连续响铃；可在「设置 → 投递」或同步界面的投递设置面板中关闭「投递提示音」；
- Linux 接收投递文件时会询问保存位置，该位置与同步目录无关。

## 二、收集模式

收集模式是**同步逻辑的一部分**，因此权限档位对其同样生效：只读端在收集模式下同样不能提交内容。

收集模式下，连接端投递的文件会存入**主机端同步列表中对应该连接端 IP 的文件夹**内，**不会广播**到其它设备。

### 适用场景

- 多台设备单向收集资料到一处（主机），供主机集中归档；
- 不希望提交内容扩散到房间内其它设备的场景。

### 操作

- 主机端在同步界面切换至「收集」模式；
- 连接端向房间投递文件，文件落在主机对应其 IP 的文件夹；
- 其它设备不会收到该内容。

## 三、权限管理（读写 / 只读）

权限由**主机端**对每个连接端逐台设置，作用于**同步列表的修改**，不影响投递。

| 权限 | 可操作 |
| --- | --- |
| 读写 | 可修改同步列表：添加、新建、复制、剪切、粘贴、重命名、删除 |
| 只读 | 禁止修改同步列表，但可接收文件、拖拽保存到电脑任意位置、发起投递 |

### 行为说明

- 新加入连接端的默认权限可在设置中配置；
- 主机在「权限管理」面板中为每台连接端切换读写 / 只读，切换即时生效；
- 只读端界面会禁用全部列表修改入口，并提示「当前为只读权限，无法修改同步列表」；
- 主机离线期间，连接端保持主机下发的权限策略（按端覆盖优先，其次新端默认档位；策略未知回退只读）。
- 手动调整过的端档位按 `end_id` 记在主机内存，跨重连、主机离线与主机回归保持；主机进程重启后从房间内端回传的策略快照恢复，所有端退出即失效。

---

# Delivery & Collection

Delivery and collection are core capabilities of the program. **Delivery is independent of the sync logic**: it is not controlled by permissions (read-only / read-write) or modes (sync / collect). **Collection is part of the sync logic**, so permission levels apply to it as well. Delivery only requires both ends to be in the same room and the target to be online.

For permissions and modes, see the [Home](Home) page.

## 1. Cross-Device Copy & Paste (Delivery)

### Supported content

| Content | Transfer | Receive |
| --- | --- | --- |
| Text | Broadcast to each device's system clipboard | Paste anywhere on the target device (Ctrl+V on Windows / Linux, Cmd+V on macOS) |
| Images | Delivered as files via the capsule bar | Windows: Ctrl+V at the destination; Linux / macOS: click "Receive" in the capsule bar and choose a save location |
| Files (multi-select) | Delivered via the capsule bar, end-to-end TCP | Same as above |

### Behavior

- Copied text is broadcast to **all online devices** in the room (including the host); the source device is not written back;
- Delivery is fully decentralized: text (0x2C) and the file session notify (0x28) both broadcast over mesh direct links, **never relayed by the host**; the host receives as just one mesh peer. A host outage does not block delivery between ends (file bytes were already end-to-end TCP);
- Delivery is independent of the sync logic and is not limited by permissions or modes: a read-only end can also initiate or receive deliveries;
- The receiving end must be online; delivery cannot be received while it is offline;
- "Cancelled" is the normal result of the receiver cancelling, not a network failure;
- A short sound plays when a new delivery prompt appears, with a ~1-second cooldown to prevent repeated ringing; turn it off via "Delivery sound" in Settings → Delivery or in the delivery settings panel on the sync screen;
- Linux receiving of delivered files prompts for a save location, unrelated to the sync folder.

## 2. Collection Mode

Collection mode is **part of the sync logic**, so permission levels apply to it as well: a read-only end cannot submit content in collection mode either.

In collection mode, files delivered by connected ends are stored in **the folder named after that end's IP inside the host's sync list** and are **not broadcast** to other devices.

### Use cases

- Multiple devices collect material one-way to a single place (the host) for centralized archiving;
- Scenarios where submitted content should not spread to other devices in the room.

### Operations

- Host switches to "Collect" mode in the sync screen;
- A connected end delivers files to the room; they land in the host's folder named after its IP;
- Other devices do not receive the content.

## 3. Permissions (Read-Write / Read-Only)

Permissions are set per device by the **host** and apply to **modifying the sync list**, not to delivery.

| Permission | Allowed |
| --- | --- |
| Read-write | Modify the sync list: add, create, copy, cut, paste, rename, delete |
| Read-only | Cannot modify the sync list, but can receive files, drag files to any location on the computer, and initiate deliveries |

### Behavior

- The default permission for newly joined ends can be configured in Settings;
- In the "Permissions" panel the host switches each connected end between read-write and read-only; the change applies immediately;
- In read-only mode the read-only UI disables all list-modification entries and shows "Read-only — cannot modify the sync list";
- While the host is offline, connected ends keep the host-issued permission policy (per-end override first, then the new-end default; read-only when no policy is known).
- Manually adjusted levels are kept in host memory by `end_id` across reconnects, host offline periods and host returns; after a host process restart they are recovered from the policy snapshot pushed by ends still in the room, and they expire once all ends are gone.