How to install, list and remove mods by typing commands. The commands here work since vicerpf 0.4.0. Mods made for ragetools, LML or forge9 need 0.5.0. Use 0.9.9 or newer, because older ones have [a security problem](Check-your-download#mods-from-other-people).

## Open a command line

Open the vicerpf folder in File Explorer. Click the address bar, type `cmd` and press Enter.

In the examples the game is in `D:\Games\GTA6` and the launcher is larp. Put your own folders there. [Launchers](Launchers) has the mods folder for each launcher.

## Install a mod

Close the game first. Get the mod loader once, then install the mod:

```bat
vicerpf mod loader --yes --mods "%LOCALAPPDATA%\larp\mods"
vicerpf mod install "D:\Games\GTA6" "%USERPROFILE%\Downloads\some-mod.zip" --mods "%LOCALAPPDATA%\larp\mods"
```

`--yes` downloads the loader without asking. Leave it out and it asks first.

## See, remove and rebuild

```bat
vicerpf mod list --mods "%LOCALAPPDATA%\larp\mods"
vicerpf mod uninstall "D:\Games\GTA6" "Some mod" --mods "%LOCALAPPDATA%\larp\mods"
vicerpf mod redeploy "D:\Games\GTA6" --mods "%LOCALAPPDATA%\larp\mods"
```

The name for `uninstall` is the one `list` shows. Put it in quotes when it has a space.

## The commands

| Command | What it does |
|---|---|
| `vicerpf mod install` | Installs a mod from a zip or a folder. If you have an older version of it, the new one takes its place. |
| `vicerpf mod list` | Shows your mods in load order, and what more than one of them changes. With `--game` and your game folder it also says if the game was updated since. |
| `vicerpf mod uninstall` | Removes a mod and makes the archives it was in again, without it. |
| `vicerpf mod redeploy` | Makes all your mods again from the game as it is now. Use it after a game update. |

[The mod loader](The-mod-loader) and [Load order](Load-order) have the commands for those.

## Which mods folder it uses

1. The folder you give with `--mods`.
2. With `--layer larp`, `darner` or `vodka`, that launcher's folder. For VODKA you have to set `LARP_MODS_DIR` first, or use `--mods`.
3. With neither, VIctory's.

The commands don't know which launcher you picked in the window. If you don't play with VIctory, always give `--mods` or `--layer`.

## What happens when it fails

An install works completely or not at all. If a step fails, your mods folder is like it was before. If you close the window halfway, the next `mod` command cleans up first and says so.

Only one command at a time can change a mods folder. If another one is busy, wait until it's done and run yours again.

A mod for another game version is refused. `--force` installs it anyway, but the game may not start with it.


## The commands on this page

Each name opens the full list of its options.

| Command | Since | Usage |
|---|---|---|
| [`mod install`](Every-command#vicerpf-mod-install) | 0.3.0 | `vicerpf mod install [OPTIONS] <GAME> <SRC>` |
| [`mod uninstall`](Every-command#vicerpf-mod-uninstall) | 0.3.0 | `vicerpf mod uninstall [OPTIONS] <GAME> <NAME>` |
| [`mod list`](Every-command#vicerpf-mod-list) | 0.3.0 | `vicerpf mod list [OPTIONS]` |
| [`mod redeploy`](Every-command#vicerpf-mod-redeploy) | 0.3.0 | `vicerpf mod redeploy [OPTIONS] <GAME>` |
