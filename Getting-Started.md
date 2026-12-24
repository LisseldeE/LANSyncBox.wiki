# 快速上手

本文介绍 LANSyncBox 的安装、建群与首次同步流程。

## 一、安装

支持 Windows（x64）、Linux（x64）与 macOS（ARM64，macOS 11 及以上）三个平台。

- **Windows**：下载 `LANSyncBox_Setup.exe` 运行安装，或在微软应用商店搜索 `LANSyncBox` 点击安装。首次运行若出现防火墙提示，请选择允许，否则同房间设备可能找不到这台机器。
- **Linux**：下载 `.deb` 安装包后执行 `sudo apt install -y ./lansyncbox_*.deb`。
- **macOS（Apple Silicon）**：下载 `LANSyncBox_arm64.dmg`，将 `LANSyncBox.app` 拖入「应用程序」。应用未经 Apple 签名与公证，首次启动会被系统拦截，请右键点击应用选择「打开」，或前往「系统设置 → 隐私与安全性」点击「仍要打开」。
- **GitHub Releases**：访问 <https://github.com/LisseldeE/LANSyncBox/blob/main/downloadwizard/zh_cn.md>，下载对应平台安装包，按提示完成安装。

## 二、创建房间

首次启动会先进入「缓存文件位置」向导，选择默认或自定义位置后进入主界面（详见第四节）。

1. 在任一设备上启动应用，点击「创建房间」。
2. 生成房间号，将其告知其它设备。
3. 该设备即成为房间主机，负责房间管理与成员引导。

## 三、加入房间

1. 在另一台设备上点击「加入房间」。
2. 输入房间号，等待连接建立；也可从历史房间列表中选择曾加入过的房间。
3. 若主机离线：连接端进入静默待机，每 10 秒自动回探主机，期间保持主机下发的权限档位（按端覆盖优先，其次新端默认档位）；已连接设备间的同步不受影响。
4. 若房间列表中出现灰色指示条并标注「不可加入」，说明对方同步逻辑版本与本机不同，将各端升级到同一版本后即可加入。

## 四、缓存位置与同步目录

- 首次启动（含升级到 R1.2.7.0 后的首次启动）会先出现「缓存文件位置」向导，选择缓存保存在哪里：
  - **默认**：用户主目录下的 `LANSyncBox`（Windows 为 `C:\Users\<用户名>\LANSyncBox`，Linux / macOS 为 `~/LANSyncBox`）。
  - **自定义**：在你选择的目录下创建 `LANSyncBox_Files`（如 `D:\LANSyncBox_Files`），适合把缓存放到空间更大的磁盘。
- 同步目录位于缓存位置下的 `SyncFolder/<房间号>`，创建或加入房间时自动创建，无需手动选择。
- 同步文件、各房间状态库（`db`）、更新缓存与网页上传缓存都统一存放在缓存位置下。
- 之后如需更换：打开「设置 → 缓存」，点击右上角「缓存位置」，重新选择默认或自定义。已有缓存会在确认后自动迁移到新位置，迁移期间请勿关闭程序。
- 目标目录需为空或尚不存在，且不能选择当前数据目录（或当前缓存目录）及其子目录；空间不足或目标不可写时迁移不会开始，中途失败会自动回滚并保留原数据。
- 在「设置 → 缓存」中还可查看各房间目录与新缓存位置的占用情况并清空缓存，或直接打开 `SyncFolder` 根目录。
- 注意：接收投递的文件（Linux 端点击「接收」）会单独询问保存位置，与上述同步目录无关。

## 五、开始同步

- 首次同步会进行全量比对，之后采用增量对齐，仅传输变动部分。
- 传输中断时自动断点续传（最多尝试 3 次），无需从头开始。
- 数据路径为端到端直连（mesh），主机离线不影响已有设备间的同步。

## 六、端列表与昵称

端列表以**昵称**取代 IP 显示，便于在多人房间中辨认设备：

- 昵称由该端 `end_id` 稳定派生（如 `青狐·3f2a`）：**同一端在任何设备上都是同一昵称**。
- 昵称随界面语言本地化：中文显示 `青狐·3f2a`，English 显示 `Teal Fox·3f2a`。
- 尾缀 4 位取自该端 `end_id` 前缀，用于区分昵称恰好相同、实为不同端的设备。
- 主机「权限管理」面板同样以昵称显示各端，悬浮可查看对应 IP。

## 七、手机访问

手机无需安装客户端，用浏览器即可管理房间文件：

1. 确认手机与电脑连在同一个 Wi-Fi，不要使用访客网络。
2. 在电脑端打开房间的手机访问入口，屏幕上出现二维码。
3. 用手机扫码进入房间，即可浏览文件列表。

进入后可以下载、上传、新建、移动、改名与删除文件，操作会实时同步到房间内其他设备。

> 打不开时，先确认两端在同一网段，再检查路由器是否开启了 AP 隔离。

## 八、常用操作

| 操作 | 说明 |
| --- | --- |
| 同步列表文件添加 | 拖拽文件至同步界面列表区域，文件将自动开始同步 |
| 跨设备复制粘贴 | 在设备 A 复制，在设备 B 粘贴（Windows / Linux 为 `Ctrl+C` / `Ctrl+V`，macOS 为 `Cmd+C` / `Cmd+V`） |
| 私信 | 向指定端私发文本或文件，不经主机中转 |
| 快捷添加 | 将文件拖到屏幕顶部居中区域，通过快捷添加胶囊快速加入同步列表 |
| 收集模式 | 连接端单向提交共享，不反向广播到其它设备 |
| 读写权限 | 按设备授予读写或只读权限 |
| 公告与提示音 | 新公告在主界面公告入口与顶部胶囊栏提示；公告、投递、私信提示音可在设置中分别关闭 |

