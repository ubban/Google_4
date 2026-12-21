# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free web project. Its only real content is
**Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single
self-contained HTML5 canvas page.

| Path        | Purpose                                                        |
|-------------|----------------------------------------------------------------|
| `index.html`| The entire game: inline CSS, markup, and one IIFE `<script>`.   |
| `README.md` | Minimal project readme (title only).                           |
| `CLAUDE.md` | This file.                                                     |

There is no build step, package manager, test suite, linter, or server
requirement. Open `index.html` directly in a browser, or serve the directory
with any static file server.

## Repository and branches

- Default branch: `main`.
- Development branch for this work: `claude/gifted-tesla-iuzbcj`. Commit and
  push there. Do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.

## Architecture of `index.html`

The file has three sections, in order:

1. **`<style>`**: a dark color scheme (`color-scheme: dark`). Layout uses a
   full-viewport flex container with a centered `#gameCanvas`. The HUD
   (`#hud`) is a row of pill-shaped `.stat` elements. Hearts, bombs, weapon,
   and multiplier live there. Mobile touch controls (`#touchControls`) are
   positioned absolutely over the canvas.
2. **`<body>` markup**: the canvas, the HUD, the start/pause overlay
   (`#overlay`), the flash and vignette effects, the boss health bar, the
   stage banner, the combo popup, and the touch controls. Element IDs are
   referenced directly by the script.
3. **`<script>`**: one `(function () { 'use strict'; ... })();` IIFE. Nothing
   is exposed on `window`. Keep it that way unless there is a clear reason.

Major sections inside the script, roughly in file order:

- **DOM lookups and constants**: element references, `STORAGE_*` keys,
  `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (six sky palettes, one per
  stage cycle), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES` (six
  bosses with name, palette, and `hpMul`).
- **Persistence**: best score, mute, difficulty, and reduced-motion
  preference are stored in `localStorage` under the `skyfighter.*` keys.
- **Audio**: a Web Audio API synth (`ensureAudio`, `beep`, `noiseBurst`).
  No audio files are loaded. Audio starts only after a user gesture.
- **Input**: keyboard (`keys` map), mouse steering and fire, and a touch
  joystick with FIRE and BOMB buttons. Canvas coordinates are mapped through
  `canvasPointFromEvent`.
- **Game state and loop**: `resetGame`, `update(dt)`, `draw()`, and a
  `requestAnimationFrame` `loop`. `dt` is clamped to 50 ms so a backgrounded
  tab cannot cause a large jump.
- **Weapons and power-ups**: `fireWeapon` (Vulcan and Laser, three power
  levels), `applyPowerUp`, and bombs (`useBomb`) that clear the screen and
  damage bosses.
- **Bosses**: `spawnBoss`, `updateBoss`, and `BOSS_PATTERNS`, a set of
  bullet-pattern functions (radial, aimed spread, columns, spiral, cross,
  homing, double ring). `killBoss` advances the stage.
- **Scoring**: kill-chain multiplier (`addScore`, `breakChain`).
- **Rendering**: `drawPlane`, `drawBossShip`, `drawClouds` (parallax layers),
  and the main `draw()`.

Gameplay state flows through module-level `let` variables inside the IIFE.
Keep new state there, next to related code.

## Controls (from in-game hint)

- Mouse: move to steer, click to fire.
- Arrows or WASD: move. Space: fire.
- X or Shift: bomb. P or Esc: pause.
- Touch: drag in the left zone to fly, tap FIRE, tap BOMB.

## Conventions

- **Single file**: keep the game in `index.html`. Do not split it into
  modules or add a bundler unless the user asks for that change.
- **No dependencies**: do not add libraries, CDN scripts, or a package.json
  without asking. The page is meant to work offline by opening the file.
- **Style**: match the existing code. Use 2-space indentation, single quotes
  in JavaScript, `const` by default, `let` for mutable game state, and
  arrow functions for callbacks. Keep the IIFE wrapper.
- **Constants over magic numbers**: put tunable values in `DIFFICULTIES`,
  `ENEMY_TYPES`, `BOSSES`, or `THEMES` rather than inlining them.
- **Accessibility**: respect `prefers-reduced-motion` (see `reducedMotion`).
  Keep the `#srLive` announcements in sync with important state changes.
- **Input on both desktop and touch**: any new control needs a keyboard path
  and a touch path, and both must update the controls hint text.
- **Persistence keys**: new stored settings use the `skyfighter.` prefix.
  Read and write them with the same defensive pattern already in use.

## Verifying changes

There is no automated test suite. To verify a change:

1. Open `index.html` in a browser (or serve the directory locally).
2. Check the browser console for errors on load and during play.
3. Play through at least one stage. Cover the affected code path, such as a
   weapon, boss pattern, power-up, or difficulty setting.
4. For layout changes, check a narrow mobile viewport and a desktop viewport.
5. Toggle pause, mute, and reduced motion, and confirm the HUD and overlays
   still behave.

If you cannot run the game in this environment, say so explicitly and verify
the change by reading the code paths it touches.

## Git and commits

- Write clear commit messages that describe the behavior change, not just the
  file touched.
- Do not commit secrets or local settings files.
- Keep changes focused. Unrelated cleanups belong in a separate commit.
