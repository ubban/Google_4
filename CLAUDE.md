# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-em-up written as a single-page HTML5 canvas game.

- `index.html` — the entire game: markup, CSS (`<style>`), and JavaScript (`<script>`) in one file.
- `README.md` — minimal project stub.

There is no build step, no package manager, no bundler, and no test suite. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`) and visit it. No install is required.

## Code layout inside `index.html`

- **Markup** (`<body>`): `#container` holds the `<canvas id="gameCanvas">`, the HUD (`#hud`), boss bar (`#bossBarWrap`), `#topBar` icon buttons (mute, reduced motion, pause), touch controls (`#touchControls`), and the start/pause overlay (`#overlay`, `#overlayCard`).
- **Script**: one IIFE wrapping everything, with `'use strict'`. Sections are marked with `// ---------- Name ----------` comments, in this order:
  - DOM element lookups and storage keys (`STORAGE_*`)
  - Adaptive performance (`quality` level 0–2, driven by frame timing in `trackPerf`)
  - Tuning data: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (sky palettes per stage), `ENEMY_TYPES`, `BOSSES`
  - Audio (`ensureAudio`, `beep`, `noiseBurst`, sfx table)
  - HUD helpers (hearts, bombs, combo pops, stage banner, screen shake)
  - Input (keyboard, touch joystick, fire/bomb buttons, mouse)
  - Game state (`resetGame`), drawing (`drawPlane`, `drawBossShip`, `draw`), spawning, scoring (`addScore`, `breakChain`), weapons (`fireWeapon`), `update(dt)`, power-ups (`applyPowerUp`), boss attack patterns (`BOSS_PATTERNS`, `updateBoss`, `killBoss`), life/game-over (`loseLife`, `endGame`), pause (`togglePause`)
  - Main loop (`loop`) and the start button handler

## Conventions

- Keep the game in a single `index.html` unless the user asks to split it. Don't introduce external dependencies, CDNs, or frameworks.
- Game tuning lives in the constant tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`, `THEMES`). Prefer changing those over hard-coding numbers in logic.
- Time-based logic uses `dt` in seconds (clamped to 0.05 in the loop). Keep new movement and timers frame-rate independent.
- Persistent settings use `localStorage` with the `skyfighter.*` key prefix (best score, mute, difficulty, reduced motion). Keep that prefix for any new keys.
- Respect the reduced-motion setting: screen shake, flashes, and pulses should check `reducedMotion` / the `reduced-motion` body class.
- Accessibility: announce important state changes through the `#srLive` live region via `announce()`.
- Input must work on both desktop (keyboard and mouse) and touch devices. If you add a control, wire up both.

## Controls (for reference when testing)

- Move: mouse, Arrow keys, or WASD. Touch: drag the left zone.
- Fire: Space (hold), or click/drag with mouse, or the FIRE button.
- Bomb: `X` or Shift, or the BOMB button.
- Pause: `P` or Esc, or the pause button.

## Git and workflow

- Default working branch for this session: `claude/gifted-tesla-u0y1a8`. Do not push to other branches without explicit permission.
- Do not create pull requests unless the user explicitly asks.
- Commit messages should be descriptive and explain the gameplay or code change, not just the file touched.

## Verifying changes

Since there is no test suite, verify by loading `index.html` in a browser and playing through the affected behavior (start, fire, bomb, pause, stage transition, boss fight, game over, and mobile layout if touch code changed). Check the browser console for errors.
