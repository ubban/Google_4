# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up. The whole game lives in a single self-contained file, `index.html` (inline CSS, inline JavaScript, canvas rendering, WebAudio synthesized sound). There is no build step, no package manager, no test suite, and no external assets.

Files:

- `index.html` — the entire game (markup, styles, and script).
- `README.md` — minimal project title.
- `CLAUDE.md` — this file.

## Running the game

No build is required. Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server` from the repo root) and visit `http://localhost:8000/`.

## Architecture of `index.html`

- **Styles** (inline `<style>`, roughly lines 1–460): a fixed full-viewport `#container` holding a `#gameCanvas`, a HUD (`#hud`, `#weaponStat`, hearts and bomb indicators), and overlay screens. Respects `env(safe-area-inset-*)` and disables pinch/zoom and touch scrolling for mobile play.
- **Markup** (roughly lines 360–460): HUD, start/pause/game-over overlays, touch controls (movement joystick zone, fire button, bomb button), and the stage banner.
- **Script** (inline `<script>`, starting near line 460). Major sections, in order:
  - Storage keys (`skyfighter.*` in `localStorage`) for best score, mute, difficulty, and reduced motion.
  - Tuning tables: `DIFFICULTIES` (easy / normal / hard), `KILLS_PER_STAGE`, `THEMES` (background palettes cycled per stage), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES`.
  - Audio: a WebAudio synth (`ensureAudio`, `beep`, `noiseBurst`, `sfx`). No audio files are loaded.
  - Input: keyboard listeners, touch joystick, mouse aiming on the canvas, and the start/pause/mute/difficulty buttons.
  - Simulation: `resetGame`, `spawnEnemy`, `spawnBoss`, `fireWeapon`, `useBomb`, `update(dt)`, `applyPowerUp`, `updateBoss`, `loseLife`, `endGame`.
  - Boss attack patterns: the `BOSS_PATTERNS` array and the `fire*` helpers (radial, aimed spread, columns, spiral, cross, homing, double ring).
  - Rendering: `draw()` and its helpers (`drawPlane`, `drawBossShip`, `drawClouds`), driven by `loop(now)` via `requestAnimationFrame`.

Controls (for reference when changing input code):

- Move: arrow keys or `WASD`. Fire: `Space` (hold). Bomb: `X` or `Shift`. Pause: `P` or `Escape`.
- Touch: left-side joystick zone to move, on-screen fire and bomb buttons.

## Conventions

- Keep the game in one file unless the user asks for a split. Do not add a bundler, framework, or package manager without an explicit request.
- Keep the code plain ES2015+ JavaScript that runs in current evergreen browsers with no transpilation.
- Gameplay numbers belong in the tuning tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than scattered as magic numbers in the update loop.
- Frame-based logic should use the `dt` passed into `update(dt)` so that behavior stays consistent across refresh rates.
- Do not add external network calls, CDN scripts, or remote assets. Sound and graphics are generated in code, and the game should keep working offline.
- Preserve the mobile behavior: touch controls, safe-area insets, and no page scroll or zoom. Check any layout change at phone-sized viewports.
- Respect the `reducedMotion` setting when adding screen shake, flashes, or other motion effects. Respect `muted` for any new sound.
- Persist player settings only through the existing `skyfighter.*` `localStorage` keys, and wrap storage access so the game still runs when storage is unavailable.

## Verification

There are no automated tests or linters configured. When changing gameplay or rendering:

- Open the game in a browser and play through at least one stage, a boss fight, and a game over.
- Check the console for errors.
- For layout or input changes, test both a desktop viewport and a phone-sized viewport with touch emulation.

## Git

- Develop on the task branch, not the default branch. Commit with clear messages that describe the gameplay or code change.
- Do not commit local editor or OS files. Do not force-push.
