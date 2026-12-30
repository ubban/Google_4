# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a single-page HTML5 canvas game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up.

- `index.html` — the entire game: markup, CSS (`<style>`, ~lines 10–359), and JavaScript (`<script>`, ~lines 422–1667). No build step, no bundler, no dependencies.
- `README.md` — minimal placeholder.

There is no package manager, test suite, or linter configured. Verify changes by opening `index.html` in a browser (or with the `run` skill / Playwright).

## Architecture of `index.html`

The script is one IIFE (`'use strict'`) with these sections, roughly in order:

1. **DOM refs and constants** — element lookups, `STORAGE_*` localStorage keys (`skyfighter.*`), `BASE_W/BASE_H` (480×720 logical canvas, scaled by `resize()`).
2. **Tuning tables** — `DIFFICULTIES` (spawn rate, enemy speed/fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (per-stage sky palettes, cycled by stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled by stage).
3. **Audio** — `ensureAudio()`, `beep()`, `noiseBurst()`, and the `sfx` table. Audio is created lazily on the first user gesture; mute state persists.
4. **HUD helpers** — hearts, bombs, combo pops, stage banner, screen shake, flash.
5. **Input** — keyboard (`keys[]`, `keydown`/`keyup`), mouse steering and click-to-fire on the canvas, and touch joystick + FIRE/BOMB buttons.
6. **Game state** — `resetGame()`, the `update(dt)` step (movement, firing, collisions, spawning), power-ups (`applyPowerUp`), bombs (`useBomb`), and weapons (`fireWeapon`, Vulcan/Laser with 3 levels).
7. **Bosses** — `spawnBoss()`, `updateBoss(dt)`, `killBoss()`, and `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring).
8. **Flow** — `loseLife()`, `endGame()`, `togglePause()`.
9. **Rendering** — `draw()` with `drawPlane`, `drawBossShip`, `drawClouds`; no sprites, everything is drawn with canvas primitives.
10. **Loop** — `loop(now)` clamps `dt` to 50 ms, calls `trackPerf`, then `update` + `draw` while running and not paused. Started with `requestAnimationFrame`.

Game state is plain module-level `let` variables inside the IIFE; there are no classes or modules.

## Controls (keep the in-game hint in sync)

- Keyboard: Arrows/WASD move, Space fire, X or Shift bomb, P or Esc pause.
- Mouse: move to steer, click to fire.
- Touch: drag left zone to fly, FIRE and BOMB buttons.

The on-screen hint lives in `#controlsHint` (~line 417). If you change a binding, update that text too.

## Persistence

`localStorage` keys: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Reduced motion defaults to the `prefers-reduced-motion` media query until the user toggles it. Guard any new storage access the same way the existing code does.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not introduce a build step or external dependencies without asking.
- Match the existing style: 2-space indent, `const`/`let`, arrow functions for callbacks, `'use strict'` inside the IIFE.
- Tuning values are data in the constant tables at the top of the script. Prefer editing those over hard-coding numbers in logic.
- Respect `reducedMotion` for any new screen shake, flash, or motion effect.
- Accessibility: announce important state changes through the `#srLive` region via `announce()`.
- Keep touch and mouse paths working when you touch input code; the game targets mobile as well as desktop.
- Performance: the loop runs every frame. Avoid per-frame allocations in hot paths (`update`, `draw`) where a reused value works.

## Working in this repo

- Development branch: `claude/gifted-tesla-osafsf`. Commit and push there; do not push elsewhere without permission.
- Do not open a pull request unless explicitly asked.
- Before finishing a gameplay change, load the page in a browser and check at least: start, fire, bomb, pause, game over, and the stage transition at 18 kills.
