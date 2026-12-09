# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a small, dependency-free browser game, **Sky Fighter** (a Raiden-style vertical shoot-'em-up). The entire game lives in a single file, `index.html`:

- `<style>` block (~lines 10–362): all CSS, including the HUD, overlays, touch controls, and dark/reduced-motion theming.
- `<body>` markup (~lines 363–421): canvas, HUD elements, overlays, and touch controls. Element IDs are the contract between markup and script.
- `<script>` block (~lines 422–1669): one IIFE (`'use strict'`) containing all game logic.

`README.md` is a placeholder and contains no setup instructions.

There is no build step, package manager, test suite, or linter. Do not add one unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- To verify changes, load the page in a real browser and play it. Syntax errors in the inline script stop the entire game, so check the browser console after any edit.
- Chromium plus Playwright are preinstalled in the cloud environment if automated checks are needed.

## Code structure (inside the `<script>` IIFE)

Roughly in order of appearance:

1. **DOM refs and constants**: `const x = document.getElementById(...)`; `STORAGE_*` keys for `localStorage`.
2. **Accessibility and perf helpers**: `announce()` (screen-reader live region); `trackPerf()` adapts a `quality` level (0/1/2) from frame times.
3. **Tuning tables**:
   - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rates, enemy speed and shoot chance, lives, bombs, boss HP multiplier.
   - `KILLS_PER_STAGE` (18), which advances `stage`.
   - `THEMES`: six sky palettes that cycle with stage.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), `tank` (4 HP, stage 2+).
   - `BOSSES`: six bosses (VANGUARD → TITAN), each with its own colors and `hpMul`. The boss for a stage is `BOSSES[(stage - 1) % BOSSES.length]`.
   - `BOSS_PATTERNS`: per-boss arrays of attack functions (radial, aimed spread, columns, spiral, cross, homing, double ring, …).
4. **Audio**: Web Audio API, created lazily by `ensureAudio()` on first user gesture. Sounds come from `beep()` / `noiseBurst()`. Mute state persists.
5. **Input**: keyboard (`keys[e.code]`), pointer/mouse on the canvas, and touch joystick plus fire/bomb buttons.
6. **Game state and loop**: `resetGame()` initializes state. `update(dt)` runs game logic and `draw()` renders. `loop(now)` drives both via `requestAnimationFrame`.
7. **Canvas rendering**: `drawPlane()`, `drawBossShip()`, `drawClouds()`, and related helpers. The canvas is a fixed logical size of 480×720 (`BASE_W` / `BASE_H`) scaled by `resize()`.

### Controls

- Move: arrow keys or WASD, or mouse/touch.
- Fire: Space (hold), or the fire button on touch.
- Bomb: X or Shift, or the bomb button.
- Pause: P or Escape.

### Persisted settings

`localStorage` keys, all prefixed `skyfighter.`: `bestScore`, `muted`, `difficulty`, `reducedMotion`. Read and write them defensively, since storage may be unavailable (private mode, blocked site data).

## Conventions

- Keep everything in `index.html` unless the user asks for a split. No external dependencies or CDN scripts.
- Preserve the single-IIFE structure and `'use strict'`. Don't introduce globals.
- Match the existing style: 2-space indent, single quotes in JS, `const` by default, small named helper functions, and short comments that label sections (`// ---------- Name ----------`).
- Gameplay numbers live in the tuning tables near the top of the script. Prefer changing those over hard-coding new magic numbers in logic.
- Keep the layout working on phone width and for touch input. Test touch-related changes with touch emulation, not only the keyboard.
- Respect `prefers-reduced-motion`: any new screen shake, flash, or particle effect should check `reducedMotion`.
- Accessibility: announce important state changes through `announce()`, and keep the `srLive` region in use.

## Git workflow

- Develop on the branch specified by the session (currently `claude/gifted-tesla-ctclf6`). Do not push to other branches without permission.
- Commit only when asked. Don't create pull requests unless explicitly requested.
- Commit messages should describe the gameplay or code change in the imperative mood, with a short subject line.
