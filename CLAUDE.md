# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a single-page HTML5 canvas game called **Sky Fighter**, a Raiden-style vertical shoot-'em-up. All code lives in `index.html`: inline CSS in `<style>` (about lines 10–402), markup for the HUD and overlays, and one IIFE in a `<script>` block (about lines 422–end) that holds all game logic. `README.md` is a placeholder with no setup instructions.

There is no build step, no package manager, no bundler, and no test suite. Open `index.html` in a browser to run the game.

## Repository layout

- `index.html` — the entire game (markup, styles, and script).
- `README.md` — placeholder.
- `CLAUDE.md` — this file.

## Running and verifying changes

- Run locally by opening `index.html` directly, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by playing the game in a browser, and check the browser console for errors.
- For touch behaviour, test with a mobile viewport or device emulation. The touch joystick and fire/bomb buttons only appear on touch input.

## Code structure inside the script

The game logic is one closure with `'use strict'`. Key sections, roughly in file order:

- **DOM references and storage keys.** Persistent state uses `localStorage` with keys `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, and `skyfighter.reducedMotion`. Keep these names stable, or existing players lose their saved settings.
- **Adaptive performance.** `trackPerf` samples frame times and moves a `quality` level (0 full, 1 medium, 2 low) to keep the frame rate up.
- **Tuning tables.** `DIFFICULTIES` (spawn rates, enemy speed, shot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES` (six bosses, cycled by stage). Balance changes should go here first.
- **Audio.** Web Audio synth helpers (`beep`, `noiseBurst`, `panFor`). Audio is created lazily by `ensureAudio()` after a user gesture. Mute state is stored in `localStorage`.
- **Input.** Keyboard (arrows/WASD to move, Space to fire, X or Shift to bomb, P or Escape to pause), pointer/mouse, and a touch joystick plus on-screen buttons.
- **Game state and loop.** `resetGame`, `update(dt)`, `draw()`, and `loop(now)`. `update` handles movement, firing, collisions, scoring, and the kill-chain multiplier. `draw` renders everything to a single canvas.
- **Weapons and power-ups.** `fireWeapon`, `applyPowerUp` (types: `life`, `bomb`, `weapon`), and the weapon-level system (Vulcan and Laser, up to three levels).
- **Bosses.** `BOSS_PATTERNS` holds the bullet-pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring). `updateBoss` and `killBoss` drive each boss fight and its health bar.
- **Game flow.** `loseLife`, `endGame`, `togglePause`, and the overlay that shows start, pause, and game-over screens.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not add a build system, framework, or dependencies without asking.
- Match the existing style: two-space indentation, single quotes in JavaScript, `const` by default, and `camelCase` names. Put new tuning values in the existing constant tables rather than hard-coding them in logic.
- Keep the game usable with the keyboard, the touch controls, and reduced motion (`skyfighter.reducedMotion` and `prefers-reduced-motion`). If you add visual effects such as shake, flashes, or particles, respect the reduced-motion flag.
- Keep screen-reader announcements working through the `announce()` helper and the `srLive` live region when you add player-facing status messages.
- Do not remove or rename the storage keys listed above.

## Git workflow

- Develop on the branch specified for this session. Commit with clear messages and push with `git push -u origin <branch>`.
- Do not open a pull request unless the user asks for one.
