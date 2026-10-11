`rbx_check.py` (in `skills/roblox-agent-checks/scripts/`) runs every check a Rojo-style Roblox project can run without Studio, and prints one JSON object. The `roblox-agent-checks` skill runs it before it says a Luau change is done.

## The checks, in order

| Check | Tool | Catches |
|---|---|---|
| `build` | `rojo build` | a broken project file, a bad `$path`, invalid property values |
| `sourcemap` | `rojo sourcemap` | the same; gives luau-lsp the DataModel paths |
| `lint` | `selene` | unused variables, more than one statement per line, deprecated globals |
| `format` | `stylua --check` | style drift, printed as a diff |
| `types` | `luau-lsp analyze --platform=roblox` with the Roblox type definitions and the sourcemap | type errors and unknown requires |
| `lune` | `lune run <script>` | failures in a pure-Luau test script you name |

Each check reports `pass`, `fail` or `skip`. A skip comes with a `reason`: tool not found, no source paths, no type definitions, or no Lune script given. The script finds tools on PATH or in `~/.rokit/bin`, and runs them from the project folder, because Rokit's shims resolve only where a manifest lists them. Build output and the sourcemap go to a temporary folder (`<tmp>` below) that it deletes afterwards, so the check writes nothing into the project.

## Options

```console
$ python rbx_check.py --help
Run the no-Studio checks on a Rojo-style Roblox project and print one JSON object.

Usage (from anywhere; stdlib only, Python 3.9+):
    python rbx_check.py [project_dir] [--fetch-defs] [--defs PATH] [--lune SCRIPT] [--only a,b] [--skip a,b]

Checks, in order: build (rojo build), sourcemap (rojo sourcemap), lint (selene), format (stylua --check),
types (luau-lsp analyze with the Roblox type definitions), lune (an optional Lune test script).
Each is "pass", "fail" or "skip" (tool missing, nothing to check, or no type definitions) with its exit
code, duration and the last lines of its output. Exit 0 when nothing failed, 1 when a check failed,
2 for a usage error. It never raises: a crash is reported inside the JSON.

Tools run from the project folder, because Rokit's shims only resolve inside a folder whose rokit.toml
(or aftman.toml / foreman.toml) lists the tool. Build output and the sourcemap go to a temporary folder,
so the check writes nothing into the project. --fetch-defs downloads luau-lsp's globalTypes.d.luau
(about 0.9 MB) once into the user cache; without it the types check is skipped with the reason.
$ echo $?
0
```

`--only` and `--skip` take a comma-separated list of the six names. Any other name is a usage error:

```console
$ python rbx_check.py place --only nonsense
{"ok": false, "error": "unknown check nonsense (known: build, sourcemap, lint, format, types, lune)"}
$ echo $?
2
```

## A passing project

The fixture place from the repository (`tests/fixtures/place`, a Rojo place with one strict module and a Lune spec), on Windows. The first run downloads the definitions into the user cache (`<cache>`: `%LOCALAPPDATA%\roblox-agent` on Windows, `~/.cache/roblox-agent` elsewhere):

```console
$ python rbx_check.py place --fetch-defs --lune tests/greeting.spec.luau
{
  "ok": true,
  "project": "place",
  "checks": {
    "build": {
      "status": "pass",
      "exit": 0,
      "seconds": <s>,
      "command": "~\.rokit\bin\rojo.EXE build default.project.json -o <tmp>\check.rbxl",
      "output_tail": [
        "Building project 'fixture-place'",
        "Built project to check.rbxl"
      ],
      "output_lines": 2
    },
    "sourcemap": {
      "status": "pass",
      "exit": 0,
      "seconds": <s>,
      "command": "~\.rokit\bin\rojo.EXE sourcemap default.project.json -o <tmp>\sourcemap.json",
      "output_tail": [
        "Created sourcemap at <tmp>\sourcemap.json"
      ],
      "output_lines": 1
    },
    "lint": {
      "status": "pass",
      "exit": 0,
      "seconds": <s>,
      "command": "~\.rokit\bin\selene.EXE src/shared src/server src/client",
      "output_tail": [
        "Results:",
        "0 errors",
        "0 warnings",
        "0 parse errors"
      ],
      "output_lines": 4
    },
    "format": {
      "status": "pass",
      "exit": 0,
      "seconds": <s>,
      "command": "~\.rokit\bin\stylua.EXE --check src/shared src/server src/client",
      "output_tail": [],
      "output_lines": 0
    },
    "types": {
      "status": "pass",
      "exit": 0,
      "seconds": <s>,
      "command": "~\.rokit\bin\luau-lsp.EXE analyze --platform=roblox --defs=<cache>\globalTypes.d.luau --ignore=**/_Index/** --sourcemap=<tmp>\sourcemap.json src/shared src/server src/client",
      "output_tail": [
        "[INFO] Loading definitions file: @roblox - <cache>\globalTypes.d.luau",
        "[WARN] client does not allow didChangeWatchedFiles registration - automatic updating on sourcemap changes disabled"
      ],
      "output_lines": 2
    },
    "lune": {
      "status": "pass",
      "exit": 0,
      "seconds": <s>,
      "command": "~\.rokit\bin\lune.EXE run tests/greeting.spec.luau",
      "output_tail": [
        "greeting.spec: 2 passed"
      ],
      "output_lines": 1
    }
  },
  "project_file": "default.project.json",
  "sources": [
    "src/shared",
    "src/server",
    "src/client"
  ],
  "toolchain_file": "rokit.toml",
  "packages": null,
  "tools": {
    "rojo": true,
    "selene": true,
    "stylua": true,
    "luau-lsp": true,
    "lune": true
  },
  "summary": {
    "pass": 6,
    "fail": 0,
    "skip": 0
  }
}
$ echo $?
0
```

