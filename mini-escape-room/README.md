# The Midnight Study — Mini Escape Room

A self-contained, browser-based text-and-visual mini escape room built with pure **HTML, CSS, and vanilla JavaScript**. Step inside a candlelit Victorian study, uncover hidden clues across three illustrated rooms, and escape before the eight-minute clock strikes midnight.

Everything lives in a single `index.html` file — zero frameworks, build steps, or external assets required.

## Features

- **3 Illustrated Interactive Rooms:** Custom inline SVG environments with atmospheric lighting flicker, floating dust motes, hover tooltips, and smooth room transitions:
  - **Room I — The Study:** Search props, combine inventory tools, and unlock a brass **Riddle Box**.
  - **Room II — The Conservatory:** Ignite the hanging lantern to illuminate split diagrams and solve a clickable/draggable **3×3 Pattern Lock**.
  - **Room III — The Vault:** Count dynamic room details, expose hidden UV ink, evaluate a formula, and crack the **4-digit Numeric Keypad**.
- **Fresh Puzzles Every Run:** Each new game (and page refresh) randomizes solutions while keeping every visual clue and text prompt in sync — avoiding back-to-back repeats via `localStorage`:
  - **10 curated riddles** with tailored portrait clues and letter-count hints.
  - **10 distinct 7-node pattern seals** dynamically redrawn across the stained-glass mosaic and stone sundial.
  - **Procedurally generated vault PIN** combining 1–5 crescent moons, 1–4 lit sconces, a random UV digit (`0–9`), a valid ledger formula (`+`, `−`, or `×`), and a shuffled 4-symbol sequence.
- **Inventory & Clue Journal:** Persistent 5-slot inventory bar with click-to-equip interactions, pickup animations, and a collectible **Clues** log.
- **Countdown Timer & Hint System:** `08:00` timer with a warning pulse under 1 minute, end-of-run stats (time left, clues found, hints used), and progressive **Hints** (`-30s` each).
- **Accessible & Audio-Enhanced:** Keyboard support (`Tab` / `Enter` / `Space` on hotspots, `Esc` to close modals, number keys + `Backspace` / `C` / `Enter` on the keypad), responsive layout, and optional synthesized **Web Audio API** sound effects with a mute toggle.

## How to Play

1. **Launch:** Open `index.html` in any modern web browser (no server or install required).
2. **Start:** Click **Enter the Study** to begin the `08:00` countdown.
3. **Inspect:** Hover to highlight objects (subtle pulsing dots mark key spots) and click to examine clues or pick up items.
4. **Use Items:** Click an item in the **Inventory** bar to equip it, then click the target object in the room to interact.
5. **Track Progress:** Open **Clues** at any time to review discoveries, or use **Hint (-30s)** if you get stuck.
6. **Replay:** Click **Play Again (New Puzzles)** after finishing to generate a fresh riddle, pattern seal, and vault PIN.

## Project Structure

```text
mini-escape-room/
├── index.html   # Complete game (HTML, CSS, inline SVG scenes, JS, Web Audio)
└── README.md    # Project overview and usage guide
```

## Resume Bullet Points

- **Engineered a zero-dependency browser escape room** (*The Midnight Study*) in a single self-contained HTML/CSS/JS file featuring 3 interactive inline SVG scenes, 21 accessible hotspots, an inventory system, a clue journal, and an 8-minute countdown timer with progressive hints.
- **Implemented a dynamic puzzle-generation engine** combining 10 riddles, 10 draggable 3×3 pattern-lock seals, and procedurally generated 4-digit vault PINs (dynamic SVG props, UV clue reveals, arithmetic formulas, and shuffled sequences) with `localStorage` repeat avoidance.
- **Built tactile UI/UX and synthesized audio** using CSS atmospheric effects, pointer-drag SVG path rendering, full keyboard navigation for locks and hotspots, responsive layouts, and procedural Web Audio API sound effects with no external assets.
