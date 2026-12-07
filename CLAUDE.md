# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-em-up built as a single-page HTML5 canvas game.

- `index.html` is the entire game: inline `<style>`, the markup/HUD/overlays, and one inline `<script>` IIFE (`'use strict'`) containing all game logic, rendering, audio, and input.
- `README.md` is a placeholder and has no setup instructions.
- There is no build step, package manager, test suite, linter, or formatter. Do not invent `npm` or test commands. To run the game, open `index.html` in a browser (or serve the directory with any static server).

## Code layout (inside `index.html`)

The script is organized by `// ----------` section comments and top-level `const`/`function` declarations. Key areas:

- **DOM references and storage keys**: `STORAGE_*` constants (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`).
- **Adaptive performance**: `trackPerf` lowers render quality (`quality` 0–2) when frame time is poor.
- **Tuning data**: `DIFFICULTIES` (easy/normal/hard), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six boss designs).
- **Audio**: `ensureAudio`, `beep`, `noiseBurst` (Web Audio, created lazily on user gesture).
- **HUD and feedback**: hearts/bombs rendering, hit flash, combo pops, stage banner, screen shake.
- **Input**: keyboard (`keys` map), mouse steering and click-to-fire on the canvas, touch joystick and FIRE/BOMB buttons.
- **Game state**: `resetGame`, `resize` (fixed `BASE_W` 480 × `BASE_H` 720 logical canvas, scaled to fit).
- **Simulation**: `update(dt)`, spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), weapons (`fireWeapon`, weapon levels), bombs (`useBomb`), scoring and kill chain (`addScore`, `breakChain`), power-ups (`applyPowerUp`).
- **Boss AI**: `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring) driven by `updateBoss`; `killBoss`.
- **Lifecycle**: `loseLife`, `endGame`, `togglePause`.
- **Rendering**: `draw()`, `drawPlane`, `drawBossShip`, `drawClouds`, called from `loop(now)` via `requestAnimationFrame`.

## Controls (for reference when testing)

- Mouse: move to steer, click to fire.
- Keyboard: Arrows or WASD to move, Space to fire, X or Shift for bomb, P or Esc to pause.
- Touch: drag left zone to fly, tap FIRE, tap BOMB.

## Conventions

- Keep the game as a single self-contained `index.html` unless the user asks to split it. Do not add external dependencies or CDN links without a reason.
- Match the existing style: 2-space indentation, `const`/`let`, arrow functions for callbacks, short section comments with `// ----------`.
- Tuning values live in the data tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`). Prefer adjusting those over hard-coding new magic numbers into logic.
- Persisted state goes through the `skyfighter.*` localStorage keys. Read and write them with the existing `STORAGE_*` constants and keep the `'1'`/`'0'` encoding for booleans.
- Respect accessibility hooks already in place: the `reduced-motion` body class, the `srLive` live region for announcements (use `announce()`), and the `prefers-reduced-motion` default.
- Keep the layout working on phones: the viewport meta, touch controls, and `touch-action` handling are intentional.

## Working in this repo

- Before editing, read the relevant section of `index.html`. The file is about 1,650 lines, so search with `grep` for the function or constant you need rather than reading it all.
- Verify changes by loading the game in a browser and playing through the affected path (start, the changed mechanic, game over, and restart). There are no automated checks to rely on.
- Keep commits focused. Git branch rules for this session are set by the session configuration, not by this file.
