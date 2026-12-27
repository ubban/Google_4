# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. The entire game lives in one file, `index.html`, with inline `<style>` and `<script>`. `README.md` is a placeholder and has no project documentation.

## Layout

| Path | Purpose |
| --- | --- |
| `index.html` | The whole game: markup (~lines 1–421), CSS (`<style>`, ~lines 10–362), and the game script (`<script>`, starts ~line 422) |
| `README.md` | Placeholder; no setup instructions |

There is no `package.json`, bundler, test suite, linter, or CI config. Nothing needs to be installed to run the game. Open `index.html` in a browser.

## Code structure (inside the `<script>`)

The script is one IIFE (`(function () { 'use strict'; ... })();`). Everything is a closure over shared state, with no modules.

- **Config constants** near the top: `DIFFICULTIES` (spawn rates, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), and `BOSSES` (six bosses, each with a name, colors, and an HP multiplier).
- **Persistence:** `localStorage` keys `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, and `skyfighter.reducedMotion`. Changing a key's name or value format resets saved player data.
- **Audio:** Web Audio helpers `ensureAudio`, `beep`, and `noiseBurst`. Audio starts only after a user gesture.
- **Input:** keyboard (`keydown`/`keyup` on `e.code`), mouse on the canvas, and touch (joystick in `moveZone`, plus `fireBtn` and `bombBtn`).
- **Game state and lifecycle:** `resetGame`, `update(dt)`, `draw()`, `loop(now)` (driven by `requestAnimationFrame`, with `dt` clamped to 0.05 s), `loseLife`, `endGame`, `togglePause`.
- **Entities:** `spawnEnemy`, `spawnBoss`, `updateBoss`, `killBoss`, `maybeSpawnPowerUp`, `applyPowerUp`, and `fireWeapon`. Boss attacks are in `BOSS_PATTERNS` (radial, spread, spiral, cross, homing, and so on).
- **Rendering:** `drawPlane`, `drawBossShip`, and `drawClouds` draw on a 2D canvas. `resize()` scales a fixed logical canvas of `BASE_W = 480` × `BASE_H = 720`.
- **Accessibility:** a polite live region (`#srLive`) fed by `announce()`, plus a reduced-motion toggle that also reads the `prefers-reduced-motion` media query.

## Controls (keep the on-screen hint in sync)

- Keyboard: arrows or WASD to move, Space to fire, X or Shift for a bomb, P or Esc to pause.
- Mouse: move to steer, click to fire.
- Touch: drag left to fly, tap FIRE, tap BOMB.

The controls text is in `#controlsHint` (~line 417). Update it whenever bindings change.

## Working conventions

- **Keep it one file.** Don't split the game into modules or add a build step unless the user asks for it.
- **Edit surgically.** The file is about 1,700 lines. Use targeted edits and avoid rewriting large regions.
- **Preserve the IIFE and `'use strict'`.** Keep new code inside the existing closure, and don't add globals.
- **Check changes in a browser.** There are no automated tests, so open the page, play a stage, and check the affected feature. For game logic, test the path you changed (for example pause, bomb, boss phase, or game over).
- **Keep the visual and audio feedback consistent.** New enemies, bosses, or power-ups should get colors, a score value, and an explosion or sound, following the existing patterns.
- **Respect reduced motion.** Any new screen shake, flash, or particle effect should be skipped or reduced when `reducedMotion` is on.
- **Mobile matters.** Test touch input and the `resize()` layout when you change the HUD or controls.

## Git

- Development branch for this work: `claude/gifted-tesla-1b46ol`. Don't push to other branches without explicit permission.
- Don't create pull requests unless the user asks for one.
