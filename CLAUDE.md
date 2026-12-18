# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free browser game: **Sky Fighter**, a Raiden-style
vertical shoot-'em-up. The entire game lives in a single self-contained file,
`index.html` (inline `<style>` and an inline `<script>`, drawn on a `<canvas>`).

Repository contents:

| Path         | Purpose                                                        |
|--------------|----------------------------------------------------------------|
| `index.html` | The whole game: markup, CSS, and JavaScript (~1,670 lines).     |
| `README.md`  | Minimal placeholder README.                                    |
| `CLAUDE.md`  | This file.                                                     |

There is no build step, no package manager, no bundler, no test suite, and no linter
configured. Nothing needs to be installed.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static
  server (e.g. `python3 -m http.server`) and browse to it.
- There are no automated tests. Verify changes by playing the game in a browser:
  start a run, exercise the feature you changed, and check the console for errors.
- Keep the file loadable as-is; do not introduce external script or stylesheet
  dependencies without a clear reason.

## Code layout inside `index.html`

The game script is one IIFE (`(function () { 'use strict'; ... })();`). Within it,
roughly in order:

1. **DOM references** – `const xxxEl = document.getElementById(...)` for every HUD,
   overlay, and control element. Element IDs are referenced from JS, so renaming an
   ID in the markup requires updating the matching lookup.
2. **Storage keys** – `STORAGE_*` constants (`skyfighter.bestScore`,
   `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`) used with
   `localStorage`.
3. **Adaptive performance** – `trackPerf()` samples frame times and steps a `quality`
   level (0 full / 1 medium / 2 low) up or down.
4. **Tuning tables** – `DIFFICULTIES` (spawn rates, enemy speed and fire chance,
   lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky
   palettes, cycled by stage), `ENEMY_TYPES` (grunt, interceptor, tank), and
   `BOSSES` (six bosses with name, colours, and HP multiplier).
5. **Audio** – `ensureAudio()`, `beep()`, `noiseBurst()`, and a `sfx` object of
   named sound effects. Audio is created lazily on the first user gesture.
6. **HUD and feedback** – hearts/bombs rendering, hit/bomb flashes, combo pop-ups,
   stage banner, screen shake, and `announce()` for screen-reader text.
7. **Input** – keyboard (`keys` map), touch joystick and buttons, and mouse steering
   and firing on the canvas.
8. **Game state and logic** – `resetGame()`, `update(dt)`, spawning
   (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), scoring (`addScore`, combo
   chain via `breakChain`), bombs (`useBomb`), weapons (`fireWeapon`, with
   vulcan/laser at levels 1–3), power-ups (`applyPowerUp`: `life`, `bomb`,
   `weapon`), boss attacks (`BOSS_PATTERNS` and `fire*` helpers), `loseLife()`,
   `endGame()`, and `togglePause()`.
9. **Rendering** – `draw()` and the drawing helpers (`drawPlane`, `drawBossShip`,
   `drawClouds`). Rendering is pure canvas 2D with no sprite assets.
10. **Main loop** – `loop(now)` clamps `dt` to 50 ms, runs `update` and `draw` only
    while running and not paused, and re-schedules via `requestAnimationFrame`.
    The start button wiring is at the bottom.

Game state is held in module-level `let` variables inside the IIFE; there is no
global state exposed on `window`.

## Gameplay reference (for consistency when changing things)

- **Controls:** mouse steers and clicks to fire; arrows/WASD move; Space fires;
  X or Shift uses a bomb; P or Esc pauses. Touch: drag left side to fly, tap FIRE
  and BOMB.
- **Difficulty:** `easy`, `normal` (default), `hard`, selected via `.diffBtn` buttons
  and persisted to `localStorage`.
- **Stages:** every `KILLS_PER_STAGE` (18) kills advances the stage, changing the
  theme and eventually triggering a boss.
- **Lives and bombs** depend on difficulty; power-ups can restore a life, add a bomb,
  or upgrade the weapon.

## Conventions

- Plain ES2015+ JavaScript, `'use strict'`, two-space indentation, single quotes,
  semicolons. Match the style of the surrounding code.
- Prefer adding new tuning values to the existing constant tables rather than
  hard-coding numbers in logic.
- Keep the game framework-free. Do not add a build step or dependencies unless the
  user asks for one.
- Preserve accessibility hooks when touching UI: `announce()` writes to the `srLive`
  live region, and the `reduced-motion` body class (driven by `reducedMotion`, which
  defaults to the `prefers-reduced-motion` media query) gates motion effects. Add
  `aria-*` labels to any new controls; the markup currently has very few.
- Storage access (`localStorage.getItem/setItem`) is not wrapped in try/catch today.
  Keep new storage reads/writes consistent with the existing pattern, or harden them
  deliberately (private browsing or blocked storage can throw).

## Git workflow

- Develop on the branch specified by the session (currently `claude/gifted-tesla-w4havk`).
- Do not open pull requests unless explicitly asked.
- Commit with clear, imperative messages describing the gameplay or code change.
