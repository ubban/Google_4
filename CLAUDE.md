# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-em-up built as a single-page HTML5 canvas app.

| File | Purpose |
| --- | --- |
| `index.html` | The whole game: markup, CSS (`<style>`, ~lines 10–421), and JavaScript (`<script>`, ~lines 422–end) |
| `README.md` | Placeholder readme (title only) |

There is no build step, no package manager, no bundler, and no test suite. Do not introduce one unless asked.

## Running and testing

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by loading the page and playing through the affected behaviour. For headless checks, the pre-installed Playwright/Chromium can be used.
- Keep the game working as a single file. Do not split it into modules or add external dependencies without a clear reason.

## Code structure (`index.html`)

The script is one IIFE with `'use strict'`. Its main sections, in rough order:

1. **DOM references** – `getElementById` lookups for the canvas, HUD, overlays, touch controls and buttons.
2. **Storage keys** – `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. All `localStorage` reads should stay tolerant of missing or invalid values.
3. **Adaptive performance** – `trackPerf()` steps a `quality` level (0 full, 1 medium, 2 low) based on the average frame time.
4. **Config tables** – `DIFFICULTIES` (spawn rate, enemy speed/fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses cycled by stage).
5. **Audio** – a lazily created Web Audio context (`ensureAudio()`), with `beep()` and `noiseBurst()` helpers. Respect the mute flag.
6. **HUD and effects** – hearts, bombs, combo pop, stage banner, screen shake, hit/bomb flashes.
7. **Layout and input** – `resize()` scales the fixed `BASE_W × BASE_H` (480×720) playfield to the window. Keyboard, mouse, and touch joystick/fire/bomb handlers live here.
8. **Game logic** – `resetGame()`, `update(dt)`, spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), weapons (`fireWeapon`), power-ups (`applyPowerUp`), bombs (`useBomb`), score and kill-chain multiplier (`addScore`, `breakChain`), and lives/game over (`loseLife`, `endGame`).
9. **Boss patterns** – `BOSS_PATTERNS` and the `fire*` helpers (radial, aimed spread, columns, spiral, cross, homing, double ring). Boss HP is scaled by `hpMul` and difficulty.
10. **Rendering** – `draw()` and its helpers (`drawPlane`, `drawBossShip`, `drawClouds`). Drawing is canvas-only; there are no sprite assets.
11. **Main loop** – `loop(now)` drives `update` and `draw` with a delta-time step.

### Controls (keep the hint text in sync)

- Keyboard: arrows/WASD move, Space fires, X or Shift bombs, P or Esc pauses.
- Mouse: move to steer, click to fire.
- Touch: drag in the left zone to fly, FIRE and BOMB buttons on the right.

If you change a control, update the `#controlsHint` paragraph in the markup as well.

## Conventions

- Plain ES2015+ JavaScript and CSS with no frameworks. Match the existing style: 2-space indent, single quotes, `const`/`let`, and short section comments with `// ---------- Name ----------` banners.
- Keep balance values in the config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding them inside logic.
- Respect `reducedMotion` for any new screen-shake, flashing, or particle effects, and keep the `srLive` announcements for important state changes (stage start, game over, new best).
- Keep the game usable on phones: any new HUD element must work with the touch layout and the `resize()` scaling.
- Preserve the `prefers-reduced-motion` and mute behaviour when adding sound or animation.

## Git

- Develop on the branch assigned for the session. Do not push to other branches without explicit permission.
- Commit messages should describe the user-visible change first, then notable implementation details.
