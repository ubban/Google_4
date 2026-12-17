# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up rendered on an HTML5 `<canvas>`. The entire game (markup, CSS, and JavaScript) lives in a single file, `index.html`, with no build step, package manager, or test suite.

## Repository layout

| Path         | Purpose                                                                 |
|--------------|-------------------------------------------------------------------------|
| `index.html` | The whole game: `<style>` block (~lines 10–362), DOM/HUD markup, and one inline `<script>` (~line 422 onward) |
| `README.md`  | Placeholder title only. Keep it short; document the game elsewhere or in the README if asked. |

Git: default branch `main`. Development branch for this work is `claude/gifted-tesla-dhn86w`.

## Running and testing

- No install or build. Open `index.html` directly in a browser, or serve the folder with any static server (e.g. `python3 -m http.server`) and visit it.
- There are no automated tests or linters configured. Verify changes by loading the page and playing: start, shoot, bomb, pause, change difficulty, toggle mute/reduced motion, and check mobile layout (the touch controls appear on small screens).
- Use the Playwright setup described in the environment (if available) for screenshots or scripted checks; do not reinstall browsers.

## Architecture of `index.html`

The inline script is one IIFE (`(function () { 'use strict'; ... })();`). Sections, in order:

1. **DOM references**: `const xxxEl = document.getElementById(...)`. IDs used by the HUD, overlay, touch controls, and boss bar must match the markup.
2. **Persistence keys** (`localStorage`, prefixed `skyfighter.`): `bestScore`, `muted`, `difficulty`, `reducedMotion`. Every read/write should tolerate missing or blocked storage.
3. **Adaptive quality**: `trackPerf(dt)` samples frame times and steps a `quality` level (0 full / 1 medium / 2 low) that throttles effects.
4. **Tuning data** (edit these to rebalance; prefer changing data over logic):
   - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rate, enemy speed, enemy fire chance, starting `lives`, starting `bombs`, `bossHpMul`.
   - `KILLS_PER_STAGE` (18): kills needed to advance a stage.
   - `THEMES`: six sky palettes that cycle per stage.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), `tank` (4 HP); each has `minStage`, `score`, and colors.
   - `BOSSES`: six bosses (VANGUARD → TITAN), each with colors and `hpMul`. Boss attacks are in `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring).
5. **Audio**: a lazily created `AudioContext` (`ensureAudio()`, created on first user gesture). Sound effects are synthesized with `beep()` and `noiseBurst()`; no audio files are loaded. Mute is persisted.
6. **Input**: keyboard (arrows/WASD move, Space fire, X or Shift bomb, P/Esc pause), mouse (move to steer, click to fire), and touch (left joystick zone, FIRE and BOMB buttons). Touch and mouse handlers call `ensureAudio()` so audio starts on gesture.
7. **Game state**: `resetGame()` initializes the module-level state (`player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`, `boss`, `score`, `lives`, `running`, `paused`, `gameOver`).
8. **Simulation**: `update(dt)` runs each frame (spawning, collisions via `rectsOverlap`, scoring with a kill-chain multiplier, power-ups, bombs, stage progression). `updateBoss(dt)`, `killBoss()`, `loseLife()`, and `endGame()` handle the rest.
9. **Rendering**: `draw()` paints the parallax sky, clouds, sun glow, planes (`drawPlane`), bosses (`drawBossShip`), and HUD effects. `loop(now)` drives `update` and `draw` with `requestAnimationFrame`.
10. **Start**: the start button calls `resetGame()` and hides the overlay.

Coordinates use a fixed logical canvas of **480 × 720**; `resize()` scales the CSS size to fit the window. Keep gameplay code in logical units.

## Conventions

- Keep everything in `index.html` unless the user asks to split files. Do not introduce a bundler, framework, or npm dependencies without asking.
- Keep the single IIFE and `'use strict'`. Expose nothing on `window` beyond what already exists.
- Match the existing style: 2-space indent, single quotes, `const` by default, `camelCase` for functions and variables, `UPPER_SNAKE_CASE` for tuning tables and storage keys.
- Balance changes through the tuning tables above rather than hard-coding numbers in logic.
- Respect `reducedMotion` and `quality` when adding visual effects (particles, shake, flashes).
- Keep accessibility hooks intact: `announce()` feeds the `srLive` live region; the controls hint text lives in the overlay.
- Visual changes should work on both phone-sized and desktop viewports.

## Git workflow

- Commit and push only on the branch the task names (currently `claude/gifted-tesla-dhn86w`). Push with `git push -u origin <branch>`.
- Do not open pull requests unless explicitly asked.
- Do not commit secrets or local settings files.
