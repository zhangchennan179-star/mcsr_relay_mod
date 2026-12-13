# MCSR Relay · 双人接力速通

一个用于 Minecraft **1.16.1 Fabric** 的双人接力（Relay）速通模组：两人共享同一个世界，每隔一段时间自动交换操控权，被换下的人进入旁观并自动跟随对方视角。

A two-player relay speedrun mod for **Minecraft 1.16.1 Fabric**. Both players share one world and automatically swap control at a fixed interval; the player who is swapped out becomes a spectator and follows the runner's camera.

> 版本 / Version: **1.0.0** · Minecraft **1.16.1** · Fabric

---

## 中文

### 特性

- **自动接力**：可设置换人间隔（15–600 秒），到点自动交换操控权，也可手动「立即换人」
- **状态迁移**：换人时自动迁移位置、维度、血量、饥饿、经验、背包、末影箱、药水效果
- **旁观跟随**：被换下的玩家自动进入旁观，镜头强制吸附在当前玩家身上；对方死亡重生或换维度后自动重新吸附
- **旁观状态条**：底部显示当前玩家的快捷栏、血量、饥饿、护甲、经验条（原版样式）
- **查看背包**：旁观者按 **E** 打开当前玩家的物品栏（只读）
- **服务端权威计时**：两人显示完全一致的计时与分段
- **分段计时**：开始 / 进入下界 / 进入堡垒遗迹 / 进入下界要塞 / 找到要塞 / 进入末地 / 击杀末影龙
- **房间设置**：主机可开关「死亡不掉落」（`gamerule keepInventory`）
- **中文 / English**：界面文本跟随游戏语言设置自动切换
- **无中心服务器**：局域网（Radmin 虚拟局域网）直连，不依赖第三方中继

### 环境要求

| 项目 | 版本 |
|---|---|
| Minecraft | 1.16.1 |
| Fabric Loader | ≥ 0.14.14 |
| Fabric API | 0.18.0+build.387-1.16.1 |
| Java | 8+ |

### 安装

1. 安装 Fabric Loader 1.16.1
2. 把 `mcsr_relay-1.0.0.jar` 和 **Fabric API** 一起放进 `mods/` 文件夹
3. **双方必须安装完全相同的模组版本**

### 快速开始

#### 主机

1. 进入（或创建）单人世界
2. 按 `Esc` → 暂停菜单底部点「双人接力」
3. 设置换人间隔、是否「死亡不掉落」
4. 点「开放到局域网」，界面底部会显示 `26.x.x.x:端口`
5. 点「复制地址」，发给队友
6. 队友进来后点「开始接力」

> 主机不需要单独开服务器，直接在单人世界里开房即可。

#### 客机

1. 主菜单点 Realms 左侧的小图标（或主菜单的「双人接力」按钮）
2. 粘贴队友给的地址（`IP` 或 `IP:端口`）
3. 点「加入房间」

#### 虚拟局域网（Radmin VPN）

