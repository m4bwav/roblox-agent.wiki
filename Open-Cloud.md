`rbx_cloud.py` (in `skills/roblox-agent-cloud/scripts/`) runs Luau on a Roblox server through Open Cloud's Luau Execution API, and uploads a place file as a new version. It prints one JSON object. The API key comes only from an environment variable, and the script never prints it.

Every output on this page came from a fake Open Cloud server on 127.0.0.1, or from `--dry-run`. The script also ran against the real service on 2026-10-11: a Luau task, a failing task, two Jest tests and two Saved uploads to a test place.

## The key

Create the key in the Creator Dashboard (Open Cloud, API Keys), limited to one experience:

- Luau Execution needs `universe.place.luau-execution-session`, write and read.
- Uploading place versions needs `universe-places`, write.

Put it in `ROBLOX_API_KEY`, or in another variable you name with `--key-env`. On Windows, `setx ROBLOX_API_KEY "<key>"` and then a new terminal. In CI, use a repository secret. A key that nobody used or edited for 60 days expires by itself. Without a key:

```console
$ python rbx_cloud.py run --universe 1234567 --place 7654321 --script task.luau
{
  "ok": false,
  "error": "set ROBLOX_API_KEY to an Open Cloud API key (never pass it on the command line)"
}
$ echo $?
2
```

Keep a separate test place in the experience, so tests never run against the live place.

## Running Luau on a Roblox server

```console
$ python rbx_cloud.py run --help
usage: rbx_cloud.py run [-h] --universe UNIVERSE --place PLACE
                        [--key-env KEY_ENV] [--dry-run] [--version VERSION]
                        --script SCRIPT [--timeout TIMEOUT] [--no-wait]

run a Luau script on a Roblox server (Luau Execution) and print its results
and logs

options:
  -h, --help           show this help message and exit
  --universe UNIVERSE  the experience's universe id (a number)
  --place PLACE        the place id (a number)
  --key-env KEY_ENV    environment variable that holds the Open Cloud API key
                       (default ROBLOX_API_KEY)
  --dry-run            print the request without sending it; no key needed
  --version VERSION    run against this place version (default: the latest)
  --script SCRIPT      the Luau file to run
  --timeout TIMEOUT    task timeout in seconds (default 300, the maximum)
  --no-wait            return as soon as the task is created, with its path to
                       poll
$ echo $?
0
```

`--dry-run` prints the request without sending it, and needs no key:

```console
$ python rbx_cloud.py run --universe 1234567 --place 7654321 --script task.luau --dry-run
{
  "ok": true,
  "dry_run": true,
  "method": "POST",
  "url": "https://apis.roblox.com/cloud/v2/universes/1234567/places/7654321/luau-execution-session-tasks",
  "body": {
    "script": "<217 characters from task.luau>",
    "timeout": "300s"
  }
}
$ echo $?
0
```

With `--version` the task runs against that place version; `--timeout` is in seconds (default 300):

```console
$ python rbx_cloud.py run --universe 1234567 --place 7654321 --version 12 --script task.luau --timeout 120 --dry-run
{
  "ok": true,
  "dry_run": true,
  "method": "POST",
  "url": "https://apis.roblox.com/cloud/v2/universes/1234567/places/7654321/versions/12/luau-execution-session-tasks",
  "body": {
    "script": "<217 characters from task.luau>",
    "timeout": "120s"
  }
}
$ echo $?
0
```

The task in these examples, `task.luau`:

```lua
-- A Luau Execution task: return values come back as results, prints as logs.
local Players = game:GetService("Players")
print("players online:", #Players:GetPlayers())
return #Players:GetPlayers(), game.PlaceVersion
```

A real run creates the task, polls it every 3 seconds until it is `COMPLETE`, `FAILED` or `CANCELLED`, then reads its logs (the last 200 lines). Against the fake server:

```console
$ python rbx_cloud.py run --universe 1234567 --place 7654321 --version 12 --script task.luau
{
  "ok": true,
  "path": "universes/1234567/places/7654321/versions/12/luau-execution-sessions/s1/tasks/t1",
  "state": "COMPLETE",
  "results": [
    0,
    12
  ],
  "error": null,
  "logs": [
    "players online: 0"
  ]
}
$ echo $?
0
```

`results` holds the script's return values, and `logs` what it printed. `--no-wait` returns as soon as the task is created, with the `path` to poll.

A key Roblox refuses comes back as JSON with the HTTP status and Roblox's message, and exit code 1:

```console
$ python rbx_cloud.py run --universe 1234567 --place 7654321 --script task.luau
{
  "ok": false,
  "stage": "create",
  "http": 401,
  "response": {
    "code": "UNAUTHENTICATED",
    "message": "Invalid API key."
  }
}
$ echo $?
1
```

Universe and place ids must be numbers:

```console
$ python rbx_cloud.py run --universe my-game --place 7654321 --script task.luau
{
  "ok": false,
  "error": "--universe and --place must be numeric ids"
}
$ echo $?
2
```

