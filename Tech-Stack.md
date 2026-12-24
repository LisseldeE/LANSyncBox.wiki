# 技术栈

本文面向开发者，介绍 LANSyncBox 的技术选型、代码结构、模块接口与调用方式。用户使用相关内容请见[首页](Home)。

## 一、技术选型

| 方面 | 选型 |
| --- | --- |
| 语言 | Python 3 |
| 界面 | PySide6（Qt 6），全自绘控件 |
| 剪贴板监听 | 各平台统一用 Qt 剪贴板接口（`QClipboard.dataChanged` + 内容哈希防回环） |
| 网络 | 原生 socket（TCP），多线程 + 阻塞 I/O |
| 传输加密 | 全链路 TLS 1.2+（自签证书 + TOFU 指纹固定 + 每连接签名） |
| 传输协议 | 自研二进制协议（见[协议](Protocol)） |

## 二、架构分层

LANSyncBox 分**管理面**与**数据面**两个平面：

- **管理面（主机中心）**：房间创建/加入、成员引导、剪贴板文本广播、公告。
- **数据面（mesh 直连）**：文件/图片投递与同步数据端到端 TCP 直连，不经主机。

详见[架构](Architecture)与[同步逻辑](Sync-Logic)。

## 三、代码结构

> 代码结构如下：

```text
LANSyncBox/
├── LANSyncBox.py              # 程序入口
├── config.py                  # 全局配置与常量
├── i18n.py                    # 中英文国际化
│
├── network/                   # 网络层
│   ├── protocol.py            # 消息类型枚举 + 协议编解码
│   ├── server.py              # 管理面主机 SyncServer
│   ├── client.py              # 连接端 SyncClient
│   ├── mesh.py                # 数据面 MeshManager（端间直连）
│   ├── discovery.py           # 局域网发现与去重
│   ├── tls_transport.py       # 全链路 TLS 传输层（自签证书、TLS 1.2+、不回退明文）
│   ├── identity.py            # 设备身份校验（TOFU 指纹固定 + 每连接签名）
│   └── file_provider.py       # 文件端到端服务 FileProvider
│
├── sync/                      # 同步逻辑
│   ├── vector.py              # 版本向量 FileState / 仲裁比较
│   ├── distributor.py         # 变更分发 Distributor（跨通道互斥）
│   ├── file_state_store.py    # 状态存储 FileStateStore（对账）
│   └── file_manager.py        # 文件操作与拉取调度
│
├── ui/                        # 界面层
│   ├── main_window.py         # 主窗口
│   ├── sync_window.py         # 同步界面（含投递胶囊）
│   ├── chat_panel.py          # 私信面板（端到端私聊）
│   ├── capsule_notification.py# 通知胶囊（公告 / 投递）
│   ├── file_list_widget.py    # 文件列表控件
│   ├── perm_dialog.py         # 权限管理对话框
│   ├── drop_zone.py           # 屏幕顶部快捷添加胶囊
│   ├── storage_wizard.py      # 缓存位置向导（首次启动 / 设置页）
│   └── ...                    # 其余对话框与控件
│
├── utils/                     # 工具层
│   ├── clipboard_monitor.py   # 剪贴板监听
│   ├── send_guard.py          # 发送串行化锁
│   ├── transfer_queue.py      # 传输队列
│   ├── clean_queue.py         # 异步清理队列
│   ├── nickname.py            # 端昵称派生（end_id → 可读昵称）
│   ├── sound_effects.py       # 公告 / 投递 / 私信提示音（运行时合成）
│   ├── storage_migration.py   # 缓存位置迁移（SyncFolder / db / updates / web-cache）
│   └── global_hotkey.py       # 全局粘贴热键
```

## 四、模块接口与调用

### 1. config.py —— 全局常量

