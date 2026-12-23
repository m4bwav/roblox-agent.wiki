## Layout

- `skills/<name>/SKILL.md`: the working document of each skill (under 200 lines; description at most 1,024 characters).
- Beside it, the evergreen companions:
  - `RESEARCH.md`: dated findings with sources and a four-track search plan.
  - `CHANGELOG.md`: every change with its reason.
  - `LEARNINGS.md`.
  - `TESTS.md` and `evals/evals.json`: the cases and their runs.
  - `MAINTENANCE.md`.
  - `evergreen.json`: tier, interval, due date and history.
- `skills/roblox-agent-checks/scripts/rbx_check.py` and `skills/roblox-agent-cloud/scripts/rbx_cloud.py`: stdlib Python 3.9+, one JSON object out.
- `tests/`: `check_skills.py` (structure and public-safety guards), `test_scripts.py` (the scripts), and `fixtures/place` (a Rojo place).
- `scripts/budget.py`: the size budget.
- `ai-docs/`: session knowledge, the handoff and the log.

## Running the checks

From the repository root:

<!-- outputs: skip (commands, not output) -->
```text
python tests/check_skills.py
python tests/test_scripts.py
python scripts/budget.py
```

- `check_skills.py` checks frontmatter, the description limit, companions, manifests, relative links, and that no file holds a home-folder path or an AI attribution line.
- `test_scripts.py` runs 10 tests. Six use a fake Open Cloud server on 127.0.0.1. One runs the real toolchain on the fixture place and on a broken copy; it skips when rojo is not installed.
- `budget.py` reports green, yellow or red for the descriptions loaded in every session, the largest SKILL.md, references and scripts, and the installed and tracked sizes. Red fails CI.

## CI

`.github/workflows/tests.yml` runs `check_skills.py` and `test_scripts.py` on Linux, macOS and Windows with Python 3.9 and 3.14. A toolchain job installs rojo, selene, StyLua, luau-lsp and lune with `CompeyDev/setup-rokit` from the fixture's `rokit.toml` on Linux and Windows. In that job the toolchain test runs instead of skipping. A budget job runs `budget.py`. Dependabot keeps the actions current.

## Releases

Bump `.claude-plugin/plugin.json` and push a tag `vX.Y.Z`. `.github/workflows/release.yml` then:

1. checks the tag against the manifest;
2. runs the structure check and the budget;
3. zips `skills/` with README, LICENSE and SECURITY.md;
4. publishes a GitHub release.

## Evergreen upkeep

Each skill follows the evergreen protocol in pointer mode (`"protocol": "plugin"`): with the evergreen plugin installed it refreshes on schedule through `evergreen-refresh`, and `MAINTENANCE.md` carries the condensed rules otherwise. The studio and cloud skills are tier `fast` (first refresh due 2026-10-24). The project, checks and workflow skills are `moderate` (due 2026-11-09). A change to a SKILL.md gets a CHANGELOG entry citing its reason. A change to what a skill triggers on or does reruns its evals.

## Rules

`AGENTS.md` holds the rules for anyone, or any agent, working in the repository:

- research beats recall for any command, version or endpoint;
- the skills install nothing on their own;
- nothing private goes into the public repository;
- no AI attribution anywhere.

## How this wiki was checked

The repository's `ai-docs/notes/2026-10-10-wiki-run/` folder holds:

- `2026-10-10-wiki-verify.py`: runs every command on these pages against a checkout of tag v0.1.14.
- `2026-10-10-wiki-verify.out.txt`: its saved output, with run-specific values masked.
- `2026-10-10-github-wiki.md`: how to update the wiki at the next release.
