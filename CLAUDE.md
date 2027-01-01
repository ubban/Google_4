# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a single-page HTML5 canvas game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up. Everything lives in one file, `index.html` (~1,670 lines): inline CSS in `<style>`, markup in `<body>`, and one inline `<script>` wrapped in an IIFE with `'use strict'`.

Other files:
- `README.md` — a one-line placeholder; no real project docs.
- No build system, package manager, test suite, linter, or CI configuration exists.

## Running and testing

- There is no build step. Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests. Verify changes by playing the game in a browser, covering at least: start, firing, bombs, pause (P/Esc), a stage transition, a boss fight, game over, and the mobile touch controls when relevant.
- Do not add dependencies, a bundler, or a framework unless the user asks for it. The project is deliberately dependency-free.

## Architecture of `index.html`

**Markup and styles**
- A `<canvas id="gameCanvas">` renders the playfield at a fixed logical size (`BASE_W = 480`, `BASE_H = 720`), scaled to fit by `resize()`.
- HUD elements (score, best, multiplier, weapon, hearts, bombs, boss bar, stage banner, combo pop) and the start/game-over overlay are plain DOM elements positioned over the canvas.
- Touch controls (`#touchControls`, joystick, FIRE and BOMB buttons) are shown only when `isTouchDevice` is true.
- A live region (`#srLive`) announces important events through `announce()` for screen readers.

**Script sections (in order)**
1. DOM lookups and constants: `STORAGE_*` keys, `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`.
2. Persistence and settings: best score, mute, difficulty, and reduced-motion are saved to `localStorage` under keys prefixed `skyfighter.`.
3. Adaptive quality: `trackPerf()` samples frame times and steps a `quality` level (0–2) up or down to hold frame rate.
4. Audio: a lazily created `AudioContext` (`ensureAudio()`), with `beep()` and `noiseBurst()` helpers and a named `sfx` table. Audio starts only after a user gesture.
5. HUD and feedback helpers: hearts, bombs, hit flash, combo pop, stage banner, screen shake.
6. Input: keyboard (`keys` map, `firing`), touch joystick and buttons, and mouse steering and firing on the canvas.
7. Game state: `resetGame()` initializes state. `update(dt)` advances the simulation each frame, including spawning, collisions, and power-ups. `spawnEnemy()`, `spawnBoss()`, `maybeSpawnPowerUp()`, and `spawnExplosion()` create entities.
8. Weapons and bombs: `fireWeapon()` (Vulcan/Laser, 3 power levels), `useBomb()`, and `applyPowerUp()`.
9. Bosses: `BOSS_PATTERNS` is a list of bullet-pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring). `updateBoss()` cycles through them; `killBoss()` advances the stage.
10. Lifecycle: `loseLife()`, `endGame()` (updates best score), `togglePause()`.
11. Rendering: `draw()` and its helpers (`drawPlane`, `drawBossShip`, `drawClouds`). Rendering reads state and does not change it.
12. Main loop: `loop(now)` clamps `dt` to 0.05 s, calls `trackPerf`, then `update` and `draw` while running and not paused.

**Game rules worth knowing**
- Difficulty (`easy` / `normal` / `hard`) sets spawn rate, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier.
- Enemies: `grunt` (stage 1+), `interceptor` (stage 1+, weaves), `tank` (stage 2+, 4 HP).
- Stages advance after `KILLS_PER_STAGE` (18) kills and end in a boss. Boss HP is `70 + stage × 35`, scaled by the boss's and difficulty's multipliers. Bosses cycle through `BOSSES` and `THEMES`.
- Score has a kill-chain multiplier that `breakChain()` resets.

## Conventions

- Keep the single-file structure. New code goes in the existing inline `<script>` and `<style>` blocks, not in new files, unless the user asks otherwise.
- Stay within the IIFE and its `'use strict'` mode. Don't introduce globals.
- Follow the existing naming: `camelCase` for functions and variables, `UPPER_SNAKE_CASE` for constants and tables, and `STORAGE_*` for `localStorage` keys, prefixed `skyfighter.`.
- When adding a new difficulty, enemy, boss, or theme, extend the matching constant table rather than adding special cases in the update or draw code.
- Preserve accessibility: keep `announce()` calls for important state changes, and honor `reducedMotion` for any new screen-shake, flash, or particle effect.
- Keep the game loop frame-rate independent: scale movement and timers by `dt`.
- Keep touch and keyboard inputs in parity when adding a new action.
- Make the smallest change that does the job. Don't refactor unrelated parts of `index.html` while making a feature or fix.

## Git

- Development happens on `claude/gifted-tesla-rmvysb`. `main` is the default branch.
- Write clear commit messages that describe the gameplay or code change.
