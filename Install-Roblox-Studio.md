**Roblox Studio** is where Roblox games are built and play-tested. The `roblox-agent-studio` skill connects your agent to Studio's built-in MCP server, so the agent can read and edit the open place and run play tests. Studio runs on Windows and macOS only; there is no Linux version. Code-on-disk work and the checks do not need Studio running.

## Windows and macOS

Not tested by this wiki's author; written from Roblox's guide at <https://create.roblox.com/docs/studio/setup>, read 2026-12-06.

1. You need a Roblox account. Create one at <https://www.roblox.com> if you have none.
2. Go to <https://create.roblox.com/docs/studio/setup> and follow the download link for Studio.
3. Run the installer (Windows) or open the downloaded file and drag Studio into Applications (macOS).
4. Open Studio and sign in.

## Connect your agent

The steps (turning on Studio's MCP server, installing Roblox's own agent plugin, proving the link with `list_roblox_studios`) are on [Studio MCP](Studio-MCP). Ask the agent "connect to Roblox Studio" and the skill walks through them.

## If something goes wrong

- The agent sees no Studio: Studio must be open, with its MCP server turned on. Studio updates have turned the setting off before; check it again after each update ([Studio MCP](Studio-MCP)).
- More in [Troubleshooting](Troubleshooting).
