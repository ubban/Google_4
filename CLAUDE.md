# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-em-up built as a single-page HTML5 canvas app.

| Path | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (`<style>`, ~lines 10–362), canvas element, and JavaScript (`<script>`, ~lines 422–1668). |
| `README.md` | Minimal project readme (title only). |
| `CLAUDE.md` | This file. |

There is no build step, package manager, bundler, test suite, linter, or CI configuration. Do not add one unless asked.

## Running the game

- Open `index.html` directly in a browser, or serve the directory with any static file server.
- No install step is required.

## Code layout inside `index.html`

The game script is one IIFE (`(function () { 'use strict'; ... })();`). Everything is private to that closure; nothing is exported to `window`.

Key sections, roughly in source order:

- **DOM references**: `const` lookups by element id at the top of the script (`canvas`, `overlay`, HUD elements, touch controls, boss bar).
- **Persistence keys**: `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED`, all prefixed `skyfighter.`.
- **Tuning data** (plain objects/arrays, the easiest place to rebalance):
  - `DIFFICULTIES`: spawn rates, enemy speed and shooting chance, starting lives and bombs, boss HP multiplier per difficulty (`easy` / `normal` / `hard`).
  - `KILLS_PER_STAGE`: kills needed to advance a stage.
  - `THEMES`: six sky palettes cycled per stage.
  - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), `tank` (multi-hit); each has size, HP, speed multiplier, colours, score value and `minStage`.
  - `BOSSES`: six bosses (VANGUARD → TITAN) with colours and HP multipliers.
  - `BOSS_PATTERNS`: bullet-pattern generators (radial, aimed spread, columns, spiral, cross, homing, double ring).
- **Audio**: `ensureAudio()` lazily creates the Web Audio context (must follow a user gesture). `beep()` and `noiseBurst()` are the synth primitives; `sfx` holds named effects.
- **Rendering**: `drawPlane`, `drawBossShip`, `drawClouds`, and `draw()`. Parallax clouds and sun glow are drawn every frame.
- **Gameplay**: `resetGame`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `fireWeapon` (Vulcan/Laser, 3 levels), `useBomb`, `applyPowerUp`, `updateBoss`, `killBoss`, `loseLife`, `endGame`, `togglePause`, `addScore` / `breakChain` (kill-chain multiplier).
- **Main loop**: `update(dt)` then `draw()` inside `loop(now)`, driven by `requestAnimationFrame`. `dt` is clamped to 50 ms.
- **Input**: keyboard (`window` keydown/keyup), mouse on the canvas, and touch controls (joystick plus fire and bomb buttons). Input is recorded in `keys[]`, `firing`, and the mouse/joystick state.

## Controls (for reference when changing input)

- Move: Arrow keys or `WASD`
- Fire: `Space` (hold) or the Fire button / mouse button
- Bomb: `X` or either `Shift`, or the Bomb button
- Pause: `P` or `Escape`
- Touch: joystick on the left, fire and bomb buttons on the right

## Persistence

`localStorage` is the only storage. Keys:

- `skyfighter.bestScore`: best score (number)
- `skyfighter.muted`: `'1'` or `'0'`
- `skyfighter.difficulty`: `easy` / `normal` / `hard`
- `skyfighter.reducedMotion`: `'1'` or `'0'`. If unset, it follows `prefers-reduced-motion`.

Note that the current code reads and writes these without a try/catch. If you touch those lines, consider wrapping them, because `localStorage` can throw in some privacy modes.

## Conventions

- Keep the project a single self-contained `index.html` unless there is a clear reason to split it. Don't introduce frameworks or external CDN dependencies for the game.
- Keep new tuning values in the existing data objects (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, etc.) rather than hard-coding magic numbers in update logic.
- Match the existing style: two-space indentation, single quotes in JS, `const` by default, arrow functions for callbacks, and short section-level helper functions.
- Respect the `reduced-motion` setting when adding screen shake, flashes, or other motion effects. Existing effects (`screenShake`, `flashHit`, `flashBomb`) show the pattern.
- Keep accessibility hooks working: announcements go through `announce()` into the `srLive` live region.
- Keep the layout working on phones (touch controls, `resize()` handles the 480×720 base canvas scaling).

## Verifying changes

Nothing is automated. After a change:

1. Open `index.html` in a browser and start a game.
2. Check the affected path manually: movement, firing, bombs, pause, difficulty switch, boss fight, game over, and best-score persistence after reload.
3. Check the touch controls with browser device emulation if the change touches input or layout.
4. Check the browser console for errors.

## Git workflow

- Develop on the branch assigned to the session (currently `claude/gifted-tesla-peznrt`). Do not push to other branches without explicit permission.
- Do not open a pull request unless explicitly asked.
- Commit messages should be short imperative summaries, with a body for anything non-trivial.
