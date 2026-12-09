# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

**Sky Fighter** is a Raiden-style vertical shoot-em-up, implemented as a single self-contained HTML5 canvas page. The whole game lives in `index.html`: markup, CSS, and JavaScript. `README.md` is a placeholder.

There is no build step, package manager, bundler, test suite, or linter. Do not add one unless asked.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server, for example `python3 -m http.server`. No dependencies need to be installed.

## File layout

- `index.html` (~1670 lines)
  - Lines ~10–359: inline `<style>` (HUD pills, glassmorphic overlay card, touch controls, responsive rules, reduced-motion styles).
  - Lines ~361–421: DOM markup (canvas `#gameCanvas`, HUD elements, overlay, touch controls, mute/motion/pause buttons, a hidden `#srLive` aria-live region).
  - Lines ~422–1668: one IIFE containing all game code, in `'use strict'` mode. Nothing is exported and no globals are defined.

## Code structure inside the script

Everything sits in one IIFE. Rough sections, in file order:

1. **DOM references and constants**: element lookups, `STORAGE_*` keys, `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses with HP multipliers).
2. **Persistence and settings**: best score, mute, difficulty, and reduced motion are read from and written to `localStorage`.
3. **Adaptive performance**: `trackPerf` samples frame times and steps a `quality` level (0–2) up or down.
4. **Audio**: a lazily created `AudioContext` (`ensureAudio`), with `beep`, `noiseBurst`, and an `sfx` object. Audio is created only after a user gesture.
5. **HUD and feedback**: hearts, bombs, combo pops, stage banners, screen shake, hit and bomb flashes.
6. **Input**: keyboard (arrows and WASD to move, Space to fire, X or Shift for bomb, P or Escape to pause), pointer and mouse on the canvas, and touch joystick plus fire and bomb buttons.
7. **Game state**: `resetGame()` initialises the module-level `let` variables (`player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`, `boss`, and others).
8. **Rendering helpers**: `drawPlane`, `drawBossShip`, `drawClouds`.
9. **Spawning and combat**: `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `fireWeapon`, `useBomb`, `addScore`/`breakChain` for the kill-chain multiplier, `applyPowerUp`.
10. **Boss patterns**: `BOSS_PATTERNS` is an array of bullet-pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring). `updateBoss` and `killBoss` drive them.
11. **Flow control**: `loseLife`, `endGame`, `togglePause`.
12. **Main loop**: `update(dt)`, then `draw()`, then `loop(now)` driven by `requestAnimationFrame`. The start button handler is at the end of the file.

## Conventions

- **Keep it one file.** New code goes in `index.html`, inside the existing IIFE, unless the user asks for a split.
- **Match the existing style**: two-space indentation, single quotes in JS, `const` by default, module-level `let` for mutable game state, and `// ---------- Section ----------` banners between sections.
- **Time-based updates**: `update(dt)` takes a delta time in seconds. Scale movement and timers by `dt` rather than per frame.
- **Difficulty**: tune values in the `DIFFICULTIES` table, not inline. Per-enemy and per-boss numbers belong in `ENEMY_TYPES` and `BOSSES`.
- **Storage keys** are namespaced `skyfighter.*`. Keep that prefix for any new key.
- **Accessibility**: respect the `reducedMotion` flag (it adds the `reduced-motion` body class and gates screen shake and similar effects). Announce important state changes through `announce()` so they reach `#srLive`.
- **Mobile**: keep touch controls working. The canvas is scaled to a `BASE_W` × `BASE_H` (480 × 720) logical size in `resize()`.

## Known caveats

- `localStorage` reads and writes at startup and on setting changes are not wrapped in `try/catch`. In browsers with storage blocked (some private modes or strict site settings), the script can throw before the game starts. If you touch that code, guard the accesses.
- The game loop, audio, and input are all in one closure with no module boundaries. Change one section with care, and check the others for shared state.
- There is no automated test coverage. Verify changes by playing the game in a browser: start, fire, use a bomb, collect a power-up, reach a stage boss, pause and resume, and check the game-over screen and the saved best score. Also check the mobile layout at phone width.

## Git

- Develop on the branch assigned to the session. Do not push to other branches without permission.
- Commit only when asked. Do not open pull requests unless asked.
