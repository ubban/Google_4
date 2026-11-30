# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this is

`Google_4` is a single-page browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up. Players switch weapons, drop smart bombs, and fight stage bosses.

## Repository layout

- `index.html` — the entire game: inline CSS (`<style>`), markup (canvas, HUD, overlays, touch controls), and one inline `<script>` IIFE with all game logic. This is the only file that matters for the game.
- `README.md` — minimal project readme.

There is no build step, no package manager, no bundler, no test suite, and no linter configured. Do not add one unless asked.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`). No install is needed.

## Architecture notes (inside `index.html`)

- **Rendering:** a single `<canvas id="gameCanvas">` drawn with the 2D context. The main loop is `loop(now)` driven by `requestAnimationFrame`; `update(dt)` advances state and `draw()` renders it.
- **Game state:** module-level `let`s inside the IIFE (`player`, `score`, `stage`, `stageKills`, `powerUps`, boss state, etc.). `resetGame()` reinitializes them.
- **Tuning constants** live near the top of the script:
  - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rates, enemy speed and fire chance, lives, bombs, boss HP multiplier.
  - `KILLS_PER_STAGE` controls how many kills trigger a boss.
  - `THEMES` (sky palettes per stage, cycled with `% length`).
  - `BOSSES` (boss designs and HP multipliers, cycled per stage).
  - `ENEMY_TYPES` (enemies gated by `minStage`).
- **Audio:** synthesized with the Web Audio API (`beep`, `noiseBurst`, the `sfx` table). `ensureAudio()` creates the `AudioContext` lazily after a user gesture.
- **Input:** keyboard (`keys[e.code]`), mouse steering, and touch joystick/buttons. Keyboard movement uses arrows or WASD; Fire is Space; `X` / Shift drop a bomb; `P` / Escape pause.
- **Persistence:** `localStorage` only, under keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Every access should stay guarded so the game still works when storage is unavailable.
- **Accessibility:** an `aria-live` region (`srLive`) is written through `announce()`. Reduced-motion is a user setting that disables screen shake and banner animation. Keep both working when changing UI or effects.
- **Mobile:** `resize()` sizes the canvas to the viewport. Touch controls use `touch-action: none` and safe-area insets. Check phone-width layout after UI changes.

## Conventions

- Keep the game self-contained in `index.html`. Do not introduce external scripts, stylesheets, or fonts without an explicit request.
- Preserve the existing style: 2-space indentation, single quotes in JS, `'use strict'` inside the IIFE, and no framework.
- When adding a difficulty option, enemy, boss, or power-up, extend the existing tables rather than adding branching logic.
- Keep `localStorage` keys under the `skyfighter.` prefix.
- Verify gameplay changes by loading the page in a browser; there are no automated tests.

## Git workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-0x0m1k`). Do not push to other branches without permission.
- Do not open a pull request unless explicitly asked.
