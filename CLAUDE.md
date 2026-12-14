# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only app is **Sky Fighter**, a Raiden-style
vertical shoot-'em-up written as a single self-contained HTML5 canvas page.

## Repository layout

| Path        | Purpose                                                                 |
|-------------|-------------------------------------------------------------------------|
| `index.html`| The entire game: inline `<style>`, markup, and one IIFE `<script>` (~1,670 lines). |
| `README.md` | Minimal placeholder (title only).                                       |
| `.git/`     | Git metadata. Do not edit by hand.                                      |

There is no build step, no package manager, no bundler, no test suite, and no linter
configured. Do not add `package.json`, a build system, or dependencies unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server
(for example `python3 -m http.server` from the repo root) and visit it at `localhost`.

## Architecture of `index.html`

- **Single file.** CSS lives in one `<style>` block near the top; markup is in `<div id="container">`;
  all logic is in one `<script>` wrapped in an IIFE, so nothing leaks to `window`
  except the event listeners the game registers.
- **Canvas.** Rendering uses `#gameCanvas` at a fixed logical size of `BASE_W × BASE_H`
  (480 × 720), scaled to fit the viewport by `resize()`. Gameplay coordinates should stay
  in that logical space.
- **HUD and overlays.** Score, best, multiplier, weapon, hearts, and bombs are DOM elements
  inside `#hud`, updated from game state. The title/game-over card is `#overlay`.
  Screen-reader announcements go through `#srLive` via `announce()`.
- **Tuning tables** are plain constants near the top of the script and are the first place to
  look when changing balance:
  - `DIFFICULTIES` (easy / normal / hard): spawn rates, enemy speed, enemy fire chance,
    starting lives and bombs, boss HP multiplier.
  - `KILLS_PER_STAGE` and `THEMES` (the per-stage sky palettes).
  - `ENEMY_TYPES` and `BOSSES`, plus `BOSS_PATTERNS` (bullet-pattern functions such as
    radial, spiral, cross, homing).
- **Main loop.** `update(dt)` advances the simulation; drawing functions (`drawPlane`,
  `drawBossShip`, and others) render each frame. Keep update and draw logic separate.
- **Audio.** Sound effects are synthesized with the Web Audio API (`beep`, `noiseBurst`).
  The `AudioContext` is created lazily in `ensureAudio()` after a user gesture, so do not
  construct it at load time.
- **Persistence.** `localStorage` keys are prefixed `skyfighter.`:
  `bestScore`, `muted`, `difficulty`, `reducedMotion`. Every read and write should tolerate
  storage being unavailable.

## Controls (keep the docs in sync)

The on-screen hint (`#controlsHint`) is the user-facing reference. If you change a control,
update that hint as well.

- Keyboard: Arrows / WASD move; Space fires; X or Shift drops a bomb; P or Esc pauses.
- Mouse: move to steer, hold click to fire.
- Touch: drag in the left zone to fly, FIRE and BOMB buttons on the right.

## Conventions

- Keep the game self-contained in `index.html`. Do not introduce external scripts,
  stylesheets, or fonts without a clear reason, since the page is meant to work offline
  as a single file.
- Match the existing style: 2-space indent, single quotes in JavaScript, `const` by default,
  and `camelCase` identifiers. Constants that act as tuning tables use `UPPER_SNAKE_CASE`.
- Preserve the mobile and accessibility behavior (`touch-action`, safe-area insets,
  reduced-motion toggle, `aria-live` announcements) when changing UI.
- Balance changes belong in the tuning tables rather than scattered magic numbers.
- Test by actually playing the game in a browser. The project has no automated tests, so
  describe what you verified and what you could not.

## Git workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-8dzk04`).
  Do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.
- Keep commits focused, with a short imperative subject line describing the change.
