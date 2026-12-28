# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only substantial content is **Sky Fighter**, a Raiden-style vertical shoot-em-up built as a single self-contained HTML5 canvas page.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (`<style>`, ~lines 10–359), and JavaScript (`<script>`, ~lines 422–1667). No build step, no dependencies. |
| `README.md` | Minimal project readme. |
| `CLAUDE.md` | This file. |

There is no package manager, bundler, test suite, or linter configured. Open `index.html` directly in a browser (or serve the directory with any static server) to run the game.

## Running and verifying

- Run: open `index.html` in a browser, or `python3 -m http.server` in the repo root and visit `http://localhost:8000`.
- There are no automated tests. Verify gameplay changes by playing the game in a browser, and check the browser console for errors.
- Test both input paths when touching controls: keyboard/mouse on desktop and touch controls (joystick, FIRE, BOMB) on mobile widths.

## Architecture of `index.html`

The game script is wrapped in a single IIFE (`'use strict'`), so nothing leaks to `window`. Keep new code inside that wrapper.

Major sections, in order of appearance in the script:

1. **DOM references**: all `getElementById` lookups are grabbed once at the top.
2. **Storage keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` in `localStorage`.
3. **Accessibility and perf helpers**: `announce()` writes to the polite live region; `trackPerf()` adapts a `quality` level (0 full, 1 medium, 2 low) from a rolling frame-time average.
4. **Config tables**:
   - `DIFFICULTIES`: `easy`, `normal`, `hard`. Each sets spawn timing, enemy speed, enemy fire chance, starting lives, starting bombs, and a boss HP multiplier.
   - `KILLS_PER_STAGE` (18): kills needed to advance a stage.
   - `THEMES`: six sky palettes cycled by stage.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), `tank` (4 HP, unlocks at stage 2).
   - `BOSSES`: six bosses (`VANGUARD` through `TITAN`), each with its own colors and HP multiplier.
5. **Audio**: a lazily created Web Audio context (`ensureAudio`) with `beep` and `noiseBurst` primitives and a named `sfx` table. Audio starts only after a user gesture.
6. **UI helpers**: hearts and bombs rendering, hit and bomb flashes, combo popups, stage banners, screen shake.
7. **Input**: keyboard (arrows/WASD, Space fire, X or Shift bomb, P or Esc pause), mouse (move to steer, click to fire), and touch (`joystickStart`/`joystickMove`/`joystickEnd`, fire and bomb buttons).
8. **Game state and logic**:
   - `resetGame()` initializes state. `update(dt)` runs per frame.
   - Spawning: `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp` (power-ups: life, bomb, weapon).
   - Combat: `fireWeapon`, `useBomb`, `addScore`, `breakChain` (kill-chain multiplier), `loseLife`, `endGame`, `killBoss`.
   - Power-ups: `applyPowerUp`.
   - Bosses: `BOSS_PATTERNS` (bullet pattern generators such as radial, spiral, cross, homing) driven by `updateBoss`.
9. **Rendering**: `drawPlane`, `drawBossShip`, `drawClouds`, and `draw()`. Rendering reads the current `quality` level.
10. **Main loop**: `loop(now)` clamps `dt` to 50 ms, then calls `trackPerf`, `update`, and `draw` while running and not paused.

### Conventions

- Time is in seconds. `dt` is the per-frame delta, clamped to 0.05.
- Entities are plain objects with `x, y, w, h` (rectangle collisions via `rectsOverlap`).
- Respect `reducedMotion`. Screen shake, flashes, and pulses should be skipped or softened when it is on.
- Every new player-facing state change should be mirrored to the screen-reader live region via `announce()` where it is meaningful.
- Persist user settings through the existing `skyfighter.*` keys. Use a new key with the same prefix for new settings.
- Keep the game dependency-free. Do not add frameworks or external CDNs without a clear reason.

## Working in this repo

- Default development branch: `claude/gifted-tesla-k0zrh7`. Commit and push there. Do not push to other branches without explicit permission.
- Do not create pull requests unless explicitly asked.
- Commit messages: imperative, descriptive subject line, with a body explaining the why when the change is non-trivial.
- Keep changes focused. The game is one file, so prefer small, local edits over restructuring the IIFE.
- Update this file when the structure of the project changes (new files, new major sections, new build or test tooling).
