# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only app is **Sky Fighter**, a
Raiden-style vertical shoot-'em-up built as a single self-contained HTML5
canvas page.

- `index.html` (~1,670 lines): the whole game. CSS is in one `<style>` block
  (starts around line 10), markup follows, and all game logic is in one IIFE
  `<script>` block (starts around line 422).
- `README.md`: a one-line title only.

There is no build step, no package manager, no bundler, no test suite, and no
linter configured. Do not add one unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any
  static server (for example `python3 -m http.server`).
- There are no automated tests. Verify changes by playing the game in a
  browser, ideally at both desktop and phone-sized viewports, since touch
  controls are shown on touch devices.
- Run a quick syntax check on the inline script after JS edits, for example by
  extracting the `<script>` block and running `node --check` on it.

## Code architecture (inside `index.html`)

The script is a single `(function () { 'use strict'; ... })();` IIFE. Keep new
code inside it so nothing leaks to `window`.

Key areas, roughly in file order:

- **DOM references**: `const` lookups by id at the top of the IIFE. If you add
  a HUD or overlay element, add its id here too.
- **Persistence keys**: `STORAGE_*` constants (`skyfighter.bestScore`,
  `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`)
  stored in `localStorage`. Keep the `skyfighter.` prefix for new keys.
- **Tuning data**: `DIFFICULTIES` (spawn rates, enemy speed, lives, bombs,
  boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (sky palettes per stage),
  `ENEMY_TYPES`, and `BOSSES`. Balance changes usually belong here, not in
  the update logic.
- **Audio**: `ensureAudio()` lazily creates the `AudioContext`. It must run
  from a user gesture. Sound effects are synthesized with `beep()` and
  `noiseBurst()`. There are no audio asset files.
- **Input**:
  - Keyboard: arrows or WASD to move, Space to fire, X or Shift to use a
    bomb, P or Escape to pause.
  - Touch: a virtual joystick (`moveZone`), a fire button, and a bomb button,
    shown when `isTouchDevice` is true.
  - Pointer and touch events are handled on the canvas and the touch controls.
- **Game state and update**: `resetGame()`, `update(dt)`, `spawnEnemy()`,
  `spawnBoss()`, `fireWeapon()`, `useBomb()`, `applyPowerUp()`, and the
  per-boss attack patterns in `BOSS_PATTERNS`.
- **Rendering**: `draw()` with helpers such as `drawPlane()`,
  `drawBossShip()`, and `drawClouds()`. Rendering is plain 2D canvas with no
  sprite assets.
- **Loop**: `loop(now)` runs on `requestAnimationFrame`. `dt` is clamped to
  0.05 s so a stalled tab does not produce a large jump. Update and draw are
  skipped while the game is paused or not running.
- **Layout scaling**: the canvas uses a fixed logical size `BASE_W` x `BASE_H`
  (480 x 720) and `resize()` scales it to fit the viewport.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. No new
  dependencies, CDNs, or frameworks.
- Match the existing style: 2-space indentation, single quotes, `const` and
  `let` (no `var`), arrow functions for callbacks, and short helper functions
  named in camelCase.
- Accessibility features are part of the game. When you add a visual effect
  such as shake, flash, or pulse, make sure it is covered by the reduced-motion
  toggle (`body.reduced-motion` rules in the CSS). Announce important state
  changes through the `announce()` helper, which writes to the `srLive` region.
- Performance matters because this is a per-frame game loop. Avoid allocating
  inside hot paths where practical, and keep the `trackPerf()` hooks working.
- Keep the mobile layout working. Test any new HUD or control at phone width and
  keep touch targets large.

## Git

- Development branch for this repository: `claude/gifted-tesla-cqzly6`.
- Commit messages should be short and imperative, with a body explaining the
  why when it is not obvious.
- Do not force-push or rewrite history on shared branches.
