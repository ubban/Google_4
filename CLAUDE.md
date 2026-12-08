# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs in the browser. The whole game is a single self-contained file, `index.html`: HTML markup, CSS in a `<style>` block, and JavaScript in a `<script>` block. There are no dependencies, no bundler, no package manager, and no build step.

Other files:
- `README.md` is a stub with no project documentation.
- There is no test suite, linter configuration, or CI config in the repository.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static file server. Nothing needs to be installed or compiled.

## Code layout (`index.html`)

- **`<style>` (roughly lines 10–360):** dark color scheme; HUD, overlay, difficulty buttons, touch controls, and a `body.reduced-motion` block that disables shake, flashes, and pulses.
- **`<body>` markup (roughly lines 362–420):** the `#gameCanvas` canvas, HUD stats (`#score`, `#best`, `#mult`, `#weaponStat`, `#hearts`, `#bombs`), boss bar, combo and stage banners, top bar buttons (mute, reduced motion, pause), touch controls (`#moveZone`, `#fireBtn`, `#bombBtn`), and the start/pause overlay (`#overlay`).
- **`<script>` (starts roughly line 422):** one IIFE (`'use strict'`) containing everything:
  - DOM references and `localStorage` keys (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`).
  - Audio: synthesized with the Web Audio API (`beep`, `noiseBurst`, and the `sfx` table). No audio files.
  - Config tables: `DIFFICULTIES` (easy / normal / hard), `KILLS_PER_STAGE`, enemy types (`grunt`, `interceptor`, `tank`), and boss palettes (`VANGUARD` through `TITAN`).
  - Canvas sizing: logical size is `BASE_W × BASE_H` = 480 × 720, scaled to fit the window.
  - Input: keyboard, mouse, and touch handlers, plus a virtual joystick on touch devices.
  - Game state and logic: `resetGame`, `update(dt)`, weapon and boss firing patterns (`fireRadial`, `fireAimedSpread`, `fireSpiralBurst`, `fireHomingSeeded`, etc.), `updateBoss`, `killBoss`, `loseLife`, `endGame`, `togglePause`.
  - Rendering: `draw()` with helpers such as `drawPlane`, `drawBossShip`, and `drawClouds`, driven by a `requestAnimationFrame` loop (`loop(now)`).

Everything is in one closure, so nothing is exposed on `window`. Keep new code inside that IIFE unless there is a reason not to.

## Conventions

- **Keep it a single file.** Do not split out modules, add a build step, or add dependencies unless the user asks for that change.
- **Preserve the vanilla-JS style:** `const`/`let`, plain functions, direct DOM access by id, and no framework.
- **Tune gameplay through the config tables** (`DIFFICULTIES`, enemy and boss definitions) rather than hard-coding numbers in the update or draw logic.
- **Respect the reduced-motion setting.** Any new screen shake, flash, or pulse effect should check `reducedMotion` (and the `body.reduced-motion` CSS rules) the way existing effects do.
- **Keep the mobile layout working.** The canvas scales with the viewport, and touch controls are shown for touch devices. Check changes to the HUD or controls at phone width.
- **Persist player preferences only through the existing `skyfighter.*` localStorage keys**, and wrap any new storage access so it does not break when storage is unavailable.

## Verifying changes

There are no automated tests or linters. To verify a change:
1. Open `index.html` in a browser (or serve the folder) and check the browser console for errors.
2. Play through the affected path: start, fire, use a bomb, collect a power-up, clear a stage kill quota to reach a boss, lose a life, and game over.
3. Check the difficulty buttons, mute, reduced-motion toggle, and pause, if the change touches them.
4. Check touch controls and the layout at a narrow (phone) viewport if the change touches the HUD, overlay, or controls.

## Git

- Development branch for this work: `claude/gifted-tesla-1emixx`.
- Do not open a pull request unless the user asks for one.
