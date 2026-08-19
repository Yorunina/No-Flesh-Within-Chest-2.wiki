# 器官添加快速实践指南

> **声明**：本文档由 AI 基于整合包实际代码分析生成，供快速上手参考。若与游戏内实际行为或最新代码存在出入，请以项目源码为准。

本指南只有一个目标：**让你最快亲手添加一个可用的器官**。不讲 JavaScript 语法，不讲框架原理，照抄照做即可。

我们将从零添加一个**测试器官**（`kubejs:test_organ`）：提供 +2 耐力，装进胸腔后**每秒回复少量生命**。麻雀虽小五脏俱全——注册、器官属性、事件效果、提示、翻译全流程都会走一遍。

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

一个器官涉及 4 个文件的改动，全部照抄即可：

| 步骤 | 文件 | 做什么 |
|---|---|---|
| ① | `kubejs/startup_scripts/item/organ/nature.js` | 追加一段物品注册 |
| ② | `kubejs/server_scripts/domain/organ/organ/nature/test_organ.js` | 新建文件（数据 + 效果） |
| ③ | `kubejs/client_scripts/tooltips/organ/nature.js` | 追加一段提示文字 |
| ④ | `kubejs/assets/kubejs/lang/zh_cn.json` | 追加 2 条中文 |
| 贴图 | `kubejs/assets/kubejs/textures/item/organs/nature/test_organ.png` | 放一张 16×16 图片（缺图只影响外观，不影响测试） |

> 为什么分多处？KubeJS 按用途把脚本分成 startup（注册物品）、server（效果逻辑）、client（界面显示）、assets（翻译与贴图）四个区域，器官的各部分分别住在对应区域。

---

## 2. 第一步：注册物品

**操作**：打开 [startup_scripts/item/organ/nature.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/startup_scripts/item/organ/nature.js)，在文件里 `StartupEvents.registry('item', event => {` 的花括号内，仿照其他器官追加：

```js
event.create('kubejs:test_organ')
    .maxStackSize(1)
    .texture('kubejs:item/organs/nature/test_organ')
    .tag('kubejs:nature')
```

各行的意思：

- `create('kubejs:test_organ')` —— 物品 ID，必须 `kubejs:` 开头，全小写下划线。**后面所有步骤都要用这个 ID，保持一致**；
- `.food(...)` —— 想让器官可食用时追加（如 `.food(food => food.hunger(2).saturation(0.5))`）；
- `maxStackSize(1)` —— 器官固定写 1；
- `texture(...)` —— 贴图路径；
- `tag('kubejs:nature')` —— 分类标签（nature = 自然类，共 11 类，见文件名）。

---

## 3. 第二步：创建器官效果文件

**操作**：新建文件 `kubejs/server_scripts/domain/organ/organ/nature/test_organ.js`（一个器官一个文件，文件名与物品同名），写入以下**完整内容**：

```js
// priority: 500

// 胸腔属性：+2 耐力
RegistryOrgan('kubejs:test_organ')
    .addScore('chestcavity:endurance', 2)

// 效果：每秒回复 0.5 点生命
function TestOrganEntityTick(customData, event, organItem, organIndex, slotType) {
    event.entity.heal(0.5)
}

// 登记：测试器官关心「每秒心跳」这一件事
RegistryOrganStrategy(
    new OrganStrategyModel('kubejs:test_organ')
        .addOnlyStrategy('entity_tick', TestOrganEntityTick)
)
```

**必须遵守的 4 条**：

1. 第一行 `// priority: 500` **不能省**——它决定脚本加载顺序，缺了会报"函数未定义"；
2. 效果文件的固定结构 = **头部注册数据 → 中间写效果函数 → 尾部 RegistryOrganStrategy 登记**。函数写中间，登记放最后；
3. `RegistryOrgan`、`RegistryOrganStrategy` 里的 ID 必须与第一步完全一致；
4. 事件名换成别的就能改触发时机，常用事件速查：

| 想让器官…… | 事件名填…… |
|---|---|
| 每秒做点事（回血/扫描） | `entity_tick` |
| 摔落时 | `entity_fall` |
| 打人时加伤 | `entity_do_damage` |
| 被打时减伤/反伤 | `entity_be_hurt` |
| 击杀敌人时 | `entity_kill` |
| 吃东西时 | `food_eaten` |
| 按主动技能键 | `key_active` |
| 手持右键 | `item_right_clicked` |

完整事件列表见 [organ_strategy_model.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/server_scripts/model/organ/organ_strategy_model.js) 顶部注释；参考成品器官直接翻同目录下的其他 `.js` 文件。

