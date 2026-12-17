# 疑难排查

本页按「症状 → 可能原因 → 处理步骤」给出排障流程。涉及的概念解释（如主机离线、多端并发、删除同步）见[常见问题 FAQ](FAQ)，此处不重复。

## 故障速查

| 症状 | 先查什么 | 详情 |
| --- | --- | --- |
| 搜不到房间 / 无法连接 / 找不到设备 | 同一局域网、房间内至少 1 个端在线、防火墙放行、AP 隔离 | 见第一节 |
| 加入房间被拒绝 | 版本不一致，或密码错误（区分大小写） | 见第二节 |
| 文件不同步 / 同步没有更新 | 文件是否在同步列表、同房间同版本、对方是否在线 | 见第三节 |
| 粘贴没有反应 / 投递失败 | 接收端是否在线、是否同房间、投递是否完成 | 见第四节 |
| 清空缓存后文件不见了 | 缓存就是同步目录，清空不可撤销 | 见第七节 |
| 更换缓存位置失败 / 迁移卡住 | 目标目录为空、可写、空间足够，迁移中勿关闭程序 | 见第十节 |
| 删除后残留空目录 / 改名失败 | 文件是否被其他程序占用、版本是否最新 | 见第九节 |
| macOS 提示无法打开 | 应用未签名，右键打开或点「仍要打开」 | 见第八节 |

## 一、两端无法发现对方 / 加入房间失败

**可能原因**：不在同一局域网；房间里没有任何在线设备（所有端都退出后，房间不会被扫描到）；多级路由器、AP 隔离限制；防火墙拦截；手动指定 IP 不准确。

**处理步骤**：
1. 确认两端连接在同一路由器 / 同一局域网，可互相 ping 通；
2. 确认房间里至少有一台设备在线：房间由在线成员应答发现，所有设备都退出后不会被扫描到；
3. 检查防火墙已放行本程序通信（首次运行弹窗请选择允许）；
4. 若仍失败，尝试手动指定对方 IP 加入；
5. 仍失败，确认两端为同一版本（见下「加入被拒」）。房间列表中若出现灰色指示条并标注「不可加入」，说明该房间的同步逻辑版本与本机不同，升级后即可加入。

## 二、加入房间被拒绝

**可能原因**：同步逻辑版本号不匹配；房间密码错误。

**处理步骤**：
1. 将所有设备升级到同一最新版本；
2. 确认输入的房间密码正确（密码区分大小写）。

## 三、同步没有更新

**症状**：一端新增 / 修改 / 删除文件，另一端没有变化。

**可能原因**：文件未放入同步目录；主机离线；设备未加入同一房间；对端同步逻辑版本不一致。

**处理步骤**：
1. 确认文件位于同步列表中；
2. 确认主机在线（主机离线时房间管理与新端加入受阻，已连接设备间仍可同步）；
3. 确认所有设备在同一房间、同一版本；
4. 等待数秒后再次查看（实时事件 + 周期对账，一般数秒内收敛）。

## 四、粘贴没有反应 / 投递失败

**症状**：在一端复制后，另一端无法粘贴或未收到投递。

**可能原因**：接收端离线；不在同一房间；投递尚未完成；投递被接收端主动取消。

**处理步骤**：
1. 确认接收端在线、与发送端在同一房间；
2. 文本内容会写入各端系统剪贴板，直接在目标设备任意位置粘贴（Windows / Linux 为 `Ctrl+V`，macOS 为 `Cmd+V`）；
3. 图片 / 文件走胶囊栏投递：Windows 端可在目标位置 `Ctrl+V` 接收，Linux / macOS 端点击胶囊栏「接收」并选择保存位置；
4. 若显示「已取消」，为接收端主动取消的正常行为，并非网络故障。

## 五、主机离线

**症状**：房间管理相关操作异常，或同步停止。

**可能原因**：主机退出 / 断网。

**处理步骤**：
连接端进入静默待机，每 10 秒自动回探主机；期间保持主机下发的权限档位（按端覆盖优先，其次新端默认档位），已连接设备间的数据面直连不受影响，无需处理。

## 六、已删除文件在其他设备复活

**可能原因**：旧版本对账拉取（旧版缺陷）；正常对账过程中的时间窗口。

