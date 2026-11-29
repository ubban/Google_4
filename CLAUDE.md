# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only app is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser as a single HTML5 canvas page.

Files:

- `index.html` — the entire game: markup, CSS (in a `<style>` block), and JavaScript (in one IIFE `<script>` block). About 1,670 lines.
- `README.md` — placeholder; currently only the title.

There is no build step, no package manager, no bundler, no test suite, and no dependencies. Do not add any of these without being asked.

## Running and testing

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by loading the page and playing through the affected behavior (keyboard, touch, pause, stage transitions, boss fight, game over).
- Check layout at phone width as well as desktop. The game is designed to work with touch controls.

## Code structure (`index.html`)

- **Markup**: `#container` wraps `<canvas id="gameCanvas">`, plus overlay, HUD (`#hud`, hearts, bombs, score, multiplier, weapon label, stage banner, boss bar), and touch controls (`#touchControls` with joystick, fire, and bomb buttons).
- **Config tables** near the top of the script:
  - `DIFFICULTIES` — `easy`, `normal`, `hard`, with spawn timing, enemy speed, shot chance, starting lives and bombs, and boss HP multiplier.
  - `KILLS_PER_STAGE` — kills needed to advance a stage.
  - `THEMES` — sky gradient, cloud and sun colors, and display name per stage (cycled).
  - `ENEMY_TYPES` and `BOSSES` — enemy and boss definitions.
  - `BOSS_PATTERNS` — boss bullet-pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring).
- **Persistence**: `localStorage` keys are namespaced `skyfighter.*` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Every access should tolerate storage being unavailable.
- **Audio**: Web Audio synthesized sound effects (`beep`, `noiseBurst`, `sfx`). Audio is created lazily by `ensureAudio()` after a user gesture. Respect the mute setting.
- **Game loop**: `loop(now)` calls `update(dt)` then `draw()` each frame, with `dt` clamped to 0.05s. `update` handles movement, firing, enemies, bullets, collisions, power-ups, and bosses. `draw` renders everything to the canvas.
- **Input**:
  - Keyboard: arrows or WASD to move, Space or hold-to-fire, X / Shift for a bomb, P or Escape to pause.
  - Mouse: moves the ship when the pointer is over the canvas; mousedown fires.
  - Touch: a virtual joystick in `#moveZone`, plus fire and bomb buttons.
- **Resizing**: `resize()` scales the canvas from a `BASE_W × BASE_H` (480 × 720) logical size to fit the viewport.
- **Accessibility**: `announce()` writes to the `#srLive` live region. A reduced-motion toggle controls screen shake and similar effects.

## Conventions

- Keep the game as a single self-contained `index.html` unless the user asks for a split. Preserve the single IIFE and `'use strict'`.
- Use `const`/`let`, arrow functions, and the existing naming style (camelCase functions, UPPER_SNAKE for config constants and storage keys).
- Keep config values in the tables at the top of the script rather than hard-coding them in logic.
- Don't add external libraries, CDN links, or network requests. The game must work offline as a single file.
- Keep HUD and overlay changes consistent with the existing pill-style HUD and glassmorphic overlay.
- Keep the mobile-friendly behavior intact: `touch-action: none`, the safe-area insets, and the touch control layout.

## Git workflow

- Develop on the branch the session specifies. Do not push to other branches without explicit permission.
- Do not create a pull request unless the user asks for one.
- Commit messages should describe the gameplay or code change concisely in the imperative mood.
