# 胸腔类型添加快速实践指南

> **声明**：本文档由 AI 基于整合包实际代码分析生成，供快速上手参考。若与游戏内实际行为或最新代码存在出入，请以项目源码为准。

本指南目标：**从零添加一套完整的胸腔类型**，包括：定义新的 `cc_inventory_types`（GUI 布局）、绑定生物、让生物生成时携带固定器官、以及添加对应类型的注射器。

## 概念速览：三份数据各管一件事

| 数据 | 位置 | 管什么 |
|---|---|---|
| `cc_inventory_types` | `kubejs/data/kubejs/cc_inventory_types/` | 胸腔 **GUI 长什么样**：槽位坐标、背景图、背包位置 |
| `cc_types` | `kubejs/data/kubejs/cc_types/` | 一类生物的**默认胸腔内容**：出生自带哪些器官、用哪种 GUI |
| `cc_entity_assignments` | `kubejs/data/kubejs/cc_entity_assignments/` | **哪个实体ID 用哪份 cc_types**（可多个实体共用一份） |

三者关系：`实体ID` --(assignments)--> `cc_types` --(inventoryType 字段)--> `cc_inventory_types`。

**注射器**（`*_injection`）是给**玩家**切换胸腔类型的消耗品：长按使用后调用 `setInventoryType` 把玩家胸腔换成指定类型，见 [injections.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/startup_scripts/item/injections.js)。

## 全流程图

```mermaid
flowchart TD
    start([开始]) --> s1["① 定义 GUI 布局<br/>cc_inventory_types（第2节）"]
    s1 --> s2["② 定义生物默认胸腔<br/>cc_types + 固定器官（第3节）"]
    s2 --> s3["③ 绑定实体<br/>cc_entity_assignments（第4节）"]
    s3 --> s4["④ 注册注射器<br/>injections.js（第5节）"]
    s4 --> s5["⑤ 贴图与翻译<br/>（第6节）"]
    s5 --> reboot{{"保存 → 完全重启游戏<br/>（改了 startup 脚本必须重启）"}}
    reboot --> s6{"⑥ 进游戏验证<br/>（第7节）"}
    s6 -- 有效果 --> done([完成])
    s6 -- 没效果/报错 --> debug["排查问题<br/>（第8节）"]
    debug -- 修改后再测 --> s6
```

---

## 目录

