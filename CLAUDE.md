# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs entirely in the browser. The whole game is a single self-contained file, `index.html`, with inline `<style>` and `<script>` blocks. There is no build step, no bundler, no package manager, and no external dependencies.

Other files:
- `README.md`: minimal project title only.

## Running and testing

- Open `index.html` directly in a browser, or serve the directory with any static file server (for example `python3 -m http.server`).
- There is no automated test suite, linter, or build. Verify changes by playing the game in a browser.
- When checking visual or layout changes, test both desktop and a narrow/touch viewport. The viewport meta disables user zoom, and touch controls are shown on touch devices.

## Code layout inside `index.html`

- `<style>`: all CSS. HUD, overlay, and touch-control styles live here. Colors use the dark theme (`color-scheme: dark`).
- `<body>`: the HUD (`#hud`), the `#gameCanvas` canvas, the start/pause overlay (`#overlay`), the boss health bar, the touch controls (`#touchControls`, `#moveZone`, `#fireBtn`, `#bombBtn`), and the mute, motion, and pause buttons.
- `<script>`: one IIFE. Sections, roughly in order:
  - DOM references and `STORAGE_*` keys (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`)
  - `announce()` and `trackPerf()` (screen-reader live region and frame-time tracking)
  - Config tables: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`
  - Audio: `ensureAudio()`, `beep()`, `noiseBurst()`, and the `sfx` map. Audio is built with the Web Audio API and is muted via the mute toggle.
  - Rendering helpers: hearts and bombs HUD, `drawPlane()`, `drawBossShip()`, `drawClouds()`
  - Game state: `resetGame()` sets up the `player` object and the stage/score state
  - `update(dt)` (game logic), `updateBoss(dt)`, and `draw()` (rendering)
  - Input: `keydown`/`keyup` handlers and pointer/touch handlers
  - `loop(now)`: `requestAnimationFrame` loop. `dt` is clamped to 0.05 s.

## Game design reference

Keep these values consistent when changing gameplay. Look them up in the code rather than trusting this list if they drift.

- **Difficulty** (`DIFFICULTIES`): `easy`, `normal` (default), `hard`. Each sets spawn rate, enemy speed, enemy fire chance, starting lives, starting bombs, and boss HP multiplier.
- **Stages**: `KILLS_PER_STAGE` (18) is the kill count used for stage progression. Each stage uses a theme from `THEMES`, cycling through the six themes with `(stage - 1) % THEMES.length`.
- **Enemies** (`ENEMY_TYPES`): `grunt` (1 HP), `interceptor` (fast, weaving, 1 HP, from stage 1), `tank` (4 HP, from stage 2).
- **Bosses** (`BOSSES`): six bosses with distinct colors and HP multipliers, appearing in order.
- **Weapons**: `vulcan` and `laser`. A weapon power-up toggles between them. Fire delay is 0.15 s for vulcan and 0.1 s for laser.
- **Smart bombs**: a limited stock per difficulty, shown in the HUD.
- **Score**: a best score is saved in `localStorage`.

## Controls

- Move: arrow keys or WASD (keyboard), or the on-screen joystick on touch devices.
- Fire: Space, or the fire button on touch devices.
- Smart bomb: `X` or Shift.
- Pause: `P` or Escape.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not add a build system or external dependencies without asking.
- Keep the code style of the surrounding file: 2-space indentation, `const`/`let`, and one IIFE with no globals.
- Put new tunable values in the existing config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding magic numbers in logic.
- Respect reduced-motion preferences. The game reads `prefers-reduced-motion` and has a motion toggle. New screen shake, flashes, or large animations should honor this setting.
- Keep accessibility hooks working: the `srLive` live region receives announcements through `announce()`.
- Persist user preferences through the existing `STORAGE_*` keys rather than inventing new ones.
- Keep audio and visual effects tied to the mute and motion toggles.

## Git workflow

- Develop on the branch specified for the session. Do not push to other branches without permission.
- Do not open pull requests unless the user explicitly asks.
- Keep commits focused. Gameplay changes and CSS/layout changes are best committed separately.
