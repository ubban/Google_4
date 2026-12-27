# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single-file HTML5 canvas game.

- `index.html` — the entire game: inline CSS (`<style>`), markup, and one IIFE-wrapped inline `<script>`. There is no build step, bundler, package manager, or test suite.
- `README.md` — minimal placeholder.

To run it, open `index.html` in a browser (or serve the directory with any static server). Nothing needs to be installed.

## Architecture of `index.html`

- **Layout:** `#container` holds the `<canvas id="gameCanvas">`, a HUD (`#hud`: score, best, multiplier, weapon, hearts, bombs), boss bar (`#bossBarWrap`), `#topBar` icon buttons (mute, reduced motion, pause), touch controls (`#touchControls`), and the start/pause/game-over `#overlay`.
- **Logical resolution:** `BASE_W = 480`, `BASE_H = 720`; `resize()` scales the canvas to fit the viewport.
- **Main loop:** `update(dt)` advances state, `draw()` renders, and `loop(now)` drives both via `requestAnimationFrame`.
- **Adaptive quality:** `trackPerf()` steps a `quality` level (0 full, 1 medium, 2 low) based on a rolling frame-time average.
- **Config tables (top of the script):**
  - `DIFFICULTIES` — easy / normal / hard: spawn rates, enemy speed, shoot chance, starting lives and bombs, boss HP multiplier.
  - `THEMES` — background palettes cycled per stage.
  - `ENEMY_TYPES` — `grunt`, `interceptor` (weaving), `tank` (4 HP, from stage 2).
  - `BOSSES` — six boss designs, one per stage cycle; attack patterns live in `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring).
  - `KILLS_PER_STAGE = 18` — kills required before a stage's boss appears.
- **Gameplay systems:** weapons (`VULCAN` and `LASER`, each with power levels), smart bombs (`useBomb`), kill-chain score multiplier (`addScore`, `breakChain`), power-ups (`life`, `bomb`, `weapon`; see `applyPowerUp`).
- **Persistence (`localStorage`):** `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Keep these keys stable so players keep their saved settings.
- **Audio:** Web Audio API, created lazily in `ensureAudio()` on first user gesture. Sounds are synthesized (`beep`, `noiseBurst`), not loaded from files.
- **Accessibility:** `announce()` writes to the `#srLive` live region; reduced-motion mode disables screen shake, flashes, and vignette pulse. Respect `prefers-reduced-motion` on the initial default.

## Controls (for reference when changing input code)

- Keyboard: Arrows/WASD move, Space fire, X or Shift bomb, P or Esc pause.
- Mouse: move to steer, click to fire.
- Touch: drag left zone to fly (virtual joystick), tap FIRE, tap BOMB.

Input is handled by `keydown`/`keyup` listeners on `window` (writing to a `keys` map keyed by `e.code`) and by pointer/touch handlers on the canvas and touch controls.

## Conventions

- Keep everything in `index.html` unless the user asks to split it. Do not introduce a build step, framework, or dependencies without an explicit request.
- Plain ES2015+ JavaScript, no modules, no external CDNs. The game should keep working offline from a single file.
- Use the existing config tables for tuning values rather than hard-coding new magic numbers in update/draw logic.
- Preserve the `'use strict'` IIFE scope; don't leak globals.
- Any new persisted setting needs a `skyfighter.*` key and must be read with a safe default.
- Match the existing code style: two-space indentation, single quotes in JS, short helper functions, and comments only where the logic is non-obvious.

## Verifying changes

There are no automated tests or linters. To verify a change:

1. Open `index.html` in a browser (desktop and, if touch-related, a mobile emulation).
2. Play through at least one stage transition and one boss fight on the affected difficulty.
3. Check the browser console for errors.
4. For rendering changes, check both normal and reduced-motion modes, and confirm the HUD still fits at narrow widths.

Playwright with the pre-installed Chromium is a good option for scripted checks; screenshots should be taken at device scale factor 2.

## Git

- Development branch for this work: `claude/gifted-tesla-ttq3sv`.
- Commit messages should be short and imperative, describing the gameplay or UI change.
- Do not commit local editor or OS files.