1. [总览：要改哪些文件](#1-总览要改哪些文件)
2. [第一步：定义 cc_inventory_types（GUI 布局）](#2-第一步定义-cc_inventory_typesgui-布局)
3. [第二步：定义 cc_types（生物默认胸腔与固定器官）](#3-第二步定义-cc_types生物默认胸腔与固定器官)
4. [第三步：cc_entity_assignments 绑定生物](#4-第三步cc_entity_assignments-绑定生物)
5. [第四步：注册注射器](#5-第四步注册注射器)
6. [第五步：贴图与翻译](#6-第五步贴图与翻译)
7. [进游戏验证](#7-进游戏验证)
8. [常见问题排查](#8-常见问题排查)
9. [改动清单](#9-改动清单)

---

## 1. 总览：要改哪些文件

以新增胸腔类型 `test_cavity` 为例：

| # | 文件 | 类型 | 做什么 |
|---|---|---|---|
| ① | `kubejs/data/kubejs/cc_inventory_types/test_cavity.json` | 新建 | GUI 布局 |
| ② | `kubejs/data/kubejs/cc_types/animals/test_mob.json` | 新建 | 默认胸腔 + 固定器官 |
| ③ | `kubejs/data/kubejs/cc_entity_assignments/animals/test_mob.json` | 新建 | 绑定实体 ID |
| ④ | [startup_scripts/item/injections.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/startup_scripts/item/injections.js) | 追加一行 | 注册 `test_cavity_injection` |
| ⑤ | 贴图 ×2 + [zh_cn.json](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/assets/kubejs/lang/zh_cn.json) | 新增/追加 | 背景图、注射器贴图、翻译 |

> ①②③ 是数据包 JSON（`/reload` 即可生效）；④ 动了 startup 脚本，**必须完全重启游戏**。

---

## 2. 第一步：定义 cc_inventory_types（GUI 布局）

**操作**：新建 `kubejs/data/kubejs/cc_inventory_types/test_cavity.json`，写入（以 9 槽小型布局为例）：

```json
{
    "slotDefinitions": [
        {"x": 62, "y": 30},
        {"x": 80, "y": 30},
        {"x": 98, "y": 30},
        {"x": 62, "y": 48},
        {"x": 80, "y": 48},
        {"x": 98, "y": 48},
        {"x": 62, "y": 66},
        {"x": 80, "y": 66},
        {"x": 98, "y": 66}
    ],
    "backgroundTexture": "kubejs:textures/gui/chest_cavity/small_terra.png",
    "playerInventoryPosition": {"x": 7, "y": 41},
    "titlePosition": {"x": 0, "y": 0, "hide": true},
    "backgroundSize": {"x": 187, "y": 211},
    "inventoryLabelPosition": {"x": 0, "y": 0, "hide": true}
}
```

字段说明：

- `slotDefinitions`：槽位列表，**数组下标即槽位编号**（从 0 开始）。`x`/`y` 是槽位在背景图上的像素坐标（相邻槽位间距 18）；可选 `type` 字段声明特殊槽位（如 [rose.json](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/data/kubejs/cc_inventory_types/rose.json) 的 `"type": "rosy_explosion"`、[plant.json](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/data/kubejs/cc_inventory_types/plant.json) 的 `fertile_slot`/`harvest_slot`）——新类型一般不需要；
- `backgroundTexture`：背景图路径。**测试阶段可直接复用现有背景**（如上例借用了 `small_terra.png`），正式上线再换成自己的图；
- `backgroundSize`：背景图尺寸（px）；
- `playerInventoryPosition`：玩家背包在背景上的偏移；
- `titlePosition` / `inventoryLabelPosition`：标题与"物品栏"文字位置，`"hide": true` 表示不显示（参考 [small_terra.json](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/data/kubejs/cc_inventory_types/small_terra.json)）。

现成的布局参考都在 [cc_inventory_types/](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/data/kubejs/cc_inventory_types/) 目录下（33 个现成类型：`player_17/21/25/27`、`small/medium_*`、`relics`、`ender`、`gula` 等），照抄一个改成自己想要的槽位数即可。

---

## 3. 第二步：定义 cc_types（生物默认胸腔与固定器官）

**操作**：新建 `kubejs/data/kubejs/cc_types/animals/test_mob.json`：

```json
{
  "defaultChestCavity": [
    {"item": "kubejs:rib", "position": 0},
    {"item": "kubejs:heart", "position": 1},
    {"item": "kubejs:lung", "position": 2},
    {"item": "kubejs:liver", "position": 3},
    {"item": "kubejs:kidney", "position": 4}
  ],
  "baseOrganScores": [],
  "inventoryType": "kubejs:cc_inventory_types/test_cavity"
}
```

字段说明：

- `defaultChestCavity`：**生物生成时自带的固定器官**。`item` 是器官物品 ID，`position` 是槽位编号（对应第一步 `slotDefinitions` 的数组下标，**不必填满**——[ignis.json](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/data/kubejs/cc_types/relics/ignis.json) 只填了 1 个器官）；
- `baseOrganScores`：基础器官分数加成，一般保持 `[]`；
- `inventoryType`：指向第一步定义的布局，**路径必须完全一致**。

> 完整成品参考：[player.json](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/data/kubejs/cc_types/player.json)（17 槽全填）、[wolf.json](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/data/kubejs/cc_types/animals/wolf.json)（15 槽动物布局）。
> 子文件夹（animals/undead/nether/ender/golem/relics/biomancy）只是**分类管理**，对功能无影响。

---

## 4. 第三步：cc_entity_assignments 绑定生物

**操作**：新建 `kubejs/data/kubejs/cc_entity_assignments/animals/test_mob.json`：

```json
{
  "chestcavity": "kubejs:cc_types/animals/test_mob.json",
  "entities": [
    "minecraft:giant"
  ]
}
```

- `chestcavity`：指向第二步的 cc_types 文件（**带 `.json` 后缀**）；
- `entities`：实体 ID 列表，**多个实体可共用同一份胸腔定义**（往数组里继续加即可）；
- 示例用 `minecraft:giant`（巨人，整合包未占用该绑定，方便测试）。**注意**：如果绑定的实体已有默认绑定（如 zombie），你的文件会与原定义冲突——测试新机制请挑未被占用的实体 ID，测完删文件即可还原。

---

## 5. 第四步：注册注射器

**操作**：打开 [startup_scripts/item/injections.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/startup_scripts/item/injections.js)，在现有注册列表里**追加一行**：

```js
RegistryChestCavityInjection('test_cavity', 'kubejs:cc_inventory_types/test_cavity')
```

这一行会自动创建物品 `kubejs:test_cavity_injection`：长按使用 65 tick 后，把使用者的胸腔类型切换为指定布局（内部调用 `entity.chestCavityInstance.setInventoryType(typeLocation)`），物品随之消耗。动画、防误触（机械手不可用）等逻辑都封装好了，不用重复写。

> 反向物品 `empty_injection`（空注射器）只能从 `player_*` 系列胸腔提取，若你的新类型是玩家可用的进阶胸腔并想支持提取，需仿照该文件第 46~80 行在 `switch` 里补一个 case。

---

## 6. 第五步：贴图与翻译

**贴图**（两张，测试阶段可先跳过）：

| 文件 | 说明 |
|---|---|
| `kubejs/assets/kubejs/textures/gui/chest_cavity/test_cavity.png` | 胸腔 GUI 背景图（尺寸与 `backgroundSize` 一致） |
| `kubejs/assets/kubejs/textures/item/injections/test_cavity_injection.png` | 注射器物品贴图（16×16） |

**翻译**：[zh_cn.json](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/assets/kubejs/lang/zh_cn.json) 追加：

```json
"item.kubejs.test_cavity_injection": "§6测试胸腔注射器§r",
"tooltips.kubejs.test_cavity_injection.default.1": "一个用于练手的注射器",
"tooltips.kubejs.test_cavity_injection.shift.1": "§6★§r 替换你的胸腔类型"
```

> 注射器的提示文字与器官不同，不走 `MultiStateTooltip`，直接用 `tooltips.kubejs.<物品名>.<default/shift>.<行号>` 键即可（参考现有注射器的写法）。

**配方（可选）**：在 [recipes/biomancy/bio_forging.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/server_scripts/recipes/biomancy/bio_forging.js) 里仿照现有注射器配方追加，例如：

```js
event.recipes.biomancy.bio_forging([Item.of('kubejs:player_27_injection'), Item.of('minecraft:diamond', 4)], Item.of('kubejs:test_cavity_injection', 1), 'biomancy:organ', 100).id('kubejs:test_cavity_injection')
```

---

## 7. 进游戏验证

1. **保存全部文件 → 完全重启游戏**（第五节动了 startup_scripts，`/reload` 对它无效）；
2. **测注射器**：
   ```
   /give @s kubejs:test_cavity_injection
   ```
   手持长按右键约 3 秒 → 注射器消耗，打开自己的胸腔界面，应变成 `test_cavity` 的 9 槽布局；
3. **测生物绑定与固定器官**：
   ```
   /summon minecraft:giant
   ```
   击杀巨人后检查掉落物——应包含第二步填写的固定器官（`rib`、`heart` 等）；
4. 贴图缺失只会显示紫黑格子，不影响逻辑验证。

---

## 8. 常见问题排查

| 症状 | 原因与解法 |
|---|---|
| 生物没有新胸腔 | assignments 的 `chestcavity` 路径与 cc_types 文件实际路径不一致（注意子文件夹和 `.json` 后缀）；或该实体已有其他绑定冲突 |
| 注射器用了没反应 | injections.js 里 `RegistryChestCavityInjection` 的第二个参数与 cc_inventory_types 路径不一致；或改完没重启游戏 |
| GUI 打开是空的/槽位错位 | `slotDefinitions` 坐标超出背景图范围；槽位间距不是 18 会导致视觉重叠 |
| 背景图不显示 | `backgroundTexture` 路径与 png 实际位置不对应，或 `backgroundSize` 与图片尺寸不符 |
| 器官没掉落 | `defaultChestCavity` 的 `position` 超出布局槽位数量（position 必须小于 slotDefinitions 数量）；或物品 ID 拼错 |
| JSON 改了不生效 | 数据包 JSON 用 `/reload`；若同时改了 startup 脚本则必须完全重启 |
| 想看报错详情 | `logs/latest.log` 搜 `Error` |

---

## 9. 改动清单

| # | 文件 | 改动 |
|---|---|---|
| ① | `data/kubejs/cc_inventory_types/test_cavity.json` | 新建（GUI 布局） |
| ② | `data/kubejs/cc_types/animals/test_mob.json` | 新建（默认胸腔 + 固定器官） |
| ③ | `data/kubejs/cc_entity_assignments/animals/test_mob.json` | 新建（绑定实体） |
| ④ | `startup_scripts/item/injections.js` | 追加一行 `RegistryChestCavityInjection` |
| ⑤ | `assets/kubejs/lang/zh_cn.json` | 追加注射器翻译 |
| 贴图 | `textures/gui/chest_cavity/` + `textures/item/injections/` | 两张 png（可选） |
| 配方 | `server_scripts/recipes/biomancy/bio_forging.js` | 追加合成（可选） |

**只想给现有生物换器官？** 跳过第 2、5 节，直接改它对应的 `cc_types` 文件（通过 `cc_entity_assignments` 反查是哪一份）即可。
