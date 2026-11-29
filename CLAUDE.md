# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. The entire game is a single self-contained file, `index.html` (about 1,670 lines: inline `<style>`, markup, and one inline `<script>`). There is no build step, bundler, package manager, or test suite.

- `index.html` — the whole game (markup, CSS, and JS).
- `README.md` — minimal project title.

## Running and testing

- No install or build is needed. Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There is no automated test suite or linter configured. Verify changes by playing the game in a browser, ideally at both desktop and phone-sized viewports, and on both keyboard and touch input.

## Code layout inside `index.html`

The game script is one IIFE-style block starting around line 426. Key sections, roughly in file order:

- **DOM references** — `document.getElementById` lookups for HUD, overlays, and touch controls.
- **Persistence keys** — `localStorage` under the `skyfighter.*` prefix: `bestScore`, `muted`, `difficulty`, `reducedMotion`. Keep the prefix when adding keys.
- **Config tables** — `DIFFICULTIES` (spawn rates, lives, bombs, boss HP multiplier), `THEMES` (per-stage sky palettes, cycled by stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled by stage), and `KILLS_PER_STAGE` (18).
- **Audio** — Web Audio API synthesis (`beep`, `noiseBurst`, and the `sfx` map). Audio is created lazily on first user gesture via `ensureAudio()`.
- **Rendering** — `draw()` and helpers `drawPlane`, `drawBossShip`, `drawClouds`. Rendering uses the 2D canvas at a base resolution of 480×720 (`BASE_W`/`BASE_H`), scaled by `resize()`.
- **Input** — keyboard (`keys` map, keyed by `e.code`), mouse (steer and fire via canvas pointer), and touch (`joystick*` helpers plus fire/bomb buttons).
- **Gameplay** — `resetGame`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `applyPowerUp`, `fireWeapon`, `useBomb`, `update(dt)`, `updateBoss`, `killBoss`, `loseLife`, `endGame`, `togglePause`.
- **Boss attack patterns** — `fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`.
- **Main loop** — `loop(now)` drives `update` and `draw` with a delta-time step.
- **Adaptive quality** — `trackPerf` and a `quality` level (0 full, 1 medium, 2 low) that reduces effects when frame times slip.
- **Accessibility** — `announce()` writes to a live region (`srLive`), and a reduced-motion mode (user setting, defaulting to the `prefers-reduced-motion` media query) disables screen shake, flashes, and banner animation.

## Conventions

- Keep the game in one file unless the user explicitly asks to split it. Do not add a build step or package manager without asking.
- Use `const`/`let`, ES2015+ syntax, and no external dependencies. Do not add CDN scripts or fonts without asking.
- Match the existing style: two-space indentation, single quotes in JS, and config objects as literal tables near the top of the script.
- Game balance lives in the config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `KILLS_PER_STAGE`). Prefer tuning those values over adding special-case logic.
- Any new user-facing setting should persist under the `skyfighter.` key prefix and respect the reduced-motion and mute preferences.
- Preserve touch support. Controls must work with both keyboard and touch, since `touch-action: none` and the on-screen joystick/buttons are part of the design.

## Git

- Development branch: `claude/gifted-tesla-bzcm4t`. Push there; do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.
