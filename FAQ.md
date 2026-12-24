# 常见问题 FAQ

本页汇总使用过程中的高频疑问。

## 一、安装与版本

**支持哪些操作系统？**
Windows（x64）、Linux（x64）与 macOS（ARM64，macOS 11 及以上）。

**需要付费吗？**
不需要。本项目免费、开源，使用 GNU GPL v3 许可证。

**需要管理员权限运行吗？需要设置开机自启吗？**
普通用户权限即可运行；程序不提供开机自启。

## 二、房间与连接

**如何创建和加入房间？**
见[快速上手](Getting-Started)。

**房间可以设置密码吗？**
可以，密码为可选项。创建房间时可填写密码，其他设备加入时会要求输入。密码属于房间属性，与主机无关：主机重新回到自己创建的房间时同样需要验证密码。密码仅用于加入房间时的身份验证，不用于数据加密。

**扫描不到房间、无法加入怎么办？**
局域网环境可能受多级路由器、AP 隔离等限制，导致部分网络下无法扫描到房间或无法加入。遇到该情况请依次确认：两端设备连接在同一路由器 / 同一局域网；房间里至少有一台设备在线（所有设备都退出后，房间不会被扫描到）；防火墙已放行本程序所需通信（首次运行时若弹出防火墙提示，请选择允许）。如遇此类情况可尝试手动指定IP。加入过的房间号会保留在历史记录中，若曾手动指定 IP 成功连接，该 IP 也会一并保留，便于再次加入。若房间列表中出现灰色指示条并标注「不可加入」，说明对方同步逻辑版本与本机不同，升级后即可加入。

**主机离线后会怎样？**
连接端进入静默待机，每 10 秒自动回探主机，并保持主机下发的权限档位（按端覆盖优先，其次新端默认档位），已连接设备间的数据面直连不受影响。

**加入房间时被拒绝？**
通常为同步逻辑版本号或密码不匹配。请将各端升级至同一最新版本后重试。

**一个房间能接入多少台设备？**
不设硬性上限，实际可用规模取决于局域网带宽与设备性能。

**手机可以访问房间文件吗？**
可以。手机与电脑连接同一 Wi-Fi（不要使用访客网络），在电脑端打开房间的手机访问入口，扫描屏幕上的二维码即可用浏览器浏览、下载、上传、新建、移动、改名与删除文件，操作会实时同步到房间内其他设备。详见[快速上手](Getting-Started)。

## 三、同步

**同步的是哪个目录？**
同步目录位于「缓存位置」下的 `SyncFolder/<房间号>`。缓存位置默认是用户主目录下的 `LANSyncBox`（Windows 为 `C:\Users\<用户名>\LANSyncBox`，Linux 与 macOS 为 `~/LANSyncBox`），也可在首次启动向导或「设置 → 缓存 → 缓存位置」中改为所选目录下的 `LANSyncBox_Files`。同步目录会随创建或加入房间自动创建，无需手动选择。

**在一台设备上删除文件，会同步到其它设备吗？**
会。删除操作会传播到同房间的其它设备，各端对应文件一并删除，请谨慎操作。

**传输是否加密？**
加密。自 R1.2.2.0 起，全部 TCP 链路（房间控制、端间直连、文件传输、私信）均为 TLS 1.2 及以上加密，握手失败直接断开、不回退明文。设备使用自签证书并以 TOFU 指纹固定，每条连接另做私钥签名校验；房间密码仍只用于加入验证。

**有文件大小限制吗？**
程序未设置硬性大小上限，实际传输能力受磁盘空间与网络带宽影响。

**传输中断了怎么办？**
自动断点续传，无需从头开始（最多尝试 3 次）。

**多台设备同时修改同一个文件会怎样？**
依据版本向量、逻辑时钟、时间戳、设备标识进行分层仲裁，最终各端收敛为一致状态，不丢文件、不重复。

## 四、投递与剪贴板

**投递需要满足什么条件？**
需在同一房间，且接收端在线。接收端离线时无法送达。

**在一台设备复制文本，另一端怎么获取？**
文本会被写入各端系统剪贴板，直接在目标设备的任意位置粘贴即可（Windows / Linux 为 `Ctrl+V`，macOS 为 `Cmd+V`）。

