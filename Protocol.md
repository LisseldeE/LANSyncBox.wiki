# 协议

本文面向开发者，描述 LANSyncBox 的二进制通信协议。协议为**消息头 + 文件名 + 内容**的定长头流式帧结构，TCP 承载，全异步收发。

协议代码（`Protocol` / `MessageReceiver`）为**两版共享**，帧格式与解析规则完全相同；消息类型按版本划分：

- **两版共用（0x01–0x1F）**：认证、心跳、文件流式传输（0x0C/0x0D/0x0E）、删除/目录/重命名、同步请求与结果、剪贴板文本广播、权限与模式、延迟探测——数据路径按版本不同（标准版经主机中继，Pro 端到端直连）；
- **仅 Pro（0x20–0x27、0x29）**：mesh 端间链路——分发信号、状态交换、同步拉取、端身份、对端清单引导、主机信息指示；
- **投递通知双通道**：0x17 走管理面（主机转发）；0x28 为 Pro 的 mesh 直连版本（替换主机转发），两版代码均保留处理。

## 一、消息帧格式

### 头部（25 字节）

```text
类型(4B) | 文件名长度(4B) | 文件大小(8B) | 修改时间(8B, double) | 隐藏标记(1B)
```

格式串 `!I I Q d B`（`Protocol.HEADER_FORMAT`），`unpack_header()` 解出 `(msg_type, filename_len, file_size, mtime, hide_flag)`。

### 消息体

```
头部(25B) + 文件名(utf-8, filename_len) + 内容(content, 长度见下)
```

- **无 content 类型**：以下类型即使 `file_size` 非 0 也不携带 content，接收端一律按 `content_size = 0` 解析：
  `FILE_BEGIN` / `FILE_END` / `FILE_LIST_REQ` / `FILE_REQUEST` / `FILE_CANCEL` / `FILE_NOTIFY` / `FILE_REQUEST_FORWARD` / `SYNC_REQUEST`；
- **FILE_DATA 特例**：content = `块索引(4B, !I)` + 块数据，`file_size` = 块数据长度 + 4；
- **FILE_LIST_RESP**：content = JSON 数组（`[{filename, size, mtime}, ...]`）；
- **JSON content 类型**：0x20–0x28 及 0x29 的 content 一律为 JSON 字典，接收端 `get_message()` 自动 `json.loads` 为 dict；
- 其余类型 content 为原始字节（调用方自行解析）。

## 二、消息类型总表

### 基础与文件传输

| 值 | 名称 | 方向 | 说明 |
| --- | --- | --- | --- |
| 0x01 | FILE | — | 文件传输（已废弃，保留向后兼容） |
| 0x02 | DELETE | 任意→主机→各端 | 删除指令（filename=相对路径） |
| 0x03 | AUTH_REQ | 连接端→主机 | content=`sync_version:room_code:password_hash`（密码 sha256） |
| 0x04 | AUTH_RESP | 主机→连接端 | content=`1/0:消息` |
| 0x05 | RENAME | — | 重命名（content=`old|new`） |
| 0x07 | HEARTBEAT | 双向 | 心跳，无 content |
| 0x08 | FILE_LIST_REQ | 连接端→主机 | 请求文件列表 |
| 0x09 | FILE_LIST_RESP | 任意→主机 | JSON 文件列表上报 |
| 0x0A | FILE_REQUEST | 连接端→主机 | 请求特定文件 |
| 0x0B | DIR_CREATE | 任意→各端 | 目录创建（filename=相对路径） |
| 0x0C | FILE_BEGIN | 发送端→接收端 | 流式传输开始（filename=相对路径，file_size=文件大小，mtime=修改时间） |
| 0x0D | FILE_DATA | 发送端→接收端 | 流式数据块（content=4B 块索引+块数据，分块 64KB） |
| 0x0E | FILE_END | 发送端→接收端 | 流式传输结束（filename/size/mtime 与 FILE_BEGIN 一致） |
| 0x0F | FILE_CANCEL | 任意→发送端 | 取消传输。**无 content**，路由信息编码在 filename（投递取消时 filename=`session_id\x1fname`） |
| 0x10 | FILE_NOTIFY | 主机→各端 | 文件通知（静默告知有新文件） |
| 0x11 | FILE_REQUEST_FORWARD | 连接端→主机 | 请求主机转发文件 |
| 0x12 | SYNC_REQUEST | 主机→连接端 | 触发重新上报并差异同步（无 content） |
| 0x13 | SYNC_RESULT | 主机→连接端 | content=`'1'`=有差异（正在补齐）/`'0'`=一致 |
| 0x14 | PING | 发起端→对端 | 延迟探测，content=发送时刻（`!d`） |
| 0x15 | PONG | 对端→发起端 | 原样带回 PING 的发送时刻，用于计算 RTT |

