# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a single-file browser game, **Sky Fighter** — a Raiden-style vertical shoot-'em-up.

- `index.html` — the entire game: markup, CSS (`<style>`, starts ~line 10), canvas element (~line 363), and one inline `<script>` (~line 422) wrapped in an IIFE with `'use strict'`.
- `README.md` — placeholder; contains no real project documentation yet.

There is no build step, no package manager, no bundler, no test suite, and no dependencies. Nothing needs to be installed.

## Running and verifying

- Open `index.html` directly in a browser, or serve the folder with any static server (e.g. `python3 -m http.server`).
- Verify changes by playing the game in a browser. Check at least: start, shooting, a bomb, pause/resume, game over, and best-score persistence.
- Test touch controls with a touch-enabled or emulated device when touching the joystick, fire, or bomb code.

## Code layout inside `index.html`

The script is organized roughly in this order:

1. **DOM references** — `getElementById` lookups at the top of the IIFE.
2. **Storage keys** — `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Changing a key orphans saved player data, so treat them as stable.
3. **Tuning tables** — `DIFFICULTIES` (spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`. Balance changes usually belong here.
4. **Audio** — `ensureAudio`, `beep`, `noiseBurst`, and sound effect helpers. Audio is built with the Web Audio API and is created lazily on the first user gesture.
5. **Input** — keyboard (`keys[e.code]`; arrows/WASD move, Space fires, `KeyX`/Shift bombs, `KeyP`/Escape pauses), a virtual joystick and buttons for touch, and mouse/pointer via `canvasPointFromEvent`.
6. **Layout** — `resize()` scales a fixed `BASE_W × BASE_H` (480 × 720) logical canvas to the window.
7. **Game state** — `resetGame()` initializes the state; `update(dt)` advances the simulation; `applyPowerUp`, `fireWeapon`, `useBomb`, `updateBoss`, and the boss pattern functions (`BOSS_PATTERNS`) define combat.
8. **Rendering** — `draw()` and helpers (`drawPlane`, `drawBossShip`, `drawClouds`). Rendering reads state and should not mutate it.
9. **Main loop** — `loop(now)` clamps `dt` to 0.05 s, calls `trackPerf`, then `update` and `draw` while the game is running and not paused.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Don't add a build step or external dependencies without a clear reason.
- Keep the code in the existing style: `const`/`let`, arrow callbacks, 2-space indentation, single quotes in JS.
- Frame-rate-dependent movement should multiply by `dt`, since the loop uses variable timing.
- Respect the reduced-motion setting (`reducedMotion`) when adding screen shake, flashes, or other motion effects.
- Keep accessibility hooks working: `announce()` feeds the `srLive` live region, and overlays and buttons keep their labels.
- Use `localStorage` only through the existing `skyfighter.*` keys, and wrap reads and writes so the game still works when storage is unavailable.

## Git

- Development branch for this work: `claude/gifted-tesla-4oxekm`. Push there with `git push -u origin claude/gifted-tesla-4oxekm`.
- Commit messages should be short and imperative, describing the gameplay or code change.
