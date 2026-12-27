# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a single-file, browser-based vertical shoot-em-up (Raiden-style) built on the HTML5 Canvas 2D API. There is no build step, no package manager, and no test suite.

- `index.html` — the entire game: markup, CSS (`<style>`, ~lines 10–362), canvas and overlay UI (~lines 363–421), and the game logic in one inline `<script>` IIFE (~lines 422–1669).
- `README.md` — a minimal placeholder. Its second line is a stray timestamp, not documentation.

## Running and verifying

- Open `index.html` directly in a browser, or serve the folder with any static server (for example `python3 -m http.server`).
- There are no tests, linters, or build steps. Verify changes by playing the game in a browser and checking the console for errors.
- Keep it dependency-free: no external libraries, CDNs, or bundlers unless the user asks for them.

## Code layout (inside the `<script>` IIFE)

Sections appear roughly in this order:

1. **DOM references** — `document.getElementById` lookups for every HUD, overlay, and control element. Keep ids in sync with the markup.
2. **Storage keys** — `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` in `localStorage`.
3. **Accessibility and perf helpers** — `announce()` writes to the `srLive` live region; `trackPerf()` adapts a `quality` level (0–2) from average frame time.
4. **Config tables** — `DIFFICULTIES` (spawn rates, enemy speed, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (sky palettes per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six designs, selected by `BOSSES[(stage - 1) % 6]`).
5. **Audio** — a lazily created `AudioContext` (`ensureAudio`), with `beep()` and `noiseBurst()` as primitives. Mute state persists in `localStorage`.
6. **HUD and effects** — hearts, bombs, combo pop, stage banner, screen shake, flash, and vignette.
7. **Input** — keyboard state in `keys[e.code]`, touch joystick and fire/bomb buttons, and pointer handling for the canvas.
8. **Game state and logic** — `resetGame()`, `update(dt)`, `spawnEnemy()`, `spawnBoss()`, `fireWeapon()`, `useBomb()`, `applyPowerUp()`, `loseLife()`, `endGame()`, `togglePause()`.
9. **Boss patterns** — `BOSS_PATTERNS` and the `fire*` helpers (radial, aimed spread, columns, spiral, cross, homing, double ring). `updateBoss()` runs them; `killBoss()` advances the stage.
10. **Rendering** — `draw()`, `drawPlane()`, `drawBossShip()`, `drawClouds()`, all on the 480×720 base canvas.
11. **Main loop** — `loop(now)` clamps `dt` to 0.05 s, updates only when `running && !paused`, then draws. The start button wires into `resetGame()`.

Everything is scoped inside the IIFE; there are no globals to add to.

## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Move | Arrow keys or WASD | Left-side joystick; mouse move over the canvas |
| Fire (hold) | Space | FIRE button (hold); mouse button held on the canvas |
| Bomb | X or Shift | BOMB button |
| Pause | P or Escape | Pause button |

Mute, reduced motion, and difficulty are set from the UI buttons. Touch controls appear only on touch-capable devices.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not introduce a build system.
- Use `const`/`let`, the existing 2-space indentation, and the `'use strict'` IIFE pattern.
- Put tunable numbers in the config tables near the top of the script, not inline in the logic.
- Respect `reducedMotion` for any new screen shake, flash, or pulse effect, and give any new player-facing state change an `announce()` call where it helps screen-reader users.
- Persist new player settings through `localStorage` under the `skyfighter.` prefix.
- Scale-independent: game coordinates always use the 480×720 base size. `resize()` handles display scaling; do not hard-code pixel sizes for the screen.

## Git

- Default development branch for this work: `claude/gifted-tesla-ebzv0u`.
- Commit messages are short and imperative (see `git log`, for example "Add Sky Fighter: Raiden-style vertical shoot-em-up game").
- Do not open pull requests unless the user asks for one.
