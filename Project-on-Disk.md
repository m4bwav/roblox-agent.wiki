An agent edits files well and Studio's DataModel badly. The `roblox-agent-project` skill gets a game's scripts into files that Git tracks, with one clear sync direction.

## Script Sync or Rojo

| | Studio Script Sync | Rojo 7.8 |
|---|---|---|
| Released | Full release 2026-06-17 (public beta from 2025-11-12) | 7.8.1 on 2026-12-19 |
| Source of truth | The place | The files |
| What syncs | Script, LocalScript, ModuleScript and Folder, both ways | Anything `default.project.json` describes: scripts, models, properties, data files |
| Extra tools | None | Rojo and its Studio plugin, usually through Rokit |
| Limits | 10,000 scripts per top-level synced instance, 128 top-level instances; non-editable packages do not update from disk | Studio-only changes do not come back to disk unless you run `rojo syncback` |
| Choose it when | The team builds in Studio and wants no extra tools | Git is the source of truth, CI builds the place, or the project uses Wally or pesde packages |

Roblox's own docs say Script Sync is not a Rojo replacement, and recommend Rojo when the file system must be the source of truth. Roblox's coding-harness guide still tells readers to enable Script Sync under Beta Features, which disagrees with the full-release post.

Script Sync file names:

| File | Instance |
|---|---|
| `name.luau` | ModuleScript |
| `name.server.luau` | Script |
| `name.client.luau` | Script with client run context |
| `name.local.luau` | LocalScript |
| `name/` | Folder |
| `name/init.server.luau` | A script with children |

Setting it up is a click in Studio: select folders in Explorer, right-click, Sync to..., pick a directory. On a conflict Studio shows a Keep Studio or Keep Disk dialog, and the skill leaves that choice to you.

## One writer per script

- With Rojo serving, scripts are edited on disk only, never through Studio MCP or by hand in Studio.
- Studio MCP is for what is not on disk: instances, properties, UI and terrain.
- Rojo and Script Sync never manage the same scripts.

A script that exists only in Studio and is not in the project file is not overwritten by Rojo. Once you want it tracked, move it to disk and edit it there from then on.

## The toolchain with Rokit

Verified on Windows 11 on 2026-10-10: Rokit 1.2.0 from its release zip, then `rokit self-install`, which adds `~/.rokit/bin` to your user PATH (open a new terminal afterwards). On macOS and Linux Rokit's install script does the same. Aftman is archived. Rokit still reads `aftman.toml` and `foreman.toml`, but new projects write `rokit.toml`.

In the project:

```sh
rokit init
rokit add rojo-rbx/rojo
rokit add JohnnyMorganz/StyLua
rokit add Kampfkarren/selene
rokit add JohnnyMorganz/luau-lsp
rokit add lune-org/lune
```

The verify run on 2026-12-22 used rojo 7.8.1, StyLua 2.7.0, selene 0.33.0, luau-lsp 1.71.0 and lune 0.11.2, installed this way. `rokit add` can ask to trust a tool on first use; from a shell with no terminal, `rokit add --force` or `rokit trust <owner/repo>` avoids the prompt. `rojo upload` publishes live unless you give `--skip-publish`, and without `--api-key` it uses the Roblox login cookie on the machine. Add `UpliftGames/wally` or `pesde-pkg/pesde` only if the project uses packages.

Rokit's shims resolve a tool only inside a folder whose manifest lists it. Outside one, every tool fails with "Failed to find tool ... in any project manifest file", so run them from the project root. `rbx_check.py` does that for you.

## Starting or converting a project

- New place: `rojo init` writes a place template with `.luau` files and runs `git init` (`--skip-git` skips that). It maps `ReplicatedStorage.Shared` to `src/shared`, `ServerScriptService.Server` to `src/server`, and `StarterPlayer.StarterPlayerScripts.Client` to `src/client`. Add a `selene.toml` with `std = "roblox"`.
- Existing place file: `rojo syncback` (new in 7.7.0) pulls it into the project layout once.
- Ignore build output and generated files in `.gitignore`: `*.rbxl`, `*.rbxlx`, `sourcemap.json`, and the package folders (`Packages/`, `ServerPackages/`, `DevPackages/`, `roblox_packages/`).

## Editor types

`rojo sourcemap -o sourcemap.json` gives luau-lsp the DataModel paths. For instances that exist only in Studio, the "Luau Language Server Companion" Studio plugin sends them to the editor. Script Sync on its own gives the editor no types.

## Proof

`rojo build -o build.rbxl` exits 0, or the folder shows as synced in Studio. Then the [Checks](Checks).
