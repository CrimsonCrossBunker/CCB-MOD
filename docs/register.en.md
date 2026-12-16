# Register a community MOD

## MOD format and Lua Platform v1 docs

**`Lua Platform v1` (`main.lua` + optional `mod.lua` `ccb.ModDefinition`, `lua_api: 1`) is the standard CCB MOD format.**

- `modinfo.json` is retained only for legacy static-data compatibility; **EOC (Effect On Condition) and Lua v5 are retired**. Author new MODs and migrations on `Lua Platform v1`.
- Each download must be a fixed-version HTTPS ZIP containing one MOD, with `main.lua` (and optional `mod.lua`, or legacy `modinfo.json`) at the root or inside one wrapper directory.
- See [`mods/Monkey_King`](../mods/Monkey_King/) for a working all-Lua `Lua Platform v1` MOD (`main.lua`, `mod.lua`, and `profession.lua`).

Official `Lua Platform v1` guides in `CCB-Docs`:

- **Quickstart & Architecture**:
  - [Lua Platform v1: Quickstart](https://crimsoncrossbunker.github.io/CCB-Docs/en/api/lua/v1/overview/)
  - [Lua Platform v1: Two-Stage Lifecycle & Runtime Architecture](https://crimsoncrossbunker.github.io/CCB-Docs/en/api/lua/v1/lifecycle-and-architecture/)
- **Cookbooks**:
  - [Items, Armor, Multi-Pockets, Recipes & Construction](https://crimsoncrossbunker.github.io/CCB-Docs/en/api/lua/v1/cookbook/items-and-recipes/)
  - [Active Items, Effects, Mutations, CBMs, Spells & Tasks](https://crimsoncrossbunker.github.io/CCB-Docs/en/api/lua/v1/cookbook/active-items-buffs-and-tasks/)
  - [Monsters, Special Attacks, Item Groups & Mapgen](https://crimsoncrossbunker.github.io/CCB-Docs/en/api/lua/v1/cookbook/monsters-and-mapgen/)
  - [NPC Dialogue Trees, Factions, Camps & Missions](https://crimsoncrossbunker.github.io/CCB-Docs/en/api/lua/v1/cookbook/dialogue-and-missions/)
  - [Event Hooks, Interception, State & Co-op Multiplayer](https://crimsoncrossbunker.github.io/CCB-Docs/en/api/lua/v1/cookbook/hooks-state-and-coop/)
  - [Migrating CDDA JSON + EOC to CCB Lua Platform v1](https://crimsoncrossbunker.github.io/CCB-Docs/en/api/lua/v1/cookbook/cdda-eoc-migration/)
- **7-Volume API Reference**:
  - [Entrypoint and Core Types](https://crimsoncrossbunker.github.io/CCB-Docs/en/api/lua/v1/reference/entrypoint-and-core/)
  - [Content Definitions and Builders (`ccb.content`)](https://crimsoncrossbunker.github.io/CCB-Docs/en/api/lua/v1/reference/content/)
  - [Runtime and Event Hooks (`ccb.runtime`)](https://crimsoncrossbunker.github.io/CCB-Docs/en/api/lua/v1/reference/runtime-and-events/)
  - [Domain Services (`ccb.services`)](https://crimsoncrossbunker.github.io/CCB-Docs/en/api/lua/v1/reference/services/)
  - [NPC Dialogue System (`ccb.dialogue`)](https://crimsoncrossbunker.github.io/CCB-Docs/en/api/lua/v1/reference/dialogue/)
  - [State, Tasks, and Presentation](https://crimsoncrossbunker.github.io/CCB-Docs/en/api/lua/v1/reference/state-tasks-presentation/)
  - [Complete Class and Function Index](https://crimsoncrossbunker.github.io/CCB-Docs/en/api/lua/v1/reference/class-index/)

## Apply without a PR

Use the [submission form](https://crimsoncrossbunker.github.io/CCB-MOD/submit.html?lang=en).
Generate an entry, open the GitHub application draft, add test evidence, sign in and submit it yourself.
Alternatively use the repository's MOD submission issue template. Applications are public; never include tokens or private information.
Track progress in the issue. A submission is not automatic approval and does not transfer maintenance to CCB.
If you want CCB to take over the source, request that explicitly; maintainers must confirm licensing and ownership first.

## Submit a PR directly

1. Develop and release the MOD in your own repository. The download URL must point directly to a ZIP.
2. Copy `registry/community/example.yml` to `registry/community/<mod-id>.yml`.
3. Fill in the authors, maintainers, version, license, supported CCB versions, `lua_api: 1` (omit only for legacy static JSON MODs), and download URL.
4. Run `python3 scripts/build_catalog.py`.
5. Open a pull request. A Registry maintainer reviews it manually after the automated checks pass.
6. A maintainer runs **Deploy to GitHub Pages** in the organization website's Actions. The website and launcher receive the update after deployment succeeds.

The first-version baseline is `0.Ag-Candidate-2026-09-05-0219` (`lua_api: 1`), and `Monkey_King` 0.4.1 targets `2026-09-07-2111`. Record the exact tag you tested.
CI checks the catalog format, generated files, and packaging. Authors or maintainers perform game validation.
Create `config/` inside an isolated user directory before running `--check-mods <id>`, then test in a new world.

The author remains responsible for a community MOD. Use `not-tested` when compatibility is unknown
and `failed` when a check fails; registration never requires pretending that a MOD was verified.

## Maintainer workflow

1. Confirm author/maintainer authorization, source access and licensing. Do not infer credits from commit counts.
2. Check a fixed-version HTTPS ZIP with one MOD (`main.lua`, or legacy `modinfo.json`) at the root or inside one directory.
3. Save the generated JSON (valid YAML) under `registry/community/<id>.yml`; help with missing translations and play instructions.
4. Test loading and new-world behavior in an isolated user directory. Leave `not-tested` if untested; `passed` needs exact game version, date and real evidence.
5. Generate and validate the catalog, merge through a PR, run the main site's deployment, verify the public entry and ZIP, then reply in the application issue.
6. Updates use an issue or PR with a new package version and URL. Delist abandoned/broken entries manually and redeploy; do not remotely delete players' installed MODs.

See the [catalog API](api.md). No database, review bot or admin dashboard is needed.
