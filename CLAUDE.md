# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. It is a single self-contained file:

- `index.html` (~1,670 lines): all markup, CSS (`<style>`), and game logic (one inline `<script>` wrapped in an IIFE, `'use strict'`).
- `README.md`: one-line project title.

There is no build step, no package manager, no bundler, no test suite, and no linter configured. Keep it that way unless the user asks otherwise.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests. Verify gameplay changes by running the page and playing through the affected path (start, fire, bomb, power-ups, boss, game over, pause/resume, difficulty change, mute, reduced-motion toggle).
- For visual or layout changes, check both a desktop viewport and a phone-sized viewport, since touch controls appear on small screens.

## Code layout inside `index.html`

The script is organized in roughly this order. Search for the function names rather than relying on line numbers, which will drift.

1. **DOM references**: `document.getElementById` lookups at the top of the IIFE.
2. **Persistence keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` in `localStorage`.
3. **Adaptive performance**: `trackPerf` lowers or raises a `quality` level (0 full, 1 medium, 2 low) based on average frame time.
4. **Tuning tables** (edit these for balance changes before touching logic):
   - `DIFFICULTIES`: spawn rate, enemy speed, enemy fire chance, lives, bombs, boss HP multiplier for `easy`, `normal`, `hard`.
   - `KILLS_PER_STAGE` (18): kills needed to advance a stage.
   - `THEMES`: background palettes that cycle per stage.
   - `ENEMY_TYPES`: `grunt`, `interceptor`, `tank`, with size, HP, speed, score, and `minStage`.
   - `BOSSES`: six bosses (VANGUARD through TITAN) with colors and `hpMul`.
   - `BOSS_PATTERNS`: bullet patterns (radial, aimed spread, columns, spiral, cross, homing, double ring).
5. **Audio**: `ensureAudio`, `beep`, `noiseBurst`, and the `sfx` table. Audio is created lazily on the first user gesture; keep it that way for browser autoplay policies.
6. **Input**: keyboard (`keys` map), touch joystick and fire/bomb buttons, and mouse/canvas pointer. Touch handlers use `preventDefault` with `{ passive: false }`.
7. **Game state and loop**: `resetGame`, `update(dt)`, `draw()`, `loop(now)`. `dt` is clamped to 0.05 s. Update and draw run only when `running && !paused`.
8. **Combat helpers**: `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `applyPowerUp`, `fireWeapon`, `useBomb`, `addScore`/`breakChain` (combo multiplier), `loseLife`, `killBoss`, `endGame`.
9. **Rendering**: `drawPlane`, `drawBossShip`, `drawClouds`, `screenShake`, and HUD helpers (`renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`).

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not introduce a build step or external dependencies for a small change.
- Use the existing constants and tables for tuning instead of adding magic numbers inline.
- Use `const` and `let`; match the existing 2-space indentation and single-quoted strings in the script.
- The script sits at the end of `<body>` and everything lives inside the IIFE. Do not add globals.
- Preserve accessibility hooks: announcements go through `announce()` into the `srLive` live region, and `reducedMotion` scales down `screenShake()` and similar effects.
- Guard `localStorage` access in any new code, since it can throw in private or restricted browsing contexts.
- Keep the canvas logical size at `BASE_W = 480`, `BASE_H = 720`; `resize()` scales it to the viewport.

## Git workflow

- Develop on the branch designated for the session (currently `claude/gifted-tesla-nanve9`). Do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.
- Write concise commit messages that describe the gameplay or code change, for example "Tune BEHEMOTH bullet pattern" rather than "update index".