```python
class Config:
    APP_NAME = "LANSyncBox"
    APP_VERSION = "R1.2.8.0"
    SYNC_LOGIC_VERSION = "26.11C3"   # 连接认证一致性校验依据
    APP_SERIAL = "P2612.WH"
    PLATFORM = 'w'                  # 'w' / 'l' / 'm'，跨平台调试手动切换
    DEFAULT_PORT = 9527
    BUFFER_SIZE = 65536             # 64KB
    MAX_FILE_SIZE = 1GB
    SYNC_INTERVAL = 1.0             # 秒
    MAX_RETRY_COUNT = 3
    RETRY_DELAY = 2.0               # 秒
    ROOM_CODE_LENGTH = 6
    SYNC_FOLDER_NAME = "SyncFolder"
    UPDATE_URL = "https://lansyncbox.com/version/lansyncboxpro"    # 文件名沿用旧名，旧客户端仍按此路径拉取
    ANNOUNCEMENT_URL = "https://lansyncbox.com/announcement/v1"
```

```python
@staticmethod
Config.get_download_wizard_url(language: str) -> str
```

```python
# 缓存根目录：默认 ~/LANSyncBox，自定义为 <所选目录>/LANSyncBox_Files
@staticmethod
Config.get_storage_root_path_only() -> Path   # 只读路径，不创建目录
@staticmethod
Config.get_storage_root() -> Path             # 确保目录存在
@staticmethod
Config.get_sync_folder() -> Path              # 缓存根目录/SyncFolder
@staticmethod
Config.get_updates_dir() -> Path              # 缓存根目录/updates
@staticmethod
Config.get_web_cache_dir() -> Path            # 缓存根目录/web-cache
```

### 2. network/protocol.py —— 消息与编解码

`MessageType` 消息类型（二进制枚举）：

```python
FILE=0x01  DELETE=0x02  AUTH_REQ=0x03  AUTH_RESP=0x04  HEARTBEAT=0x07
FILE_LIST_REQ=0x08  FILE_LIST_RESP=0x09  FILE_REQUEST=0x0A
DIR_CREATE=0x0B  FILE_BEGIN=0x0C  FILE_DATA=0x0D  FILE_END=0x0E
FILE_CANCEL=0x0F  FILE_NOTIFY=0x10  FILE_REQUEST_FORWARD=0x11
SYNC_REQUEST=0x12  SYNC_RESULT=0x13  PING=0x14  PONG=0x15
CLIPBOARD_DATA=0x16  CLIPBOARD_FILES_NOTIFY=0x17
CLIPBOARD_FILE_PULL_REQ=0x18  P2P_FILE_DATA=0x19（预留）
MODE_SWITCH=0x1A  MODE_ACK=0x1B  MODE_REQ=0x1C  MODE_RESP=0x1D
PERM_UPDATE=0x1E  PERM_ACK=0x1F
DISTRIBUTE_SIGNAL=0x20  FILE_STATE_REQ=0x21  FILE_STATE_RESP=0x22
SYNC_PULL_REQ=0x23  END_INFO=0x24  MESH_PEER_LIST=0x25
MESH_PEER_JOIN=0x26  MESH_PEER_LEAVE=0x27  CLIPBOARD_NOTIFY_SIGNAL=0x28
HOST_INFO=0x29  ROOM_PROBE=0x2A  ROOM_PROBE_RESP=0x2B
CLIPBOARD_TEXT_SIGNAL=0x2C  ROOM_PEER_QUERY=0x2D  ROOM_PEER_LIST=0x2E
CHAT_TEXT=0x2F  CHAT_FILE_OFFER=0x30  CHAT_SESSION_CLOSE=0x31
IDENTITY_CHALLENGE=0x32  IDENTITY_PROOF=0x33  IDENTITY_OK=0x34
PERM_POLICY=0x35
```

`Protocol` 全部为静态方法，供网络层直接调用：

