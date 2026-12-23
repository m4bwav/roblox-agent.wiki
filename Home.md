roblox-agent is a set of five skills that teach an AI coding agent (Claude Code, Codex, Cursor, GitHub Copilot) to build Roblox games. The agent learns to connect to Roblox Studio safely, keep the code in files, check Luau without Studio, use Open Cloud, and write code that passes review. Each skill also says what evidence its step must leave before the agent may call the work done.

The skills sit around Roblox's own tooling and do not replace it. Studio has a built-in MCP server, and Roblox publishes an official agent plugin that registers it. roblox-agent ships no MCP server, registers no Studio server and copies no API reference.

## The skills

| Skill | Use it for |
|---|---|
| `roblox-agent-studio` | Connecting an agent to a running Studio, the playtest-and-verify loop, and the server's known problems. See [Studio MCP](Studio-MCP) |
| `roblox-agent-project` | Getting the game's scripts into files: Script Sync or Rojo, the Rokit toolchain, and one writer per script. See [Project on disk](Project-on-Disk) |
| `roblox-agent-checks` | `rbx_check.py`: build, lint, format, type and Lune checks in one JSON report. See [Checks](Checks) |
| `roblox-agent-cloud` | `rbx_cloud.py`: Luau on Roblox servers through Open Cloud, and place-version uploads. See [Open Cloud](Open-Cloud) |
| `roblox-agent-workflow` | Rules for Roblox code an agent writes or reviews, and an AGENTS.md snippet. See [Writing Roblox code](Writing-Roblox-Code) |

## Where to start

- New to it: [Getting started](Getting-Started), then [Choosing a route](Choosing-a-Route).
- Questions people ask: [FAQ](FAQ).
- Working on the repository itself: [Development](Development).

## About these pages

These pages describe roblox-agent 0.1.14. Every command output on them was printed by that release's scripts, run on Windows 11 against a fixture place and a fake Open Cloud server (see [Development](Development)). On 2026-10-11 an agent also worked in a live Studio over its MCP server, and `rbx_cloud.py` ran against the real Open Cloud API. The repository's README says what those runs showed and what is still untested.
