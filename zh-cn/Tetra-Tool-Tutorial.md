# Tetra 工具添加快速实践指南

> **声明**：本文档由 AI 基于整合包实际代码分析生成，供快速上手参考。若与游戏内实际行为或最新代码存在出入，请以项目源码为准。

本指南目标：**让你最快亲手为一个 Tetra 模组工具添加自定义模块（武器头/刃/柄）+ 打磨链 + 特效**。以整合包现有的**饕餮镰刃（gula_scythe，双头武器头）**为主线走完全流程。

**前置依赖 mod**（教程内容依赖以下 mod，缺一不可）：

| mod | 提供的能力 |
|---|---|
| Tetra | 数据驱动的模块化工具（modules / schematics / improvements 数据格式） |
| Tetra JS | `TetraJSUtils`（读取模块效果等级）、`TetraJSEvents`（弓箭生成等事件） |
| LootJS | 战利品类效果入口（掉落修改） |

## Tetra 工具系统三分钟入门

Tetra 工具 = **基础物品（剑/双头工具/单头工具/弓…）+ 可替换模块**。本整合包通过**纯数据包 + KubeJS** 添加自定义模块，共 5 层：

1. **模块（module）** `data/tetra/modules/<工具类型>/<模块名>.json` — 定义模块本身：能装在哪些槽位、用什么材料、提供什么属性和**效果（effect）**数值；
2. **图纸（schematic）** `data/tetra/schematics/<工具类型>/<模块名>/<模块名>.json` — 定义"工作台里怎么造"：消耗几个材料、产出哪个模块；
3. **打磨（hone + improvement）** — 图纸的升级版：给已装的模块附加等级化增益（I→IV 逐级解锁）；
4. **效果脚本（effect）** `server_scripts/domain/item/tetra/effect/*.js` — 数据只写数值，**行为在脚本里实现**：监听原生事件 → 读效果等级 → 执行逻辑；
5. **贴图 + 翻译** — 贴图放 `assets/tetra/textures/item/module/...`（**tetra 命名空间**，不是 kubejs！），翻译键以 `tetra/` 开头。

**核心契约**：效果键（如 `kubejs:devour_blood`）是数据与脚本之间的唯一约定——数据 JSON 里写等级/效率，脚本用 `getEffectLevel(stack, 'kubejs:devour_blood')` 读出来。

```mermaid
flowchart TD
    m["① 模块定义<br/>modules/double/test_scythe.json<br/>（属性 + 效果数值）"] --> s["② 图纸<br/>schematics/double/test_scythe/...<br/>（工作台配方）"]
    s --> h["③ 打磨链（可选）<br/>hone_*.json + improvements/*.json"]
    m --> e["④ 效果脚本<br/>effect/test_scythe.js<br/>（读等级 → 执行行为）"]
    m --> t["⑤ 贴图 + 图标 + 翻译"]
    s --> v{{"/reload 后进工作台验证"}}
    h --> v
    e --> v
```

---

## 目录

