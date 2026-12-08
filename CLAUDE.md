# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free browser game called **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The entire game lives in a single file, `index.html`, with inline CSS and an inline `<script>`. `README.md` is a placeholder and has no run instructions.

There is no build step, package manifest, test suite, linter, or CI configuration in the repo. Do not invent commands for these. If you add tooling, document it here.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static file server. No install is needed.

## Repository layout

- `index.html`: the whole game (markup, styles, and script).
- `README.md`: placeholder.
- `CLAUDE.md`: this file.

## Code architecture (`index.html`)

The script is one IIFE-style block of plain JavaScript that uses the Canvas 2D API and Web Audio. Key pieces, in the order they appear:

- **DOM references**: elements are looked up once at the top (`canvas`, `#overlay`, `#hud`, `#touchControls`, and so on).
- **Persistence**: `localStorage` keys are namespaced with `skyfighter.`:
  - `skyfighter.bestScore`
  - `skyfighter.muted`
  - `skyfighter.difficulty`
  - `skyfighter.reducedMotion`
  - Every read and write should tolerate storage being unavailable.
- **Difficulty**: `DIFFICULTIES` holds `easy`, `normal`, and `hard` settings (spawn timing, enemy speed, shot chance, starting lives and bombs, boss HP multiplier). `KILLS_PER_STAGE` controls stage progression.
- **Content tables**: `THEMES` (per-stage visuals), `ENEMY_TYPES` (grunt, interceptor, tank, with `minStage` gating), and `BOSSES` (one per stage, cycled with `(stage - 1) % BOSSES.length`).
- **Audio**: `ensureAudio()` lazily creates the `AudioContext` on the first user gesture. Sound effects are synthesized with `beep()` and `noiseBurst()` and grouped under `sfx`. Mute state persists.
- **Rendering**: the game draws at a fixed logical size of `BASE_W` x `BASE_H` (480 x 720) and `resize()` scales the canvas to fit the viewport, capped at 1.6x.
- **Input**: keyboard (`keys`), mouse (steer toward the cursor and click to fire), and touch (a left-side joystick in `moveZone`, plus FIRE and BOMB buttons). Touch input is detected with `isTouchDevice`.
- **Game state**: module-level `let` variables (`player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`, `boss`, `score`, `lives`, `stage`, and so on). `resetGame()` reinitializes them.
- **Loop**: `loop(now)` calls `update(dt)` and then `draw()` each frame via `requestAnimationFrame`. `trackPerf()` adjusts a `quality` level (full, medium, low) when frame times are poor.
- **Weapons**: `player.weapon` is either `'vulcan'` or `'laser'`. The HUD label comes from `weaponLabel()`.
- **Bombs**: `useBomb()` clears enemy bullets, destroys on-screen enemies (awarding points), and deals a fixed 24 damage to the boss. `maxBombs` and `bombCount` track stock.
- **Boss fights**: `spawnBoss()` and `updateBoss()` run when `stageKills` reaches `KILLS_PER_STAGE`. A boss has a telegraph state before attacks.

## Conventions

- Keep the game as a single file unless the user asks for a split. Do not add a framework or bundler without a clear reason.
- Stick to plain JavaScript and browser APIs. Do not add external CDN dependencies without asking.
- Use the existing naming and style: `camelCase` for functions and variables, `UPPER_SNAKE_CASE` for constant tables, and `STORAGE_*` constants for storage keys.
- When adding a new enemy, boss, or theme, extend the matching table (`ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than adding a special case in the update loop.
- Any new user-facing setting that should persist needs a `skyfighter.`-prefixed storage key and a try/catch-safe read.
- Preserve the mobile layout. The page is meant to work at phone width with touch controls, and the viewport meta disables user scaling.
- Respect `prefers-reduced-motion`. Screen shake, flashes, and pulses are gated by `reducedMotion`.

## Verification

Since there are no automated tests, verify changes by opening `index.html` in a browser and playing through the affected path:

- Start a game on each difficulty you changed.
- Check that the HUD updates for score, lives, bombs, and weapon.
- Confirm a boss fight still triggers after `KILLS_PER_STAGE` kills.
- Check the touch controls if you changed input or layout.
- Check the browser console for errors.

## Git

- The default working branch for this session is `claude/gifted-tesla-ubqxeq`.
- Commit messages should describe the change in the imperative mood.
