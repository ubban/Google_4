# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single-page HTML5 canvas app.

- `index.html` is the entire game: markup, CSS (`<style>`, ~lines 10–362), and the game script (`<script>`, starts ~line 422).
- `README.md` is a placeholder and has no setup instructions.
- There is no build system, package manager, bundler, test suite, or linter. Do not add one unless asked.

## Running and verifying

- Open `index.html` directly in a browser. No server or install step is needed.
- Because there are no automated tests, verify changes by loading the page and playing: check the title overlay, movement, firing, a bomb, a stage transition, a boss fight, pause, game over, and the best-score update.
- For headless checks, Playwright with the pre-installed Chromium works. Use the browser at `/opt/pw-browsers/chromium` with `--no-sandbox` if a launcher needs an explicit path.

## Code structure (inside the game `<script>`)

The script is one IIFE with `'use strict'`. Sections are marked with `// ---------- Name ----------` comments:

- **Config constants:** `DIFFICULTIES`, `KILLS_PER_STAGE` (18), `THEMES` (six stage palettes), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), and `BOSSES` (six bosses, `VANGUARD` through `TITAN`).
- **Persistence:** `localStorage` keys, all prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Read and write them defensively, since storage can be unavailable.
- **Adaptive performance:** `trackPerf` lowers or raises a `quality` level (0 full, 1 medium, 2 low) based on the average frame time.
- **Audio:** Web Audio helpers (`ensureAudio`, `beep`, `noiseBurst`, `panFor`). Audio starts on the first user gesture.
- **Input:** keyboard, touch joystick, fire and bomb buttons, and mouse/pointer. `canvasPointFromEvent` maps client coordinates into the fixed `BASE_W` × `BASE_H` (480 × 720) logical space, which `resize()` scales to the viewport.
- **Simulation:** `resetGame`, `spawnEnemy`, `spawnBoss`, `update(dt)`, `applyPowerUp`, `useBomb`, `fireWeapon`, and `updateBoss`. Boss attacks are in `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring).
- **Rendering:** `draw()`, `drawPlane`, `drawBossShip`, `drawClouds`. The frame loop is `loop(now)` via `requestAnimationFrame`.

## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Move | Arrows or WASD | Left-side joystick |
| Fire | Space (hold) | Fire button (hold) |
| Bomb | X or Shift | Bomb button |
| Pause | P or Escape | Pause button |

Difficulty (`easy` / `normal` / `hard`) sets lives, bombs, spawn rate, enemy speed, enemy fire chance, and boss HP multiplier. Changes are in `DIFFICULTIES`.

## Game rules to keep in mind

- Lives are shown as hearts. Bombs clear enemy bullets and enemies and deal damage to bosses.
- Weapons have three levels (Vulcan and Laser). Power-up types are `life`, `bomb`, and `weapon`.
- Score uses a kill-chain multiplier (`addScore`, `breakChain`).
- A stage's regular waves end after `KILLS_PER_STAGE` kills (18), and then a boss fight starts. The stage index selects the theme and boss.
- The "reduced motion" setting dials back screen shake and some flashes/animations (`screenShake`, `body.reduced-motion` CSS). It defaults to the OS `prefers-reduced-motion` setting until the user changes it.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split it. Do not add external dependencies or CDN scripts without a request.
- Match the existing style: two-space indentation, single quotes in JavaScript, `const` by default, and small named functions grouped in the sections above.
- Keep the game playable on phones. Layout and touch controls must keep working at narrow widths, with no horizontal page scroll.
- Keep the accessibility hooks intact: the `srLive` polite live region (`announce()`), button `title` attributes, and reduced-motion support.
- Do not change storage key names. Existing players' saved best scores and settings depend on them.
- Commit messages should be short and in the imperative mood. Describe the gameplay or UI change, not the file edited.
