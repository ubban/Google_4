# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. The entire game is a single self-contained file, `index.html` (inline CSS, inline JavaScript, drawn on one `<canvas>`). `README.md` is a placeholder and has no project documentation.

There is no build step, no package manager, no bundler, and no test suite. Nothing to install.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static file server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/
```

## Repository layout

- `index.html` — the whole game:
  - `<style>` block (HUD pills, glassmorphic overlay card, touch controls, reduced-motion styles)
  - `<body>` markup (canvas, HUD, overlay, touch controls, live region for screen readers)
  - One `<script>` IIFE containing all game logic
- `README.md` — placeholder
- `CLAUDE.md` — this file

## Architecture of the script

The script is one IIFE with `'use strict'`. Sections, roughly in file order:

- **DOM refs and constants**: element lookups, `STORAGE_*` localStorage keys (`skyfighter.*`), `BASE_W = 480` / `BASE_H = 720` logical resolution.
- **Adaptive performance**: `trackPerf()` samples frame times and steps a `quality` level (0 full, 1 medium, 2 low) up or down.
- **Config tables**:
  - `DIFFICULTIES` — `easy` / `normal` / `hard` control spawn rate, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier.
  - `ENEMY_TYPES` — `grunt`, `interceptor`, `tank`, each with HP, speed multiplier, score, and `minStage`.
  - `BOSSES` — six bosses cycled by stage, each with colors and `hpMul`.
  - `THEMES` — six sky palettes, one per stage cycle.
  - `KILLS_PER_STAGE` — kills needed to advance a stage.
  - `BOSS_PATTERNS` — bullet patterns (`fireRadial`, `fireAimedSpread`, `fireSpiralBurst`, `fireHomingSeeded`, etc.).
- **Audio**: a Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`, `sfx.*`). Audio is created lazily on the first user gesture; do not start it on page load.
- **Input**: keyboard (`keys` map keyed by `e.code`), mouse (move to steer, click to fire), and touch (virtual joystick on the left, FIRE and BOMB buttons).
- **Game state and flow**: `resetGame()`, `update(dt)`, `draw()`, `loop(now)` driven by `requestAnimationFrame`. `endGame()` writes the best score. `togglePause()` handles P and Esc.
- **Weapons and power-ups**: `fireWeapon()`, `applyPowerUp()`. Weapons are Vulcan and Laser, each with three levels.
- **Scoring**: `addScore()` applies a kill-chain multiplier (`breakChain()` resets it).

Game state is mostly module-level `let` variables inside the IIFE. There are no classes and no modules.

## Conventions

- **Keep it a single file.** Do not split `index.html` into separate JS/CSS files or add a bundler unless the user asks. New code goes inside the existing `<script>` IIFE, and new styles go in the existing `<style>` block.
- **No external dependencies.** Do not add CDN scripts, frameworks, or npm packages. The game uses only the Canvas 2D API and Web Audio.
- **Logical resolution is 480×720.** Draw in those units. `resize()` scales the canvas to fit the window, capped at 1.6×.
- **Persist only through the existing `STORAGE_*` keys.** Wrap localStorage access so the game still works when storage is blocked or unavailable (private windows, disabled site data). Current code reads and writes it directly, so be careful when touching those lines.
- **Respect reduced motion.** Screen shake, hit flashes, and the low-health vignette pulse must honor the `reducedMotion` flag (the `reduced-motion` body class and the motion toggle button).
- **Keep accessibility hooks.** Status changes go through `announce()`, which writes to the `srLive` live region. Keep the `title` and `aria` labels on icon buttons.
- **Keep the game tunable from the config tables.** Balance changes (speeds, HP, spawn rates, score values) belong in `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, and `KILLS_PER_STAGE`, not hard-coded in update logic.
- **Touch and desktop must both work.** Any new control needs a keyboard path and a touch path, and the on-screen touch controls must not be hidden on mobile.

## Working in this repo

- Verify changes by loading the page in a browser and playing it. There are no automated tests or linters to run, so say explicitly in summaries when a change was only checked by reading the code.
- Test all three difficulties and pause/resume when changing game-state logic. Check that boss fights and stage transitions still work after changing weapon or spawn code.
- Game-over best-score logic (`endGame()`) and the stage cycle are easy to break with small edits; review them carefully.
- Commit on the branch the session specifies. Do not push to other branches without permission.
