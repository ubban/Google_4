# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only real content is **Sky Fighter**, a
Raiden-style vertical shoot-'em-up written as a single self-contained HTML5 canvas page.

| File        | Purpose                                                        |
|-------------|----------------------------------------------------------------|
| `index.html` | The entire game: markup, inline CSS (`<style>`), and inline JS (`<script>`, one IIFE). ~1,700 lines. |
| `README.md`  | Placeholder (title only).                                     |

There is no build step, no package manager, no bundler, no tests, and no external
dependencies. Nothing is fetched over the network.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server
(e.g. `python3 -m http.server`). No install is required.

## Architecture of `index.html`

Everything lives in one IIFE inside the final `<script>` block. Major sections, in the
order they appear:

- **DOM refs and constants** – element lookups, `STORAGE_*` keys, `DIFFICULTIES`,
  `KILLS_PER_STAGE` (18), `THEMES` (six stage palettes), `ENEMY_TYPES`, `BOSSES`.
- **Adaptive performance** – `trackPerf` samples frame time and steps a `quality` level
  (0 full / 1 medium / 2 low) to keep frame rate up on slow devices.
- **Persistence** – best score, mute, difficulty, and reduced-motion preference are
  stored in `localStorage` under the `skyfighter.*` keys. Every access should stay
  tolerant of storage being unavailable or throwing.
- **Audio** – a lazily created `AudioContext` (`ensureAudio`) with `beep` and
  `noiseBurst` synth helpers. Audio starts only after a user gesture.
- **Layout and input** – `resize()` scales a fixed `BASE_W × BASE_H` (480 × 720) logical
  canvas to fit the viewport. Keyboard, pointer, and touch (virtual joystick, fire and
  bomb buttons) input all feed the same `keys`/`firing`/`joyVec` state.
- **Game state** – `resetGame`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`,
  `applyPowerUp`, `useBomb`, `fireWeapon`, and the main `update(dt)` step.
- **Bosses** – `BOSS_PATTERNS` is a list of bullet-pattern functions
  (radial, aimed spread, columns, spiral, cross, homing, double ring); `updateBoss` and
  `killBoss` drive the fight and the boss health bar.
- **Rendering** – `drawPlane`, `drawBossShip`, `drawClouds`, and `draw()`, which paints
  the parallax sky, entities, and HUD effects on the canvas. The HUD (score, lives as
  hearts, bombs, weapon level, stage banner) is DOM, not canvas.
- **Loop** – `loop(now)` clamps `dt` to 50 ms, then runs `update` and `draw` only when
  running and not paused, via `requestAnimationFrame`.

### Controls

- Move: arrow keys or WASD; on touch devices, the on-screen joystick.
- Fire: Space (held) or the fire button.
- Smart bomb: X or Shift (or the bomb button).
- Pause: P or Escape.

### Game rules worth knowing before changing balance

- Difficulty presets (`easy` / `normal` / `hard`) set spawn rate, enemy shot chance,
  starting lives and bombs, and boss HP multiplier.
- Enemy types unlock by stage (`minStage`): grunt and interceptor from stage 1, tank
  from stage 2.
- Each boss fight occurs after a stage's kill quota; bosses cycle through `BOSSES` and
  carry an `hpMul` on top of the difficulty multiplier.
- Score is multiplied by a kill-chain combo (`addScore`, `breakChain`).

## Conventions

- **Keep it a single file.** The game is intentionally self-contained so it can be
  opened or hosted without a build. Do not split out modules, add a bundler, or add
  external CDN dependencies unless the user asks for it.
- **Stay in the existing style.** Plain ES2015+ JavaScript, `const`/`let`, no frameworks,
  2-space indentation, single quotes in JS, and the IIFE wrapper with `'use strict'`.
- **Canvas coordinates** are in the fixed 480 × 720 logical space; do not hard-code
  device pixels. Scale through `resize()` instead.
- **Frame-rate independence.** Movement and timers multiply by `dt` (seconds). Keep new
  per-frame logic dt-based.
- **Respect reduced motion.** Effects such as screen shake and flashes should check the
  `reducedMotion` flag, as the existing ones do.
- **Accessibility.** Announcements for screen readers go through `announce()` into the
  `#srLive` region. Keep new state changes announced where they matter.

## Verifying changes

There is no automated test suite or linter. To check a change:

1. Open `index.html` in a browser (or serve it) and confirm the page loads without
   console errors.
2. Play through at least one stage, including a boss fight, on the affected difficulty.
3. Check the touch layout at phone width if the change touches layout, HUD, or controls.
4. For changes to balance or spawning, reason about the numbers in `DIFFICULTIES`,
   `ENEMY_TYPES`, and `BOSSES` directly; they are the single source of tuning values.

Be explicit in the summary about what was verified in a browser and what was only
checked by reading the code.

## Git

- Development branch for this work: `claude/gifted-tesla-jqadsb`.
- Commit messages are short imperative summaries describing the player-facing or
  code-level change (see `git log` for examples).
- Do not open pull requests unless the user explicitly asks for one.
