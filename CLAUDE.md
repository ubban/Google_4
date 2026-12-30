# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a small, dependency-free browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up rendered on an HTML5 `<canvas>`.

- `index.html` — the entire game: markup, CSS (inline `<style>`), and JavaScript (inline `<script>`).
- `README.md` — one-line project title only.

There is no build step, package manager, bundler, test suite, or linter. Open `index.html` in a browser to run it.

## Layout of `index.html`

- `<head>` (about lines 1–9): meta tags, title, and an inline SVG favicon.
- `<style>` (about lines 10–361): dark color scheme, HUD pills, glassmorphic overlay card, touch controls, and responsive sizing.
- `<body>` (from about line 362): `#gameCanvas` (line ~363), the start/pause overlay, HUD elements (score, best, multiplier, weapon, hearts, bombs, boss bar), mute/motion/pause buttons, a screen-reader live region (`#srLive`), and touch controls (`#moveZone` joystick, `#fireBtn`, `#bombBtn`).
- `<script>` (from about line 422): a single IIFE (`(function () { 'use strict'; ... })();`) containing all game logic. Nothing is exported to `window`.

## Game architecture (inside the IIFE)

- **Loop:** `requestAnimationFrame(loop)`. Each frame computes `dt` (capped at 0.05 s), calls `trackPerf(dt)`, then if `running && !paused` runs `update(dt)` followed by `draw()`.
- **Adaptive quality:** `quality` ranges 0 (full) to 2 (low), stepped up or down from a rolling 45-frame average of `dt`. Visual effects should respect this value.
- **Configuration tables:** `DIFFICULTIES` (easy / normal / hard: spawn rates, enemy speed and fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES` (six bosses, each with its own colors and HP multiplier). Tune balance here rather than in scattered literals.
- **Boss attacks:** `BOSS_PATTERNS` holds the bullet patterns (radial, aimed spread, columns, spiral, cross, homing, double ring) used by `updateBoss`.
- **Weapons and power-ups:** `fireWeapon` (Vulcan/Laser, three levels), `applyPowerUp`, `maybeSpawnPowerUp`, and `useBomb` (limited smart bombs that clear the screen and damage bosses).
- **Scoring:** `addScore` applies a kill-chain multiplier; `breakChain` resets it.
- **Lives and game over:** `loseLife`, `endGame`, and `togglePause`.
- **Audio:** a Web Audio context created lazily by `ensureAudio()`; sound effects are built from `beep` and `noiseBurst`. The mute state is kept in `muted`.
- **Input:** keyboard (`window` keydown/keyup into a `keys` map), mouse on the canvas, and touch via the on-screen joystick and buttons. Touch-only controls live in `#touchControls`.
- **Persistence:** `localStorage` keys, all prefixed `skyfighter.`:
  - `skyfighter.bestScore`
  - `skyfighter.muted`
  - `skyfighter.difficulty`
  - `skyfighter.reducedMotion`

  Wrap any new storage access so a blocked or unavailable `localStorage` does not break the game.
- **Accessibility:** `prefers-reduced-motion` seeds `reducedMotion` (user-overridable and persisted). Announce important state changes through `announce()`, which writes to `#srLive`.
- **Rendering:** all drawing uses the 2D context. The logical play field is `BASE_W` × `BASE_H` (480 × 720), scaled by `resize()`.

## Conventions

- Keep the game in the single `index.html` file unless the user asks for a split. Do not add npm dependencies, build tooling, or external CDN scripts without explicit approval.
- Keep new JavaScript inside the existing IIFE and `'use strict'` mode. Do not introduce globals.
- Prefer constants and the existing config tables over new magic numbers.
- Reuse the helpers already present (`beep`, `noiseBurst`, `spawnExplosion`, `announce`, `flashHit`, `screenShake`) before adding parallel ones.
- Respect `reducedMotion` and `quality` when adding screen shake, flashes, particles, or parallax effects.
- Keep styling consistent with the existing HUD pill and glassmorphic overlay patterns.

## Verifying changes

There are no automated tests. For any gameplay or UI change:

1. Open `index.html` in a browser (or serve the directory with any static server).
2. Play through the start screen, at least one stage, a boss fight, bomb use, pause/resume, and game over.
3. Check the touch layout at a narrow viewport and the keyboard controls on desktop.
4. Confirm best score, mute, difficulty, and reduced-motion settings persist across a reload.
5. Watch the browser console for errors.

Say clearly in your reply which of these checks you ran and which you could not.

## Git workflow

- Develop on the branch assigned for the session; do not push to other branches without explicit permission.
- Write commit messages that describe the gameplay or code change, not just the file touched.
- Do not open a pull request unless the user asks for one.