### 剪贴板与投递

| 值 | 名称 | 方向 | 说明 |
| --- | --- | --- | --- |
| 0x16 | CLIPBOARD_DATA | 复制端→主机→各端 | 文本剪贴板（filename=`text`，content=utf-8 文本）；图片/文件不走此通道 |
| 0x17 | CLIPBOARD_FILES_NOTIFY | 复制端→主机→其余端 | 文件会话通知（filename=`clipboard_files`，content=JSON 会话元数据） |
| 0x18 | CLIPBOARD_FILE_PULL_REQ | 接收端→复制端 | 投递拉取请求（filename=条目名，content=JSON `{session_id, token, name, offset}`） |
| 0x19 | P2P_FILE_DATA | — | 预留常量，不再使用（投递已改走 0x0C/0x0D/0x0E 端到端流式） |
| 0x28 | CLIPBOARD_NOTIFY_SIGNAL | 端→网状各直连对端 | 投递通知（content=JSON 会话元数据，不经主机，走 mesh 直连） |

### 权限与模式

| 值 | 名称 | 方向 | 说明 |
| --- | --- | --- | --- |
| 0x1A | MODE_SWITCH | 主机→连接端 | content=`sync`/`collect` |
| 0x1B | MODE_ACK | 连接端→主机 | content=切换后的模式 |
| 0x1C | MODE_REQ | 连接端→主机 | 认证后请求当前模式 |
| 0x1D | MODE_RESP | 主机→连接端 | content=`sync`/`collect` |
| 0x1E | PERM_UPDATE | 主机→连接端 | content=`rw`/`ro` |
| 0x1F | PERM_ACK | 连接端→主机 | content=应用后的权限 |

### 去中心化（mesh/直连，content=JSON）

| 值 | 名称 | 方向 | 说明 |
| --- | --- | --- | --- |
| 0x20 | DISTRIBUTE_SIGNAL | 端→网状各直连对端 | 分发信号：`{src_id, op_no, op, file, state, clock, ts, dst?}`；op=`add/delete/rename/move`（rename/move 带 old/new） |
| 0x21 | FILE_STATE_REQ | 端→对端 | 状态请求：`{src_id}` |
| 0x22 | FILE_STATE_RESP | 对端→端 | `{src_id, entries:[{name, op_no, state, exists, clock, ts}], session?}`；`session={session_id, token, host, port}` 供拉取方直连 FileProvider |
| 0x23 | SYNC_PULL_REQ | 端→对端 FileProvider | 同步拉取请求（filename=条目名，content=`{session_id, token, name, offset}`，与 0x18 同构） |
| 0x24 | END_INFO | 握手后交换 | `{end_id, name, mesh_port, mgmt_port}`（filename=end_id） |
| 0x25 | MESH_PEER_LIST | 主机→新加入端 | 对端清单引导：`{peers:[{end_id, name, ip, mesh_port, mgmt_port}]}` |
| 0x26 | MESH_PEER_JOIN | 主机→各端 | 新端加入通告：`{peer:{...}}` |
| 0x27 | MESH_PEER_LEAVE | 主机→各端 | 端离线通告：`{end_id}` |
| 0x29 | HOST_INFO | 连接端（复用管理监听）→接入的新端 | 主机信息指示：`{host_id, ip, port}`，令接入端把管理连接换接到真主机 |

## 三、解析与安全限制

`MessageReceiver` 负责 TCP 流式数据分包：

- `MAX_BUFFER_SIZE = 8MB`：缓冲超限即判协议垃圾，抛 `ProtocolError`；
- `MAX_NAME_LEN = 64KB`：文件名/路径长度上限；
- `MAX_CONTENT_SIZE = 8MB`：单条 content 上限（需能装入缓冲）；
- `FILE_DATA` 的 content 不足 4 字节块索引同样判定非法；
- 以上非法情形一律 **fail-closed**：接收循环断连并复位，防止垃圾流导致缓冲无界增长（内存泄漏）；
- 头长度非法时 `has_complete_message()` 抛 `ProtocolError`，不做无谓等待。

### 特别约定

- `FILE_CANCEL` 属于无 content 类型：投递取消时路由信息（session_id、name）以 `\x1f` 拼接编码到 **filename** 字段，content 留空，避免 content 残留导致下一条消息解析错乱；
- JSON content 自动解析仅限去中心化新类型（0x20–0x28、0x29）；0x17/0x18 剪贴板会话类保持原始 bytes，由调用方自行 `json.loads`。

