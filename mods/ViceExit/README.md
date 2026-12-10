# Vice Exit

**EXIT GAME** for GTA VI on CNF Larp / LarpCity builds. A single DLL, no setup.

The Xbox build hides the Exit row in the pause menu, and quitting reloads your last save. Vice Exit brings the Exit row back so you can close the game from the menu.

> The full [Vice KBM](../../README.md) setup already includes this. With `ViceKBM.dll` in the same `mods` folder, Vice Exit stays off.

## Download

Click a file to download it, or take it from this folder:

| File | What it is |
| --- | --- |
| [`ViceExit.dll`](https://github.com/Eckanom/ViceKBM/raw/main/mods/ViceExit/ViceExit.dll) | The mod |
| [`ViceExit-2026.12.10.zip`](https://github.com/Eckanom/ViceKBM/raw/main/mods/ViceExit/ViceExit-2026.12.10.zip) | DLL + this guide as `README.txt` |
| [`SHA256SUMS.txt`](SHA256SUMS.txt) | Checksums |

## What it does

- **Pause menu → Game** gets its **Exit** row back.
- Choose **Exit** and answer **Yes**: the game closes (instead of reloading the last save).
- **No**: you stay in the menu.
- **New Game, Load and Save are not touched.**
- Works with a controller, the keyboard or the mouse. Nothing else changes.

## Install

1. **Close the game.**
2. Open your **build folder** – the one that contains `bin`, `data` and `cache` (and `bin\larp.exe`).
3. Open the `mods` folder there. If there is none, create a folder named `mods`.
4. Copy `ViceExit.dll` into it.
5. Start the game as usual.

```
<build>\
├── bin\
├── cache\
├── data\
└── mods\
    └── ViceExit.dll
```

### Check that it works

- In game: **Pause → Game** now has an **Exit** row.
- In `<build>\logs\play.log` there are lines starting with `Vice Exit:`, for example:

```
Vice Exit: CNF Larp game image found
Vice Exit: native screen hook installed (Exit row)
```

## Update / remove

- **Update:** close the game and replace `ViceExit.dll` with the new one.
- **Remove:** delete `mods\ViceExit.dll`.
- **Turn off without deleting:** set the environment variable `VICE_EXIT_MOUSE=0` before starting the game:

```bat
set VICE_EXIT_MOUSE=0
```

## Good to know

- **Works together with** [Vice Mouse](../ViceMouse/README.md) in the same `mods` folder.
- **Stays off** when `ViceKBM.dll` is in the same `mods` folder (Vice KBM has Exit already).
- **Stays off** when `MenuFocus.dll` is in the same `mods` folder. Set `VICE_EXIT_MOUSE=1` to force it on.
- **Game version:** made for the game image `b99f876b74d4a77f`. Anything that does not match stays off.

## Troubleshooting

| Problem | Check |
| --- | --- |
| No Exit row | Is the DLL in `<build>\mods\` (not in `bin`)? Does `play.log` have `Vice Exit:` lines? |
| Log says `Vice Exit: off - ViceKBM.dll is in the same mods folder` | Nothing to do – Vice KBM already has Exit. Remove one of them. |
| Log says `Vice Exit declined: no game image` | Different game version. The mod stays off so it can't break anything. |

## Checksum

See [`SHA256SUMS.txt`](SHA256SUMS.txt).
