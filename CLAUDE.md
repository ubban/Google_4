# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. It is a single self-contained file with no build step, no package manager, and no external dependencies.

Files:

- `index.html` — the entire game: markup (`<body>`), CSS (`<style>`), and game logic (one `<script>` containing an IIFE). Roughly 1,670 lines.
- `README.md` — minimal project readme.
- `CLAUDE.md` — this file.

## Running the game

There is no build or install step. Open `index.html` directly in a browser, or serve the directory with any static file server. Nothing needs to be compiled.

## Architecture (inside `index.html`)

The script is wrapped in `(function () { 'use strict'; ... })();`. Everything is private to that closure. Keep new code inside the same closure unless there is a reason to expose something.

Major sections, in file order:

1. **DOM references** — `document.getElementById(...)` lookups for the canvas, HUD, overlays, and touch controls.
2. **Storage keys** — `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED`. All persisted settings use the `skyfighter.*` prefix in `localStorage`.
3. **Adaptive performance** — `trackPerf()` samples frame time and steps a `quality` level (0 full, 1 medium, 2 low) to keep frame rate up.
4. **Tuning data** — constant tables that drive balance:
   - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rate, enemy speed, enemy shoot chance, starting lives and bombs, boss HP multiplier.
   - `KILLS_PER_STAGE` (18) and `THEMES` (six sky palettes that cycle by stage).
   - `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`) with size, HP, speed, score, and the minimum stage each appears on.
   - `BOSSES` (six bosses: VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN) with colors and HP multipliers.
   - `BOSS_PATTERNS` — bullet-pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring).
5. **Audio** — `ensureAudio()` lazily creates the `AudioContext` (browsers require a user gesture first). `sfx` holds named sound effects built from `beep()` and `noiseBurst()`. Respect `muted`.
6. **Input** — keyboard (`keys` map, updated in `keydown`/`keyup`), mouse on the canvas, and touch (virtual joystick in `moveZone`, `fireBtn`, `bombBtn`).
7. **Game state and update** — `resetGame()`, `update(dt)`, spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), weapons (`fireWeapon`), bombs (`useBomb`), scoring and combo (`addScore`, `breakChain`), boss logic (`updateBoss`, `killBoss`), and life/game-over flow (`loseLife`, `endGame`, `togglePause`).
8. **Rendering** — `draw()` and helpers `drawPlane`, `drawBossShip`, `drawClouds`. All rendering is 2D canvas.
9. **Main loop** — `loop(now)` runs on `requestAnimationFrame`. `dt` is clamped to 50 ms. Updates run only when `running && !paused`.

Canvas logical size is `BASE_W` x `BASE_H` = 480 x 720. `resize()` scales the canvas to fit the viewport.

## Controls (keep in sync with the on-screen hint)

- Mouse: move to steer, click to fire.
- Keyboard: Arrow keys or WASD to move, Space to fire, X or Shift to drop a bomb, P or Escape to pause.
- Touch: drag left to fly, tap FIRE, tap BOMB.

The on-screen instructions live in `#controlsHint` in the HTML. Update that element whenever a control changes.

## Conventions

- **Single file.** Do not split the game into multiple files or add a build step unless the user asks for it.
- **No dependencies.** Use vanilla JS and the Canvas 2D API. Do not add libraries or CDN scripts without asking.
- **Style.** Match the existing code: 2-space indentation, `const`/`let`, arrow functions for callbacks, short section banner comments such as `// ---------- Input ----------`.
- **Balance changes** belong in the tuning tables above, not hard-coded in logic.
- **Persisted settings** go through `localStorage` with a `skyfighter.` key and must be wrapped so the game still works if storage is unavailable (private mode, blocked storage).
- **Accessibility.** Keep `announce()` / `#srLive` updates for meaningful state changes. Respect `reducedMotion` (user toggle plus `prefers-reduced-motion`) when adding screen shake, flashes, or other motion effects.
- **Mobile.** Layout uses `clamp()` and `vw`/`vh` units and `env(safe-area-inset-*)`. Check that new HUD elements still fit at phone width and do not block touch controls (`pointer-events: none` on HUD elements).

## Testing and verification

There is no test suite, linter, or CI configured in this repo. Verify changes by:

1. Opening `index.html` in a browser and playing through the affected path.
2. Checking the browser console for errors.
3. Testing at desktop and phone-sized viewports if the change touches layout, input, or HUD.

When a change affects gameplay balance, check each difficulty level, since they share the same code paths with different tuning values.

## Git

- Develop on the branch assigned to the session (currently `claude/gifted-tesla-i3vevo`). Do not push to other branches without explicit permission.
- Commit only when asked. Write concise commit messages that describe the gameplay or code change.
- Do not commit secrets or local settings files.