1. [添加模块的 6 个步骤](#1-添加模块的-6-个步骤)
2. [第一步：注册模块](#2-第一步注册模块)
3. [第二步：注册图纸](#3-第二步注册图纸)
4. [第三步：打磨链（可选）](#4-第三步打磨链可选)
5. [第四步：效果脚本](#5-第四步效果脚本)
6. [第五步：贴图与图标](#6-第五步贴图与图标)
7. [第六步：翻译](#7-第六步翻译)
8. [进游戏验证](#8-进游戏验证)
9. [常见问题排查](#9-常见问题排查)
10. [改动清单](#10-改动清单)
11. [附录：速查表](#11-附录速查表)

---

## 1. 添加模块的 6 个步骤

| 步骤 | 文件 | 做什么 |
|---|---|---|
| ① | `kubejs/data/tetra/modules/double/test_scythe.json` | 新建：模块定义 |
| ② | `kubejs/data/tetra/schematics/double/test_scythe/test_scythe.json` | 新建：图纸 |
| ③ | `schematics/.../hone_*.json` + `improvements/double/test_scythe/*.json` | 可选：打磨链 |
| ④ | `kubejs/server_scripts/domain/item/tetra/effect/test_scythe.js` | 新建：效果脚本 |
| ⑤⑥ | `kubejs/assets/tetra/textures/...` + `zh_cn.json` | 贴图 + 翻译 |

> **命名空间警告**：Tetra 的数据与贴图全部放在 **tetra 命名空间**（`data/tetra/...`、`assets/tetra/...`），与器官系统的 `kubejs:` 命名空间完全不同。放错命名空间 = 加载不到。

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

- `type`：主模块用 `tetra:multi_major_module`（多槽位大件）；
- `slots` / `slotSuffixes`：本模块占用的槽位及贴图后缀。双头武器 = `double/head_left + right`；具体合法槽位参考 Tetra 自带模块（sword 用 `sword/blade`，弓用 `bow/stave`…）；
- `variants`：按**材料类别**分组定义属性。`materials` 填材料前缀（`tetra:metal/` = 所有金属类材料，材料本身定义在 `data/tetra/materials/`）；不同材料类别可有不同属性（gula_scythe 的骨质变体吸收效率更高就是这么做的）；
- `extract`：随材料品质浮动的部分——
  - `primaryEffects` / `tertiaryEffects`：`"效果键": [等级, 效率]`。材料**硬度**等属性会放大 primary 项；**等级/效率的含义由你的效果脚本决定**（gula_scythe 里等级→触发概率、效率→恢复数值）；
  - `glyph`：图纸/模块在 GUI 里的小图标（见第五步）；
  - `availableTextures`：本模块支持的材料纹理名（与贴图文件名对应）；
  - `models[].location`：**贴图目录的映射**，Tetra 运行时把该目录下的贴图拼合成物品模型。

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

- `materialSlotCount`：需要放几格材料（双头武器两边各一件 → `countFactor: 2`，实际消耗 2 份）；
- `rarity`：`temporary`（图纸阅后即焚类）/ `hone`（打磨）等；
- 不写 `requirement` 字段 = 图纸**默认对所有玩家可见**。整合包内 gula_scythe 等模块用 `requirement` 做了进阶的解锁控制（阶段/预锻件），新武器默认不需要。

---

## 4. 第三步：打磨链（可选）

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

**打磨图纸** `schematics/double/test_scythe/hone_test_effect_1.json`（每级一份，2~4 复制改数字），参照 [hone_devour_blood_1.json](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/data/tetra/schematics/double/gula_scythe/hone_devour_blood_1.json)：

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

**逐级解锁机制**：`tetra:not improvement` 保证"没有该增益时才显示本级图纸"——装上 I 级后 I 消失、II 出现。2 级图纸的 `improvement` 要求改成 `scythe/test_effect` 等于 1（即 `"requirements"` 里 not 项换成 `{"type":"tetra:improvement","improvement":"scythe/test_effect","level":1}` 的判断，参照 hone_devour_blood_2）。

---

## 5. 第四步：效果脚本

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

**固定开场四件套**：取来源实体 → 判玩家/蓄力 → 判模块物品 → 读等级/效率。之后才是你的逻辑。

**按效果类型选事件入口**（附录 11.2 有完整表）：

| 效果类型 | 入口 | 现有范例 |
|---|---|---|
| 近战命中 | `NativeEvents.onEvent($LivingHurtEvent, ...)` | devour_blood / burns / hunger_strike |
| 掉落物修改（怪掉头颅、矿物自动熔炼/粉碎） | `LootJS.modifiers(event => event.addLootTypeModifier(LootType.ENTITY/BLOCK).apply(ctx => {...}))` | beheading / auto_smelt / auto_smash |
| 弓箭行为 | `TetraJSEvents.createArrow('bow'/'crossbow', event => {...})`，`event.setProjectile(...)` 可替换弹射物 | seeking_arrow / frag_arrow |
| 手持右键开关 | `ItemEvents.rightClicked` + NBT 标记 | vein_mining |

---

## 6. 第五步：贴图与图标

- **模块贴图**：放 `kubejs/assets/tetra/textures/item/module/double/head/test_scythe/`，命名 = `<availableTextures 条目>_<slotSuffixes 条目>.png`（如 `metal_left.png`、`metal_right.png`）。目录与模块 JSON 的 `models[].location` 一一对应（去掉 `tetra:item/` 前缀）。gula_scythe 的[贴图目录](https://github.com/Yorunina/No-Flesh-Within-Chest-2/tree/main/kubejs/assets/tetra/textures/item/module/double/head/gula_scythe)就是 4 张 png（metal/crude × left/right）；
- **图标（glyph）**：`assets/tetra/textures/gui/custom_glyph.png` 是一条 16px 格子的图标横条，`textureX` = 第几格 ×16（64 = 第 5 格）。新增图标直接在横条图右侧续画，然后递增 `textureX`。

---

## 7. 第六步：翻译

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

---

## 8. 进游戏验证

1. **快速看图**：打开 Tetra 工作台（`/give @p tetra:workbench`），确认图纸默认可见、模块可装入；
2. **组装**：`/give @p tetra:double_axe` 拿一把双头基础工具 + 材料（如骨头/铁锭），工作台装上模块，检查模型贴图与属性面板里的 `tetra.stats.kubejs:test_effect` 文本；
3. **效果**：拿新工具打怪（近战效果需**蓄力满攻击**——不满蓄不触发是特性不是 bug）；
4. **打磨**：手持金镐级以上工具（`requiredTools.hammer_dig`）+ 装有模块的武器放工作台，逐级打磨。

---

## 9. 常见问题排查

| 症状 | 原因与解法 |
|---|---|
| 图纸不出现 | 图纸 JSON 路径/目录结构与工具类型不符（`schematics/<工具类型>/<模块名>/<模块名>.json`）；JSON 语法错误（看日志）；data 改动未 `/reload` |
| 图纸出现但装不上 | 模块 `slots` 与工具类型不匹配（double/sword/bow 槽位各不相同）；材料类别没覆盖你放入的材料 |
| 模块装上没效果 | 效果键不一致（数据里 `kubejs:xxx` 与脚本 `getEffectLevel` 参数逐字比对）；没蓄力满；`getEffectLevel/getEffectEfficiency` 有一个 ≤0 被拦截 |
| 效果数值不对 | primary/tertiary effects 数组语义记反——`[等级, 效率]`，两处会**相加**再叠加材料属性放大 |
| 贴图紫黑/错位 | 贴图没放 `assets/tetra/` 命名空间；文件名与 `availableTextures × slotSuffixes` 不匹配；`models[].location` 与贴图目录不一致 |
| 打磨图纸不出现 | `requirement` 逻辑写反（not 应排除"已有增益"）；锤等级不够 `requiredTools` |
| JSON 改完报错 | `logs/latest.log` 搜 `tetra`，Tetra 会标注加载失败的文件路径 |

---

## 10. 改动清单

| # | 文件 | 改动 |
|---|---|---|
| ① | `data/tetra/modules/double/test_scythe.json` | 新建（完整模板见第 2 节） |
| ② | `data/tetra/schematics/double/test_scythe/test_scythe.json` | 新建（第 3 节） |
| ③ | `data/tetra/improvements/double/test_scythe/test_effect.json` + `schematics/.../hone_*.json` ×4 | 可选：打磨链（第 4 节） |
| ④ | `server_scripts/domain/item/tetra/effect/test_effect.js` | 新建效果脚本（第 5 节） |
| ⑤ | `assets/tetra/textures/item/module/double/head/test_scythe/*.png` | 贴图（第 6 节） |
| ⑥ | `assets/kubejs/lang/zh_cn.json` | 4 组翻译键（第 7 节） |

---

## 11. 附录：速查表

### 11.1 现有自定义模块

| 模块 | 类型 | 效果 |
|---|---|---|
| `gula_scythe` / `ancient_gula_scythe` | 双头 | 血肉吞噬 / 饥渴打击 |
| `flamberge_blade` / `ancient_flamberge_blade` | 剑刃 | 灼烧 / 烈焰打击 |
| `beheading_sawtooth` | 剑 fuller | 斩首 |
| `mechanical_stave` / `ancient_mechanical_stave` | 弓臂 | 追踪箭 / 碎裂箭 |
| `heat_handle` / `grinding_handle` / `coupler` | 柄/绑定 | 联动 Genesis 系统 |
| `cane_scythe`（cane_head） | 单头 | — |
| scroll 系列 | 卷轴（自定义 archetype） | 见 `data/tetra/archetypes/modular_scroll.json` |

### 11.2 效果脚本事件入口

| 入口 | 适用 | 文件 |
|---|---|---|
| `NativeEvents.onEvent($LivingHurtEvent, ...)` | 近战命中 | devour_blood、burns、flame_strike、hunger_strike |
| `LootJS.modifiers(... LootType.ENTITY)` | 怪物掉落 | beheading |
| `LootJS.modifiers(... LootType.BLOCK)` | 方块掉落 | auto_smelt、auto_smash |
| `TetraJSEvents.createArrow('bow'/'crossbow', ...)` | 弓箭 | seeking_arrow、frag_arrow |
| `ItemEvents.rightClicked` | 手持交互 | vein_mining |

### 11.3 相关 API

- `TetraJSUtils.isModularItem(item)` / `modularItem.getEffectLevel(stack, key)` / `getEffectEfficiency(stack, key)` — Tetra JS 提供；
- `IsFullChargeAttck(player)` — [util/player.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/server_scripts/util/player.js)；
- 新材料：`data/tetra/materials/<类别>/<id>.json`（如 `metal/relics_metal.json`）。
