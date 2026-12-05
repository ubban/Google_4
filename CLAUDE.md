# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a single-file, browser-based Raiden-style vertical shoot-'em-up. There is no build step, no package manager, and no test suite.

Tracked files:

- `index.html` (~1,670 lines): the whole game. CSS lives in a `<style>` block (starts ~line 10), markup in the body (~line 363), and all JavaScript in one IIFE `<script>` block (starts ~line 422).
- `README.md`: a placeholder. It contains only the project title and a stray timestamp.

## Running the game

No install step is needed. Open `index.html` directly in a browser, or serve the directory with any static server, for example `python3 -m http.server` and then visit `http://localhost:8000`.

## Architecture (inside `index.html`)

The script is wrapped in `(function () { 'use strict'; ... })()`, so nothing leaks to `window`. Keep new code inside that wrapper.

- **Config tables** (top of script, ~lines 462-527): `DIFFICULTIES`, `THEMES` (sky palettes per stage), `ENEMY_TYPES`, `BOSSES`, `KILLS_PER_STAGE`, and the `STORAGE_*` keys. Balance changes should usually start here.
- **Persistence**: `localStorage` keys `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Every access is a bare `localStorage` call, so private-mode or blocked-storage browsers could throw. Wrap new storage calls in `try/catch` if you add more.
- **Adaptive quality**: `trackPerf` samples frame times and steps a `quality` level (0 full, 1 medium, 2 low) when frame rate drops or recovers.
- **Audio**: a Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`, and the `sfx` object). Audio starts only after a user gesture, which `ensureAudio()` handles.
- **Game state and logic**: `resetGame()`, `update(dt)`, `spawnEnemy`, `spawnBoss`, `fireWeapon`, `useBomb`, `applyPowerUp`, `loseLife`, `endGame`, and `togglePause`.
- **Boss patterns**: `BOSS_PATTERNS` holds the bullet-pattern functions (`fireRadial`, `fireCross`, `fireHomingSeeded`, and others), and `updateBoss` / `killBoss` drive them.
- **Rendering**: `draw()` runs each frame on a 2D canvas. Helpers include `drawPlane`, `drawBossShip`, `drawClouds`, and `renderHearts` / `renderBombs` for the DOM HUD. Canvas size comes from `BASE_W` = 480 and `BASE_H` = 720, scaled by `resize()`.
- **Main loop**: `loop(now)` clamps `dt` to 50 ms and runs `update` and `draw` only while `running && !paused`.
- **Input**: keyboard handlers (`keys[e.code]`), mouse on the canvas, and touch controls (joystick on `moveZone`, plus `fireBtn` and `bombBtn`).
- **Accessibility**: `announce()` writes to a live region (`#srLive`). Reduced-motion mode disables screen shake and related effects, and it defaults to the OS `prefers-reduced-motion` setting.

## Controls

- Move: arrow keys or WASD, mouse (move the pointer over the canvas to steer), or the touch joystick (drag left side).
- Fire: hold Space, or hold the mouse button, or hold the on-screen FIRE button.
- Bomb: `X` or Shift, or the bomb button.
- Pause: `P` or Escape.

## Conventions

- Keep the game in a single self-contained `index.html`, with no external dependencies or CDN links unless the user asks for one.
- Match the existing style: 2-space indentation, single quotes in JS, `const` by default, and small named helper functions.
- Use the existing config tables for tunable values instead of adding magic numbers to the update loop.
- Preserve the mobile layout. The viewport meta disables zoom, and `touch-action: none` is set on the canvas and controls.
- `index.html` uses LF line endings (no CRLF). Keep it that way.

## Verifying changes

There are no automated tests or linters. To check a change:

1. Load `index.html` in a browser and confirm there are no console errors.
2. Play through a stage, then check that: enemies spawn, weapons fire, bombs work, the boss appears after `KILLS_PER_STAGE` kills, and game over shows the correct best score.
3. Check that the difficulty buttons, mute, and reduced-motion toggles persist after a page reload.
4. Test on a narrow viewport or with touch emulation to confirm the controls still work.

## Git workflow

- Develop on the branch assigned for the session, and push with `git push -u origin <branch>`.
- Do not open pull requests unless the user asks for one.
- Commit only when asked, and never commit secrets.
