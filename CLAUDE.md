# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a single-file browser game, **Sky Fighter** — a Raiden-style vertical shoot-'em-up.

- The entire game lives in `index.html`: markup (~lines 1–420), inline CSS (`<style>`, ~lines 10–362), and one inline `<script>` IIFE (~lines 422–1668).
- `README.md` is a placeholder. There is no build step, no package manager, no dependencies, and no test suite.

## Running and checking changes

- Run the game by opening `index.html` directly in a browser. No server or install step is needed.
- There are no automated tests or linters. Verify changes by playing the game in a browser (keyboard, mouse, and touch-emulated input) and checking the browser console for errors.
- For headless checks, Playwright with the pre-installed Chromium works: `chromium.launch()` with no options. Do not run `playwright install`.

## Architecture

All game logic runs inside one `(function () { 'use strict'; ... })();` block. Keep new code inside that block so it stays private, and follow the existing section banners (`// ---------- Section ----------`).

Key sections, in file order:

1. **DOM references and constants**: element lookups, `STORAGE_*` keys, `announce()` (screen-reader live region), and adaptive performance (`trackPerf`, `quality` 0/1/2).
2. **Tuning data**: `DIFFICULTIES`, `KILLS_PER_STAGE` (18), `THEMES` (sky palettes per stage), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES`.
3. **Persisted settings**: best score, mute, difficulty, and reduced motion, all in `localStorage`.
4. **Audio**: a WebAudio `sfx` set built from `beep()` and `noiseBurst()`. `ensureAudio()` must run from a user gesture.
5. **HUD and effects**: hearts and bombs rendering, flashes, combo pop, stage banner, and screen shake.
6. **Layout**: the logical play field is fixed at **480×720** (`BASE_W`/`BASE_H`). `resize()` scales the canvas CSS size to fit the window. Game coordinates never change with window size.
7. **Input**: keyboard (`keys[]` by `e.code`), touch joystick plus fire/bomb buttons (shown only on touch devices), and mouse aim/fire on the canvas.
8. **Game state and update**: `resetGame()`, `update(dt)`, weapons (`fireWeapon`), power-ups, bombs, combo chain, lives, and pause.
9. **Bosses**: `spawnBoss()` fires once `stageKills >= KILLS_PER_STAGE`. `BOSS_PATTERNS` are attack functions (radial, spread, spiral, cross, homing, double ring) chosen by `updateBoss()`. `killBoss()` advances `stage`.
10. **Rendering**: `draw()` plus helpers (`drawPlane`, `drawBossShip`, `drawClouds`). Visual detail (shadows, particle counts) scales with `quality`.
11. **Loop**: `loop(now)` caps `dt` at 0.05 s, calls `update` and `draw` only while running and not paused, then requests the next frame.

### Conventions to preserve

- **Time is delta-based.** Movement and timers use `dt` in seconds. Do not assume a fixed frame rate.
- **Respect reduced motion.** Anything that shakes, flashes or animates heavily should check the `reducedMotion` flag, as `screenShake` and the flash helpers already do.
- **Accessibility announcements.** Use `announce(text)` for important game events (stage changes, game over) so screen readers get them.
- **Adaptive quality.** Expensive effects should scale with `quality` (0 = full, 1 = medium, 2 = low) rather than being unconditional.
- **Persisted keys are namespaced** as `skyfighter.*`. Reuse the existing constants and do not change key names, because that would silently reset players' saved best score and settings.
- **Touch and keyboard parity.** Any new action needs a keyboard binding and, where the touch UI applies, a touch control.
- **No dependencies.** Keep the game as a single self-contained file unless the user asks otherwise.

## Git workflow

- Develop on the branch assigned for this session (currently `claude/gifted-tesla-3syrsq`). Push only to that branch unless the user says otherwise.
- Do not open a pull request unless the user explicitly asks for one.
- Commit only when asked. Use clear, present-tense commit messages describing the gameplay or code change.