## 四、网络参数

- 管理端口 `DEFAULT_PORT = 9527`；
- 收发缓冲 `BUFFER_SIZE = 65536`（64KB，与流式分块一致）；
- 单文件上限 `MAX_FILE_SIZE = 1GB`；
- 投递/同步数据端口由 `FileProvider` 自 `DEFAULT_START_PORT = 21300` 起分配；
- 所有 socket 传输超时 1s，连接异常立即返回，不无限重试。

---

# Protocol (English)

This page is for developers and describes the binary communication protocol of LANSyncBox. Frames are **fixed-length header + filename + content**, streamed over TCP, fully asynchronous.

The protocol code (`Protocol` / `MessageReceiver`) is **shared by both editions**; framing and parsing rules are identical. Message types are split by edition:

- **Both editions (0x01–0x1F)**: auth, heartbeat, streaming transfer (0x0C/0x0D/0x0E), delete/dir/rename, sync request & result, clipboard text broadcast, permissions & modes, latency probe — the data path differs by edition (Standard relayed by the host, Pro end-to-end);
- **Pro only (0x20–0x27, 0x29)**: mesh inter-end links — distribute signal, state exchange, sync pull, end info, peer list guidance, host info;
- **Delivery notify has two channels**: 0x17 via the management plane (host-forwarded); 0x28 is Pro's mesh-direct version (replacing host forwarding); both are still handled in the shared code.

## 1. Message Frame Format

### Header (25 bytes)

```text
type(4B) | filename_len(4B) | file_size(8B) | mtime(8B, double) | hide_flag(1B)
```

Format string `!I I Q d B` (`Protocol.HEADER_FORMAT`); `unpack_header()` yields `(msg_type, filename_len, file_size, mtime, hide_flag)`.

### Body

```
header(25B) + filename(utf-8, filename_len) + content(length below)
```

- **No-content types**: the following ignore `file_size` and are parsed with `content_size = 0`:
  `FILE_BEGIN` / `FILE_END` / `FILE_LIST_REQ` / `FILE_REQUEST` / `FILE_CANCEL` / `FILE_NOTIFY` / `FILE_REQUEST_FORWARD` / `SYNC_REQUEST`;
- **FILE_DATA special**: content = `chunk_index(4B, !I)` + chunk data; `file_size` = chunk data length + 4;
- **FILE_LIST_RESP**: content = JSON array (`[{filename, size, mtime}, ...]`);
- **JSON-content types**: content of 0x20–0x28 and 0x29 is always a JSON dict; `get_message()` auto-`json.loads` it;
- Other types carry raw bytes (parsed by the caller).

## 2. Message Type Reference

### Basics & File Transfer

| Val | Name | Direction | Description |
| --- | --- | --- | --- |
| 0x01 | FILE | — | Legacy file transfer (deprecated, kept for backward compat) |
| 0x02 | DELETE | any→host→ends | Delete command (filename = relative path) |
| 0x03 | AUTH_REQ | client→host | content=`sync_version:room_code:password_hash` (sha256) |
| 0x04 | AUTH_RESP | host→client | content=`1/0:message` |
| 0x05 | RENAME | — | Rename (content=`old|new`) |
| 0x07 | HEARTBEAT | both | Heartbeat, no content |
| 0x08 | FILE_LIST_REQ | client→host | Request file list |
| 0x09 | FILE_LIST_RESP | any→host | JSON file list report |
| 0x0A | FILE_REQUEST | client→host | Request a specific file |
| 0x0B | DIR_CREATE | any→ends | Directory creation (filename = relative path) |
| 0x0C | FILE_BEGIN | sender→receiver | Stream start (filename = rel path, file_size, mtime) |
| 0x0D | FILE_DATA | sender→receiver | Data chunk (content = 4B index + chunk, 64KB) |
| 0x0E | FILE_END | sender→receiver | Stream end (same filename/size/mtime as FILE_BEGIN) |
| 0x0F | FILE_CANCEL | any→sender | Cancel transfer. **No content**; routing encoded in filename (`session_id\x1fname` for delivery cancel) |
| 0x10 | FILE_NOTIFY | host→ends | Silent file notification |
| 0x11 | FILE_REQUEST_FORWARD | client→host | Ask host to forward a file |
| 0x12 | SYNC_REQUEST | host→client | Trigger re-report and diff sync (no content) |
| 0x13 | SYNC_RESULT | host→client | content=`'1'`=diff (filling gaps)/`'0'`=consistent |
| 0x14 | PING | initiator→peer | Latency probe, content = send time (`!d`) |
| 0x15 | PONG | peer→initiator | Echoes PING send time for RTT |

