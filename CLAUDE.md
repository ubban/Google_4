# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a single-file, browser-based vertical shoot-'em-up (Raiden-style). There is no build step, no package manager, and no test suite.

Files:

- `index.html` — the entire game: markup, CSS (`<style>`, starts ~line 10), canvas element (~line 363), and all JavaScript (`<script>`, starts ~line 422), wrapped in one IIFE with `'use strict'`.
- `README.md` — minimal project readme.
- `CLAUDE.md` — this file.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`). Nothing needs to be installed.

## Architecture (inside `index.html`)

The script is organized as a set of sections, marked by `// ---------- Name ----------` comments:

- **Setup / DOM refs** — `canvas`, `ctx`, and cached element references for the HUD, overlays, and touch controls.
- **Adaptive performance** — `trackPerf()` samples frame time and steps a `quality` level (0 full, 1 medium, 2 low) that reduces effects when frames are slow.
- **Config tables** — `DIFFICULTIES` (easy/normal/hard: spawn rates, enemy speed and fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes, cycled by stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled by stage).
- **Persistence** — `localStorage` keys under the `skyfighter.*` prefix: best score, mute, difficulty, reduced motion. Preserve these key names; changing them silently resets players' saved settings.
- **Audio** — a lazily created AudioContext (`ensureAudio()`), with synthesized SFX via `beep()` and `noiseBurst()`, exposed through the `sfx` object. Mute state is persisted.
- **Input** — keyboard (`keys` map), mouse (drag/move on canvas), and touch (virtual joystick, fire and bomb buttons). `isTouchDevice` gates the touch UI.
- **Game state and loop** — `resetGame()` initializes state; `update(dt)` advances the simulation; `draw()` renders; `loop(now)` drives both via `requestAnimationFrame`. `dt` is clamped to 0.05 s.
- **Combat** — `spawnEnemy()`, `spawnBoss()`, `fireWeapon()`, weapon/power-up logic in `applyPowerUp()`, bombs in `useBomb()`, scoring and combo chain in `addScore()` / `breakChain()`.
- **Bosses** — `BOSS_PATTERNS` is an array of bullet-pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring) used by `updateBoss()`. `killBoss()` advances the stage.
- **Rendering** — `drawPlane()`, `drawBossShip()`, `drawClouds()`, and the main `draw()`. Drawing is plain Canvas 2D; keep it that way unless the user asks otherwise.

Game flow: start overlay → `resetGame()` → `loop` runs `update`/`draw` while `running && !paused` → `loseLife()` when hit with no lives left → `endGame()` (saves best score) → overlay with stats.

## Controls

- **Keyboard:** arrow keys or WASD move; Space fires; `X` or Shift drops a bomb; `P` or Escape pauses.
- **Mouse:** moving over the canvas steers the ship toward the pointer; holding the mouse button down on the canvas fires until released.
- **Touch:** left-side joystick to move, fire button, bomb button.

## Conventions

- **Single file.** Keep the game in `index.html` unless the user asks for a split. Do not introduce a bundler, framework, or npm dependencies.
- **No external assets.** Graphics are drawn with Canvas 2D; sounds are synthesized with WebAudio. Don't add image or audio files without asking.
- **Vanilla JS, ES2017+ style** consistent with the existing code: `const`/`let`, arrow functions, no transpilation.
- **Keep the IIFE and `'use strict'`.** Don't leak globals.
- **Match existing naming:** `UPPER_SNAKE_CASE` for config tables and storage keys, `camelCase` for functions and state, `STORAGE_*` prefix for persisted keys.
- **Accessibility:** respect `prefers-reduced-motion` (see `reducedMotion` / `motionBtn`) when adding screen shake, flashes, or other motion effects. Announce important state changes through the `announce()` helper, which feeds the `srLive` region.
- **Performance:** the game runs in a per-frame loop. Avoid allocations in hot paths where practical, and gate expensive effects on `quality`.
- **Mobile:** the layout scales to `BASE_W` × `BASE_H` (480 × 720) via `resize()`. Keep touch targets usable and preserve the `viewport-fit=cover` meta tag.

## Making changes

- Read the relevant section before editing; the file is large (~1,670 lines), so search with `grep` for function names rather than reading it whole.
- Verify changes by running the game in a browser: start a run, check the affected behavior, and check the browser console for errors. There are no automated tests, so say so explicitly when reporting results if you could not run the game.
- Keep diffs focused. Do not reformat unrelated code.
- Do not change the `skyfighter.*` localStorage key names or the difficulty table values without flagging the gameplay impact to the user.

## Git

- Default development branch for automated work: `claude/gifted-tesla-74i5n0`. Do not push to other branches without explicit permission.
- Only create pull requests when the user explicitly asks.
