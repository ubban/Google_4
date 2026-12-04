# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a single-page HTML5 canvas game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up. The whole app lives in one file, `index.html` (inline `<style>` and one inline `<script>` IIFE). `README.md` is a one-line stub.

There is no build step, no package manager, no bundler, no test suite, and no linter configured. Do not add any of these unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests. Verify changes by loading the page and playing: check the title overlay, a full stage, the stage boss, pause (P/Esc), bomb (X/Shift), game over, and the mobile touch controls if the change touches input or layout.
- A headless Chromium is available in the cloud environment for screenshot or smoke checks; use `--no-sandbox` if launching it directly.

## Code structure (`index.html`)

- **Markup**: `#container` > `canvas#gameCanvas`, plus HUD (`#hud`, hearts, bombs, weapon/multiplier stats), an overlay card (title, stats, buttons), a vignette, a boss bar (`#bossName`), and mobile controls (joystick move zone, fire and bomb buttons).
- **Script**: a single IIFE. Major sections, in roughly file order:
  - Storage keys (`STORAGE_*`) and persisted settings (best score, mute, difficulty, reduced motion).
  - Tuning tables: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`.
  - Audio: Web Audio helpers (`ensureAudio`, `beep`, `noiseBurst`). Audio is created lazily on the first user gesture.
  - HUD and feedback helpers: hearts, bombs, hit flash, combo pops, stage banners, screen shake.
  - Resize and input: canvas scaled to a logical `BASE_W` x `BASE_H` (480 x 720); keyboard via `keys[e.code]`; touch joystick and buttons.
  - Game state and logic: `resetGame`, `update(dt)`, spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), weapons (`fireWeapon`, weapon levels), kill-chain scoring (`addScore`, `breakChain`), bombs (`useBomb`), boss attack patterns (`BOSS_PATTERNS`, `updateBoss`), `killBoss`, `loseLife`, `endGame`, `togglePause`.
  - Rendering: `draw()`, `drawPlane`, `drawBossShip`, cloud and sun layers.
  - Main loop: `loop(now)` uses `requestAnimationFrame`, clamps `dt` to 0.05 s, and calls `update` and `draw` only while running and not paused.

## Game rules to preserve

- Stages advance after `KILLS_PER_STAGE` (18) kills, then a boss spawns. Boss `i` uses `BOSSES[(stage - 1) % BOSSES.length]` with its matching entry in `BOSS_PATTERNS`. Killing the boss starts the next stage and cycles the theme.
- Difficulty (`easy` / `normal` / `hard`) sets spawn rate, enemy speed, enemy shot chance, starting lives, starting bombs, and boss HP multiplier.
- Weapons (Vulcan / Laser) have power levels from power-ups. Bombs clear the screen and damage bosses.
- Score uses a kill-chain multiplier that breaks when the chain ends.
- Best score is saved to `localStorage` under `skyfighter.bestScore` at game over.

## Controls

- Move: arrow keys or WASD. Mouse over the canvas moves the ship to the cursor. Fire: Space, or hold the mouse button on the canvas, or hold the fire button.
- Bomb: X or Shift. Pause: P or Escape.
- Touch: joystick on the left, fire and bomb buttons on the right.

## Conventions

- Keep the game in a single self-contained file unless the user asks for a split. Keep CSS in the `<style>` block and JS in the existing IIFE.
- Preserve the `localStorage` keys above so existing players keep their saved best score, mute, difficulty, and motion settings. Wrap new storage access in try/catch if it can run in private or blocked-storage contexts.
- Keep the layout working on phones (`touch-action: none`, safe-area insets, and the existing viewport meta). Do not introduce page scrolling.
- Match the existing style: 2-space indentation, single quotes in JS, `const`/`let`, and no new dependencies or external CDN scripts.
- When tuning balance, change the constant tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`) rather than hard-coding numbers in logic.

## Git

- Develop on the branch assigned for this session (currently `claude/gifted-tesla-lugqxy`). Do not push to other branches without permission.
- Do not open a pull request unless explicitly asked.
