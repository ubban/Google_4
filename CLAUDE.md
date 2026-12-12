# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only game is **Sky Fighter**, a Raiden-style vertical shoot-'em-up, implemented as a single self-contained HTML5 canvas page.

- `index.html` — the entire game: markup (~lines 1–420), inline CSS (`<style>`, ~lines 10–362), and one inline `<script>` IIFE (~lines 422–1667) holding all game logic, rendering, audio, and input.
- `README.md` — minimal title only.

There is no build system, package manager, bundler, test suite, or linter. Nothing needs to be installed.

## Running and testing

- Open `index.html` directly in a browser, or serve the folder with any static server (for example `python3 -m http.server`).
- There are no automated tests. Verify changes by playing the game in a browser, covering at least: start, movement, firing, weapon/power-up pickup, bomb, a stage-boss fight, pause/resume, game over, and the best-score update.
- Check both desktop (keyboard) and touch layouts when touching input or HUD code. The touch controls only appear on touch-capable devices.

## Architecture of `index.html`

The game script is one IIFE with `'use strict'`. State and functions are closure-scoped; nothing is exported to `window`. Keep new code inside that IIFE unless there is a reason not to.

Main sections, in the order they appear in the script:

1. **DOM references** — `getElementById` lookups for the HUD, overlay, and touch controls.
2. **Persistence keys** — `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`, stored in `localStorage`.
3. **Adaptive performance** — `trackPerf` samples frame time and steps a `quality` level (0 full, 1 medium, 2 low) to reduce effects on slow devices.
4. **Config tables** — `DIFFICULTIES` (spawn rate, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES` (six bosses, cycled by stage).
5. **Audio** — a lazily created `AudioContext` (`ensureAudio`) with synthesized `beep` and `noiseBurst` sound effects. Audio is created only after a user gesture.
6. **Input** — keyboard (see below), touch joystick and buttons, and mouse on the canvas.
7. **Game state** — `resetGame`, `spawnEnemy`, `spawnBoss`, `spawnExplosion`, `maybeSpawnPowerUp`, and `applyPowerUp`.
8. **Weapons and bombs** — `fireWeapon` (Vulcan/Laser, levels 1–3), `useBomb` (clears the screen and damages bosses).
9. **Update** — `update(dt)` advances all entities. `dt` is clamped to 0.05 s. Boss attacks live in `BOSS_PATTERNS`, driven by `updateBoss`.
10. **Rendering** — `draw()` and helpers (`drawPlane`, `drawBossShip`, `drawClouds`). Screen shake and hit flash are applied here.
11. **Loop** — `loop(now)` runs on `requestAnimationFrame`. It updates and draws only while `running && !paused`.

### Controls

- Move: arrow keys or WASD. Touch joystick on touch devices. Mouse pointer on the canvas.
- Fire: hold Space. Touch: hold the fire button.
- Bomb: `X` or either Shift key. Touch: bomb button.
- Pause: `P` or `Escape`.
- Mute, motion, and difficulty are set from the on-screen controls.

### Persistence and accessibility

- Settings and best score use `localStorage`. Every access should tolerate storage being unavailable, such as in private browsing or when storage is blocked.
- Reduced motion defaults from `prefers-reduced-motion`, and the user's choice is stored. It is applied in two places: the `reduced-motion` body class (CSS, which disables animations) and the `reducedMotion` flag read by `screenShake()` (which dampens shake). New motion effects should honor both.
- Announcements for screen readers go through `announce()`, which writes to the `srLive` live region.

## Conventions

- Keep the single-file structure. Do not split out modules, add a bundler, or add dependencies without a clear reason.
- Match the existing style: 2-space indent, single quotes in JavaScript, `const` by default, arrow functions for callbacks, and short section comments using `// ---------- Name ----------`.
- Add new tuning values to the existing config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding numbers in logic.
- Keep the game loop allocation-light. Frame-rate-sensitive code runs every frame.
- Use `dt`-based movement, not per-frame increments, so behavior stays consistent across refresh rates.

## Git

- Development branch for this work: `claude/gifted-tesla-viahja`. Commit and push there.
- Write commit messages in the imperative mood with a short summary line, followed by a body explaining the change when it is non-trivial.
