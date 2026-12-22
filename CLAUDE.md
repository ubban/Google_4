# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

**Sky Fighter** — a Raiden-style vertical shoot-'em-up, written as a single-page HTML5 canvas game.

- The entire game lives in `index.html` (~1,670 lines): markup, CSS in a `<style>` block, and all JavaScript in one inline `<script>`.
- `README.md` is a placeholder with no project documentation.
- There is no build step, no package manager (`package.json` is absent), no bundler, no test suite, and no linter configuration.

## Running it

Open `index.html` directly in a browser. No server or install step is needed. For a quick local server, any static server works (e.g. `python3 -m http.server` from the repo root).

## Verifying changes

There are no automated tests. After editing, verify by:

1. Loading `index.html` in a browser and checking the browser console for errors.
2. Starting a game and exercising the area you changed (movement, firing, bombs, power-ups, bosses, pause, difficulty, mute, reduced-motion toggle).
3. For layout/UI changes, checking both desktop and phone-width viewports (the touch controls only appear on touch devices).

If you cannot run a browser, say so explicitly rather than claiming the change works.

## Code layout inside `index.html`

The script is one IIFE (`(function () { 'use strict'; ... })();`). Roughly in order:

| Section | What it holds |
|---|---|
| DOM refs | `const x = document.getElementById(...)` at the top of the IIFE. Element IDs are referenced from here; renaming an ID in the HTML requires updating this list. |
| Storage keys | `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` — all prefixed `skyfighter.`. Changing these resets players' saved data. |
| Adaptive quality | `trackPerf` samples frame time and steps a `quality` level (0–2) up or down. |
| Tuning tables | `DIFFICULTIES` (spawn rate, enemy speed/fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`. Most balance changes belong here. |
| Audio | `ensureAudio`, `beep`, `noiseBurst`, and the `sfx` object. Audio is created lazily on first user gesture. |
| Input | Keyboard (`keys`, `keydown`/`keyup`), touch joystick + FIRE/BOMB buttons, and mouse steering/firing on the canvas. |
| Game state | `resetGame`, `update(dt)` (per-frame logic), `draw()` (rendering), `loop(now)` (rAF driver, `dt` clamped to 50 ms). |
| Weapons & bosses | `fireWeapon`, `BOSS_PATTERNS` and the `fire*` pattern helpers, `updateBoss`, `killBoss`. |
| Lifecycle | `loseLife`, `endGame`, `togglePause`, `startBtn` handler. |

Game logic is driven by `dt` (seconds), so per-frame motion should be scaled by `dt` rather than assumed 60 fps.

## Controls (keep these in sync with the on-screen hint)

- Keyboard: Arrows/WASD move, Space fire, X or Shift bomb, P or Esc pause.
- Mouse: move to steer, click to fire.
- Touch: drag left zone to fly, FIRE and BOMB buttons on the right.

The on-screen help text is in `#controlsHint` in the HTML. If you change a binding, update that text too.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split files. Do not introduce a build system or framework without being asked.
- Vanilla JS only; no external libraries are currently loaded.
- Match the existing style: 2-space indentation, `const`/`let`, arrow callbacks, section headers written as `// ---------- Name ----------`.
- Respect the reduced-motion setting: screen shake, hit flash, and vignette pulse are gated by `reducedMotion`. New visual effects that move the screen or flash should honor it too.
- Accessibility: announce important state changes through `announce()` (the `#srLive` live region) where appropriate.
- Persisted values go through `localStorage` wrapped in the existing `STORAGE_*` keys; if storage is unavailable, the game should still run.

## Git

- Development branch for automated work: `claude/gifted-tesla-yp6zq0`. Push there, not to `main`.
- Do not open pull requests unless explicitly asked.