**器官属性有哪些可加？** `chestcavity:` 开头的是原版器官属性（`strength` 力量、`endurance` 耐力、`speed` 速度、`health` 生命、`defense` 防御、`luck` 幸运等）；`kubejs:` 开头的是整合包扩展（`crit_chance` 暴击率、`magic_capacity` 法术容量、`roll_energy` 翻滚能量等）。完整列表见 [organ_item_model.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/server_scripts/model/organ/organ_item_model.js) 顶部。

---

## 4. 第三步：添加物品提示文字

**操作**：打开 [client_scripts/tooltips/organ/nature.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/client_scripts/tooltips/organ/nature.js)，追加：

```js
RegistryOrganTooltip(new MultiStateTooltip('kubejs:test_organ')
    .addDefault(Text.translatable('tooltips.kubejs.test_organ.default.1').gray())
)
```

这就是最简形式：给物品挂一行默认简介，完事。

- `addDefault(...)` = 鼠标悬停时显示的一行简介；
- 引号里是**翻译键**，不要直接写中文——中文放下一步。

**可选**：想加"按住 Alt 显示效果详情"，在 `addDefault` 后面追加 `.addAlt(Text.translatable('tooltips.kubejs.test_organ.alt.1'))`，翻译键规则同上（`alt.1`、`alt.2`……）。进阶用法（Shift/Ctrl 分支、悬停关键词）参考同文件里其他器官的写法。

---

## 5. 第四步：添加中文翻译

**操作**：打开 [assets/kubejs/lang/zh_cn.json](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/assets/kubejs/lang/zh_cn.json)，追加 2 条（注意 JSON 里**每条结尾要有逗号，但最后一项后面不能有逗号**）：

```json
"item.kubejs.test_organ": "测试器官",
"tooltips.kubejs.test_organ.default.1": "一个用于练手的测试器官"
```

- 键名规则：物品名 `item.kubejs.<物品名>`；提示行 `tooltips.kubejs.<物品名>.<default/alt>.<行号>`——**必须与第三步代码里的键完全一致**（大小写敏感）；
- 若第三步用了可选的 `addAlt`，这里按同样规则补 `alt.1`、`alt.2`…… 条目即可。

---

## 6. 进游戏验证

1. **保存全部文件 → 完全重启游戏**（第一步动了 startup_scripts，`/reload` 对它无效）；
2. 进存档，输入命令：
   ```
   /give @s kubejs:test_organ
   ```
3. 把测试器官拖进胸腔任意槽位；
4. **测效果**：让自己受点伤 → 站着不动，生命应每秒缓慢回复；
5. **测显示**：鼠标悬停物品看简介。

**不生效时**，在效果函数开头临时插一行打印，`/kubejs reload server_script` 后看控制台（logs/latest.log）有没有输出：

```js
console.log(`[测试器官调试] 触发了！当前生命=${event.entity.getHealth()}`)
```

---

## 7. 常见问题排查

| 症状 | 原因与解法 |
|---|---|
| 启动报错"函数未定义" | 效果文件第一行漏了 `// priority: 500` |
| 效果没反应 | 三处物品 ID 不一致（第一步 create、第二步两处 Registry）；或忘了重启游戏 |
| 物品紫黑格子 | 贴图路径与实际 png 位置不对应（不影响逻辑，可后补图） |
| 提示显示英文键名原文 | 翻译键拼写与第三步不一致，或 zh_cn.json 有语法错误（逗号问题会让整个文件失效） |
| 想看报错详情 | 打开 `logs/latest.log` 搜 `Error`，KubeJS 会标明文件和行号 |

---

## 8. 改动清单

做完后用这张表自查：

| # | 文件 | 改动 |
|---|---|---|
| ① | `startup_scripts/item/organ/nature.js` | 追加 `event.create(...)` 一段 |
| ② | `server_scripts/domain/organ/organ/nature/test_organ.js` | 新建（完整代码见第 3 节） |
| ③ | `client_scripts/tooltips/organ/nature.js` | 追加 `RegistryOrganTooltip(...)` 一段 |
| ④ | `assets/kubejs/lang/zh_cn.json` | 追加 2 条翻译 |
| 贴图 | `assets/kubejs/textures/item/organs/nature/test_organ.png` | 16×16 png（可选） |

**换个器官做？** 把 `test_organ` 全局替换成你的新 ID、挑一个分类文件夹放文件、照第 3 节的事件表换事件名、抄一个同类器官的效果函数改数值——流程完全相同。
