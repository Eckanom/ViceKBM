# Vice KBM

Keyboard & mouse for GTA VI on CNF Larp and VODKA builds.

![version](https://img.shields.io/badge/version-2026.12.14-ff2e88) ![languages](https://img.shields.io/badge/languages-13-ff8a3d)

## What it does

- **Keyboard & mouse play.** Direct mouse camera, plus the mouse in menus, on the map, in the weapon and radio wheels, in the phone camera, in lock puzzles and when fishing.
- **The icon on the screen is the key that does the action.** Every key you can bind has its own icon. Rebind a key and its icon changes too. Keys you have to hold get a pink dot and a progress frame.
- **Keys and controller side by side.** Prompts switch between keys and Xbox icons while you play, depending on what you touch.
- **KEYBOARD tab in Settings.** Every function is listed with its key and a second key, and you can change them in the game.
- **Vice KBM takes over.** The build's own keyboard & mouse and other control mods are turned off, so every key does what the KEYBOARD page says. On VODKA a button in the setup switches between VODKA's own controls and Vice KBM.
- **13 languages.** The setup, the help and the KEYBOARD page: English, Russian, German, French, Italian, Spanish, Portuguese, Polish, Turkish, Japanese, Korean, and Simplified and Traditional Chinese.

## Download

Everything is on the [latest release](https://github.com/Eckanom/ViceKBM/releases/latest):

| File | What it is |
| --- | --- |
| **ViceKBM-Setup.exe** | The full mod with an installer. **Start here.** |
| ViceKBM-&lt;version&gt;.zip | The same installer with the help in 13 languages. |
| ViceKBM-manual-&lt;version&gt;.zip | The same mod without an installer, for copying into `mods` yourself. |
| ViceMouse-&lt;version&gt;.zip | [Only the mouse](mods/ViceMouse/README.md). |
| ViceExit-&lt;version&gt;.zip | [Only the EXIT GAME row](mods/ViceExit/README.md) in the pause menu. |
| ViceMercy-&lt;version&gt;.zip | [Optional gameplay mod](mods/ViceMercy/README.md): relationship and criminal profile fall five times slower. |
| SHA256SUMS.txt | Checksums. |

What's new: [RELEASE_NOTES.md](RELEASE_NOTES.md).

## Install

1. Download `ViceKBM-Setup.exe` from the [latest release](https://github.com/Eckanom/ViceKBM/releases/latest).
2. Close the game and run the setup.
3. **GAME FOLDER:** the folder with `game_scarlett_master.exe`.
   **BUILD FOLDER:** the folder with `bin\larp.exe` (CNF Larp) or `vodka.exe` (VODKA).
   Both are filled in automatically when the setup finds them.
4. Press **INSTALL**, then **PLAY**.

- **Update:** close the game, run the new setup and press **REINSTALL / UPDATE**. Your keys stay.
- **Remove:** **UNINSTALL** puts every changed file back.

### Without the installer

Take `ViceKBM-manual-<version>.zip`:

1. Close the game.
2. Copy the `mods` folder from the archive into your build's folder (VODKA: next to `vodka.exe`, CNF Larp: next to the `bin` folder). Updating? Keep your own `keyboard-bindings.txt` and skip that file.
3. Remove `ViceMouse.dll` and `ViceExit.dll` from `mods` (Vice KBM contains both), and other keyboard or mouse mods.
4. CNF Larp: set the button prompts to Xbox (**F10**).
5. Start the game.

The build must load mods from its `mods` folder (VODKA, LARP 1.2 and later). For an older build, use the setup.

## Controls

All keys are in **[CONTROLS.md](CONTROLS.md)**. A new installation starts with that layout. Change any key in the game (**Settings > KEYBOARD**) or in the setup (**KEY BINDINGS**). Changes apply within half a second, even while the game runs.

The most important ones:

| Key | Action |
| --- | --- |
| W A S D / Mouse | Move / camera |
| Left / right button | Shoot / aim |
| Space / Shift / Ctrl | Jump / sprint / crouch |
| E / F | Interact / get into a vehicle |
| R / Q | Reload / cover |
| Tab (hold) | Weapon wheel |
| B / M / Z (hold) | Phone / map / objectives and markers |
| Caps Lock | Focus, also while driving |
| Hold E or Shift (car) | Nitrous where fitted |
| E on a notification | Answer a call or message |
| Q / E in menus | Previous / next tab |
| Ctrl or Backspace / Esc | Back / pause menu |

**Interaction keys:** besides the keys above, interactions in the world can use **Alt, Z, Y, the mouse wheel, C, E, Ctrl and Shift**. The prompt on screen always shows which one to press.

## Which mods go together

| | Vice KBM | Vice Mouse | Vice Exit | Vice Mercy |
| --- | --- | --- | --- | --- |
| **Vice KBM** | | already inside | already inside | ✓ |
| **Vice Mouse** | already inside | | ✓ | ✓ |
| **Vice Exit** | already inside | ✓ | | ✓ |

With `ViceKBM.dll` in the same `mods` folder, Vice Mouse and Vice Exit stay off on their own.

## Notes

- **Game version:** made for the game image `b99f876b74d4a77f`. The mods check the game code before every change; anything that doesn't match stays off.
- **`data.rpf` is no longer changed.** The icons are swapped in memory. If an older Vice KBM changed your `data.rpf`, run the new setup once: it puts the original bytes back.
- **Known problems:** the mouse does not aim in the TV mini games yet, and now and then the mouse camera stays still for a while after a shop menu.
- **Bug reports:** send the log (`logs\play.log` on CNF Larp, the launcher log on VODKA; setup problems: `%LOCALAPPDATA%\ViceKBM\setup-error.log`) and say where in the game it happened.
