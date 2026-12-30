# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` holds **Sky Fighter**, a Raiden-style vertical shoot-em-up built as a single-file HTML5 canvas game.

- `index.html` (~1,670 lines): all markup, CSS, and JavaScript. The game logic lives in one IIFE inside a `<script>` tag near the end of the file.
- `README.md`: a stub with only the repo title.

There is no package manager, build step, bundler, or test suite. Do not add one unless asked.

## Running it

Open `index.html` in a browser. No server or install is needed.

For verification, the project's earlier work used headless Playwright against the file, checking firing, collisions, pickups, boss patterns, and stage advance with no console errors. Keep changes verifiable that way.

## Code layout inside `index.html`

The script runs inside `(function () { 'use strict'; ... })()`. Sections, in order:

1. **DOM references**: every element is looked up once by id at the top.
2. **Storage keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Keep these names stable so saved player data survives.
3. **Adaptive performance**: `trackPerf` samples frame time and steps a `quality` level (0 full, 1 medium, 2 low) up or down.
4. **Tuning tables**:
   - `DIFFICULTIES`: spawn rates, enemy speed and shoot chance, lives, bombs, and boss HP multiplier for `easy`, `normal`, and `hard`.
   - `KILLS_PER_STAGE` (18) controls stage progression.
   - `THEMES`: six sky palettes that cycle by stage.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaves), and `tank` (4 HP, unlocks at stage 2).
   - `BOSSES`: six boss designs (VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN) with HP multipliers.
5. **Audio**: a Web Audio synth (`beep`, `noiseBurst`, and a named `sfx` set). `ensureAudio()` must run from a user gesture before sound plays.
6. **HUD**: hearts, bombs, combo pops, stage banner, and screen shake.
7. **Input**: keyboard, a touch joystick and fire/bomb buttons (shown only on touch devices), and mouse aim on the canvas.
8. **Game state**: `resetGame`, `spawnEnemy`, `spawnBoss`, `update(dt)`, and `applyPowerUp`.
9. **Weapons and bombs**: `fireWeapon` has 3 power levels across Vulcan and Laser. `useBomb` clears the screen and damages bosses.
10. **Bosses**: `BOSS_PATTERNS` is a list of attack functions (radial, aimed spread, columns, spiral, cross, homing, double ring). `updateBoss` and `killBoss` run them.
11. **Rendering**: `draw()` and the `draw*` helpers. Shapes are drawn with canvas primitives, not image assets.
12. **Loop**: `loop(now)` caps `dt` at 0.05 s, calls `update` and `draw` only while running and not paused, then requests the next frame.

Fixed logical resolution is 480 × 720. `resize()` scales the canvas CSS size to fit the window (up to 1.6×).

## Controls

- Move: arrow keys or WASD. Touch: the joystick.
- Fire: Space, or hold the fire button. Mouse aim works on the canvas.
- Bomb: `X` or Shift. Touch: the bomb button.
- Pause: `P` or Escape, or the pause button.

## Conventions

- **Keep it a single file.** New behavior goes in `index.html` unless the user asks for a split.
- **Keep the IIFE and `'use strict'`.** Don't leak globals.
- **Tune through the tables.** Change balance in `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, and `THEMES` rather than hard-coding numbers in update logic.
- **Respect reduced motion.** Screen shake and flashes check the `reducedMotion` flag. Any new effect that moves the screen or flashes should check it too.
- **Keep the accessibility hooks.** `announce()` writes to the `srLive` live region. Preserve it when changing stage or game-over text.
- **Don't add dependencies** such as CDN scripts or fonts without asking.

## Git

- Develop on the branch the session names. Do not push to other branches without permission.
- Commit messages describe the change in the imperative. Don't include model identifiers in commits or PRs.