```python
class Protocol:
    # 基础
    @staticmethod pack_message(mtype, ...) -> bytes
    @staticmethod unpack_header(data) -> (mtype, content, filename)
    # 文件传输
    @staticmethod create_file_begin_message(...)
    @staticmethod create_file_data_message(...)
    @staticmethod create_file_end_message(...)
    @staticmethod create_file_cancel(...)
    @staticmethod create_file_cancel_for_pull(...)
    # 目录/列表
    @staticmethod create_dir_create_message(...)
    @staticmethod create_file_list_request(...)
    @staticmethod create_file_list_response(...)
    @staticmethod create_file_request(...)
    # 认证与心跳
    @staticmethod create_auth_request(...)
    @staticmethod create_auth_response(...)
    @staticmethod create_heartbeat(...)
    @staticmethod create_ping(...) / create_pong(...)
    # 同步指令
    @staticmethod create_sync_request(...)
    @staticmethod create_sync_result(...)
    # 模式与权限
    @staticmethod create_mode_message(...)
    @staticmethod create_perm_message(...)
    @staticmethod create_perm_policy(...)           # 权限策略快照（默认档位 + 按端覆盖表，JSON）
    # 剪贴板
    @staticmethod create_clipboard_message(...)
    # 去中心化（网状）
    @staticmethod create_files_notify(...)
    @staticmethod create_pull_request(...)          # 含 offset（断点续传）
    @staticmethod create_distribute_signal(...)
    @staticmethod create_file_state_req(...)
    @staticmethod create_file_state_resp(...)
    @staticmethod create_sync_pull_req(...)
    @staticmethod create_end_info(...)
    @staticmethod create_host_info(...)
    @staticmethod create_mesh_peer_list(...)
    @staticmethod create_mesh_peer_join(...)
    @staticmethod create_mesh_peer_leave(...)
```

### 3. network/server.py —— 管理面主机

`SyncServer` 是 Qt QObject，信号驱动 UI 更新：

```python
class SyncServer(QObject):
    client_connected / client_disconnected / client_rejected
    file_receive_progress / file_send_progress / file_forward_progress
    delete_received / rename_received / dir_create_received
    clipboard_received / mode_switched / perm_updated
    sync_link_ready / sync_link_done

    def start(self, port: int = Config.DEFAULT_PORT,
              exclude_port: int | None = None, reuse: bool = False) -> bool
    def stop(self) -> None
```

调用链（组装同步层）：

```python
server = SyncServer(...)
server.start(port=Config.DEFAULT_PORT)   # 内部创建 MeshManager、Distributor、FileStateStore
                                        # 注册信号回调，见 start() 内
```

### 4. network/client.py —— 连接端

```python
class SyncClient(QObject):
    connected / auth_failed / disconnected
    file_received / file_sent / delete_received / rename_received / dir_create_received
    file_list_received / sync_result_received / clipboard_received
    mode_changed / perm_applied / sync_link_ready / sync_link_done

    def connect_to_server(self, host: str, port: int, reset_list: bool = False) -> bool
    def disconnect(self) -> None
```

调用链（连接端接入）：

```python
client = SyncClient(...)
client.connect_to_server(host, port)   # 创建 socket → 设置缓冲区 →
                                       # 发送 AUTH_REQ → 启动接收线程
```

### 5. network/mesh.py —— 数据面直连

```python
class MeshManager(QObject):
    log_message / peer_connected / peer_disconnected / mesh_message

    @property
    def endpoint(self) -> Endpoint           # 本端端点信息（供广播/引导清单）

    def start(self) -> bool
    def stop(self) -> None
    def add_peer(self, ep) -> None
    def remove_peer(self, end_id) -> None
    def bootstrap_peers(self, peer_dicts) -> None   # 由 MESH_PEER_LIST 触发
    def merge_peers(self, peer_dicts) -> None       # gossip/发现入口：并入拨号缓存并刷新主机条目
    def set_host(self, ep) -> None                  # 登记/刷新主机置顶线索（仅管理面认证路径调用）
    def peer_list(self) -> list                     # 置顶主机条目(is_host=True)+当前活跃直连快照
    def send_to_peer(self, end_id, data) -> bool
    def send_to_all(self, data, except_end_id=None) -> int
```

### 6. network/file_provider.py —— 文件端到端服务

