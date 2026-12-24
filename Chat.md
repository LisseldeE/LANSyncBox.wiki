# 私信

私信是房间内的**端到端一对一私发**，支持**文本**与**文件**。消息沿网状直连到达目标端，不经主机中转，也不广播给房内其它端。

## 一、发起私信

- **从私信面板发起**：打开私信面板，选择目标端；可一次选择多个目标。
- **从文件列表发起**：在文件列表中选中文件，拖拽至列表右侧的私信分区，松手即以私信发送至目标端。
- **文本消息**：输入后按回车发送，`Shift+回车`换行。

## 二、发送文件

- 可一次勾选多个文件，也可一次投递给多个目标端。
- **仅支持文件，不支持文件夹**；选中文件夹会提示「不支持文件夹，请选择文件」。
- **会话有效期 600 秒**：超时条目变灰显示「已过期」，需重新发送。
- 接收端需**在线**：私信不经主机中转，离线端无法接收。
- **接收**：接收端逐个点击「接收」拉取内容，进度与投递一致地显示在同步日志；条目状态依次为「待接收 → 接收中 → 已完成」，失败为「接收失败」，超时为「已过期」。

## 三、未读提示

- 私信入口与对应端条目带未读徽标，单端计数超过 99 时显示 `99+`。
- 「全部已读」可一键清除全部未读计数。
- 收到新私信时会播放轻柔提示音，约 1 秒冷却避免连续响铃；可在「设置 → 系统」中关闭「私信提示音」。

## 四、存储与清理

- 接收到的私信文件落盘于 `<同步目录>/preview/.chat/<房间号>/<end_id>/`。
- 私信**不做持久化**：退出房间即销毁本端会话与内容，并随 `preview` 目录一并清空。

## 五、与其它功能的关系

- **与剪贴板投递隔离**：私信会话使用独立的会话命名空间，复制文件不会冲掉尚未被对方接收的私信会话。
- **传输方式**：此处「端到端」指消息不经主机中转、且不广播给房内其它端；链路本身为 TLS 加密（见 [FAQ](FAQ)），应用层不做额外的端到端内容加密。

---

# Private Chat

Private chat is an **end-to-end one-to-one** private send within a room, supporting both **text** and **files**. Messages travel over direct mesh links to the target end — never relayed by the host, and never broadcast to other ends in the room.

## 1. Starting a Chat

- **From the chat panel**: open the chat panel and pick a target end; multiple targets can be selected at once.
- **From the file list**: select files in the list and drag them onto the private-chat zone on the right; release to send them privately to the target end.
- **Text messages**: type and press Enter to send; `Shift+Enter` inserts a newline.

## 2. Sending Files

- You can select multiple files at once, and deliver to multiple target ends in one go.
- **Files only — folders are not supported**; selecting a folder shows "Folders are not supported; please select files".
- **Sessions expire after 600 seconds**: expired entries turn grey and read "Expired"; they must be sent again.
- The receiver must be **online**: private chat is not relayed by the host, so an offline end cannot receive.
- **Receiving**: the receiver clicks "Receive" per item to pull the content; progress is shown in the sync log exactly as with delivery. Item states run "Pending → Receiving → Completed", with "Failed" on failure and "Expired" on timeout.

## 3. Unread Indication

- The chat entry and the corresponding peer row carry an unread badge; a single peer's count above 99 shows as `99+`.
- "Mark all read" clears all unread counts in one click.
- A soft sound plays when a new private message arrives, with a ~1-second cooldown to prevent repeated ringing; turn it off via "Chat message sound" in Settings → System.

## 4. Storage & Cleanup

- Received private-chat files land in `<sync-folder>/preview/.chat/<room-number>/<end_id>/`.
- Private chat is **not persisted**: leaving the room destroys the local sessions and their content, cleared together with the `preview` directory.

## 5. Relation to Other Features

- **Isolated from clipboard delivery**: private chat uses its own session namespace, so copying files does not wipe a private session the peer has not yet received.
- **Transport**: "end-to-end" here means the message is neither relayed by the host nor broadcast to other ends in the room; the link itself is TLS-encrypted (see the [FAQ](FAQ)), and no additional application-layer end-to-end encryption is applied.