# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single self-contained HTML5 canvas page.

Files:

- `index.html` (~1,670 lines): the whole game. Inline `<style>`, markup for the HUD/overlays/touch controls, and one inline `<script>` IIFE with all game logic. There is no build step, no package manager, and no external dependencies.
- `README.md`: a placeholder title only.

## Running and testing

- No build, install, or lint tooling exists. Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There is no test suite. Verify changes by loading the page and playing it. Check desktop keyboard controls and, where relevant, the touch layout (the page uses `touch-action: none` and fixed touch controls).
- Keep it dependency-free. Do not add a bundler, framework, or npm packages unless the user asks.

## Architecture of `index.html`

Everything lives inside one `(function () { 'use strict'; ... })()` block in the inline script.

- **Config tables** near the top of the script:
  - `DIFFICULTIES` (`easy` / `normal` / `hard`) sets spawn rates, enemy speed, enemy shoot chance, starting `lives`, starting `bombs`, and `bossHpMul`.
  - `KILLS_PER_STAGE` controls how many kills trigger the stage boss.
- **Persistence** uses `localStorage` with keys prefixed `skyfighter.`: `bestScore`, `muted`, `difficulty`, `reducedMotion`. Every access should stay wrapped so the game still works if storage is unavailable or blocked.
- **Game state** is plain module-level `let` variables (`score`, `lives`, `stage`, `kills`, `running`, `paused`, `gameOver`, etc.). `resetGame()` reinitialises them.
- **Main loop**: `update(dt)` advances the simulation, `draw()` renders to the canvas, and `loop(now)` drives both through `requestAnimationFrame`. A `trackPerf` helper also runs each frame.
- **Systems**, each as a function in the script:
  - Weapons: `fireWeapon`, with a Vulcan/Laser system at three power levels. Boss attack patterns are `fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, and `fireDoubleRing`.
  - Bombs: `useBomb` clears the screen and damages bosses.
  - Enemies and bosses: `spawnEnemy`, `spawnBoss`, `updateBoss`, `killBoss`, `drawBossShip`.
  - Power-ups: `maybeSpawnPowerUp` and `applyPowerUp` (weapon level, bomb, extra life).
  - Scoring: `addScore` with a kill-chain multiplier that `breakChain` resets.
  - Lives: `loseLife` and `endGame`.
  - Pause: `togglePause`.
- **Audio** is generated with the Web Audio API (`beep`, `noiseBurst`, and the `sfx` object). Audio starts only after a user gesture through `ensureAudio()`. Keep that rule so browsers do not block playback.
- **Input**: keyboard (`keys` map, keydown/keyup on `window`), mouse on the canvas (`canvasPointFromEvent`), and touch (a virtual joystick in `moveZone`, plus `fireBtn` and `bombBtn`). Device motion is available through `motionBtn`.
- **Accessibility**: an `srLive` live region announces game events through `announce()`. A reduced-motion setting disables screen shake and similar effects.
- **Layout**: the canvas scales with `resize()` and handles orientation changes. The HUD uses flex wrap and `clamp()` font sizes so it works at phone width.

## Conventions

- Keep the single-file structure unless the user asks for a split. Changes go in the existing sections of `index.html`.
- Match the existing style: two-space indentation, `const`/`let`, arrow functions for callbacks, and `camelCase` identifiers. Game constants are upper snake case when they are module-level tables.
- Tune gameplay through the `DIFFICULTIES` and boss/wave tables rather than hard-coding numbers in logic.
- Visual changes must work in the existing dark color scheme (`color-scheme: dark`, `#0b1d3a` theme color).
- Any new user-facing text goes through the HUD or overlay elements, and important events should also go through `announce()`.

## Git workflow

- Development branch: `claude/gifted-tesla-jf0swz`. Commit and push there. Do not push to `main` without explicit permission.
- Do not open pull requests unless the user asks for one.
- Keep commits focused and describe the gameplay or UI change in the message.
