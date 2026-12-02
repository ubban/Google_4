# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a
Raiden-style vertical shoot-'em-up written as a single-file HTML5 canvas game.

| File        | Purpose                                                        |
| ----------- | -------------------------------------------------------------- |
| `index.html`| The entire game: markup (~360 lines), CSS, and one inline IIFE script. |
| `README.md` | Minimal project readme (title only).                           |

There is no build system, no package manager, no test suite, no bundler, and no
external assets. Audio is synthesized with WebAudio, and all graphics are drawn
procedurally on a `<canvas id="gameCanvas">`.

## Running the game

Open `index.html` directly in a browser, or serve the directory statically:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/
```

No install step is needed.

## Architecture of `index.html`

- **Structure:** `<style>` in `<head>`, DOM overlays (HUD, title/game-over card,
  touch controls, vignette and flash layers) in `<body>`, and a single `<script>`
  that wraps everything in `(function () { 'use strict'; ... })();`. Keep new code
  inside that IIFE so it does not leak globals.
- **Config tables** (top of the script): `DIFFICULTIES` (easy/normal/hard tuning
  for spawn rate, enemy speed, shot chance, lives, bombs, boss HP), `THEMES`
  (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES`
  (six boss variants cycled by stage). Prefer adding or tuning content here rather
  than hard-coding numbers in the update/draw code.
- **Game loop:** a single `requestAnimationFrame(loop)` drives `update(dt)` and
  `draw()`. `dt` is the frame delta; `trackPerf(dt)` adapts a `quality` level
  (0 full, 1 medium, 2 low) when frames run slow. Anything that affects visuals
  should respect `quality` and `reducedMotion`.
- **Input:** keyboard (`keys` map keyed by `e.code`), mouse (`canvasPointFromEvent`),
  and touch (virtual joystick in `moveZone`, plus `fireBtn` and `bombBtn`).
  Keyboard, mouse and touch all feed the same player-control variables.
- **Persistence:** `localStorage` only, under the `skyfighter.*` keys
  (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Always keep the
  `STORAGE_*` constants as the single source of key names.
- **Audio:** `ensureAudio()` lazily creates the `AudioContext` (browsers require a
  user gesture first). Sound effects go through `beep()` and `noiseBurst()`; there
  are no audio files to add.
- **Accessibility:** `announce()` writes to the `srLive` live region. Reduced-motion
  mode disables or softens screen shake and flashes. Keep these hooks working when
  adding new feedback effects.

## Conventions

- **Single file.** Keep the game in `index.html` unless the user asks for a split.
  Do not introduce a bundler, framework, or npm dependency for this project.
- **No external network dependencies.** The game must run offline from a plain
  file open. Do not add CDN scripts or remote fonts/images.
- **Match the existing style:** two-space indentation, single quotes in JS,
  `const`/`let` (no `var`), arrow functions for callbacks, and short section
  banners of the form `// ---------- Section ----------`.
- **Mobile first-class.** Layout must work at phone widths. Touch controls use
  `{ passive: false }` with `preventDefault()` where needed. Test any HUD or
  control change at a narrow viewport as well as desktop.
- **Keep `resize()` authoritative** for canvas sizing. Game logic uses the
  `BASE_W`/`BASE_H` logical resolution (480×720).

## Verifying changes

There are no automated tests or linters. Before reporting a change as done:

1. Open the page (or serve it locally) and confirm there are no console errors.
2. Exercise the path you changed: start a run, fire, use a bomb, pause/resume,
   trigger a stage change or boss if relevant, and reach game over.
3. For visual or layout changes, check both a desktop viewport and a phone-sized
   viewport.
4. If you cannot run a browser in the current environment, say so explicitly and
   verify by reading the code instead.

## Git workflow

- Default working branch for automated sessions: `claude/gifted-tesla-6wxh8f`.
- Commit with clear messages that describe the gameplay or UI change. Do not
  create pull requests unless the user asks for one.
- Do not commit local or secret files. This repo currently has none, but keep it that way.

## Guidance for future changes

- When adding a new enemy, boss, or power-up, add its entry to the relevant config
  table and reuse the existing spawn, draw, and collision helpers.
- When adding a stored setting, add a `STORAGE_*` constant and read it with a
  fallback default, the same way the existing settings do.
- Update this file if the architecture, controls, or conventions change.
