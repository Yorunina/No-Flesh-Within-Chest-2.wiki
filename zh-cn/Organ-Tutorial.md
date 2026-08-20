# 器官添加快速实践指南

目标：**最快亲手添加一个可用的器官**——照抄照做即可，无需 JavaScript 基础。

示例：从零添加**测试器官**（`kubejs:test_organ`）——+2 耐力，装进胸腔后每秒回复 0.5 生命，覆盖注册、属性、效果、提示、翻译全流程。

## 全流程图

```mermaid
flowchart TD
    start([开始]) --> s1["① 注册物品<br/>（第2节）"]
    s1 --> s2["② 创建器官效果文件<br/>（第3节 · 核心）"]
    s2 --> s3["③ 添加物品提示文字<br/>（第4节）"]
    s3 --> s4["④ 添加中文翻译<br/>（第5节）"]
    s4 --> reboot{{"保存 → 完全重启游戏<br/>（改了第2节必须重启）"}}
    reboot --> s5{"⑤ 进游戏验证<br/>（第6节）"}
    s5 -- 有效果 --> done([完成])
    s5 -- 没效果/报错 --> debug["排查问题<br/>（第7节）"]
    debug -- 修改后再测 --> s5
```

---

## 目录

1. [添加器官的 5 个步骤](#1-添加器官的-5-个步骤)
2. [第一步：注册物品](#2-第一步注册物品)
3. [第二步：创建器官效果文件](#3-第二步创建器官效果文件)
4. [第三步：添加物品提示文字](#4-第三步添加物品提示文字)
5. [第四步：添加中文翻译](#5-第四步添加中文翻译)
6. [进游戏验证](#6-进游戏验证)
7. [常见问题排查](#7-常见问题排查)
8. [改动清单](#8-改动清单)

---

## 1. 添加器官的 5 个步骤

一个器官涉及 4 个文件的改动：

| 步骤 | 文件 | 做什么 |
|---|---|---|
| ① | `kubejs/startup_scripts/item/organ/nature.js` | 追加一段物品注册 |
| ② | `kubejs/server_scripts/domain/organ/organ/nature/test_organ.js` | 新建文件（数据 + 效果） |
| ③ | `kubejs/client_scripts/tooltips/organ/nature.js` | 追加一段提示文字 |
| ④ | `kubejs/assets/kubejs/lang/zh_cn.json` | 追加 2 条中文 |
| 贴图 | `kubejs/assets/kubejs/textures/item/organs/nature/test_organ.png` | 16×16 图片（可选，缺图仅影响外观） |

> KubeJS 按用途划分四个区域：startup（注册物品）、server（效果逻辑）、client（界面显示）、assets（翻译与贴图），器官各部分分别位于对应区域。

---

## 2. 第一步：注册物品

**操作**：打开 [startup_scripts/item/organ/nature.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/startup_scripts/item/organ/nature.js)，在 `StartupEvents.registry('item', event => {` 的花括号内追加：

```js
event.create('kubejs:test_organ')
    .maxStackSize(1)
    .texture('kubejs:item/organs/nature/test_organ')
    .tag('kubejs:nature')
```

各字段说明：

- `create('kubejs:test_organ')` —— 物品 ID，必须 `kubejs:` 开头、全小写下划线，**后续所有步骤保持一致**；
- `.food(...)` —— 可选，让器官可食用（如 `.food(food => food.hunger(2).saturation(0.5))`）；
- `maxStackSize(1)` —— 器官固定为 1；
- `texture(...)` —— 贴图路径；
- `tag('kubejs:nature')` —— 分类标签（共 11 类，见文件名）。

---

## 3. 第二步：创建器官效果文件

**操作**：新建 `kubejs/server_scripts/domain/organ/organ/nature/test_organ.js`（一器官一文件，文件名与物品同名），写入完整内容：

```js
// priority: 500

// 胸腔属性：+2 耐力
RegistryOrgan('kubejs:test_organ')
    .addScore('chestcavity:endurance', 2)

// 效果：每秒回复 0.5 点生命
function TestOrganEntityTick(customData, event, organItem, organIndex, slotType) {
    event.entity.heal(0.5)
}

// 登记：绑定「每秒心跳」事件
RegistryOrganStrategy(
    new OrganStrategyModel('kubejs:test_organ')
        .addOnlyStrategy('entity_tick', TestOrganEntityTick)
)
```

**必须遵守的 4 条**：

1. 首行 `// priority: 500` **不能省**——决定脚本加载顺序，缺失会报"函数未定义"；
2. 文件固定结构 = **头部注册数据 → 中间效果函数 → 尾部 RegistryOrganStrategy 登记**；
3. `RegistryOrgan`、`RegistryOrganStrategy` 的 ID 必须与第一步一致；
4. 更换事件名即可改变触发时机，常用事件速查：

| 需求 | 事件名 |
|---|---|
| 每秒做点事（回血/扫描） | `entity_tick` |
| 摔落时 | `entity_fall` |
| 打人时加伤 | `entity_do_damage` |
| 被打时减伤/反伤 | `entity_be_hurt` |
| 击杀敌人时 | `entity_kill` |
| 吃东西时 | `food_eaten` |
| 按主动技能键 | `key_active` |
| 手持右键 | `item_right_clicked` |

完整事件列表见 [organ_strategy_model.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/server_scripts/model/organ/organ_strategy_model.js) 顶部注释；成品器官参考同目录其他 `.js` 文件。

**可用器官属性**：`chestcavity:` 前缀为原版属性（`strength` 力量、`endurance` 耐力、`speed` 速度、`health` 生命、`defense` 防御、`luck` 幸运等）；`kubejs:` 前缀为整合包扩展（`crit_chance` 暴击率、`magic_capacity` 法术容量、`roll_energy` 翻滚能量等）。完整列表见 [organ_item_model.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/server_scripts/model/organ/organ_item_model.js) 顶部。

---

## 4. 第三步：添加物品提示文字

**操作**：打开 [client_scripts/tooltips/organ/nature.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/client_scripts/tooltips/organ/nature.js)，追加：

```js
RegistryOrganTooltip(new MultiStateTooltip('kubejs:test_organ')
    .addDefault(Text.translatable('tooltips.kubejs.test_organ.default.1').gray())
)
```

最简形式：挂一行默认简介。

- `addDefault(...)` —— 悬停时显示的一行简介；
- 引号内为**翻译键**，不直接写中文——中文在下一步定义。

**可选**："按住 Alt 显示详情"在 `addDefault` 后追加 `.addAlt(Text.translatable('tooltips.kubejs.test_organ.alt.1'))`，翻译键规则同上。进阶用法（Shift/Ctrl 分支、悬停关键词）参考同文件其他器官。

---

## 5. 第四步：添加中文翻译

**操作**：打开 [assets/kubejs/lang/zh_cn.json](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/assets/kubejs/lang/zh_cn.json)，追加 2 条（JSON 逗号规则：每条结尾有逗号，最后一项无逗号）：

```json
"item.kubejs.test_organ": "测试器官",
"tooltips.kubejs.test_organ.default.1": "一个用于练手的测试器官"
```

- 键名规则：物品名 `item.kubejs.<物品名>`；提示行 `tooltips.kubejs.<物品名>.<default/alt>.<行号>`——**与第三步代码逐字一致**（大小写敏感）；
- 若第三步用了 `addAlt`，按同样规则补 `alt.1`、`alt.2`…… 条目。

---

## 6. 进游戏验证

1. **保存全部文件 → 完全重启游戏**（第一步涉及 startup_scripts，`/reload` 无效）；
2. 进存档输入：
   ```
   /give @s kubejs:test_organ
   ```
3. 把测试器官拖进胸腔任意槽位；
4. **测效果**：受伤后站立不动，生命应每秒回复；
5. **测显示**：悬停物品查看简介。

**不生效时**，在效果函数开头临时插入打印，`/kubejs reload server_script` 后查看控制台（logs/latest.log）：

```js
console.log(`[测试器官调试] 触发，当前生命=${event.entity.getHealth()}`)
```

---

## 7. 常见问题排查

| 症状 | 原因与解法 |
|---|---|
| 启动报错"函数未定义" | 效果文件第一行漏了 `// priority: 500` |
| 效果没反应 | 三处物品 ID 不一致（第一步 create、第二步两处 Registry）；或未重启游戏 |
| 物品紫黑格子 | 贴图路径与 png 位置不对应（不影响逻辑） |
| 提示显示英文键名原文 | 翻译键与第三步不一致，或 zh_cn.json 语法错误（逗号错误会使整个文件失效） |
| 查看报错详情 | `logs/latest.log` 搜 `Error`，KubeJS 会标明文件与行号 |

---

## 8. 改动清单

完成后自查：

| # | 文件 | 改动 |
|---|---|---|
| ① | `startup_scripts/item/organ/nature.js` | 追加 `event.create(...)` |
| ② | `server_scripts/domain/organ/organ/nature/test_organ.js` | 新建（完整代码见第 3 节） |
| ③ | `client_scripts/tooltips/organ/nature.js` | 追加 `RegistryOrganTooltip(...)` |
| ④ | `assets/kubejs/lang/zh_cn.json` | 追加 2 条翻译 |
| 贴图 | `assets/kubejs/textures/item/organs/nature/test_organ.png` | 16×16 png（可选） |

**复用流程**：全局替换 `test_organ` 为新 ID、选一个分类文件夹、按第 3 节事件表换事件名、参考同类器官修改数值。
