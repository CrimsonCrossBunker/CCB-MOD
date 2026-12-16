# CCB-MOD
CCB-MOD is the public catalog for external Cataclysm: Cleanwater Bomb Mods.
It contains two kinds of entries:

- `ccb-maintained`: source is stored under `mods/` and maintained by CCB;
- `community`: source remains in the author's repository and only its catalog entry is stored here.

The generated [`mods.json`](generated/mods.json) is the single data source for
the MOD website and Catapult. There is no account system or database in v1.
Validation catches basic format errors; maintainers handle exceptions in pull requests.

CCB-MOD 是《大灾变：清水炸弹》的外部 MOD 目录。第一版只分两类：

- `ccb-maintained`：源码放在 `mods/`，由 CCB 或指定维护者维护；
- `community`：源码保留在作者仓库，这里只登记信息和下载地址。

MOD 站和 Catapult 共用 [`generated/mods.json`](generated/mods.json)。第一版不做账号、
评分或数据库；自动检查只处理基本格式，其余问题由维护者在 PR 中人工处理。

Public catalog / 公开目录：<https://crimsoncrossbunker.github.io/CCB-MOD/>。
The organization website deploy copies the validated catalog and generated
CCB-maintained MOD packages to this path. 第一版由组织主站在部署时复制已校验目录与
CCB 维护包到该地址；更新异常由维护者人工处理。

## Local checks / 本地检查

```sh
python3 -m pip install -r requirements.txt
python3 scripts/build_catalog.py --check
python3 -m unittest discover -s tests -p 'test_*.py'
python3 scripts/package_mods.py --output /tmp/ccb-mod-packages
```

Registration instructions:

