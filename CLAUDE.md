# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-em-up built as a
single-page HTML5 canvas game.

- `index.html` is the entire game: markup, CSS (`<style>`, lines 10–359), canvas
  element, HUD/overlay markup, and all JavaScript (`<script>`, starting ~line 422).
- `README.md` is a stub (title only).
- There is no build step, package manager, bundler, test suite, or linter. Do not
  add one unless the user asks.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static
file server (e.g. `python3 -m http.server`). No install step is needed.

## Code layout inside `index.html`

The script is one IIFE (`(function () { 'use strict'; ... })();`). Key sections, in
the order they appear:

- **DOM references**: `const` lookups by element id at the top of the script.
- **Persistence keys**: `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`,
  `STORAGE_REDUCED`, all prefixed `skyfighter.` in `localStorage`.
- **Tunables**: `DIFFICULTIES` (spawn rates, enemy speed, shoot chance, lives, bombs,
  boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (sky/cloud/sun palettes per
  stage), `ENEMY_TYPES`, `BOSSES`, and `BOSS_PATTERNS` (bullet pattern functions).
- **Audio**: lazily created via `ensureAudio()`; sound effects are built from
  `beep()` and `noiseBurst()` plus the `sfx` object. Mute state is persisted.
- **Input**: keyboard (`keys` map, `keydown`/`keyup` on `window`), mouse on the canvas,
  and touch joystick plus FIRE/BOMB buttons. Touch controls are enabled only on touch
  devices.
- **Game state**: `resetGame()` initializes state; `update(dt)` advances simulation;
  `draw()` renders; `loop(now)` drives both via `requestAnimationFrame`, with `dt`
  clamped to 0.05 s.
- **Game flow**: `fireWeapon()`, `useBomb()`, `applyPowerUp()`, `loseLife()`,
  `killBoss()`, `endGame()`, `togglePause()`.
- **Canvas size**: logical size is `BASE_W` × `BASE_H` (480×720), scaled by `resize()`.

Keep new code in the same IIFE and follow the existing naming style (camelCase
functions, UPPER_CASE for constant tables, `STORAGE_*` for localStorage keys).

## Conventions

- Keep the game as a single self-contained HTML file unless the user asks for a
  split. External resources should be avoided so the file runs offline.
- Preserve user-facing controls when changing input code. Current bindings:
  - Move: arrows / WASD, or mouse, or left-side drag on touch.
  - Fire: Space (held), or mouse click, or FIRE button.
  - Bomb: X or Shift, or BOMB button.
  - Pause: P or Esc, or the pause button.
- Respect the reduced-motion setting: effects such as screen shake and the
  flash/vignette should check `reducedMotion` before animating.
- Accessibility hooks exist (an `aria-live` region `srLive` via `announce()`). Use
  `announce()` for important state changes such as stage changes or game over.
- Store any new persisted setting under a `skyfighter.`-prefixed key and wrap
  `localStorage` access so it degrades gracefully if storage is unavailable.

## Verifying changes

There are no automated tests. After changing game logic or rendering:

1. Open `index.html` in a browser (or use the pre-installed Playwright Chromium) and
   confirm there are no console errors on load.
2. Start a game, then exercise the changed path (movement, firing, bombs, pause,
   difficulty change, boss fight) and check the HUD updates.
3. For touch-related changes, test with a touch-emulated viewport.

## Git

- Development branch for this repo: `claude/gifted-tesla-5k938x`.
- Commit messages should be short and imperative, with a body describing the change
  when it is non-trivial, following the style of the existing commit history.
- Do not open a pull request unless the user asks for one.