```python
class FileProvider(QObject):
    send_progress = Signal(str, str, str, 'qlonglong', 'qlonglong')  # 连接标识, session, 条目, 已发, 总量
    send_finished = Signal(str, str, str, bool)
    send_cancelled = Signal(str, str, str)      # 接收端主动取消（区别于失败）

    CHUNK_SIZE = 64 * 1024
    DEFAULT_START_PORT = 21300
    MAX_SYNC_SESSIONS = 8
    MAX_CONCURRENT_STREAMS = 5
    MAX_RESUME_ATTEMPTS = 3                      # 断点续传上限
    PULL_IDLE_TIMEOUT = 30.0                     # 空闲回收

    def set_deliver_controller(self, controller) -> None   # 注入跨通道互斥表
    def register_session(self, session_id: str, token: str,
                         files: dict, replace_all: bool = True) -> FileSession
    def remove_session(self, session_id) -> None
    def get_session(self, session_id) -> FileSession | None
    def start(self) -> None
    def stop(self) -> None
```

### 7. sync/vector.py —— 版本向量

```python
class FileState:        # 数据类
    name / op_no / state / exists / clock / ts

# 模块级函数
def vv_covers(vv_a, vv_b) -> bool          # a 是否覆盖 b
def merge_vv(vv_a, vv_b) -> dict           # 合并版本向量
def compare_states(a: FileState, b: FileState) -> int   # 四层仲裁入口
```

### 8. sync/distributor.py —— 变更分发

```python
class Distributor(QObject):
    log_message / signal_applied / transfer_cancel_requested
    conflict_pull_requested / files_notify_received

    OP_ADD / OP_DELETE / OP_RENAME / OP_MOVE / OP_DIR_CREATE

    def set_applied_handler(self, cb) -> None
    def set_cancel_handler(self, cb) -> None
    def set_conflict_pull_handler(self, cb) -> None
    def set_log_handler(self, cb) -> None
    def set_files_notify_handler(self, cb) -> None

    def emit(self, op, file, state, ...) -> None      # 本地变更进入网状链路
    def emit_pulled(self, ...) -> None                # 拉取完成后的状态写入
    def remove_state(self, name) -> None
```

调用链（本地文件操作 → 广播）：

```python
distributor.emit(OP_ADD, path, state)   # 生成 DISTRIBUTE_SIGNAL 广播到各直连对端
```

### 9. sync/file_state_store.py —— 状态存储与对账

```python
class FileStateStore(QObject):
    sync_done / file_added / pull_progress / pull_done

    def snapshot(self, ...) -> dict            # 生成 wire 格式快照
    def handle_state_req(self, ...) -> None    # 响应对端 FILE_STATE_REQ，登记 FileProvider 会话
    def handle_state_resp(self, ...) -> None
```

### 10. utils/clipboard_monitor.py —— 剪贴板监听

```python
class ClipboardMonitor(QObject):
    clipboard_committed = Signal(str)          # 文本提交（→ 广播）
    file_copy = Signal(list)                   # 文件/图片复制（→ 文件会话）

    TEXT_MAX_BYTES                             # 文本大小上限
    THROTTLE_MS                                # 节流间隔

    def start(self) -> None
    def stop(self) -> None
```

调用链（复制文本 → 广播）：

```python
ClipboardMonitor.clipboard_committed → SyncServer._handle_clipboard
                                      → _broadcast_data 至全部连接端
```

### 11. utils/send_guard.py —— 发送串行化

```python
class SendLock:
    def send(self, sock, data) -> bool               # 互斥写，防交错/背压
    def send_resumable(self, sock, data) -> bool     # 可恢复变体
```

### 12. utils/transfer_queue.py —— 传输队列

```python
class TransferQueue:
    def __init__(self, max_concurrent: int, ...)
    def add_task(self, task) -> None
    def cancel_task(self, task_id) -> None
    def cancel_tasks_by_filename(self, name) -> None
    def cancel_tasks_by_client(self, client_id) -> None
    def cancel_all_tasks(self) -> None
    def is_task_active(self, task_id) -> bool
    def get_queue_size(self) -> int
    def get_active_count(self) -> int
    def clear(self) -> None
```

### 13. utils/clean_queue.py —— 异步清理队列

```python
class CleanQueue(QObject):           # 单例
    def add_clean_task(self, path, ...) -> None
    def wait_completion(self) -> None
    def get_queue_size(self) -> int
    def is_worker_running(self) -> bool
```

### 14. utils/global_hotkey.py —— 全局热键

