# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single self-contained HTML5 canvas page:

- `index.html` (~1,670 lines): all markup, CSS, and JavaScript in one file. No build step, no package manager, no external assets (the favicon is an inline SVG data URI).
- `README.md`: placeholder title only.

There is no test suite, linter, or CI configuration in the repo.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server` from the repo root) and visit `http://localhost:8000/`.
- Verification is manual: play the game in a browser and check the behavior you changed. For desktop, check keyboard and mouse input. For mobile behavior, check the touch controls (or emulate touch in devtools).
- If you add a test or build tool, document the command here.

## Code layout inside `index.html`

The file is organized top to bottom as:

1. **`<style>`**: CSS for the canvas container, HUD (pill-style stats, heart lives, bomb icons), boss health bar, overlay card, touch controls, and the low-health vignette. Uses `clamp()`/`vw`-style sizing and `env(safe-area-inset-*)` for notched devices.
2. **`<body>` markup**: canvas, HUD elements, top bar (mute, reduced-motion, pause buttons), touch controls (move zone, joystick, FIRE and BOMB buttons), the start/game-over overlay with difficulty buttons, and an `aria-live` region for screen readers.
3. **`<script>`** (single IIFE-style scope, no modules):
   - **Persistence keys**: `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED`, all prefixed `skyfighter.` in `localStorage`. Reads and writes are direct; keep that in mind if you change a key's format.
   - **Tuning tables**: `DIFFICULTIES` (spawn rates, enemy speed and fire chance, starting lives and bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (sky gradients per stage), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES` (six bosses with colors and HP multipliers). Prefer changing these tables over hard-coding numbers in logic.
   - **Audio**: a lazily created `AudioContext` (`ensureAudio`) with synthesized `beep` and `noiseBurst` effects. Browsers only allow audio after a user gesture, so `ensureAudio()` is called from input handlers.
   - **Input**: keyboard handlers (`keydown`/`keyup` into a `keys` map keyed by `KeyboardEvent.code`), mouse steering and firing on the canvas (`mousemove`/`mousedown`), and touch handlers for the joystick and buttons.
   - **Game state and logic**: `resetGame`, `update(dt)`, `fireWeapon`, `useBomb`, `spawnEnemy`, `spawnBoss`, power-ups (`maybeSpawnPowerUp`, `applyPowerUp`), the kill-chain score multiplier (`addScore`, `breakChain`), and `loseLife`/`endGame`/`togglePause`.
   - **Boss attacks**: `BOSS_PATTERNS` plus helpers such as `fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, and `fireDoubleRing`. `updateBoss` and `killBoss` drive the boss phases.
   - **Rendering**: `draw()` and helpers (`drawPlane`, `drawBossShip`, `drawClouds`) on a canvas scaled to a fixed logical size (`BASE_W = 480`, `BASE_H = 720`) by `resize()`.
   - **Loop**: `loop(now)` runs on `requestAnimationFrame` and passes a clamped `dt` to `update` and `draw`.

## Controls (for reference when testing)

- Desktop: mouse to steer and click to fire; Arrow keys or WASD to move; Space to fire; X or Shift for a smart bomb; P or Esc to pause.
- Touch: drag in the left zone to fly, tap FIRE, tap BOMB.

## Conventions

- **Single file**: keep the game in `index.html` unless the user asks for a split. Do not add a bundler, framework, or npm dependency without asking.
- **No external network calls or CDN scripts**: the page should work offline from a file URL.
- **Mobile and accessibility**: preserve touch support, `viewport-fit=cover` safe-area handling, the reduced-motion toggle (screen shake, flashes, and pulse respect `reducedMotion`), and the `aria-live` announcements.
- **Persist only through the existing keys**: when adding a setting, follow the `skyfighter.*` naming and wrap new `localStorage` access so it does not throw in private browsing.
- **Frame-rate independence**: movement is scaled by `dt` (clamped to 0.05 s in the loop). Keep new movement and timers consistent with that.
- **Style**: match the existing 2-space indentation, single quotes in JavaScript, and `const`/`let` usage. Keep the sky-and-airplane visual language (shaded planes, glowing bullets) consistent with the current art.

## Git

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-2bzn08`). Do not push to other branches without explicit permission.
- Commit messages are short imperative summaries; describe the gameplay or UI change, not the file edit.
