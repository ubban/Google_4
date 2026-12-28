# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo (`ubban/Google_4`) is a small, dependency-free web game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up.

- `index.html` — the entire game: inline `<style>`, markup, and one inline `<script>` (an IIFE). No build step, no packages, no framework.
- `README.md` — a stub; keep it accurate if you change how the project is run or described.
- No tests, linter, or CI config exists yet.

## Running it

Open `index.html` directly in a browser, or serve the folder with any static server (e.g. `python3 -m http.server`). Nothing needs to be installed.

## Code layout inside `index.html`

- **Config tables** (near the top of the script): `DIFFICULTIES` (spawn rates, lives, bombs, boss HP multiplier per Easy/Normal/Hard), `KILLS_PER_STAGE`, `THEMES` (sky palettes, one per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled by stage), `BOSS_PATTERNS` (boss bullet patterns).
- **Persistence**: `localStorage` keys are prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Keep the prefix when adding keys.
- **Audio**: synthesized with the Web Audio API (`beep`, `noiseBurst`); audio starts only after a user gesture via `ensureAudio()`.
- **Adaptive quality**: `trackPerf()` drops the `quality` level (0 full → 2 low) when frame time is high, and restores it when there's headroom.
- **Simulation vs. rendering**: `update(dt)` advances game state; `draw()` renders. `loop()` calls `trackPerf`, then `update`, then `draw`, while `running && !paused`.
- **Canvas sizing**: fixed logical size `BASE_W × BASE_H` (480×720), scaled by `resize()`.
- **Input**: keyboard (arrows/WASD move, Space fire, X or Shift bomb, P/Esc pause), mouse (move to steer, click to fire), and touch (left-side joystick drag, FIRE and BOMB buttons).
- **Accessibility**: `announce()` writes to an ARIA live region; a reduced-motion toggle disables screen shake, flashes, and pulses. Respect `prefers-reduced-motion` when adding effects.

## Conventions

- Keep the game in a single self-contained `index.html` unless the user asks to split it. Don't add a bundler or dependencies without asking.
- Use the existing style: `const` for config, plain functions, two-space indentation, single quotes in JS.
- Put new tunable numbers in the config tables rather than hard-coding them in logic.
- Game-state changes go in `update()`, and drawing goes in `draw()`. Don't mix them.
- Any new `localStorage` key uses the `skyfighter.` prefix.
- Don't use `alert`/`confirm`; use the existing overlay and HUD elements.

## Verifying changes

There is no automated test suite. To verify a change:

1. Load the page in a browser and start a game on each difficulty.
2. Check the console for errors while playing through at least one stage transition and one boss fight.
3. For changes to input, check both keyboard and touch paths (touch can be emulated in devtools).
4. For changes to rendering or effects, check with reduced motion both on and off.

If you add tests or tooling, document the commands here.

## Git

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-7qyg1u`). Don't push to other branches without permission.
- Don't open a pull request unless the user asks for one.
