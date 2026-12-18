# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a small static web project. Its only game is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in a single HTML file on a `<canvas>`.

- `index.html` — the entire game: inline CSS (`<style>`), markup, and one inline IIFE `<script>` (starts around line 422). There is no build step, no bundler, and no package manager.
- `README.md` — a one-line title. It contains no setup instructions.
- There are no tests, no linter config, and no CI configuration in the repo.

## Running the game

No build is needed. Open `index.html` directly in a browser, or serve the folder with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Code structure of `index.html`

The script is one IIFE with `'use strict'`. Its sections, in file order:

1. **DOM references** — `document.getElementById` lookups for the HUD, overlay, touch controls, and buttons.
2. **Storage keys** — `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` (all in `localStorage`).
3. **Adaptive performance** — `trackPerf` samples frame times and steps a `quality` level (0 full, 1 medium, 2 low) to keep frame rate up.
4. **Tuning tables** — `DIFFICULTIES` (spawn rates, enemy speed, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES` (six bosses, with `hpMul`).
5. **Audio** — a Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`, and the `sfx` object). Audio is created lazily on the first user gesture.
6. **Input** — keyboard (`keydown`/`keyup` filling a `keys` map keyed by `e.code`), a virtual joystick and fire/bomb buttons for touch, and mouse/pointer handling on the canvas.
7. **Game state and update** — `resetGame`, `update(dt)`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `applyPowerUp`, `useBomb`, `fireWeapon`, `loseLife`, `endGame`, `togglePause`.
8. **Boss patterns** — `BOSS_PATTERNS` and the `fire*` helpers (radial, aimed spread, columns, spiral, cross, homing, double ring) driven by `updateBoss`.
9. **Rendering** — `draw()`, `drawPlane`, `drawBossShip`, `drawClouds`. Everything is drawn to the canvas each frame.
10. **Main loop** — `loop(now)` clamps `dt` to 50 ms, calls `trackPerf`, then `update` and `draw` while running and not paused, and re-schedules with `requestAnimationFrame`.

Game logical size is `BASE_W = 480` by `BASE_H = 720`. `resize()` scales the canvas to fit the viewport.

## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Move | Arrow keys or WASD | Virtual joystick |
| Fire | Space (hold) | Fire button (hold) |
| Smart bomb | X or Shift | Bomb button |
| Pause | P or Escape | HUD pause button |
| Mute | Mute button | Mute button |

## Conventions for changes

- **Keep it a single file** unless the user asks for a split. Keep CSS in `<style>` and JS in the existing IIFE, and do not add frameworks or dependencies without asking.
- **Keep the IIFE's structure.** Add new tuning values to the existing tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding numbers in logic.
- **Respect the storage keys.** Any new persisted setting should use a `skyfighter.*` key. Wrap `localStorage` access so the game still runs if storage is blocked.
- **Keep accessibility hooks working.** Preserve the `reduced-motion` class and `prefers-reduced-motion` handling, the `srLive` announcements, and `aria` labels on controls.
- **Keep mobile working.** The layout uses `viewport-fit=cover`, safe-area insets, and `touch-action: none`. Check touch changes with a touch-sized viewport.
- **Frame-rate independence.** Movement and timers use `dt` in seconds. Keep new motion scaled by `dt`.

## Verifying changes

There is no automated test suite. For gameplay or rendering changes:

1. Open `index.html` in a browser (or serve it locally) and check the console for errors.
2. Play through a start, a few kills, a bomb, a pause/resume, and a game over.
3. For layout changes, check both a desktop viewport and a phone-sized viewport.

## Git

- Development branch for this task: `claude/gifted-tesla-qfio03`.
- Commit messages should be short and imperative, in the style of the existing history (e.g. `Add Sky Fighter: ...`).
