# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Sky Fighter is a Raiden-style vertical shoot-'em-up, delivered as a single self-contained HTML5 canvas page.

- `index.html` — the entire game: inline `<style>`, markup, and one `<script>` IIFE. There is no build step, bundler, package manager, or test suite.
- `README.md` — minimal project title.

To run the game, open `index.html` in a browser (or serve the directory with any static server).

## Architecture notes

- **Single IIFE.** All game state and logic live inside `(function () { 'use strict'; ... })()` in `index.html`. Nothing is exported or attached to `window`, so keep new code inside that scope.
- **Canvas rendering.** Drawing is done with the 2D context (`drawPlane`, `drawBossShip`, etc.). The main loop calls `update(dt)` then draws each frame.
- **Persistence.** `localStorage` keys are namespaced with the `skyfighter.` prefix:
  - `skyfighter.bestScore`
  - `skyfighter.muted`
  - `skyfighter.difficulty`
  - `skyfighter.reducedMotion`
- **Difficulty.** Defined in the `DIFFICULTIES` table (easy / normal / hard). Spawn and damage logic read from the active entry.
- **Stages and bosses.** Each stage spawns `KILLS_PER_STAGE` enemies before its boss. Boss attack patterns are separate `fire*` helpers (radial, aimed spread, columns, spiral, cross, homing, double ring).
- **Audio.** Synthesized with the Web Audio API (`beep`, `noiseBurst`); audio context is created lazily via `ensureAudio()` after a user gesture.
- **Input.** Keyboard (arrows/WASD to move, Space to fire, X or Shift to bomb, P or Escape to pause), mouse (move and hold to fire on canvas), and touch (joystick zone plus FIRE/BOMB buttons).
- **Accessibility.** Live announcements go through the `#srLive` region via `announce()`. A reduced-motion toggle disables screen shake, flashes, and the low-health pulse.

## Conventions

- Keep the project as a single HTML file unless the user asks for a restructure.
- Use `const`/`let`, match the existing 2-space indentation and single-quoted strings in the script.
- Name DOM lookups with `getElementById` at the top of the IIFE, following the existing pattern.
- Prefix any new persistent keys with `skyfighter.`.
- Respect the `reducedMotion` flag for any new screen effects.
- Preserve mobile behavior: `touch-action: none`, passive-false listeners for touch controls that call `preventDefault`.

## Making changes

- Read the relevant section of `index.html` before editing; the file is large and changes often touch several places (HTML, CSS, and JS).
- Verify changes by loading the page in a browser and playing through at least one stage and the boss, since there are no automated tests.
- Do not add dependencies or a build system without an explicit request.
- Commit with a clear message describing the gameplay or UI change.
