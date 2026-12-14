# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a
Raiden-style vertical shoot-em-up built as a single-page HTML5 canvas app.

| File         | Purpose                                                        |
| ------------ | -------------------------------------------------------------- |
| `index.html` | The entire game: markup, CSS (`<style>`), and JS (`<script>`). |
| `README.md`  | Placeholder title only.                                        |
| `CLAUDE.md`  | This file.                                                     |

There is no build step, no package manager, no bundler, no test suite, and no linter
config. Do not add tooling unless the user asks for it.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server
(for example `python3 -m http.server`) and visit it. No install step is needed.

## Architecture of `index.html`

The file is organized top to bottom as:

1. **`<head>`**: viewport meta (`user-scalable=no`, `viewport-fit=cover` for mobile),
   title `Sky Fighter`.
2. **`<style>`**: all styling. Theme and HUD styles are plain CSS. There is a
   `body.reduced-motion` class that turns off motion effects.
3. **`<body>` markup**: the `<canvas id="gameCanvas">`, HUD elements (score, best, multiplier,
   weapon, hearts, bombs, boss bar, stage banner, combo popup, vignette and flash overlays),
   the start/pause/game-over `#overlay`, touch controls (`#touchControls`, joystick, fire and
   bomb buttons), and mute, motion and pause buttons.
4. **`<script>`**: one IIFE (`(function () { 'use strict'; ... })();`). Everything is
   private to that closure. Nothing is exposed on `window`.

### Major sections inside the script

- **DOM lookups**: all `getElementById` / `querySelectorAll` references are declared at the
  top of the IIFE.
- **Constants and tuning data**: `DIFFICULTIES` (spawn rates, enemy speed, shoot chance,
  lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes),
  `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six boss designs), and
  `BOSS_PATTERNS` (bullet patterns).
- **Persistence keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`,
  `skyfighter.reducedMotion` in `localStorage`. Every read and write is currently unguarded.
- **Audio**: a Web Audio synth. `ensureAudio()` creates the context lazily on first user
  gesture. `beep()` and `noiseBurst()` are the primitives, and `sfx.*` exposes named sounds.
- **Input**: keyboard (`keys[e.code]`), mouse on the canvas, and touch via a virtual
  joystick plus fire and bomb buttons. `firing` is the shared fire state.
- **HUD helpers**: `renderHearts`, `renderBombs`, `flashHit`, `flashBomb`, `showComboPop`,
  `showStageBanner`, `screenShake`, and the `announce()` live region for screen readers.
- **Layout**: `resize()` scales a fixed `BASE_W x BASE_H` (480 x 720) logical playfield to
  the window.
- **Game state and logic**: `resetGame()` initializes state, `update(dt)` advances the
  simulation, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `fireWeapon`, `useBomb`,
  `applyPowerUp`, `addScore`/`breakChain` (kill-chain multiplier), `loseLife`, `endGame`,
  and `togglePause`.
- **Bosses**: `updateBoss(dt)` and `killBoss()` drive boss fights, which are gated by stage.
- **Rendering**: `draw()` renders everything each frame. Helpers include `drawPlane`,
  `drawBossShip`, `drawClouds` (parallax), and `spawnExplosion`.
- **Main loop**: `loop(now)` runs on `requestAnimationFrame`, with `dt` clamped and
  `trackPerf(dt)` sampling frame time.
- **Startup**: the bottom of the IIFE reads saved settings, applies them, and then starts
  `requestAnimationFrame(loop)`.

## Conventions

- **Keep it a single file.** New game code belongs in `index.html`'s `<script>` block unless
  the user asks for a split. Avoid adding external dependencies or CDN links.
- **Stay inside the IIFE.** Do not add globals. Keep new state inside the closure.
- **Use `const` by default**, and `let` only for values that change. The file is written
  in strict mode.
- **Tuning lives in data tables.** Change balance by editing `DIFFICULTIES`, `ENEMY_TYPES`,
  `BOSSES`, `BOSS_PATTERNS`, and `THEMES` rather than hard-coding numbers in logic.
- **Respect the reduced-motion setting.** New screen effects (shake, flash, pulse) should
  check `reducedMotion` and skip or soften when it is on.
- **Keep touch working.** Any new control needs a touch path as well as a mouse or keyboard
  path. The layout must work at phone width with `viewport-fit=cover`.
- **Audio starts on user gesture.** Call `ensureAudio()` from input handlers, not at load.
- **Respect mute.** New sounds should go through the `sfx` layer so the mute toggle covers them.

## Verifying changes

There are no automated tests. For any gameplay or UI change:

1. Open `index.html` in a browser, or serve it statically.
2. Play through at least one stage and check the affected path: start, pause and resume,
   game over, and best-score persistence after a reload.
3. Check the touch layout at phone width if the change touches HUD or controls.
4. Check that mute and reduced-motion still behave.

If you cannot run a browser in the current environment, say so and verify by reading the
code. Do not claim it was tested.

## Git

- Development branch for this work: `claude/gifted-tesla-r2hs6v`.
- Commit messages are short, imperative, and describe the change, for example
  `Add Sky Fighter: Raiden-style vertical shoot-em-up game`.
- Do not open pull requests unless the user asks.
