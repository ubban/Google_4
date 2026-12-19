# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small, static, single-file web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as one self-contained HTML5 canvas page.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS, and JavaScript in one file (~1,670 lines). |
| `README.md` | Minimal project readme. |

There is no build system, package manager, bundler, test suite, or server-side code. Do not add one unless the user asks.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static file server (for example `python3 -m http.server`). No install step is needed.

## Architecture of `index.html`

- **Structure:** a single `<style>` block, the page markup (HUD, overlay card, touch controls, `<canvas id="gameCanvas">`), and a single `<script>` block.
- **Script scope:** all game code lives inside one IIFE with `'use strict'`. Nothing is exposed on `window`, so keep new code inside that scope.
- **Main loop:** `requestAnimationFrame(loop)` calls `update(dt)` then `draw()` while the game is running and not paused. `dt` is clamped to 0.05 s.
- **Tunables:** difficulty settings live in `DIFFICULTIES` (spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier). Stage themes live in `THEMES`, enemy definitions in `ENEMY_TYPES`, boss definitions in `BOSSES`, and boss attack patterns in `BOSS_PATTERNS`. `KILLS_PER_STAGE` controls stage progression. Prefer changing these tables over hard-coding new numbers.
- **Audio:** synthesized with the Web Audio API (`beep`, `noiseBurst`, `ensureAudio`). No audio files are loaded. `ensureAudio()` must run from a user gesture before sound plays.
- **Rendering:** all drawing is done with Canvas 2D primitives (`drawPlane`, `drawBossShip`, `drawClouds`, and so on). No image assets are used.
- **Input:** keyboard (arrows/WASD to move, Space to fire, X or Shift for bomb, P or Escape to pause), plus touch controls (joystick, fire, and bomb buttons) shown on touch devices.
- **Persistence:** `localStorage` only, under keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Every access should tolerate storage being unavailable.
- **Accessibility:** an `aria-live` region (`srLive`) is fed through `announce()`. A reduced-motion mode disables screen shake and similar effects. Keep both working when adding new feedback.

## Conventions

- Keep everything in `index.html` unless the user explicitly asks to split it. Splitting would change how the project is deployed and opened.
- Match the existing style: 2-space indentation, `const`/`let`, arrow functions for callbacks, and short descriptive function names.
- Do not add external CDN scripts, fonts, or assets without asking. The game is intentionally dependency-free.
- Keep the game playable at phone width. Touch controls are already implemented; changes to layout should preserve them.
- When changing gameplay numbers, update the tables above rather than scattering literals through the code.

## Git and workflow

- Default development branch for this repo: `claude/gifted-tesla-felhz1`. Do not push to other branches without explicit permission.
- Do not open a pull request unless the user explicitly asks for one.
- Commit messages should be concise and describe the change in the imperative mood. Keep the commit history readable: one logical change per commit.

## Verifying changes

There is no automated test suite. To verify a gameplay change:

1. Open `index.html` in a browser (or a headless Chromium via Playwright) and start a game.
2. Check the affected behavior directly: movement, firing, bombs, stage transitions, boss fights, pause, and game over.
3. Confirm there are no console errors on load.

Say clearly in your summary when a change was only checked by reading the code and not by running it.
