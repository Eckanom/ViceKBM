# Vice KBM

Keyboard & mouse for GTA VI on CNF Larp builds.

![version](https://img.shields.io/badge/version-2026.12.11-ff2e88) ![languages](https://img.shields.io/badge/languages-13-ff8a3d)

## What it does

- **Keyboard & mouse play.** Direct mouse camera, plus the mouse in menus, on the map, in the weapon and radio wheels, in lock puzzles and when fishing.
- **Keyboard prompts.** On-screen prompts show keyboard keys instead of controller buttons.
- **KEYBOARD tab in Settings.** Every function is listed with its key and a second key, and you can change them in the game.
- **Vice KBM takes over.** The build's own keyboard & mouse and other control mods are turned off, so every key does what the KEYBOARD page says. A controller still works.
- **Every game language.** Works in all of the game's languages. The setup also comes in 13 languages: English, Russian, German, French, Italian, Spanish, Portuguese, Polish, Turkish, Japanese, Korean, and Simplified and Traditional Chinese.

## Install

1. Download [`ViceKBM-Setup.exe`](https://github.com/Eckanom/ViceKBM/raw/main/ViceKBM-Setup.exe) (or [`ViceKBM-2026.12.11.zip`](https://github.com/Eckanom/ViceKBM/raw/main/ViceKBM-2026.12.11.zip): the setup plus the README files). What's new: [RELEASE_NOTES.md](RELEASE_NOTES.md).
2. Close the game and run the setup.
3. **GAME FOLDER:** the folder with `game_scarlett_master.exe`.
   **BUILD FOLDER:** the folder with `bin\larp.exe`.
4. Press **INSTALL**, then **PLAY**.

To update, run the new setup and press **REINSTALL / UPDATE**. Your keys stay.
**UNINSTALL** puts every changed file back.

## Default controls

| Key | Action |
| --- | --- |
| Mouse | Camera |
| Left / right button | Shoot / aim |
| Middle button | Look behind |
| W A S D | Move, drive |
| Shift / Space | Sprint / jump |
| Ctrl / Q | Crouch / cover |
| E / F | Interact / enter vehicle |
| R | Reload |
| Tab | Weapon wheel: the mouse picks, the wheel changes the item, 1 and 2 use the items |
| B / M / Z | Phone / map / objectives |
| Q (in a vehicle) | Radio: the arrows pick the station, the wheel goes to the next / previous one |
| Mouse wheel (car) | Throttle in 25 % steps (braking resets it) |
| Enter / Space, Backspace, Esc | Select, back, pause menu |

Change any key in the setup (**KEY BINDINGS**) or in the game (**Settings > KEYBOARD**). Changes apply within half a second, even while the game runs.

## Standalone mods

Don't need the full setup? These two mods are single DLLs you drop into the build's `mods` folder. No installer.

| Mod | What it does | Guide | Download |
| --- | --- | --- | --- |
| **Vice Mouse** | Native PC mouse only. The build's keyboard stays as it is. | [mods/ViceMouse](mods/ViceMouse/README.md) | [ViceMouse.dll](https://github.com/Eckanom/ViceKBM/raw/main/mods/ViceMouse/ViceMouse.dll) |
| **Vice Exit** | Brings back **Exit** in Pause > Game. Yes closes the game. | [mods/ViceExit](mods/ViceExit/README.md) | [ViceExit.dll](https://github.com/Eckanom/ViceKBM/raw/main/mods/ViceExit/ViceExit.dll) |

Vice Mouse and Vice Exit work together. Vice KBM already includes both, so with `ViceKBM.dll` in the same `mods` folder they stay off.

## Documentation

- `README.txt`: full documentation in English, including the environment variable options.
- `README-<language>.txt`: help in each of the 13 languages. The setup's **HELP** button shows the same text.

## Notes

- **Game version:** made for the game version with image `b99f876b74d4a77f`. The mod checks the game code before every change; anything that doesn't match stays off.
- **Keycap icons:** the setup changes about 100 KB in the game's `data.rpf`. The original bytes are kept beside it and **UNINSTALL** restores them. With a different `data.rpf` the icons are skipped.
- **Button prompts:** the keycaps replace the Xbox button pictures, so the setup sets the build to Xbox prompts. On a build where it can't, set the build's button prompts to Xbox (**F10**); PlayStation or auto may draw over the keys.
- **Car camera:** stays where you turn it with the mouse. `VICE_KBM_AUTO_CENTER=1` brings back the game's swing-back behind the car.
- **Setup problems:** if the setup fails, it writes the details to `%LOCALAPPDATA%\ViceKBM\setup-error.log`. Please attach that file to a bug report.
