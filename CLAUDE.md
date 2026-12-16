# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single self-contained HTML5 canvas page.

- `index.html` — the entire game: markup, CSS, and one inline `<script>` (an IIFE). ~1,670 lines.
- `README.md` — minimal; only a title line.

There is no build system, package manager, bundler, test suite, or linter. Nothing needs to be installed.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`) and visit it. Verify changes by playing in a browser; there are no automated tests to run.

## Code layout (inside `index.html`)

- **Markup/CSS**: `<style>` block near the top, then the HUD and overlay elements, the `<canvas id="gameCanvas">`, and touch controls (`#touchControls`, `#moveZone` joystick, `#fireBtn`, `#bombBtn`).
- **Script**: a single `(function () { 'use strict'; ... })()` IIFE. All state is closure-scoped; nothing is exposed on `window`.
- **Persistence**: `localStorage` keys prefixed `skyfighter.` — `bestScore`, `muted`, `difficulty`, `reducedMotion`. Reads/writes are not wrapped in try/catch; keep that in mind if you touch them.
- **Tuning**: `DIFFICULTIES` (spawn rates, enemy speed/fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), and `BOSS_PATTERNS` (boss attack patterns, indexed by boss design).
- **Core loop**: `update(dt)` advances game state; `draw()` renders; `loop(now)` drives both via `requestAnimationFrame`.
- **Gameplay helpers**: `spawnEnemy`, `spawnBoss`, `fireWeapon`, `useBomb`, `applyPowerUp`, `updateBoss`, `killBoss`, `loseLife`, `endGame`, `togglePause`, `resetGame`.
- **Audio**: lazily created `AudioContext` via `ensureAudio()`; sound effects are synthesized with `beep()` and `noiseBurst()`. Audio starts only after a user gesture.
- **Accessibility**: `announce()` writes to the `#srLive` live region; a reduced-motion toggle gates screen shake and similar effects.

## Controls

- Keyboard: `Space` fires; `KeyX`/`Shift` drops a bomb; `KeyP`/`Escape` pauses.
- Touch: joystick for movement, fire and bomb buttons.
- Mute, motion-reduction, and pause buttons are in the HUD.

## Conventions

- Keep the game as a single file unless the user asks for a split. Don't introduce a build step or external dependencies without a clear reason.
- Stay in the existing style: `const`/`let`, arrow functions for callbacks, 2-space indentation, single quotes in JS.
- Tune balance through the `DIFFICULTIES`, `BOSS_PATTERNS`, and related constants rather than hard-coding numbers in logic.
- Anything that plays sound must go through `ensureAudio()` and respect `muted`.
- Anything with screen shake or flashing must respect `reducedMotion`.
- Touch and keyboard paths should both keep working; test both when changing input code.

## Git

- Develop on the branch named by the environment (currently `claude/gifted-tesla-tsimqe`). Don't push to other branches without explicit permission.
- Commit messages should describe the gameplay or code change concisely in the imperative mood.