## 九、遇到问题

- 主机离线、多端不同步、投递失败等问题的排查方法，见[常见问题 FAQ](FAQ) 与[疑难排查](Troubleshooting)。

---

# Getting Started (English)

This page covers installing LANSyncBox, setting up a room, and performing your first sync.

## 1. Installation

Supported on Windows (x64), Linux (x64), and macOS (ARM64, macOS 11 or later).

- **Windows**: download and run the `LANSyncBox_Setup.exe` installer, or open Microsoft Store, search for `LANSyncBox`, and click Install. If a firewall prompt appears on first run, choose Allow; otherwise other devices in the room may not find this machine.
- **Linux**: download the `.deb` package and run `sudo apt install -y ./lansyncbox_*.deb`.
- **macOS (Apple Silicon)**: download `LANSyncBox_arm64.dmg` and drag `LANSyncBox.app` into Applications. The app is not signed or notarized by Apple, so the first launch is blocked — right-click the app and choose Open, or go to System Settings → Privacy & Security and click "Open Anyway".
- **GitHub Releases**: visit <https://github.com/LisseldeE/LANSyncBox/blob/main/downloadwizard/en.md>, download the installer for your platform, and follow the on-screen instructions.

## 2. Create a Room

On first launch a "Cache Location" wizard appears; choose Default or Custom and the main window opens (see section 4).

1. Launch the app on any device and click "Create Room".
2. A room number is generated; share it with the other devices.
3. This device becomes the room host and handles room management and member guidance.

## 3. Join a Room

1. On another device, click "Join Room".
2. Enter the room number and wait for the connection to be established; you may also pick a previously joined room from the history list.
3. If the host is offline: connected ends enter silent standby and probe the host every 10 seconds, keeping the permission level issued by the host (per-end override first, then the new-end default); syncing between connected devices is unaffected.
4. If a room appears with a grey bar and "Not joinable" in the list, its sync logic version differs from yours; upgrade all devices to the same version to join.

## 4. Cache Location and Sync Folder

- On first launch (including the first launch after upgrading to R1.2.7.0), a "Cache Location" wizard appears first, letting you choose where the cache is stored:
  - **Default**: `LANSyncBox` under your home directory (on Windows, `C:\Users\<username>\LANSyncBox`; on Linux and macOS, `~/LANSyncBox`).
  - **Custom**: creates `LANSyncBox_Files` under the folder you pick (e.g. `D:\LANSyncBox_Files`), handy for putting the cache on a larger disk.
- The sync folder lives under the cache location as `SyncFolder/<room-number>`; it is created automatically when you create or join a room, with no manual selection.
- Synced files, per-room state databases (`db`), the update cache, and the web upload cache all live under the cache location.
- To change it later: open Settings → Cache and click "Cache location" at the top right, then choose Default or Custom again. Existing cache is migrated automatically after you confirm; keep the app open during migration.
- The target folder must be empty or not exist yet, and cannot be the current data folder (or current cache folder) or a subfolder of either; if space is insufficient or the target is not writable the migration does not start, and a failure midway rolls back and keeps the original data.
- Settings → Cache also shows the size of each room folder and of the new cache location, lets you clear a room's cache, and can open the `SyncFolder` root directly.
- Note: received delivery files (via "Receive" on Linux) prompt for a separate save location, unrelated to the sync folder above.

## 5. Start Syncing

- The first sync performs a full comparison; afterwards, incremental alignment transfers only the changed parts.
- Interrupted transfers automatically resume with a breakpoint (up to 3 attempts), without starting over.
- Data flows directly end-to-end (mesh), so an offline host does not affect syncing between existing devices.

## 6. Endpoint List & Nicknames

The endpoint list shows a **nickname** instead of the IP, making devices easy to tell apart in a crowded room:

- The nickname is derived deterministically from that end's `end_id` (e.g. `青狐·3f2a`): **the same end has the same nickname on every device**.
- Nicknames localize with the UI language: Chinese shows `青狐·3f2a`, English shows `Teal Fox·3f2a`.
- The 4-character suffix comes from that end's `end_id` prefix, distinguishing devices whose nicknames happen to match.
- The host's "Permissions" panel also shows nicknames; hover to see the matching IP.

## 7. Mobile Access

No client install is needed on the phone — use a browser to manage the room's files:

1. Make sure the phone and the computer are on the same Wi-Fi network (not a guest network).
2. On the computer, open the room's mobile-access entry; a QR code appears on screen.
3. Scan the code with the phone to enter the room and browse the file list.

Once in, you can download, upload, create, move, rename, and delete files; changes sync to the other devices in the room in real time.

> If it does not open, first make sure both devices are on the same subnet, then check whether the router has AP isolation enabled.

## 8. Common Operations

| Operation | Description |
| --- | --- |
| Add file to sync list | Drag a file onto the sync list area to start syncing it |
| Cross-device copy & paste | Copy on device A, paste on device B (Ctrl+C / Ctrl+V on Windows / Linux, Cmd+C / Cmd+V on macOS) |
| Private chat | Send text or files privately to a specific end, never relayed by the host |
| Quick add | Drag a file onto the top-center area of the screen and use the quick-add capsule to add it to the sync list |
| Collection mode | Connected clients submit one-way, without broadcasting back to other devices |
| Permission control | Grant read-write or read-only per device |
| Announcements & sounds | New announcements appear in the main-window entry and the top capsule bar; announcement, delivery, and chat sounds can each be turned off in Settings |

## 9. If Something Goes Wrong

For host-offline behavior, out-of-sync ends, delivery failures, and other issues, see the [FAQ](FAQ) and [Troubleshooting](Troubleshooting) pages.
