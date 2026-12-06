# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs in the browser. The entire game is one self-contained file, `index.html`, which holds the markup, CSS, and JavaScript. There is no build step, no package manager, no framework, and no external dependencies.

Repository contents:

- `index.html`: the full game (HTML + inline `<style>` + one inline `<script>` IIFE, about 1,670 lines).
- `README.md`: a one-line title. Keep it short; put gameplay docs elsewhere if they are ever needed.

## Running and verifying

- Run the game by opening `index.html` in a browser. There is no dev server or build.
- There is no automated test suite or linter in the repo. Verify changes by playing the affected path in a real browser, including the mobile/touch layout when the change touches HUD, controls, or layout.
- Before reporting a gameplay change as working, exercise it in the browser (start, fire, bomb, pause, game over, and any boss or stage transition you touched). Say explicitly which paths you did not check.

## Code structure (`index.html`)

All game logic lives in a single IIFE (`(function () { 'use strict'; ... })()`) inside the one `<script>` tag. Keep it that way unless the user asks for a split.

Major sections, in file order, so you can find things quickly:

- **DOM lookups**: `const xEl = document.getElementById(...)` at the top of the IIFE. Add new element references here.
- **Persistence keys**: `STORAGE_*` constants (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`). Any new persisted setting must use the `skyfighter.` prefix and be read/written through `localStorage` inside a guard, since storage can be unavailable.
- **Tuning data**:
  - `DIFFICULTIES`: spawn timing, enemy speed, enemy fire chance, lives, bombs, and boss HP multiplier per difficulty (`easy`, `normal`, `hard`).
  - `KILLS_PER_STAGE`: kills required to advance a stage.
  - `THEMES`: six sky palettes that cycle by stage.
  - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), and `tank` (multi-hit, from stage 2).
  - `BOSSES`: six bosses (`VANGUARD` through `TITAN`), each with colors and an HP multiplier.
- **Audio**: `ensureAudio()`, `beep()`, `noiseBurst()`, and a `sfx` object. Audio is created lazily on the first user gesture; don't create an `AudioContext` at load time.
- **HUD and feedback**: `renderHearts`, `renderBombs`, `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake`, `announce` (screen-reader live region).
- **Input**: keyboard (`keys` map), mouse steering and fire via the canvas, and touch joystick plus FIRE and BOMB buttons. Keyboard bindings are listed in the `#controlsHint` text; keep that text in sync with any binding change.
- **Game state and logic**: `resetGame`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `applyPowerUp`, `fireWeapon`, `useBomb`, `update(dt)`, `updateBoss(dt)`, `killBoss`, `loseLife`, `endGame`, `togglePause`.
- **Boss attack patterns**: `BOSS_PATTERNS` plus the `fire*` helpers (radial, aimed spread, columns, spiral, cross, homing, double ring). Add new patterns here rather than inline in `updateBoss`.
- **Rendering**: `drawPlane`, `drawBossShip`, `drawClouds`, `draw()`. All drawing is 2D canvas.
- **Main loop**: `loop(now)` drives `update` then `draw` via `requestAnimationFrame`. `trackPerf` adapts a `quality` level (0 to 2) from the average frame time over 45 frames, so rendering effects can scale down on slow devices. Keep that in mind when adding expensive effects.

Game coordinates use a fixed logical size, `BASE_W = 480`, `BASE_H = 720`. `resize()` scales the canvas to fit the viewport. Write game logic in logical units, not CSS pixels.

## Conventions

- **Dependency-free**: do not add libraries, CDN scripts, or a build system without explicit approval. Plain HTML, CSS, and JS only.
- **Single file**: new code goes into `index.html` unless the user asks for a split. Do not create extra files for "organization" on your own initiative.
- **Accessibility**: respect the reduced-motion setting (`reducedMotion`) when adding screen shake, flashes, or other motion effects. Keep the `srLive` announcements working for important state changes such as pause, game over, and stage changes.
- **Mobile first**: the page must work at phone width with touch controls. Keep `touch-action` and the `viewport` meta as they are, and check the touch layout after HUD or control changes.
- **Dark theme**: the page is dark (`color-scheme: dark`). Keep new UI consistent with the existing palette and the `theme-color` meta.
- **Balance changes** belong in the tuning constants (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `KILLS_PER_STAGE`), not hard-coded in logic.
- **No secrets, no network calls**: the game is fully client-side. Do not add analytics, remote fetches, or stored personal data.

## Git

- Develop on the branch the session specifies (currently `claude/gifted-tesla-zcy062`). Do not push to other branches without explicit permission.
- Commit only when asked. Do not open a pull request unless the user explicitly asks for one.
- Keep commits focused: one gameplay change, one UI change, or one docs change per commit where practical.
