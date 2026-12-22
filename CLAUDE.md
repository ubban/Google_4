# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser.

- The entire game is a single self-contained file: `index.html` (~1,670 lines). It contains the CSS in a `<style>` block, the markup in `<body>`, and all game logic in one inline `<script>` IIFE.
- `README.md` is a placeholder and has no run or build instructions.
- There is no build step, package manager, bundler, test suite, linter, or CI config. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`) and visit it. No install is needed.

## Code layout inside `index.html`

- **Markup (`<body>`)**: `#container` holds the `<canvas id="gameCanvas">`, the HUD (`#hud`: score, best, multiplier, weapon, hearts, bombs), the boss bar, combo/stage banners, the top bar (mute, reduced-motion, pause buttons), touch controls (`#touchControls`: joystick zone, FIRE and BOMB buttons), and the start/pause `#overlay`.
- **Script (one IIFE, `'use strict'`)**, roughly in this order:
  - DOM references and `STORAGE_*` localStorage keys (`skyfighter.bestScore`, `.muted`, `.difficulty`, `.reducedMotion`).
  - `announce()` for screen-reader text via `#srLive`.
  - Adaptive quality: `trackPerf()` lowers or raises a `quality` level (0–2) based on a 45-frame average of frame time.
  - Tuning tables: `DIFFICULTIES` (easy / normal / hard), `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`, and `KILLS_PER_STAGE`.
  - Audio: `ensureAudio()` lazily creates the `AudioContext`. `beep()` and `noiseBurst()` synthesize all sound effects, so there are no audio files.
  - Input: keyboard (`keydown`/`keyup` on `window`), mouse on the canvas, and touch joystick and buttons.
  - Game state and loop: `resetGame()`, `update(dt)`, `draw()`, `loop(now)` (called via `requestAnimationFrame`, with `dt` clamped to 0.05 s).
  - Gameplay helpers: weapons (`fireWeapon`, `applyPowerUp`), bombs (`useBomb`), enemy and boss spawning, boss attack patterns (`fire*` functions), `loseLife()`, `endGame()`, `togglePause()`.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Preserve the single-file, no-dependency design.
- Use `const`/`let`, arrow functions, and the existing 2-space indentation.
- Keep balance numbers in the existing tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding them in logic.
- Canvas is drawn at a fixed logical size (`BASE_W = 480`, `BASE_H = 720`) and scaled by `resize()`. Coordinates in game logic should use these base units.
- Respect the reduced-motion setting: screen shake, flash, and pulse effects should go through the existing `screenShake()`/`flashHit()`/`flashBomb()` helpers, which dampen or skip the effect when `reducedMotion` is on.
- Persist user settings only through the existing `STORAGE_*` keys. Wrap new `localStorage` access in try/catch, since storage can be unavailable in private windows or with blocked site data (the current code does not do this).
- Keep the UI usable on both desktop (mouse and keyboard) and touch devices. Any new control needs a touch equivalent.

## Verification

Since there are no automated tests, check changes by loading the game in a browser and playing through the affected path. Pay particular attention to start/pause/game-over flow, difficulty selection, mute and reduced-motion toggles, and touch controls on a narrow viewport.

## Git

- Development happens on the branch named in the session instructions. Do not push to other branches without permission.
- Commit messages should be short and imperative, describing the gameplay or code change.
