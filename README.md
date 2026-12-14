# Alex's Village — Interactive Solarpunk Pixel-Art Portfolio

An interactive, walkable **Solarpunk 2D pixel-art portfolio village** built for **Gheorghe Alexandru Ionuț** (Automation & Applied Informatics student, Embedded Software & Full-Stack Developer, and AI Trainer).

Instead of a static resume page, visitors explore a coastal eco-futuristic island where every building represents a real project, internship, or academic milestone — complete with animated villagers, companion pets, a Solar Chicken Farm, hidden Easter eggs, original mini-games, and a fast-travel map. An accessible **"Skip the village"** page view is also built in.

---

## Features

- **Main Playable Character (`alex_sheet.png`)**: Custom 8×6 (`32×48` px/frame) pixel-art spritesheet featuring idle/breathe/blink/wave, 4-direction walk & run cycles, interact action frames, and bench sitting.
- **Solarpunk Eco-Futuristic World**: Cohesive pixel-art buildings with timber frames, smart glass, living green walls, solar panels, spinning micro-turbines, curved stone-paver walkways, coastal benches, solar streetlamps, and northern wind turbines.
- **12 Pixel-Art Villagers + Pets**: All 12 neighbor/guide rigs (`256×192` px spritesheets), **Pixel the dog** (`pixel_dog.png`), and the **sleeping cabin cat** (`cabin_cat.png`) inside My Cabin.
- **Solar Chicken Farm**: Animated white hens, brown hens, rooster, and yellow chick (`chickens.png`) roaming around a solar-powered coop and automatic grain feeder with cluck SFX.
- **3 Hidden Easter Eggs**: Retro Telemetry Dish, Golden Debugging Duck, and Solarpunk Time Capsule (toggles a Rainbow Sparkle Trail behind Alex).
- **3 Original Pixel-Art Mini-Games**:
  1. **Egg Catcher** — Catch fresh & golden eggs while dodging mud clods (`localStorage` high score).
  2. **Radar Sweep** — 180° green-phosphor Arduino sonar lock-on challenge (`localStorage` best score).
  3. **Circuit Simon** — 4-pin (`RX / VCC / PWM / GND`) LED tone memory game (`localStorage` best level).
- **Day / Night Cycle & WebAudio Synth**: Smooth lighting transitions with glowing building windows, streetlamps, coastal beacon sweep, footsteps, and synthesized SFX.
- **No Build Step Required**: Pure static HTML5 Canvas 2D + CSS + vanilla JavaScript + PNG pixel-art sprites.

---

## Controls

| Input | Action |
| :--- | :--- |
| `W A S D` or `Arrow Keys` | Walk around the village / cabin / glade |
| `Shift` (hold) | Run |
| `E` or Click/Tap nearby | Interact with buildings, NPCs, pets, Easter eggs, and mini-game kiosks |
| `M` or bottom-right minimap | Open Village Map & fast-travel menu |
| `Q` | Open Emote Wheel |
| `Esc` | Close active modal or dialogue |

---

## Repository Structure

```text
alex-village/
├── index.html                  # Progressive loader with byte-progress UI -> loads game.html
├── game.html                   # Complete playable village engine, UI, CV data, & WebAudio synth
├── robots.txt
├── apple-touch-icon.png
├── favicon.ico / favicon.png / favicon-32.png
├── assets/
│   └── sprites/
│       ├── alex_sheet.png      # Main character spritesheet (256x288, 32x48 frames)
│       ├── buildings/          # Solarpunk buildings + chicken_coop.png
│       ├── env/                # Trees, benches, guestbook, pedestal, Easter eggs & mini-game kiosks
│       ├── npcs/               # 12 villager spritesheets, pixel_dog.png, cabin_cat.png, chickens.png
│       └── ui/                 # logo_village.png, alex_portrait.png, HUD icons
└── docs/
    ├── ARCHITECTURE.md         # Engine, rendering pipeline, loader & lifecycle details
    ├── WORLD_AND_GAMEPLAY.md   # Map landmarks, NPCs, Chicken Farm, Easter Eggs & Mini-Games
    └── ASSETS_AND_CUSTOMIZATION.md # Spritesheet specs & guide for updating CV/project content
```

---

## Running Locally

Because `index.html` streams `game.html` using `fetch()`, serve the folder over HTTP (rather than opening `file://` directly):

```bash
# Python 3
python -m http.server 8000

# or Node.js
npx serve .
```

Then open [http://localhost:8000/](http://localhost:8000/) in any modern browser.

---

## Deploying to GitHub Pages

1. Push this repository to GitHub (`main` branch).
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, pick `main` / `/ (root)`, and click **Save**.
4. Your playable portfolio will be live at `https://gheorghe-dev.github.io/alex-village/`.

---

## Documentation

- [Technical Architecture](docs/ARCHITECTURE.md)
- [World, Landmarks, Easter Eggs & Mini-Games Guide](docs/WORLD_AND_GAMEPLAY.md)
- [Spritesheets & Customization Guide](docs/ASSETS_AND_CUSTOMIZATION.md)
