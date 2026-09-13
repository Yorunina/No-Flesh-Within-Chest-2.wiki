# Tetra 工具添加快速实践指南

目标：**为 Tetra 模组工具添加自定义模块（武器头/刃/柄/绑定）+ 图纸解锁 + 打磨链 + 特效**。以现有的**饕餮镰刃（gula_scythe，双头武器头）**为主线走完全流程；需要消耗护甲能量的模块另见 [探知接口](#12-tetrawear能量与探知接口)。

当前整合包环境：**Tetra `>=6.17`** + **Tetra JS**（硬依赖 TetraWear）+ **TetraWear 护甲能量/闪避**。MoreRequirement **不要再装**——图纸需求 / 合成效果已经并进 Tetra JS。

**前置依赖 mod**：

| mod | 提供的能力 |
|---|---|
| Tetra `>=6.17` | 数据驱动的模块化工具（modules / schematics / improvements）；6.17 起与 TetraWear 配套 |
| Tetra JS | `TetraJSUtils` / `TetraJSEvents` / `TetraCustomRequirement` / `TetraCustomCraftingEffect*` / `TetraWearHelper` / 属性条 |
| TetraWear | 模块化护甲、共享能量池、闪避、温度、潜行；**没有 `energy_max` 属性** |
| LootJS | 战利品类效果入口（掉落修改） |
| tetra insight | 材料悬停档案（H 键全息）；KubeJS 侧通过 MAA 绑定 `MaterialInsightIndex` 等 |

## Tetra 工具系统三分钟入门

Tetra 工具 = **基础物品（剑/双头工具/单头工具/弓/盾…）+ 可替换模块**。护甲是另一套物品：`tetrawear:modular_helmet/chest/leggings/boots`，模块同样走数据包。本整合包通过**数据包 + KubeJS** 添加自定义内容，常见 7 层：

1. **模块（module）** `data/tetra/modules/<工具类型>/<模块名>.json` — 能装在哪些槽位、用什么材料、提供什么属性和**效果（effect）**数值；
2. **图纸（schematic）** `data/tetra/schematics/<工具类型>/...` — 工作台怎么造：消耗材料、产出哪个模块；
3. **图纸解锁（requirement）** — 数据包写 `tetrajs:custom`，startup 里 `TetraCustomRequirement.register(key, ctx => ...)`；不写 requirement = 默认可见；
4. **打磨（hone + improvement）** — 给已装模块附加等级化增益（I→IV）；
5. **效果脚本（effect）** `server_scripts/domain/item/tetra/effect/*.js` — 数据只写数值，**行为在脚本里实现**；
6. **属性条（stat bar）** `client_scripts/domain/tetra/stat_bar/*.js` — `TetraJSEvents.registerStatBar`，工作台/全息属性面板才看得到自定义效果；
7. **贴图 + 翻译** — 贴图放 `assets/tetra/textures/item/module/...`（**tetra 命名空间**），翻译键以 `tetra/` / `tetra.` 开头。

**核心契约**：效果键（如 `kubejs:devour_blood`）是数据与脚本间的唯一约定——数据 JSON 里写等级/效率，脚本用 `getEffectLevel(stack, 'kubejs:devour_blood')` 读取。

```mermaid
flowchart TD
    m["① 模块定义<br/>modules/double/test_scythe.json"] --> s["② 图纸<br/>schematics/double/test_scythe/..."]
    s --> r["③ 图纸解锁（可选）<br/>tetrajs:custom + TetraCustomRequirement"]
    s --> h["④ 打磨链（可选）<br/>hone_*.json + improvements/*.json"]
    m --> e["⑤ 效果脚本<br/>effect/test_scythe.js"]
    e --> b["⑥ 属性条<br/>stat_bar/test_effect.js"]
    m --> t["⑦ 贴图 + 图标 + 翻译"]
    r --> v{{"/reload 后进工作台验证"}}
    h --> v
    e --> v
    b --> v
```

---

## 目录

1. [添加模块的步骤](#1-添加模块的步骤)
2. [第一步：注册模块](#2-第一步注册模块)
3. [第二步：注册图纸](#3-第二步注册图纸)
4. [第三步：图纸解锁（可选）](#4-第三步图纸解锁可选)
5. [第四步：打磨链（可选）](#5-第四步打磨链可选)
6. [第五步：效果脚本](#6-第五步效果脚本)
7. [第六步：客户端属性条](#7-第六步客户端属性条)
8. [第七步：贴图与图标](#8-第七步贴图与图标)
9. [第八步：翻译](#9-第八步翻译)
10. [进游戏验证](#10-进游戏验证)
11. [常见问题排查](#11-常见问题排查)
12. [TetraWear：能量与探知接口](#12-tetrawear能量与探知接口)
13. [改动清单](#13-改动清单)
14. [附录：速查表](#14-附录速查表)

---

## 1. 添加模块的步骤

| 步骤 | 文件 | 做什么 |
|---|---|---|
| ① | `kubejs/data/tetra/modules/double/test_scythe.json` | 新建：模块定义 |
| ② | `kubejs/data/tetra/schematics/double/test_scythe/test_scythe.json` | 新建：图纸 |
| ③ | `startup_scripts/item/tetra/schematic_show/<名>.js` | 可选：`TetraCustomRequirement` |
| ④ | `schematics/.../hone_*.json` + `improvements/double/test_scythe/*.json` | 可选：打磨链 |
| ⑤ | `kubejs/server_scripts/domain/item/tetra/effect/test_scythe.js` | 新建：效果脚本 |
| ⑥ | `kubejs/client_scripts/domain/tetra/stat_bar/test_effect.js` | 新建：属性条 |
| ⑦⑧ | `kubejs/assets/tetra/textures/...` + `zh_cn.json` | 贴图 + 翻译 |

> **命名空间警告**：Tetra 的数据与贴图全部放在 **tetra 命名空间**（`data/tetra/...`、`assets/tetra/...`），与器官系统的 `kubejs:` 完全不同。放错命名空间即加载不到。
>
> **TetraWear 护甲**同样写 `data/tetra/modules` / `schematics`，物品 ID 是 `tetrawear:modular_*`，不要用 Tetra JS 的 `EquipModularItem` 冒充护甲。

---

## 2. 第一步：注册模块

参照 [gula_scythe.json](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/data/tetra/modules/double/gula_scythe.json)，新建 `kubejs/data/tetra/modules/double/test_scythe.json`：

```json
{
    "replace": true,
    "type": "tetra:multi_major_module",
    "slots": ["double/head_left", "double/head_right"],
    "slotSuffixes": ["_left", "_right"],
    "improvements": [
        "tetra:double/test_scythe/",
        "tetra:double/shared_head/",
        "tetra:double/shared/",
        "tetra:shared/"
    ],
    "variants": [
        {
            "materials": ["tetra:gem/", "tetra:wood/", "tetra:stone/", "tetra:metal/"],
            "key": "test_scythe/",
            "attributes": {
                "generic.attack_damage": 1.5,
                "generic.attack_speed": -1.5
            },
            "aspects": { "block_breaker": 1, "edged_weapon": 2, "breakable": 2 },
            "effects": { "sweepingStrike": 1, "sweeping": 1 },
            "durability": -10,
            "extract": {
                "primaryAttributes": { "generic.attack_damage": 3 },
                "primaryEffects":   { "kubejs:test_effect": [1, -0.5] },
                "tertiaryEffects":  { "kubejs:test_effect": [0, 2] },
                "durability": 0.6,
                "integrity": -1,
                "magicCapacity": 1,
                "glyph": {
                    "textureLocation": "tetra:textures/gui/custom_glyph.png",
                    "textureX": 64
                },
                "availableTextures": ["metal"],
                "models": [{ "location": "tetra:item/module/double/head/test_scythe/" }]
            }
        }
    ]
}
```

**关键字段**：

- `type`：
  - 多槽位大件（双头左右刃）用 `tetra:multi_major_module`；
  - 单槽位主模块（如 `sword/hilt`）用 `tetra:basic_major_module`；
  - 副模块 / 绑定 / 护手（如 `double/binding`、`sword/guard`）用 `tetra:basic_module`；
- `slots` / `slotSuffixes`：模块占用的槽位及贴图后缀。双头武器头 = `double/head_left + right`；绑定 = `double/binding` 或 `single/binding`。合法槽位参考 Tetra / TetraWear 自带模块；
- `variants`：按**材料类别**分组。`materials` 填材料前缀（`tetra:metal/` = 所有金属类材料，定义在 `data/tetra/materials/`）；
- `extract`：随材料品质浮动的部分——
  - `primaryEffects` / `tertiaryEffects`：`"效果键": [等级, 效率]`。材料硬度等会放大 primary 项；**等级/效率的含义由效果脚本决定**；
  - `glyph`：图纸/模块在 GUI 里的小图标；
  - `availableTextures`：模块支持的材料纹理名；
  - `models[].location`：**贴图目录的映射**。

---

## 3. 第二步：注册图纸

参照 [gula_scythe 图纸](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/data/tetra/schematics/double/gula_scythe/gula_scythe.json)，新建 `kubejs/data/tetra/schematics/double/test_scythe/test_scythe.json`：

```json
{
    "replace": true,
    "slots": ["double/head_left", "double/head_right"],
    "keySuffixes": ["_left", "_right"],
    "materialSlotCount": 1,
    "materialRevealSlot": 0,
    "rarity": "temporary",
    "displayType": "major",
    "glyph": {
        "textureLocation": "tetra:textures/gui/custom_glyph.png",
        "textureX": 64
    },
    "outcomes": [
        {
            "materials": ["tetra:gem/", "tetra:wood/", "tetra:stone/", "tetra:metal/"],
            "countFactor": 2,
            "moduleKey": "double/test_scythe",
            "moduleVariant": "test_scythe/"
        }
    ]
}
```

- `materialSlotCount`：需要放几格材料（双头两边各一件 → `countFactor: 2`）；
- `rarity`：本包实际在用的值包括 `temporary`（阅后即焚类）、`hone`（打磨）、`inspired`（灵感/卷轴类）、`basic`（常驻可见）、`infinite`（创世工艺成长链）；
- `displayType`：主模块 `major`，绑定/副件 `minor`；
- **不写 `requirement` = 默认对所有玩家可见**。整合包内多数自定义模块会再加 `tetrajs:custom`（见下一步）。新武器若无解锁需求，不要默认生成 requirement。

---

## 4. 第三步：图纸解锁（可选）

旧的「客户端改原理图列表」路径（`TetraJSEvents.workbenchTileUpdateSchematicList`）**已经不用**。当前做法：

1. 图纸 JSON 加：

```json
"requirement": {
    "type": "tetrajs:custom",
    "key": "test_scythe"
}
```

2. startup 注册同名函数（参照 [gula_scythe.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/startup_scripts/item/tetra/schematic_show/gula_scythe.js)）：

```js
// priority: 500
// kubejs/startup_scripts/item/tetra/schematic_show/test_scythe.js
TetraCustomRequirement.register('test_scythe', ctx => {
    const player = ctx.player
    const level = ctx.world
    const stack = ctx.targetStack
    if (!level || level.isClientSide()) {
        if (AStagesClient.serverAndPlayerHasStage('ftb_genesis_process_done')) return true
    } else {
        if (AStages.serverAndPlayerHasStage(player, 'ftb_genesis_process_done')) return true
    }
    // TODO: 具体解锁条件（预锻件 / 耐久 / 挖掘速度 / 阶段）
    return false
})
```

- `key` 必须与图纸里的 `tetrajs:custom` **逐字一致**；
- 建议放 `startup_scripts`，保证数据包加载前已登记；
- 全息文本键：`tetrajs.holo.custom_requirement.<key>`（需要自己补翻译）；
- Tetra JS 还内置了 `tetrajs:advancement` / `dimension` / `biome` / `and` 组合之外的一批需求类型，以及 `TetraCustomCraftingEffect` / `TetraCustomCraftingEffectCondition`（灵感卷轴合成效果范例在 `startup_scripts/item/tetra/crafting_effects/`）。本教程只要求会用 `tetrajs:custom`。

---

## 5. 第四步：打磨链（可选）

打磨 = 给**已安装的模块**逐级附加增益。两份文件配合：

**增益定义** `kubejs/data/tetra/improvements/double/test_scythe/test_effect.json`（数组，每级一项），参照 [devour_blood.json](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/data/tetra/improvements/double/gula_scythe/devour_blood.json)：

```json
[
    { "key": "scythe/test_effect", "level": 1, "integrity": -1, "effects": { "kubejs:test_effect": [0, 1] } },
    { "key": "scythe/test_effect", "level": 2, "integrity": -1, "effects": { "kubejs:test_effect": [0, 2] } },
    { "key": "scythe/test_effect", "level": 3, "integrity": -1, "effects": { "kubejs:test_effect": [0, 3] } },
    { "key": "scythe/test_effect", "level": 4, "integrity": -1, "effects": { "kubejs:test_effect": [0, 5] } }
]
```

**打磨图纸** `schematics/double/test_scythe/hone_test_effect_1.json`（每级一份），参照 [hone_devour_blood_1.json](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/data/tetra/schematics/double/gula_scythe/hone_devour_blood_1.json)：

```json
{
    "replace": true,
    "slots": ["double/head_left", "double/head_right"],
    "keySuffixes": ["_left", "_right"],
    "materialSlotCount": 0,
    "hone": true,
    "rarity": "hone",
    "displayType": "major",
    "glyph": { "textureLocation": "tetra:textures/gui/custom_glyph.png", "textureX": 64 },
    "requirement": {
        "type": "tetra:and",
        "requirements": [
            { "type": "tetra:or", "requirements": [
                { "type": "tetra:module", "module": "double/test_scythe_right" },
                { "type": "tetra:module", "module": "double/test_scythe_left" }
            ]},
            { "type": "tetra:not", "requirement": {
                "type": "tetra:improvement", "improvement": "scythe/test_effect" } }
        ]
    },
    "outcomes": [
        {
            "requiredTools": { "hammer_dig": "minecraft:gold" },
            "improvements": { "scythe/test_effect": 1 }
        }
    ]
}
```

**逐级解锁**：`tetra:not improvement` 保证「没有该增益时才显示本级图纸」——装上 I 级后 I 消失、II 出现。2 级图纸把 not 换成 `{"type":"tetra:improvement","improvement":"scythe/test_effect","level":1}`。

Tetra JS 还支持 improvement JSON 加 `"infinite": true`（每次锻造累加、按存储等级缩放）。创世工艺成长链走这条，普通 I→IV 打磨不要用。

---

## 6. 第五步：效果脚本

**Tetra 效果不走器官的策略框架**，而是直接监听原生/Mod 事件。数据里写了 `"kubejs:test_effect": [等级, 效率]`，脚本负责读出来并实现行为。

新建 `kubejs/server_scripts/domain/item/tetra/effect/test_effect.js`（参照 [devour_blood.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/server_scripts/domain/item/tetra/effect/devour_blood.js)）：

```js
// priority: 500
NativeEvents.onEvent($LivingHurtEvent, /** @param {Internal.LivingHurtEvent} event */ event => {
    const sourceEntity = event.source.actual
    if (!sourceEntity || !sourceEntity.isPlayer()) return
    if (!IsFullChargeAttck(sourceEntity)) return            // 蓄力满攻击判定（util/player.js）
    let heldItem = sourceEntity.mainHandItem
    /**@type {Internal.ModularItem} */
    let modularItem = heldItem.getItem()
    if (!TetraJSUtils.isModularItem(modularItem)) return    // 必须是 Tetra 模块化物品
    let effectLevel = modularItem.getEffectLevel(heldItem, 'kubejs:test_effect')
    let effectEfficiency = modularItem.getEffectEfficiency(heldItem, 'kubejs:test_effect')
    if (effectEfficiency <= 0 || effectLevel <= 0) return
    // TODO: 数值待定 —— effectLevel 控制概率/强度，effectEfficiency 控制数值
})
```

**固定开场四件套**：取来源实体 → 判玩家/蓄力 → 判模块物品 → 读等级/效率，之后才是业务逻辑。

**按效果类型选事件入口**（附录有完整表）：

| 效果类型 | 入口 | 现有范例 |
|---|---|---|
| 近战命中 | `NativeEvents.onEvent($LivingHurtEvent, ...)` | devour_blood / burns / hunger_strike |
| 掉落物修改 | `LootJS.modifiers(... LootType.ENTITY/BLOCK)` | beheading / auto_smelt / auto_smash |
| 弓箭行为 | `TetraJSEvents.createArrow('bow'/'crossbow', ...)`，`event.setProjectile(...)` | seeking_arrow / frag_arrow |
| 手持右键开关 | `ItemEvents.rightClicked` + NBT 标记 | vein_mining |
| 破坏方块 + 消耗能量 | `BlockEvents.broken` + `TetraWearHelper.drain` | block_scry（需潜行） |
| 工作台合成 | `TetraJSEvents.workbenchTileCraft` | tetra_craft / 卷轴抄写 |
| 巨型锤头消耗 | `TetraJSEvents.hammerBlockCraftConsumeTool`（可取消） | tetra_hammer_craft |
| 闪避（器官策略） | 器官事件 `player_dodge`（底层是 `TetraJSEvents.dodge`） | 不要在工具效果里再散写 dodge |

消耗 TetraWear 能量时用 `TetraWearHelper.canUseEnergy(player)` / `getCurrent` / `drain`。`drain` 会走 `TetraJSEvents.energyDrain`，reason 为 `script`。

---

## 7. 第六步：客户端属性条

自定义 `kubejs:` 效果不会自动出现在 Tetra 属性面板。每个效果补一条 `registerStatBar`（参照 [devour_blood.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/client_scripts/domain/tetra/stat_bar/devour_blood.js)）：

```js
// priority: 500
// kubejs/client_scripts/domain/tetra/stat_bar/test_effect.js
TetraJSEvents.registerStatBar(event => {
    event.registerEffectBar('kubejs:test_effect')
        .setMin(0)
        .setMax(100)
        .setLabelGetter('percentagelabel')
        .setStatGetter(TetraStatBarHelper.effectLevel('kubejs:test_effect', 2.5, 0))
        .addOneDecimalTooltip(TetraStatBarHelper.effectLevel('kubejs:test_effect', 2.5, 0))
        .addOneDecimalTooltip(TetraStatBarHelper.effectEfficiency('kubejs:test_effect', 0.1, 0))
})
```

语言键仍是 `tetra.stats.kubejs:<效果键>` + `.tooltip`。倍率要和效果脚本里的换算一致，否则面板数字和实际对不上。

---

## 8. 第七步：贴图与图标

- **模块贴图**：放 `kubejs/assets/tetra/textures/item/module/double/head/test_scythe/`，命名 = `<availableTextures 条目>_<slotSuffixes 条目>.png`（如 `metal_left.png`、`metal_right.png`）。目录与模块 JSON 的 `models[].location` 一一对应（去掉 `tetra:item/` 前缀）。gula_scythe 的[贴图目录](https://github.com/Yorunina/No-Flesh-Within-Chest-2/tree/main/kubejs/assets/tetra/textures/item/module/double/head/gula_scythe)即 4 张 png（metal/crude × left/right）；
- **图标（glyph）**：`assets/tetra/textures/gui/custom_glyph.png` 是一条 16px 格子的图标横条，`textureX` = 第几格 ×16（64 = 第 5 格）。新增图标在横条图右侧续画，然后递增 `textureX`。绑定类模块常用 `textureY`（探知接口为 `textureY: 48`）。

---

## 9. 第八步：翻译

打开 [zh_cn.json](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/assets/kubejs/lang/zh_cn.json)，Tetra 相关键名有 4 组（以 gula_scythe 为例）：

```json
"tetra/schematic/double/gula_scythe/gula_scythe.name": "饕餮镰刃",
"tetra/schematic/double/gula_scythe/gula_scythe.description": "图纸描述，支持 \\n 换行与 § 颜色码",
"tetra/schematic/double/gula_scythe/gula_scythe.slot1": "剑刃材料",
"tetra.module.double/gula_scythe.item_name": "饕餮镰",
"tetra.module.double/gula_scythe.description": "模块描述",
"tetra.module.double/gula_scythe.material_name": "%s 饕餮镰刃",
"tetra.stats.kubejs:devour_blood": "血肉吞噬",
"tetra.stats.kubejs:devour_blood.tooltip": "击中敌人时有§e %s%% §r的概率恢复自身§e %s §r点饱和度。",
"tetra.improvement.scythe/devour_blood.name": "血肉吞噬",
"tetra.improvement.scythe/devour_blood.description": "打磨增益描述",
"tetra/schematic/double/gula_scythe/hone_devour_blood_1.name": "打磨：忍受饥渴 I"
```

| 键前缀 | 用途 |
|---|---|
| `tetra/schematic/<图纸路径>.name/.description/.slotN` | 图纸名/描述/材料槽名 |
| `tetra.module.<moduleKey>...` | 模块名与描述（`%s` = 材料名） |
| `tetra.stats.kubejs:<效果键>` + `.tooltip` | **工具属性面板里的效果显示**（tooltip 的 `%s` 依次填等级/效率） |
| `tetra.improvement.<增益key>...` | 打磨增益名 |
| `tetrajs.holo.custom_requirement.<key>` | 自定义图纸需求的全息文本 |

材料物品悬停文案（tetra insight）由 `client_scripts/tooltips/tetra_material.js` 生成，键在 `tooltips.kubejs.tetra_material.*`，**不要**再写 `tetra_insight.*` 字符串。H 键全息仍可用，不要求背包里有全息球。

---

## 10. 进游戏验证

1. **快速看图**：打开 Tetra 工作台（`/give @p tetra:workbench`），确认图纸可见、模块可装入；
2. **组装**：`/give @p tetra:double_axe` 拿一把双头基础工具 + 材料，工作台装上模块，检查模型贴图与属性面板里的 `tetra.stats.kubejs:test_effect`；
3. **效果**：拿新工具打怪（近战效果需**蓄力满攻击**——不满蓄不触发是特性不是 bug）；
4. **打磨**：手持金镐级以上工具（`requiredTools.hammer_dig`）+ 装有模块的武器放工作台，逐级打磨；
5. **能量类效果**：先穿 TetraWear 护甲并确认 `TetraWearHelper.getCurrent(player) > 0`，再测探知等消耗。

---

## 11. 常见问题排查

| 症状 | 原因与解法 |
|---|---|
| 图纸不出现 | 路径/工具类型不符；JSON 语法错误；data 未 `/reload`；`tetrajs:custom` 的 key 没注册或函数返回 false |
| 图纸出现但装不上 | 模块 `slots` 与工具类型不匹配；材料类别未覆盖放入的材料 |
| 模块装上没效果 | 效果键不一致；没蓄力满；`getEffectLevel/getEffectEfficiency` 有一个 ≤0 |
| 属性面板没有自定义效果 | 漏了 `TetraJSEvents.registerStatBar` |
| 效果数值不对 | primary/tertiary `[等级, 效率]` 会**相加**再叠加材料放大 |
| 贴图紫黑/错位 | 没放 `assets/tetra/`；文件名与 `availableTextures × slotSuffixes` 不匹配 |
| 打磨图纸不出现 | `requirement` 逻辑写反；锤等级不够 |
| 能量效果没反应 | 没穿模块化护甲 / 能量耗尽 / 未潜行（探知接口要求潜行破坏） |
| 同时装了 MoreRequirement | Tetra JS **会拒绝加载**。功能已并进 Tetra JS |
| JSON 改完报错 | `logs/latest.log` 搜 `tetra` |

---

## 12. TetraWear：能量与探知接口

TetraWear 是 Tetra JS 的硬依赖。护甲四件套：

- `tetrawear:modular_helmet`（lining / cover / attachment）
- `tetrawear:modular_chest`（inner / outer / arms）
- `tetrawear:modular_leggings` / `tetrawear:modular_boots`

给这些物品加模块、图纸、材料**只写数据包**，不要注册 `TetraJS:EquipModularItem` 当护甲。

**能量池**：整套护甲共享。没有 `energy_max` / capacity 属性或 hone。上限 = `agility * max_agility_bonus`（默认 `0.1`，见 `tetrawear-server.toml`）。读取 `TetraWearHelper.getMax(player)` / `getCurrent` / `drain`。

能量相关属性是 `energy_armor`、`energy_toughness`、`energy_attack_damage`、`energy_harvest_speed` 以及各类 `*_cost`，**不是**容量。

可脚本拦截的运行时事件（不要拆成六个闪避衍生事件）：

| 事件 | 可取消 | 用途 |
|---|---|---|
| `TetraJSEvents.dodge` | 是 | 能量检查之后、位移之前。器官策略走 `player_dodge` |
| `TetraJSEvents.energyDrain` | 是 | 真正扣能量前，可改 `amount` |
| `TetraJSEvents.energyExhaust` | 否 | 从非耗尽变成耗尽 |
| `TetraJSEvents.temperatureUpdate` | 否 | 约每秒一次，可改目标温度/惩罚 |
| `TetraJSEvents.stealthVisibility` | 否 | guise 判定之后 |

**探知接口（现成范例）**：`double/binding` 与 `single/binding` 的 `scry_interface` 模块。

- 模块类型 `tetra:basic_module`，材料 `tetra:fibre/` + `tetra:skin/`；
- 效果 `kubejs:block_scry`：`primaryEffects [0,1]`（效率/高亮数量）、`tertiaryEffects [1,0]`（等级/半径）；
- 图纸 `rarity: inspired`，`requirement.tetrajs:custom` key = `scry_interface`（耐久≥2000 且挖掘速度≥9，或阶段 `ftb_genesis_process_done`）；
- 脚本 [block_scry.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/server_scripts/domain/item/tetra/effect/block_scry.js)：潜行破坏方块 → 高亮同 ID 方块 → `TetraWearHelper.drain(player, 1)`。

不要把 coupler 的解锁条件抄到所有绑定模块上；coupler 仍有自己的阶段/属性门槛。

---

## 13. 改动清单

| # | 文件 | 改动 |
|---|---|---|
| ① | `data/tetra/modules/double/test_scythe.json` | 新建（第 2 节） |
| ② | `data/tetra/schematics/double/test_scythe/test_scythe.json` | 新建（第 3 节） |
| ③ | `startup_scripts/item/tetra/schematic_show/test_scythe.js` | 可选：图纸解锁（第 4 节） |
| ④ | `data/tetra/improvements/...` + `schematics/.../hone_*.json` | 可选：打磨链（第 5 节） |
| ⑤ | `server_scripts/domain/item/tetra/effect/test_effect.js` | 效果脚本（第 6 节） |
| ⑥ | `client_scripts/domain/tetra/stat_bar/test_effect.js` | 属性条（第 7 节） |
| ⑦ | `assets/tetra/textures/item/module/double/head/test_scythe/*.png` | 贴图（第 8 节） |
| ⑧ | `assets/kubejs/lang/zh_cn.json` | 翻译键（第 9 节） |

---

## 14. 附录：速查表

### 14.1 现有自定义模块

| 模块 | 类型 | 效果 |
|---|---|---|
| `gula_scythe` / `ancient_gula_scythe` | 双头 | 血肉吞噬 / 饥渴打击 |
| `flamberge_blade` / `ancient_flamberge_blade` | 剑刃 | 灼烧 / 烈焰打击 |
| `beheading_sawtooth` | 剑 fuller | 斩首 |
| `mechanical_stave` / `ancient_mechanical_stave` | 弓臂 | 追踪箭 / 碎裂箭 |
| `heat_handle` / `grinding_handle` / `coupler` | 柄/绑定 | 联动 Genesis 系统 |
| `scry_interface` | 双头/单头绑定 | 探知（耗 TetraWear 能量） |
| `cane_head` | 单头 | — |
| `mallet` | 双头 | 木槌头 |
| `forefinger_ring` / `tough_hilt` | 剑护手/柄 | — |
| scroll 系列 | 卷轴（自定义 archetype） | `data/tetra/archetypes/modular_scroll.json` + `TetraJSUtils.setupScrollData` |

### 14.2 效果脚本事件入口

| 入口 | 适用 | 文件 |
|---|---|---|
| `NativeEvents.onEvent($LivingHurtEvent, ...)` | 近战命中 | devour_blood、burns、flame_strike、hunger_strike |
| `LootJS.modifiers(... LootType.ENTITY)` | 怪物掉落 | beheading |
| `LootJS.modifiers(... LootType.BLOCK)` | 方块掉落 | auto_smelt、auto_smash |
| `TetraJSEvents.createArrow('bow'/'crossbow', ...)` | 弓箭 | seeking_arrow、frag_arrow |
| `ItemEvents.rightClicked` | 手持交互 | vein_mining |
| `BlockEvents.broken` + `TetraWearHelper` | 破坏高亮 | block_scry |
| `TetraJSEvents.workbenchTileCraft` | 工作台合成 | tetra_craft、scroll_writing |
| `TetraJSEvents.hammerBlockCraftConsumeTool` | 锤头方块 | tetra_hammer_craft |
| `TetraJSEvents.registerStatBar` | 客户端属性条 | `client_scripts/domain/tetra/stat_bar/` |
| 器官 `player_dodge` | 闪避（策略框架） | `domain/event/type/player_dodge.js` |

### 14.3 相关 API

- `TetraJSUtils.isModularItem(item)` / `modularItem.getEffectLevel(stack, key)` / `getEffectEfficiency(stack, key)`
- `TetraCustomRequirement.register` / `TetraCustomCraftingEffect.register` / `TetraCustomCraftingEffectCondition.register`
- `TetraWearHelper.getCurrent/getMax/canUseEnergy/drain/hasModularArmor`；上限读 Helper，不要找 `energy_max`
- `TetraStatBarHelper.effectLevel/effectEfficiency`
- `IsFullChargeAttck(player)` — [util/player.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/server_scripts/util/player.js)
- 新材料：`data/tetra/materials/<类别>/<id>.json`（如 `metal/relics_metal.json`）
- 本页只覆盖本整合包添加模块的路径。未在本文出现的 Tetra JS API **不要编造**。
