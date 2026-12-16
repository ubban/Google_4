# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser on a single HTML canvas. The whole game (markup, CSS, and JavaScript) lives in `index.html`. `README.md` is a placeholder.

There is no build step, no package manifest, no bundler, no framework, and no test suite. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/index.html
```

## Code layout (`index.html`)

- **Lines ~10–359, `<style>`**: all CSS. Layout is responsive and includes touch-control styling.
- **Lines ~360–420, markup**: the `<canvas id="gameCanvas">`, HUD elements, overlay/menus, and touch controls.
- **Lines ~422 onward, one `<script>`**: a single IIFE containing all game logic. Major sections, in order:
  - DOM references and `STORAGE_*` keys (localStorage keys are prefixed `skyfighter.`).
  - Adaptive performance (`trackPerf`, `quality` 0–2) that lowers effect detail when frames run slow.
  - Tuning tables: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`.
  - Audio: Web Audio helpers (`ensureAudio`, `beep`, `noiseBurst`), with a mute toggle.
  - HUD helpers: hearts, bombs, combo pop, stage banner, screen shake, flash.
  - Input: keyboard (`keydown`/`keyup` on `e.code`), virtual joystick and fire/bomb buttons for touch, and mouse steering on the canvas.
  - Game state: `resetGame`, `update(dt)`, `draw()`, `loop(now)`. `dt` is clamped to 0.05 s.
  - Rendering: `drawPlane`, `drawBossShip`, `drawClouds`.
  - Combat: `spawnEnemy`, `spawnBoss`, `fireWeapon`, `BOSS_PATTERNS` (radial, spiral, cross, homing, and similar), `updateBoss`, `killBoss`, `applyPowerUp`, `useBomb`.
  - Flow: `loseLife`, `endGame`, `togglePause`.

The game is driven by one `requestAnimationFrame` loop. Keep all state inside the IIFE unless there is a clear reason to expose it.

## Conventions

- **Keep it a single file.** Put new CSS in the `<style>` block and new JS in the existing `<script>` IIFE, unless the user asks for a split.
- **Use plain browser JavaScript.** Keep the ES2015+ style already in use (`const`/`let`, arrow functions, template literals). Do not add libraries or CDN imports without asking.
- **Tune gameplay through the data tables.** Enemy stats, difficulty values, boss HP multipliers, and stage themes belong in `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, and `THEMES`. Avoid hardcoding magic numbers in update logic.
- **Respect the time step.** Movement and timers use `dt` (seconds). Do not tie gameplay speed to frame count.
- **Respect accessibility settings.** Reduced motion (`reducedMotion`, which also follows `prefers-reduced-motion`) weakens screen shake (`screenShake` scales magnitude down and caps duration) and skips the hit and bomb flashes (`flashHit`, `flashBomb`). Screen-reader text goes through `announce()` and the `srLive` region. New visual effects should honor both.
- **Preserve persistence keys.** Changing a `skyfighter.*` localStorage key resets players' saved best score, mute, difficulty, or motion preference. Only change one deliberately, and mention it in the summary.
- **Keep both input paths working.** Any new control must work with keyboard, mouse, and touch. The on-screen hint text (`#controlsHint`) should be updated when controls change.
- **Keep the canvas logical size in sync.** The game uses a fixed `BASE_W × BASE_H` (480 × 720) logical resolution that `resize()` scales to the viewport. Draw in logical coordinates.

## Verification

No automated tests exist. To check a change:

1. Load `index.html` in a browser and confirm there are no console errors.
2. Play through a few stages on each difficulty, including a boss fight, the bomb, power-ups, pause/resume, and game over.
3. Check touch controls with a mobile emulator if the change touches input or layout.
4. Confirm the best score persists across reloads.

For visual or browser-level checks, a headless Chromium with Playwright can be used. Do not install a browser if one is already available.

## Git

- Development branch for this work: `claude/gifted-tesla-lep9wc`. Push there with `git push -u origin <branch>`.
- Do not open a pull request unless explicitly asked.
- Write commit messages in the imperative mood, with a short summary line describing the gameplay or code change.
