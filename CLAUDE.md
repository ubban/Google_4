# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up built as a
single-page HTML5 canvas game.

- `index.html` — the entire game: inline CSS (`<style>`), markup, and one
  IIFE-wrapped `<script>` containing all logic, rendering, audio and input.
- `README.md` — minimal placeholder.

There is no build step, no bundler, no package manager, and no test suite. Open
`index.html` in a browser to run it.

## Working in this repo

- Keep the game as a single self-contained `index.html` unless the user asks for
  a restructure. Do not add dependencies or a build toolchain without being asked.
- Game code lives inside the IIFE in the last `<script>` block. Keep new
  top-level state and helpers inside that IIFE; do not leak globals.
- Verify changes by actually running the game (e.g. via the `run` skill or a
  headless Playwright/Chromium run from the pre-installed browser) rather than
  only reading the code. There are no automated tests to rely on.
- Keep commits focused. Develop on the designated feature branch; do not push to
  other branches without explicit permission.

## Code map (`index.html`)

Roughly in file order:

| Area | Notes |
| --- | --- |
| `DIFFICULTIES` | `easy` / `normal` / `hard` tuning: spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier. |
| `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES` | Stage progression and content tables. Enemies: `grunt`, `interceptor` (weaving), `tank` (4 HP, from stage 2). Six bosses with distinct names and colors. |
| Persistence | `localStorage` keys prefixed `skyfighter.` — `bestScore`, `muted`, `difficulty`, `reducedMotion`. Changing a key name breaks saved player data. |
| Audio | Lazily created via `ensureAudio()` (needs a user gesture). Procedural `beep()` / `noiseBurst()` — no audio files. Respects mute. |
| Input | Keyboard, touch joystick + fire/bomb buttons, and mouse/pointer on the canvas. `canvasPointFromEvent` maps client coords to the base 480×720 play field. |
| `resize()` | Scales the canvas to fit the window; game logic uses `BASE_W` × `BASE_H` = 480 × 720. |
| `update(dt)` | Per-frame simulation: player movement and firing, enemy/boss spawning, collisions, score, chain multiplier, power-ups. |
| Weapons / bombs | `fireWeapon()` (Vulcan/Laser, 3 power levels), `useBomb()` (limited, clears screen, damages bosses). |
| Bosses | `BOSS_PATTERNS` bullet patterns (radial, aimed spread, columns, spiral, cross, homing, double ring); `updateBoss()`, `killBoss()`. |
| `draw()` | All rendering: parallax clouds, planes, boss ships, HUD pills, hearts/bombs, overlays. Keep draw code free of game-state mutation. |
| `loop(now)` | `requestAnimationFrame` main loop. Clamps `dt` to 50 ms and calls `trackPerf` for performance tracking. |
| `announce()` | Screen-reader live-region announcements — keep these in sync when adding UI state changes. |

## Controls (for manual testing)

- Move: arrow keys or `WASD`, or the touch joystick.
- Fire: hold `Space`, or the fire button / mouse button.
- Bomb: `X` or either `Shift`, or the bomb button.
- Pause: `P` or `Escape`.

## Conventions

- Plain JavaScript (ES2015+), no frameworks, no transpilation.
- Use `const`/`let`, arrow functions for callbacks, and the existing naming style
  (`camelCase` functions/vars, `UPPER_SNAKE` for constant tables).
- Match the existing formatting: two-space indentation, single quotes in JS.
- Prefer extending the existing tables (`ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`,
  `THEMES`, `DIFFICULTIES`) over hard-coding new special cases.
- Respect `reducedMotion` when adding screen shake, flashes or other motion effects.
- Keep touch and keyboard input paths both working when changing controls.

## Git

- Base branch is `main`. Feature work goes on the branch assigned to the session
  (currently `claude/gifted-tesla-ogc0be`).
- Write commit messages in the imperative mood with a short summary line followed
  by a body explaining the why when it isn't obvious.
- Do not create pull requests unless explicitly asked.
