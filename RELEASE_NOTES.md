# Vice KBM 2026.12.13

Keyboard and mouse for GTA VI on CNF Larp / VODKA builds. This is the biggest update so far. It is mostly about one rule: **the icon on the screen is the key that does the action.**

## Downloads

| File | What it is |
|---|---|
| **ViceKBM-Setup.exe** | The full mod with an installer. Start here. |
| ViceKBM-2026.12.13.zip | The same installer with the help in 13 languages. |
| ViceKBM-manual-2026.12.13.zip | The same mod without an installer: copy the files into the `mods` folder yourself. |
| ViceMouse-2026.12.13.zip | Only the mouse. The keyboard stays as your build has it. |
| ViceExit-2026.12.13.zip | Only the EXIT GAME row in the pause menu. |
| ViceMercy-2026.12.13.zip | Optional gameplay mod: relationship and criminal profile fall five times slower. |

**What goes together:** ViceKBM already contains ViceMouse and ViceExit, so you do not need those two with it. ViceMercy works with any of them.

## Update

Close the game, start the new setup and press **REINSTALL / UPDATE**. Your keys stay.

All keys: see **[CONTROLS.md](https://github.com/Eckanom/ViceKBM/blob/main/CONTROLS.md)**.

## What is new

**Prompts and icons**
- `data.rpf` is no longer changed. The icons are swapped in memory, and the setup puts back what older versions had changed.
- Prompts switch between keys and Xbox icons while you play, depending on what you use, also the ones already on screen.
- Every key you can bind has its own icon.
- A key you have to **hold** has a pink dot in its corner, and a pink frame shows the progress.
- Keys inside a sentence are written as bold text, so they no longer cover the next word.
- SPACE, SHIFT and CTRL get the room they need: no more covered captions, and the hints on the map stand in one column.

**Keys**
- Q / E change tabs everywhere. Ctrl goes back, Backspace still works.
- E takes the item in the fridge and at food stands, and opens radios standing in the world.
- The keys shown in the phone camera and in the wardrobe should now do what they say (left button takes the photo, Shift renames an outfit). Please confirm if you had this bug.
- The mouse wheel zooms in the phone camera.

**Camera**
- Wardrobe, barber and shower: the mouse turns the camera freely, it keeps out of walls, and V changes the distance.
- Aiming and the C view no longer lock the camera or throw it back.
- The car camera stays where you turn it.

**Radio and markers**
- The radio stays open while you hold the key. Arrows pick a station, the mouse wheel changes it.
- In the marker view Q / E step through the markers, and the mouse holds on to one for a moment instead of slipping off.

**Fixes**
- Touching a controller once no longer brings the build's own keys back.
- Movement keys keep working after a call or a menu.
- VODKA: a button in the setup switches between VODKA's own controls and Vice KBM.

**Languages:** the setup, the help and the KEYBOARD page are in all 13 languages of the game.

## Good to know

- Made for the game image `b99f876b74d4a77f`. The mod checks the game code before every change. What does not match stays off.
- Mostly played and tested on VODKA. The last additions (phone camera zoom, and the new builds of ViceMouse and ViceExit) are fresh, so please tell me if something is off.
- **Known problems:** the mouse does not aim in the TV mini games yet, there is no key for nitrous yet, and now and then the mouse camera stays still for a while after a shop menu.
- Found a bug? Send the log (`logs\play.log` on CNF Larp, the launcher log on VODKA) and say where in the game it happened.

Thanks to everyone who tests and writes. Many of these fixes started as one of your comments.

## Checksums (SHA-256)

See `SHA256SUMS.txt`.
