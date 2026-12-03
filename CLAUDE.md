# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a single-file browser game, **Sky Fighter** — a Raiden-style vertical shoot-em-up. The entire game (HTML, CSS, and JavaScript) lives in `index.html`. `README.md` is a placeholder with no project documentation.

There is no build step, package manager, bundler, linter, or automated test suite. Nothing needs installing.

## Repository layout

- `index.html` (~1,670 lines) — the whole game:
  - Lines ~10–360: inline `<style>` (layout, HUD, overlay, touch controls, theme styles).
  - Lines ~361–421: `<body>` markup — `#gameCanvas`, HUD elements (score, best, multiplier, weapon, hearts, bombs), overlays, boss bar, and touch controls (joystick, fire, bomb).
  - Lines ~422–1669: one inline `<script>` wrapped in an IIFE with `'use strict'`. Nothing is exported to `window`.
- `README.md` — placeholder.

## Architecture of the game script

Everything is inside a single IIFE. The main pieces, roughly in file order:

- **Config tables:** `DIFFICULTIES` (spawn rates, enemy speed, shot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`.
- **Persistence:** `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Reads and writes are direct, with no try/catch — keep that in mind if you change storage handling.
- **Audio:** a Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`, `sfx.*`). Audio is created lazily on the first user gesture (`ensureAudio()` is called from start, fire, and bomb handlers).
- **Rendering:** `draw()` on a 2D canvas, with helpers such as `drawPlane`, `drawBossShip`, and `drawClouds`. `resize()` scales the logical `BASE_W × BASE_H` (480 × 720) play field to the viewport.
- **Simulation:** `update(dt)` advances the world. `dt` is clamped to 50 ms per frame. `updateBoss` and the `fire*` helpers implement boss attack patterns.
- **Adaptive quality:** `trackPerf` watches a 45-frame average of frame time and raises or lowers `quality` (0–2) to keep the game smooth.
- **Input:** keyboard (arrows/WASD to move, Space or `firing` to shoot, `X`/Shift to bomb, `P`/Escape to pause), mouse on the canvas, and touch (joystick in `#moveZone`, `#fireBtn`, `#bombBtn`).
- **Main loop:** `requestAnimationFrame(loop)`, which calls `trackPerf`, then `update` and `draw` while the game is running and not paused.

When adding a new enemy, boss, or power-up, follow the existing pattern: add a config entry in the relevant table, then wire it into the spawn, update, and draw paths.

## Conventions

- **Keep it a single file** unless the user asks for a split. Don't add a build system, framework, or package manager without asking.
- **No external dependencies.** The game uses only browser APIs (Canvas 2D, Web Audio, `localStorage`, Pointer/Touch/Keyboard events). Don't add CDN scripts.
- **Match the existing style:** 2-space indentation, single quotes, `const`/`let`, arrow functions for callbacks, and the `'use strict'` IIFE scope. Don't introduce globals.
- **Keep the frame loop allocation-light.** Gameplay code runs every frame; avoid creating new objects or arrays inside hot paths where an existing pattern avoids it.
- **Accessibility:** the game has a reduced-motion setting (`skyfighter.reducedMotion`) and a screen-reader live region (`#srLive`, written by `announce()`). Preserve these when changing UI, and add labels to any new controls.
- **Mobile:** the layout must keep working on touch devices (touch controls appear for touch input). Test layout changes at phone widths.

## Verifying changes

There are no automated tests. To check a change:

1. Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
2. Play through at least one full stage on each difficulty you touched. Check the boss fight, bombs, power-ups, pause/resume, and game-over flow.
3. Check the HUD (score, best, multiplier, hearts, bombs, boss bar) and that the best score persists after a reload.
4. For UI changes, check both keyboard and touch controls, and a narrow (phone-width) viewport.
5. Open the browser console and confirm there are no errors during play.

If you have Playwright available, a headless smoke test that loads the page, clicks `#startBtn`, and confirms the canvas renders with no console errors is a reasonable check. Don't add it to the repo unless asked.

## Git and workflow

- Default working branch for this session: `claude/gifted-tesla-abwgy0`. Commit and push there; don't push to other branches without explicit permission.
- Keep commits focused. Describe gameplay changes in the commit message in terms of player-visible behaviour.
- Don't create pull requests unless explicitly asked.
- Don't commit local editor or OS files.

## Updating this file

Keep this CLAUDE.md accurate when the structure changes: update the line ranges, config tables, or verification steps if they change materially. Don't record speculative plans here; record facts a future session needs to work effectively.