```python
class GlobalPasteHotkey:
    def register(self, ...) -> bool
    def unregister(self) -> None
    def is_registered(self) -> bool
    def nativeEventFilter(self, ...) -> bool
```

### 15. i18n.py —— 国际化

```python
class I18n:
    _current_lang = 'zh_CN'           # 或 'en'
    # 翻译字典按语言切换
```

## 五、典型调用链

**启动主机**

```python
app = QApplication(...)
server = SyncServer(...)
server.start(port=Config.DEFAULT_PORT)      # 启动监听 + 组装 mesh/distributor/store
```

**连接端加入房间**

```python
client = SyncClient(...)
client.connect_to_server(host, port)        # AUTH_REQ → 认证 → 拉取文件列表
client.disconnect()                         # 退出
```

**复制文本 → 广播全房间**

```python
monitor.clipboard_committed.emit(text)      # ClipboardMonitor
→ server._handle_clipboard                 # 写入各端系统剪贴板（管理面）
```

**复制文件 → 端到端投递**

```python
monitor.file_copy.emit(files)              # ClipboardMonitor
→ server 登记 FileProvider 会话            # register_session
→ 接收端 CLIPBOARD_FILE_PULL_REQ           # 携带 {session_id, token, name, offset}
→ FileProvider 流式 FILE_BEGIN/DATA/END    # 端到端 TCP，断点续传
```

**本地文件变更 → 网状同步**

```python
distributor.emit(OP_ADD, file, state)       # 本地事件
→ DISTRIBUTE_SIGNAL 广播到直连对端
→ 对端 compare_states 四层仲裁
→ 差异文件经 SYNC_PULL_REQ 拉取（FileProvider 会话，带 offset 续传）
```

**主机离线**

```python
# 连接端静默待机：每 10s 回探主机，无退避
# 权限按主机下发的策略保持：按端覆盖 > 新端默认档位；策略未知回退只读
# 连接端自身档位由 UserConfig 按房间持久化，仅作接入前初值
# 策略表只存内存，主机回归时从端回传恢复
# 数据面 mesh 连接不受影响，继续交换文件状态
```

## 六、关键机制要点

| 机制 | 入口 |
| --- | --- |
| 四层仲裁 | `vector.compare_states`（vv→clock→ts→end_id） |
| 删除墓碑 | `Distributor.OP_DELETE` + tombstone 裁决 |
| 断点续传 | `create_pull_request`/`create_sync_pull_req` 携带 offset；`_stream_file` seek；3 次上限 |
| 跨通道互斥 | `FileProvider.set_deliver_controller`；B 自同步优先于 A 主机直推 |
| 并发控制 | `MAX_CONCURRENT_STREAMS=5` + 文件级锁 |
| 在线状态 | mesh 健康度（`connected_end_ids`）驱动，非管理连接 |
| 权限策略 | 主机内存维护「默认档位 + 按端覆盖表」；连接端 `UserConfig` 仅持久化自身档位作接入初值；主机回归时从端回传恢复 |

## 七、平台与许可

- 平台：Windows（x64）/ Linux（x64）/ macOS（ARM64）；
- 许可：GNU GPL v3，免费开源。

---

# Tech Stack (English)

This page is for developers and describes the technology choices, code structure, module interfaces, and calling conventions of LANSyncBox. For user-facing content, see the [Home](Home) page.

## 1. Technology Choices

| Area | Choice |
| --- | --- |
| Language | Python 3 |
| UI | PySide6 (Qt 6), all custom widgets |
| Clipboard | Qt clipboard API on all platforms (`QClipboard.dataChanged` + content hashing against loops) |
| Networking | Native sockets (TCP), multi-threaded blocking I/O |
| Transport encryption | Full-link TLS 1.2+ (self-signed cert + TOFU pinning + per-connection signature) |
| Protocol | Custom binary protocol (see [Protocol](Protocol)) |

## 2. Architecture Layers

LANSyncBox has two planes:

- **Control plane (host-centric)**: room create/join, member guidance, clipboard text broadcast, announcements.
- **Data plane (mesh direct)**: file/image delivery and sync data flow end-to-end TCP, not through the host.

