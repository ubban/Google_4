# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a single-file, browser-based vertical shoot-em-up (Raiden-style). The entire game lives in one HTML document with inline CSS and JavaScript. There is no build step, no bundler, no package manager, and no external dependencies or network calls.

| File          | Purpose                                                        |
|---------------|----------------------------------------------------------------|
| `index.html`  | The whole game: markup (HUD, overlays, touch controls), `<style>`, and one IIFE-wrapped `<script>` |
| `README.md`   | Minimal project readme                                         |

To run it, open `index.html` in a browser. Nothing needs to be installed.

## Repository layout (inside `index.html`)

- **Markup (~lines 1–420):** canvas `#gameCanvas`, HUD elements (score, best, multiplier, weapon, hearts, bombs, boss bar), the start/pause overlay, mute/motion/pause buttons, and mobile touch controls (`#touchControls`, `#moveZone`, `#fireBtn`, `#bombBtn`).
- **Styles (`<style>`, ~lines 10–362):** HUD and overlay styling, touch-control layout, and a `.reduced-motion` body class.
- **Script (`<script>`, ~lines 422–1667):** a single `(function () { 'use strict'; ... })();` IIFE. Everything is private to that closure; nothing is exposed on `window`.

Major sections inside the script, in order:

1. **DOM references and storage keys** (`STORAGE_*` constants for best score, mute, difficulty, reduced motion).
2. **Adaptive performance** (`trackPerf`): averages frame time over 45 frames and steps a `quality` level (0–2) up or down.
3. **Tuning tables:** `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`.
4. **Audio:** `ensureAudio`, `beep`, `noiseBurst`, and the `sfx` helpers. Audio is synthesized with the Web Audio API; there are no sound files.
5. **HUD and feedback:** `renderHearts`, `renderBombs`, `flashHit`, `showComboPop`, `showStageBanner`, `screenShake`, `announce` (screen-reader live region).
6. **Input:** keyboard (`keys` map), mouse steering and fire, touch joystick and buttons, and `resize`/`orientationchange` scaling to a `480×720` logical playfield (`BASE_W`, `BASE_H`).
7. **Game state and logic:** `resetGame`, `update(dt)`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `applyPowerUp`, `fireWeapon`, `useBomb`, `addScore` / combo chain (`breakChain`), `loseLife`, `killBoss`, `endGame`, `togglePause`.
8. **Boss patterns:** `BOSS_PATTERNS` and its `fire*` helpers (radial, aimed spread, columns, spiral, cross, homing, double ring). `updateBoss` picks and advances patterns.
9. **Rendering:** `drawPlane`, `drawBossShip`, `drawClouds`, `draw()`. The canvas is redrawn each frame from state.
10. **Main loop:** `loop(now)` clamps `dt` to 50 ms, then calls `trackPerf`, `update`, and `draw` while the game is running and not paused. `requestAnimationFrame` drives it.

## Game rules (current behaviour)

- **Controls:** Mouse move steers, click fires. Arrows/WASD move. Space fires. X or Shift drops a bomb. P or Esc pauses. On touch devices: drag left side to fly, tap FIRE, tap BOMB.
- **Difficulty** (`easy` / `normal` / `hard`) sets spawn rate, enemy speed, enemy shot chance, starting lives, starting bombs, and boss HP multiplier.
- **Enemies:** `grunt` (1 HP), `interceptor` (1 HP, weaves, fast), `tank` (4 HP, from stage 2).
- **Stages:** every `KILLS_PER_STAGE` (18) kills triggers a boss. There are six bosses and six sky themes, both cycled with `(stage - 1) % length`.
- **Power-ups:** `life`, `bomb`, and `weapon` (weapon level up). Dropped by enemies at random via `maybeSpawnPowerUp`.
- **Score:** base points per enemy type, multiplied by a combo multiplier that resets on `breakChain`.
- **Persistence:** only `localStorage` is used. Keys are namespaced `skyfighter.*` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Do not rename these keys without a migration, or existing players lose their saved best score and settings.

## Conventions

- **Keep it a single file** unless the user explicitly asks to split it. Do not introduce a build step, framework, or npm dependency for this game.
- **No external resources.** Do not add CDN scripts, web fonts, or remote images. The favicon is an inline SVG data URI; keep it that way.
- **Stay inside the IIFE.** New globals should not be added to `window`. Keep helpers as function declarations inside the closure, next to the code that uses them.
- **Tuning lives in tables.** Prefer adding or editing entries in `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`, or `BOSS_PATTERNS` over hard-coding numbers in logic.
- **Frame-rate independence.** Movement and timers use `dt` (seconds). Keep new motion scaled by `dt` and keep `dt` clamped.
- **Accessibility.** Respect `reducedMotion` for screen shake, flashes, and similar effects. Route new player-facing status messages through `announce()`. Keep keyboard controls working alongside touch.
- **Audio** must go through the existing `sfx` / `beep` / `noiseBurst` helpers and respect `muted`. Call `ensureAudio()` from a user gesture before playing.
- **Performance.** Avoid per-frame allocations in `draw()` and `update()` where practical. Respect the `quality` level when adding expensive effects.
- **Style.** Match the existing code: two-space indent, single quotes, `const`/`let`, arrow callbacks, and short section comments in the `// ---------- Title ----------` form.

## Working on this repo

- **Verify changes in a browser.** There are no tests or linters. After editing, open `index.html` in a browser (or a headless Chromium) and play through start, pause, a stage transition, a boss, and game over. Check the browser console for errors.
- **Check both input modes** when touching input or HUD code: keyboard/mouse and touch layout.
- **Branches:** development happens on `claude/*` branches. Do not push directly to the default branch without explicit permission.
- **Commits:** keep commits focused on one change. Describe gameplay changes in terms of player-visible behaviour.

## Things to be careful about

- The `<script>` block is large and everything shares closure state (`bestScore`, `difficulty`, `reducedMotion`, the entity arrays). Read the surrounding code before changing state transitions, especially `resetGame`, `endGame`, and `togglePause`.
- `index.html` is roughly 1,670 lines. Use targeted edits rather than rewriting the file.
- `README.md` currently contains only a title and a stray timestamp line. Leave it alone unless asked to update it.
