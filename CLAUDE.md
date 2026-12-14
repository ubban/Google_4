# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser on a single HTML5 canvas.

- `index.html` (~1,670 lines): the entire game. CSS is in a `<style>` block (roughly lines 10–361), the markup is in the body, and all game logic is in one IIFE inside a `<script>` block (starting near line 422).
- `README.md`: a placeholder with no project description.

There is no build step, no package manager, no bundler, no framework, and no test suite. Do not add one unless the user asks for it.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by loading the page and playing it, or with a headless browser script (Playwright/Chromium is preinstalled in the cloud environment).
- Check the browser console for errors after any change to the game script.

## Code layout inside `index.html`

The game script is a single strict-mode IIFE. Major sections, in order of appearance:

1. **DOM references**: `const x = document.getElementById(...)` for every HUD, overlay, and touch element. IDs are load-bearing; renaming an element requires updating its reference here.
2. **Storage keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Keep the `skyfighter.` prefix and do not rename keys without a migration, or players lose saved progress.
3. **Adaptive performance** (`trackPerf`): a `quality` level (0–2) is stepped up or down from the rolling frame time. Effects should respect `quality` where they are expensive.
4. **Tuning tables**: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES` (six bosses, cycled by stage). Balance changes should usually be made here rather than in logic code.
5. **Audio**: a lazily created Web Audio context (`ensureAudio`) with helpers `beep` and `noiseBurst`. Audio must be initialised from a user gesture, so call `ensureAudio()` from input handlers.
6. **Effects and HUD helpers**: hearts/bombs rendering, flashes, combo pops, stage banners, screen shake.
7. **Layout**: `BASE_W = 480`, `BASE_H = 720` is the logical play field. `resize()` scales the canvas to fit the viewport.
8. **Input**: keyboard (`keys` map keyed by `e.code`), a touch joystick, FIRE/BOMB touch buttons, and mouse steering/firing on the canvas.
9. **Game state and entities**: the `let` state block (score, lives, bombs, stage, chain/multiplier, and so on), `resetGame`, the entity arrays (enemies, bullets, enemyBullets, powerUps), and the `spawn*` functions.
10. **Drawing**: `drawPlane`, `drawBossShip`, `draw()`, and background helpers such as `drawClouds`.
11. **Update**: `update(dt)` advances the simulation each frame, with collision handling, then `updateBoss`, `killBoss`, `loseLife`, `endGame`, and `togglePause`.
12. **Boss patterns**: `BOSS_PATTERNS` is an array of bullet-pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring) used by bosses.
13. **Main loop**: `loop(now)` clamps `dt` to 50 ms, calls `trackPerf`, then `update` and `draw` while running and not paused. It is started by `requestAnimationFrame(loop)` at the end of the IIFE.

### Game mechanics worth knowing

- Player weapons: `vulcan` (default) and `laser`, toggled by a weapon power-up. Fire delay is 0.15 s for vulcan and 0.1 s for laser.
- Power-up types: `life`, `bomb`, and `weapon`, dropped by `maybeSpawnPowerUp`.
- Scoring uses a chain and multiplier (`chain`, `chainTimer`, `multiplier`, `breakChain`, `addScore`).
- Difficulty changes starting lives, bomb count, spawn rate, enemy shooting chance, and boss HP multiplier.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split files. The single-file, no-build design is intentional.
- Match the existing style: 2-space indentation, single quotes in JS, `const` by default, and `let` for mutable state. The file is already `'use strict'`.
- Put tuning numbers in the existing constant tables instead of scattering magic numbers through logic.
- Accessibility features are part of the game and should keep working when you change them: the `aria-live` announcer (`announce`), the reduced-motion toggle (`reducedMotion`, which gates screen shake and flashes), and the touch controls for mobile.
- Keep the game playable at phone width. Touch controls are shown by adding the `enabled` class to `#touchControls` when `isTouchDevice` is true.
- Avoid adding external scripts, fonts, or network requests. The game currently loads nothing external.
- Do not commit `.env` or other secret files. None are expected in this repo.

## Git

- Default development branch for this session: `claude/gifted-tesla-cu857i`. Push there with `git push -u origin <branch>`. Do not push to `main` without explicit permission.
- Do not create pull requests unless the user explicitly asks.
- Commit only when asked. Write concise commit messages that describe the change.

## Updating this file

Keep `CLAUDE.md` accurate when the structure changes: new sections in `index.html`, renamed storage keys, new mechanics, or new tooling. Remove guidance that no longer applies rather than letting it go stale.
