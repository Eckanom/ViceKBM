# Vice Mercy

Optional gameplay mod for GTA VI on CNF Larp and VODKA builds: **the relationship and the criminal profile fall five times slower.** A single DLL with a small settings file, no setup.

## Download

Take **`ViceMercy-<version>.zip`** from the [latest release](https://github.com/Eckanom/ViceKBM/releases/latest) (this version: [`ViceMercy-2026.12.14.zip`](https://github.com/Eckanom/ViceKBM/releases/download/v2026.12.14/ViceMercy-2026.12.14.zip)). It contains `ViceMercy.dll`, `ViceMercy.ini` and `README.txt` / `README-ru.txt`. Checksums: `SHA256SUMS.txt` in the same release.

## What it does

- **Jason and Lucia's relationship** loses only 20 % of what the game would take.
- **The criminal profile** (Professional, Hardened, Violent, Psycho) loses only 20 % of what the game would take.
- **Gains are not changed**, and neither are changes made by the story. A bad profile is still possible, it only takes longer.

## Install

1. **Close the game.**
2. Open your **build folder** and the `mods` folder in it. If there is none, create a folder named `mods`.
3. Copy `ViceMercy.dll` **and** `ViceMercy.ini` from the zip into it.
4. Start the game as usual.

```
<build>\
└── mods\
    ├── ViceMercy.dll
    └── ViceMercy.ini
```

**Remove:** delete both files.

## Settings

Edit [`ViceMercy.ini`](ViceMercy.ini). The mod reads it again while the game runs, so you don't have to restart.

| Setting | Default | What it does |
| --- | --- | --- |
| `RelationshipLoss` | `20` | Percent of the relationship loss that is left, `0`–`100`. |
| `ProfileLoss` | `20` | Percent of the criminal profile loss that is left, `0`–`100`. |

`100` = as in the game, `20` = five times slower, `0` = never falls.

## Good to know

- **Works with** [Vice KBM](../../README.md), [Vice Mouse](../ViceMouse/README.md) and [Vice Exit](../ViceExit/README.md).
- **Game version:** made for the game image `b99f876b74d4a77f`. On another version the mod stays off.
- **Log:** lines starting with `Vice Mercy:` (`logs\play.log` on CNF Larp, the launcher log on VODKA).
