# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up rendered on an HTML5 `<canvas>`.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (`<style>`, lines 10–359), canvas element, and all JavaScript (inline `<script>` starting ~line 422). |
| `README.md` | One-line project title. |

There is no build step, no package manager, no bundler, no tests, and no linter configured. Do not add any of these unless the user asks.

## Running the game

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- Verify changes by playing them in a browser. There are no automated tests to run.

## Code architecture (`index.html`)

- The whole script is one IIFE wrapped in `(function () { 'use strict'; ... })();`. Keep new code inside it so nothing leaks onto `window`.
- Vanilla JavaScript only. Do not introduce frameworks or CDN dependencies.
- **Fixed logical resolution:** `BASE_W = 480`, `BASE_H = 720`. `resize()` scales the canvas to fit the viewport. Game coordinates are in base units.
- **Main loop:** `loop(now)` computes `dt` (clamped to 0.05 s), calls `trackPerf`, then `update(dt)` and `draw()` while `running && !paused`. Keep game logic in `update*` functions and rendering in `draw*` functions.
- **Adaptive quality:** `quality` (0 full, 1 medium, 2 low) is raised or lowered by `trackPerf` based on average frame time. Visual effects should respect this value and `reducedMotion`.
- **Tuning data lives in constant tables near the top of the script:**
  - `DIFFICULTIES` — spawn rates, enemy shoot chance, starting lives and bombs, boss HP multiplier for easy / normal / hard.
  - `KILLS_PER_STAGE`, `THEMES` (background palettes per stage), `ENEMY_TYPES`, `BOSSES`.
  - `BOSS_PATTERNS` — bullet patterns for boss attacks (`fireRadial`, `fireSpiralBurst`, etc.).
  Prefer changing these tables over hard-coding numbers in logic.
- **Persistence:** `localStorage` keys are `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, and `skyfighter.reducedMotion`. Any new key should use the `skyfighter.` prefix. Keep reads and writes tolerant of missing values.
- **Audio:** Sound is synthesized with the Web Audio API (`ensureAudio`, `beep`, `noiseBurst`). There are no audio asset files. `ensureAudio()` must run from a user gesture.
- **Input:** Keyboard (`keys` map), mouse (`canvasPointFromEvent`), and touch (virtual joystick on `moveZone`, `fireBtn`, `bombBtn`). Any new control must work on both desktop and touch.
- **Accessibility:** Status text is announced through the `srLive` live region via `announce()`. Keep it updated for important state changes (stage start, boss, game over).
- **HUD and overlays:** DOM elements (score, hearts, bombs, weapon, boss bar, stage banner, overlay card) are updated by functions such as `renderHearts`, `renderBombs`, `showStageBanner`, `showComboPop`. Use these helpers rather than manipulating the DOM inline.

## Conventions

- Match the existing style: two-space indentation, single quotes in JS, `const` by default, arrow functions for callbacks, and section comments like `// ---------- Name ----------`.
- Keep the project as a single self-contained `index.html` unless there is a clear reason to split it. If you do split it, update this file.
- Keep the mobile layout working. The viewport meta disables user scaling, and the touch controls are part of the game. Check any layout change at phone width.
- Do not change the storage key names. Doing so would reset players' saved best scores and settings.

## Git workflow

- Develop on the branch `claude/gifted-tesla-01oe8w`. Push with `git push -u origin claude/gifted-tesla-01oe8w`.
- Do not push to other branches without explicit permission.
- Do not open a pull request unless the user explicitly asks for one.
- Commit messages in this repo use a short imperative subject line, then a body that explains what changed and why.
