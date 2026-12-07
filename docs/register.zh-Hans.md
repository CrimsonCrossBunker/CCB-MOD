# 登记民间 MOD

## MOD 格式与开发文档

**`Lua Platform v1`（入口 `main.lua` + 可选 `mod.lua` 中的 `ccb.ModDefinition`，`lua_api: 1`）是标准 CCB MOD 格式**。

- `modinfo.json` 仅作历史纯静态数据兼容保留；**EOC（Effect On Condition）与旧版 Lua v5 已退役**，新 MOD 及迁移作品请一律基于 `Lua Platform v1` 开发。
- 下载包必须使用固定版本 HTTPS ZIP，每个 ZIP 只包含一个 MOD，并将 `main.lua`（及可选 `mod.lua`；或历史兼容 MOD 的 `modinfo.json`）放在 ZIP 根目录或一层包装目录内。
- 仓库内参考示例见 [`mods/Monkey_King`](../mods/Monkey_King/)（纯 `Lua Platform v1`，包含 `main.lua`、`mod.lua` 与 `profession.lua`）。

`CCB-Docs` 中的 `Lua Platform v1` 官方文档：

- **快速入门与架构**：
  - [Lua Platform v1：从零到运行（Quickstart）](https://crimsoncrossbunker.github.io/CCB-Docs/api/lua/v1/overview/)
  - [Lua Platform v1：两阶段生命周期与运行时架构](https://crimsoncrossbunker.github.io/CCB-Docs/api/lua/v1/lifecycle-and-architecture/)
- **Cookbook 实战指南**：
  - [物品、护甲、多口袋与配方/建造](https://crimsoncrossbunker.github.io/CCB-Docs/api/lua/v1/cookbook/items-and-recipes/)
  - [主动道具、增益效果、突变、CBM、法术与定时任务](https://crimsoncrossbunker.github.io/CCB-Docs/api/lua/v1/cookbook/active-items-buffs-and-tasks/)
  - [怪物、特殊攻击、掉落组与地图生成](https://crimsoncrossbunker.github.io/CCB-Docs/api/lua/v1/cookbook/monsters-and-mapgen/)
  - [NPC 对话树、阵营、营地与任务](https://crimsoncrossbunker.github.io/CCB-Docs/api/lua/v1/cookbook/dialogue-and-missions/)
  - [事件钩子、交互拦截、持久状态与多人协同](https://crimsoncrossbunker.github.io/CCB-Docs/api/lua/v1/cookbook/hooks-state-and-coop/)
  - [CDDA JSON + EOC 迁入 CCB Lua 速查表](https://crimsoncrossbunker.github.io/CCB-Docs/api/lua/v1/cookbook/cdda-eoc-migration/)
- **七卷 API 参考手册**：
  - [入口与核心类型](https://crimsoncrossbunker.github.io/CCB-Docs/api/lua/v1/reference/entrypoint-and-core/)
  - [内容定义与构建器 (`ccb.content`)](https://crimsoncrossbunker.github.io/CCB-Docs/api/lua/v1/reference/content/)
  - [运行时与事件钩子 (`ccb.runtime`)](https://crimsoncrossbunker.github.io/CCB-Docs/api/lua/v1/reference/runtime-and-events/)
  - [领域服务接口 (`ccb.services`)](https://crimsoncrossbunker.github.io/CCB-Docs/api/lua/v1/reference/services/)
  - [NPC 对话系统 (`ccb.dialogue`)](https://crimsoncrossbunker.github.io/CCB-Docs/api/lua/v1/reference/dialogue/)
  - [状态、任务与界面表现](https://crimsoncrossbunker.github.io/CCB-Docs/api/lua/v1/reference/state-tasks-presentation/)
  - [完整类与函数索引](https://crimsoncrossbunker.github.io/CCB-Docs/api/lua/v1/reference/class-index/)

## 不会提交 PR？直接申请

打开 [申请收录](https://crimsoncrossbunker.github.io/CCB-MOD/submit.html?lang=zh-Hans)，填写信息，
生成登记文件，然后打开 GitHub 申请草稿。登录 GitHub，补充测试记录并自己点击提交。
也可直接使用仓库的“MOD 收录申请”Issue 模板。申请信息公开；不要填写令牌或个人隐私。
审核进度在该 Issue 跟进。申请本身不会立即上架，民间 MOD 也不会因此变成 CCB 维护。
如果希望 CCB 接管源码，请在 Issue 中另外说明；维护者确认许可和接管人后才转为 `ccb-maintained`。

## 熟悉 Git：直接提交登记 PR

1. 在你自己的仓库开发并发布 MOD；下载地址必须直接指向 ZIP。
2. 复制 `registry/community/example.yml` 为 `registry/community/<mod-id>.yml`。
3. 填写作者、维护者、版本、许可证、CCB 版本、`lua_api: 1`（仅历史静态 JSON 兼容 MOD 可省略）和下载地址。
4. 运行 `python3 scripts/build_catalog.py`。
5. 提交 PR。自动检查通过后，由 Registry 维护者人工确认并合并。
6. 维护者到组织主站的 Actions 运行“Deploy to GitHub Pages”。部署成功后，网站和启动器才能读到更新。

首版目录基线为 `0.Ag-Candidate-2026-09-05-0219`（`lua_api: 1`），当前示例 `Monkey_King` 0.4.1 适配 `2026-09-07-2111`。作者请填写实际测试的完整版本号。
CI 检查注册格式、目录一致性和打包；游戏下载及运行验证由作者或维护者执行。
命令行验证前需创建用户目录下的 `config/`，再运行 `--check-mods <id>`；随后在新世界测试。

民间 MOD 仍由作者维护。无法确认兼容性时使用 `not-tested`；失败时使用 `failed`，
不需要为了登记而假装已经验证。

## 维护者：收到申请以后

1. 确认提交人是作者或获授权维护者、源码和许可可访问；作者字段不凭 Git 提交数量猜测。
2. 检查 ZIP 是固定版本链接，只含一个 MOD，`main.lua`（或历史兼容 `modinfo.json`）位于根目录或一层包装目录。
3. 将生成的 JSON（也是有效 YAML）保存为 `registry/community/<id>.yml`，必要时协助补齐双语信息和怎么玩。
4. 在隔离目录验证加载、新世界玩法；没有做过就保持 `not-tested`。`passed` 必须附完整游戏版本、日期和实际测试记录。
5. 生成目录、运行校验、通过 PR 合并。随后运行主站部署并确认公网条目及 ZIP 可访问，再回到申请 Issue 告知结果。
6. 后续更新仍用 Issue 或 PR，使用新包版本和新 ZIP。无法维护时人工删除登记并重新部署；不会远程删除玩家已安装的 MOD。

入口、字段和客户端规则见 [目录 API](api.md)。不用数据库、机器人审核或后台管理面板。