See [Architecture](Architecture) and [Sync-Logic](Sync-Logic).

## 3. Code Structure

> code structure:

```text
LANSyncBox/
├── LANSyncBox.py              # entry point
├── config.py                  # global config and constants
├── i18n.py                    # zh/en internationalization
│
├── network/
│   ├── protocol.py            # MessageType enum + codec
│   ├── server.py              # control-plane host SyncServer
│   ├── client.py              # connected end SyncClient
│   ├── mesh.py                # data-plane MeshManager
│   ├── discovery.py           # LAN discovery & dedup
│   ├── tls_transport.py       # full-link TLS transport (self-signed cert, TLS 1.2+, no plaintext fallback)
│   ├── identity.py            # device identity (TOFU pinning + per-connection signature)
│   └── file_provider.py       # end-to-end file service FileProvider
│
├── sync/
│   ├── vector.py              # version vectors / arbitration
│   ├── distributor.py         # Distributor (cross-channel mutex)
│   ├── file_state_store.py    # FileStateStore (reconciliation)
│   └── file_manager.py        # file ops & pull scheduling
│
├── ui/                        # main window, sync screen, chat panel, cache-location wizard, ...
│
├── utils/
│   ├── clipboard_monitor.py
│   ├── send_guard.py
│   ├── transfer_queue.py
│   ├── clean_queue.py
│   ├── nickname.py
│   ├── sound_effects.py
│   ├── storage_migration.py
│   └── global_hotkey.py
```

## 4. Module Interfaces & Calling Conventions

### config.py — global constants

```python
class Config:
    APP_NAME = "LANSyncBox"
    APP_VERSION = "R1.2.8.0"
    SYNC_LOGIC_VERSION = "26.11C3"   # consistency check on connect
    DEFAULT_PORT = 9527
    BUFFER_SIZE = 65536
    MAX_FILE_SIZE = 1GB
    SYNC_INTERVAL = 1.0
    MAX_RETRY_COUNT = 3
    RETRY_DELAY = 2.0
    ROOM_CODE_LENGTH = 6
    SYNC_FOLDER_NAME = "SyncFolder"
```

```python
# Cache root: ~/LANSyncBox by default, <chosen folder>/LANSyncBox_Files when customized
@staticmethod
Config.get_storage_root_path_only() -> Path   # path only, does not create it
@staticmethod
Config.get_storage_root() -> Path             # ensures the folder exists
@staticmethod
Config.get_sync_folder() -> Path              # cache root/SyncFolder
@staticmethod
Config.get_updates_dir() -> Path              # cache root/updates
@staticmethod
Config.get_web_cache_dir() -> Path            # cache root/web-cache
```

### protocol.py — messages & codec

`MessageType` enum (binary):

```python
FILE=0x01  DELETE=0x02  AUTH_REQ=0x03  AUTH_RESP=0x04  HEARTBEAT=0x07
FILE_LIST_REQ=0x08  FILE_LIST_RESP=0x09  FILE_REQUEST=0x0A
DIR_CREATE=0x0B  FILE_BEGIN=0x0C  FILE_DATA=0x0D  FILE_END=0x0E
FILE_CANCEL=0x0F  FILE_NOTIFY=0x10  FILE_REQUEST_FORWARD=0x11
SYNC_REQUEST=0x12  SYNC_RESULT=0x13  PING=0x14  PONG=0x15
CLIPBOARD_DATA=0x16  CLIPBOARD_FILES_NOTIFY=0x17
CLIPBOARD_FILE_PULL_REQ=0x18  P2P_FILE_DATA=0x19 (reserved)
MODE_SWITCH=0x1A  MODE_ACK=0x1B  MODE_REQ=0x1C  MODE_RESP=0x1D
PERM_UPDATE=0x1E  PERM_ACK=0x1F
DISTRIBUTE_SIGNAL=0x20  FILE_STATE_REQ=0x21  FILE_STATE_RESP=0x22
SYNC_PULL_REQ=0x23  END_INFO=0x24  MESH_PEER_LIST=0x25
MESH_PEER_JOIN=0x26  MESH_PEER_LEAVE=0x27  CLIPBOARD_NOTIFY_SIGNAL=0x28
HOST_INFO=0x29  ROOM_PROBE=0x2A  ROOM_PROBE_RESP=0x2B
CLIPBOARD_TEXT_SIGNAL=0x2C  ROOM_PEER_QUERY=0x2D  ROOM_PEER_LIST=0x2E
CHAT_TEXT=0x2F  CHAT_FILE_OFFER=0x30  CHAT_SESSION_CLOSE=0x31
IDENTITY_CHALLENGE=0x32  IDENTITY_PROOF=0x33  IDENTITY_OK=0x34
PERM_POLICY=0x35
```

