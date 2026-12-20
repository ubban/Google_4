# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs as a single, self-contained HTML5 canvas page:

- `index.html` — the entire game: inline `<style>` (CSS, ~lines 10–361), markup (~lines 362–421), and one inline `<script>` IIFE (~lines 422–end) containing all game logic, rendering, audio, and input.
- `README.md` — minimal project readme.

There is no build step, no bundler, no package manager, and no test suite. Do not introduce any of these unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by loading the page and playing: check the overlay, start/pause, difficulty selection, bosses, and mobile touch controls where relevant.
- Keep the game working with no network access. Do not add external script or font dependencies without a clear reason.

## Architecture notes (inside the `<script>` IIFE)

- **Constants**: `DIFFICULTIES` (easy/normal/hard tuning: spawn rates, enemy shot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six sky palettes cycled per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six boss designs), `BOSS_PATTERNS` (bullet patterns). Tune gameplay through these tables rather than hard-coding values in logic.
- **Canvas**: logical size `BASE_W = 480`, `BASE_H = 720`; `resize()` scales it to the viewport.
- **Main loop**: `loop(now)` clamps `dt` to 50 ms, calls `update(dt)` then `draw()` when running and not paused. `trackPerf()` adapts a `quality` level (0–2) from frame times.
- **State**: module-level `let`s (`player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`, `boss`) reset by `resetGame()`.
- **Persistence**: `localStorage` keys are prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Wrap storage access so the game still runs if storage is unavailable.
- **Audio**: Web Audio helpers (`ensureAudio`, `beep`, `noiseBurst`, the `sfx` table). Audio starts only after a user gesture.
- **Accessibility**: `announce()` writes to the `#srLive` live region. Reduced-motion mode disables screen shake, flashes, and pulses. Keep both working when adding effects.

## Controls (keep the in-game hint in sync)

- Keyboard: Arrows/WASD move, Space fires, X or Shift drops a bomb, P or Esc pauses.
- Mouse: move to steer, click to fire.
- Touch: drag left zone to fly, FIRE and BOMB buttons on the right.

If you change a binding, update `#controlsHint` in the markup as well.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Keep the file dependency-free.
- Match the existing style: 2-space indentation, single quotes in JS, `const`/`let`, arrow functions for callbacks, and short helper functions near their use.
- Prefer small, focused edits over broad rewrites of the single file. Re-read the surrounding section before editing, since the file is large.
- Keep the visual language consistent: the HUD uses pill-shaped `.stat` badges with a shadow; colors for new elements should come from the existing palette.

## Git

- Development branch for this task: `claude/gifted-tesla-52ozrb`. Push there with `git push -u origin <branch>`.
- Do not open pull requests unless explicitly asked.
- Commit messages should be concise and describe the gameplay or code change.
