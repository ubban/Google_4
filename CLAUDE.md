# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single-page HTML5 canvas app.

Files:

- `index.html` — the entire game: inline CSS (`<style>`), markup, and one inline IIFE `<script>` that holds all game logic, rendering, audio, and input.
- `README.md` — placeholder title only.

There is no build step, package manager, bundler, linter, or test suite. Do not add one unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests. Verify gameplay changes by loading the page in a browser and playing through the affected path (menu → play → relevant mechanic → game over / pause).

## Code layout inside `index.html`

The script is wrapped in a single `(function () { ... })()` closure; nothing is exposed on `window`. Key sections, in rough order:

- **Persistence keys** — `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` (`localStorage`, all prefixed `skyfighter.`). Read/write them inside try/catch if you add new ones.
- **Tuning tables** — `DIFFICULTIES` (spawn rates, enemy speed/fire chance, lives, bombs, boss HP multiplier), `THEMES` (per-stage sky palettes, cycled by stage), `ENEMY_TYPES` (grunt / interceptor / tank), `BOSSES` (six bosses, one per stage cycle, with `hpMul`), `BOSS_PATTERNS` (bullet-pattern functions).
- **Audio** — Web Audio synthesis only (`beep`, `noiseBurst`, `EXPLODE_SFX`). No audio files. `ensureAudio()` must run from a user gesture.
- **Game state** — `player`, enemies, bullets, power-ups, explosions, and boss state are module-level variables reset by `resetGame()`.
- **Update / draw** — `update(dt)` advances simulation; `draw()` renders; `loop(now)` drives both with a delta-time clock. Keep simulation and rendering separate.
- **Input** — keyboard (`keys[e.code]`), mouse steering over the canvas, and touch joystick + fire/bomb buttons shown when a touch device is detected.
- **Layout** — `BASE_W = 480`, `BASE_H = 720` logical resolution; `resize()` scales the canvas to fit the viewport.

## Controls (for reference when testing)

- Move: arrow keys or `WASD`; mouse hover steers on desktop; touch joystick on mobile.
- Fire: `Space` (hold for continuous fire) or touch fire button.
- Smart bomb: `X` or `Shift`, or touch bomb button.
- Pause: `P` or `Esc`.
- Weapons toggle between Vulcan and Laser via a power-up.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Don't introduce external CDNs, frameworks, or build tooling.
- Match the existing style: 2-space indentation, `const`/`let`, semicolons, small named functions.
- Tuning values belong in the constant tables near the top of the script, not inlined in update logic.
- Any new user-facing text should go through the existing `announce()` / HUD helpers so screen readers and the HUD stay in sync.
- Respect the `reducedMotion` setting when adding screen shake, flashes, or particle-heavy effects.
- Preserve mobile behavior: `touch-action: none`, `user-select: none`, and safe-area insets on the HUD.

## Git

- Development branch: `claude/gifted-tesla-2l6wuv`. Commit and push there; don't push to `main` without explicit permission.
- Commit messages: imperative summary line, then a short body explaining the why when it isn't obvious.
