# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. The whole game is a single self-contained file, `index.html` (HTML, CSS and JavaScript on an HTML5 `<canvas>`). `README.md` is only a placeholder title.

There is no build step, no package manager, no bundler, no test suite and no linter. Do not add tooling unless the user asks for it.

## Running the game

- Open `index.html` directly in a browser, or serve the directory with any static file server (for example `python3 -m http.server`).
- To check a change, load the page and play it. Desktop and mobile layouts both matter; the touch controls appear on small screens.

## Repository layout

| Path | Purpose |
| --- | --- |
| `index.html` | The entire game: markup (`<body>`, lines 361–420), CSS (`<style>`, lines 10–359) and the game script (`<script>`, starting at line 422). |
| `README.md` | Placeholder. |
| `CLAUDE.md` | This file. |

## Architecture of `index.html`

The game script is one IIFE, `(function () { ... })()`, so nothing leaks onto `window`. Inside it, the code is grouped by concern:

- **Config constants (UPPER_CASE):** `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`, `BASE_W`/`BASE_H` (480×720 logical play field). Tune balance here rather than in the update loop.
- **Persistence:** `localStorage` keys are namespaced `skyfighter.*` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Reads and writes are wrapped so the game still works when storage is unavailable.
- **Audio:** a lazily created `AudioContext` (`ensureAudio`), with the `beep`/`noiseBurst` helpers. Audio starts only after a user gesture.
- **Input:** keyboard (`keys[e.code]`), mouse (`canvasPointFromEvent`), a touch joystick (`joystickStart/Move/End`) and FIRE/BOMB touch buttons.
- **Game state:** top-level `let` variables (`score`, `lives`, `bombCount`, `stage`, `kills`, `chain`, `multiplier`, etc.), reset by `resetGame()`.
- **Simulation:** `update(dt)` moves the player, fires weapons, spawns enemies and power-ups, and resolves collisions. `updateBoss(dt)` runs boss attack patterns. Weapon and boss attack helpers are `fire*` functions.
- **Rendering:** `draw()` renders each frame; `drawPlane`, `drawBossShip` and `drawClouds` do the sprite work. Quality is scaled by `quality` (0 full, 1 medium, 2 low) via `trackPerf(dt)`.
- **Loop:** `loop(now)` is a `requestAnimationFrame` loop that computes `dt` and calls `update` then `draw`.

### Controls (keep README/hint text in sync)

- Move: arrow keys or WASD; mouse move steers.
- Fire: Space (hold), or mouse click.
- Bomb: X or Shift, or the BOMB button on touch screens.
- Pause: P or Esc, or the pause button.
- Mute and reduced-motion toggles are in the top bar.

The on-screen hint is `#controlsHint` in the overlay. Update it whenever the controls change.

### Difficulty

`DIFFICULTIES` has `easy`, `normal` and `hard`. Each sets spawn rates, enemy speed, enemy fire chance, starting lives, starting bombs and boss HP multiplier. Lives and bombs reset on each new game.

## Conventions

- Keep the game in a single file unless the user asks for a split. Keep it framework-free (vanilla JS and canvas).
- Keep the IIFE wrapper and the `skyfighter.*` storage-key prefix.
- Put new tunable numbers in the config constants, not inline in the loop.
- Respect `reducedMotion`: new screen shake, flashes or pulses should go through the existing helpers (`screenShake`, `flashHit`, etc.), which check the setting.
- Keep the UI accessible: announce important state changes through `announce()` (the `#srLive` live region).
- Preserve phone layout: the viewport meta disables zoom, and `resize()` scales the canvas to the window. Check the touch controls after any HUD or layout change.
- Use the existing `beep`/`noiseBurst` audio helpers, and respect the `muted` state.

## Git workflow

- Develop on the branch assigned to the session (currently `claude/gifted-tesla-xc94tr`). Do not push to other branches without explicit permission.
- Do not create pull requests unless the user asks for one.
- Write commit messages in the imperative mood and describe the gameplay or code change, not the process.