All `Protocol` methods are static:

```python
pack_message / unpack_header
create_file_begin_message / create_file_data_message / create_file_end_message
create_file_cancel / create_file_cancel_for_pull
create_dir_create_message / create_file_list_request / create_file_list_response
create_file_request
create_auth_request / create_auth_response / create_heartbeat
create_ping / create_pong
create_sync_request / create_sync_result
create_mode_message / create_perm_message / create_perm_policy
create_clipboard_message
create_files_notify / create_pull_request(offset) / create_distribute_signal
create_file_state_req / create_file_state_resp / create_sync_pull_req
create_end_info / create_host_info
create_mesh_peer_list / create_mesh_peer_join / create_mesh_peer_leave
```

### server.py — control-plane host

```python
class SyncServer(QObject):
    # signals for UI updates
    client_connected / client_disconnected / client_rejected
    file_receive_progress / file_send_progress / file_forward_progress
    delete_received / rename_received / dir_create_received
    clipboard_received / mode_switched / perm_updated
    sync_link_ready / sync_link_done

    def start(self, port=Config.DEFAULT_PORT, exclude_port=None, reuse=False) -> bool
    def stop(self) -> None
```

### client.py — connected end

```python
class SyncClient(QObject):
    connected / auth_failed / disconnected
    file_received / file_sent / delete_received / rename_received / dir_create_received
    file_list_received / sync_result_received / clipboard_received
    mode_changed / perm_applied / sync_link_ready / sync_link_done

    def connect_to_server(self, host, port, reset_list=False) -> bool
    def disconnect(self) -> None
```

### mesh.py — data-plane direct links

```python
class MeshManager(QObject):
    log_message / peer_connected / peer_disconnected / mesh_message

    @property
    def endpoint(self) -> Endpoint           # this end's endpoint (for broadcast/guidance lists)

    def start(self) -> bool
    def stop(self) -> None
    def add_peer(self, ep) -> None
    def remove_peer(self, end_id) -> None
    def bootstrap_peers(self, peer_dicts) -> None    # triggered by MESH_PEER_LIST
    def merge_peers(self, peer_dicts) -> None        # gossip/discovery entry: merge into dial cache, refresh host entry
    def set_host(self, ep) -> None                   # register/refresh the pinned host hint (auth plane only)
    def peer_list(self) -> list                      # pinned host entry (is_host=True) + current live direct-link snapshot
    def send_to_peer(self, end_id, data) -> bool
    def send_to_all(self, data, except_end_id=None) -> int
```

### file_provider.py — end-to-end file service

```python
class FileProvider(QObject):
    send_progress = Signal(str, str, str, 'qlonglong', 'qlonglong')
    send_finished = Signal(str, str, str, bool)
    send_cancelled = Signal(str, str, str)   # receiver cancelled (not failure)

    CHUNK_SIZE = 64 * 1024
    DEFAULT_START_PORT = 21300
    MAX_SYNC_SESSIONS = 8
    MAX_CONCURRENT_STREAMS = 5
    MAX_RESUME_ATTEMPTS = 3
    PULL_IDLE_TIMEOUT = 30.0

    def set_deliver_controller(self, controller) -> None
    def register_session(self, session_id, token, files, replace_all=True) -> FileSession
    def remove_session(self, session_id) -> None
    def get_session(self, session_id) -> FileSession | None
    def start / stop
```

### vector.py — version vectors

```python
class FileState:   # name / op_no / state / exists / clock / ts

def vv_covers(vv_a, vv_b) -> bool
def merge_vv(vv_a, vv_b) -> dict
def compare_states(a, b) -> int   # four-layer arbitration
```

