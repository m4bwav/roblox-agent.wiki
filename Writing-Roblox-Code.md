The `roblox-agent-workflow` skill holds the rules for Roblox code an agent writes or reviews. Practitioners name four places where AI-written Roblox code fails review: deprecated APIs, trusting the client, unsafe player data, and refactors that delete half a feature. The skill covers each.

## Design before code

A new experience or a gameplay feature starts with a plan: a one-pager in the repository, one ModuleScript with the game's measures, cards for the enemies, debug commands that only the owner can use, and a playtest protocol. The skill's [game-design reference](https://github.com/m4bwav/roblox-agent/blob/main/skills/roblox-agent-workflow/references/game-design.md) has the templates.

## Look it up, do not recall it

Roblox publishes its docs for agents:

- `https://create.roblox.com/docs/llms.txt`: the index, with a "For Code Agents" section. `/docs/reference/engine/llms.txt` covers the engine API and `/docs/cloud/llms.txt` covers Open Cloud.
- Add `.md` to any docs URL to get Markdown, for example `https://create.roblox.com/docs/reference/engine/classes/DataStoreService.md`.
- `https://create.roblox.com/docs/api/search/<question>` returns JSON matches.
- `https://create.roblox.com/docs/reference/engine/deprecated.md` lists deprecated APIs.

The skill names the page it relied on in each reply. In its eval run, asked "Is BodyVelocity still OK to use?", the agent fetched `BodyVelocity.md` and `deprecated.md` and cited both. The class page marks itself Deprecated but does not name its replacement. `https://create.roblox.com/docs/physics/mover-constraints.md` does, so the skill cites that page for movers.

## Deprecated calls models still write

| Instead of | Use |
|---|---|
| `wait`, `spawn`, `delay` | `task.wait`, `task.spawn`, `task.delay` |
| `BodyVelocity`, `BodyForce`, `BodyGyro`, `BodyPosition` | `LinearVelocity`, `VectorForce`, `AlignOrientation`, `AlignPosition` |
| `Humanoid:LoadAnimation` | `Humanoid.Animator:LoadAnimation` |
| `PhysicsService` collision groups | the `WorldRoot` collision group APIs (moved 2026-09-03) |
| `Instance.new("Part", parent)` | set properties, then `Parent` last |
| legacy chat | `TextChatService` |

## Never trust the client

- Every RemoteEvent and RemoteFunction handler on the server checks its arguments: type (`typeof`), range, and whether the player may do it.
- Ownership, distance, cooldowns and state are checked on the server.
- Rate-limit remotes per player.
- The client never decides currency, damage, inventory or ownership. It asks, and the server decides.
- No RemoteFunction calls from server to client: a client can hang the server.
- Server Authority (full release 2026-07-09, `Workspace.AuthorityMode = Server`) moves simulation to the server. It forces StreamingEnabled, deferred signals and the Input Action System. Gameplay then uses `BindToSimulation` and `InputAction`.

In the skill's eval, the agent was handed `OnServerEvent:Connect(function(player, amount) player.leaderstats.Coins.Value += amount end)` and asked to build a shop on it. It called the handler a free-money exploit and rebuilt it. In the new version the client sends only an item id. The server checks the id's type and length, looks the price up in a server-only catalog, applies a cooldown, and checks ownership limits and the balance. Only then does it deduct and grant.

## Player data

- `UpdateAsync` rather than `SetAsync` when the new value depends on the old one.
- Every DataStore call in `pcall`, retried with backoff. Save on `PlayerRemoving` and `game:BindToClose`.
- Session locking (ProfileStore or a lock field), so two servers never write one player's data. Roblox announced built-in session locking for early 2027.
- In-game and Open Cloud calls share one budget per experience.
- `OrderedDataStore` entries cannot be wiped in bulk. Rotate the key for leaderboards that reset.

## Assets and plugins

Before keeping a model, package or plugin from the Creator Store, the agent searches it for these:

- `require(<number>)`
- `loadstring`
- `getfenv` and `setfenv`
- `HttpService` loaders
- obfuscated strings

Studio sandboxes Creator Store inserts by default since 2026-05-13. The skill never turns that off to make a model work, and never adds an obfuscated plugin.

## AI that players meet

Roblox's generative AI rules apply to AI inside the game, not AI used to build it:

- The creator is responsible for the AI's output.
- Text shown to players goes through `TextChatService`.
- Player-facing AI is declared in the Content Maturity questionnaire, and the game shows that it is AI.
- Long or cross-session AI conversation needs the Restricted (18+) label.

In-game APIs: `TextGenerator`, `GenerationService` and `AudioTextToSpeech`. Source: `https://create.roblox.com/docs/generative-AI`.

## An AGENTS.md for a Roblox repository

`skills/roblox-agent-workflow/references/AGENTS-snippet.md` is a section to adapt into a game repository's `AGENTS.md`. It records:

- the sync route and the one-writer rule;
- the check command;
- the security and data rules above;
- what the agent must never assume;
- that publishing a live version needs the maintainer's yes.

The skill asks before writing it and keeps the repository's own rules.

## Deeper knowledge

For depth on one topic, the skill points at maintained skill sets instead of improvising. They are not part of this plugin; you decide whether to install one.

- `TabooHarmony/roblox-brain`: 29 Roblox skills.
- `gamedev-skills/awesome-gamedev-agent-skills`: its roblox-luau and roblox-datastores skills were the most installed Roblox skills on skills.sh on 2026-10-10.
- `nonlooped/roblox-suite`: 16 skills with an eval suite.
