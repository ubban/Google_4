# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small, dependency-free browser game, **Sky Fighter**: a Raiden-style vertical shoot-em-up rendered on a 2D canvas. The whole game lives in one self-contained file, `index.html` (about 1,670 lines: inline `<style>`, markup, and one inline `<script>` IIFE). `README.md` is a placeholder with no setup instructions.

There is no build step, no package manager, no bundler, and no test suite.

## Running it

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`) and visit it.
- There are no install, build, lint, or test commands to run.

## Code layout (`index.html`)

- **Markup and CSS** (roughly lines 1–421): HUD elements (score, best, multiplier, weapon, hearts, bombs, boss bar), overlay/menu, touch controls (joystick, fire, bomb), and themed styles.
- **Script** (starts ~line 422): a single `(function () { 'use strict'; ... })()` IIFE. Nothing is exposed on `window`, so keep new code inside the IIFE.
  - **DOM references**: fetched once at the top with `getElementById` / `querySelectorAll`.
  - **Tuning constants**: `DIFFICULTIES` (spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses with colors and HP multiplier), and `BOSS_PATTERNS` (bullet-pattern functions).
  - **Persistence**: `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Every access should be guarded, because storage can be unavailable (private mode, blocked site data).
  - **Audio**: a Web Audio synth (`beep`, `noiseBurst`, and named effects in the `sfx` object). `ensureAudio()` must run from a user gesture before sound plays.
  - **Game state and logic**: `resetGame`, `update(dt)`, `spawnEnemy` / `spawnBoss`, `fireWeapon`, `applyPowerUp`, `useBomb`, `updateBoss`, `killBoss`, `loseLife`, `endGame`, `togglePause`.
  - **Rendering**: `draw()` with helpers `drawPlane`, `drawBossShip`, `drawClouds`.
  - **Main loop**: `loop(now)` uses `requestAnimationFrame`, clamps `dt` to 0.05 s, and calls `update` and `draw` only while running and not paused.
  - **Input**: keyboard (`keys` map), mouse (`canvasPointFromEvent`), and touch (joystick and buttons). Fire is held via `firing`.
- Logical coordinates are `BASE_W` × `BASE_H` (480 × 720). `resize()` scales the canvas to fit the viewport, so keep game-space coordinates in that frame.

## Conventions

- Plain ES2015+ JavaScript, `const`/`let`, arrow functions, and no frameworks or external dependencies. Do not add a dependency or build tool unless the user asks for one.
- Keep everything in `index.html` unless there is a clear reason to split it. If you do split it, update this file.
- Balance changes belong in the constant tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`), not scattered as magic numbers.
- Accessibility features are part of the game: reduced-motion toggle (`reducedMotion`), `srLive` live-region announcements via `announce()`, and keyboard + touch controls. Preserve them when changing related code.
- Keep the game playable at phone width. Touch controls are shown only when `isTouchDevice` is true (the `#touchControls.enabled` class).

## Verification

Since there are no automated tests, verify changes by loading the page in a browser and playing through the affected behavior (start, shoot, bomb, pause, stage change, boss fight, game over, and the best-score update). Also check the browser console for errors. For UI or gameplay changes, a headless browser screenshot or a scripted play session is a reasonable check.

## Git

- Develop on the branch assigned for the session. Do not push to other branches without explicit permission.
- Commit only when asked. Do not open a pull request unless asked.
