# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser.

- `index.html` — the entire game: markup, CSS (`<style>`), and JavaScript (`<script>`) in one file (~1,670 lines).
- `README.md` — minimal project readme.

There is no build step, bundler, package manager, test suite, or linter. The game is plain HTML/CSS/vanilla JS (Canvas 2D + Web Audio), with no external dependencies.

## Running and testing

- Run it by opening `index.html` in a browser, or by serving the directory with any static server (for example `python3 -m http.server` and visiting `http://localhost:8000`).
- There are no automated tests. Verify changes by playing the game in a browser. Check the start overlay, all three difficulties, weapon pickups, bosses, bombs, pause, mute, and reduced-motion toggles, plus touch controls when the viewport is mobile-sized.
- For a quick syntax check of the inline script, you can extract the `<script>` block and run `node --check` on it.

## Code layout inside `index.html`

The script is one IIFE (`(function () { 'use strict'; ... })();`). Keep new code inside it rather than adding globals.

- **DOM references** — top of the script; elements are looked up by ID (`gameCanvas`, `overlay`, `hearts`, `bombs`, `bossBarWrap`, touch controls, and so on). Keep IDs in the markup and in these lookups in sync.
- **Persistence keys** — `STORAGE_*` constants with the `skyfighter.*` prefix (best score, mute, difficulty, reduced motion). Reads go through `localStorage` and should tolerate missing or invalid values.
- **Tuning data** — `DIFFICULTIES`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`, `KILLS_PER_STAGE`. Balance changes usually belong here, not in the update logic.
- **Audio** — `ensureAudio()`, `beep()`, `noiseBurst()`, and the `EXPLODE_SFX` map. Audio is created lazily after a user gesture, so keep `ensureAudio()` on input handlers.
- **Input** — keyboard (`keys[e.code]`), pointer (`canvasPointFromEvent`), and touch (virtual joystick, fire button, bomb button).
- **Game state** — `resetGame()` initializes state. `update(dt)` advances simulation, `draw()` renders, and `loop(now)` drives both via `requestAnimationFrame`. `dt` is clamped to 0.05s.
- **Boss logic** — `spawnBoss()`, `updateBoss(dt)`, `killBoss()`, and the `fire*` pattern helpers used by `BOSS_PATTERNS`.
- **Rendering** — `drawPlane`, `drawBossShip`, `drawClouds`, and `draw()`. Canvas is sized by `resize()` against a base resolution of 480×720 (`BASE_W`, `BASE_H`).

## Conventions

- Use `const`/`let`, arrow functions for callbacks, and 2-space indentation to match the existing code.
- Keep the single-file structure unless the user asks to split it. Do not introduce a build system, framework, or npm dependencies without an explicit request.
- Respect the accessibility features already present: the `announce()` live region for screen readers, the reduced-motion setting (`reducedMotion`), which dampens `screenShake()` and skips some flash effects, and the mute toggle for audio.
- Preserve mobile support: keep `touchstart`/`touchend` handlers with `preventDefault` on game controls, and keep the viewport meta and `resize()` behavior working.
- Do not add new external network calls, CDN scripts, or analytics.

## Git workflow

- Develop on the branch the session specifies. Do not push to other branches without explicit permission.
- Write clear commit messages that describe the gameplay or code change.
- Do not open pull requests unless the user asks for one.
