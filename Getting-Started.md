New to this? Get what you need below, skipping any you already have, then install the skills.

## What you need

- An agent that reads Agent Skills: Claude Code, Codex, Cursor, GitHub Copilot (CLI or VS Code), or Gemini CLI.
- Python 3.9 or newer for the two scripts ([Install Python](Install-Python)). Skip if `python --version` prints 3.9 or later. They use the standard library only. CI runs them on Python 3.9 and 3.14 on Linux, macOS and Windows.
- For the checks: the Roblox toolchain installed with Rokit (rojo, selene, StyLua, luau-lsp, optionally lune). See [Install Rokit](Install-Rokit).
- For Studio work: Roblox Studio on Windows or macOS ([Install Roblox Studio](Install-Roblox-Studio)). There is no Linux Studio.
- For Open Cloud: an API key you create in the Creator Dashboard ([Open Cloud](Open-Cloud)).

Stuck? See [Troubleshooting](Troubleshooting).

The skills install none of these. The agent asks before it installs anything.

## Install as a plugin

In Claude Code:

<!-- outputs: skip (commands typed into Claude Code, not output) -->
```text
/plugin marketplace add m4bwav/roblox-agent
/plugin install roblox-agent@roblox-agent
```

Install Roblox's own plugin next to it for the Studio connection: run `/plugin` and search for "Roblox Studio". roblox-agent never registers a Studio server, so the two plugins never offer the same tools twice. Not tested here: whether `/plugin` finds Roblox's plugin (its repository has no Claude marketplace file of its own).

## Install as plain skills

Clone the repository somewhere stable and link each folder under `skills/` into your agent's skills folder:

- Claude Code reads `~/.claude/skills/`.
- Copilot CLI and several others read `~/.agents/skills/`.
- VS Code Copilot reads `~/.copilot/skills/` and a repository's `.github/skills/`.

On Windows, junctions need no administrator rights:

<!-- snippets: skip (install commands copied from the README; not run by the verify script) -->
```powershell
git clone https://github.com/m4bwav/roblox-agent
foreach ($s in Get-ChildItem roblox-agent\skills -Directory) { New-Item -ItemType Junction -Path "$HOME\.claude\skills\$($s.Name)" -Target $s.FullName }
```

On macOS and Linux (not tested here):

<!-- snippets: skip (install commands copied from the README; not run by the verify script) -->
```sh
git clone https://github.com/m4bwav/roblox-agent
for s in roblox-agent/skills/*/; do ln -s "$PWD/$s" ~/.claude/skills/; done
```

`git pull` in the clone then updates every agent at once. Each tagged release also carries a zip of the five skill folders plus README, LICENSE and SECURITY.md.

## First things to ask the agent

- "Set up Rojo and a rokit.toml for my Roblox game" (roblox-agent-project).
- "Check my Roblox code" (roblox-agent-checks).
- "Connect Claude to Roblox Studio" (roblox-agent-studio).
- "Review this RemoteEvent handler for exploits" (roblox-agent-workflow).

Each skill reads its `evergreen.json` first and tells you in one line if its research is due for a refresh.
