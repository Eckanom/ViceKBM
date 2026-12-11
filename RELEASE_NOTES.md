# Vice KBM 2026.12.11

Keyboard & mouse for GTA VI on CNF Larp builds.

## Download

- **ViceKBM-Setup.exe**: the setup. It's a single file with everything included.
- **ViceKBM-2026.12.11.zip**: the setup plus `README.txt` and `README-<language>.txt` in 13 languages.

## Highlights

- **Full keyboard & mouse play.** Direct mouse camera, plus the mouse in menus, on the map, in the weapon and radio wheels, in lock puzzles and when fishing.
- **Keyboard prompts.** On-screen prompts show keycaps instead of controller buttons.
- **KEYBOARD tab in the game's Settings.** Every function is listed with its key and a second key, and you can change them right there.
- **Vice KBM takes over on every CNF Larp build.** The build's own keyboard & mouse, its `controls.ini` and other control mods are turned off. UNINSTALL turns them back on. A controller still works.
- **Setup in the game's 13 languages:** English, Russian, German, French, Italian, Spanish, Portuguese, Polish, Turkish, Japanese, Korean, and Simplified and Traditional Chinese. A HELP window describes the features, installation, default controls and settings.

## New in this version

- **Car camera:**
  - it now stays where you turn it with the mouse; the setup turns the build's auto-centering off;
  - `VICE_KBM_AUTO_CENTER=1` brings back the game's behaviour (the camera swings back behind the car, `VICE_KBM_CAMERA_HOLD_MS` sets the wait).
- **Button prompts:** the keycaps take the place of the Xbox button pictures, so the setup's launch lines set the build to Xbox prompts. On a build without them, set its button prompts to Xbox (**F10**); PlayStation or auto may draw over the keys.
- **Setup:**
  - if something goes wrong, the setup says so and keeps running;
  - the details go to `%LOCALAPPDATA%\ViceKBM\setup-error.log`. Please send that file with a bug report;
  - it tells you when the chosen build folder has no emulator `.exe`.

## Earlier versions

<details>
<summary>2026.12.08</summary>

- **Radio menu:**
  - the arrow keys pick the station;
  - the mouse wheel goes to the next or previous station;
  - the mouse no longer turns the stick there.
- **Weapon wheel:**
  - the mouse wheel changes the item in the slot;
  - **1** and **2** use the items;
  - the prompts show scroll and 1 / 2 icons.
- **In a car:**
  - the mouse wheel sets the throttle in 25 % steps, and braking resets it;
  - the camera goes back behind the car 3 s after the mouse stops.
- **Map:** hold the middle button to turn the camera (twice as fast as before).
- **KEYBOARD page:** FUNCTION | KEY | SECOND KEY table with the setup's categories, aligned right.
- **Prompts:** smaller keycaps in list hints, and no rings behind the keycaps. BACKSPACE is shown only in menus; in play it is CTRL.
- **Setup:** 13 languages, a HELP window, and support for builds without a launch script.
- **Other game versions:** if `data.rpf` is a different version, the keycap prompts are left out and the game keeps its controller icons.

</details>

## Install

1. Close the game.
2. Run `ViceKBM-Setup.exe`.
3. Choose the **game folder** (the one with `game_scarlett_master.exe`) and the **build folder** (the one with `bin\larp.exe`). Both are filled in automatically when the setup finds them.
4. Press **INSTALL**, then **PLAY**.

- **Update:** run the new setup and press **REINSTALL / UPDATE**. Your key bindings are kept.
- **Remove:** **UNINSTALL** restores every changed file.

## Requirements and notes

- **Build:** a CNF Larp build. LARP v1.2 and later load mods themselves. Older builds get a small `winmm.dll` loader.
- **Game version:** made for the version with image `b99f876b74d4a77f`. The mod checks the game code before every change, and anything that doesn't match stays off.
- **Keycap icons:**
  - The setup writes about 100 KB of changed bytes into the game's `data.rpf`, and only when the file is the expected version.
  - The original bytes are kept beside it in `data.rpf.vice-kbm-icons.bak`, and UNINSTALL puts them back.
- **Logs:** `<build>\logs\play.log`, lines starting with `Vice KBM:`.
- **Setup errors:** `%LOCALAPPDATA%\ViceKBM\setup-error.log`.

## Known issues

- **Mouse wheel in the phone:** scrolling is not confirmed to work yet.
- **Radio arrow keys:** new in this version and not yet tested in game.

## Checksums (SHA-256)

See `SHA256SUMS.txt`.
