# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-em-up that runs in the browser. The whole game is a single self-contained file, `index.html` (inline CSS, markup, and one `<script>` block). `README.md` is a placeholder.

There is no build step, package manager, bundler, or test suite. To run the game, open `index.html` in a browser, or serve the directory with any static server.

## Repository layout

- `index.html`: the entire game.
  - `<style>` (lines 10–359): HUD, overlay, touch controls, and theme CSS.
  - `<body>` markup (lines 361–420): canvas `#gameCanvas`, HUD elements, touch controls, and the start/pause overlay `#overlay`.
  - `<script>` (starts about line 422): one IIFE with `'use strict'` that holds all game logic.
- `README.md`: placeholder.
- `.git`: the repository. Development branch: `claude/gifted-tesla-qbeity`.

## Architecture of the game script

Everything lives inside one IIFE. Nothing is exported or attached to `window`, so keep new code inside that scope unless there is a clear reason not to.

- **DOM references**: grabbed once at the top of the IIFE by element id. If you add a UI element, add its lookup there.
- **Persistence**: `localStorage` keys are prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Every read and write should tolerate storage being unavailable.
- **Config tables**: `DIFFICULTIES` (spawn rates, enemy speed and fire chance, lives, bombs, boss HP multiplier), `THEMES` (six stage background palettes, cycled by stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled), `BOSS_PATTERNS` (bullet patterns). Prefer tuning these tables over hard-coding numbers in logic.
- **Main loop**: `loop(now)` runs on `requestAnimationFrame`, caps `dt` at 0.05 s, calls `trackPerf` for adaptive quality, then `update(dt)` and `draw()` while running and not paused.
- **Update / draw split**: `update(dt)` owns all state changes (movement, spawning, collisions, scoring, power-ups, boss logic). `draw()` only renders. Keep side effects out of `draw`.
- **Audio**: Web Audio API, created lazily by `ensureAudio()` after a user gesture. Sounds are built from `beep()` and `noiseBurst()`. `muted` gates playback.
- **Input**: keyboard (arrows/WASD to move, Space or hold-to-fire, X or Shift for bomb, P or Esc for pause), mouse (move to steer, click to fire), and touch (virtual joystick, FIRE, BOMB buttons).
- **Accessibility**: `announce()` writes to the `aria-live` region. Reduced motion (`reducedMotion`) disables screen shake, flashes, and pulses. Respect this flag in any new visual effect.

## Working conventions

- **Keep it one file** unless the user asks for a split. Do not add a build system, framework, or dependencies without an explicit request.
- **Match the existing style**: 2-space indentation, single quotes, `const` and `let` (no `var`), arrow functions for callbacks, and section comments in the form `// ---------- Name ----------`.
- **Keep the game playable without network access.** Do not add external scripts, fonts, or assets that the game needs in order to run.
- **Handle `localStorage` failures.** Wrap access so the game still works in private or restricted browsing.
- **Be careful with timing.** Movement and spawn logic should use `dt` so the game behaves the same at different frame rates.
- **Check touch and keyboard together.** Any new control should work on both desktop and touch, and in the overlay as well as during play.

## Verifying changes

There are no automated tests. After changing game code:

1. Open `index.html` in a browser (or serve the folder statically) and check the console for errors.
2. Start a game, play through at least one stage transition, and confirm the boss fight, power-ups, bombs, pause, and game over all still work.
3. Check the difficulty buttons and mute and reduced-motion toggles, and confirm the best score persists after a reload.
4. For layout changes, check both desktop and a narrow touch-sized viewport.

A headless browser (Playwright with the pre-installed Chromium) is a reasonable way to smoke-test the game when no display is available.

## Git

- Develop on `claude/gifted-tesla-qbeity`. Do not push to other branches without explicit permission.
- Do not create pull requests unless the user asks for one.
- Keep commits focused. Describe the gameplay or code change in the commit message, not the file names.
