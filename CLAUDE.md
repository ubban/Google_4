# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only real content is **Sky Fighter**, a
Raiden-style vertical shoot-'em-up that runs in a single `<canvas>` in the browser.

Files:

- `index.html`: the entire game. CSS is in one `<style>` block (~lines 10–359), markup in
  the body (~lines 361–421), and all JavaScript in one IIFE inside a `<script>` block
  (~lines 422–1667).
- `README.md`: a one-line title. It is the only other tracked file.

There is no build step, no package manager, no bundler, no test suite, and no server
code. Do not add one unless the user asks.

## Running and checking changes

- Open `index.html` directly in a browser, or serve the directory with any static server
  (for example `python3 -m http.server`).
- No automated tests exist. Verify gameplay changes by playing in a browser, and check
  both desktop (keyboard and mouse) and touch layouts. The touch controls (joystick,
  fire, bomb) appear on small screens.
- Before committing, confirm there are no JavaScript errors in the browser console on
  load, on starting a run, and on game over.

## Code structure (inside the script IIFE)

- **Setup**: DOM lookups are grouped at the top of the IIFE. Storage keys use the
  `skyfighter.*` prefix (`bestScore`, `muted`, `difficulty`, `reducedMotion`).
- **Tuning tables**, all plain object or array literals near the top of the script:
  - `DIFFICULTIES`: spawn rate, enemy speed and fire chance, lives, bombs, and boss HP
    multiplier for `easy`, `normal`, and `hard`.
  - `KILLS_PER_STAGE`: kills needed to advance a stage.
  - `THEMES`: sky gradients, cloud and sun tints, and display names per stage.
  - `ENEMY_TYPES`: `grunt`, `interceptor`, and `tank` (size, HP, speed, score, and the
    stage they first appear in).
  - `BOSSES`: one entry per stage with name, colors, and HP multiplier.
  - `BOSS_PATTERNS`: bullet-pattern functions that bosses cycle through.
  Prefer changing these tables over hard-coding numbers in the update or draw logic.
- **Audio**: synthesized with the Web Audio API (`beep`, `noiseBurst`, `ensureAudio`).
  No audio files are loaded. Audio starts only after a user gesture, so call
  `ensureAudio()` from input handlers.
- **Game loop**: one `requestAnimationFrame` loop calls `trackPerf`, then `update(dt)`,
  then `draw()`. `dt` is clamped to 0.05 s. Keep per-frame logic inside this loop; do
  not add separate timers for gameplay.
- **Adaptive quality**: `trackPerf` lowers the `quality` level (0 full, 1 medium, 2 low)
  when frame time is high and raises it when frame time is low. Effects that cost
  performance should check `quality` and `reducedMotion`.
- **Accessibility**: `announce()` writes to the `srLive` live region. Use it for important
  state changes such as stage changes and game over. Reduced motion is read from the
  `prefers-reduced-motion` media query and can be overridden in the UI. Respect it when
  you add screen shake, flashes, or animation.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. There is no module
  system, so do not introduce `import`/`export` or a second script file without asking.
- Use plain ES2017-era JavaScript that runs in current evergreen browsers: `const`/`let`,
  arrow functions, and template literals. Do not add a transpiler or runtime dependency.
- Keep the IIFE and `'use strict'` intact. Do not expose new globals on `window`.
- Match the existing style: two-space indentation, single quotes in JavaScript, and
  section comments written as `// ---------- Name ----------`.
- Keep the layout responsive. The canvas scales to the viewport, and HUD text uses
  `clamp()` sizes. Check phone width and do not add horizontal page scroll.
- Keep persisted state in `localStorage` under the `skyfighter.*` keys. Wrap new storage
  reads and writes in `try`/`catch` if they might run in private browsing or with blocked
  storage. The current code does not do this, so match whichever pattern fits the change.
- The page sets `user-select: none` and `touch-action: none`. Keep these unless a change
  specifically needs text selection or native touch gestures.

## Git workflow

- Develop on the branch the session specifies. Do not push to other branches without
  explicit permission.
- Do not open a pull request unless the user asks for one.
- Keep commits focused. Describe gameplay changes in the message, for example
  "Add tank enemy to stage 3" or "Tune hard-mode boss HP."
