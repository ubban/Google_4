# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a single-page HTML5 canvas game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up.

- `index.html` is the entire game: markup (`<body>` HUD and overlays), CSS (`<style>`, ~lines 10–421), and JavaScript (`<script>`, starting ~line 422). There is no bundler, package manager, build step, or external asset.
- `README.md` is a placeholder and carries no project documentation.

## Running and testing

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There is no test suite, linter, or build. Verification has been done by headless Playwright runs (see the git history). When you change gameplay, verify the same way: start a run, exercise the changed path, and check the console for errors.
- The pre-installed Chromium/Playwright in the sandbox can be used with `chromium.launch()`; do not run `playwright install`.

## Code layout (inside the `<script>` IIFE)

The script is wrapped in a single `(function () { 'use strict'; ... })()`. Keep new code inside it; nothing is exported to `window`.

Key sections, roughly in file order:

- **DOM references**: `const` lookups by id at the top of the IIFE. If you add a HUD element, add its id in both the markup and this block.
- **Storage keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Changing a key silently resets that player's saved setting, so only rename deliberately.
- **Adaptive performance** (`quality` 0/1/2, `trackPerf`): a rolling 45-frame average steps quality down when frames are slow and back up when they recover. Particle counts and shadow-blur glow depend on this tier.
- **Tuning tables**:
  - `DIFFICULTIES` (spawn rate, enemy speed, enemy fire chance, lives, bombs, boss HP multiplier) for `easy`, `normal`, `hard`.
  - `KILLS_PER_STAGE` (18) controls stage progression.
  - `THEMES` (six background palettes, cycled per stage).
  - `ENEMY_TYPES` (`grunt`, `interceptor` which weaves, `tank` with 4 HP) with a `minStage` gate.
  - `BOSSES` (six designs, cycled per stage, each with `hpMul`).
- **Audio**: a synthesized engine (`ensureAudio`, `beep`, `noiseBurst`) routed through a compressor. Audio is created lazily on the first user gesture (`ensureAudio()` is called from input handlers); do not create an `AudioContext` at load time.
- **Input**: keyboard (arrows/WASD move, Space fire, X or Shift bomb, P or Esc pause), mouse (hover to steer with a 1.7x speed cap, hold to fire), and a touch joystick plus FIRE/BOMB buttons. Keyboard and joystick take priority over mouse steering.
- **Game state and loop**: `resetGame()`, `update(dt)` (the per-frame simulation), and the draw functions (`drawPlane`, `drawBossShip`, and others). Weapons are in `fireWeapon()` (Vulcan/Laser, 3 power levels); bombs in `useBomb()`; power-ups in `applyPowerUp()`; boss attack patterns are `fireRadial`, `fireAimedSpread`, and related helpers.
- **Accessibility**: `reducedMotion` (defaults to `prefers-reduced-motion`) dampens screen shake and disables flash and pulse animations. `announce()` writes to the `aria-live` region for life loss, boss defeats, and game over. Preserve both when adding effects that flash or shake.

## Conventions

- **Single file**: add new CSS, markup, and JS to `index.html` unless the user asks for a split. Do not introduce a build step or dependencies without asking.
- **Vanilla JS, no libraries**. Match the existing style: 2-space indent, single quotes, `const`/`let`, arrow functions for callbacks.
- **Frame-rate independence**: `update(dt)` takes a delta time; express movement and timers in terms of `dt`.
- **Respect the reduced-motion and quality tiers** for any new particles, shake, or glow.
- **Keep gameplay constants in the tuning tables** rather than hard-coding them in functions, so difficulty and stage scaling stay in one place.

## Git

- Develop on the branch assigned for the session (`claude/gifted-tesla-5s09mp` at the time of writing). Do not push to other branches without permission.
- Do not open a pull request unless explicitly asked.
- Commit messages in this repo are descriptive and use the bullet-and-paragraph style seen in `c4dc8f6`: a summary line, then a short explanation of what changed and how it was verified.
