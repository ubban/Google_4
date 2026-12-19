# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small repo containing **Sky Fighter**, a Raiden-style vertical shoot-'em-up
written as a single-page HTML5 canvas game.

- `index.html` — the entire game: markup, CSS (`<style>`), and game logic (`<script>`) in one file (~58 KB).
- `README.md` — minimal project title only.

There is no package manager, build step, bundler, test suite, or linter. Do not add
tooling unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server
(e.g. `python3 -m http.server`). No install is required.

## Architecture of `index.html`

The game script is one IIFE (`(function () { 'use strict'; ... })();`) with no globals.
Key sections, in file order:

1. **DOM references** — cached `getElementById` lookups at the top of the script.
2. **Persistence keys** — `localStorage` keys prefixed `skyfighter.`:
   `bestScore`, `muted`, `difficulty`, `reducedMotion`. All reads/writes go through
   `localStorage` directly; keep new keys under the same prefix.
3. **Adaptive performance** — `trackPerf()` samples frame times and steps a `quality`
   level (0 full / 1 medium / 2 low) to reduce effects on slow devices.
4. **Config tables**
   - `DIFFICULTIES` — `easy` / `normal` / `hard` (spawn rate, enemy speed, shoot chance,
     starting lives and bombs, boss HP multiplier).
   - `THEMES` — per-stage sky gradients, cloud/sun colors, and names (cycled by stage).
   - `ENEMY_TYPES` — `grunt`, `interceptor` (weaving), `tank` (multi-hit, unlocks at stage 2).
   - `BOSSES` — six boss designs (VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN),
     each with colors and an HP multiplier.
   - `KILLS_PER_STAGE` — kills needed to advance a stage (currently 18).
5. **Audio** — `ensureAudio()` lazily creates the `AudioContext` on first user gesture.
   `beep()` and `noiseBurst()` synthesize all SFX; there are no audio asset files.
6. **Input** — keyboard (`keys[e.code]`), mouse/pointer on the canvas, and touch
   (virtual joystick in `moveZone`, `fireBtn`, `bombBtn`). Keyboard/joystick input takes
   priority over pointer input.
7. **Game state** — `resetGame()` initializes state; `update(dt)` advances simulation;
   `draw()` renders; `loop(now)` drives both via `requestAnimationFrame`, with `dt`
   clamped to 50 ms.
8. **Weapons and bombs** — `fireWeapon()` (Vulcan/Laser, 3 power levels), `useBomb()`
   (clears the screen and damages bosses), `applyPowerUp()` (weapon level, bomb, extra life).
9. **Bosses** — `spawnBoss()`, `updateBoss()`, `killBoss()`, and `BOSS_PATTERNS`, a set of
   bullet-pattern generators (radial, aimed spread, columns, spiral, cross, homing, double ring).
10. **Scoring** — `addScore()` applies a kill-chain multiplier; `breakChain()` resets it.
11. **Lifecycle** — `loseLife()`, `endGame()`, `togglePause()`.

### Controls (for reference when changing input)

- Keyboard: arrows/WASD move, Space fire, X or Shift bomb, P or Esc pause.
- Mouse: move to steer, click to fire.
- Touch: drag left zone to fly, tap FIRE, tap BOMB.

## Conventions

- Keep the game self-contained in `index.html`. Do not introduce external scripts,
  stylesheets, or fonts unless the user asks; the game is intended to work offline.
- Keep the game's visual and audio work procedural (canvas drawing, synthesized sound).
- Preserve accessibility hooks: the `srLive` live region (`announce()`), the
  `prefers-reduced-motion` handling, and `aria`/`title` attributes on controls.
- Preserve mobile behavior: `touch-action: none`, safe-area insets, and the
  viewport meta that disables zoom.
- Gameplay numbers live in the config tables at the top of the script; prefer tuning
  there over hard-coding values in logic.
- Keep the code style consistent with the surrounding code: 2-space indent, single quotes
  in JS, `const`/`let`, arrow functions for callbacks.

## Verifying changes

There is no automated test suite. After editing `index.html`:

1. Check the script parses (for example, extract the `<script>` block and run `node --check`).
2. Open the game in a browser and confirm: start, movement, firing, bombs, pause,
   a stage transition, a boss fight, game over, and the best-score persistence across reloads.
3. Check the layout at phone width as well as desktop width.

## Git

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-q2mg35`).
- Do not open pull requests unless explicitly asked.
- Do not push to other branches without permission.
