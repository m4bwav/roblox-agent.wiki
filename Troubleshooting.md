Errors a missing or wrong prerequisite gives, and their fixes. Questions about the skills themselves are in the [FAQ](FAQ).

## Python

- **`'python' is not recognized as the name of a cmdlet`** (Windows) or **`python: command not found`** (macOS, Linux). Python is missing or not on the PATH. See [Install Python](Install-Python). On macOS and Linux, try `python3`.
- **Typing `python` opens the Microsoft Store.** A Windows shortcut stands in for Python. Install it from python.org ([Install Python](Install-Python#windows)).

## The checks

- **`no *.project.json in <folder>; not a Rojo-style project`.** `rbx_check.py` needs a Rojo project. Point it at the folder with `default.project.json`, or make one with `rojo init` ([Project on disk](Project-on-Disk)).
- **lint, format or types fail with `Failed to find tool '<name>' in any project manifest file`.** The project's `rokit.toml` does not list that tool. Run `rokit add` for it in the project folder ([Install Rokit](Install-Rokit#add-the-tools-to-a-project)).
- **A check says `skip`.** The tool is not installed at all, there was nothing to check, or (for types) the definitions were not downloaded. Run once with `--fetch-defs`.
- **`'rokit' is not recognized`.** Open a new terminal after `rokit self-install` ([Install Rokit](Install-Rokit)).

## Studio

- **The agent cannot see Studio.** Studio is closed, or its MCP server setting is off (updates have turned it off). See [Studio MCP](Studio-MCP).
- **On Linux.** There is no Studio for Linux; the checks and Open Cloud still work.

## Open Cloud

- **`set ROBLOX_API_KEY to an Open Cloud API key (never pass it on the command line)`.** Create a key and put it in that environment variable, as on [Open Cloud](Open-Cloud).
- **`Invalid API key.`** The key is wrong, expired, or lacks the permission for that experience. Make a new one in the Creator Dashboard.