Limits from Roblox's docs on 2026-12-18:

- A task runs at most 5 minutes, and at most 10 run at once per place.
- A key owner can create 5 tasks a minute.
- Scripts and results can be up to 4 MB each; logs keep 450 KB.
- Task data is kept for 24 hours.

There is also a limit per hour that the docs leave out. It varies: 40 new tasks in 10 minutes went through on 2026-10-11, and one user got about 6 an hour on 2026-12-16 ([DevForum 4890044](https://devforum.roblox.com/t/4890044)). It counts per account, so another key or place does not help. The answer says in `retry_after` how many seconds to wait:

```console
$ python rbx_cloud.py run --universe 1234567 --place 7654321 --script task.luau
{
  "ok": false,
  "stage": "create",
  "http": 429,
  "response": {
    "code": "RESOURCE_EXHAUSTED",
    "retry_after": 1840
  }
}
$ echo $?
1
```

Put all checks of one run into one task.

A task's changes to the place are lost unless the script calls `SavePlaceAsync`.

## Uploading a place version

```console
$ python rbx_cloud.py publish --help
usage: rbx_cloud.py publish [-h] --universe UNIVERSE --place PLACE
                            [--key-env KEY_ENV] [--dry-run] --file FILE
                            [--type {Saved,Published}] [--yes]

upload a .rbxl or .rbxlx file as a new place version

options:
  -h, --help            show this help message and exit
  --universe UNIVERSE   the experience's universe id (a number)
  --place PLACE         the place id (a number)
  --key-env KEY_ENV     environment variable that holds the Open Cloud API key
                        (default ROBLOX_API_KEY)
  --dry-run             print the request without sending it; no key needed
  --file FILE           the place file to upload
  --type {Saved,Published}
                        Saved (default) stores a version; Published makes it
                        live for players
  --yes                 confirm a Published upload; the user must have agreed
$ echo $?
0
```

`Saved`, the default, stores a version that players do not see:

```console
$ python rbx_cloud.py publish --universe 1234567 --place 7654321 --file game.rbxl --dry-run
{
  "ok": true,
  "dry_run": true,
  "method": "POST",
  "url": "https://apis.roblox.com/universes/v1/1234567/places/7654321/versions?versionType=Saved",
  "content_type": "application/octet-stream",
  "bytes": 72
}
$ echo $?
0
```

```console
$ python rbx_cloud.py publish --universe 1234567 --place 7654321 --file game.rbxl
{
  "ok": true,
  "http": 200,
  "versionType": "Saved",
  "versionNumber": 13,
  "response": null
}
$ echo $?
0
```

`Published` makes the version live for players, so the script refuses it without `--yes`:

```console
$ python rbx_cloud.py publish --universe 1234567 --place 7654321 --file game.rbxl --type Published
{
  "ok": false,
  "error": "Published makes this version live for players; rerun with --yes once the user agreed"
}
$ echo $?
2
```

The skill passes `--yes` only after you say so in the conversation. Roblox's docs label this endpoint beta. Their own guide has used the Assets API since November 2026; the script still sends the older request, which the reference keeps. It does not update EditableImage, EditableMesh, PartOperation, SurfaceAppearance or BaseWrap instances; publish those from Studio.

## Engine tests in CI with Jest Roblox

1. Build a test place that holds the tests and Jest Roblox (`roblox/jest` from Wally).
2. Upload it to the test place as a Saved version and note the `versionNumber`.
3. Run `skills/roblox-agent-cloud/references/run-jest.luau` against that version with `rbx_cloud.py run --version <n>`. It returns the passed, failed and total counts, and fails the task when a test fails or none were found.

On 2026-10-11 `run-jest.luau` passed 2 of 2 tests in a live test place, after `LoadStringEnabled` was switched on there. It is adapted from Jest Roblox's README. For large suites, `christopher-buss/jest-roblox-cli` and Roblox's `rocale-cli` do the same over Open Cloud with fuller reporting.

## The rest of Open Cloud

Open Cloud has more than 1,200 operations, and more than half are marked experimental. How to find one, how to upload through the Assets API, and how to keep a test server running between scripts (the Game Server API, beta since 2026-12-17) are in the skill's [Open Cloud reference](https://github.com/m4bwav/roblox-agent/blob/main/skills/roblox-agent-cloud/references/other-open-cloud.md).

## Exit codes

| Code | Meaning |
|---|---|
| 0 | the task completed, the upload succeeded, or a dry run printed |
| 1 | the task failed or was cancelled, or the API refused the request |
| 2 | usage error: no key, non-numeric ids, a missing file, or `Published` without `--yes` |

## Also worth knowing

- Cookie-authenticated and unauthenticated Roblox web APIs get much lower rate limits after 2026-10-19. Open Cloud's limits do not change.
- In-game and Open Cloud data store calls share one budget per experience since 2026-07-29. A bulk Open Cloud job can starve live servers.
- `ROBLOX_API_BASE` changes the API address, which the tests and this page's examples use to reach the fake server.
