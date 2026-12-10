# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single-page HTML5 canvas app.

Files:

- `index.html` (~1,670 lines): the whole game. Inline `<style>`, markup, and one inline `<script>` IIFE. There are no external dependencies, assets, or build steps.
- `README.md`: a one-line title. It has no setup or usage instructions.

## Running and testing

- No build, package manager, or test suite exists. Do not add one unless asked.
- To run, open `index.html` in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- Verify changes by loading the game in a browser and playing through the affected path. There are no automated tests to rely on.

## Architecture of `index.html`

Everything runs inside one `(function () { 'use strict'; ... })()` IIFE. Keep new code inside it. Do not add globals.

- **DOM refs**: all elements are looked up once at the top of the script by `id` (for example `gameCanvas`, `overlay`, `startBtn`, `touchControls`).
- **Persistence**: `localStorage` keys are prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Every read and write is a direct call. Keep this in mind if you change them: a missing key must still produce a sane default.
- **Difficulty**: `DIFFICULTIES` (easy / normal / hard) sets spawn rates, enemy speed, shot chance, starting lives and bombs, and a boss HP multiplier. Read `DIFFICULTIES[difficulty]` rather than hard-coding values.
- **Game content tables**: `ENEMY_TYPES`, `BOSSES`, `THEMES`, and `BOSS_PATTERNS` (the bullet patterns such as radial, aimed spread, spiral, cross, and homing) define the game's content. Prefer adding to these tables over adding special cases in the update loop.
- **Main loop**: `loop(now)` calls `update(dt)` and then `draw()`. `update` handles movement, spawning, collisions, power-ups, and stage progression. `draw` renders everything to the 2D context. Keep logic out of `draw` and rendering out of `update`.
- **Coordinates**: the logical play field is `BASE_W` x `BASE_H` (480 x 720). `resize()` scales the canvas to fit the viewport.
- **Input**:
  - Keyboard: arrow keys and WASD to move (tracked in the `keys` map by `e.code`), Space to fire, `X` or Shift to drop a bomb, `P` or Escape to pause.
  - Touch: a virtual joystick (`moveZone`) plus fire and bomb buttons.
  - Pointer events are routed through `canvasPointFromEvent`.
- **Audio**: synthesized with the Web Audio API through `beep` and `noiseBurst`. `ensureAudio()` must run from a user gesture before any sound plays. Respect the mute flag.
- **Accessibility**: `announce()` writes to the `srLive` live region. Reduced-motion (`reducedMotion`) turns off screen shake and similar effects. Keep both working when adding visual or audio feedback.
- **Game flow**: `resetGame`, `loseLife`, `killBoss`, `endGame`, and `togglePause` control state transitions. Use these rather than setting state directly.

## Conventions

- Plain ES2017+ JavaScript and CSS in one file. No frameworks, transpilers, or modules.
- Match the existing style: two-space indent, `const` by default, arrow functions for callbacks, and short helper functions with the names above.
- Keep the single-file structure unless the user asks for a split. Do not add dependencies or CDN links.
- Keep the page mobile-friendly. It uses `viewport-fit=cover`, touch controls, and a `theme-color` meta tag. Check layout changes at phone width.

## Git

- Develop on the branch the session specifies. Do not push to other branches without permission.
- Do not open pull requests unless asked.
- Commit messages describe the change in the imperative mood, with a short summary line and bullet-point detail in the body when the change is large.
