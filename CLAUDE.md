# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Repository overview

- `index.html` — the whole product: **Sky Fighter**, a Raiden-style vertical shoot-'em-up. All CSS is in a `<style>` block (starts ~line 10), markup in the body (canvas `#gameCanvas` ~line 363), and all game logic in one inline `<script>` IIFE (starts ~line 422).
- `README.md` — minimal project readme.
- No build step, no package manager, no test suite. Open `index.html` directly in a browser, or serve the folder with any static server.

Keep the game as a single self-contained file unless the user asks otherwise.

## Game architecture (inside `index.html`)

The script is wrapped in `(function () { 'use strict'; ... })()`. Everything is private to that closure.

- **Rendering:** Canvas 2D (`ctx = canvas.getContext('2d')`). Logical resolution is `BASE_W = 480`, `BASE_H = 720`; `resize()` scales it to the viewport.
- **Loop:** `requestAnimationFrame(loop)` → `update(dt)` then `draw()`. `trackPerf(dt)` adapts a `quality` level (0 full, 1 medium, 2 low) based on frame time; respect it when adding expensive effects.
- **Input:** keyboard (`keys[e.code]`), mouse/touch via `canvasPointFromEvent`, and an on-screen joystick + fire/bomb buttons for touch.
  - Move: Arrow keys or WASD. Fire: Space (hold). Bomb: X or Shift. Pause: P or Escape.
- **Difficulty:** `DIFFICULTIES` table (`easy` / `normal` / `hard`) sets spawn rates, enemy speed, shoot chance, lives, bombs, and boss HP multiplier.
- **Stages:** `KILLS_PER_STAGE = 18` kills advance the stage. `THEMES` cycles background palettes; `BOSSES` lists the stage bosses (selected by stage), each with a `hpMul`.
- **Enemies:** `ENEMY_TYPES` (`grunt`, `interceptor` (weaves), `tank` (4 HP, stage 2+)). Spawned by `spawnEnemy()`.
- **Bosses:** `spawnBoss()`, `updateBoss(dt)`, `killBoss()`. Attack patterns are the `BOSS_PATTERNS` array (radial, aimed spread, columns, spiral, cross, homing, double ring) built from `fire*` helpers.
- **Player state:** lives (hearts, rendered by `renderHearts`), bombs (`renderBombs`, `useBomb`), weapon and level (`fireWeapon`, `weaponLabel`), score multiplier with a combo chain (`addScore`, `breakChain`). Power-ups come from `maybeSpawnPowerUp` and apply through `applyPowerUp`.
- **Audio:** Web Audio, created lazily in `ensureAudio()` (required by browser autoplay rules). Sound effects are `beep()` and `noiseBurst()`. Respect the `muted` flag.
- **Accessibility:** `reducedMotion` (from the OS preference or the user toggle) softens screen shake and hides flashes, vignettes, and pop-ups via `body.reduced-motion` CSS. Status messages go through `announce()` into the `#srLive` live region.
- **Persistence:** `localStorage` keys `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Keep these names stable so saved data survives.

## Conventions

- Keep the code in the existing style: `const`/`let`, arrow functions for callbacks, 2-space indentation, single quotes in JS.
- Put new tunable numbers in the existing config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding them in update logic.
- Do not add external dependencies or CDN links without asking. The game currently runs with no network requests.
- Any new UI state should be mirrored to the screen-reader live region if it matters to a player.

## Verification

There are no automated tests. For changes to gameplay or rendering:

1. Open `index.html` in a browser (or use the Playwright/Chromium setup in the environment) and start a game.
2. Check the affected path: the stage you changed, boss fights if patterns changed, and pause/resume.
3. Check mobile layout if you touched `resize()`, the touch controls, or the CSS.
4. Check the console for errors.

## Git and pull requests

- Default branch: `main`.
- Open PRs at the time of writing: **#2** "Rebuild Sky Fighter renderer on Three.js" (`claude/zealous-shannon-cd15zm` → `main`). It replaces the Canvas 2D renderer, so avoid large renderer-level edits on `main` that would conflict with it. Check its status before starting renderer work.
- Commit messages: short imperative summary line, then a body explaining the why if it isn't obvious.
