# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a small, dependency-free static web project. Its main deliverable is **Sky Fighter**, a Raiden-style vertical shoot-'em-up built as a single self-contained HTML5 canvas page.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: inline `<style>`, markup, and one IIFE-wrapped `<script>` (~1,670 lines). |
| `README.md` | Minimal project readme. |
| `CLAUDE.md` | This file. |

There is no build step, package manager, bundler, test suite, or linter. Nothing needs to be installed.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests. Verify changes by loading the page and playing: check the title/overlay, a full run through at least one stage transition, the boss fight, pause/resume, bomb use, game over, and the best-score persistence across reloads.
- For mobile-related changes, test with touch emulation (joystick drag on the left, FIRE and BOMB buttons on the right).
- If you have a headless browser available, a quick smoke test is: load the page, confirm there are no console errors, and click `#startBtn`.

## Architecture of `index.html`

The script is a single `(function () { 'use strict'; ... })();` closure. Everything is module-private; do not add globals. Sections, in source order:

1. **DOM references**: `const` lookups by id (HUD, overlay, touch controls, boss bar, buttons).
2. **Storage keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Changing a key's name orphans players' saved data; avoid it unless intended.
3. **Adaptive performance**: `trackPerf` samples frame time and steps a `quality` level (0 full, 1 medium, 2 low) to reduce effects on slow devices.
4. **Tuning tables**: `DIFFICULTIES` (spawn rates, enemy shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six sky palettes cycled per stage), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), `BOSSES` (six bosses, each with colors and an `hpMul`).
5. **Audio**: a Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`, and an `sfx` object). There are no audio files. Audio starts only after a user gesture.
6. **Input**: keyboard (`keys` map keyed by `e.code`), mouse steering and click-to-fire on the canvas, and touch joystick plus FIRE/BOMB buttons on touch devices.
7. **Game state and logic**: `resetGame`, `update(dt)` (movement, firing, collisions, spawning, scoring), `useBomb`, `fireWeapon`, `applyPowerUp`, `loseLife`, `endGame`, `togglePause`.
8. **Bosses**: `spawnBoss`, `updateBoss`, `killBoss`, and the `BOSS_PATTERNS` array of bullet patterns (radial, aimed spread, columns, spiral, cross, homing, double ring).
9. **Rendering**: `draw()` plus helpers `drawPlane`, `drawBossShip`, `drawClouds`, and particle/explosion routines. Rendering is drawn each frame after `update(dt)`.
10. **Main loop**: `loop(now)` caps `dt` at 0.05 s, runs `update` and `draw` only when running and not paused, and calls `requestAnimationFrame`.

### Game rules to preserve

- **Controls**: Mouse move steers, click fires. Arrows/WASD move. Space fires. X or Shift uses a bomb. P or Esc pauses. Touch: drag left to fly, tap FIRE, tap BOMB. The on-screen hint in `#controlsHint` documents these; keep it in sync with any input change.
- **Weapons**: Two weapon types, `vulcan` and `laser`, each with 3 power levels. A weapon power-up raises the level; past level 3 it switches weapon and resets to level 1.
- **Power-ups** (`maybeSpawnPowerUp`): `life` (6%), `bomb` (8%), `weapon` (20%) chance per drop roll.
- **Bombs**: the starting count comes from `DIFFICULTIES[...].bombs`; power-ups can add more up to the max. A bomb clears the screen and damages bosses.
- **Scoring**: kill-chain multiplier (`addScore`, `breakChain`) with combo popups.
- **Stages**: after `KILLS_PER_STAGE` (18) kills a boss spawns (`spawnBoss`). Defeating it (`killBoss`, +500 score) increments `stage`, resets `stageKills`, and the theme cycles through `THEMES[(stage - 1) % THEMES.length]`.

## Conventions

- **Single file**: keep the game in `index.html` unless the user asks for a split. Do not introduce a build tool, framework, or CDN dependency without explicit approval.
- **Style**: match the existing code: 2-space indentation, single quotes, `const`/`let`, arrow functions for callbacks, and `UPPER_SNAKE_CASE` for tuning tables.
- **Section comments**: group new code under the existing `// ---------- Name ----------` headers, or add a new one in the same format.
- **Tuning values**: put new magic numbers in the relevant tuning table (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`) rather than inlining them.
- **Accessibility**: respect `reducedMotion`. It suppresses hit/bomb flashes, and `screenShake` is scaled down (and capped in duration). Keep the `#srLive` announcements working for important state changes.
- **Performance**: avoid allocations in the per-frame path. Gate expensive effects (e.g. `ctx.shadowBlur`, glows, boss bullet counts) on the existing `quality` level.

## Git workflow

- Develop on the branch specified for the session (currently `claude/gifted-tesla-p9d15o`). Do not push to other branches without permission.
- Commit messages: short imperative summary line, followed by a body explaining the why when it is not obvious.
- Do not create pull requests unless explicitly asked.

## Known gaps

- No automated tests, linting, or CI.
- `README.md` is a placeholder and has no setup or description. Update it when the project's purpose becomes public-facing.
