# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-em-up built as a single self-contained HTML5 canvas page.

- `index.html` — the whole game: markup, CSS (`<style>`, ~lines 10–362), and JavaScript (`<script>`, ~lines 422 onward). There is no build step, bundler, or package manager.
- `README.md` — minimal placeholder.

There is no test suite, linter, or CI configuration in the repo.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`) and visit it. No install step is needed.

For verification, load the page in a browser and exercise it. Pure-JS logic can be checked by reading it, since the game runs inside an IIFE and exposes no globals.

## Code structure (inside `index.html`)

The script is one IIFE (`(function () { 'use strict'; ... })()`). Key areas, in file order:

- **Persistence keys** — `STORAGE_*` constants (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`). Every `localStorage` access should stay defensive, since storage may be unavailable.
- **Adaptive performance** — `trackPerf` drops the `quality` level (0 full / 1 medium / 2 low) when frame times are slow.
- **Config tables** — `DIFFICULTIES`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses), `KILLS_PER_STAGE`.
- **Audio** — `ensureAudio`, `beep`, `noiseBurst`, and the `EXPLODE_SFX` mapping. Audio is created lazily on the first user gesture.
- **HUD and feedback** — `renderHearts`, `renderBombs`, `flashHit`, `showComboPop`, `showStageBanner`, `screenShake`. Screen shake and flash respect reduced-motion.
- **Input** — keyboard (`keys[e.code]`), touch joystick and fire/bomb buttons, and mouse/canvas pointer. Keys: arrows/WASD move, Space fires, X/Shift bomb, P/Escape pause.
- **Game state** — `resetGame`, `update(dt)`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `applyPowerUp`, `addScore`/`breakChain` (kill-chain multiplier), `useBomb`, `fireWeapon`, `loseLife`, `endGame`, `togglePause`.
- **Boss patterns** — `BOSS_PATTERNS` and the `fire*` helpers (radial, spread, columns, spiral, cross, homing, double ring) driven by `updateBoss`.
- **Rendering** — `resize` (scales a `480×720` logical canvas), `drawPlane`, `drawBossShip`, `drawClouds`, `draw()`.
- **Main loop** — `loop(now)` via `requestAnimationFrame`.

Gameplay numbers (spawn rates, lives, bombs, boss HP multipliers, scores) live in the config tables at the top of the script. Prefer tuning there over hardcoding values in logic.

## Conventions

- Keep the game in a single file unless the user asks for a split. Do not introduce a build system, framework, or external dependencies without a clear reason.
- Stay within the existing style: `const`/`let`, arrow functions for callbacks, two-space indentation, single quotes in JS.
- Preserve the accessibility hooks: the `announce()` live region for screen readers, the reduced-motion toggle and `prefers-reduced-motion` default, and the ARIA/label attributes on HUD controls.
- Preserve mobile support: touch controls must keep working alongside keyboard and mouse input.
- When changing rendering or update logic, keep `update(dt)` frame-rate independent (it takes a delta time).

## Git workflow

- Develop on the branch `claude/gifted-tesla-264dsz`. Push with `git push -u origin <branch>`.
- Do not open a pull request unless the user explicitly asks for one.
- Commit messages should describe the gameplay or code change concisely, with a short body for larger changes.
