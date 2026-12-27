# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a single-file, browser-based, Raiden-style vertical shoot-'em-up. There is no build step, no package manager, and no test suite.

- `index.html` — the entire game: markup (`<body>`), CSS (`<style>`, roughly lines 10–359), and JavaScript (`<script>`, roughly lines 422–1667) inside one IIFE.
- `README.md` — a one-line placeholder. Keep it short.
- Git branch for ongoing work: `claude/gifted-tesla-7om0yy`.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no tests, linters, or build steps configured. Verify changes by loading the page and playing: start a game, fire, use a bomb, pause, change difficulty, and check mobile layout if the change touches touch controls or CSS.
- For automated checks, Playwright is available in the cloud environment; use `require('playwright')` with `chromium.launch()` and no extra options.

## Architecture

All game code lives in one closure. Major sections of the script, in source order:

1. **DOM references and constants** — element lookups, `STORAGE_*` localStorage keys (`skyfighter.bestScore`, `.muted`, `.difficulty`, `.reducedMotion`).
2. **Tuning tables**
   - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rate, enemy speed, shot chance, starting lives and bombs, boss HP multiplier.
   - `KILLS_PER_STAGE` (18) — kills needed to advance a stage.
   - `THEMES` — six sky palettes, selected by `(stage - 1) % 6`.
   - `ENEMY_TYPES` — `grunt`, `interceptor` (weaving), `tank` (4 HP, stage 2+).
   - `BOSSES` — six bosses (VANGUARD → TITAN) with colors and HP multipliers.
   - `BOSS_PATTERNS` — per-boss attack pattern arrays built from `fire*` helpers (radial, aimed spread, columns, spiral, cross, homing, double ring).
3. **Audio** — `ensureAudio()` lazily creates the `AudioContext`; `beep()` and `noiseBurst()` synthesize all sound effects (`sfx` object). Nothing is loaded from disk.
4. **UI feedback** — hearts/bombs rendering, hit and bomb flashes, combo pop, stage banner, screen shake, and `announce()` for screen readers via `#srLive`.
5. **Input** — keyboard (`keys` map), touch joystick (`#moveZone`, `#joystickBase`), fire/bomb buttons, and mouse steering/firing on the canvas.
6. **Game state and logic** — `resetGame()`, `update(dt)` (movement, firing, collisions, spawns), `applyPowerUp()`, `useBomb()`, `fireWeapon()`, `updateBoss()`, `killBoss()`, `loseLife()`, `endGame()`, `togglePause()`.
7. **Rendering** — `draw()` plus `drawPlane`, `drawBossShip`, `drawClouds`, on a 2D canvas. `resize()` scales a fixed `480 x 720` logical space to the window.
8. **Main loop** — `loop(now)` uses `requestAnimationFrame`, clamps `dt` to 50 ms, and calls `trackPerf()`, which adjusts a `quality` level (0–2) up or down based on average frame time.

Key game rules to preserve unless a task says otherwise:
- Power-ups: `life`, `bomb`, and `weapon` types.
- Scoring uses a combo multiplier (`addScore`, `breakChain`).
- Best score is written to localStorage in `endGame()` only when the final score beats the stored best.
- `quality` (0–2) drops automatically on slow frames (`trackPerf`), reducing shadows and particle counts.
- Pausing via `P`/`Esc` or the pause button; the overlay start button also resumes a paused game.

## Conventions

- **Single file.** Keep HTML, CSS, and JS in `index.html` unless the user asks to split it. Do not introduce a build tool, framework, or dependencies.
- **No external assets.** Graphics are drawn on canvas; sounds are synthesized; the favicon is an inline SVG data URI. Do not add network requests or CDN links.
- **Style:** vanilla ES2015+ inside the IIFE, `'use strict'`, `const` by default, 2-space indentation, single quotes, arrow functions for callbacks.
- **Naming:** `camelCase` for functions and variables, `UPPER_SNAKE_CASE` for tuning constants and storage keys, `STORAGE_*` prefix for localStorage keys (namespaced `skyfighter.*`).
- **Accessibility:** respect the reduced-motion toggle (`reducedMotion`) for shake, flashes, and pulses; announce important state changes through `announce()`; keep buttons labeled with `title` or text.
- **Responsive / touch:** the game must remain playable on mobile. Touch controls are shown only when `isTouchDevice` is true (the `#touchControls.enabled` class is added in JS, not via media queries). The canvas scales with `resize()`. Test any HUD or layout change at phone sizes.
- **Performance:** avoid per-frame allocations where easy, and keep new effects compatible with the adaptive `quality` level.

## Making changes

- Keep edits small and targeted. Prefer adjusting the tuning tables over changing logic when balancing difficulty.
- When adding a new enemy, boss, theme, or power-up, extend the existing table or type branch rather than creating parallel code paths.
- Do not change localStorage key names without a migration plan, since they would reset players' saved best scores.
- Commit messages: short imperative subject; describe the gameplay or code effect in the body when it is not obvious.
- Do not create pull requests unless explicitly asked.
