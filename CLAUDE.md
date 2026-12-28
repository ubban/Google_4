# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a single-page, Raiden-style vertical shoot-em-up built with HTML5 Canvas and vanilla JavaScript. The entire game lives in one file, `index.html` (inline `<style>` and an inline `<script>` wrapped in an IIFE). There is no build step, no bundler, no package manager, and no test suite.

Repository layout:

- `index.html` — the whole game: markup, CSS, and JS.
- `README.md` — minimal placeholder.
- `CLAUDE.md` — this file.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by loading the page and playing: check the title screen, a full run, pause/resume, bombs, boss fights, game over, and the high-score persistence.
- For mobile behaviour, test with touch emulation (the touch controls only appear when `ontouchstart` or `maxTouchPoints > 0`).

## Code architecture (inside `index.html`)

The script is one IIFE. Key sections, in rough file order:

1. **DOM references** — `const x = document.getElementById(...)` for every HUD, overlay, and touch element. Element IDs in the markup must stay in sync with these lookups.
2. **Persistence keys** — `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`).
3. **Config tables**
   - `DIFFICULTIES` — `easy` / `normal` / `hard` tuning (spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier).
   - `THEMES` — sky gradients and palettes; the theme changes with stage.
   - `ENEMY_TYPES` — `grunt`, `interceptor`, `tank` (with `minStage` gating).
   - `BOSSES` — six boss designs, cycled by stage, each with an `hpMul`.
   - `KILLS_PER_STAGE` — kills required to advance a stage.
4. **Audio** — `ensureAudio()` lazily creates the AudioContext on first user gesture. `beep()` and `noiseBurst()` synthesize all sound effects; there are no audio files.
5. **Input** — keyboard (`keys[e.code]`), mouse/pointer steering and firing on the canvas (`canvasPointFromEvent`), and touch (virtual joystick, fire and bomb buttons). Keyboard/joystick input takes priority when active.
6. **Game state & logic** — `resetGame()`, `update(dt)`, `spawnEnemy()`, `spawnBoss()`, `fireWeapon()`, `useBomb()`, `applyPowerUp()`, `addScore()`/`breakChain()` (kill-chain multiplier), `loseLife()`, `endGame()`, `togglePause()`.
7. **Boss patterns** — `BOSS_PATTERNS` and the `fire*` helpers (radial, aimed spread, columns, spiral, cross, homing, double ring). `updateBoss(dt)` cycles them; `killBoss()` advances the stage.
8. **Rendering** — `drawPlane`, `drawBossShip`, `drawClouds`, and `draw()`, which runs after `update()` each frame.
9. **Main loop** — `loop(now)` clamps `dt` to 0.05 s, calls `trackPerf`, then `update` + `draw` while running and not paused. Started with `requestAnimationFrame`.

Canvas is a fixed logical size (`BASE_W = 480`, `BASE_H = 720`) scaled to fit by `resize()`.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not introduce a build step, framework, or external dependencies without asking.
- Use plain ES2015+ JavaScript, `const`/`let`, arrow functions, and the existing IIFE and `'use strict'` pattern. Do not leak globals.
- Follow the existing naming: `UPPER_SNAKE_CASE` for config tables and storage keys, `camelCase` for functions and state, `STORAGE_*` for `localStorage` keys.
- Add new tunable numbers to the config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, etc.) rather than hard-coding them in logic.
- Any new sound should go through `beep()` or `noiseBurst()`. Respect `muted` and `reducedMotion` for new effects (screen shake, flashes, particles).
- Keep accessibility hooks working: the `srLive` live region is used by `announce()`, and the overlay/controls hint text should stay accurate when controls change.
- Keep the HUD pill layout and overlay card styling consistent with the existing CSS variables and classes.

## Controls (for reference when editing UI text)

- Mouse: move to steer, click to fire.
- Keyboard: arrows or WASD to move, Space to fire, X or Shift to bomb, P or Esc to pause.
- Touch: drag left zone to fly, tap FIRE, tap BOMB.

The on-screen hint is `#controlsHint` in the markup; update it whenever bindings change.

## Git workflow

- Development branch for this work: `claude/gifted-tesla-386dpp`.
- Commit with clear, imperative messages. Do not open a pull request unless explicitly asked.