### Clipboard & Delivery

| Val | Name | Direction | Description |
| --- | --- | --- | --- |
| 0x16 | CLIPBOARD_DATA | copier→host→ends | Text clipboard (filename=`text`, content=utf-8); images/files use the file path instead |
| 0x17 | CLIPBOARD_FILES_NOTIFY | copier→host→other ends | File session notify (filename=`clipboard_files`, content=JSON session metadata) |
| 0x18 | CLIPBOARD_FILE_PULL_REQ | receiver→copier | Delivery pull request (filename=item name, content=JSON `{session_id, token, name, offset}`) |
| 0x19 | P2P_FILE_DATA | — | Reserved constant, unused (delivery now uses 0x0C/0x0D/0x0E end-to-end streaming) |
| 0x28 | CLIPBOARD_NOTIFY_SIGNAL | end→mesh peers | Delivery notify (content=JSON session metadata, via mesh, not the host) |

### Permission & Mode

| Val | Name | Direction | Description |
| --- | --- | --- | --- |
| 0x1A | MODE_SWITCH | host→client | content=`sync`/`collect` |
| 0x1B | MODE_ACK | client→host | content=switched mode |
| 0x1C | MODE_REQ | client→host | Request current mode after auth |
| 0x1D | MODE_RESP | host→client | content=`sync`/`collect` |
| 0x1E | PERM_UPDATE | host→client | content=`rw`/`ro` |
| 0x1F | PERM_ACK | client→host | content=applied permission |

### Decentralized (mesh/direct, content=JSON)

| Val | Name | Direction | Description |
| --- | --- | --- | --- |
| 0x20 | DISTRIBUTE_SIGNAL | end→mesh peers | Distribute signal: `{src_id, op_no, op, file, state, clock, ts, dst?}`; op=`add/delete/rename/move` (rename/move carry old/new) |
| 0x21 | FILE_STATE_REQ | end→peer | State request: `{src_id}` |
| 0x22 | FILE_STATE_RESP | peer→end | `{src_id, entries:[{name, op_no, state, exists, clock, ts}], session?}`; `session={session_id, token, host, port}` lets the puller connect to the FileProvider |
| 0x23 | SYNC_PULL_REQ | end→peer FileProvider | Sync pull request (filename=item name, content=`{session_id, token, name, offset}`, same shape as 0x18) |
| 0x24 | END_INFO | after handshake | `{end_id, name, mesh_port, mgmt_port}` (filename=end_id) |
| 0x25 | MESH_PEER_LIST | host→new end | Peer list guidance: `{peers:[{end_id, name, ip, mesh_port, mgmt_port}]}` |
| 0x26 | MESH_PEER_JOIN | host→ends | New end joined: `{peer:{...}}` |
| 0x27 | MESH_PEER_LEAVE | host→ends | End left: `{end_id}` |
| 0x29 | HOST_INFO | connected end→new end | Host info: `{host_id, ip, port}`; directs the new end to switch its management connection to the real host |

## 3. Parsing & Safety Limits

`MessageReceiver` splits the TCP stream:

- `MAX_BUFFER_SIZE = 8MB`: buffer overflow is treated as protocol garbage → `ProtocolError`;
- `MAX_NAME_LEN = 64KB`: filename/path length limit;
- `MAX_CONTENT_SIZE = 8MB`: per-message content limit (must fit the buffer);
- `FILE_DATA` content shorter than 4 bytes (no chunk index) is also invalid;
- All invalid cases are **fail-closed**: the receive loop disconnects and resets, preventing unbounded buffer growth (memory leak);
- On an illegal header length, `has_complete_message()` raises `ProtocolError` instead of waiting pointlessly.

### Special Conventions

- `FILE_CANCEL` is a no-content type: for delivery cancellation the routing info (session_id, name) is encoded in the **filename** field joined by `\x1f`, with content left empty, so leftover content bytes cannot corrupt parsing of the next message;
- Auto-JSON parsing applies only to the decentralized types (0x20–0x28, 0x29); the clipboard session types 0x17/0x18 keep raw bytes and are decoded by the caller.

## 4. Network Parameters

- Management port `DEFAULT_PORT = 9527`;
- Send/receive buffer `BUFFER_SIZE = 65536` (64KB, matching stream chunks);
- Max file size `MAX_FILE_SIZE = 1GB`;
- Delivery/sync data ports are allocated by `FileProvider` starting from `DEFAULT_START_PORT = 21300`;
- All socket transfers time out at 1s; on a connection error the operation returns immediately, no infinite retries.