1. 双方安装 [Radmin VPN](https://www.radmin-vpn.com/)
2. 一方「创建网络」并设置名称/密码，另一方「加入网络」
3. 模组会自动识别 `26.x.x.x` 网段的虚拟 IP 作为房间号
4. 若显示的是 `192.168.x.x`，说明没走 Radmin，但**同一局域网内依然可以直连**

### 操作说明

| 操作 | 说明 |
|---|---|
| `Esc` → 双人接力 | 打开房间设置（仅主机可见控制项） |
| 主菜单图标 | 粘贴地址加入房间 |
| `E`（旁观时） | 查看当前玩家的物品栏，再按 `E` 或 `Esc` 关闭 |

### 死亡与重生

- 死亡后按原版方式点「重生」即可，**不会换人、不会重置世界**
- 主机可在房间设置里开启「死亡不掉落」，直接切换 `gamerule keepInventory`
- 旁观者镜头会在对方重生后自动吸附回去

### 已知限制

- 仅支持 **2 人**
- 不内置语音，请自行使用外部语音软件
- 没有中心服务器，因此无法实现短房间号；房间号即虚拟局域网 IP

### 常见问题

**Q：主菜单看不到入口？**
模组未加载或版本不匹配，检查 `mods/` 与 Fabric API。

**Q：客机加入后看不到计时？**
确认主机已经点过「开始接力」，且双方模组版本一致。

**Q：开放局域网失败？**
25565–25575 端口可能被占用，关闭其他占用端口的程序后重试。

**Q：界面是英文/中文？**
跟随游戏「选项 → 语言」自动切换。

---

## English

### Features

- **Automatic relay**: configurable swap interval (15–600s), plus a manual "Swap Now"
- **State transfer**: position, dimension, health, hunger, XP, inventory, ender chest and potion effects are migrated on every swap
- **Spectator follow**: the swapped-out player becomes a spectator whose camera is locked to the runner; it re-attaches automatically after the runner dies, respawns or changes dimension
- **Spectator status bars**: hotbar, health, hunger, armor and XP bar of the runner, drawn in vanilla style
- **Inventory peek**: spectators press **E** to view the runner's inventory (read-only)
- **Server-authoritative timer**: both players always see the same time and splits
- **Splits**: Start / Enter Nether / Enter Bastion / Enter Fortress / Find Stronghold / Enter End / Kill Dragon
- **Room settings**: host can toggle "Keep Inventory" (`gamerule keepInventory`)
- **Chinese / English**: UI text follows the in-game language setting
- **No central server**: direct LAN connection over Radmin VPN, no third-party relay

### Requirements

| Item | Version |
|---|---|
| Minecraft | 1.16.1 |
| Fabric Loader | ≥ 0.14.14 |
| Fabric API | 0.18.0+build.387-1.16.1 |
| Java | 8+ |

### Installation

1. Install Fabric Loader for 1.16.1
2. Put `mcsr_relay-1.0.0.jar` and **Fabric API** into the `mods/` folder
3. **Both players must use exactly the same mod version**

### Quick Start

#### Host

1. Enter (or create) a singleplayer world
2. Press `Esc` → click **Two-Player Relay** at the bottom of the pause menu
3. Set the swap interval and "Keep Inventory"
4. Click **Open to LAN**; the address `26.x.x.x:port` appears at the bottom
5. Click **Copy Address** and send it to your teammate
6. Once they join, click **Start Relay**

#### Guest

1. On the title screen, click the small icon left of **Realms** (or the "Two-Player Relay" button)
2. Paste the address (`IP` or `IP:port`)
3. Click **Join Room**

#### Virtual LAN (Radmin VPN)

1. Both players install [Radmin VPN](https://www.radmin-vpn.com/)
2. One creates a network, the other joins it
3. The mod automatically detects the `26.x.x.x` virtual IP as the room address
4. If you see a `192.168.x.x` address, Radmin is not active — direct connection still works on the same LAN

### Controls

| Action | Description |
|---|---|
| `Esc` → Two-Player Relay | Open room settings (host controls only) |
| Title screen icon | Paste an address to join |
| `E` (as spectator) | View the runner's inventory; press `E` or `Esc` to close |

### Death & Respawn

- After dying, click **Respawn** as usual — no swap and no world reset
- The host can enable "Keep Inventory" to toggle `gamerule keepInventory`
- The spectator camera re-attaches automatically after the runner respawns

### Known Limitations

- **2 players** only
- No built-in voice chat
- No central server, so there are no short room codes; the room address is the virtual LAN IP

### FAQ

**Q: The entry point is missing on the title screen?**
The mod is not loaded or the version mismatches. Check `mods/` and Fabric API.

**Q: The guest sees no timer after joining?**
Make sure the host clicked "Start Relay" and both sides run the same mod version.

**Q: "Open to LAN" fails?**
Ports 25565–25575 may be occupied. Close whatever is using them and retry.

**Q: Chinese or English UI?**
It follows the in-game language in Options → Language.

---

## License

All Rights Reserved.
