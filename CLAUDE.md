# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small static web project containing **Sky Fighter**, a Raiden-style vertical shoot-em-up played in the browser on a `<canvas>`.

## Layout

| Path        | Purpose                                                                 |
|-------------|-------------------------------------------------------------------------|
| `index.html`| The entire game: HTML markup, inline CSS (`<style>`), and inline JS (`<script>`). ~1,670 lines. |
| `README.md` | Placeholder README (project name only).                                  |

There is no `package.json`, bundler, framework, test suite, linter, or CI configuration. Do not invent build or test commands. To verify a change, open `index.html` in a browser (or serve the directory with any static server) and play it.

## Architecture of `index.html`

- **Markup**: `#container` holds the `<canvas id="gameCanvas">`, a HUD (`#hud`: score, best, multiplier, weapon, hearts, bombs), boss bar (`#bossBarWrap`), stage/combo popups, a top bar (mute, reduced-motion, pause buttons), touch controls (`#touchControls`: joystick zone, FIRE, BOMB), and the start/game-over overlay (`#overlay`).
- **Script**: one IIFE wrapped in `'use strict'`. Nothing is exported and nothing is global, so keep new code inside that IIFE.
- **Rendering**: the canvas is a fixed logical size `BASE_W × BASE_H` (480 × 720). `resize()` scales the CSS size to fit the window (capped at 1.6×). Game logic works in logical pixels; do not key logic off CSS size.
- **Game loop**: a single `requestAnimationFrame` loop (`loop(now)`) calls `update(dt)` then `draw()` while `running && !paused`. `dt` is clamped to 0.05 s. `trackPerf()` lowers a `quality` level (0/1/2) when frame times are slow.
- **Tuning data** lives in top-level `const` tables near the start of the script: `DIFFICULTIES`, `THEMES` (background palettes per stage), `ENEMY_TYPES`, `BOSSES`, and `KILLS_PER_STAGE`. Prefer changing these tables over hard-coding numbers in logic.
- **Audio**: Web Audio API, created lazily by `ensureAudio()` (browsers require a user gesture). Sound effects are built from `beep()` and `noiseBurst()`, and are grouped in the `sfx` object. Respect the `muted` state.
- **Input**: keyboard (`keys` map, keyed by `e.code`), mouse steering and click-to-fire on the canvas, and touch joystick/buttons. `isTouchDevice` gates the touch UI.
- **Persistence**: `localStorage` only, under keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Always wrap storage access so the game still works if storage is unavailable, as it is in some private/sandboxed browsers.
- **Accessibility**: `announce()` writes to the `#srLive` live region for screen readers. A reduced-motion setting disables screen shake, flashes, and pulses; it defaults to the OS `prefers-reduced-motion` value.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not add a build step, dependencies, or external CDN scripts without a request.
- Match the existing style: 2-space indentation, single quotes in JS, `const` by default, camelCase names, and `UPPER_SNAKE_CASE` for config constants and `STORAGE_*` keys.
- Keep changes small and local. Game feel (speeds, spawn rates, HP, scoring) is controlled by the tuning tables, so adjust those rather than restructuring the loop.
- When adding a difficulty, enemy, boss, or theme, add an entry to the matching table and check that the rest of the code reads it generically (for example, `BOSSES[(stage - 1) % BOSSES.length]` wraps around).
- Any new HUD element or overlay text must work on both desktop and touch layouts.

## Verifying changes

1. Open `index.html` in a browser, or serve the repo root with a static server.
2. Check the start overlay, all three difficulties, and a full stage transition to a boss.
3. Check pause (`P`/`Esc`), mute, and reduced-motion toggles, and that settings persist after reload.
4. On a narrow or touch viewport, confirm the joystick, FIRE, and BOMB controls respond.
5. Watch the browser console for errors; the game should run without them.

There are no automated tests, so report manual verification honestly and say what was not checked.

## Git

- Development branch for this work: `claude/gifted-tesla-g0lmzu`. Do not push to other branches without permission.
- Do not open pull requests unless explicitly asked.
