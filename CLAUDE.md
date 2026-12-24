# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a
Raiden-style vertical shoot-em-up built as a single self-contained HTML5 canvas page.

| File        | Purpose                                                        |
|-------------|----------------------------------------------------------------|
| `index.html`| The entire game: inline `<style>`, markup, and one IIFE `<script>` |
| `README.md` | Placeholder title only                                         |

There is no build step, no package manager, no test suite, and no server-side code.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server
(for example `python3 -m http.server`). No dependencies need to be installed.

## Architecture of `index.html`

The file has three parts, in order:

1. **`<style>`** (around lines 10–359): HUD, glassmorphic overlay card, touch controls,
   boss bar, and the `.reduced-motion` class that disables shake, flash, and pulse effects.
2. **Markup** (around lines 360–420): `#container` holding the `<canvas id="gameCanvas">`,
   the HUD (`#hud`), boss bar, combo/stage popups, top-bar buttons, touch controls,
   start/pause overlay (`#overlay`), and a screen-reader live region (`#srLive`).
3. **`<script>`** (around lines 422–1667): a single `(function () { 'use strict'; ... })();`
   IIFE. Nothing is exposed on `window`, so keep new code inside the IIFE.

Inside the script, the rough layout is:

- **DOM handles and constants**: element lookups at the top; `STORAGE_*` keys
  (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`,
  `skyfighter.reducedMotion`).
- **Tuning tables**: `DIFFICULTIES` (spawn rates, enemy speed and fire chance, lives,
  bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (six sky palettes cycled by
  stage), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES` (six bosses, cycled).
- **Audio**: a lazily created `AudioContext` (`ensureAudio`) with `beep` and
  `noiseBurst` helpers. Audio is muted by the toggle and persisted.
- **Input**: keyboard handler on `window` (arrows/WASD move, Space fire, X/Shift bomb,
  P/Esc pause), mouse and touch on the canvas, and a virtual joystick plus FIRE and
  BOMB buttons for touch devices.
- **Game state and loop**: `resetGame`, `update(dt)`, `draw()`, and `loop(now)` driven by
  `requestAnimationFrame`. `dt` is clamped to 50 ms. `trackPerf` adapts a `quality` level
  (0–2) from the average frame time.
- **Weapons and power-ups**: `fireWeapon` (Vulcan/Laser, 3 levels), `applyPowerUp`,
  `useBomb` (limited smart bombs that clear the screen and damage bosses).
- **Bosses**: `spawnBoss`, `updateBoss`, `killBoss`, and the `BOSS_PATTERNS` array of
  bullet patterns (radial, aimed spread, columns, spiral, cross, homing, double ring).
- **Scoring**: `addScore`, a kill-chain multiplier (`breakChain` resets it), and
  best-score persistence in `endGame`.
- **Rendering**: `drawPlane`, `drawBossShip`, `drawClouds` (parallax), `spawnExplosion`,
  and `screenShake`. Drawing respects `reducedMotion` and `quality`.

## Conventions

- **Keep it a single file.** The project is deliberately one HTML file with no
  dependencies. Do not add a bundler, framework, or external asset without asking first.
- **Match the existing style.** Two-space indentation, single quotes in JS, `const`/`let`,
  arrow functions for callbacks, and section comments written as `// ---------- Name ----------`.
- **Keep tuning in the constant tables.** Balance changes (speeds, HP, spawn rates,
  scores) belong in `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, or `BOSS_PATTERNS`, not
  scattered through update logic.
- **Respect accessibility settings.** New visual effects such as shake, flashes, or
  pulses must check `reducedMotion`. Announcements for assistive tech go through
  `announce()`.
- **Persist settings through the existing `STORAGE_*` keys.** Use `localStorage` inside
  a `try`-safe pattern if you add new state, and namespace any new key with `skyfighter.`.
- **Test by playing.** There is no automated test suite. After a change, load the page in
  a browser and check the affected path: start, fire, bomb, pause, stage change, boss fight,
  game over, and the touch controls if the change touches input.

## Git and branches

- Default development branch for automated work: `claude/gifted-tesla-l9ug30`.
- Commit messages follow the existing style: a short imperative subject line, then a body
  explaining the change.
- Do not open pull requests unless explicitly asked.
