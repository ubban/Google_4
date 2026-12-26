# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a single-page HTML5 canvas vertical shoot-em-up (Raiden-style). The entire game lives in one file:

- `index.html` (~1,670 lines): inline `<style>`, markup, and one IIFE-wrapped `<script>` containing all game logic, rendering, audio, and input.
- `README.md`: placeholder only.

There is no build step, no package manager, no bundler, no framework, and no test suite. Do not introduce one unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by loading the page and playing: check the title overlay, a full stage, a boss fight, game over, and the pause overlay.
- For headless checks, Playwright with the pre-installed Chromium works (see environment notes); do not run `playwright install`.

## Code layout (inside `index.html`'s script)

The script is one `(function () { 'use strict'; ... })()` closure. Keep new code inside it; do not add globals.

Major sections, in file order:

1. **DOM references and storage keys**: `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` (all prefixed `skyfighter.`).
2. **Adaptive performance**: `trackPerf` adjusts a `quality` level (0 full, 1 medium, 2 low) from a 45-frame rolling average.
3. **Config tables**: `DIFFICULTIES` (spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes, cycled per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled).
4. **Audio**: lazily created `AudioContext` (`ensureAudio`), `beep` and `noiseBurst` helpers, `EXPLODE_SFX` map.
5. **HUD and FX helpers**: hearts/bombs rendering, hit flash, combo pop, stage banner, screen shake.
6. **Sizing and input**: `BASE_W = 480`, `BASE_H = 720` logical resolution scaled by `resize()`; keyboard, mouse, and touch joystick handlers.
7. **Game state**: `resetGame`, `player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`, `boss`.
8. **Spawning and combat**: `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `fireWeapon`, `useBomb`, `addScore` / `breakChain` (kill-chain multiplier).
9. **Update**: `update(dt)` drives movement, firing, collisions, and power-up pickup.
10. **Power-ups**: `applyPowerUp` handles `life`, `bomb`, and `weapon` types.
11. **Boss patterns**: `BOSS_PATTERNS` array of bullet-pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring), driven by `updateBoss`.
12. **Lifecycle**: `loseLife`, `killBoss`, `endGame`, `togglePause`.
13. **Render**: `drawPlane`, `drawBossShip`, `drawClouds`, `draw()`.
14. **Main loop**: `loop(now)` via `requestAnimationFrame`.

## Game rules and constants (keep in sync with the UI copy)

- Controls: mouse move steers, click fires; Arrows/WASD move; Space fires; X or Shift bombs; P or Esc pauses. Touch: drag left side to fly, FIRE and BOMB buttons. The `#controlsHint` text on the title overlay documents these; update it if controls change.
- Weapons: `vulcan` and `laser`, each with power levels 1-3 (spread/lanes change with level).
- Each stage ends when `stageKills` reaches `KILLS_PER_STAGE` (18); a boss then spawns (~1.2s later). Defeating it advances `stage`. Boss design is `BOSSES[(stage - 1) % BOSSES.length]` and the sky theme is `THEMES[(stage - 1) % THEMES.length]`.
- Persistence: best score, mute, difficulty, and reduced-motion preference are stored in `localStorage`. Changing a key name resets player data, so avoid renaming keys without a migration.
- Reduced motion defaults to the `prefers-reduced-motion` media query unless the user has set a preference.

## Conventions

- Plain ES2017+ JavaScript, no transpilation. Match the existing style: 2-space indent, single quotes, `const`/`let`, arrow functions for callbacks.
- Keep the file self-contained: no external scripts, fonts, or assets unless the user asks. Keep CSS inside the `<style>` block.
- Time-based logic uses the `dt` passed to `update`/`loop`; do not use frame counts for movement.
- Respect the reduced-motion and mute toggles when adding new effects, and keep screen-reader announcements going through `announce()`.
- Tune balance via the config tables at the top of the script rather than hard-coding numbers in logic.

## Git workflow

- Default development branch for this task series: `claude/gifted-tesla-l15f3l`. Commit and push there; do not push to `main` without explicit permission.
- Write commit messages in the imperative mood with a short summary line and a body explaining the why.
- Do not open pull requests unless the user explicitly asks.

## Notes for future changes

- Because everything is in one file, keep edits surgical and re-read the surrounding section before editing; the file has many interdependent state variables (`quality`, `firing`, `keys`, `player`, `boss`).
- When adding a new enemy, boss, or power-up, update its config table, its spawn/draw logic, and any HUD or hint text that mentions it.
