# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free browser game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The entire game is a single self-contained file, `index.html`, with inline CSS and one inline `<script>` block. There is no build step, no package manager, and no test suite.

Files:

- `index.html` — the whole game (markup, styles, and game logic).
- `README.md` — minimal project readme.
- `CLAUDE.md` — this file.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static file server (for example `python3 -m http.server` from the repo root) and visit it. Nothing needs to be installed.

## Code layout inside `index.html`

- `<head>`: viewport meta (locked zoom, `viewport-fit=cover`), theme color, and an inline SVG favicon.
- `<style>`: all styling. HUD, overlays, touch controls, and the vignette/flash effects are styled here. Keep styles inline in this block.
- `<body>`: the `#container` wrapper, the `#gameCanvas` canvas (base resolution 480×720, scaled by `resize()`), the `#hud`, overlay/menu markup (title, difficulty buttons, start button, final-stats panel), touch controls (`#touchControls`, `#moveZone`, `#fireBtn`, `#bombBtn`), and an `aria-live` region (`#srLive`) for screen-reader announcements.
- `<script>`: one IIFE wrapped in `'use strict'`. Sections, roughly in order:
  - DOM references (`const xxxEl = document.getElementById(...)`).
  - Storage keys (`skyfighter.*`) and persisted settings loaded from `localStorage`.
  - Tuning tables: `DIFFICULTIES` (easy/normal/hard spawn rates, enemy speed, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (VANGUARD through TITAN, cycled by stage).
  - Audio: a lazily created Web Audio context (`ensureAudio`), `beep` and `noiseBurst` helpers, and an `sfx` object of named sounds.
  - Input: keyboard (`keys` map), touch joystick and fire/bomb buttons, and mouse on the canvas.
  - Game state and loop: `resetGame`, `update(dt)`, `draw()`, and `loop(now)` driven by `requestAnimationFrame`.
  - Combat and content: `spawnEnemy`, `spawnBoss`, `BOSS_PATTERNS` (radial, spread, spiral, cross, homing, double-ring bullet patterns), `updateBoss`, `killBoss`, `maybeSpawnPowerUp` (life, bomb, and weapon power-ups), `applyPowerUp`, `useBomb`, `fireWeapon` (vulcan and laser), `loseLife`, `endGame`.
  - Rendering helpers: `drawPlane`, `drawBossShip`, `drawClouds`, `spawnExplosion`, `screenShake`, `flashHit` / `flashBomb`.
  - Pause and start: `togglePause`, and the start button handler that calls `resetGame()`.

Game-state variables (`player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`, `boss`) are module-level `let`s inside the IIFE.

## Persisted settings

The game stores these in `localStorage` (all reads/writes are plain, unguarded calls today):

| Key | Meaning |
| --- | --- |
| `skyfighter.bestScore` | Best score (number). |
| `skyfighter.muted` | `'1'` when sound is muted. |
| `skyfighter.difficulty` | `easy`, `normal`, or `hard`. |
| `skyfighter.reducedMotion` | `'1'` / `'0'`; defaults to the OS `prefers-reduced-motion` setting when unset. |

## Conventions

- Keep the game as a single file unless the user asks for a restructure. Do not add a bundler, framework, or npm dependencies without an explicit request.
- Keep all game tuning in the constant tables near the top of the script (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`, `KILLS_PER_STAGE`) rather than hard-coding numbers in logic.
- Preserve the `'use strict'` IIFE and avoid leaking globals.
- Game logic is frame-based using a `dt` delta; new movement or timers should scale with `dt` so behavior is stable across frame rates.
- Accessibility and input parity matter: any new action should work with keyboard, touch, and mouse where applicable, and new announcements should go through `announce()` so they reach the live region.
- Respect `reducedMotion` when adding screen shake, flashes, or other motion effects.
- Keep the layout working at phone width. The canvas scales to fit, and the HUD wraps.

## Testing and verification

There are no automated tests. To verify a change:

1. Open `index.html` in a browser (or serve the directory) and check the console for errors.
2. Start a game, then exercise the changed path: movement, firing, bombs, power-ups, boss fights, pause, and game over.
3. Check at least one desktop viewport and one narrow/touch viewport.

Headless browser checks are fine if a Playwright setup is available; do not add one to the repo without being asked.

## Git

- Development branch for this work: `claude/gifted-tesla-6qqt6f`. Push there, not to other branches, unless told otherwise.
- Commit messages should be short and descriptive of the gameplay or file change.
- Do not open pull requests unless the user asks for one.
