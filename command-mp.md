# 控制台指令列表（多人模式 / Multiplayer）

> **来源**：KrokoshaCasualties 多人模组（KrokoshaCasualtiesMP）
> 原版（单机）指令见 → [原版控制台指令列表](./command.md)
>
> **操作键**：与原版一致——回车执行、Tab 补全、上 / 下方向键翻历史
>
> **标记说明**：
> - [Add] 多人新增 ｜ [Enchant] 原版增强
> - [Server] 仅服务器 / 房主可执行
> - [Client] 仅本地执行（不转发服务器）
> - [Block] 客户端管理模式下被禁止远程执行
> - ⚠️ 需在**游戏世界已加载（已开局）​**时使用
>
> **参数符号约定**：
> - `<参数>`：**必填** ｜ `[参数]`：**可选** ｜ `a|b|c`：枚举三选一

---

## 一、玩家选择符（核心，几乎所有指令通用）

凡参数标为 `<player>` / `[player]`，或 `position` 位置参数，均可使用以下选择符：

| 选择符 | 含义 |
| --- | --- |
| `@a` | 所有玩家 |
| `@m` | 自己（执行者） |
| `@c` | 光标所指处的玩家 |
| `@r` | 随机一名玩家 |
| `玩家名` | 指定玩家（支持部分名称匹配） |

- **​`position` 扩展**：除原版 `cursor`/`player`/`random`/`x,y` 外，还可写 `plr:玩家名`（或 `player:玩家名`），解析为该玩家所在坐标
- **​`bool` 扩展**：除 `true`/`false` 外，还接受 `enable`/`disable`、以及数字（`0`=false，非 0=true）

---

## 二、联机执行机制

- **客户端管理模式**：客户端用 `admin` 进入管理模式后，输入的指令会**转发到服务器执行**（对全员生效）；属于「仅本地」名单的仍在本地跑，属于「禁用」名单的被服务器拒绝
- **作弊开关**：联机时绝大多数指令受服务器规则 `sv_cheats` / `AllowClientCheatCommands` 限制，关闭则报 `Cheats disabled`
- **​[Client] 仅本地指令**：`clear`、`noclip`、`copylog`、`volume`、`musicvolume`、`pixelate`、`spectate`、`fullbright`、`unchipped`、`echo`、`bind`、`addcustomcommand`、`removecustomcommand`、`framerate`、`setconsoleheight`、`setconsolecolor`
- **​[Block] 管理模式禁用指令**：`noclip`、`volume`、`musicvolume`、`adminpriv`、`pixelate`、`spectate`、`fullbright`、`music`、`echo`、`bind`、`addcustomcommand`、`removecustomcommand`、`framerate`、`setconsoleheight`、`setconsolecolor`

---

## 三、[Enchant] 原版指令的多人增强

| 指令 | 新增参数 | 多人能力 |
| --- | --- | --- |
| `tp` | `... <player>` | 传送指定玩家到目标位置 |
| `kill` | `[player]` | 击杀指定玩家 / `@a` 全场 |
| `heal` | `[player]` | 治疗指定玩家 / `@a` 全场 |
| `setbodyfield` | `... [player]` | 改指定玩家身体字段 |
| `setlimbfield` | `... [player]`；肢体名支持 `all` | 改指定玩家某肢体（或全部肢体）字段 |
| `addxp` | `... [player]` | 给指定玩家加技能经验 |
| `resetskills` | `[player]` | 重置指定玩家技能 |
| `alert` | — | 服务器执行时广播给所有客户端 |

> 此外：联机下绝大多数原版指令均加了作弊开关检查；`spawn` 被限制为**仅服务器**可执行

---

## 四、[Add] 连接与房间

### `starthost` [Client]
**参数**：`[int port]`

**功能**：以**主机**身份开服（仅主菜单可用）可只填端口号（自动补全为 `0.0.0.0:端口`），也可填完整 `ip:port`

### `startserver` [Client]
**参数**：`[int port]`

