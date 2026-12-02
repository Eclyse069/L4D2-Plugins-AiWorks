# miuwiki_autoscar — SCAR 三连发↔全自动切换（v1.5h）

> 原版 v1.3h by Miuwiki、Harry Potter ｜ v1.5h 补丁 by DeepSeekV4.1 Flash ｜

## 本版新增：全自动模式"添加"后坐力

### 背景（为什么之前那版 cvar 没用）
原插件全自动模式靠 `m_bPredictWeapons = 0` 禁用客户端武器预测、由插件手动 SDKCall 开火。
**视角 punch（后坐力）是客户端预测侧的产物**——预测一关，引擎就不会产生任何后坐力，全自动本来准星就不跳。
所以 v1.4 那个"清零后坐力"的 cvar 是在移除一个根本不存在的东西，自然测不出效果。

### 本版做法（方向反转：主动注入）
每次全自动射击后，服务端直接往玩家视角写 `m_vecPunchAngle`：
- pitch 取**负值**（Source 里正=低头、负=抬枪口）→ 准星上跳
- 每发带 0.85~1.15 的随机抖动 + ±0.25° 横向随机 → 手感更自然
- 引擎自身的 punch 衰减会把它拉回正，连射时持续刷新 = 持续跳动

### cvar
| cvar | 默认 | 说明 |
|---|---|---|
| `miuwiki_autoscar_recoil` | **0** | 0=无后坐力（原版行为，准星不跳）；1=启用后坐力 |
| `miuwiki_autoscar_recoil_amount` | **1.5** | 每发跳动幅度（度）。建议 0.8=轻微 / 1.5=中等 / 2.5=明显 /2=三连发默认（CFG已将默认1.5改为2） |

两个 cvar 都可即时生效，无需重启或换图。写入 `cfg/sourcemod/miuwiki_autoscar.cfg` 可持久化。

## 沿用：FOV 枪声丢失修复（v1.4h）
切换全自动后改 FOV 会导致枪声消失——根因是 FOV 变更会把 `m_bPredictWeapons` 重置回 1，之后客户端判定无法开火、枪声（客户端预测侧播放）就没了。
修复：DHook 回调运行态分支里**每帧强制写回 0**，自愈式，成本为零。**本版完整保留。**

## 原有功能（未动）
- 按中键（按键可自定义）切换三连发↔全自动
- 全自动射速 `miuwiki_autoscar_cycletime`、装弹时间 `miuwiki_autoscar_reloadtime`
- 默认模式 `miuwiki_autoscar_default`、聊天通知 `miuwiki_autoscar_notify`、触发键 `miuwiki_autoscar_buttons`

## 文件
- 插件：`addons/sourcemod/plugins/miuwiki_autoscar.smx`
- 源码：`addons/sourcemod/scripting/miuwiki_autoscar.sp`
- 服务器旧版备份：`.smx.orig` / `.sp.orig`（test），`.orig2`（gua）

## 实测清单
1. `miuwiki_autoscar_recoil` = 0 → 全自动连射准星不跳（原版行为）
2. 改 1 → 连射时准星持续上跳，停火后回正
3. 调 `miuwiki_autoscar_recoil_amount` 找手感
4. 三连发模式不受影响
5. 切全自动后改 FOV，枪声仍然正常
