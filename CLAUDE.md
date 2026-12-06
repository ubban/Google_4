# CLAUDE.md

Guidance for working in this repository.

## Project overview

Google_4 is a small, dependency-free browser game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The entire game lives in one file, `index.html`, with CSS in a `<style>` block (roughly lines 10–360), markup in the body (roughly lines 362–421), and the game logic in one inline `<script>` IIFE (roughly lines 422–1669).

There is no build step, package manager, test suite, or linter. Open `index.html` in a browser to run it.

## Repository layout

- `index.html`: the whole game (markup, styles, and script).
- `README.md`: minimal; currently only a title line.
- `CLAUDE.md`: this file.

## Running and verifying

- Run: open `index.html` directly in a modern browser, or serve the directory with any static server.
- There are no automated tests. Verify changes by playing the game in a browser: start a run, check movement, firing, bombs, pause, stage transitions, boss fights, game over, and the mobile touch controls where relevant.
- Watch the browser console for errors after any change to the script.

## Code architecture (inside `index.html`)

The script is a single `(function () { 'use strict'; ... })();` closure. Nothing is exposed on `window`, so keep new code inside the closure.

Key sections, in source order:

- **DOM refs**: cached `getElementById` lookups at the top of the script.
- **Persistence keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` in `localStorage`.
- **Adaptive quality**: `trackPerf` samples frame times and steps a `quality` level (0 full, 1 medium, 2 low) to keep the frame rate up.
- **Tuning tables**:
  - `DIFFICULTIES` (easy / normal / hard): spawn rates, enemy speed, shot chance, starting lives and bombs, boss HP multiplier.
  - `THEMES`: sky gradients and cloud colors, cycled per stage.
  - `ENEMY_TYPES`: `grunt`, `interceptor` (weaves), `tank` (high HP). Each has a `minStage` gate.
  - `BOSSES`: six bosses with colors and an `hpMul`.
  - `KILLS_PER_STAGE` (18) controls stage progression.
- **Audio**: a lazily created `AudioContext` (`ensureAudio`) with `beep` and `noiseBurst` helpers. Audio starts only after a user gesture.
- **Input**: keyboard (`keys[e.code]`), mouse/pointer steering, and touch joystick plus FIRE and BOMB buttons. Keyboard and joystick take priority when active.
- **Game state and loop**: `resetGame`, `update(dt)`, `draw()`, and `loop(now)` driven by `requestAnimationFrame`. `dt` is clamped to 50 ms.
- **Weapons and bombs**: `fireWeapon`, `applyPowerUp`, `useBomb`.
- **Bosses**: `BOSS_PATTERNS` is an array of bullet-pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring). `updateBoss` and `killBoss` drive them.
- **Lifecycle**: `loseLife`, `endGame`, `togglePause`.
- **Rendering**: `drawPlane`, `drawBossShip`, `drawClouds`, and `draw()`. Drawing is plain Canvas 2D.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split it. Do not add a build system or dependencies without asking.
- Use `const` and `let`, arrow functions, and the existing style: two-space indentation, single quotes in JS.
- Put new tuning values in the existing tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding magic numbers in logic.
- Honor the reduced-motion setting: effects such as `screenShake`, flashes, and pulses should respect `reducedMotion`.
- Keep accessibility hooks working. Announcements go through `announce()` into the `srLive` live region, and controls need labels.
- Wrap `localStorage` access carefully. Storage can be unavailable (private windows, blocked site data), so keep the game working without it.
- Keep the game usable on touch devices: the touch joystick and FIRE/BOMB buttons are the mobile controls, and the canvas is sized by `resize()`.

## Git

- Develop on the branch assigned for this work (currently `claude/gifted-tesla-j2tp5i`). Do not push to other branches without explicit permission.
- Commit only when asked. Do not open pull requests unless explicitly requested.
