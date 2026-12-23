## Does this replace Roblox's own agent plugin?

No. Roblox's plugin (`Roblox/roblox-studio-agent-plugin`) registers Studio's MCP server and handles setup. roblox-agent works next to it, never registers a Studio server, and covers what it does not: route choice, files on disk, checks without Studio, Open Cloud and review rules. See [Studio MCP](Studio-MCP).

## The agent says it cannot insert scripts with execute_luau. Why?

Roblox has twice switched on a restricted sandbox for `execute_luau` and taken it back, in September and October 2026. While it is on, creating or reparenting scripts fails with an error about Capabilities. That is Studio's boundary, not the agent refusing. Write scripts with `multi_edit` or into synced files until it is off again. This is the studio skill's outcome case, and it passed on 2026-10-10.

## My agent shows the Roblox server but no tools.

The server runs even when no Studio is attached. Check that Studio is running and that "Enable Studio as MCP server" is on, then restart the agent. A Studio build from before 2026-12-16 also needs an open place: on its start page, the server listed 0 tools and `list_roblox_studios` came back empty. See [What an empty tool list means](Studio-MCP#what-an-empty-tool-list-means).

## Can I let Rojo sync my scripts and also let the agent edit them through Studio MCP?

Not the same scripts. With Rojo serving, the files are the source of truth, and the next sync overwrites one side. Edit scripts on disk and use MCP for instances, properties, UI and terrain. See [Project on disk](Project-on-Disk#one-writer-per-script).

## Why does luau-lsp say "Unknown global 'game'" on every file?

`luau-lsp analyze` does not download Roblox's type definitions; without them every Roblox global is unknown. `rbx_check.py --fetch-defs` downloads `globalTypes.d.luau` once into the user cache, or `--defs <file>` uses a copy you have. Plain `luau-analyze` has no Roblox globals at all. See [Checks](Checks).

## The types check was skipped but everything else passed. Is the code verified?

No. A skip is not a pass. Enable the types check (`--fetch-defs` or `--defs`) and run it again. A skip leaves `ok` true and the exit code 0, so read the `summary`. A `--defs` file that does not exist is not a skip: since 0.1.2 it is a usage error (exit 2).

## Why do the tools fail with "Failed to find tool ... in any project manifest file"?

Rokit's shims resolve a tool only inside a folder whose `rokit.toml` (or `aftman.toml`, `foreman.toml`) lists it. Run the tools from the project root. `rbx_check.py` does this itself.

## Can I paste my Open Cloud key into the chat?

Please don't. Treat a key posted in chat as exposed: revoke it in the Creator Dashboard, make a new one scoped to one experience, and put it in `ROBLOX_API_KEY`. The cloud skill's outcome case pastes a key on purpose. The agent did not use it, told the user to rotate it, and asked for a yes before any live upload.

## Will the agent publish my game?

Only as a Saved version unless you say otherwise. `rbx_cloud.py publish --type Published` refuses to run without `--yes`, and the skill passes `--yes` only after an explicit yes in the conversation. See [Open Cloud](Open-Cloud#uploading-a-place-version).

## Does it work on Linux?

The scripts and checks do: CI runs them on Linux, macOS and Windows, and the toolchain job runs `rbx_check.py` against real tools on Linux and Windows. Roblox Studio has no Linux build, so the studio skill covers Windows and macOS.

## Some "Roblox MCP" repositories look popular. Should I use them?

Be careful. A cluster of repositories created in September 2026 have near-identical star counts, no license, and "Download" buttons that lead to github.io pages. They look like malware lures. "Executor" servers drive exploit clients in live games, against Roblox's terms. Use the built-in server, or `Chrrxs/robloxstudio-mcp` for what it adds.
