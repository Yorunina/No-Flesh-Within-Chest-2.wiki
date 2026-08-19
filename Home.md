# No Flesh Within Chest 2 — 文档首页

基于 **Chest Cavity（胸腔器官系统）** 的 Minecraft 1.20.1 Forge 整合包。本 Wiki 面向整合包开发者与贡献者，讲解如何为本整合包添加玩法内容（器官、精英怪词条、胸腔类型、饰品等，全部通过 KubeJS 脚本实现）。

## 教程索引

| 教程 | 内容 | 涉及目录 |
|---|---|---|
| [器官添加教程](zh-cn/Organ-Tutorial.md) | 注册一个器官物品：器官属性、事件效果、tooltip、翻译、贴图的完整流程 | `startup_scripts` · `server_scripts` · `client_scripts` |
| [精英怪词条添加教程](zh-cn/Champion-Affix-Tutorial.md) | 为精英怪框架添加新词条：策略函数、赋予方式、Jade 颜色显示 | `server_scripts` · `client_scripts` |
| [胸腔类型添加教程](zh-cn/Chest-Cavity-Type-Tutorial.md) | 定义新的 `cc_inventory_types` GUI 布局、绑定生物默认器官、生成对应注射器 | `data` · `startup_scripts` |
| [饰品添加教程](zh-cn/Curios-Tutorial.md) | 添加饰品（熏香/记忆/奇迹等槽位）与 CuriosStrategy 策略效果 | `startup_scripts` · `server_scripts` · `client_scripts` |
| [Tetra 工具添加教程](zh-cn/Tetra-Tool-Tutorial.md) | 自定义 Tetra 模块化工具：模块/图纸/打磨数据包、效果脚本、贴图与图标 | `data` · `startup_scripts` · `server_scripts` · `assets` |

> 建议从**器官添加教程**入手——器官系统是本整合包的核心，其余系统的事件框架与之同构。

## AI 辅助开发

[AI-Guide（AI 引导词）](AI-Guide.md) — 整合包开发规范的机器可读版本。**复制全文**发给任意 AI（作为首条消息或系统提示词），即可让其在零项目上下文下生成符合本整合包框架规范的 KubeJS 代码。

## 相关链接

- [代码仓库](https://github.com/Yorunina/No-Flesh-Within-Chest-2)
