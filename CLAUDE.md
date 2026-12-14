# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free browser game called **Sky Fighter**: a Raiden-style vertical shoot-'em-up. The entire game lives in a single self-contained file, `index.html` (~1,670 lines: inline `<style>`, markup, and one inline `<script>`). There is no build step, no package manager, and no test suite.

Files:

- `index.html` — the whole game (HTML, CSS, and JavaScript).
- `README.md` — minimal placeholder.
- `CLAUDE.md` — this file.

## Running the game

No build or install is needed. Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/
```

## Architecture of `index.html`

- **Structure:** the `<canvas id="gameCanvas">` is the playfield. HUD elements (score, best, multiplier, weapon, hearts, bombs, boss bar, stage banner, combo pop) and the start/pause/game-over overlay are plain DOM elements positioned over it. Touch controls (`#touchControls`: joystick, fire, bomb) are DOM too.
- **Single IIFE:** all game code sits inside one `(function () { 'use strict'; ... })();`. Nothing is exposed on `window`; keep it that way unless there is a reason.
- **Fixed logical resolution:** `BASE_W = 480`, `BASE_H = 720`. `resize()` scales the canvas to fit the viewport. Game coordinates always use the base size.
- **Main loop:** `loop(now)` is driven by `requestAnimationFrame`. It clamps `dt` to 0.05 s, then calls `update(dt)` and `draw()` only while `running && !paused`. Game logic must stay frame-rate independent by scaling by `dt`.
- **Tunables live in constants near the top of the script:**
  - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rate, enemy speed, enemy shoot chance, lives, bombs, and boss HP multiplier.
  - `KILLS_PER_STAGE` (18): kills needed to advance a stage.
  - `THEMES`, `ENEMY_TYPES`, `BOSSES`, and `BOSS_PATTERNS` (boss bullet patterns: radial, aimed spread, columns, spiral, cross, homing, double ring).
- **Persistence:** `localStorage` keys are prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Every access must stay wrapped so the game still works when storage is unavailable (private mode, blocked site data).
- **Audio:** Web Audio API, created lazily by `ensureAudio()` after a user gesture. Sound effects are synthesized (`beep`, `noiseBurst`), not loaded from files.
- **Accessibility:** `prefers-reduced-motion` is honored by default and can be toggled in the UI. There is a screen-reader live region (`#srLive`) written through `announce()`.
- **Input:**
  - Keyboard: `WASD` / arrow keys to move, `Space` to fire, `X` / `Shift` for bomb, `P` / `Esc` to pause.
  - Touch and pointer: a joystick in `#moveZone`, plus fire and bomb buttons.

## Conventions

- Keep the game as a single file unless the user asks for a split. Do not add a bundler, framework, or npm dependencies without a clear request.
- Stay in vanilla JavaScript and CSS. Match the existing style: 2-space indent, `const`/`let`, arrow functions for callbacks, and `'use strict'`.
- Put new tunable values into the existing constant tables rather than hard-coding magic numbers in update/draw code.
- Preserve mobile support. Touch handlers use `{ passive: false }` where they call `preventDefault()`. Check layout at phone width after UI changes.
- Keep rendering and logic separate: `update()` changes state, `draw()` only reads it.
- Do not change `localStorage` key names without a migration plan, because they hold players' saved best score and settings.

## Verifying changes

There are no automated tests or linters configured. To verify a change:

1. Load `index.html` in a browser and check the browser console for errors.
2. Play through the start, a stage transition, a boss fight, a bomb, pause/resume, and game over.
3. Check both keyboard and touch controls if the input code changed.
4. Check a phone-sized viewport if the layout or touch code changed.

If you add tests or tooling later, document the commands here.

## Git

- Default development branch for automated work: `claude/gifted-tesla-z96vet`. Do not push to other branches without explicit permission.
- Write clear, imperative commit messages describing the gameplay or code change.
