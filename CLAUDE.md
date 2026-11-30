# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a single-file, Raiden-style vertical shoot-'em-up built on HTML5 Canvas with no build step and no dependencies.

- `index.html` — the entire game: markup, CSS (`<style>`, ~lines 10–362), canvas element, and one inline `<script>` (~line 422 to end). All game logic lives inside one IIFE.
- `README.md` — minimal placeholder.

There is no package.json, bundler, test suite, or linter configured.

## Running and testing

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- No automated tests exist. Verify changes by playing the game in a browser, including the affected difficulty, stage, and boss paths.
- For touch behavior, test with a touch device or browser device emulation; touch controls only appear when `ontouchstart` or `maxTouchPoints > 0` is detected.

## Code architecture (inside `index.html`)

The script is organized into sections, roughly in this order:

1. **DOM references** — every element is looked up once at the top via `getElementById`. Add new element refs there.
2. **Storage keys** — `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`, all read from `localStorage` at load.
3. **Adaptive performance** — `trackPerf` samples frame times and steps a `quality` level (0 full, 1 medium, 2 low).
4. **Config tables** — `DIFFICULTIES` (spawn rates, lives, bombs, boss HP multiplier), `THEMES` (per-stage sky/cloud/sun palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six boss designs), `KILLS_PER_STAGE` (18).
5. **Audio** — `ensureAudio`, `beep`, `noiseBurst`, with a sound-effect map `EXPLODE_SFX`. Audio is lazily initialized on the first user gesture.
6. **HUD helpers** — hearts, bombs, flashes, combo popups, stage banner, screen shake.
7. **Layout and input** — `resize` (fixed base resolution `BASE_W` × `BASE_H` = 480 × 720, scaled to fit), keyboard handlers, virtual joystick and fire/bomb buttons for touch, pointer mapping through `canvasPointFromEvent`.
8. **Game state** — `resetGame`, `update(dt)`, spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), weapons (`fireWeapon`, `useBomb`), scoring (`addScore`, `breakChain`), power-ups (`applyPowerUp`).
9. **Boss patterns** — `BOSS_PATTERNS` is an array of bullet-pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring) driven by `updateBoss`.
10. **Lifecycle** — `loseLife`, `killBoss`, `endGame`, `togglePause`.
11. **Rendering** — `drawPlane`, `drawBossShip`, `drawClouds`, `draw()`.
12. **Main loop** — `loop(now)` clamps `dt` to 0.05s, calls `trackPerf`, then `update` and `draw` when running and not paused. Started via `requestAnimationFrame`.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split files. Do not introduce a build step or npm dependencies without asking.
- Preserve the single IIFE and `'use strict'`. Do not add globals; expose nothing on `window`.
- Use `const` for config tables and `let` for mutable state, matching the existing style.
- Game tuning belongs in the config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`), not hard-coded in update logic.
- Time-based movement should use `dt` (seconds), not frame counts.
- Respect `reducedMotion`: new screen shake, flashes, or particle effects should check the flag and the `quality` level.
- Wrap any new `localStorage` access in the existing pattern; it can throw in some privacy modes, so guard reads and writes if you add more.
- Keep new UI text accessible: use the `announce()` helper / `srLive` live region for important state changes.
- Keyboard bindings: move with arrows or WASD, fire with Space, bomb with X or Shift, pause with P or Escape. Keep these consistent if you add controls, and update this file and the on-screen help if they change.

## Git workflow

- Default development branch for this session: `claude/gifted-tesla-9x7lni`.
- Commit with clear messages describing the gameplay or code change.
- Do not open pull requests unless explicitly asked.
