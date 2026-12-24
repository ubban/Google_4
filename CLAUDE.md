# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

A small, dependency-free front-end project. The only app is **Sky Fighter**, a
Raiden-style vertical shoot-'em-up, shipped as a single self-contained file:

- `index.html` — all markup, CSS (`<style>`), and game logic (one inline
  `<script>` wrapped in an IIFE). HTML5 canvas, no frameworks, no build step.
- `README.md` — minimal; currently just the project name.

There is no `package.json`, bundler, test suite, or linter. Nothing needs to be
installed.

## Running it

Open `index.html` in a browser, or serve the directory with any static server
(e.g. `python3 -m http.server`). No build step is required.

## Architecture of `index.html`

Layout, top to bottom:

1. `<style>` — HUD pills, glassmorphic overlay card, touch controls, reduced-motion
   styles (`body.reduced-motion`), and `.sr-only` for screen-reader announcements.
2. `<div id="container">` — canvas (`#gameCanvas`), vignette/flash overlays, HUD,
   boss bar, combo/stage banners, top-bar buttons (mute, reduced motion, pause),
   touch controls, and the start/overlay card.
3. `<script>` — the game. Major sections, in source order:
   - **DOM refs and constants**: `STORAGE_*` localStorage keys
     (`skyfighter.bestScore`, `.muted`, `.difficulty`, `.reducedMotion`),
     `DIFFICULTIES` (easy/normal/hard tuning: spawn rates, enemy speed, shot
     chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES`
     (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank),
     `BOSSES` (six boss definitions, cycled by stage).
   - **Audio**: a lazily created Web Audio context (`ensureAudio`) with `beep`
     and `noiseBurst` helpers and an `sfx` object. Audio is only started after a
     user gesture.
   - **HUD and feedback**: hearts, bombs, combo pops, stage banner, screen shake,
     hit/bomb flashes, `announce()` for screen readers.
   - **Input**: keyboard (`keys` map), mouse steering and click-to-fire on the
     canvas, and touch (virtual joystick on the left, FIRE and BOMB buttons).
   - **Game state**: `resetGame()`, `update(dt)` (the per-frame simulation),
     `draw()` (rendering), and `loop(now)` (the `requestAnimationFrame` driver).
   - **Weapons and power-ups**: `fireWeapon()` (Vulcan/Laser, 3 levels),
     `applyPowerUp()`, `maybeSpawnPowerUp()`, `useBomb()`.
   - **Bosses**: `spawnBoss()`, `BOSS_PATTERNS` (radial, aimed spread, columns,
     spiral, cross, homing, double ring), `updateBoss()`, `killBoss()`,
     `drawBossShip()`.
   - **Scoring and lifecycle**: `addScore()` with the kill-chain multiplier
     (`breakChain()` resets it), `loseLife()`, `endGame()` (persists best score),
     `togglePause()`.
   - **Startup**: the start button handler, then `requestAnimationFrame(loop)`.

The game runs on a fixed logical canvas (`BASE_W = 480`, `BASE_H = 720`) that is
scaled to fit the viewport by `resize()`.

## Conventions

- **Single file.** Keep the game in `index.html` unless the user asks for a split.
  Don't introduce a build step, package manager, or external runtime dependency
  without asking.
- **No external network calls.** The page is self-contained (icons are inline
  SVG data URIs, sounds are synthesized). Don't add CDN links or remote assets
  without asking.
- **Persist settings through the `STORAGE_*` keys** and keep the `skyfighter.`
  prefix so existing player data keeps working.
- **Preserve accessibility hooks**: keep `aria-live` announcements via
  `announce()`, the reduced-motion toggle, and keyboard/touch parity with mouse
  controls.
- **Tuning lives in data tables** (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`,
  `THEMES`, `BOSS_PATTERNS`). Prefer adjusting those over hard-coding numbers in
  the update loop.
- Match the existing style: 2-space indentation, `const`/`let`, single quotes in
  JS, and the IIFE scope (don't add new globals).

## Verifying changes

There is no automated test suite. For gameplay or UI changes:

1. Load `index.html` in a browser (or via a static server) and check the console
   for errors.
2. Exercise the changed path: start a game, fire, use a bomb, collect a power-up,
   reach a boss, pause/resume, and game over.
3. Check both desktop (keyboard/mouse) and touch layouts if the HUD or controls
   changed.

If you can't run a browser, say so explicitly and verify by reading the code.

## Git

- Development branch for this session: `claude/gifted-tesla-kjrlkt`. Push there
  with `git push -u origin <branch>`; don't push to `main` without permission.
- Don't open a pull request unless asked.
- Commit messages: a short imperative summary line, then a body explaining the
  "why" when it isn't obvious (the existing commit history follows this style).