**功能**：启动**专用服务器**（你将没有玩家角色），参数同上

### `connect` [Client]
**参数**：`[ip:port]`

**功能**：作为**客户端**连接到服务器，省略则使用上次输入的地址

### `disconnect` [Client]
**参数**：无

**功能**：断开连接 / 关闭服务器

### `setlocalname`
**参数**：`<name>`

**功能**：设置自己的联机用户名（仅主菜单、且未联机时可用）

### `setlocalpassword`
**参数**：`<password>`

**功能**：设置自己的联机密码（仅主菜单、且未联机时可用）

### `maxplayers` [Client][Server]
**参数**：`<int>`

**功能**：设置服务器人数上限（范围 0~251）

---

## 五、[Add] 服务器管理（踢人 / 封禁 / 权限）

### `kick` [Server]
**参数**：`<player>`

**功能**：强制断开某玩家连接，可用 `@a` 踢出所有人（不含自己）

### `ban` [Server]
**参数**：`<player>`

**功能**：封禁玩家（写入封禁名单）并踢出

### `ipban` [Server]
**参数**：`<player>`

**功能**：IP 封禁玩家**仅直连 IP 模式可用**，Steam 模式会报错

### `banlist`
**参数**：无

**功能**：显示本地封禁名单内容及其文件路径

### `unban`
**参数**：`<SteamID|IP|名称>`

**功能**：从封禁名单中移除某人（按 SteamID、IP 或名称匹配）

### `adminpriv` [Server][Block]
**参数**：`<add|remove> <player>`

**功能**：给予 / 收回某玩家的服务器管理员权限

### `adminpriv-password` [Server][Block]
**参数**：`<password>`

**功能**：设置服务器管理员密码，**凡知道此密码者皆可获取管理权，请设强密码**

### `admin` [Client]
**参数**：`[password]`

**功能**：客户端开关**管理模式**——开启后可把指令转发到服务器执行并查看服务器日志已被白名单的玩家无需密码

### `setplrname` [Server]
**参数**：`<player> <新名>`

**功能**：强制重命名某玩家

### `setplrcolor` [Server]
**参数**：`<player> <颜色>`

**功能**：强制修改某玩家颜色颜色可填十六进制（如 `#FF0000`），也可填另一玩家名以取用其颜色

---

## 六、[Add] 玩家操作

### `give` ⚠️[Server]
**参数**：`<player> <item_id...>`
- `<item_id...>`：物品资源 ID，可一次填多个（见 [物品 ID 表](./itemid.md)）

**功能**：把一个或多个物品直接发放给指定玩家（自动拾取 / 装入）

**示例**：`give @a steak bandage`（给所有人一块牛排和一卷绷带）

### `respawn` ⚠️[Server]
**参数**：`<player> [position]`

**功能**：复活指定玩家省略位置时复活到光标处

### `clearinventory` ⚠️
**参数**：`[bool delete] [player]`
- `[delete]`：为 `true` 时**销毁**物品，否则仅**丢出**到地面

**功能**：清空指定玩家的全部物品（默认作用于自己）

### `godmode` [Server]
**参数**：`[bool]`

**功能**：开关无敌模式——持续复活并重置所有玩家的健康, 省略参数则切换开 / 关

### `spectate` [Client][Block]
**参数**：`[bool]`

**功能**：开关观察者模式（开启需满足作弊或规则允许的条件）

### `dumpbodyvars` ⚠️
**参数**：`[player]`

**功能**：打印某玩家身体的全部字段值，用于排查健康数据不同步问题默认作用于自己

---

## 七、[Add] 世界与环境

### `settile` ⚠️
**参数**：`<id> [x] [y]`

**功能**：把某格地块设为指定方块, ID省略坐标则作用于光标处

### `setfluid` ⚠️
**参数**：`<id> [x] [y]`

**功能**：把某格的流体设为指定液体，ID省略坐标则作用于光标处

