# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single self-contained HTML5 canvas page.

- `index.html` — the entire game: markup, CSS (in a `<style>` block), and JavaScript (one IIFE in a `<script>` block). No external assets, libraries, or network calls.
- `README.md` — minimal project title only.

There is no package manager, build step, bundler, test suite, or linter. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static file server. No install step is needed.

## Code layout inside `index.html`

The script is one IIFE. Roughly in order:

1. **DOM refs** — `document.getElementById(...)` lookups for HUD, overlay, touch controls, and buttons.
2. **Storage keys** — `skyfighter.*` keys in `localStorage` (best score, mute, difficulty, reduced motion).
3. **Config tables** — `DIFFICULTIES`, `THEMES` (stage backdrops), `ENEMY_TYPES`, `BOSSES`, plus `KILLS_PER_STAGE`.
4. **Audio** — a Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`). Sounds are generated, not loaded.
5. **Rendering helpers** — `drawPlane`, `drawBossShip`, `drawClouds`, and the main `draw()`.
6. **Game logic** — `update(dt)`, spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), weapons (`fireWeapon`), bombs (`useBomb`), boss attack patterns (`BOSS_PATTERNS`, `updateBoss`), and `loseLife` / `endGame`.
7. **Input** — keyboard listeners, virtual joystick and buttons for touch, and mouse handlers on the canvas.
8. **Loop** — `loop(now)` drives `update` and `draw` through `requestAnimationFrame`, with `dt` clamped to 50 ms. `trackPerf` lowers a `quality` level when frame time is high.

## Gameplay and controls reference

- Movement: Arrows or WASD; mouse on desktop; drag-to-fly joystick on touch.
- Fire: Space (hold), mouse button, or the FIRE button.
- Bomb: `X` or `Shift`, or the BOMB button. Bombs clear enemy shots and damage bosses.
- Pause: `P` or `Esc`.
- Weapons: `vulcan` and `laser`, each with a power level. The weapon-swap power-up toggles between them.
- Difficulty (`easy` / `normal` / `hard`) sets lives, bombs, spawn rate, enemy shoot chance, and boss HP multiplier.
- Stages advance after `KILLS_PER_STAGE` kills; each stage ends in a boss fight.

## Conventions

- **Keep it one file.** New code goes in `index.html` unless the user asks for a split. Do not introduce a framework, a bundler, or CDN dependencies.
- **Stay in the existing style.** Use `const`/`let`, plain functions, and the config-table pattern for new enemies, bosses, difficulties, and themes.
- **Preserve the storage keys.** Changing a `skyfighter.*` key resets players' saved best score, mute, difficulty, and motion settings.
- **Respect reduced motion.** Effects such as `screenShake` and flashes should honor the `reducedMotion` flag.
- **Keep touch and keyboard parity.** A new control needs both a keyboard binding and a touch/mouse path, and the `controlsHint` text should be updated to match.
- **Accessibility.** Announcements go through the `srLive` live region via `announce()`.
- **Frame-rate independence.** Gameplay updates use `dt` in seconds; do not hard-code per-frame motion.

## Verifying changes

No automated tests exist. After editing game code:

1. Load `index.html` in a browser and check the browser console for errors.
2. Play through start, a stage transition, a boss fight, bomb use, pause/resume, and game over.
3. Check both keyboard and touch-emulation controls if the change touches input.

When a change is UI-visible, a screenshot or a headless-browser run is the most direct check.

## Git

- Develop on the branch the session was started on (currently `claude/gifted-tesla-ksaju0`). Do not push to other branches without permission.
- Write short, imperative commit messages that describe the gameplay or code change.
