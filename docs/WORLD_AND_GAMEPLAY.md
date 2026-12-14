# World, Landmarks, Easter Eggs & Mini-Games Guide

---

## 1. Village Landmarks & Portfolio Stops

| # | Landmark | Content Represented |
| :-: | :--- | :--- |
| 1 | **My Cabin** (Interior + `#bInfo`) | Full Bio, Skills grid, Open-to-Work links & expandable Experience/Education timeline (`aboutHTML`) |
| 2 | **Smart Mailbox** | Interactive contact form ("Write Alex a letter") |
| 3 | **Attendly HQ** | *Attendly* — Self-hosted Next.js, TypeScript, Prisma/SQLite, Electron & Docker university QR attendance platform |
| 4 | **Electro Optic Lab** | Embedded Software Engineering Internship at Electro Optic Components (Modbus RTU/TCP, CAN bus, DSE/ComAp) |
| 5 | **AI Training Studio** | Freelance AI & Data Trainer work (prompt crafting, ranking, factual/bias evaluation) |
| 6 | **3D Figurines Shop** | Small business experience producing and marketing 3D-printed figurines |
| 7 | **Embedded Academy** | B.Sc. in Automation & Applied Informatics (Univ. of Craiova), AUMOVIO Embedded Course & TIE PCB Competition |
| 8 | **Solar Coop & Arduino Lab** | Solar Chicken Farm + Arduino Radar (Processing 4 / Tinkercad) & Digital Padlock projects |
| — | **Solar Harbor Beacon** (SE Lighthouse) | Contact & quick GitHub/LinkedIn links |
| — | **Guestbook Lectern & Seaside Bench** | Interactive guestbook notes & panoramic camera zoom spot on the beach |

---

## 2. Villagers & Companions

- **Guide Villagers (`NPCS`)**: Alex (`rowan`), Elena (`wren`), Andrei (`otis`), Mihai (`basil`), and Ioana (`tamara`) stand near key landmarks and share conversational highlights when greeted (`E`).
- **Stroller (`theo`) & Avatar Pool**: Additional pixel-art villager rigs (`arlo`, `clem`, `hazel`, `ivy`, `jasper`, `maple`) power the beach stroller and live visitor presence.
- **Companions**:
  - **Pixel the Dog (`pixel_dog.png`)**: Follows Alex around the village & inside My Cabin; hops and barks happily when petted (`E`).
  - **Cabin Cat (`cabin_cat.png`)**: Curled up asleep on the teal sofa inside My Cabin; purrs (`purr()`) and spawns a heart when petted.
  - **Solar Coop Chickens (`chickens.png`)**: 6 autonomous birds (white hens, brown hens, rooster, and yellow chick) roam inside the central fenced yard (`26..33, 15..19`). Walk near the fence to pet them (`cluckSound()` + jump animation).

---

## 3. Three Original Easter Eggs (`EASTER_EGGS`)

| Easter Egg | Tile `(x, y)` | Location | Effect on Interact (`E`) |
| :--- | :---: | :--- | :--- |
| **Retro Telemetry Dish** | `(2, 10)` | Left of My Cabin | Plays sci-fi frequency lock tones (`satSound`), emits expanding cyan signal rings, and displays a decoded engineering message |
| **Golden Debugging Duck** | `(40, 23)` | East sandy beach | Plays rubber-duck squeaks (`quackSound`), hops with gold sparkles, and cycles through Rubber Duck Debugging advice |
| **Solarpunk Time Capsule** | `(44, 9)` | East of AI Training Studio | Fires pixel confetti and toggles a **Rainbow Sparkle Footstep Trail** behind Alex as you walk |

---

## 4. Three Original Mini-Games (`MINIGAMES`)

Each mini-game kiosk (`9`, `10`, `11` on the Village Map) can be reached on foot or via fast travel (`M`):

| Map # | Mini-Game | Tile `(x, y)` | Controls & Goal | `localStorage` Key |
| :---: | :--- | :---: | :--- | :--- |
| 9 | **Egg Catcher** | `(34, 18)` | Move the solar basket (`← →` / `A D` or Mouse/Touch) for 35s to catch white (+1) & golden (+3) eggs and dodge mud clods (3 lives) | `alex-mg-egg-best` |
| 10 | **Radar Sweep** | `(22, 9)` | Watch the 180° phosphor radar beam and press `Space` / Click when it sweeps across green sonar blips (+10 + streak), avoiding red noise | `alex-mg-radar-best` |
| 11 | **Circuit Simon** | `(11, 18)` | Memorize and repeat escalating 4-pin microcontroller LED sequences (`Click/Tap` or keys `1–4`) | `alex-mg-circuit-best` |
