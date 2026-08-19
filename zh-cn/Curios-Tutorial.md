# 饰品添加快速实践指南

> **声明**：本文档由 AI 基于整合包实际代码分析生成，供快速上手参考。若与游戏内实际行为或最新代码存在出入，请以项目源码为准。

本指南目标：**从零添加一个可用的饰品**——注册物品、挂进饰品槽位、绑定策略效果、添加提示与翻译；最后补充**如何新建一个全新的饰品槽位**。

我们将添加一个**测试饰品**（`kubejs:lucky_charm`，幸运护符）：放入饰品槽后，玩家击杀怪物时回复 1 点生命。

## 概念速览

- **饰品 = 物品 + 槽位 + 策略**。物品通过 `curios:xxx` 标签决定能放进哪个槽位；策略决定它做什么；
- **策略注册**：`RegistryCuriosStrategy(new CuriosStrategyModel('物品ID').addStrategy(事件, 函数))`，函数签名固定 `(customData, event, curiosItem)`——第三个参数就是饰品自身的物品堆，可读写 NBT 实现"成长型"饰品；
- **可用事件**（见 [curios_strategy_model.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/server_scripts/model/curios/curios_strategy_model.js)）：`entity_spawned`（生物生成时）/ `entity_death`（死亡时）/ `entity_kill`（击杀时）/ `chest_loot`（开箱战利品）/ `new_day`（新的一天）；
- 策略的遍历主体是**佩戴该饰品的玩家**：框架扫描玩家饰品栏里所有已注册物品并触发对应策略。

## 全流程图

```mermaid
flowchart TD
    start([开始]) --> s1["① 注册饰品物品<br/>（第2节）"]
    s1 --> s2["② 创建策略效果文件<br/>（第3节 · 核心）"]
    s2 --> s3["③ 添加提示文字与翻译<br/>（第4节）"]
    s3 --> extra{"需要新槽位？"}
    extra -- 是 --> s5["⑤ 新建饰品槽位<br/>（第6节）"]
    extra -- 否 --> reboot
    s5 --> reboot{{"保存 → 完全重启游戏<br/>（改了第2节必须重启）"}}
    reboot --> s6{"⑥ 进游戏验证<br/>（第7节）"}
    s6 -- 有效果 --> done([完成])
    s6 -- 没效果/报错 --> debug["排查问题<br/>（第8节）"]
    debug -- 修改后再测 --> s6
```

---

## 目录

