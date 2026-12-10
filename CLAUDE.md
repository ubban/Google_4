# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. The entire game is one self-contained file, `index.html`, with inline CSS and one inline `<script>` block (starts around line 422). There is no build step, no bundler, no package manager, and no test suite. `README.md` is only a placeholder title.

## Running and checking changes

- Open `index.html` directly in a browser, or serve the directory with any static server.
- No automated tests, linter, or build exist. Verify changes by loading the game and playing through the affected behavior. For touch changes, also check a narrow/mobile viewport.
- Keep the file dependency-free. Do not add external scripts or stylesheets unless the user asks for them.

## Code layout inside `index.html`

- **Head / CSS (approx. lines 1–360):** CSS variables are not used. Colors are literal hex values. The HUD (`#hud`), overlays, touch controls (`#touchControls`), and buttons are styled here. The page uses `overflow: hidden` and `touch-action: none`. The canvas is sized by `resize()`.
- **Markup (approx. lines 362–420):** `#container` holds the `<canvas id="gameCanvas">`, HUD elements (score, multiplier, weapon, hearts, bombs), boss bar, banners, top buttons (`#muteBtn`, `#motionBtn`, `#pauseBtn`), touch controls, and `#overlay` (start/game-over card).
- **Script (approx. lines 422–1669):**
  - Persistence keys: `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED`, all prefixed `skyfighter.`.
  - Tuning tables: `DIFFICULTIES` (spawn rate, enemy speed, enemy fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES`, `ENEMY_TYPES` (grunt, interceptor, tank; each with `minStage`), and `BOSSES`.
  - Audio: `ensureAudio()`, `beep()`, `noiseBurst()`, Web Audio based. Audio starts only after a user gesture.
  - Rendering helpers: `drawPlane`, `drawBossShip`, `drawClouds`, and `draw()`.
  - Game logic: `resetGame()`, `update(dt)`, `spawnEnemy()`, `spawnBoss()`, `maybeSpawnPowerUp()`, `fireWeapon()`, `useBomb()`, `applyPowerUp()`, `loseLife()`, `killBoss()`, `endGame()`, `togglePause()`.
  - Boss attacks: `BOSS_PATTERNS` and the `fire*` pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring). `updateBoss(dt)` drives them.
  - Main loop: `loop(now)` clamps `dt` to 0.05 s, calls `trackPerf(dt)`, then `update(dt)` and `draw()` only when `running && !paused`.
- **Input:** Keyboard handlers at the `keydown`/`keyup` listeners (approx. line 769), touch joystick functions (`joystickStart/Move/End`), and canvas pointer handling (`canvasPointFromEvent`).

## Controls

- Move: arrow keys / WASD (via the `keys` map), mouse (move to steer, click to fire), or the on-screen joystick on touch devices.
- Fire: Space (hold). Touch: FIRE button.
- Bomb: X or Shift. Touch: BOMB button.
- Pause: P or Escape.

## Game rules to keep in mind

- Difficulty is `easy`, `normal` (default), or `hard`, chosen with `setDifficulty()` and saved to localStorage.
- Stages advance every `KILLS_PER_STAGE` kills. Once that threshold is reached, a boss is spawned about 1.2 s later (`bossWarned` prevents repeats). Boss HP is scaled by the difficulty's `bossHpMul`.
- Weapon level, score multiplier, and combo chain (`addScore`, `breakChain`) are part of core state. Changes to scoring should keep these consistent.
- The best score is stored in localStorage under `skyfighter.bestScore` and updated in `endGame()`.

## Conventions

- Keep changes inside `index.html` unless there is a clear reason to split files. If you split anything, update this file.
- Follow the existing style: 2-space indentation, single quotes in JS, `const`/`let`, and small named functions.
- Preserve accessibility hooks: the live region `#srLive` and the `announce()` helper are used for screen-reader updates. Use `announce()` for new status messages.
- Respect the reduced-motion setting (`reducedMotion`, `skyfighter.reducedMotion`) for any new screen shake, flashes, or pulsing effects. Existing effects are gated on it.
- Storage access must tolerate failures (private mode, blocked storage). Wrap localStorage calls in try/catch if you add new ones.
- Mobile layout must work at phone width with no horizontal page scroll. Touch controls only appear when `isTouchDevice` is true.

## Git

- Development branch for this work: `claude/gifted-tesla-f8baku`. Do not push to other branches without permission.
- Do not open pull requests unless asked.