Each check's `command` is the exact command it ran, with the tool's full path. `output_tail` holds the last 25 non-empty lines of the tool's output, and `output_lines` how many there were in all. `seconds` is masked here because it changes from run to run.

## A failing project

The same place with one bad file added (`src/shared/Bad.luau`: an unused variable, two statements on one line, and a string assigned to a `number`). Build and sourcemap still pass; lint, format and types fail, and the exit code is 1. Here is the types check alone:

```console
$ python rbx_check.py broken --only types
{
  "ok": false,
  "project": "broken",
  "checks": {
    "types": {
      "status": "fail",
      "exit": 1,
      "seconds": <s>,
      "command": "~\.rokit\bin\luau-lsp.EXE analyze --platform=roblox --defs=<cache>\globalTypes.d.luau --ignore=**/_Index/** --sourcemap=<tmp>\sourcemap.json src/shared src/server src/client",
      "output_tail": [
        "[INFO] Loading definitions file: @roblox - <cache>\globalTypes.d.luau",
        "[WARN] client does not allow didChangeWatchedFiles registration - automatic updating on sourcemap changes disabled",
        "<demo>\broken\src\shared\Bad.luau [game/ReplicatedStorage/Shared/Bad](3,1): TypeError: Expected this to be 'number', but got 'string'",
        "src/shared/Bad.luau(2,7): LocalUnused: Variable 'unused' is never used; prefix with '_' to silence"
      ],
      "output_lines": 4
    }
  },
  "project_file": "default.project.json",
  "sources": [
    "src/shared",
    "src/server",
    "src/client"
  ],
  "toolchain_file": "rokit.toml",
  "packages": null,
  "tools": {
    "rojo": true,
    "selene": true,
    "stylua": true,
    "luau-lsp": true,
    "lune": true
  },
  "summary": {
    "pass": 0,
    "fail": 1,
    "skip": 0
  }
}
$ echo $?
1
```

The type error names the file twice: once as a full path, and once as its DataModel path (`game/ReplicatedStorage/Shared/Bad`), which comes from the sourcemap.

## Skips and usage errors

A `--defs` path that does not exist skips the types check rather than failing the run:

```console
$ python rbx_check.py place --only types --defs missing.d.luau
{
  "ok": true,
  "project": "place",
  "checks": {
    "types": {
      "status": "skip",
      "reason": "--defs file not found: missing.d.luau"
    }
  },
  "project_file": "default.project.json",
  "sources": [
    "src/shared",
    "src/server",
    "src/client"
  ],
  "toolchain_file": "rokit.toml",
  "packages": null,
  "tools": {
    "rojo": true,
    "selene": true,
    "stylua": true,
    "luau-lsp": true,
    "lune": true
  },
  "summary": {
    "pass": 0,
    "fail": 0,
    "skip": 1
  }
}
$ echo $?
0
```

Watch for this: in 0.1.1 the run still reports `ok: true` and exits 0. Read `summary.skip`, not only `ok`.

A folder with no `*.project.json` is not a Rojo project:

```console
$ python rbx_check.py empty
{
  "ok": false,
  "project": "empty",
  "checks": {},
  "error": "no *.project.json in <demo>\empty; not a Rojo-style project"
}
$ echo $?
2
```

## Exit codes

| Code | Meaning |
|---|---|
| 0 | no check failed (some may have been skipped) |
| 1 | at least one check failed |
| 2 | usage error, or not a Rojo-style project |

## The verification ladder

The skill climbs only as far as a change needs, and says which rung it reached:

1. Static checks: `rbx_check.py`, for any Luau change.
2. Pure-Luau unit tests with Lune, for modules that take plain values.
3. Place-file assertions: a Lune script opens the built place with `@lune/roblox` and checks the tree, without Studio.
4. Engine tests on Roblox servers through Open Cloud ([Open Cloud](Open-Cloud)).
5. A playtest in Studio over MCP ([Studio MCP](Studio-MCP)), and a human playtest for feel.

## CI for a Roblox repository

`skills/roblox-agent-checks/references/roblox-ci.yml` is a GitHub Actions workflow that does the same steps as `rbx_check.py`:

1. `CompeyDev/setup-rokit` installs the tools pinned in `rokit.toml`.
2. It runs `wally install` when `wally.toml` exists.
3. It downloads `globalTypes.d.luau`.
4. It runs `rojo sourcemap`, `selene`, `stylua --check`, `luau-lsp analyze` and `rojo build`.

Real repositories that check Roblox code in CI use the same order. Not tested: that workflow in a game repository. roblox-agent's own CI runs the equivalent steps through `rbx_check.py` on the fixture.