### distributor.py — change distribution

```python
class Distributor(QObject):
    log_message / signal_applied / transfer_cancel_requested
    conflict_pull_requested / files_notify_received
    OP_ADD / OP_DELETE / OP_RENAME / OP_MOVE / OP_DIR_CREATE

    def set_applied_handler / set_cancel_handler / set_conflict_pull_handler
    def set_log_handler / set_files_notify_handler
    def emit(op, file, state, ...)   # local change → mesh broadcast
    def emit_pulled(...)
    def remove_state(name)
```

### file_state_store.py — state store & reconciliation

```python
class FileStateStore(QObject):
    sync_done / file_added / pull_progress / pull_done

    def snapshot() -> dict
    def handle_state_req(...) / handle_state_resp(...)
```

### clipboard_monitor.py

```python
class ClipboardMonitor(QObject):
    clipboard_committed = Signal(str)
    file_copy = Signal(list)
    TEXT_MAX_BYTES / THROTTLE_MS
    def start / stop
```

### send_guard.py / transfer_queue.py / clean_queue.py / global_hotkey.py

```python
class SendLock:
    def send(sock, data) -> bool
    def send_resumable(sock, data) -> bool

class TransferQueue:
    def __init__(self, max_concurrent, ...)
    def add_task / cancel_task / cancel_tasks_by_filename / cancel_tasks_by_client
    def cancel_all_tasks / is_task_active / get_queue_size / get_active_count / clear

class CleanQueue(QObject):  # singleton
    def add_clean_task / wait_completion / get_queue_size / is_worker_running

class GlobalPasteHotkey:
    def register / unregister / is_registered / nativeEventFilter
```

### i18n.py

```python
class I18n:
    _current_lang = 'zh_CN'   # or 'en'
```

## 5. Typical Call Chains

**Start the host**

```python
server = SyncServer(...)
server.start(port=Config.DEFAULT_PORT)   # listen + assemble mesh/distributor/store
```

**Join a room**

```python
client = SyncClient(...)
client.connect_to_server(host, port)     # AUTH_REQ → auth → fetch file list
client.disconnect()
```

**Copy text → broadcast**

```python
monitor.clipboard_committed.emit(text)
→ server._handle_clipboard              # write to each device's clipboard
```

**Copy files → end-to-end delivery**

```python
monitor.file_copy.emit(files)
→ server registers FileProvider session
→ receiver CLIPBOARD_FILE_PULL_REQ {session_id, token, name, offset}
→ FileProvider streams FILE_BEGIN/DATA/END end-to-end, resumable
```

**Local change → mesh sync**

```python
distributor.emit(OP_ADD, file, state)
→ DISTRIBUTE_SIGNAL broadcast to direct peers
→ peer compare_states (four-layer arbitration)
→ diff files pulled via SYNC_PULL_REQ (resumable)
```

**Host offline**

```python
# silent standby, probe host every 10s, no backoff
# keep the host-issued permission policy (per-end override > new-end default; read-only fallback)
# the end's own level is persisted per room by UserConfig only as an initial value
# the policy table is memory-only and is recovered from ends when the host returns
# data-plane mesh links unaffected
```

## 6. Key Mechanisms

| Mechanism | Entry |
| --- | --- |
| Four-layer arbitration | `vector.compare_states` (vv→clock→ts→end_id) |
| Delete tombstone | `Distributor.OP_DELETE` + tombstone arbitration |
| Resume | offset in pull requests; `_stream_file` seek; 3 attempts |
| Cross-channel mutex | `FileProvider.set_deliver_controller`; B beats A |
| Concurrency | `MAX_CONCURRENT_STREAMS=5` + per-file locks |
| Online status | mesh health (`connected_end_ids`), not control connection |
| Permission policy | host keeps "default + per-end overrides" in memory; each end persists only its own level via `UserConfig` as an initial value; recovered from ends when the host returns |

## 7. Platforms & License

- Platforms: Windows (x64) / Linux (x64) / macOS (ARM64);
- License: GNU GPL v3, free and open source.