# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

A single-page browser game, **Sky Fighter** (a Raiden-style vertical shoot-'em-up). There is no build system, package manager, test suite, or server-side code.

- `index.html` — the entire game: inline `<style>` (~lines 10–359), markup and canvas (`#gameCanvas`), and one inline `<script>` IIFE (~lines 422–1667) containing all game logic, rendering, audio, and input.
- `README.md` — minimal placeholder.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`). No install step.

## Code layout inside `index.html`

The script is one closure (`(function () { 'use strict'; ... })()`). Sections, in order:

- **DOM refs** — `getElementById` lookups for HUD, overlay, touch controls.
- **Persistence keys** — `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` (localStorage).
- **Adaptive performance** — `trackPerf` drops render `quality` (0/1/2) when frame time is poor.
- **Tuning data** — `DIFFICULTIES` (spawn rate, enemy speed/fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`.
- **Audio** — WebAudio helpers `beep` and `noiseBurst`; audio is created lazily by `ensureAudio()` on first user gesture.
- **HUD/feedback** — hearts, bombs, combo pop, stage banner, screen shake, flash.
- **Layout** — `BASE_W = 480`, `BASE_H = 720`; `resize()` scales the canvas to the viewport.
- **Touch joystick** — `joystickStart/Move/End`, fire and bomb buttons.
- **Game state** — `resetGame()`, `update(dt)`, `applyPowerUp`, `fireWeapon`, `useBomb`, `loseLife`, `endGame`, `togglePause`.
- **Rendering** — `draw()`, `drawPlane`, `drawBossShip`, `drawClouds`.
- **Loop** — `loop(now)` uses `requestAnimationFrame`, clamps `dt` to 0.05s, and only updates/draws when running and not paused.

## Controls

- Move: arrow keys or WASD; touch joystick on touch devices.
- Fire: Space (held) or the on-screen fire button.
- Bomb: X or Shift; on-screen bomb button.
- Pause: P or Escape.

## Conventions

- Keep the game in the single `index.html` file unless the user asks for a split. Don't introduce a bundler, framework, or npm dependencies without being asked.
- Stay in the existing style: `const`/`let`, arrow functions in callbacks, two-space indentation, and tuning values as named data objects near the top of the script rather than magic numbers in logic.
- Gameplay balance lives in the data tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`). Prefer editing those over changing logic.
- Preserve accessibility hooks: the `srLive` live region (`announce()`), the `prefers-reduced-motion` handling (`reducedMotion` / `body.reduced-motion`), and the mute toggle.
- Preserve touch support: changes to input should keep both keyboard and touch paths working.
- Any new persisted setting should use the `skyfighter.` localStorage prefix and be read with a fallback default, as the existing ones are.

## Verifying changes

There are no automated tests or linters configured. To verify a change:

1. Open `index.html` in a browser (or serve it statically) and check the console for errors.
2. Start a game, exercise the changed behavior, and confirm pause, game-over, and restart still work.
3. For input or layout changes, check both keyboard and a touch-sized viewport.

## Git

- Development branch for this work: `claude/gifted-tesla-077ecc`. Push there with `git push -u origin <branch>`.
- Do not open a pull request unless explicitly asked.