**复制图片或文件呢？**
图片、文件等内容通过胶囊栏投递传输，Windows 系统可在需要接收的位置按下 `Ctrl+V` 快捷键执行接收；Linux 与 macOS 则在胶囊栏中点击接收按钮，选择保存位置完成文件接收。

**粘贴没有反应？**
请确认接收端在线、与发送端处于同一房间，且投递已完成。

## 五、缓存与数据清理

**「缓存」指的是什么？**
指 `SyncFolder` 下各房间的同步目录，即已同步文件在本机的存放位置。

**缓存位置里都有什么？**
缓存位置下包含 `SyncFolder`（各房间的同步目录）、`db`（房间状态库）、`updates`（更新安装包缓存）与 `web-cache`（网页上传临时缓存）；清空某个房间的缓存只删除该房间的同步目录与状态库。

**缓存位置可以更换吗？**
可以。打开「设置 → 缓存」，点击右上角「缓存位置」，选择默认或自定义目录后继续。已有缓存会自动迁移到新位置，迁移期间请勿关闭程序；目标目录需为空或尚不存在，空间不足或不可写时不会开始迁移，中途失败会自动回滚并保留原数据。

**清空缓存会有什么影响？**
会删除该房间目录及其中的文件，操作不可撤销，请确认后再执行。清空后该房间的文件需重新同步获取。

## 六、公告与提示音

**新公告会显示在哪里？**
新公告会显示在主界面的公告入口与屏幕顶部胶囊通知栏中，点击公告入口可查看完整内容。可在「设置 → 系统」中关闭「接收推送公告」以完全停止拉取公告，或关闭「新公告通过胶囊栏显示」仅保留主界面公告入口。

**收到公告、投递或私信时有提示音，怎么关闭？**
公告提示音与私信提示音可在「设置 → 系统」中分别关闭；投递提示音可在「设置 → 投递」或同步界面的投递设置面板中关闭。同类提示音带约 1 秒冷却，连续触发不会连续响铃。

## 七、其他

**如何切换界面语言？**
使用主界面的语言切换按钮，切换结果会持久保存。

**在哪里反馈问题或建议？**
请前往 <https://github.com/LisseldeE/LANSyncBox/issues> 提交，或联系开发者邮箱 <lisselde@outlook.com>。

---

# FAQ (English)

This page collects frequently asked questions.

## 1. Installation

**Which operating systems are supported?**
Windows (x64), Linux (x64), and macOS (ARM64, macOS 11 or later).

**Is it paid?**
No. This project is free and open source under the GNU GPL v3 license.

**Does it require administrator rights or auto-start on boot?**
It runs with normal user privileges; there is no auto-start on boot.

## 2. Rooms and Connections

**How do I create and join a room?**
See [Getting Started](Getting-Started).

**Can a room have a password?**
Yes, the password is optional. You may set one when creating a room, and other devices will be asked for it when joining. The password is a room attribute unrelated to the host: the host itself must also verify the password when returning to its own room. The password is used only to authenticate the join request, not for data encryption.

**The room cannot be discovered, or joining fails. What should I do?**
A LAN environment may be limited by multi-level routers, AP isolation, and similar conditions, so in some networks the room cannot be discovered or joined. In that case, check the following in order: both devices are connected to the same router / same LAN; at least one device in the room is online (once all devices exit, the room cannot be discovered); the firewall allows the program's traffic (if a firewall prompt appears on first run, choose Allow). If the problem persists, try manually specifying the IP address of the other device. Rooms you have joined are kept in the history list; if you once connected by manually specifying an IP, that IP is kept as well for easier re-joining. A room shown with a grey bar and "Not joinable" means its sync logic version differs from yours; upgrade to join it.

**What happens when the host goes offline?**
Connected ends enter silent standby, probe the host every 10 seconds, and keep the permission level issued by the host (per-end override first, then the new-end default), while direct data-plane links between connected devices stay unaffected.

**Joining is rejected. Why?**
Usually a sync logic version mismatch or password version mismatch. Upgrade all devices to the same latest version and retry.

**How many devices can one room hold?**
There is no hard limit; the practical scale depends on LAN bandwidth and device performance.

