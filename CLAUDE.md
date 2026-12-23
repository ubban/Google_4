# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a single-file, dependency-free HTML5 canvas
vertical shoot-'em-up (Raiden-style). The whole game lives in `index.html`:
markup, CSS in one `<style>` block, and JavaScript in one IIFE `<script>`.
`README.md` is a placeholder and has no setup instructions.

Files:

- `index.html` (~1,670 lines) – the entire game.
- `README.md` – minimal placeholder.

There is no `package.json`, build step, bundler, test suite, or linter.

## Running and testing

- Run by opening `index.html` directly in a browser, or serve the folder with
  any static server (e.g. `python3 -m http.server`) and open it.
- There are no automated tests. Verify changes by playing the game in a
  browser: start a game on each difficulty, check weapons/bombs/bosses, pause,
  mute, reduced-motion toggle, and the touch controls (use a touch-emulated
  viewport for mobile layout).
- Do not introduce a build system or external dependencies unless asked. The
  project's value is that it is one self-contained file.

## Code layout inside `index.html`

- **HTML**: `#container` holds the canvas, HUD (`#hud`), boss bar
  (`#bossBarWrap`), combo/stage popups, top buttons (`#topBar`: mute, reduced
  motion, pause), touch controls (`#touchControls`), and the start/pause
  overlay (`#overlay`, with difficulty buttons `.diffBtn`).
- **CSS**: a single `<style>` block; HUD is pill-style, overlay is a
  glassmorphic card. Keep class/ID names in sync with the JS `getElementById`
  lookups at the top of the script.
- **JS constants**: `STORAGE_*` keys (`skyfighter.*`), `DIFFICULTIES`,
  `KILLS_PER_STAGE`, `THEMES` (stage backgrounds), `ENEMY_TYPES`, `BOSSES`,
  `BOSS_PATTERNS`, `BASE_W`/`BASE_H` (480×720 logical canvas, scaled by
  `resize()`).
- **Game state**: module-level `let` variables inside the IIFE (score, lives,
  bombs, weapon/power level, stage, boss state, `paused`, `gameOver`, etc.).
  `resetGame()` initializes a run.
- **Systems**:
  - Input: keyboard (`keys` map, `keydown`/`keyup`), mouse/pointer (steer and
    fire via `canvasPointFromEvent`), touch joystick + FIRE/BOMB buttons.
  - Audio: WebAudio synth (`ensureAudio`, `beep`, `noiseBurst`, `sfx.*`). Audio
    is created lazily on the first user gesture; respect the `muted` flag.
  - Update/draw: `update(dt)` for simulation, `draw()` for rendering, driven by
    `loop(now)` via `requestAnimationFrame`. `dt` is clamped to 50 ms.
  - Adaptive quality: `trackPerf` adjusts a `quality` level from frame timing.
  - Weapons and power-ups: `fireWeapon`, `applyPowerUp`, `maybeSpawnPowerUp`.
  - Bosses: `spawnBoss`, `updateBoss`, `BOSS_PATTERNS` (radial, spread,
    columns, spiral, cross, homing, double ring), `killBoss`.
  - Scoring: `addScore`, kill-chain multiplier (`breakChain`).
  - Persistence: best score, mute, difficulty, and reduced-motion are saved to
    `localStorage` under the `skyfighter.*` keys.
  - Accessibility: `announce()` writes to the `#srLive` ARIA live region;
    reduced-motion disables screen shake, flashes, and pulses.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. If files
  are split later, update this section.
- Vanilla JS only (ES2015+: arrow functions, `const`/`let`, `class`-free
  function style as in the existing code). No frameworks, no bundler.
- Keep the game loop frame-rate independent: scale movement by `dt`.
- Preserve the logical 480×720 coordinate space; do not hardcode device pixels.
- Use the existing `STORAGE_*` constants for any new persisted setting, and use
  a `skyfighter.` prefix for new keys.
- When adding tunable values (speeds, HP, spawn rates), put them in the
  existing constant tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`) rather than
  inline magic numbers.
- Keep user-facing control hints in sync: the `#controlsHint` paragraph in the
  HTML and the on-screen touch buttons must match the real key/touch bindings.
- Match the existing style: 2-space indent, single quotes in JS, semicolons.

## Git

- Development branch for this work: `claude/gifted-tesla-o567wz`. Commit and push
  there; do not push to other branches without permission.
- Commit messages: short imperative summary line, followed by a body if the
  change is non-trivial.
- Do not open a pull request unless explicitly asked.
