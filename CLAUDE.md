# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free front-end project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-em-up built as a single-page HTML5 canvas app.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (`<style>`, lines 10–359), and JavaScript (`<script>`, lines 422–1667). |
| `README.md` | Placeholder project readme. |
| `CLAUDE.md` | This file. |

There is no build step, package manager, test suite, linter, or CI configuration in the repository. Do not add tooling unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/
```

## Architecture of `index.html`

The game script is one IIFE (`(function () { 'use strict'; ... })();`) with no globals. Major sections, in source order:

1. **DOM references**: `const x = document.getElementById(...)` for every HUD, overlay, and touch element. Element IDs in the markup are the contract; renaming an ID requires updating the matching lookup.
2. **Persistence keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` (all in `localStorage`).
3. **Accessibility helpers**: `announce()` writes to the `#srLive` live region.
4. **Adaptive performance**: `trackPerf()` samples frame times and sets `quality` (0 full, 1 medium, 2 low).
5. **Tuning data** (plain objects/arrays, the main place to balance the game):
   - `DIFFICULTIES`: `easy` / `normal` / `hard`, with spawn timing, enemy speed, shot chance, starting `lives`, starting `bombs`, and `bossHpMul`.
   - `KILLS_PER_STAGE` (18) and `THEMES` (six stage backgrounds, cycled by stage).
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), `tank` (4 HP, unlocked at stage 2).
   - `BOSSES`: six bosses (`VANGUARD` through `TITAN`), each with colours and an `hpMul`.
   - `BOSS_PATTERNS` (~line 1372): bullet-pattern generators (radial, aimed spread, columns, spiral, cross, homing, double ring).
6. **Audio**: a lazily created `AudioContext` (`ensureAudio()`), with `beep()` and `noiseBurst()` primitives and a named `sfx` table. Audio starts only after a user gesture.
7. **Input**: keyboard (`keys[e.code]`), mouse (`canvasPointFromEvent`), and touch joystick plus FIRE and BOMB buttons. The keyboard bindings are:
   - Move: arrows or WASD.
   - Fire: Space.
   - Bomb: X or Shift.
   - Pause: P or Escape.
8. **Game state and logic**: `resetGame()`, `update(dt)`, `fireWeapon()`, `useBomb()`, `applyPowerUp()`, `spawnEnemy()`, `spawnBoss()`, `updateBoss()`, `killBoss()`, `loseLife()`, `endGame()`, `togglePause()`. Scoring uses a kill-chain multiplier (`addScore`, `breakChain`).
9. **Rendering**: `draw()` plus helpers `drawPlane`, `drawBossShip`, `drawClouds`, and the HUD helpers (`renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`, `screenShake`, `flashHit`, `flashBomb`).
10. **Main loop**: `loop(now)` clamps `dt` to 50 ms, updates and draws only when `running && !paused`, then reschedules with `requestAnimationFrame`.

Game objects (enemies, bullets, power-ups, explosions) are plain arrays mutated each frame in `update()`. Collision uses `rectsOverlap`.

## Conventions

- **Keep it single-file.** Game code belongs in `index.html` unless the user asks for a split. Do not introduce frameworks, bundlers, or npm dependencies.
- **Vanilla JS only.** Use ES2015+ features already in use (`const`/`let`, arrow functions, template literals). Keep the `'use strict'` IIFE wrapper and avoid new globals.
- **Tune through the data tables.** Prefer changing `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, or `THEMES` over hard-coding numbers in logic.
- **Respect reduced motion.** Any new screen shake, flash, or pulse effect must check `reducedMotion` (the `reduced-motion` body class).
- **Keep touch and keyboard parity.** A new action needs both a keyboard binding and an on-screen touch control, and its hint text in `#controlsHint` should be updated.
- **Persist only through the `skyfighter.*` keys.** Wrap new `localStorage` access in the same pattern used now, and keep the key names stable so saved data is not lost.
- **Commit style.** Existing commits use an imperative subject line followed by a descriptive body.

## Verifying changes

No automated tests exist. To check a change:

1. Confirm the inline script still parses: extract lines 423–1666 of `index.html` (the body of the `<script>` block) to a scratch file and run `node --check` on it.
2. Open the page in a browser and play through: start, move, fire, bomb, pause/resume, a power-up pickup, a stage transition, a boss fight, and game over. Confirm the best score persists after reload.
3. Check the mobile layout (touch controls visible and functional) and the reduced-motion toggle when touching visuals.

Use the `run` skill or a headless Chromium (Playwright) for step 2 when working in this environment.

## Git

- Develop on the branch assigned to the session. Do not push to other branches without explicit permission.
- Do not create pull requests unless the user asks for one.
