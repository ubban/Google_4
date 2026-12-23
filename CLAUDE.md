# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser as a single self-contained HTML5 canvas page.

- `index.html` — the entire game: markup, CSS (`<style>`), and JavaScript (`<script>`), with no external dependencies.
- `README.md` — minimal project readme.

There is no build step, no package manager, no bundler, and no test suite. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`) and visit it. No install is required.

## Code layout (`index.html`)

- **Markup** (`<body>`): `#container` wraps `#gameCanvas`, the HUD (`#hud`, `#hearts`, `#bombs`, `#score`, `#best`, `#mult`, weapon labels), boss bar (`#bossBarWrap`), combo/stage banners, top bar buttons (`#muteBtn`, `#motionBtn`, `#pauseBtn`), touch controls (`#touchControls`), and the start/game-over overlay (`#overlay`, `#overlayCard`, `#diffRow`).
- **Script**: one IIFE wrapping everything. Key sections, in source order:
  - Element lookups and `STORAGE_*` keys (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`).
  - Adaptive quality (`trackPerf`) — drops render quality when frame time is high.
  - Tuning tables: `DIFFICULTIES` (easy/normal/hard), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`.
  - Audio: `ensureAudio`, `beep`, `noiseBurst`, and the `sfx` table. Audio is created lazily on the first user gesture.
  - UI helpers: `renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`, `screenShake`, `announce` (screen-reader live region).
  - Input: keyboard (`keys`), touch joystick and buttons, and mouse-on-canvas.
  - Game state and logic: `resetGame`, `spawnEnemy`, `spawnBoss`, `fireWeapon`, `useBomb`, `update(dt)`, `applyPowerUp`, `updateBoss`, `killBoss`, `loseLife`, `endGame`, `togglePause`.
  - Rendering: `drawPlane`, `drawBossShip`, `drawClouds`, `draw()`.
  - Main loop: `loop(now)`, started with `requestAnimationFrame`.

## Controls (for reference when changing input code)

- Move: arrow keys / WASD, mouse over the canvas (steers the ship), or the touch joystick (drag left side).
- Fire: hold Space, click/hold the mouse on the canvas, or the fire button (touch).
- Bomb: `X` or Shift (keyboard) or the bomb button (touch).
- Pause: `P` or Escape, or the pause button.

## Conventions

- Keep the game as a single file unless the user asks for a split. Preserve the single IIFE and `'use strict'`.
- Use `const`/`let`, arrow functions, and the existing naming style (camelCase for functions and variables, UPPER_SNAKE for constant tables and storage keys).
- Game-balance numbers live in the tuning tables at the top of the script (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `KILLS_PER_STAGE`) and in `BOSS_PATTERNS`. Prefer changing those over hard-coding values in logic.
- Persistence uses `localStorage` with the `skyfighter.*` keys above. If you change the meaning of a stored value, handle old values gracefully.
- Respect the reduced-motion setting (`reducedMotion`, `body.reduced-motion`) when adding screen effects, and keep the screen-reader announcements (`announce`) working for important state changes.
- Keep mobile working: any new control needs a touch path as well as a keyboard/mouse path, and should respect the `touchControls` layout.
- Do not introduce external libraries, CDNs, or network calls.

## Git workflow

- Development branch for this repo: `claude/gifted-tesla-9a82sa`. Commit and push there; do not push to other branches without explicit permission.
- Do not open a pull request unless the user explicitly asks for one.
- Write clear commit messages describing what changed and why.

## Verifying changes

Since there is no test suite, verify by:

1. Opening `index.html` in a browser (or a headless browser) and confirming there are no console errors.
2. Playing through the affected path: start, fire, pick up power-ups, use a bomb, pause/resume, lose a life, reach game over, and check the best score persists after reload.
3. For balance changes, playing at least one full stage and one boss fight on each difficulty you touched.
4. Checking the layout at mobile widths when HUD, overlay, or touch controls change.
