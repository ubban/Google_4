# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single-page HTML5 canvas game.

- `index.html` — the entire game: inline `<style>`, markup for the HUD and overlays, and one inline `<script>` IIFE containing all game logic, rendering, audio, and input.
- `README.md` — placeholder only (no setup or usage docs yet).

There is no build step, package manager, bundler, test suite, or linter. Nothing to install.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`). Verify changes by playing in a browser; there are no automated tests.

## Architecture (inside `index.html`)

All game code lives in a single `(function () { 'use strict'; ... })()` block. Key sections, in file order:

- **DOM references and storage keys** — `STORAGE_*` constants (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`). Persisted via `localStorage`; every read/write is a plain call, so keep it safe if storage is unavailable.
- **Adaptive performance** — `trackPerf` samples frame times and steps a `quality` level (0 full, 1 medium, 2 low) up or down.
- **Tuning tables** — `DIFFICULTIES` (spawn rates, enemy speed, shoot chance, starting lives/bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six sky palettes cycled per stage), `ENEMY_TYPES` (grunt, interceptor, tank; tanks unlock at stage 2), `BOSSES` (six boss designs, cycled by stage).
- **Audio** — Web Audio synthesis (`beep`, `noiseBurst`, `sfx.*`). Created lazily by `ensureAudio()` on the first user gesture. Mute state is toggled from the HUD.
- **Layout** — `resize()` scales the fixed `BASE_W × BASE_H` (480 × 720) logical canvas to the viewport.
- **Input** — keyboard (`keydown`/`keyup` on `e.code`), mouse (drag/click on the canvas), and touch (on-screen joystick, fire button, bomb button).
- **Simulation** — `update(dt)` advances player, enemies, bullets, power-ups, and collisions. `resetGame()` restores initial state.
- **Weapons and bombs** — `fireWeapon()` implements the Vulcan (default) and Laser weapons with levels; `useBomb()` clears enemy bullets and damages enemies/bosses.
- **Boss** — `spawnBoss()` fires after `KILLS_PER_STAGE` kills (with a 1.2 s delay). HP is `(70 + stage × 35) × difficulty.bossHpMul × design.hpMul`. Attack patterns are in `BOSS_PATTERNS`, driven by `updateBoss(dt)`. `killBoss()` advances the stage.
- **Lifecycle** — `loseLife()`, `endGame()` (updates best score), `togglePause()`.
- **Rendering** — `draw()` renders everything to the canvas; helpers include `drawPlane`, `drawBossShip`, and `drawClouds` (parallax layers). Respects `reduced-motion` (`body.reduced-motion` class) and the current `quality` level.
- **Main loop** — `loop(now)` is driven by `requestAnimationFrame`.

Controls (for reference when testing):
- Move: arrow keys / WASD, or mouse / touch joystick.
- Fire: Space (held), or mouse button / touch fire button.
- Bomb: X or Shift, or the bomb button.
- Pause: P or Escape.

Power-ups drop from destroyed enemies: life (6%), bomb (8%), weapon upgrade (20%).

## Conventions

- Keep the game in a single self-contained `index.html` unless the user asks for a restructure. Don't introduce a build step or dependencies without asking.
- Stay within the existing style: `const`/`let`, `'use strict'`, two-space indentation, and the section-comment banners (`// ---------- Name ----------`).
- Tuning values live in the constant tables near the top of the script; prefer adjusting those over hard-coding numbers in logic.
- Any new DOM element that carries state should be announced via the existing `announce()` / `srLive` live region when it matters to screen-reader users.
- Preserve mobile support: new controls need touch equivalents, and layout must hold at phone widths with the existing `resize()` scaling.
- Respect `reducedMotion`: new screen shake, flashes, or large animations should be gated on it.
- Store only the four existing `skyfighter.*` keys, or document any new one here.

## Verifying changes

1. Open or serve `index.html` in a modern browser.
2. Play through at least one full stage to the boss, check the boss fight, and confirm the stage transition.
3. Check the affected control path (keyboard and, if relevant, touch emulation in devtools).
4. Confirm the best score and difficulty persist across a reload.
