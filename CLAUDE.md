# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a single-file browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up. Everything lives in `index.html` (inline `<style>` and one inline `<script>` IIFE). There is no build step, no bundler, no package manager, and no test suite.

Other files:
- `README.md` — placeholder; contains only a title and a stray timestamp.
- `index.html` — the entire game.

## Running locally

Open `index.html` directly in a browser, or serve the folder with any static server, e.g. `python3 -m http.server` and visit `http://localhost:8000`. No install step is required.

## Architecture of `index.html`

Layout, top to bottom:
1. `<head>`: meta tags, `<title>Sky Fighter</title>`, and the stylesheet (lines ~10–361).
2. `<body>`: a `<canvas id="gameCanvas">`, HUD elements (score, best, multiplier, weapon, hearts, bombs, boss bar), an overlay (title, start button, stats), touch controls (joystick zone, FIRE, BOMB), and a hidden `aria-live` region (`srLive`).
3. One inline `<script>` wrapped in an IIFE with `'use strict'`. All game state is closure-scoped; nothing is exposed on `window`.

Key parts of the script, roughly in order:
- **DOM refs and storage keys** — `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` (all under the `skyfighter.*` prefix in `localStorage`).
- **Adaptive quality** — `trackPerf` watches a rolling frame-time average and steps `quality` (0 full / 1 medium / 2 low).
- **Tuning tables** — `DIFFICULTIES` (spawn rates, enemy speed, shot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled per stage).
- **Audio** — lazily created `AudioContext` via `ensureAudio()`; sound effects are synthesized with `beep()` and `noiseBurst()`. Mute state persists.
- **Input** — keyboard (`keys` map keyed by `e.code`), mouse on canvas, and touch (joystick + FIRE/BOMB buttons).
- **Game lifecycle** — `resetGame()`, `update(dt)`, `draw()`, `endGame()`, `togglePause()`, `loseLife()`, and the main `loop(now)` driven by `requestAnimationFrame`. `dt` is clamped to 0.05 s.
- **Weapons and power-ups** — `fireWeapon()`, `applyPowerUp()`, `maybeSpawnPowerUp()`.
- **Bosses** — `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, seeded homing, double ring), `spawnBoss()`, `updateBoss()`, `killBoss()`.
- **Rendering** — `drawPlane()`, `drawBossShip()`, `drawClouds()`, `draw()`. Drawing uses the 2D canvas context; logical size is `BASE_W × BASE_H` (480 × 720), scaled by `resize()`.

## Controls (for reference when testing)

- Mouse: move to steer, click to fire.
- Keyboard: Arrows or WASD to move; Space to fire; X or Shift for a bomb; P or Esc to pause.
- Touch: drag left zone to fly, tap FIRE, tap BOMB.

## Persistence

Stored in `localStorage` only:
- `skyfighter.bestScore`
- `skyfighter.muted`
- `skyfighter.difficulty`
- `skyfighter.reducedMotion` (defaults to the `prefers-reduced-motion` media query until the user toggles it)

If you rename or change the meaning of any of these keys, existing players lose their saved state; call that out in the change.

## Conventions

- Keep the game in a single self-contained `index.html` unless the user asks for a split. Do not introduce a build tool, framework, or external CDN dependency without asking.
- Preserve the IIFE and `'use strict'` wrapper; new globals should not leak to `window`.
- Tune gameplay by editing the constant tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding numbers in logic.
- Accessibility features exist and should be kept working: `aria-live` announcements via `announce()`, the reduced-motion toggle (`body.reduced-motion`), and touch-friendly controls.
- Keep the canvas logic resolution at 480 × 720; coordinates in game code are in that space.
- Don't add `console.log` debugging to committed code.

## Verifying changes

There are no automated tests or linters. To verify a change:
1. Open `index.html` in a browser (or serve it locally) and check the browser console for errors.
2. Play through at least one stage: start, move, fire, collect a power-up, use a bomb, pause/resume, lose a life, reach a boss, and game over.
3. Check each difficulty, mute/unmute, and the reduced-motion toggle.
4. On a narrow viewport or touch emulation, confirm the joystick and FIRE/BOMB buttons work.

Where a headless browser is available, a short Playwright script that loads the page and confirms there are no console errors is a reasonable smoke test.

## Git

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-d0wls7`). Do not push to other branches without permission.
- Do not create pull requests unless the user asks.
