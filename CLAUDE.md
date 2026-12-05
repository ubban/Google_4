# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

**Sky Fighter** is a single-page, Raiden-style vertical shoot-'em-up that runs in the browser on a `<canvas>`. It is a static site with no build step, no package manager, and no test suite.

Files:
- `index.html` — the whole game: HTML, inline CSS (`<style>`), and inline JavaScript (`<script>` starting around line 422). Everything lives in this one file.
- `README.md` — minimal project title.

## Running it

No build or install is needed. Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server` and then visit `http://localhost:8000`).

There are currently no tests, linters, or CI configured. Verify changes by loading the game in a browser and playing through the affected behaviour.

## Code layout inside `index.html`

The script is one strict-mode IIFE (`(function () { 'use strict'; ... })();`), so nothing is exposed on `window`. It is organized roughly as:

- **DOM references** — `getElementById` lookups for the canvas, HUD, overlay, and touch controls (top of the script).
- **Persistence keys** — `STORAGE_*` constants (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`) backed by `localStorage`.
- **Performance scaling** — `trackPerf` / `quality` (0 = full, 1 = medium, 2 = low) lowers effects when frame times are high.
- **Tuning tables** — `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage backgrounds), `ENEMY_TYPES`, `BOSSES`. Balance changes usually belong here.
- **Audio** — a lazily created `AudioContext` (`ensureAudio`) with `beep`, `noiseBurst`, and a `sfx` table. Audio must only be created or resumed after a user gesture.
- **Input** — keyboard (`keys`), mouse on the canvas, and touch joystick / FIRE / BOMB buttons.
- **Game loop** — update and draw on `requestAnimationFrame`, with pause support (`togglePause`, `P`/`Esc`).
- **Accessibility** — `announce()` writes to the `srLive` live region; a reduced-motion toggle is honoured and stored.

## Conventions

- Keep the game a single self-contained `index.html` unless the user asks for a split. Do not add a bundler, framework, or npm dependencies without being asked.
- Use plain ES2015+ JavaScript and the Canvas 2D API already in use. Match the existing style: two-space indentation, single quotes, `const`/`let`, and small helper functions.
- Put gameplay numbers in the existing tuning tables rather than hard-coding them in the update loop.
- Any new user-facing text should be reachable by screen readers; use `announce()` for important state changes.
- Respect `reducedMotion` for new screen shake, flashes, or animations, and keep the touch layout usable at phone width (the page is `overflow: hidden` and `touch-action: none`).
- Guard `localStorage` access if you add new keys, since storage can be unavailable in private or restricted contexts.

## Git and workflow

- Develop on the branch assigned for this session (currently `claude/gifted-tesla-vl1yqo`). Do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.
- Commit messages should be short, imperative summaries describing the gameplay or code change.

## When making changes

1. Read the relevant section of `index.html` before editing; the file is large, so search for the symbol you need instead of reading it whole.
2. Make the smallest change that meets the request.
3. Test in a real browser at both desktop and phone widths, covering keyboard, mouse, and (if touched) touch controls.
4. Report what was verified and what was not.
