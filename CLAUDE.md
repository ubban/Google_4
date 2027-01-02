# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up implemented as a single-page HTML5 canvas game.

| File        | Purpose                                                        |
|-------------|----------------------------------------------------------------|
| `index.html`| The entire game: inline CSS, DOM markup, and one IIFE `<script>`. |
| `README.md` | Minimal project readme (currently just the title).             |

There is no build step, package manager, test suite, or bundler. Do not add one unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the folder with any static server (for example `python3 -m http.server`).
- Verify changes by playing the game in a browser: start a game, check the HUD, fire, use a bomb, pause, and confirm the boss fight renders. A passing syntax check is not enough for gameplay changes.
- For layout changes, check both desktop and a narrow/touch viewport, since the HUD and touch controls are responsive.

## Code structure (`index.html`)

- **Markup**: `#container` holds `#gameCanvas`, the `#hud` (score, best, multiplier, weapon, hearts, bombs), `#bossBarWrap`, `#comboPop`, `#stageBanner`, `#topBar` (mute, reduced-motion, pause), `#touchControls`, and `#overlay` (title card, difficulty buttons, start button, controls hint).
- **Styles**: one `<style>` block in `<head>`. Dark color scheme; the HUD is a pill-style bar with glassmorphic overlay cards.
- **Script**: one `'use strict'` IIFE. Key sections, in file order:
  - DOM references and `STORAGE_*` keys (`localStorage` persistence for best score, mute, difficulty, and reduced motion).
  - Adaptive performance (`trackPerf`) that steps render quality up or down based on frame time.
  - Tuning tables: `DIFFICULTIES`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`, `KILLS_PER_STAGE`.
  - Audio: `ensureAudio`, `beep`, `noiseBurst`, and `EXPLODE_SFX`. Audio is created lazily on the first user gesture.
  - Game loop pieces: `resetGame`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `fireWeapon`, `useBomb`, `update(dt)`, `applyPowerUp`, `updateBoss`, `killBoss`, `loseLife`, `endGame`, `togglePause`.
  - Boss attack patterns: `BOSS_PATTERNS` and the `fire*` helpers (radial, aimed spread, columns, spiral, cross, homing, double ring).
  - Rendering: `draw`, `drawPlane`, `drawBossShip`, `drawClouds`, with a `loop(now)` driven by `requestAnimationFrame` and `dt` capped at 50 ms.
  - Input: keyboard (`keys[e.code]`), mouse/pointer steering and fire, and touch joystick plus FIRE/BOMB buttons.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split it. Stay vanilla JS and canvas; no frameworks or external CDNs.
- Tuning values live in the constant tables near the top of the script. Prefer changing those over hard-coding numbers in logic.
- Respect the accessibility features: screen-reader announcements go through `announce()` (`#srLive`), and reduced-motion mode must continue to suppress screen shake, flashes, and the low-health pulse.
- Any new persisted setting should use a `skyfighter.*` localStorage key, following the existing pattern.
- Keep the game pausable: new timed state must respect `paused` and `running`.
- Keep the `controlsHint` text in the overlay in sync with the actual key and touch bindings.

## Controls reference

- Keyboard: arrows/WASD to move, Space to fire, X or Shift to bomb, P or Esc to pause.
- Mouse: move to steer, click to fire.
- Touch: drag in the left zone to fly, tap FIRE, tap BOMB.

## Git workflow

- Develop on the branch specified for the session (currently `claude/gifted-tesla-766aep`). Do not push to other branches without permission.
- Do not open pull requests unless explicitly asked.
- Commit messages: a short imperative summary line, followed by a body explaining the why when it is not obvious.
