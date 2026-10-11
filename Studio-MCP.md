Roblox Studio has a built-in MCP server. An agent connected to it can read and edit scripts, search the DataModel, run Luau, start and stop playtests, read the console, take screenshots and drive the player character. The `roblox-agent-studio` skill connects to it and keeps the work verifiable. It does not add a server of its own.

## Connecting

1. Open Studio (Windows or macOS) and load a place. The start page is not enough (see [What an empty tool list means](#what-an-empty-tool-list-means)).
2. In Studio: Assistant, then `...`, then Settings, then MCP Servers (Manage MCP Servers in older builds). Turn on "Enable Studio as MCP server". The setting belongs to your Roblox account. Users have reported it switching itself off after Studio updates.
3. Register the server with your agent once, by one of these routes:
   - Roblox's plugin, `Roblox/roblox-studio-agent-plugin` (first published 2026-10-07). In Claude Code, run `/plugin` and search for "Roblox Studio". In Codex, run `codex plugin marketplace add Roblox/roblox-studio-agent-plugin`.
   - A manual entry. On Windows: `claude mcp add --scope local Roblox_Studio -- cmd.exe /c "cd /d %LOCALAPPDATA%\Roblox && .\mcp.bat"`. On macOS: `claude mcp add --scope local Roblox_Studio -- /Applications/RobloxStudio.app/Contents/MacOS/StudioMCP`.
   - Studio's Quick Connect, which writes the entry for Claude Code, Claude Desktop, Codex CLI, Cursor, Gemini CLI, VS Code and Antigravity.
4. Never register two. The skill runs `claude mcp list` before proposing an entry (its eval case checks for exactly that call).
5. Prove it: the agent calls `list_roblox_studios`. One entry per open Studio, each with a `studio_id`, is the evidence. A config entry alone proves nothing.

With Roblox's plugin installed, Claude Code's `/mcp` shows `plugin:roblox-studio:macos` and `plugin:roblox-studio:windows`. Only the one for your system connects; the other showing as failed is expected.

## What an empty tool list means

On the development machine (Windows 11, Studio 0.742, 2026-10-10), Studio was open on its start page with the setting off. A read-only stdio probe of the server got this answer to `initialize`:

<!-- outputs: skip (probe output from a live Studio install, recorded in the skill's RESEARCH.md R-20261010-6, not printed by the verify script) -->
```text
{"protocolVersion": "2025-06-18", "capabilities": {"tools": {"listChanged": true}}, "serverInfo": {"name": "RobloxStudio", "version": "1.0.0"}, "instructions": "Studio MCP Proxy - bridges MCP clients with Roblox Studio"}
```

The server then logged "Timed out waiting for tools to become available". It listed 0 tools, and `list_roblox_studios` returned `{"studios":[]}`. So the server runs without Studio and gains its tools only when a Studio with a place open and the setting on connects to it. Before reinstalling anything, check in this order: a place is open, the setting is on, then restart the agent so it relaunches the server.

On Windows, `%LOCALAPPDATA%\Roblox\mcp.bat` did not exist before the setting was first turned on. The server binary is `StudioMCP.exe` in the Studio version folder under `%LOCALAPPDATA%\Roblox\Versions`.

## Working rules the skill follows

- `studio_id` on every call. One agent can drive several Studios.
- Read before editing. `script_read` and `script_grep` have returned stale source on large scripts, so the agent re-reads the exact lines right before a `multi_edit` and keeps each edit small. Anchors on aligned whitespace (padded `=` signs) make `multi_edit` fail.
- From Studio 0.741, `execute_luau` runs in a capability-restricted sandbox. It cannot require unsandboxed ModuleScripts, `_G` is nil, and creating or reparenting scripts fails with an error about Capabilities. The agent names this as the sandbox rather than a refusal, and writes scripts with `multi_edit` or into synced files instead.
- Edit tools fail while a playtest runs, so the agent stops the playtest and checks `get_studio_state` first.
- There is no batch undo for agent edits. Save a version of the place, or keep the code in files where Git can undo it.
- Search tools cap their results (`script_search` top 10, `script_grep` top 50). Project-wide refactors happen on files instead.
- Inserting Creator Store assets can bring in backdoors. The agent checks inserted scripts for `require(<number>)`, `loadstring`, `getfenv` and HTTP loaders.
- Roblox's own Studio skills (rbx-debug, rbx-perf-profiling, rbx-scene-analysis, rbx-unit-test, rbx-docs-search, rbx-device-simulator-lua, rbx-create-skill) come through the server's `skill` tool. The agent uses them for those jobs.

## The playtest-and-verify loop

1. `get_studio_state`: Edit mode, the right place.
2. `start_stop_play` to start, then `execute_luau` with `datamodel_type` Server or Client to read a value or an instance and return it.
3. `get_console_output` for errors and prints. `screen_capture` for visual changes. `character_navigation` or `user_keyboard_input` to drive the player.
4. `start_stop_play` to stop. The returned values and log lines are the evidence in the reply.

The `subagent` tool's `playtest` type can run a longer test. It has reported false passes, so its claims are checked against the console.

## When the connection drops

In order:

1. Check that a place is loaded.
2. Toggle the setting off and on. This is the only fix reported for drops every 5 to 15 minutes.
3. Restart the agent.
4. Reopen the place if it was opened before Assistant finished loading.
5. Update an outdated Studio, which lacks `mcp.bat` or `StudioMCP`.
6. Check that no other program holds local port 13469.

When an agent update broke the handshake (Claude Code 2.1.281, 2026-09-25), setting `MCP_PROTOCOL_NEGOTIATION=legacy` was the workaround until Roblox's fix on 2026-09-27.

## Other servers

`Chrrxs/robloxstudio-mcp` (MIT) is the maintained fork of the archived boshyxd server and adds multi-client playtests, runtime eval, breakpoints and profilers. The skill points at it only for a job the built-in server cannot do. `Roblox/studio-rust-mcp-server` was archived on 2026-04-03. Searches for "Roblox MCP" also turn up lookalike repositories with no license and download buttons to github.io pages, and "executor" servers that drive exploit clients. The skill never recommends either.
