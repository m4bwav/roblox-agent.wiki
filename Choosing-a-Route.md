An agent can work on a Roblox game three ways. Each needs different things and proves its work differently. The skills pick the lowest route that covers the job.

| Route | Needs | Good for | Evidence the step worked |
|---|---|---|---|
| Files on disk (Rojo or Script Sync) | The toolchain; Studio only to see the result | Scripts, modules, tests, CI: most coding work | `rojo build` exit 0, then a passing `rbx_check.py` report |
| Studio MCP | Studio running, the MCP setting on (builds from before 2026-12-16 also need an open place) | Inspecting the DataModel, console output, screenshots, playtests, edits to instances, UI and terrain | `list_roblox_studios` lists the Studio; a read-back or a playtest log after each edit |
| Open Cloud | An API key scoped to one experience | Engine tests on real Roblox servers, place uploads, CI | The task's JSON shows `state: COMPLETE` with results, or a `versionNumber` |

## How the choice usually goes

1. Code lives on disk. The agent edits files, and Git can undo anything. Experienced users report this setup most often, and Roblox's own coding-harness guide pairs Script Sync with an external agent the same way.
2. Studio MCP is for what files cannot hold or show: instances that are not on disk, what the running game prints, how it looks.
3. Open Cloud is for tests that need the real engine and for uploads, so they can run in CI with no Studio at all.

## Rules that hold on every route

- One writer per script. A script Rojo or Script Sync manages is never edited through Studio MCP as well. The next sync overwrites one side.
- A skip is not a pass. When a check could not run, the agent says which one and why.
- A tool's success message is not proof. The agent reads the state back.
- A human playtest is the last word on gameplay. The agent says when one is still owed.

See also: [Project on disk](Project-on-Disk), [Studio MCP](Studio-MCP), [Open Cloud](Open-Cloud).
