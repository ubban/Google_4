# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up built as a
single-page HTML5 canvas game.

- `index.html` — the entire game: markup, CSS (`<style>`), and JavaScript (`<script>`)
  in one file. No build step, no bundler, no dependencies.
- `README.md` — minimal project readme.

There is no package manager, test suite, or linter configured. Do not invent build or
test commands; verify changes by opening `index.html` in a browser.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server
(e.g. `python3 -m http.server`) and visit it. Keyboard and touch input are both supported.

## Code structure (inside `index.html`)

The game logic lives in one IIFE inside the `<script>` block. Major sections, in order:

- **DOM refs and storage keys** — `getElementById` lookups; `STORAGE_*` constants
  (`skyfighter.*` prefix) for localStorage persistence (best score, mute, difficulty,
  reduced motion).
- **Adaptive performance** — `trackPerf` samples frame times and adjusts a `quality`
  level (0–2) up or down to keep frame rate near 40–56 FPS.
- **Tuning tables** — `DIFFICULTIES` (spawn rate, enemy speed/fire chance, lives, bombs,
  boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`,
  `BOSSES`. Balance changes should normally happen here rather than in logic code.
- **Audio** — lazily created Web Audio context (`ensureAudio`), synthesized SFX via
  `beep` / `noiseBurst` and the `sfx` table. No audio asset files.
- **Rendering helpers** — `drawPlane`, `drawBossShip`, `drawClouds`, explosions, HUD
  updates (`renderHearts`, `renderBombs`, flash/shake/combo/stage-banner effects).
- **Game state** — `resetGame`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`,
  `applyPowerUp`, `addScore`/`breakChain` (kill-chain score multiplier), `useBomb`,
  `fireWeapon` (Vulcan/Laser, 3 power levels).
- **Boss patterns** — `BOSS_PATTERNS` and `fire*` functions (radial, aimed spread,
  columns, spiral, cross, homing, double ring) driven by `updateBoss`.
- **Main loop** — `update(dt)` for logic, `draw()` for rendering, `loop(now)` via
  `requestAnimationFrame`. `dt` is clamped to 50 ms.
- **Input** — keyboard (`keys` map, `window` listeners), mouse on the canvas, and
  touch joystick + fire/bomb buttons.

## Controls

- Move: arrow keys / WASD or mouse / touch joystick
- Fire: hold Space or the fire button
- Bomb: `X` or Shift (clears screen, damages bosses)
- Pause: `P` or Escape

## Conventions

- Keep the game as a single self-contained HTML file unless the user asks for a split.
  Do not add external CDN scripts or fonts; the page works offline.
- Keep all code inside the existing IIFE; do not add new globals.
- Use the `skyfighter.` prefix for any new localStorage keys, and wrap storage access
  so the game still works if storage is unavailable.
- Prefer editing the tuning tables over hard-coding numbers in logic.
- Preserve accessibility hooks: the `announce()` live region (`srLive`), the reduced-motion
  setting (`reducedMotion` / `STORAGE_REDUCED`), and the `color-scheme: dark` root style.
- Support both desktop and mobile: any new input should have a keyboard path and, where
  relevant, a touch path. The layout must work at phone width.
- Keep frame-rate in mind: avoid per-frame allocations in hot paths (`update`, `draw`),
  and respect the `quality` level when adding particles or effects.

## Git

- Development branch for this work: `claude/gifted-tesla-weqe8c`. Push there with
  `git push -u origin <branch>`.
- Do not open a pull request unless explicitly asked.
- Commit messages: short imperative summary line, then a body explaining the why when
  it is not obvious.
