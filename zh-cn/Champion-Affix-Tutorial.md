# 精英怪词条添加快速实践指南

目标：**最快亲手添加一个可用的精英怪词条**——照抄照做即可。

示例：从零添加**测试词条**（`test_affix`）——精英怪生成时按等级获得永久移速加成，覆盖效果、显示、翻译、调试全流程。

## 词条系统三分钟入门

- **存储**：词条写在生物的 `persistentData.champion` 标签里，格式 `{ 词条id: 等级 }`（如 `{"health_boost": 3}`）。有词条的生物会发光（`setGlowing(true)`）。
- **赋予**：任何脚本可直接向生物写 `champion` 标签赋予词条。现有内容中主要是**熏香类饰品**（[incense](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/server_scripts/domain/item/curios/incense/)）在佩戴时给新生成的遗物 Boss 写入指定词条。
  > [spawn_control.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/server_scripts/domain/entity/champion/spawn_control.js) 的 `ApplyChampionEntityEffect(entity)` 权重随机池**仍是测试内容，未接入游戏**——正常游戏不会随机分配词条，无需注册。
- **触发**：框架在对应事件里执行策略函数。可绑定 5 种事件：`entity_spawned`（生成时一次性）/ `entity_tick`（每tick）/ `entity_be_hurt`（受击时）/ `entity_death`（死亡时）/ `entity_kill`（击杀时）。

## 全流程图

```mermaid
flowchart TD
    start([开始]) --> s1["① 创建词条文件<br/>（第2节 · 核心）"]
    s1 --> s2["② 添加翻译与 Jade 颜色<br/>（第3节）"]
    s2 --> debug["③ 木棍右键生成词条生物<br/>（第4节 · 调试钩子）"]
    debug --> reload{{"保存 → /reload<br/>（只改 server 脚本可热重载）"}}
    reload --> s4{"④ 进游戏验证<br/>（第5节）"}
    s4 -- 有效果 --> done([完成])
    s4 -- 没效果/报错 --> fix["排查问题<br/>（第6节）"]
    fix -- 修改后再测 --> s4
```

---

## 目录