1. [总览：要改哪些文件](#1-总览要改哪些文件)
2. [第一步：注册饰品物品](#2-第一步注册饰品物品)
3. [第二步：创建策略效果文件](#3-第二步创建策略效果文件)
4. [第三步：添加提示文字与翻译](#4-第三步添加提示文字与翻译)
5. [进游戏验证](#5-进游戏验证)
6. [常见问题排查](#6-常见问题排查)
7. [进阶：新建饰品槽位](#7-进阶新建饰品槽位)
8. [改动清单](#8-改动清单)

---

## 1. 总览：要改哪些文件

| # | 文件 | 做什么 |
|---|---|---|
| ① | [startup_scripts/item/curios/oath.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/startup_scripts/item/curios/oath.js)（或新建同类文件） | 追加物品注册 |
| ② | `kubejs/server_scripts/domain/item/curios/oath/lucky_charm.js` | 新建（效果 + 登记） |
| ③ | `kubejs/client_scripts/tooltips/curios/oath/lucky_charm.js` | 新建（提示文字） |
| ④ | [assets/kubejs/lang/zh_cn.json](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/assets/kubejs/lang/zh_cn.json) | 追加翻译 |
| 贴图 | `kubejs/assets/kubejs/textures/item/curios/lucky_charm.png` | 16×16 图片（可选） |

> 示例把饰品挂进现有的**誓言（oath）槽位**；想做其他系列（熏香/奇迹）放对应目录即可。新建槽位见第 7 节。

---

## 2. 第一步：注册饰品物品

**操作**：打开 [startup_scripts/item/curios/oath.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/startup_scripts/item/curios/oath.js)，在 `StartupEvents.registry` 花括号内追加：

```js
event.create('kubejs:lucky_charm', 'basic')
    .texture('kubejs:item/curios/lucky_charm')
    .maxStackSize(1)
    .attachCapability(CuriosCapabilityBuilder.CURIOS.itemStack()
        .canEquip(() => true)
        .canUnequip(() => true)
    )
    .tag('curios:oath')
```

各行的意思：

- `create('kubejs:lucky_charm', 'basic')` —— 物品 ID 必须以 `kubejs:` 开头，后面所有步骤都要用它；
- `attachCapability(...)` —— 挂载 Curios 能力，饰品**必须**有这段，照抄即可；
- `tag('curios:oath')` —— **决定能放进哪个槽位**（oath = 誓言槽）。换成 `curios:incense` / `curios:miracle` / `curios:memory` 就挂到对应槽；
- `maxStackSize(1)` —— 饰品固定 1。

---

## 3. 第二步：创建策略效果文件

**操作**：新建文件 `kubejs/server_scripts/domain/item/curios/oath/lucky_charm.js`，写入以下**完整内容**：

```js
// priority: 500

/**
 * @param {OrganEventCustomData} customData
 * @param {Internal.LivingDeathEvent} event
 * @param {Internal.ItemStack} curiosItem
 */
function LuckyCharmEntityKill(customData, event, curiosItem) {
    const killer = event.source.actual
    if (!killer) return
    killer.heal(1)
}

RegistryCuriosStrategy(
    new CuriosStrategyModel('kubejs:lucky_charm')
        .addStrategy('entity_kill', LuckyCharmEntityKill)
)
```

**必须遵守的几条**：

1. 第一行 `// priority: 500` **不能省**；
2. 策略函数固定 3 个参数：`(customData, event, curiosItem)`。`event.entity` 是事件主体（如被杀的生物），`event.source.actual` 是凶手（通常是佩戴者）；`curiosItem` 是饰品堆本身；
3. `CuriosStrategyModel('kubejs:lucky_charm')` 里的 ID 必须与第一步完全一致；
4. 换事件名就能换触发时机：

| 想让饰品…… | 事件名填…… | 参考 |
|---|---|---|
| 影响新生成的怪（强化怪物/写词条） | `entity_spawned` | [growing_oath.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/server_scripts/domain/item/curios/oath/growing_oath.js) |
| 玩家击杀时 | `entity_kill` | [eternal_miracle.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/server_scripts/domain/item/curios/miracle/eternal_miracle.js) |
| 任何生物死亡时 | `entity_death` | [growing_oath.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/server_scripts/domain/item/curios/oath/growing_oath.js) |
| 玩家死亡时 | `entity_death`（函数里判 `event.entity.isPlayer()`） | [growing_oath.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/server_scripts/domain/item/curios/oath/growing_oath.js) |
| 开箱拾取战利品时 | `chest_loot` | [eternal_incense.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/server_scripts/domain/item/curios/incense/eternal_incense.js) |
| 每天一次（成长计数） | `new_day` | [growing_oath.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/server_scripts/domain/item/curios/oath/growing_oath.js) |

**成长型饰品写法**：用 `curiosItem` 的 NBT 存数据，`entity_kill` 里累加、`new_day` 里自增：

```js
const nbt = curiosItem.getOrCreateTag()
nbt.putInt('value', nbt.getInt('value') + 1)
curiosItem.setNbt(nbt)
```

参考 [eternal_miracle.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/server_scripts/domain/item/curios/miracle/eternal_miracle.js)（击杀冰冻生物积攒 `value`）。

> 注意：`entity_spawned` 事件只有当**佩戴者玩家在 128 格内**时才会为新生成生物触发（框架限制，见 [entity_spawn.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/server_scripts/domain/event/type/entity_spawn.js)）。

---

## 4. 第三步：添加提示文字与翻译

**操作**：新建 `kubejs/client_scripts/tooltips/curios/oath/lucky_charm.js`：

```js
// priority: 900
ApplyMultiStateTooltip(new MultiStateTooltip('kubejs:lucky_charm')
    .addDefault(Text.translatable('tooltips.kubejs.lucky_charm.default.1').gray())
    .addShift(Text.translatable('tooltips.kubejs.lucky_charm.shift.1'))
)
```

> 饰品提示用 `ApplyMultiStateTooltip`（器官用 `RegistryOrganTooltip`，两者来自同一套 [MultiStateTooltip](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/client_scripts/model/multi_state_tooltip_model.js) 框架）。同系列饰品共享的"按住 Shift/Ctrl 查看说明"文案可用 `setShiftDescription(...)` 等方法设置，参考 [growing_oath.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/client_scripts/tooltips/curios/oath/growing_oath.js)。

**翻译**：[zh_cn.json](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/assets/kubejs/lang/zh_cn.json) 追加：

```json
"item.kubejs.lucky_charm": "幸运护符",
"tooltips.kubejs.lucky_charm.default.1": "击杀怪物时回复 1 点生命",
"tooltips.kubejs.lucky_charm.shift.1": "幸运女神眷顾着你"
```

---

## 5. 进游戏验证

1. **保存全部文件 → 完全重启游戏**（第一步动了 startup_scripts）；
2. 进存档，输入命令：
   ```
   /give @s kubejs:lucky_charm
   ```
3. 把饰品放进**誓言**饰品槽（`tag('curios:oath')` 决定）；
4. **测效果**：打一只怪 → 每次击杀应回复 1 点生命（先让自己受点伤便于观察）；
5. **测显示**：鼠标悬停看简介，按住 Shift 看详情。

调试时可临时在策略函数开头加一行打印，`/kubejs reload server_script` 后看 `logs/latest.log`：

```js
console.log(`[幸运护符调试] 触发了！凶手=${killer.username ?? killer.type}`)
```

---

## 6. 常见问题排查

| 症状 | 原因与解法 |
|---|---|
| 物品放不进饰品槽 | `tag('curios:槽位名')` 拼错；或物品没挂 `attachCapability` |
| 装上没效果 | 两处物品 ID 不一致（第一步 create、第二步 CuriosStrategyModel）；或事件名拼写错误 |
| 策略函数报错 | `event.source.actual` 可能为 null（如摔落伤害），用前判空 |
| 提示显示英文键名原文 | 翻译键与第三步代码不一致，或 zh_cn.json 逗号语法错误 |
| `entity_spawned` 不触发 | 佩戴玩家距离生成点超过 128 格（框架设计如此） |
| 想看报错详情 | `logs/latest.log` 搜 `Error`，KubeJS 会标明文件和行号 |

---

## 7. 进阶：新建饰品槽位

现有槽位：**熏香 incense / 回忆 memory / 奇迹 miracle / 誓言 oath / 见证 witness**（[data/kubejs/curios/slots/](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/data/kubejs/curios/slots/)）。要新建一个槽位（以 `trinket` 为例）需要 3 处改动：

**① 槽位定义**：新建 `kubejs/data/kubejs/curios/slots/trinket.json`：

```json
{
    "add_cosmetic": false,
    "order": 1046,
    "icon": "kubejs:slot/trinket",
    "validators": ["curios:tag"]
}
```

- `order`：槽位在饰品界面里的排序值；
- `icon`：空槽位图标贴图路径；
- `validators: ["curios:tag"]`：按标签校验可放入物品（配合物品上的 `curios:trinket` 标签）。

**② 槽位贴图**：放置 `kubejs/assets/kubejs/textures/slot/trinket.png`（18×18 空槽图标，参考 [slots/](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/assets/kubejs/textures/slot/) 现有图标）。

**③ 翻译**：zh_cn.json 追加槽位名：

```json
"curios.identifier.trinket": "小饰",
```

之后注册物品时打 `.tag('curios:trinket')` 即可放入新槽位。槽位 JSON 属数据包，`/reload` 生效。

---

## 8. 改动清单

| # | 文件 | 改动 |
|---|---|---|
| ① | `startup_scripts/item/curios/oath.js` | 追加 `event.create(...)` 一段 |
| ② | `server_scripts/domain/item/curios/oath/lucky_charm.js` | 新建（完整代码见第 3 节） |
| ③ | `client_scripts/tooltips/curios/oath/lucky_charm.js` | 新建（提示文字） |
| ④ | `assets/kubejs/lang/zh_cn.json` | 追加翻译 |
| 贴图 | `assets/kubejs/textures/item/curios/lucky_charm.png` | 16×16 png（可选） |
| 新槽位（可选） | `data/kubejs/curios/slots/trinket.json` + 槽位贴图 + `curios.identifier.trinket` | 见第 7 节 |

**换个饰品做？** 全局替换 `lucky_charm` 为新 ID、换一个槽位标签、照第 3 节的事件表换事件——流程完全相同。
