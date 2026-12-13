# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a small, single-file browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up rendered on an HTML5 `<canvas>`.

- `index.html` — the entire game: markup, CSS (`<style>`, ~lines 10–362), canvas element, and all JavaScript (`<script>`, starting ~line 422). There is no separate stylesheet or script file.
- `README.md` — minimal placeholder.

There is no build step, bundler, package manager, framework, or test suite. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server. No install step is needed.

## Code layout inside `index.html`

The script is one IIFE (`(function () { 'use strict'; ... })();`). Key sections, in file order:

- **DOM refs** — `getElementById` lookups at the top of the IIFE.
- **Config** — `STORAGE_*` keys, `DIFFICULTIES` (spawn rate, enemy speed/fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`.
- **Audio** — `ensureAudio`, `beep`, `noiseBurst`, and per-effect SFX (`EXPLODE_SFX`). Audio is created lazily on the first user gesture.
- **UI helpers** — hearts/bombs rendering, hit flash, combo pop, stage banner, screen shake, mute/motion/pause buttons, `announce` for screen readers.
- **Layout** — `BASE_W = 480`, `BASE_H = 720`; `resize()` scales the canvas to the viewport.
- **Input** — `keys` map keyed by `KeyboardEvent.code`, a virtual joystick and fire/bomb buttons for touch, and `canvasPointFromEvent` for pointer input.
- **Game state** — `resetGame()`, `update(dt)` (main simulation), `applyPowerUp`, `useBomb`, `fireWeapon`, `loseLife`, `endGame`, `togglePause`.
- **Bosses** — `BOSS_PATTERNS` (bullet patterns such as radial, spiral, cross, homing), `spawnBoss`, `updateBoss`, `killBoss`.
- **Rendering** — `draw()` and its helpers (`drawPlane`, `drawBossShip`, `drawClouds`), called from `loop(now)`, the `requestAnimationFrame` loop.

Persistence uses `localStorage` with the keys `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, and `skyfighter.reducedMotion`. Every access should tolerate storage being unavailable.

### Controls (for reference when changing input)

- Move: arrow keys or WASD
- Fire: Space (hold)
- Bomb: X or Shift
- Pause: P or Escape
- Touch: left-side joystick, on-screen fire and bomb buttons

## Conventions

- Keep the game in one self-contained `index.html` unless the user asks for a restructure. Keep the IIFE wrapper and `'use strict'`.
- Use `const`/`let`, the existing naming style (camelCase for functions and variables, UPPER_SNAKE for config constants), and two-space indentation to match the file.
- Game-tuning values belong in the config objects near the top of the script (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`) rather than scattered as magic numbers.
- Frame-dependent motion uses the `dt` passed into `update`. Keep new movement and timers consistent with it.
- Respect the reduced-motion setting (`reducedMotion`) when adding screen shake, flashes, or other motion effects.
- Keep accessibility hooks working: announcements go through `announce()` / the `srLive` region, and buttons keep their labels.
- Keep the layout working on phones (touch controls, `resize()` scaling). Check that touch and keyboard paths both still work after input changes.

## Verifying changes

There is no automated test suite. Verify changes by opening `index.html` in a browser and playing through the affected path (start, fire, bomb, pause, game over, and the difficulty and mute controls as relevant). Check the browser console for errors. Note in your summary when a change was verified only by reading the code.

## Git

- Development branch for this work: `claude/gifted-tesla-2z8snq`. Push there with `git push -u origin <branch>`. Do not push to `main` without explicit permission.
- Do not open a pull request unless the user asks for one.
- Commit messages: a short imperative summary line, then a body explaining the why when it isn't obvious from the diff.