- [申请收录 / Submit a MOD](https://crimsoncrossbunker.github.io/CCB-MOD/submit.html): generate a manifest and open a GitHub issue draft, no PR skills required.
- [目录 API / Catalog API](docs/api.md)
- Current catalog: `Monkey_King` 0.4.1 by g1ytx, requiring CCB `2026-09-07-2111`. License not declared; the repository MIT license does not cover this MOD.
- 当前收录：g1ytx 的「猴王传承」0.4.1，适配 CCB `2026-09-07-2111`。许可证未声明，不适用仓库 MIT 许可。
- The four former examples are no longer listed or packaged. Their sources remain only as offline regression fixtures under `tests/fixtures/examples/`; historical acceptance records are not current listings.
- 四个旧示例已下架，源码仅保留为离线回归测试夹具；不会删除玩家已经安装的副本。

- [简体中文](docs/register.zh-Hans.md)
- [English](docs/register.en.md)

## MOD Format & Documentation / MOD 格式与开发文档

**`Lua Platform v1`** (`main.lua` + optional `mod.lua` `ccb.ModDefinition`, `lua_api: 1`) is the standard CCB MOD format. `modinfo.json` is retained only for legacy static-data compatibility; EOC and Lua v5 are retired.

**`Lua Platform v1`**（入口 `main.lua` + 可选 `mod.lua` 的 `ccb.ModDefinition`，`lua_api: 1`）是标准 CCB MOD 格式。`modinfo.json` 仅保留用于历史纯静态数据兼容；EOC 与旧版 Lua v5 已退役。

- Quickstart / 快速入门：[中文](https://crimsoncrossbunker.github.io/CCB-Docs/api/lua/v1/overview/) · [English](https://crimsoncrossbunker.github.io/CCB-Docs/en/api/lua/v1/overview/)
- Two-Stage Lifecycle & Runtime Architecture / 两阶段生命周期与运行时架构：[中文](https://crimsoncrossbunker.github.io/CCB-Docs/api/lua/v1/lifecycle-and-architecture/) · [English](https://crimsoncrossbunker.github.io/CCB-Docs/en/api/lua/v1/lifecycle-and-architecture/)
- Cookbooks / 实战指南：
  - Items, Armor, Multi-Pockets, Recipes & Construction / 物品、护甲、多口袋与配方/建造：[中文](https://crimsoncrossbunker.github.io/CCB-Docs/api/lua/v1/cookbook/items-and-recipes/) · [English](https://crimsoncrossbunker.github.io/CCB-Docs/en/api/lua/v1/cookbook/items-and-recipes/)
  - Active Items, Effects, Mutations, CBMs, Spells & Tasks / 主动道具、增益效果、突变、CBM、法术与定时任务：[中文](https://crimsoncrossbunker.github.io/CCB-Docs/api/lua/v1/cookbook/active-items-buffs-and-tasks/) · [English](https://crimsoncrossbunker.github.io/CCB-Docs/en/api/lua/v1/cookbook/active-items-buffs-and-tasks/)
  - Monsters, Special Attacks, Item Groups & Mapgen / 怪物、特殊攻击、掉落组与地图生成：[中文](https://crimsoncrossbunker.github.io/CCB-Docs/api/lua/v1/cookbook/monsters-and-mapgen/) · [English](https://crimsoncrossbunker.github.io/CCB-Docs/en/api/lua/v1/cookbook/monsters-and-mapgen/)
  - NPC Dialogue Trees, Factions, Camps & Missions / NPC 对话树、阵营、营地与任务：[中文](https://crimsoncrossbunker.github.io/CCB-Docs/api/lua/v1/cookbook/dialogue-and-missions/) · [English](https://crimsoncrossbunker.github.io/CCB-Docs/en/api/lua/v1/cookbook/dialogue-and-missions/)
  - Event Hooks, Interception, State & Co-op Multiplayer / 事件钩子、交互拦截、持久状态与多人协同：[中文](https://crimsoncrossbunker.github.io/CCB-Docs/api/lua/v1/cookbook/hooks-state-and-coop/) · [English](https://crimsoncrossbunker.github.io/CCB-Docs/en/api/lua/v1/cookbook/hooks-state-and-coop/)
  - Migrating CDDA JSON + EOC to CCB Lua Platform v1 / CDDA JSON + EOC 迁入 CCB Lua 速查表：[中文](https://crimsoncrossbunker.github.io/CCB-Docs/api/lua/v1/cookbook/cdda-eoc-migration/) · [English](https://crimsoncrossbunker.github.io/CCB-Docs/en/api/lua/v1/cookbook/cdda-eoc-migration/)
- 7-Volume API Reference / 七卷 API 参考手册：
  - Entrypoint and Core Types / 入口与核心类型：[中文](https://crimsoncrossbunker.github.io/CCB-Docs/api/lua/v1/reference/entrypoint-and-core/) · [English](https://crimsoncrossbunker.github.io/CCB-Docs/en/api/lua/v1/reference/entrypoint-and-core/)
  - Content Definitions and Builders (`ccb.content`) / 内容定义与构建器：[中文](https://crimsoncrossbunker.github.io/CCB-Docs/api/lua/v1/reference/content/) · [English](https://crimsoncrossbunker.github.io/CCB-Docs/en/api/lua/v1/reference/content/)
  - Runtime and Event Hooks (`ccb.runtime`) / 运行时与事件钩子：[中文](https://crimsoncrossbunker.github.io/CCB-Docs/api/lua/v1/reference/runtime-and-events/) · [English](https://crimsoncrossbunker.github.io/CCB-Docs/en/api/lua/v1/reference/runtime-and-events/)
  - Domain Services (`ccb.services`) / 领域服务接口：[中文](https://crimsoncrossbunker.github.io/CCB-Docs/api/lua/v1/reference/services/) · [English](https://crimsoncrossbunker.github.io/CCB-Docs/en/api/lua/v1/reference/services/)
  - NPC Dialogue System (`ccb.dialogue`) / NPC 对话系统：[中文](https://crimsoncrossbunker.github.io/CCB-Docs/api/lua/v1/reference/dialogue/) · [English](https://crimsoncrossbunker.github.io/CCB-Docs/en/api/lua/v1/reference/dialogue/)
  - State, Tasks, and Presentation / 状态、任务与界面表现：[中文](https://crimsoncrossbunker.github.io/CCB-Docs/api/lua/v1/reference/state-tasks-presentation/) · [English](https://crimsoncrossbunker.github.io/CCB-Docs/en/api/lua/v1/reference/state-tasks-presentation/)
  - Complete Class and Function Index / 完整类与函数索引：[中文](https://crimsoncrossbunker.github.io/CCB-Docs/api/lua/v1/reference/class-index/) · [English](https://crimsoncrossbunker.github.io/CCB-Docs/en/api/lua/v1/reference/class-index/)

Additional local checks: `node --test tests/test_site.cjs` and `lua tests/test_examples.lua`.
The Lua test uses fake services for behavior checks; real-game evidence is recorded separately in [acceptance-v1.md](docs/acceptance-v1.md).
