# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs entirely in the browser. It is a single self-contained file:

- `index.html` — the whole game: markup, CSS (`<style>`), and JavaScript (`<script>`). No build step, no bundler, no dependencies.
- `README.md` — a one-line placeholder.

To run it, open `index.html` in a browser (or serve the directory with any static server). There is no test suite, linter, or package manager configured.

## Repository layout

| Path | Purpose |
| --- | --- |
| `index.html` (~1,670 lines) | Entire game |
| `index.html` lines ~10–359 | CSS: HUD, overlay card, touch controls, boss bar, flash/vignette effects |
| `index.html` lines ~363–421 | Static DOM: canvas, HUD, top bar, touch controls, start/pause overlay |
| `index.html` lines ~422–1667 | Game script, wrapped in an IIFE with `'use strict'` |
| `README.md` | Placeholder |

Git: develop on `claude/gifted-tesla-9or7hp`. Do not push to other branches without permission.

## Architecture of the game script

The script is one IIFE. Everything is module-private; the only shared state is the DOM and `localStorage`.

- **Setup & DOM refs** — cached `getElementById` handles at the top of the IIFE.
- **Persistence** — `localStorage` keys prefixed `skyfighter.`: `bestScore`, `muted`, `difficulty`, `reducedMotion`.
- **Adaptive quality** — `trackPerf(dt)` averages the last 45 frame times and steps `quality` (0 full, 1 medium, 2 low) down when the frame rate drops below ~40 fps and back up above ~56 fps.
- **Config tables**
  - `DIFFICULTIES` — `easy` / `normal` / `hard`: spawn rate, enemy speed, enemy shoot chance, lives, starting bombs, boss HP multiplier.
  - `THEMES` — six sky palettes, one per stage (cycled).
  - `ENEMY_TYPES` — `grunt`, `interceptor` (weaving), `tank` (4 HP, unlocks at stage 2).
  - `BOSSES` — six bosses (`VANGUARD` … `TITAN`) with colors and HP multipliers.
  - `BOSS_PATTERNS` — bullet patterns (radial, aimed spread, columns, spiral, cross, homing, double ring).
  - `KILLS_PER_STAGE` — 18 kills advance the stage.
- **Audio** — Web Audio synthesized sounds (`beep`, `noiseBurst`) created lazily by `ensureAudio()`, which must run inside a user gesture. Respects `muted`.
- **Input** — keyboard (arrows/WASD, Space fire, X/Shift bomb, P/Esc pause), mouse (move to steer, click to fire), and touch (left-side joystick zone, FIRE and BOMB buttons).
- **Game state** — `player`, enemy/bullet/power-up arrays, `bestScore`, `running`, `paused`, `lastTime`. `resetGame()` initializes a run.
- **Update / draw** — `update(dt)` runs game logic and `draw()` renders to the canvas. `loop(now)` is the `requestAnimationFrame` driver; `dt` is clamped to 50 ms. Updates and draws only run when `running && !paused`.
- **Weapons** — `player.weapon` is `'vulcan'` or `'laser'`; `'weapon'` power-ups toggle between them and raise `level`. `'life'` and `'bomb'` power-ups grant a life or a smart bomb.
- **Accessibility** — `announce()` writes to the `#srLive` ARIA live region. Reduced motion (`reducedMotion`) disables screen shake, flash, and pulse effects.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not add a build step, framework, or npm dependencies without explicit approval — the zero-dependency, open-the-file design is intentional.
- Match the existing style: 2-space indentation, `const`/`let`, arrow functions for callbacks, section comments in the form `// ---------- Name ----------`.
- Keep gameplay tuning in the config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding numbers in logic.
- Use the `skyfighter.` prefix for any new `localStorage` key.
- Any new UI text that changes on game events should go through `announce()` so screen readers get it.
- Respect `reducedMotion` for any new screen shake, flashing, or pulsing effect.
- Keep the mobile controls working: anything bound to keyboard or mouse should have a touch path.

## Testing and verification

There is no automated test suite. To verify a change:

1. Open `index.html` in a browser (or serve the folder statically).
2. Play through at least one stage on each difficulty you touched, including a boss fight.
3. Check the pause key (P / Esc), mute and reduced-motion toggles, and the best-score persistence across reloads.
4. On a touch-capable or narrow viewport, confirm the joystick, FIRE, and BOMB controls still respond.

If a Playwright browser is available, a headless smoke test can load the page, click `#startBtn`, and check for console errors. Note in the PR description whether you ran it.

## Git and PR guidance

- Commit messages: short imperative summary line (e.g., `Add Sky Fighter: ...`), body explaining the why when non-obvious.
- Do not create a pull request unless the user asks for one.
- Do not commit local secrets or editor/OS files; the repo currently ships with none.