**处理步骤**：
1. 请先确保程序为最新版本；
2. 重新删除该文件，删除会通过墓碑裁决传播到其它设备；
3. 若仍反复出现，记录两端日志反馈至 [Issues](https://github.com/LisseldeE/LANSyncBox/issues)。

## 七、缓存被清空后文件不见了

**可能原因**：缓存即各房间的同步目录，「清空」会删除该目录及其中文件。

**处理步骤**：
1. 清空操作不可撤销，且清空后该房间文件需重新同步获取；
2. 若清空后发现文件丢失，请让其它同房间设备在线触发重新同步；
3. 重要文件建议另存备份，避免依赖单一节点；
4. 缓存位置可能已被改为自定义目录，可在「设置 → 缓存」查看「当前缓存位置」。

## 八、macOS 提示"无法打开，因为无法验证开发者"

**可能原因**：应用未经 Apple 签名与公证，首次启动被 Gatekeeper 拦截，属正常现象。

**处理步骤**：
1. 在「应用程序」中右键点击（或按住 Control 点击）LANSyncBox，选择「打开」，再在弹窗中点击「打开」；
2. 若已被拦截，前往「系统设置 → 隐私与安全性」，在「安全性」一栏点击「仍要打开」；
3. 放行一次后，即可从「启动台」或「应用程序」正常启动。

## 九、文件夹带只读属性，删除后残留空目录或改名失败

**可能原因**：从云端/OneDrive 固定到本地的文件夹带有 Windows「只读」属性。把这类文件夹添加到同步目录后，程序删除空目录（`rmdir`）或改名（`rename`）会被系统拒绝（`WinError 5 拒绝访问`），旧版本会静默留下空目录。

**处理步骤**：
1. 升级到 `26.11C3` 及以上：删除与改名时会自动清除只读属性后重试；
2. 升级前已残留的空目录需手动删除一次（资源管理器删除时确认「继续」即可）；
3. 验证方式：查看文件夹「属性」，或看属性数值是否包含 `0x01`（只读位）。

## 十、更换缓存位置失败或迁移卡住

**可能原因**：目标目录非空；目标目录只读或无权写入；目标磁盘剩余空间不足；迁移过程中关闭了程序；选择了当前数据目录（或当前缓存目录）及其子目录。

**处理步骤**：
1. 目标目录需为空或尚不存在，程序会在所选目录下创建 `LANSyncBox_Files`；
2. 确认目标磁盘剩余空间不小于当前缓存占用（缓存大小显示在主界面底部与设置页）；
3. 迁移期间不要关闭程序，关闭主窗口会被拦截；
4. 迁移失败会自动回滚，原数据保留在旧位置，处理后重新选择即可；
5. 完成后在「设置 → 缓存」确认「当前缓存位置」与新目录的占用情况。

---

# Troubleshooting (English)

This page walks through problems as "symptom → possible causes → steps". Conceptual explanations (host offline, concurrent edits, deletion sync) live in the [FAQ](FAQ) and are not repeated here.

## Quick Reference

| Symptom | Check first | Details |
| --- | --- | --- |
| Room not found / cannot connect / devices not discovered | Same LAN, at least one end online in the room, firewall allowed, AP isolation | See section 1 |
| Join rejected | Version mismatch, or wrong password (case-sensitive) | See section 2 |
| Files out of sync / sync not updating | Files in the sync list, same room and version, peer online | See section 3 |
| Pasting does nothing / delivery fails | Receiver online, same room, delivery finished | See section 4 |
| Files missing after clearing the cache | The cache is the sync folder; clearing is irreversible | See section 7 |
| Changing cache location fails / migration stuck | Target folder empty, writable, enough space; keep the app open | See section 10 |
| Empty folders left after delete / rename fails | File in use by another program, version up to date | See section 9 |
| macOS says the app cannot be opened | App is unsigned; right-click Open or "Open Anyway" | See section 8 |

## 1. Two Devices Cannot Find Each Other / Join Fails

**Possible causes**: not on the same LAN; no device online in the room (once all devices exit, the room cannot be discovered); multi-level routers or AP isolation; firewall blocking; inaccurate manual IP.

**Steps**:
1. Confirm both devices are on the same router / same LAN and can ping each other;
2. Confirm at least one device in the room is online: rooms are discovered via online members, and once all devices exit the room cannot be discovered;
3. Check that the firewall allows the program's traffic (choose Allow if prompted on first run);
4. If it still fails, try joining with the peer's IP manually;
5. If it still fails, confirm both ends run the same version (see "Join Rejected" below). A room shown with a grey bar and "Not joinable" in the list means its sync logic version differs from yours; upgrade to join it.

## 2. Join Rejected

**Possible causes**: sync logic version mismatch; wrong room password.

**Steps**:
1. Upgrade all devices to the same latest version;
2. Verify the room password is correct (case-sensitive).

## 3. Sync Is Not Updating

**Symptom**: files added / modified / deleted on one end do not show up on the other.

**Possible causes**: files not in the sync folder; host offline; devices not in the same room; sync logic version mismatch.

**Steps**:
1. Confirm files are in the sync list;
2. Confirm the host is online (with the host offline, room management and joining new ends are blocked, while connected devices can still sync);
3. Confirm all devices are in the same room and on the same version;
4. Wait a few seconds and check again (real-time events plus periodic reconciliation usually converge within seconds).

## 4. Pasting Does Nothing / Delivery Fails

**Symptom**: after copying on one device, the other cannot paste or receives nothing.

**Possible causes**: receiver offline; not in the same room; delivery not finished; delivery cancelled by the receiver.

**Steps**:
1. Confirm the receiver is online and in the same room;
2. Text is written to each device's system clipboard — paste anywhere on the target device (Ctrl+V on Windows / Linux, Cmd+V on macOS);
3. Images / files go through the capsule bar: on Windows press Ctrl+V at the destination; on Linux and macOS click "Receive" in the capsule bar and choose a save location;
4. "Cancelled" is a normal result of the receiver cancelling, not a network failure.

## 5. Host Offline

**Symptom**: room-management operations fail, or syncing stops.

**Possible causes**: host exited or lost network.

**Steps**:
Connected ends enter silent standby and probe the host every 10 seconds; they keep the permission level issued by the host (per-end override first, then the new-end default), and direct data-plane links between connected devices stay unaffected — no action needed.

## 6. A Deleted File Resurrects on Other Devices

**Possible causes**: stale versions pulling it back (old defect); a normal reconciliation time window.

**Steps**:
1. Confirm the program is the latest version first;
2. Delete the file again; the deletion propagates via tombstone arbitration;
3. If it keeps happening, capture logs from both ends and report at [Issues](https://github.com/LisseldeE/LANSyncBox/issues).

## 7. Files Missing After Clearing the Cache

**Possible causes**: "cache" is the per-room sync folder; clearing deletes the folder and its files.

**Steps**:
1. Clearing is irreversible, and the room's files must be re-synced afterwards;
2. If files are missing, bring another device in the same room online to trigger re-sync;
3. Keep backups of important files rather than relying on a single node;
4. The cache location may have been changed to a custom folder; check "Current cache location" in Settings → Cache.

## 8. macOS Says the App Cannot Be Opened Because the Developer Cannot Be Verified

**Possible causes**: the app is not signed or notarized by Apple, so Gatekeeper blocking the first launch is expected.

**Steps**:
1. In Applications, right-click (or Control-click) LANSyncBox, choose Open, then click Open in the dialog;
2. If it was already blocked, go to System Settings → Privacy & Security and click "Open Anyway" in the Security section;
3. After allowing it once, launch it normally from Launchpad or Applications.

## 9. Folders with the Read-Only Attribute Leave Empty Directories or Fail to Rename

**Possible cause**: folders pinned from the cloud/OneDrive carry the Windows read-only attribute. After such a folder is added to the sync folder, the system rejects `rmdir` on empty directories or `rename` (`WinError 5 Access is denied`); older versions silently leave empty directories behind.

**Steps**:
1. Upgrade to `26.11C3` or later: deletes and renames now clear the read-only attribute and retry;
2. Empty directories left by older versions must be removed manually once (confirming the Explorer delete prompt is enough);
3. To verify: check the folder's Properties, or whether its attribute value contains `0x01` (the read-only bit).

## 10. Changing the Cache Location Fails or Migration Is Stuck

**Possible causes**: the target folder is not empty; the target folder is read-only or not writable; the target disk lacks free space; the app was closed during migration; the current data folder (or current cache folder) or one of its subfolders was selected.

**Steps**:
1. The target folder must be empty or not exist yet; the app creates `LANSyncBox_Files` under the folder you pick;
2. Make sure the target disk has at least as much free space as the current cache size (shown at the bottom of the main window and in Settings);
3. Do not close the app during migration; closing the main window is blocked;
4. A failed migration rolls back automatically and keeps the original data in the old location — choose again after fixing the cause;
5. When done, confirm "Current cache location" and the new folder's size in Settings → Cache.