# No Flesh Within Chest 2 — Documentation

| Language | Documents |
|---|---|
| 简体中文 | [器官添加教程](./zh-CN/OrganTutorial.md) |
| English | [Organ Quick-Start Guide](./en-US/OrganTutorial.md) |

---

## Document Map

- **architecture** — Modpack KubeJS architecture: directory layout & loading, strategy-pattern event dispatch (organ / champion / curios registries), organ system internals, champion affixes, FTB Quests structure, mod list, extension checklists. For AI agents and developers.
- **organ-tutorial** — Hands-on quick start: add a working test organ in 5 steps (register item → effect file → tooltip → localization → in-game verification). No KubeJS background required.

## Maintenance Rules

- **zh-CN is the source of truth** — update the Chinese docs first, then sync changes to en-US.
- Each document carries a language switch bar at the top linking to its counterpart.
- Links from docs to project source are relative (`../../kubejs/...`); do not break the directory layout `zh-CN/` / `en-US/` when moving files.
