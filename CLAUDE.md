# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single static page. There is no build step, no package manager, and no test suite.

Files:

- `index.html` (about 1,670 lines): the entire game. Inline `<style>`, the HTML/HUD markup, and one inline `<script>` IIFE that drives an HTML5 `<canvas>`.
- `README.md`: a one-line title. Keep it short.
- `CLAUDE.md`: this file.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server, for example `python3 -m http.server 8000`. Nothing needs to be installed.

## Architecture (inside `index.html`)

The script is wrapped in an IIFE with `'use strict'`. Its sections run roughly in this order:

1. **DOM references and constants.** Element lookups by id, `STORAGE_*` localStorage keys (`skyfighter.*`), `BASE_W = 480` by `BASE_H = 720` logical resolution, `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (one per stage, with sky gradient, cloud, and sun colours), `ENEMY_TYPES`, and `BOSSES`.
2. **Settings and persistence.** Best score, mute, difficulty, and reduced-motion are read from and written to `localStorage`. Every access is a plain call with no try/catch, so private-mode or blocked-storage failures would throw.
3. **Audio.** A lazily created `AudioContext` (`ensureAudio`) plus `beep` and `noiseBurst` helpers. Sound is synthesized; there are no audio files.
4. **Input.** Keyboard (`keydown`/`keyup` on `e.code`), pointer and canvas handling (`canvasPointFromEvent`), and a touch joystick plus fire and bomb buttons for touch devices.
5. **Game state and loop.** `resetGame`, `update(dt)`, and `draw()`, driven by `requestAnimationFrame` in `loop(now)`. `dt` is clamped to 50 ms. Pausing is handled by `togglePause`. Lives and bombs are handled by `loseLife` and `useBomb`. Game over runs through `endGame`.
6. **Weapons and power-ups.** `fireWeapon` and `applyPowerUp` manage Vulcan/Laser weapons with three power levels, bomb pickups, and extra-life pickups.
7. **Enemies and bosses.** `spawnEnemy`, `spawnBoss`, and `updateBoss`. Boss attacks are data-driven: an array of `BOSS_PATTERNS` that call helpers such as `fireRadial`, `fireAimedSpread`, `fireSpiralBurst`, and `fireHomingSeeded`.
8. **Rendering.** `drawPlane`, `drawBossShip`, `drawClouds` (parallax layers), `flashHit`, `screenShake`, and the `draw()` pass.

Scoring uses a kill-chain multiplier (`addScore`, `breakChain`). Stages advance every `KILLS_PER_STAGE` kills. Each stage ends with a boss.

## Conventions

- **Keep it one file.** The game is deliberately a single self-contained HTML document. Do not split out modules, a bundler, or a framework unless the user asks.
- **No external dependencies.** Do not add CDN scripts, fonts, or images. Audio and graphics are generated in code.
- **Match the existing style.** Two-space indentation, single quotes in JS, `const` by default, arrow functions for callbacks, and small named helper functions.
- **Gameplay numbers live in the constant tables.** Tune difficulty in `DIFFICULTIES`, stage look in `THEMES`, and enemy and boss stats in `ENEMY_TYPES` and `BOSSES`, rather than hard-coding values inside update logic.
- **Preserve the mobile layout.** The page is designed for phone widths with a touch overlay. Check `resize()` and the `touchControls` markup before changing layout or viewport settings.
- **Preserve accessibility hooks.** Keep the `aria-live` announcer (`announce`), the reduced-motion setting, and the labelled buttons when changing UI.
- **Storage keys are a public contract.** Do not rename `skyfighter.*` keys without a migration, or players lose their saved best score and settings.

## Controls (for reference when testing)

- Move: arrow keys or WASD (keyboard), mouse position (move to steer), or the on-screen joystick (touch).
- Fire: hold Space (keyboard), hold the mouse button (click to fire), or hold the fire button (touch). Firing state is tracked by `keys['Space']` and the `firing` flag.
- Bomb: X or Shift, or the bomb button.
- Pause: P or Escape.

## Testing and verification

There is no automated test suite. To verify a change:

1. Open `index.html` in a browser (or a Playwright-driven Chromium) and check the browser console for errors.
2. Play one full run on each difficulty if the change touches gameplay numbers.
3. Check the phone-width layout with touch emulation if the change touches HUD, overlay, or controls.
4. Confirm the best score persists across a reload.

If you add tests later, put them in a separate directory and document the command here.

## Git

- Development branch for this work: `claude/gifted-tesla-wdeiqy`. Commit and push there.
- Use clear, imperative commit subjects, and describe gameplay or visual changes in the body.
