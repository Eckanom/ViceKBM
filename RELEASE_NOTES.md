# Vice KBM 2026.12.14 — play GTA VI like a PC game

**Keyboard and mouse for GTA VI on CNF Larp and VODKA builds.** No stick emulation, no guessing which button does what: the mouse turns the camera directly, and **the icon on the screen is the key that does the action.**

This update closes the gaps from the last one: **nitrous is on the keyboard now**, you can **pick up calls with E**, melee got a real block and counter, the **button and criminal profile icons were reworked**, and the **camera is free in the shower and the wardrobe**.

> **Just want to play?** Download **ViceKBM-Setup.exe**, press **INSTALL**, then **PLAY**. Updating? Press **REINSTALL / UPDATE** — your keys stay.

---

## ⚡ New in 2026.12.14

### Driving
- **Nitrous!** Hold **E** or **Shift** in a car that has it. Shift does it without the horn.
- **Caps Lock is focus, and it works while driving.** It no longer starts the cinematic camera by mistake.

### Phone
- **E answers a call or a message** while its notification is on screen — on foot and in vehicles. The phone key still works.
- **W and S walk again** when you leave a car during a phone call.

### Fighting
- **Hold Space to block, and press Space just before a hit to counter.** The right button now only aims.

### Radio
- **F changes the volume** while the radio is open.

### Reworked icons
- **The button icons were reworked.**
- **The criminal profile icons were reworked too.**

### Free camera in the shower and the wardrobe
- **Look around freely with the mouse** in the shower and the wardrobe. The camera keeps out of walls, and **V** switches the distance.

### Readable prompts
- **Every key inside a sentence** — menus and gameplay hints, WASD included — is bold white text with a black outline, so it never covers the next word. **Arrows and mouse movements** are small pictures.
- **Lock picking** (cars, trunks, hot-wiring): the icons inside the rings are round and centred.
- The thin white circle around keys (in workouts, for example) is gone.
- **Q / E change tabs on the laptop** too.

### Vice Mouse
- A fresh build of Vice Mouse comes with this release.

---

## 🎮 Since 2026.12.13

### The screen tells the truth
- **Every bindable key has its own icon.** Rebind a key and every prompt for it shows the new key.
- **Hold keys are marked.** A pink dot in the corner tells you to hold, and a pink frame fills up while you do.
- **Keys and controller, live.** Grab a pad and the prompts turn into Xbox icons — even the ones already on screen. Touch the keyboard or mouse and they're keys again.
- **Clean text.** Keys inside a sentence are written in bold, so they no longer cover the next word. SPACE, SHIFT and CTRL get the room they need, and the map hints line up in one column.
- **`data.rpf` is no longer touched.** The icons are swapped in memory. If an older version changed the file, the setup puts the original bytes back.

### Keys that make sense
- **Q / E change tabs everywhere.** Ctrl goes back, Backspace still works.
- **E grabs things:** items in the fridge and at food stands, and radios standing in the world.
- **Phone camera:** the mouse wheel zooms, the left button takes the photo.
- **Wardrobe:** Shift renames an outfit. (The phone camera and wardrobe keys were off before — please confirm if you had that bug.)

### A camera that's on your side
- **Wardrobe, barber and shower:** turn the camera freely with the mouse. It stays out of walls, and **V** switches the distance.
- **Aiming and the C view** no longer lock the camera or throw it back.
- **The car camera stays where you point it.**

### Radio and markers
- **The radio stays open while you hold the key.** Arrows pick a station, the wheel flips through them.
- **Marker view:** Q / E step through the markers, and the camera holds on to a marker for a moment instead of sliding off it.

### Fixes
- Touching a controller once no longer brings the build's own keys back.
- Movement keys keep working after a call or a menu.
- **VODKA:** one button in the setup switches between VODKA's own controls and Vice KBM.

### 13 languages
The setup, the help and the in-game KEYBOARD page speak all 13 languages of the game.

---

## 🧩 The mods

### Vice KBM — the full package
Everything you need to play with keyboard and mouse, with an installer that sets it all up.

