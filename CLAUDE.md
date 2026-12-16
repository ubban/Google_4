# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single-page HTML5 canvas game.

- Everything lives in `index.html`: markup (~lines 1–421), CSS (inline `<style>`), and one IIFE-wrapped `<script>` (~lines 422–end) that holds all game logic, rendering, audio, and input.
- `README.md` is a placeholder and contains no game documentation.
- There is no build step, package manager, bundler, test suite, or linter. No `package.json` exists.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`). No install step is needed. Persistence (best score, mute, difficulty, reduced motion) uses `localStorage`, which works on any origin.

## Code structure (inside the `<script>`)

The script is a single `'use strict'` IIFE. Major sections, in rough file order:

- **DOM refs and constants**: element lookups, `STORAGE_*` keys (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`).
- **Adaptive performance**: `trackPerf` samples frame times and steps a `quality` level (0 full, 1 medium, 2 low).
- **Config tables**:
  - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rates, enemy speed, shoot chance, starting lives and bombs, boss HP multiplier.
  - `KILLS_PER_STAGE` (18) and `THEMES` (six sky palettes, cycled per stage).
  - `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`) and `BOSSES` (six bosses with HP multipliers).
- **Audio**: lazily created `AudioContext` (`ensureAudio`), with `beep` and `noiseBurst` synthesis. Muted state persists.
- **Input**: keyboard (`keys[e.code]`), mouse/pointer on the canvas, and touch joystick plus fire/bomb buttons, shown when `isTouchDevice` is true.
- **Game state and loop**: `resetGame`, `update(dt)`, `draw()`, and `loop(now)` driven by `requestAnimationFrame`. Rendering is fully canvas-based.
- **Weapons and bosses**: `fireWeapon` (Vulcan/Laser, 3 power levels), `applyPowerUp`, the boss attack pattern functions, `BOSS_PATTERNS`, `updateBoss`, and `killBoss`.
- **Lifecycle**: `loseLife`, `endGame` (writes best score to storage), `togglePause`.

## Controls (for reference when testing)

- Move: arrow keys / WASD (movement via `keys`), or mouse on the canvas, or touch joystick.
- Fire: Space (hold) or the on-screen fire button.
- Bomb: `X` or Shift.
- Pause: `P` or Escape.

## Conventions

- Keep the game as a single self-contained HTML file unless the user asks for a restructure. Do not introduce a build system or external dependencies without asking.
- Preserve the `'use strict'` IIFE. Do not leak new globals; expose nothing on `window` unless needed.
- Add new tuning values to the existing config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding magic numbers in update or draw logic.
- Persisted values go through the `STORAGE_*` constants. Wrap new storage access in try/catch, since storage can be unavailable in private windows or with blocked site data.
- Respect the reduced-motion setting (`reducedMotion` / `body.reduced-motion`) for any new screen shake, flash, or particle effects.
- Rendering uses a fixed logical canvas of `BASE_W` x `BASE_H` (480 x 720) that `resize()` scales to fit. Coordinates in game logic should use these base units.
- Keep the UI usable at phone width (touch controls are already implemented; avoid layouts that require horizontal scrolling).

## Verifying changes

There are no automated tests. To verify a change:

1. Open `index.html` in a browser (or a headless Chromium via Playwright) and start a game.
2. Exercise the path you changed: movement, firing, bombs, stage transitions, boss fights, pause, game over, and best-score persistence.
3. Check the browser console for errors.
4. For touch changes, test with a touch-emulated viewport.

## Git workflow

- Development branch: `claude/gifted-tesla-2ekdnw`. Do not push to other branches without explicit permission.
- Do not create pull requests unless explicitly asked.
- Commit messages should describe the gameplay or code change in plain terms.
