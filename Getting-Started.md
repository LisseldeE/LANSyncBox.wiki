# 快速上手

本文介绍 LANSyncBox 的安装、建群与首次同步流程。标准版与 Pro 的安装步骤一致；版本专属功能会单独标注。

## 一、安装

支持 Windows 与 Linux 双平台。

- **Windows**：打开微软应用商店，搜索 `LANSyncBox`，点击安装。
- **GitHub Releases**：访问 <https://github.com/LisseldeE/LANSyncBox/blob/pro/downloadwizard/zh_cn.md>，下载对应平台安装包，按提示完成安装。

## 二、创建房间

1. 在任一设备上启动应用，点击「创建房间」。
2. 生成房间号，将其告知其它设备。
3. 该设备即成为房间主机，负责房间管理与成员引导。注意：两版数据路径不同——标准版文件数据经主机转发；Pro 为端到端直连，不经主机转发。

## 三、加入房间

1. 在另一台设备上点击「加入房间」。
2. 输入房间号，等待连接建立；也可从历史房间列表中选择曾加入过的房间。
3. 若主机离线：Pro 的连接端进入静默待机，每 10 秒自动回探主机，期间保持主机最后下发的只读权限；标准版因数据经主机转发，主机离线期间无法继续同步。

## 四、同步目录

- 同步目录由程序固定，无需手动选择：位于用户主目录下的 `LANSyncBox/SyncFolder/<房间号>`（Windows 为 `C:\Users\<用户名>\LANSyncBox\SyncFolder\<房间号>`，Linux 为 `~/LANSyncBox/SyncFolder/<房间号>`）。
- 创建或加入房间时，该目录会自动创建，列表内文件由同步程序管理，无需手动操作。
- 在「设置」中可查看各房间目录的占用情况并清空缓存，或直接打开 `SyncFolder` 根目录。
- 注意：接收投递的文件（Pro，Linux 端点击「接收」）会单独询问保存位置，与上述同步目录无关。

## 五、开始同步

- 首次同步会进行全量比对，之后采用增量对齐，仅传输变动部分；两版均支持此机制。
- 传输中断时自动断点续传（最多尝试 3 次），无需从头开始。
- 数据路径因版本而异：标准版经主机转发；Pro 为端到端直连（mesh），主机离线不影响已有设备间的同步。

## 六、端列表与昵称（Pro）

Pro 的端列表以**昵称**取代 IP 显示，便于在多人房间中辨认设备：

- 昵称由该端 `end_id` 稳定派生（如 `青狐·3f2a`）：**同一端在任何设备上都是同一昵称**。
- 昵称随界面语言本地化：中文显示 `青狐·3f2a`，English 显示 `Teal Fox·3f2a`。
- 尾缀 4 位取自该端 `end_id` 前缀，用于区分昵称恰好相同、实为不同端的设备。

## 七、常用操作

| 操作 | 说明 | 适用版本 |
| --- | --- | --- |
| 同步列表文件添加 | 拖拽文件至同步界面列表区域，文件将自动开始同步 | 标准版 / Pro |
| 跨设备复制粘贴 | 在设备 A 复制（Ctrl+C），在设备 B 粘贴（Ctrl+V） | Pro |
| 私信 | 向指定端私发文本或文件，不经主机中转 | Pro |
| 快捷添加 | 将文件拖到顶部工具条，快速加入同步列表 | 标准版 / Pro |
| 收集模式 | 连接端单向提交共享，不反向广播到其它设备 | Pro |
| 读写权限 | 按设备授予读写或只读权限 | Pro |

## 八、遇到问题

- 主机离线、多端不同步、投递失败等问题的排查方法，见[常见问题 FAQ](FAQ) 与[疑难排查](Troubleshooting)。

---

# Getting Started (English)

This page covers installing LANSyncBox, setting up a room, and performing your first sync. Standard and Pro share the same installation process; edition-specific features are noted where applicable.

## 1. Installation

Supported on Windows and Linux.

- **Windows**: open Microsoft Store, search for `LANSyncBox Pro`, and click Install.
- **GitHub Releases**: visit <https://github.com/LisseldeE/LANSyncBox/blob/pro/downloadwizard/en.md>, download the installer for your platform, and follow the on-screen instructions.

## 2. Create a Room

1. Launch the app on any device and click "Create Room".
2. A room number is generated; share it with the other devices.
3. This device becomes the room host and handles room management and member guidance. Note that the data path differs by edition: Standard forwards file data through the host; Pro transfers directly end-to-end, never through the host.

## 3. Join a Room

1. On another device, click "Join Room".
2. Enter the room number and wait for the connection to be established; you may also pick a previously joined room from the history list.
3. If the host is offline: Pro connected ends enter silent standby and probe the host every 10 seconds, keeping the read-only permission last issued by the host; Standard cannot continue syncing while the host is offline, since its data flows through the host.

## 4. Sync Folder

- The sync folder is fixed by the program; no manual selection is required. It lives under your home directory: `LANSyncBox/SyncFolder/<room-number>` (on Windows, `C:\Users\<username>\LANSyncBox\SyncFolder\<room-number>`; on Linux, `~/LANSyncBox/SyncFolder/<room-number>`).
- The folder is created automatically when you create or join a room. Files in the folder are managed by the sync program, and should not be manually modified.
- In Settings you can view the size of each room folder, clear its cache, or open the `SyncFolder` root directly.
- Note: received delivery files (Pro, via "Receive" on Linux) prompt for a separate save location, unrelated to the sync folder above.

## 5. Start Syncing

- The first sync performs a full comparison; afterwards, incremental alignment transfers only the changed parts. Both editions support this.
- Interrupted transfers automatically resume with a breakpoint (up to 3 attempts), without starting over.
- The data path differs by edition: Standard forwards data through the host; Pro uses end-to-end mesh links, so an offline host does not affect syncing between existing devices.

## 6. Endpoint List & Nicknames (Pro)

Pro's endpoint list shows a **nickname** instead of the IP, making devices easy to tell apart in a crowded room:

- The nickname is derived deterministically from that end's `end_id` (e.g. `青狐·3f2a`): **the same end has the same nickname on every device**.
- Nicknames localize with the UI language: Chinese shows `青狐·3f2a`, English shows `Teal Fox·3f2a`.
- The 4-character suffix comes from that end's `end_id` prefix, distinguishing devices whose nicknames happen to match.

## 7. Common Operations

| Operation | Description | Edition |
| --- | --- | --- |
| Add file to sync list | Drag a file onto the sync list area to start syncing it | Standard / Pro |
| Cross-device copy & paste | Copy (Ctrl+C) on device A, paste (Ctrl+V) on device B | Pro |
| Private chat | Send text or files privately to a specific end, never relayed by the host | Pro |
| Quick add | Drag a file onto the top toolbar to add it to the sync list | Standard / Pro |
| Collection mode | Connected clients submit one-way, without broadcasting back to other devices | Pro |
| Permission control | Grant read-write or read-only per device | Pro |

## 8. If Something Goes Wrong

For host-offline behavior, out-of-sync ends, delivery failures, and other issues, see the [FAQ](FAQ) and [Troubleshooting](Troubleshooting) pages.