1. [添加词条的 2 个步骤](#1-添加词条的-2-个步骤)
2. [第一步：创建词条文件](#2-第一步创建词条文件)
3. [第二步：添加翻译与 Jade 颜色](#3-第二步添加翻译与-jade-颜色)
4. [调试准备：木棍生成词条生物](#4-调试准备木棍生成词条生物)
5. [进游戏验证](#5-进游戏验证)
6. [常见问题排查](#6-常见问题排查)
7. [改动清单](#7-改动清单)
8. [附录：事件与现有词条速查](#8-附录事件与现有词条速查)

---

## 1. 添加词条的 2 个步骤

| 步骤 | 文件 | 做什么 |
|---|---|---|
| ① | `kubejs/server_scripts/domain/entity/champion/test_affix.js` | 新建文件（效果 + 登记） |
| ② | [zh_cn.json](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/assets/kubejs/lang/zh_cn.json) + [jade/champion.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/client_scripts/domain/jade/champion.js) | 词条名翻译 + `RegistryChampionColor` 注册 Jade 颜色（颜色可选） |
| 调试 | [debug.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/server_scripts/debug.js) | 追加木棍右键生成钩子（第4节，验证用） |

> 词条**不需要注册物品**，它只是生物身上的数据标签 + 一段策略代码。

---

## 2. 第一步：创建词条文件

**操作**：新建 `kubejs/server_scripts/domain/entity/champion/test_affix.js`（一词条一文件，文件名与词条 id 同名），写入完整内容：

```js
// priority: 500

/**
 * @param {ChampionEventCustomData} customData
 * @param {Internal.EntitySpawnedEventJS} event
 * @param {string} championKey
 * @param {number} championLevel
 */
function TestAffixEntitySpawned(customData, event, championKey, championLevel) {
    const entity = event.entity
    const speedAttr = entity.getAttribute('minecraft:generic.movement_speed')
    if (!speedAttr) return
    speedAttr.addPermanentModifier(new $AttributeModifier(
        UUID.fromString('A1B2C3D4-E5F6-4A7B-8C9D-0E1F2A3B4C5D'),
        'TestAffixSpeedUp',
        championLevel * 0.1,
        $Operation.MULTIPLY_BASE))
}

RegistryChampionStrategy(
    new ChampionStrategyModel('test_affix')
        .addStrategy('entity_spawned', TestAffixEntitySpawned)
)
```

**必须遵守的几条**：

1. 首行 `// priority: 500` **不能省**——内容脚本统一 500；
2. 策略函数固定 4 个参数：`(customData, event, championKey, championLevel)`。`championLevel` 是词条等级，效果数值**须随等级缩放**；
3. `new ChampionStrategyModel('test_affix')` 的 id 就是写入 `champion` 标签的键，**须与赋予词条时（第4节、或将来的熏香等内容）写入的键一致**；
4. 使用 `UUID`、`$AttributeModifier`、`$Operation` 等原生类前，先查 [server_scripts/import.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/server_scripts/import.js) 是否已导入；
5. `entity_spawned` 事件的 `customData.player` 是 128 格内最近的玩家（可能为 null，用前判空）。

---

## 3. 第二步：添加翻译与 Jade 颜色

**翻译**：打开 [zh_cn.json](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/assets/kubejs/lang/zh_cn.json)，在 `champion.affix.*` 区域追加：

```json
"champion.affix.test_affix.name": "疾行者 %s",
```

- `%s` 会被替换为罗马数字等级（I、II、III……）；
- 键名格式固定：`champion.affix.<词条id>.name`。

**Jade 颜色（可选）**：Jade 顶栏以颜色区分词条。整合包本体可在 [client_scripts/domain/jade/champion.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/client_scripts/domain/jade/champion.js) 里调用 `RegistryChampionColor`；附属内容包需从 Kubeloader 取出后再注册：

```js
// 整合包本体
RegistryChampionColor('test_affix', '#00e4a0')

// 附属内容包
const _RegistryChampionColor = ContentPacks.getShared('RegistryChampionColor')
_RegistryChampionColor('test_affix', '#00e4a0')
```

不加则无专属颜色，不影响显示。

---

## 4. 调试准备：木棍生成词条生物

整合包自带调试脚本 [debug.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/server_scripts/debug.js)，木棍右键监听已就位，追加生成逻辑即可。

**操作**：在 debug.js 文件末尾追加：

```js
ItemEvents.rightClicked('stick', event => {
    const level = event.level
    if (level.isClientSide()) return
    const player = event.player

    // 生成一只携带 test_affix 词条（等级 3）的僵尸
    const entity = level.createEntity('minecraft:zombie')
    entity.setPos(player.x, player.y + 1, player.z)

    const championTag = new $CompoundTag()
    championTag.putInt('test_affix', 3)          // ← 词条 id + 等级，改这里换测试对象
    entity.persistentData.put('champion', championTag)

    level.addFreshEntity(entity)
})
```

说明：

- **先写 `champion` 标签、再加入世界**——实体入世触发 `entity_spawned` 事件时策略即可读取词条并生效；
- KubeJS 允许同一物品注册多个右键监听，与 debug.js 已有的木棍监听互不干扰；
- 同时测试多条词条：往 `championTag` 多 `putInt` 几个键；
- 更换测试生物：改 `createEntity('minecraft:zombie')` 的实体 ID。

---

## 5. 进游戏验证

1. 保存全部文件，输入 `/reload`（词条文件与 debug.js 均为 server 脚本，无需重启）；
2. 手持**木棍**对空气右键——面前生成一只僵尸；
3. **看效果**：生成瞬间词条策略执行，移速明显加快（等级 3 = +30% 移速）；
4. **看显示**：准星对准它，Jade 顶栏出现"疾行者 III"；
5. 需要确认事件触发时，在策略函数开头临时插入打印：

```js
console.log(`[测试词条调试] 触发，等级=${championLevel}`)
```

---

## 6. 常见问题排查

| 症状 | 原因与解法 |
|---|---|
| 启动/reload 报"函数未定义" | 词条文件漏了 `// priority: 500`，或用了 import.js 没有的类 |
| 生物没词条 | debug.js 里 `putInt` 的键与 `ChampionStrategyModel('...')` 的 id 不一致 |
| 有词条但没效果 | 事件名拼写错误（是 `entity_be_hurt` 不是 `entity_hurt`）；或策略函数里属性为 null——加 `console.log` 确认触发 |
| 木棍右键没反应 | 未执行 `/reload`；或追加代码漏了 `isClientSide` 判断导致仅在客户端执行 |
| Jade 不显示名字 | 翻译键与词条 id 不一致（`champion.affix.<id>.name`） |
| `entity_tick` 卡顿 | tick 策略须用 `entity.age % 20 != 0` 降频，参考 [stun_aura.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/server_scripts/domain/entity/champion/stun_aura.js) |
| 查看报错详情 | `logs/latest.log` 搜 `Error`，KubeJS 会标明文件与行号 |

---

## 7. 改动清单

| # | 文件 | 改动 |
|---|---|---|
| ① | `server_scripts/domain/entity/champion/test_affix.js` | 新建（完整代码见第 2 节） |
| ② | `assets/kubejs/lang/zh_cn.json` | 追加 `champion.affix.test_affix.name` |
| ③（可选） | `client_scripts/domain/jade/champion.js`（附属包走 Kubeloader） | `RegistryChampionColor(词条id, 颜色)` |
| 调试（临时） | `server_scripts/debug.js` | 追加木棍生成钩子（验证完删除） |

---

## 8. 附录：事件与现有词条速查

**可绑定事件**（定义见 [champion_strategy_model.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/server_scripts/model/champion/champion_strategy_model.js)）：

| 事件名 | 触发时机 | 参考 |
|---|---|---|
| `entity_spawned` | 生物首次生成（一次性，适合永久属性加成） | [health_boost.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/server_scripts/domain/entity/champion/health_boost.js) |
| `entity_tick` | 每tick（**必须降频**） | [damage_aura.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/server_scripts/domain/entity/champion/damage_aura.js) |
| `entity_be_hurt` | 受击时（可改伤害） | [high_damage_suppression.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/server_scripts/domain/entity/champion/high_damage_suppression.js) |
| `entity_death` | 死亡时 | [split_on_death.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/server_scripts/domain/entity/champion/split_on_death.js) |
| `entity_kill` | 该精英怪击杀目标时 | — |

**现有词条**：`damage_aura`（群体增伤）、`heal_aura`（群体恢复）、`speed_aura`（群体加速）、`health_boost`（强健）、`split_on_death`（死亡分裂）、`chaos_protection`（混乱防护）、`high_freq_protection` / `low_freq_protection`（高频/低频限伤）、`high_damage_suppression` / `low_damage_restriction`（高伤抑制/低伤限制）、`purity_protection`（纯洁防护）、`pull` / `repel`（牵引/排斥）、`stun_aura`（眩晕）。

> 现有词条主要通过熏香饰品等专属内容赋予（如 [ancient_incense.js](https://github.com/Yorunina/No-Flesh-Within-Chest-2/blob/main/kubejs/server_scripts/domain/item/curios/incense/ancient_incense.js) 给遗物 Boss 写入限伤词条）。为正式内容赋予词条时，仿照熏香在合适的时机写 `persistentData.champion` 标签即可。