### `earthquake` ⚠️[Server]
**参数**：`<now|enable|disable>`
- `now`：立即触发一次地震
- `enable`/`disable`：开关地震机制

**功能**：控制世界地震

### `radline` ⚠️[Server]
**参数**：`[bool]`

**功能**：激活 / 关闭辐射线（radline）省略参数则切换状态

### `skybg` ⚠️
**参数**：`[color skyColor] [float rainIntensity]`

**功能**：切换天空背景再次执行可移除；带参数时可自定义天空颜色与雨强度

### `snowbg` [Client]
**参数**：`[bool]`

**功能**：开关背景飘雪效果

### `map` [Server]
**参数**：`<debug|tutorial|vanilla>`

**功能**：在主菜单加载指定世界（调试 / 教程 / 正式）

### `zoom` ⚠️[Client]
**参数**：`<float zoom>`
- 数值越大看得越近；不可为 0

**功能**：缩放摄像机（非作弊状态下放大倍率受限）

### `telekinesis` [Client]
**参数**：`[bool]`

**功能**：开关"念力"模式——按住鼠标中键可拖动非本地的物体 / 角色

---

## 八、[Add] 游戏规则

### `rule` [Server]
**参数**：`<rule名> <value>`
- `<rule名>`：可 Tab 补全，候选来自 `KrokoshaMultiplayerGameRules` 的所有字段
- 布尔规则可填 `enable`/`disable`/数字

**功能**：设置一条多人游戏规则并广播给全员

**示例**：`rule sv_cheats enable`

### `currentrules` [Client]
**参数**：无

**功能**：列出当前所有多人游戏规则及其取值

### `resetrules`
**参数**：无

**功能**：把所有多人游戏规则重置为默认值

---

## 九、[Add] 聊天 / 音频 / 杂项

### `say`
**参数**：`<message>`

**功能**：在聊天框发送一条消息（需已联机）

### `chatspy`
**参数**：`[bool]`

**功能**：强制显示并记录所有聊天消息（非作弊状态下仅本地记录）

### `chatboxpos` [Client]
**参数**：`[Xpos] [Ypos] [Xsize] [Ysize] [scale]`（均为 0\~1 的比例值，已过时）

**功能**：设置聊天框位置与大小无参数则重置

### `chatpreview` [Client]
**参数**：`[bool]`（已过时）

**功能**：开关聊天文本预览

### `talker-on-cursor-say` [Client]
**参数**：`<text>`

**功能**：劫持光标处物体的 Talker 组件，让它"说话"

### `musicvolume` [Client]
**参数**：`<float>`（0\~1）

**功能**：设置自定义背景音乐音量

### `audio-only-on-focus` [Client]
**参数**：`[bool]`

**功能**：开关"仅窗口聚焦时播放声音"

### `loadcustommusic` [Server]
**参数**：无

**功能**：服务器立即重新加载全部自定义音乐

### `setpref`
**参数**：`<pref名> <value>`
- 可选 pref：`loot`、`trap`、`lootloss`、`trapincrease`、`radlinedisable`、`unchipped`（后两者为布尔）

**功能**：设置开局相关偏好（PlayerPrefs）并即时刷新

### `printposition` [Client]
**参数**：`<position>`

**功能**：把某位置 / 玩家选择符解析成实际坐标并打印

### `win32setwindowtitle` [Client]
**参数**：`<text>`

**功能**：修改游戏窗口标题（Windows）

### `mpdumplocale` [Client]
**参数**：`[语言代码]`

**功能**：导出多人模组的本地化文本（建议从日志文件复制，控制台会清除格式）

### `mpverbose` [Client]
**参数**：`[bool]`

**功能**：开关详细日志与调试界面

### `syncinfo` [Client]
**参数**：`[bool]`

**功能**：在物体上显示调试用的同步信息

### `syncreset`
**参数**：无

**功能**：注销所有已注册的网络物体（**可能加剧不同步，慎用**）

### `rgblights` [Client]
**参数**：无

**功能**：彩蛋——切换 RGB 灯光效果
