# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a single-page HTML5 canvas vertical shoot-'em-up (Raiden-style). There is no build step, package manager, or test suite.

Files:

- `index.html` — the entire game: markup, CSS (inline `<style>`), and JavaScript (inline `<script>`, starting around line 422).
- `README.md` — minimal project stub.

## Running the game

No install or build is needed. Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000
```

## Architecture (inside `index.html`)

The script is a single `(function () { 'use strict'; ... })();` block of plain JavaScript with no modules or dependencies. Main areas, in rough source order:

- **Config constants**: `STORAGE_*` localStorage keys (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`), `DIFFICULTIES` (easy/normal/hard tuning: spawn rate, enemy speed, shot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), and the boss design table (`VANGUARD`, `BEHEMOTH`, `SPECTER`, `DREADNOUGHT`, `WRAITH`, `TITAN`).
- **Performance**: `trackPerf` adapts a `quality` level (0 full, 1 medium, 2 low) from average frame time.
- **Audio**: a Web Audio synth (`beep`, `noiseBurst`, `sfx.*`). Audio is created lazily via `ensureAudio()` after a user gesture.
- **UI/HUD**: `renderHearts`, `renderBombs`, `showStageBanner`, `showComboPop`, `screenShake`, `flashHit`, plus a screen-reader live region via `announce()`.
- **Input**: keyboard (`keys[]`, `keydown`/`keyup`), mouse on the canvas, and touch (virtual joystick, FIRE and BOMB buttons).
- **Game state**: top-level `let` variables (`score`, `lives`, `stage`, `kills`, `running`, `paused`, `gameOver`, etc.). `resetGame()` initializes them.
- **Gameplay**: `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `fireWeapon` (Vulcan or Laser, with power levels), `useBomb`, `update(dt)`, `applyPowerUp`, and the boss attack patterns (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`) driven by `updateBoss`.
- **Flow**: `killBoss` advances the stage, `loseLife`, `endGame` (persists the best score), `togglePause`.
- **Rendering**: `draw()` renders everything, using `drawPlane`, `drawBossShip`, and `drawClouds` for parallax layers.
- **Main loop**: `loop(now)` drives `update` and `draw` with a delta-time step.

Keep the file self-contained. Do not add a bundler, framework, or external dependency unless the user asks for it.

## Controls (for reference when testing)

- Desktop: mouse to steer and click to fire, or Arrows/WASD to move, Space to fire, X or Shift for a bomb, P or Esc to pause.
- Touch: drag left side to fly, tap FIRE, tap BOMB.

## Conventions

- Keep to plain ES2015+ JavaScript and the existing style: 2-space indentation, single quotes, semicolons, `const`/`let`, and code kept inside the main IIFE.
- Persist user settings only through the existing `STORAGE_*` keys, and wrap localStorage access so the game still runs if storage is blocked.
- Keep the game playable on mobile: respect the viewport meta, `touch-action: none`, and the existing safe-area insets.
- Respect `reducedMotion` for any new screen shake, flashing, or particle effects.
- When changing tuning, edit `DIFFICULTIES`, `KILLS_PER_STAGE`, or the boss table rather than hard-coding numbers in the update loop.

## Verification

There is no automated test suite or linter. To verify a change:

1. Open `index.html` in a browser (or use the pre-installed Playwright/Chromium) and play through at least one stage.
2. Check the browser console for errors on load and during play.
3. For HUD or layout changes, check both a desktop viewport and a phone-sized viewport.
4. For gameplay changes, exercise all three difficulties and confirm the best score persists after a reload.

## Git

- Development branch for this work: `claude/gifted-tesla-dnokj9`. Push there with `git push -u origin <branch>`.
- Do not open pull requests unless the user explicitly asks.
- Commit messages should describe the gameplay or code change in the imperative mood.
