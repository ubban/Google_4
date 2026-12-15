# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a single-page HTML5 canvas game called **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The entire game lives in one file:

- `index.html` (~1,670 lines): inline `<style>`, the markup for the canvas and HUD/overlay UI, and one `<script>` containing a single IIFE.
- `README.md`: placeholder only.

There is no build step, package manager, bundler, test suite, or linter. Do not add one unless asked. Open `index.html` in a browser to run it.

## Architecture (inside `index.html`)

The script is wrapped in `(function () { 'use strict'; ... })()`. Key sections, in file order:

- **DOM refs**: `getElementById` lookups for the canvas, HUD (`#score`, `#best`, `#mult`, `#weaponName`, `#weaponLvl`, `#hearts`, `#bombs`), boss bar, overlay, touch controls, and buttons. Renaming these IDs breaks the UI.
- **Persistence**: `localStorage` keys `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`.
- **Adaptive quality**: `trackPerf(dt)` samples the last 45 frame times and steps `quality` between 0 (full), 1 (medium), and 2 (low).
- **Config tables**: `DIFFICULTIES` (easy/normal/hard: spawn rates, enemy speed and fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six boss designs), `BOSS_PATTERNS`.
- **Audio**: Web Audio, created lazily by `ensureAudio()`. It runs on the first user gesture, which browsers require. Sound helpers are `beep()` and `noiseBurst()`. Mute is persisted.
- **Input**: keyboard handlers on `window`, a virtual joystick and buttons for touch, and mouse or pointer steering via `canvasPointFromEvent`.
- **Game logic**: `resetGame()`, `update(dt)`, `spawnEnemy()`, `spawnBoss()`, `fireWeapon()`, `useBomb()`, `applyPowerUp()`, `updateBoss(dt)`, `killBoss()`, `loseLife()`, `endGame()`, `togglePause()`.
- **Rendering**: `draw()` and helpers `drawPlane()`, `drawBossShip()`, `drawClouds()`, `spawnExplosion()`. Logical resolution is `BASE_W` x `BASE_H` (480 x 720), scaled to fit by `resize()`.
- **Loop**: `loop(now)` clamps `dt` to 0.05 s, then calls `update` and `draw` only while `running && !paused`.

Global state is held in module-level `let` variables inside the IIFE. Nothing is exported.

## Controls

- Mouse: move to steer, click to fire.
- Keyboard: arrows or WASD to move, Space to fire, X or Shift for bomb, P or Esc to pause.
- Touch: drag left side to fly, FIRE and BOMB buttons on the right.

## Working conventions

- **Keep it single-file and dependency-free** unless the user explicitly asks for a change in structure.
- **Preserve the IIFE scope.** Do not leak globals onto `window`.
- **Respect the audio gesture rule.** Any new sound must go through `ensureAudio()`, and never create an `AudioContext` at load time.
- **Respect reduced motion.** New screen effects (shake, flash, pulse) should check `reducedMotion`.
- **Keep frame-rate independence.** Game updates should scale by `dt`, and `dt` is already clamped, so do not reintroduce per-frame movement without it.
- **Keep the HUD and overlay in sync.** If you add a stat, update both the markup and the render function, and keep the screen-reader announcements (`announce()`) in mind.
- **Don't break mobile.** Keep `touch-action: none` on the canvas and the touch-control layout working at phone widths.
- **Verify in a browser.** There are no automated tests, so exercise changes by loading the page and playing through the affected path (menu, a stage, a boss, game over).

## Git

- Develop on `claude/gifted-tesla-ebxk6f`. Do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.
