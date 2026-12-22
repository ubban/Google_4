# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free web project containing **Sky Fighter**, a
Raiden-style vertical shoot-em-up built as a single-page HTML5 canvas app.

| File        | Purpose                                                              |
|-------------|----------------------------------------------------------------------|
| `index.html`| The entire game: inline CSS (`<style>`), markup, and JS (`<script>`) |
| `README.md` | Minimal project readme                                               |

There is no build step, no package manager, no bundler, no framework, and no
test suite. Do not introduce any of these unless the user asks.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static
server (for example `python3 -m http.server` from the repo root) and visit
`http://localhost:8000/index.html`. No install step is required.

## Architecture of `index.html`

The game lives in one IIFE (`(function () { 'use strict'; ... })();`) inside the
final `<script>` block. Keep new code inside that IIFE so it does not leak globals.

- **DOM references** are grabbed once at the top of the script (`canvas`,
  `overlay`, HUD elements, touch controls, etc.). Element IDs are referenced by
  name, so renaming an ID in the markup requires updating the matching lookup.
- **Persistence** uses `localStorage` under the `skyfighter.*` keys
  (`bestScore`, `muted`, `difficulty`, `reducedMotion`). The current reads and
  writes are not wrapped in `try/catch`; any new storage access should be, since
  storage can be unavailable (private mode, blocked site data).
- **Difficulty** is defined in the `DIFFICULTIES` table (spawn rates, enemy speed,
  shoot chance, starting lives and bombs, boss HP multiplier). Tune balance there
  rather than hard-coding numbers in game logic.
- **Stages and themes**: `KILLS_PER_STAGE` controls stage progression and `THEMES`
  supplies the sky gradient, cloud, and sun palettes that cycle per stage.
- **Enemies and bosses**: `ENEMY_TYPES` and `BOSSES` hold the data; `BOSS_PATTERNS`
  holds the bullet-pattern functions (radial, aimed spread, columns, spiral, cross,
  homing, double ring) that bosses cycle through in `updateBoss`.
- **Main loop**: `loop(now)` computes a clamped `dt` (max 50 ms), then calls
  `update(dt)` and `draw()` while the game is running and not paused, and always
  schedules the next frame with `requestAnimationFrame`.
- **Update vs. draw**: `update(dt)` owns all game state changes (movement,
  collisions, spawning, scoring, power-ups, bombs). `draw()` is read-only with
  respect to game state and handles rendering, screen shake, and the parallax
  cloud layers (`drawClouds`).
- **Audio** is synthesized with the Web Audio API (`beep`, `noiseBurst`, explosion
  SFX). Audio context creation is deferred to `ensureAudio()` and must be triggered
  by a user gesture. Respect the mute toggle.
- **Accessibility**: an `aria-live` region (`srLive`) is updated through
  `announce()`. A reduced-motion toggle disables screen shake, flashes, and the
  low-health vignette pulse. Preserve both when adding visual effects.
- **Responsive canvas**: the logical play area is `BASE_W` x `BASE_H` (480 x 720);
  `resize()` scales it to the viewport.

## Controls (keep the in-game hint in sync)

- Mouse: move to steer, click to fire.
- Keyboard: Arrow keys or WASD to move, Space to fire, X or Shift for bomb,
  P or Esc to pause.
- Touch: drag the left zone to fly (virtual joystick), tap FIRE, tap BOMB.

If you change a binding, update the `#controlsHint` paragraph in the markup too.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split files.
  If the file is split, update every reference and document the new layout here.
- Match the existing style: 2-space indentation, single quotes in JS, `const`/`let`
  (no `var`), arrow functions for callbacks, and short descriptive function names.
- Prefer small, targeted edits to the existing functions over large rewrites.
- Balance changes belong in the data tables (`DIFFICULTIES`, `ENEMY_TYPES`,
  `BOSSES`, `THEMES`), not scattered through logic.
- Touch input uses `{ passive: false }` with `preventDefault()` on control buttons.
  Keep that pattern for any new on-screen button so the page does not scroll or
  zoom during play.
- Do not add external CDN scripts or fonts without a reason. The game is meant to
  work offline from a single file.

## Verifying changes

There are no automated tests. To verify a change:

1. Open `index.html` in a browser (or serve the directory locally).
2. Check the browser console for errors on load and during play.
3. Exercise the affected path: start a game, pause/resume, use a bomb, trigger the
   boss at stage end, lose all lives to reach the game-over card, and confirm the
   best score persists across reloads.
4. For layout or touch changes, check both a desktop viewport and a phone-sized
   viewport (touch controls only appear on touch-capable devices).

## Git workflow

- Develop on the branch the session was assigned. Do not push to `main` directly.
- Commit messages should describe the gameplay or code change in the imperative mood,
  with a body when the change is non-trivial.
- Do not create pull requests unless the user explicitly asks for one.
