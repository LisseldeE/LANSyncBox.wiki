# LANSyncBox

局域网文件实时同步工具：多台设备在同一局域网内，实现目录实时同步、剪贴板互通与文件投递，数据端到端直连，不经过任何中转服务器。

> 版本说明：LANSyncBox 标准版与 Pro 版已于 R1.2.2.0 合并为单一版本，此后仅维护 LANSyncBox 一个版本，不再区分标准版 / Pro 版。

> 文档更新：本文档内容已同步至 R1.2.8.0 版本。

> **官方网站：[lansyncbox.com](https://lansyncbox.com)** —— 产品介绍、功能亮点与最新版本下载。

- 产品介绍与下载入口，请见[官网](https://lansyncbox.com)或仓库 README。
- 本文档为项目 Wiki，按用途分为「使用手册」与「开发者」两部分。

## 目录

### 使用手册

| 页面 | 内容 |
| --- | --- |
| [快速上手](Getting-Started) | 安装、创建房间、加入房间、同步目录、手机访问与首次同步 |
| [常见问题 FAQ](FAQ) | 高频疑问的解答 |
| [疑难排查](Troubleshooting) | 多端不同步、文件异常、主机离线、网络分区等问题的排查方法 |
| [投递与收集](Delivery-Collection) | 跨设备复制粘贴、收集模式与读写权限的使用说明 |
| [私信](Chat) | 房间内向指定端私发文本与文件 |
| [断点续传](Resume) | 传输中断的恢复机制与临时文件说明 |

### 开发者

| 页面 | 内容 |
| --- | --- |
| [技术栈](Tech-Stack) | 语言、UI、网络、平台与许可 |
| [架构说明](Architecture) | 管理面与数据面的双平面设计 |
| [同步逻辑](Sync-Logic) | 冲突仲裁、版本化拉取槽、字节裁决、删除墓碑与对账兜底 |
| [协议文档](Protocol) | 控制帧与文件传输帧定义 |

## 高频问题

- **同步文件存在哪里**：默认位于用户主目录的 `LANSyncBox/SyncFolder/<房间号>`；首次启动可选择自定义缓存位置（`<所选目录>/LANSyncBox_Files`），之后也能在「设置 → 缓存 → 缓存位置」更换并自动迁移。
- **主机离线时的行为**：连接端进入静默待机（每 10 秒回探主机），数据面 mesh 直连不受影响，并保持主机下发的权限档位（按端覆盖优先，其次新端默认档位）。
- **多端同时修改同一文件**：依据版本向量、逻辑时钟、时间戳、设备标识四层仲裁，最终收敛一致，不丢不重。
- **投递显示「已取消」**：接收端主动取消属于显式握手，为正常行为，并非网络故障。
- **已删除文件在其他设备复活**：删除操作采用墓碑裁决，不会被对账流程重新拉取。
- **同步中断后的恢复**：保留临时文件并携带偏移量重连续传（最多 3 次），无需从头开始。
- **加入房间被拒绝**：通常为同步逻辑版本号不匹配所致，请升级至最新版本。
- **公告与提示音**：新公告会显示在主界面公告入口与屏幕顶部胶囊栏，可在「设置 → 系统」中关闭「接收推送公告」或「新公告通过胶囊栏显示」；公告提示音、私信提示音在「设置 → 系统」关闭，投递提示音在「设置 → 投递」或同步界面投递设置中关闭。

详细解答见 [常见问题 FAQ](FAQ)。

## 技术栈

| 项 | 内容 |
| --- | --- |
| 语言 | Python 3 |
| UI | PySide6（Qt） |
| 网络 | 原生 socket（TCP）全链路 TLS 1.2+ 加密，多线程收发；数据面为全 mesh 端到端 TCP 直连，管理面以主机为中心 |
| 传输 | 自研协议，分块流式传输并支持断点续传；文件数据端到端直传，不经主机转发 |
| 平台 | Windows（x64）/ Linux（x64）/ macOS（ARM64） |
| 许可 | GNU GPL v3，免费开源 |

---

# LANSyncBox (English)

A real-time LAN file synchronization tool. Devices on the same local network can keep folders in sync, share clipboard content, and deliver files to one another, with data transferred directly end-to-end, never through a relay server.

> Version note: the LANSyncBox Standard and Pro editions were merged into a single edition in R1.2.2.0; only LANSyncBox is maintained from then on, with no Standard / Pro split.

> Documentation: the content of this documentation is in sync with release R1.2.8.0.

> **Official website: [lansyncbox.com](https://lansyncbox.com)** — product overview, highlights, and the latest downloads.

- For the product introduction and download links, see the [official website](https://lansyncbox.com) or the repository README.
- This documentation is the project Wiki, organized into two parts: "User Guide" and "Developer".

## Contents

### User Guide

| Page | Content |
| --- | --- |
| [Getting Started](Getting-Started) | Installation, creating a room, joining a room, the sync folder, mobile access, and first sync |
| [FAQ](FAQ) | Answers to frequently asked questions |
| [Troubleshooting](Troubleshooting) | Resolving out-of-sync ends, file anomalies, host offline, and network partitions |
| [Delivery & Collection](Delivery-Collection) | Cross-device copy and paste, collection mode, and permission control |
| [Private Chat](Chat) | Private text and file messages to a specific end within a room |
| [Resume](Resume) | Recovery from interrupted transfers and temporary-file notes |

### Developer

| Page | Content |
| --- | --- |
| [Tech Stack](Tech-Stack) | Language, UI, network, platforms, and license |
| [Architecture](Architecture) | Dual-plane design: management plane and data plane |
| [Sync Logic](Sync-Logic) | Conflict arbitration, versioned pull slots, byte arbitration, tombstones, and reconcile fallback |
| [Protocol](Protocol) | Control frames and file-transfer frame definitions |

## Frequently Asked Questions

- **Where synced files are stored**: by default `LANSyncBox/SyncFolder/<room-number>` under your home directory; on first launch you can pick a custom cache location (`<chosen folder>/LANSyncBox_Files`), and it can be changed later in Settings → Cache → Cache location with automatic migration.
- **Behavior when the host is offline**: connected ends enter silent standby (probing the host every 10 seconds), data-plane mesh links stay unaffected, and they keep the permission level issued by the host (per-end override first, then the new-end default).
- **Multiple devices modify the same file**: arbitration runs through version vectors, logical clocks, timestamps, and device identifiers; the state converges without loss or duplication.
- **Delivery shows "Cancelled"**: an explicit cancellation by the receiver is normal behavior, not a network failure.
- **A deleted file resurrects on other devices**: deletions are handled with tombstones and are never pulled back by reconciliation.
- **Recovery from an interrupted sync**: the temporary file is kept and transfer resumes with an offset (up to 3 attempts), without starting over.
- **Join requests are rejected**: usually caused by a mismatch in the sync logic version; please upgrade to the latest release.
- **Announcements and sounds**: new announcements appear in the main-window announcement entry and the top capsule bar; turn off "Receive announcements" or "Show new announcements in the capsule bar" in Settings → System. Announcement and chat sounds are toggled in Settings → System, while delivery sound is toggled in Settings → Delivery or the delivery settings panel on the sync screen.

See the [FAQ](FAQ) for detailed answers.

## Tech Stack

| Item | Value |
| --- | --- |
| Language | Python 3 |
| UI | PySide6 (Qt) |
| Network | Raw sockets (TCP) with full-link TLS 1.2+ encryption and multi-threaded I/O; full-mesh end-to-end TCP data plane with a host-centered management plane |
| Transfer | Custom protocol with chunked streaming and resume; file data flows directly end-to-end, never through the host |
| Platforms | Windows (x64) / Linux (x64) / macOS (ARM64) |
| License | GNU GPL v3, free and open source |