**Can a phone access the room's files?**
Yes. Connect the phone and the computer to the same Wi-Fi network (not a guest network), open the room's mobile-access entry on the computer, and scan the QR code on screen; you can then browse, download, upload, create, move, rename, and delete files in the browser, and changes sync to the other devices in the room in real time. See [Getting Started](Getting-Started).

## 3. Sync

**Which folder is synced?**
The sync folder is the `SyncFolder/<room-number>` folder under your cache location. The cache location defaults to `LANSyncBox` under your home directory (on Windows, `C:\Users\<username>\LANSyncBox`; on Linux and macOS, `~/LANSyncBox`), and can be changed to `LANSyncBox_Files` under any folder you choose via the first-launch wizard or Settings → Cache → Cache location. The sync folder is created automatically when you create or join a room; no manual selection is needed.

**If I delete a file on one device, will it be deleted on the others?**
Yes. Deletions propagate to the other devices in the same room, and the file is removed on each of them. Please be careful.

**Is the transfer encrypted?**
Yes. Since R1.2.2.0 every TCP link (room control, peer-to-peer, file transfer, and private chat) is encrypted with TLS 1.2 or above; a failed handshake is dropped and never downgraded to plaintext. Devices use self-signed certificates pinned by TOFU fingerprint, and each connection additionally verifies a private-key signature. The room password is still used only for join verification.

**Is there a file size limit?**
There is no hard size limit in the program; practical capability depends on disk space and network bandwidth.

**What if a transfer is interrupted?**
It resumes automatically without starting over (up to 3 attempts).

**What happens when several devices modify the same file at once?**
Layered arbitration runs through version vectors, logical clocks, timestamps, and device identifiers; all ends eventually converge to a consistent state, with nothing lost or duplicated.

## 4. Delivery and Clipboard

**What are the requirements for delivery?**
Same room, and the receiving device must be online. It cannot be delivered while the receiver is offline.

**I copied text on one device — how do I get it on another?**
The text is written to the system clipboard on each device; simply paste anywhere on the target device (Ctrl+V on Windows / Linux, Cmd+V on macOS).

**What about images or files?**
Images, files, and other content are transferred via the capsule bar. On Windows, press `Ctrl+V` at the desired destination to receive them; on Linux and macOS, click the receive button in the capsule bar and select a save location.

**Pasting does nothing. Why?**
Check that the receiver is online, in the same room as the sender, and that the delivery has completed.

## 5. Cache and Data Cleanup

**What does "cache" refer to?**
It refers to the per-room sync folders under `SyncFolder` — that is, where synced files are stored locally.

**What is inside the cache location?**
The cache location holds `SyncFolder` (per-room sync folders), `db` (room state databases), `updates` (installer cache), and `web-cache` (temporary web upload cache). Clearing a room's cache deletes only that room's sync folder and state database.

**Can the cache location be changed?**
Yes. Open Settings → Cache and click "Cache location" at the top right, then choose Default or a custom folder and continue. Existing cache is migrated automatically; keep the app open during migration. The target folder must be empty or not exist yet; if space is insufficient or the target is not writable the migration does not start, and a failure midway rolls back and keeps the original data.

**What happens if I clear the cache?**
It deletes that room's folder and its files. The action is irreversible, so confirm before proceeding; the room's files will need to be re-synced afterwards.

## 6. Announcements and Sounds

**Where do new announcements appear?**
New announcements appear in the main-window announcement entry and in the capsule notification bar at the top of the screen; click the announcement entry to view the full text. You can turn off "Receive announcements" in Settings → System to stop fetching announcements entirely, or turn off "Show new announcements in the capsule bar" to keep only the main-window announcement entry.

**Announcements, deliveries, or private messages play a sound — how do I turn it off?**
Announcement sound and chat sound can each be turned off in Settings → System; delivery sound can be turned off in Settings → Delivery or in the delivery settings panel on the sync screen. Each sound type has a short cooldown (~1 second) so repeated events do not ring continuously.

## 7. Miscellaneous

**How do I switch the interface language?**
Use the language toggle on the main screen; the choice is persisted.

**Where can I report issues or suggestions?**
Submit at <https://github.com/LisseldeE/LANSyncBox/issues> or contact the developer at <lisselde@outlook.com>.  
