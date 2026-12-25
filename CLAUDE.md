# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs in the browser. The entire game is one self-contained file, `index.html` (inline CSS, markup, and JavaScript; no external assets). `README.md` is a placeholder.

## Repository layout

- `index.html` — the whole game: `<style>` (lines 10–359), HTML markup (~lines 362–420), and one IIFE `<script>` (lines 422–1667).
- `README.md` — minimal placeholder.
- No `package.json`, bundler, test suite, linter, or CI config exists. There is nothing to install or build.

## Running and verifying

- Open `index.html` directly in a browser, or serve the folder with any static server (e.g. `python3 -m http.server`).
- There are no automated tests. Verify changes by playing the game in a browser: start a run, check the affected behaviour, and check the console for errors.
- For headless checks, Playwright is available in the cloud environment (see the environment notes); do not run `playwright install`.

## Code structure inside the script

The script is a single IIFE with no modules. Major sections, in order of appearance:

1. **Persistence keys** — `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` (`localStorage` keys prefixed `skyfighter.`).
2. **Accessibility helpers** — `announce()` feeds the `#srLive` live region; reduced-motion state controls screen shake/flash.
3. **Tuning tables** — `DIFFICULTIES` (spawn rate, enemy speed, shot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt / interceptor / tank), `BOSSES` (six bosses, cycled per stage).
4. **Audio** — Web Audio synthesis (`ensureAudio`, `beep`, `noiseBurst`, the `sfx` object). No audio files.
5. **Layout and input** — `resize()` scales a fixed `BASE_W × BASE_H` (480×720) canvas; keyboard handlers, a touch joystick, FIRE/BOMB buttons, and mouse steering.
6. **Game state** — `resetGame()`, `update(dt)` (the simulation step), `applyPowerUp()`, `useBomb()`, `fireWeapon()`, `loseLife()`, `endGame()`, `togglePause()`.
7. **Boss patterns** — `BOSS_PATTERNS` and the `fire*` helpers (radial, spread, columns, spiral, cross, homing, double ring), driven by `updateBoss()` / `killBoss()`.
8. **Rendering** — `draw()` and the `draw*` helpers (`drawPlane`, `drawBossShip`, `drawClouds`). Canvas 2D only.
9. **Main loop** — `loop(now)` at the end of the script, plus the `startBtn` handler.

When adding a new enemy, boss, theme, or difficulty, extend the existing tables rather than adding parallel logic.

## Controls (for manual testing)

- Desktop: mouse to steer and click to fire; Arrow keys/WASD to move; Space to fire; X or Shift for a bomb; P or Esc to pause.
- Touch: left-side joystick zone to move; FIRE and BOMB buttons on the right.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not add a build step or dependencies without asking.
- Match the existing style: 2-space indentation, single quotes in JS, `const`/`let`, and the named-constant tables above.
- The game uses `requestAnimationFrame` with a delta-time `dt`; gameplay values are tuned per frame at the base resolution, so keep new numbers consistent with `BASE_W`/`BASE_H`.
- Keep accessibility in mind: any new visual effect that shakes or flashes the screen should respect `reducedMotion`, and important state changes should call `announce()`.
- Preserve `touch-action`, `user-select`, and safe-area settings in the CSS; they are needed for mobile play.

## Git workflow

- Development branch for this repo: `claude/gifted-tesla-v2uc6f`. Commit and push there; do not push to `main` without explicit permission.
- Do not open a pull request unless the user explicitly asks for one.