- **Direct mouse camera.** Raw mouse movement turns the camera, with no acceleration and no stick feel.
- **The mouse everywhere:** menus (point, click, scroll), the map (cursor, waypoints, zoom, hold the middle button to turn the map camera), the weapon wheel (point at a slot, the wheel changes the item, 1 / 2 use items), the radio, the phone, lock puzzles (the mouse moves the pick) and fishing (hold the right button and circle to reel).
- **Driving:** the mouse wheel sets the throttle in 25 % steps, braking resets it, and E or Shift fire the nitrous.
- **Fighting:** attack with the left button or R, hold Space to block, tap it just before a hit to counter.
- **Planes and helicopters, swimming, parachutes** — all on the keyboard.
- **Phone calls:** E answers when the notification pops up.
- **Interaction keys:** interactions in the world can use **Alt, Z, Y, the mouse wheel, C, E, Ctrl and Shift** — the prompt on screen always shows which one.
- **KEYBOARD tab in the game's Settings:** every action, its key and a second key. Change them while you play; the game picks them up within half a second.
- **Takes over cleanly.** The build's own keyboard & mouse and other input mods are switched off so nothing fights over your keys. **UNINSTALL** turns them all back on. A controller works at any time.
- **Already includes Vice Mouse and Vice Exit.**
- The full layout: [CONTROLS.md](https://github.com/Eckanom/ViceKBM/blob/main/CONTROLS.md).

### Vice Mouse — just the mouse
Happy with your build's keyboard layout but want a real PC mouse? Drop in one DLL and keep everything else as it is.
- Direct camera, fire / aim / look behind on the mouse buttons, and the mouse in menus, the map, the wheels, the radio, the phone (now with camera zoom), lock puzzles and fishing.
- Sensitivity, car camera and cursor in `ViceMouse.ini`.
- [Guide](https://github.com/Eckanom/ViceKBM/blob/main/mods/ViceMouse/README.md)

### Vice Exit — a real EXIT GAME
The Xbox build hides **Exit**, and quitting only reloads your save. Vice Exit brings the row back in **Pause > Game**: say **Yes** and the game closes. New Game, Load and Save stay untouched.
- [Guide](https://github.com/Eckanom/ViceKBM/blob/main/mods/ViceExit/README.md)

### Vice Mercy — a second chance
One bad night shouldn't wreck everything. With Vice Mercy, **Jason and Lucia's relationship and your criminal profile fall five times slower.**
- Gains and story changes are untouched. A bad profile is still possible — it just takes longer.
- Tune it in `ViceMercy.ini` (`RelationshipLoss`, `ProfileLoss`, 0–100 %), even while the game runs.
- [Guide](https://github.com/Eckanom/ViceKBM/blob/main/mods/ViceMercy/README.md)

**What goes together:** Vice KBM already contains Vice Mouse and Vice Exit, so you don't need those two with it. Vice Mercy works with any of them.

---

## 📦 Downloads

| File | What it is |
|---|---|
| **ViceKBM-Setup.exe** | The full mod with an installer. **Start here.** |
| ViceKBM-2026.12.14.zip | The same installer with the help in 13 languages. |
| ViceKBM-manual-2026.12.14.zip | The full mod without an installer: copy the `mods` folder yourself. |
| ViceMouse-2026.12.14.zip | Only the mouse. The keyboard stays as your build has it. |
| ViceExit-2026.12.14.zip | Only the EXIT GAME row in the pause menu. |
| ViceMercy-2026.12.14.zip | The relationship and criminal profile fall five times slower. |
| SHA256SUMS.txt | Checksums. |

## ⚙️ Install and update

**New install:** close the game, run **ViceKBM-Setup.exe**, check the two folders (the setup finds them on its own), press **INSTALL**, then **PLAY**.

**Update:** close the game, run the new setup and press **REINSTALL / UPDATE**. **Your keys stay.**

**Single mods:** copy the DLL (and its `.ini`) from the zip into your build's `mods` folder. Remove a mod by deleting its files.

## 🔎 Good to know

- Made for the game image `b99f876b74d4a77f`. The mods check the game code before every change; anything that doesn't match stays off, so nothing breaks.
- Mostly played and tested on VODKA. The newest parts (nitrous, answering with E, block and counter, and the fresh build of Vice Mouse) are brand new — tell me if something is off.

**Known problems:**
- The mouse does not aim in the TV mini games yet.
- Now and then the mouse camera stays still for a while after a shop menu.

**Found a bug?** Send the log (`logs\play.log` on CNF Larp, the launcher log on VODKA) and say where in the game it happened.

Thanks to everyone who tests and writes. Many of these fixes started as one of your comments. ❤️
