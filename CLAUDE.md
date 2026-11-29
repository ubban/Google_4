# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

A small static web project. The only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in a single `<canvas>` in the browser. `README.md` is a placeholder.

Files:

- `index.html` (~1,670 lines): the whole game. CSS is inline in `<style>` (starts around line 10), markup is in `<body>`, and all JavaScript is one IIFE in an inline `<script>` (starts around line 422).
- `README.md`: placeholder, no real docs.

There is no `package.json`, build step, bundler, linter, or test suite. Do not invent npm scripts or test commands. To run the game, open `index.html` in a browser, or serve the directory with any static server.

## Working conventions

- Keep the game self-contained in `index.html` unless the user asks for a split. No external dependencies, CDN scripts, or frameworks are currently used, and none should be added without a reason.
- Keep the code inside the existing IIFE and `'use strict'`. Do not add globals.
- Follow the existing naming: `UPPER_SNAKE_CASE` for constants and config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `STORAGE_*`), `camelCase` for functions and variables, and `const` by default.
- Game tuning lives in data tables near the top of the script (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`, `KILLS_PER_STAGE`). Prefer changing those tables over hard-coding numbers in logic.
- Base play field is `BASE_W = 480`, `BASE_H = 720`, scaled by `resize()`. Keep coordinates in base units.
- Persisted player settings use `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Any new setting should use the same prefix and be wrapped so it still works if storage is unavailable.
- Accessibility features already exist: an `aria-live` region (`srLive`) fed by `announce()`, a reduced-motion toggle, and an adaptive quality setting in `trackPerf()`. Keep them working when you change related code.

## Architecture notes for `index.html`

- **Loop:** `requestAnimationFrame(loop)` calls `update(dt)` then `draw()` while `running && !paused`. `dt` is clamped to 0.05s.
- **State:** top-level `let` variables inside the IIFE hold game state. `resetGame()` initializes it for a new run.
- **Entities:** enemies, bullets, power-ups, and explosions are plain arrays of objects, updated in `update()` and drawn in `draw()`.
- **Bosses:** `BOSSES` supplies names and colors. `BOSS_PATTERNS` holds attack functions (`fireRadial`, `fireCross`, and so on). `updateBoss()` cycles through them.
- **Audio:** a Web Audio API synth (`ensureAudio`, `beep`, `noiseBurst`, `sfx.*`). Audio starts only after a user gesture, so call `ensureAudio()` from input handlers, not at load time.
- **Input:** keyboard (arrows/WASD to move, Space to fire, X or Shift to bomb, P or Escape to pause), mouse on the canvas, and a touch joystick plus fire/bomb buttons.

## Testing and verification

There is no automated test suite. For any change to gameplay or rendering:

1. Open `index.html` in a browser, or use the Playwright install available in the environment (`require('playwright')`, Chromium preinstalled).
2. Start a run, and exercise the code you changed: movement, firing, a bomb, a stage transition, a boss, pause, and game over.
3. Check the browser console for errors.
4. If the change is visual, take a screenshot and compare it with the previous state.

If a check cannot be run, say so in the summary. Do not claim the game was tested when it was not.

## Git

- Develop on the branch the session names. Do not push to other branches without explicit permission.
- Write commit messages in the imperative mood, with a short summary line. Explain the why in the body when the change is non-obvious.
- Do not commit editor or OS junk. There is no `.gitignore` yet; add one only if the user asks.
