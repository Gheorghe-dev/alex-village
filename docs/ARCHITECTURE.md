# Architecture Overview

`alex-village` is a self-contained static HTML5 Canvas 2D web application with zero external runtime dependencies (aside from optional Google Fonts `Silkscreen` and `Pixelify Sans` for pixel typography).

---

## 1. Progressive Loader (`index.html` → `game.html`)

- Visitors first hit `index.html`, which renders a styled loading screen featuring the pixel-art emblem (`assets/sprites/ui/logo_village.png`), an animated vector cat canvas loader (`miniLottie()`), rotating status messages, and a progress indicator.
- A streaming `fetch("game.html", { cache: "no-cache" })` reads chunks against `const TOTAL = ...` (synchronized to the exact byte length of `game.html` on disk) and swaps the document via `document.open(); document.write(text); document.close();` (falling back to `location.replace("game.html")` if `ReadableStream` is unavailable).

---

## 2. World Grid, Collisions & Entities

- **Grid Dimensions**: `MW = 48` columns × `MH = 32` rows, with base tile size `T = 16` world pixels (`768 × 512` world space), dynamically scaled cleanly onto the HiDPI canvas (`imageSmoothingEnabled = false`).
- **Map Buffers**:
  - `ground`: `Uint8Array(MW * MH)` (`0 = grass`, `1 = path`, `2 = sand`, `3 = water`).
  - `solid`: `Uint8Array(MW * MH)` for walkable vs blocked tiles (buildings, fences, chicken coop & feeder, kiosks, Easter egg props, trees, mailboxes, shoreline).
  - `reserve`: `Uint8Array(MW * MH)` protecting doorways, plazas, and prop perimeters before procedural border/inner tree placement runs.
- **Y-Sorted Entity Pipeline**:
  - Static props (`BUILD`, `LAMPS`, `TURBINES`, `FENCE`, `BENCHES`, `EASTER_EGGS`, `MINIGAMES`, `COOP_POS`, `FEEDER_POS`) live in `STATIC`.
  - Dynamic entities (player `P`, companion dog `D`, NPCs `NPCS`, strolling villager `STROLLER`, roaming `CHICKENS`, beach crabs `CRABS`) are merged with `STATIC` each frame in `draw(t)` and sorted by baseline `y` coordinate for accurate 2.5D depth occlusion.

---

## 3. Pixel-Art Rendering Pipeline

- **`pngArt(url, vb, done)`**: Loads each RGBA PNG sprite into an offscreen `<canvas>` with `imageSmoothingEnabled = false` and optionally prepares `createImageBitmap` acceleration (`toBitmap()`).
- **Spritesheet Animators**:
  - **Main Character (`drawJuniper`)**: Reads `assets/sprites/alex_sheet.png` (`256×288`, `32×48` px cells) across idle, blink, wave, sit, 4-direction walk, run, and interaction rows.
  - **Villagers (`drawNeighbour`)**: Reads `NB_SPR[ch]` from `assets/sprites/npcs/<ch>.png` (`256×192`, `32×48` px cells) and renders pixel sitting poses (`col = 6, row = 0`) in `drawSitting()`.
  - **Pets & Farm (`drawFreya`, `drawChickenSprite`)**: Reads `pixel_dog.png` (`192×96`, `32×32` cells) and `chickens.png` (`128×64`, `32×32` cells), flipping horizontally for left-facing motion.
- **Pixel-Art RPG Chrome (`<style id="pixel-menu">`)**: Overrides HUD pills, dialogue boxes, modal headers/bodies, map overlays, and controls cards with `3px solid #222834` borders, `0px` stepped corners, hard drop shadows (`0 4px 0 #222834`), and `image-rendering: pixelated`.

---

## 4. Scenes, Panels & Lifecycle Cleanup

- **Scenes**: `village` (main island), `cabin` (indoor Solarpunk studio with sleeping cat, desk, bookcase, and whiteboard), and `glade` (north hidden glade reached through `GLADE_GAP`).
- **Panel Controller (`openPanel` / `closePanelNow` / `finishClosePanel`)**:
  - Renders project modals, About/CV modal (`aboutHTML`), interactive letter mailbox, guestbook, postcard share generator, and the 3 mini-games.
  - Closing any modal invokes `mgStop()` (canceling `requestAnimationFrame`, clearing active `setTimeout` timers, and detaching temporary `keydown` handlers) so mini-games never leak background loops or input listeners.

---

## 5. Procedural WebAudio SFX

All interactive audio (`footstep`, `cluckSound`, `quackSound`, `satSound`, `mgBeep`, `barkNow`, `chime`, `uiClick`) is synthesized on-demand via WebAudio oscillators and noise buffers unlocked on first user gesture (`unlockAudio()`), avoiding external `.wav`/`.mp3` sound effect dependencies.
