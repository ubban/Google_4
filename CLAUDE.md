# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a single-file, Raiden-style vertical shoot-'em-up browser game. Everything lives in `index.html`: markup, CSS (`<style>` block, ~lines 10–362), and game logic (one IIFE in a `<script>` block, ~lines 422–1669). There is no build step, no bundler, no package manager, and no test suite.

Files:

- `index.html` — the whole game.
- `README.md` — minimal project title.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`). No install step is required.

## Code layout inside `index.html`

The script is wrapped in an IIFE with `'use strict'`. Inside it, the rough order is:

1. **DOM refs** — `document.getElementById` lookups grouped at the top.
2. **Constants** — `STORAGE_*` localStorage keys, `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS` (~line 1372), `BASE_W`/`BASE_H` (480×720 logical resolution).
3. **Audio** — `ensureAudio`, `beep`, `noiseBurst`, and the `EXPLODE_SFX` mapping. Audio is created lazily on the first user gesture.
4. **Effects / HUD** — `renderHearts`, `renderBombs`, `flashHit`, `showStageBanner`, `screenShake`, etc.
5. **Input** — keyboard listeners, pointer/touch joystick and fire/bomb buttons.
6. **Game state** — `resetGame`, `update(dt)`, spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), weapons (`fireWeapon`, `applyPowerUp`), bosses (`updateBoss`, `killBoss`).
7. **Rendering** — `draw()` and the `draw*` helpers (`drawPlane`, `drawBossShip`, `drawClouds`).
8. **Loop** — `loop(now)` drives `update` and `draw` via `requestAnimationFrame`, with `dt` clamped to 0.05 s.

Keep new code within the same section it belongs to, and reuse the existing helpers (`rectsOverlap`, `spawnExplosion`, `addScore`, `announce`) rather than duplicating them.

## Conventions

- **Plain JavaScript and CSS only.** Do not introduce frameworks, bundlers, or npm dependencies unless the user asks for them.
- **Keep it a single file** unless the user asks to split it. If you do split it, update the layout notes in this file.
- **Logical resolution is 480×720.** Gameplay coordinates are in that space; `resize()` scales the canvas to fit the viewport. Do not hard-code screen pixel sizes in game logic.
- **Time-based movement.** Use the `dt` (seconds) passed into `update`, not frame counts, so gameplay stays consistent across refresh rates.
- **Difficulty is data-driven.** New tuning values go in the `DIFFICULTIES` table rather than as magic numbers in logic.
- **Persisted settings use `localStorage`** under the `skyfighter.*` keys. Wrap new reads/writes so the game still works if storage is unavailable (private mode, blocked storage).
- **Accessibility:** respect the reduced-motion setting (`reducedMotion`, `body.reduced-motion`) when adding screen shake or flashes, and announce important state changes through `announce()` (the `srLive` region).
- **Mobile:** the game supports touch via on-screen joystick, fire, and bomb controls. Any new control must work with touch as well as keyboard and mouse. Keep `touch-action`/`preventDefault` behavior consistent with the existing handlers.
- **Preserve the existing code style:** 2-space indentation, single quotes in JS, `const`/`let` (no `var`), arrow functions for callbacks.

## Controls (for reference when changing input)

- Move: arrow keys / WASD, mouse position over the canvas (steering), or the touch joystick (drag left side).
- Fire: hold Space, hold left mouse on the canvas, or hold the FIRE button.
- Bomb: `X` or Shift, or the BOMB button.
- Pause: `P` or `Escape`.

## Verifying changes

There is no automated test or lint setup. After changing gameplay or rendering code:

1. Load `index.html` in a browser and start a game.
2. Exercise the changed path (e.g., a new weapon, boss pattern, or HUD element), including game over and restart.
3. Check the browser console for errors.
4. For layout or input changes, check both a desktop viewport and a phone-sized viewport.

If you add a test harness or tooling, document the command here.

## Git

- Development branch for this work: `claude/gifted-tesla-l8x5he`.
- Commit messages should describe the change concisely; do not open pull requests unless asked.
