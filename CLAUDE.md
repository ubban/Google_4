# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

**Sky Fighter** — a Raiden-style vertical shoot-'em-up that runs in the browser. The entire game (HTML, CSS, and JavaScript) lives in a single file, `index.html` (~1,670 lines). `README.md` is only a placeholder title.

There is no build step, package manager, bundler, framework, or test suite. Nothing needs to be installed.

## Running it

- Open `index.html` directly in a browser, or serve the folder with any static server (for example `python3 -m http.server` and visit `http://localhost:8000`).
- For a quick visual check, use the Playwright/Chromium setup available in the environment and load the file via `file://` or a local server.

## Code layout inside `index.html`

- **`<style>` (about lines 10–362):** all CSS, including the HUD, overlays, touch controls, and layout.
- **`<body>` (about lines 363–421):** the `<canvas id="gameCanvas">`, HUD elements, the start/pause overlay (`#overlay`), and touch controls (`#touchControls`, `#moveZone`, `#fireBtn`, `#bombBtn`).
- **`<script>` (from about line 422):** one IIFE (`'use strict'`) containing all game logic. Nothing is exported to `window`. Key sections, in order:
  - DOM references and `STORAGE_*` keys
  - Adaptive performance (`trackPerf` lowers/raises a `quality` level based on frame time)
  - Tuning tables: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (sky palettes per stage), `ENEMY_TYPES`, `BOSSES`
  - Audio: `ensureAudio`, `beep`, `noiseBurst`, and the `sfx` object
  - Input: keyboard (`keys` map), joystick touch controls, mouse steering on the canvas
  - Game state and flow: `resetGame`, `update(dt)`, `togglePause`, `loseLife`, `endGame`
  - Weapons and bombs: `fireWeapon`, `applyPowerUp`, `useBomb`
  - Bosses: `BOSS_PATTERNS` (bullet patterns such as radial, spiral, cross, homing), `updateBoss`, `killBoss`
  - Rendering: `draw`, `drawPlane`, `drawBossShip`, `drawClouds`
  - `loop(now)` drives `update` and `draw` via `requestAnimationFrame`. `dt` is clamped to 50 ms.

## Conventions

- **Keep it one file.** Do not split out modules, add a bundler, or introduce dependencies unless the user asks for it.
- **Use the existing style:** `const`/`let`, arrow functions for callbacks, and short helper functions. Keep the surrounding IIFE scope; do not add globals.
- **Tune gameplay through the constant tables** (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`, `BOSS_PATTERNS`) instead of hard-coding magic numbers in update/draw code.
- **Game coordinates** use a fixed logical canvas of `BASE_W = 480` × `BASE_H = 720`. The `resize()` function scales it to the viewport. Keep new positions and sizes in those units.
- **Frame-rate independence:** multiply movement and timers by `dt` (seconds). Don't assume 60 fps.
- **Persistence:** `localStorage` keys are prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Wrap new storage access in care for private-mode/blocked-storage failures, and keep the prefix for any new key.
- **Accessibility:** respect the reduced-motion setting (`screenShake` and flashes check `reducedMotion`). Announce important state changes through `announce()` (the `#srLive` live region). Keep the controls hint in `#controlsHint` accurate when you change controls.
- **Mobile:** test changes that affect input or layout at phone width. Touch and mouse paths are separate; update both when you change one.

## Controls (for reference when changing input)

- Keyboard: Arrows/WASD move, Space fire, X or Shift bomb, P or Esc pause.
- Mouse: move to steer, hold to fire, click to fire.
- Touch: drag left zone to fly, tap FIRE, tap BOMB.

## Verifying changes

There are no automated tests or linters. Before reporting a change as done:

1. Load the page in a browser and check for console errors (a JavaScript syntax error breaks the entire game).
2. Start a game, then exercise the area you changed (movement, a weapon, a boss, the pause/game-over flow).
3. If the change affects layout or input, check it at a phone-sized viewport as well as desktop.

If you cannot run the game in the environment, say so explicitly and limit claims to what was checked by reading the code.

## Git

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-rmbmi2`). Do not push to other branches without permission.
- Commit only when asked, and keep commits focused on one change.
