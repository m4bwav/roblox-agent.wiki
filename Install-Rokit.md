**Rokit** installs the Roblox command-line tools a project uses and pins their versions. They are Rojo (syncs code on disk into Studio and builds place files), selene (lint), StyLua (format), luau-lsp (type check) and, if you want tests, Lune. The `roblox-agent-checks` skill runs them; without them its checks report `skip` or `fail`. You only need this for code kept on disk. Working in Studio alone needs none of it ([Choosing a route](Choosing-a-Route)).

## Do you already have it?

Open a terminal (Windows: press Start, type `PowerShell`, press Enter. macOS: press Cmd+Space, type `Terminal`, press Enter. Linux: Ctrl+Alt+T) and run:

```sh
rokit --version
```

If it prints `rokit` and a version, skip to [adding the tools](#add-the-tools-to-a-project).

## Windows

Verified on Windows 11 with Rokit 1.2.0.

1. Go to Rokit's official releases page, <https://github.com/rojo-rbx/rokit/releases>, and download the zip for Windows (`windows-x86_64`) from the newest release.
2. Unzip it. In a terminal, go to the folder with `rokit.exe` and run:

   ```sh
   .\rokit.exe self-install
   ```

   This copies Rokit to `~/.rokit/bin` and adds that folder to your user PATH.
3. Close the terminal and open a new one, then run `rokit --version`.

## macOS and Linux

Not tested on macOS or Linux; written from <https://github.com/rojo-rbx/rokit#installation>, read 2026-12-06. Download the zip for your system (`macos-aarch64`, `macos-x86_64`, `linux-x86_64`) from the releases page, unzip it, and run `./rokit self-install` in that folder; then open a new terminal. Rokit also offers a one-line install script; this wiki sticks to the release zip so you can see what you run.

## Add the tools to a project

In the project folder (one with a `*.project.json`, or make one with `rojo init`):

```sh
rokit init
rokit add rojo-rbx/rojo
rokit add JohnnyMorganz/StyLua
rokit add Kampfkarren/selene
rokit add JohnnyMorganz/luau-lsp
rokit add lune-org/lune
```

This writes `rokit.toml`, which pins each version so everyone on the project gets the same ones. `rokit add` asks you to trust each tool the first time; answer yes. Lune is optional. The verify run on 2026-12-22 used rojo 7.8.1, StyLua 2.7.0, selene 0.33.0, luau-lsp 1.71.0 and lune 0.11.2. More on [Project on disk](Project-on-Disk#the-toolchain-with-rokit).

## Check the install

From the clone of roblox-agent, point the check script at the project:

```sh
python skills/roblox-agent-checks/scripts/rbx_check.py path/to/project --fetch-defs
```

On a fresh `rojo init` project with the four tools added, on Windows 11 on 2026-12-06, every check passed (the JSON is long; this is each check's status):

```text
ok True
build pass
sourcemap pass
lint pass
format pass
types pass
lune skip   (no --lune script given)
```

`--fetch-defs` downloads the Roblox type definitions (about 0.9 MB) once; without them the types check is skipped.

## If something goes wrong

- `Failed to find tool 'selene' in any project manifest file`: the tool is installed but this folder's `rokit.toml` does not list it. Run `rokit add` for it in the project folder. Rokit's tools only work inside a folder whose manifest lists them.
- `'rokit' is not recognized`: open a new terminal after `self-install`.
- More in [Troubleshooting](Troubleshooting).
