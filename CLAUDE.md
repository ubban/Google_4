# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

Sky Fighter — a Raiden-style vertical shoot-'em-up that runs in the browser. The whole game is a single self-contained file, `index.html` (inline CSS and one inline `<script>` IIFE, no build step, no dependencies, no network calls). `README.md` is a placeholder.

## Repository layout

- `index.html` — the entire game: markup (HUD, overlay, touch controls), styles, and game logic.
- `README.md` — minimal placeholder.
- `CLAUDE.md` — this file.

There is no package.json, test suite, linter, or build pipeline. Do not add one unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests. Verify changes by playing the game in a browser (desktop keyboard/mouse and, where relevant, touch emulation) and checking the console for errors.

## Code structure inside `index.html`

The script is one IIFE. Major sections, roughly in file order:

- **DOM refs and storage keys** — `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` (all `localStorage`, prefixed `skyfighter.`).
- **Performance scaling** — `trackPerf` adjusts a `quality` level (0 full, 1 medium, 2 low) from frame times.
- **Tuning tables** — `DIFFICULTIES` (spawn rates, enemy speed/fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, selected by `(stage - 1) % BOSSES.length`).
- **Audio** — lazily created `AudioContext`; `beep` and `noiseBurst` helpers. Respects the mute setting.
- **Input** — `keys` map keyed by `KeyboardEvent.code`; mouse/pointer steering on the canvas; a virtual joystick and FIRE/BOMB buttons for touch.
- **Game state** — `player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`, `boss`; reset by `resetGame()`.
- **Systems** — `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, combo/chain scoring (`addScore`, `breakChain`), `useBomb`, `fireWeapon`, `applyPowerUp`, boss attack patterns (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`), `updateBoss`, `killBoss`, `loseLife`, `endGame`, `togglePause`.
- **Rendering** — `draw()` with helpers `drawPlane`, `drawBossShip`, `drawClouds`; screen shake and flash/vignette effects are DOM overlays.
- **Main loop** — `update(dt)` then `draw()` inside `loop(now)` via `requestAnimationFrame`.

## Controls (keep these in sync with the on-screen hint)

- Move: arrow keys or WASD; mouse/pointer also steers.
- Fire: Space (or mouse click / FIRE button).
- Bomb: X or Shift (or BOMB button).
- Pause: P or Esc.
- Mute, reduced-motion toggle, and pause also have top-bar buttons.

The control hint text lives in `#controlsHint` in the overlay markup. Update it whenever bindings change.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not introduce a bundler, framework, or external CDN dependencies.
- Preserve the existing style: 2-space indentation, `const`/`let`, plain DOM APIs, single-quoted JS strings.
- Game tuning lives in the constant tables at the top of the script. Prefer changing those over hard-coding numbers in logic.
- Respect `prefers-reduced-motion` and the in-game reduced-motion toggle when adding any shake, flash, or pulse effect.
- Keep the layout usable at phone width: the page locks scrolling (`overflow: hidden`, `touch-action: none`), so new UI must fit within the viewport and remain reachable by touch.
- Screen-reader announcements go through `announce()` / `#srLive`; use it for important state changes.
- Persist player settings only through the existing `skyfighter.*` keys. The current `localStorage` calls are not wrapped in try/catch; new storage access should be, since storage can throw in private windows or with blocked site data.

## Git

- Development branch for this work: `claude/gifted-tesla-6jxnm9`. Do not push to other branches without explicit permission.
- Do not open pull requests unless explicitly asked.
