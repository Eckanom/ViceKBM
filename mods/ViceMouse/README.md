# Vice Mouse

Native PC mouse for GTA VI on CNF Larp / LarpCity builds. A single DLL, no setup.

The keyboard stays exactly as your build has it (its `controls.ini` / **F10 → Controls**). Vice Mouse only adds the mouse.

> Want keyboard **and** mouse with a KEYBOARD page and keycap prompts? Use the full [Vice KBM](../../README.md) setup instead. Don't use both: with `ViceKBM.dll` in the same `mods` folder, Vice Mouse stays off.

## Download

Click a file to download it, or take it from this folder:

| File | What it is |
| --- | --- |
| [`ViceMouse.dll`](https://github.com/Eckanom/ViceKBM/raw/main/mods/ViceMouse/ViceMouse.dll) | The mod |
| [`ViceMouse.ini`](https://github.com/Eckanom/ViceKBM/raw/main/mods/ViceMouse/ViceMouse.ini) | Optional settings file |
| [`ViceMouse-2026.12.10.zip`](https://github.com/Eckanom/ViceKBM/raw/main/mods/ViceMouse/ViceMouse-2026.12.10.zip) | DLL + ini + this guide as `README.txt` |
| [`SHA256SUMS.txt`](SHA256SUMS.txt) | Checksums |

## What it does

| Mouse | In game |
| --- | --- |
| Move | Turns the camera directly (no stick feel, no acceleration). In a car it swings back behind the car 3 s after you turn it and looks back when you reverse, like the game does. Also works while the phone is up (calls, messages). |
| Left button | Fire (unarmed: punch). In a vehicle: vehicle weapon |
| Right button | Aim (melee: block; in a vehicle: lock on to a person) |
| Middle button | Look behind |
| Weapon wheel | Point at a sector; the mouse wheel changes the item in the slot |
| Radio | Point at a station; the mouse wheel steps next / previous |
| Map | The cursor follows the mouse, click = waypoint, drag = pan, wheel = zoom, hold middle button = turn the map camera |
| Menus | Point and click; tabs, sliders and lists scroll with the wheel |
| Phone | The mouse wheel scrolls |
| Lock puzzles | The mouse moves the pick, left button acts |
| Fishing | Hold the right button and circle the mouse to reel |

## Install

1. **Close the game.**
2. Open your **build folder** – the one that contains `bin`, `data` and `cache` (and `bin\larp.exe`).
3. Open the `mods` folder there. If there is none, create a folder named `mods`.
4. Copy `ViceMouse.dll` into it. Copy `ViceMouse.ini` too if you want to change settings.
5. Start the game as usual.

The result should look like this:

```
<build>\
├── bin\
├── cache\
├── data\
└── mods\
    ├── ViceMouse.dll
    └── ViceMouse.ini      (optional)
```

### Check that it works

Open `<build>\logs\play.log` and look for lines starting with `Vice Mouse:`. A working start shows, among others:

```
Vice Mouse: CNF Larp game image found
Vice Mouse: direct camera installed (raw mouse counts -> camera angles, not a stick)
```

## Settings

Edit `ViceMouse.ini` next to the DLL. Remove the `;` in front of a line to use it. The file is read once when the game starts.

| Setting | Default | What it does |
| --- | --- | --- |
| `LARP_SENS` | `0.0015` | Camera sensitivity (radians per mouse count). Higher = faster. |
| `AUTO_CENTER` | `1` | Car camera. `1` = the game's own (swings back behind the car, looks back when reversing). `0` = stays where you turned it. |
| `CAMERA_HOLD_MS` | `3000` | How long the car camera waits after a mouse turn before it swings back (ms). |
| `LARP_PICK` | `220` | Weapon wheel, radio and lock picks: mouse movement from the centre to the edge. Lower = shorter moves. |
| `CURSOR` | `1` | `0` = keep the standard arrow cursor in menus instead of the triangle. |
| `MOUSE` | `1` | `0` = Vice Mouse off (the DLL stays, does nothing). |

Every setting also works as an environment variable with `VICE_MOUSE_` in front, for example:

```bat
set VICE_MOUSE_LARP_SENS=0.002
```

## Update / remove

- **Update:** close the game and replace `ViceMouse.dll` with the new one. Your `ViceMouse.ini` stays.
- **Remove:** delete `mods\ViceMouse.dll` (and `ViceMouse.ini`).
- **Turn off without deleting:** set `MOUSE = 0` in `ViceMouse.ini`.

## Good to know

- **Game version:** made for the game image `b99f876b74d4a77f`. The mod checks the game code before every change; anything that does not match stays off.
- **The build's own mouse is not used** while Vice Mouse runs (its mouse camera, mouse buttons and map mouse). A controller still works.
- **Works together with** [Vice Exit](../ViceExit/README.md) in the same `mods` folder.
- **Stays off** when `ViceKBM.dll` or `MenuFocus.dll` is in the same `mods` folder.

## Troubleshooting

| Problem | Check |
| --- | --- |
| Nothing changes in game | Is the DLL in `<build>\mods\` (not in `bin`)? Does `play.log` have `Vice Mouse:` lines? |
| Log says `Vice Mouse: off - ViceKBM.dll is in the same mods folder` | Remove `ViceKBM.dll` or use Vice KBM alone – it already has the mouse. |
| Log says `Vice Mouse declined: no game image` | Different game version. The mod stays off so it can't break anything. |
| Camera too fast / slow | Change `LARP_SENS` in `ViceMouse.ini` and restart the game. |

## Checksum

See [`SHA256SUMS.txt`](SHA256SUMS.txt).
