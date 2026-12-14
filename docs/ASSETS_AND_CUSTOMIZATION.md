# Assets & Customization Guide

---

## 1. Pixel-Art Sprite Inventory

All visual assets live under `assets/sprites/` and share a `#222834` pixel outline with a harmonized Solarpunk palette (warm cedar, eco-concrete `#F4F0E4`, smart glass `#80DAEE`, solar slate `#24447A`, lush leaf `#3A924E`, cyan glow `#4DE8C8`, and amber `#FFD86E`).

| Path | Dimensions | Grid / Usage |
| :--- | :---: | :--- |
| `assets/sprites/alex_sheet.png` | `256 × 288` | `8×6` grid of `32×48` px frames (idle, 4-dir walk, 4-dir run, interact) |
| `assets/sprites/npcs/<ch>.png` (12 files) | `256 × 192` | `8×4` grid of `32×48` px frames (`arlo, basil, clem, hazel, ivy, jasper, maple, otis, rowan, tamara, theo, wren`) |
| `assets/sprites/npcs/pixel_dog.png` | `192 × 96` | `6×3` grid of `32×32` px frames (trot, front/back walk, sit, wag, hop) |
| `assets/sprites/npcs/chickens.png` | `128 × 64` | `4×2` grid of `32×32` px frames (white hen, brown hen, rooster, yellow chick) |
| `assets/sprites/npcs/cabin_cat.png` | `64 × 48` | Sleeping cat perched on the Cabin sofa cushion |
| `assets/sprites/buildings/*.png` | `400 × 312` *(coop `200×180`, lighthouse `256×512`, hive `136×210`)* | Village landmarks loaded via `pngArt()` |
| `assets/sprites/env/tree_*.png` (11 files) | `220 × 268` | Oak, Apple, Cherry Blossom, Autumn, Birch, Pine + winter variants |
| `assets/sprites/env/bench_*.png` | `820 × 300` | Split `full`, `back`, and `arms` layers for Z-sorted bench seating |
| `assets/sprites/env/ee_*.png` & `mg_*_kiosk.png` | `64×64` – `80×112` | Easter egg props (`satellite`, `duck`, `capsule`) & Mini-game kiosks (`egg`, `radar`, `circuit`) |
| `assets/sprites/ui/logo_village.png` | `640 × 384` | Landing emblem & postcard stamp |
| `assets/sprites/ui/alex_portrait.png` | `80 × 80` | About modal avatar portrait |
| `assets/sprites/ui/ico_*.png` | `24 × 24` | Crisp HUD bar icons |

---

## 2. Customizing Portfolio Content

Open `game.html` and edit the data constants inside the main `<script>` block:

- **`RESUME` / `EMAIL`**: Primary LinkedIn URL and contact email.
- **`DATA`**: Each key (`ohai`, `fourwaves`, `eqcare`, `apiary`, `market`, `school`, `cabin`, `lighthouse`, `mailbox`, `mg-*`) holds `place`, `title`, `summary`, `did[]` bullets, `link`, and `linkLabel`.
- **`ABOUT.content`**: Intro blurb, 4 Skill cards (`superpowers[]`), open-to-work links (`lookingFor`), and expandable timeline (`journey[]`).
- **`NPC_DEF`**: Coordinates, character rig (`ch`), and dialogue lines (`lines[]`) for all 5 village guides.

---

## 3. Important Loader Invariant (`index.html`)

Because `index.html` calculates loading percentage against a hardcoded byte target, **whenever you edit `game.html`**, update `const TOTAL = <exact game.html bytes>` in `index.html` so the progress bar reaches 100% smoothly:

```bash
python -c '
import re
from pathlib import Path
size = Path("game.html").stat().st_size
p = Path("index.html")
p.write_text(re.sub(r"const TOTAL = \d+,", f"const TOTAL = {size},", p.read_text(encoding="utf-8"), 1), encoding="utf-8")
'
```
