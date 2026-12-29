# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a single-file, Raiden-style vertical shoot-em-up
built on an HTML5 `<canvas>`. There is no build step, no package manager, and no
test suite.

- `index.html` – the entire game: markup, CSS (`<style>`, starting ~line 10),
  and one IIFE-wrapped `<script>` (starting ~line 422) containing all logic.
- `README.md` – placeholder; not descriptive of the game.

To run the game, open `index.html` in a browser (or serve the directory with any
static server). Nothing needs to be installed.

## Architecture (inside `index.html`)

The script is a single `(function () { ... })()` closure. Major sections, in order:

1. **Config constants** – `STORAGE_*` localStorage keys (`skyfighter.*`),
   `DIFFICULTIES` (spawn rate, enemy speed/fire chance, lives, bombs, boss HP
   multiplier), `KILLS_PER_STAGE` (18), `THEMES` (6 stage palettes), `ENEMY_TYPES`
   (grunt, interceptor, tank), `BOSSES` (multi-pattern boss definitions).
2. **Audio** – `ensureAudio()`, `beep()`, `noiseBurst()`, and a `sfx` object.
   Audio is created lazily on first user gesture; mute state persists.
3. **UI helpers** – HUD rendering (`renderHearts`, `renderBombs`), flashes,
   combo pops, stage banner, screen shake, `announce()` for screen readers.
4. **Input** – keyboard (`keys` map), on-screen joystick and fire/bomb buttons
   for touch, mouse aiming on the canvas.
5. **Game state & loop** – `resetGame()`, `update(dt)`, `draw()`, and
   `loop(now)` driven by `requestAnimationFrame`. Entity arrays (enemies,
   bullets, power-ups, explosions) are plain JS arrays mutated each frame.
6. **Weapons & bosses** – `fireWeapon()` (Vulcan/Laser, 3 power levels),
   `useBomb()`, and boss attack patterns (`BOSS_PATTERNS`: radial, aimed spread,
   columns, spiral, cross, seeded homing, double ring). `updateBoss` / `killBoss`
   manage boss phases.
7. **Flow** – `loseLife()`, `endGame()`, `togglePause()`, start button handler.

Rendering is immediate-mode canvas drawing. The internal logical resolution is
`BASE_W × BASE_H` = 480 × 720, scaled to fit by `resize()`.

## Controls

| Action | Keyboard | Touch / mouse |
|---|---|---|
| Move | Arrow keys / WASD | Left joystick / mouse on canvas |
| Fire | Space (held) | Fire button / mouse down |
| Bomb | X or Shift | Bomb button |
| Pause | P or Esc | Pause button |

## Persistence

Stored in `localStorage` under `skyfighter.bestScore`, `skyfighter.muted`,
`skyfighter.difficulty`, and `skyfighter.reducedMotion`. Changing these key names
will reset players' saved settings and high scores, so treat them as a
compatibility surface.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not add
  a build step, bundler, or framework without explicit approval.
- Stay within the existing IIFE; avoid new globals.
- Game balance lives in the constants at the top of the script
  (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `KILLS_PER_STAGE`). Prefer tuning
  those over changing logic.
- Respect the `reducedMotion` setting when adding screen shake, flashes, or
  other motion effects.
- Keep the DOM-driven HUD and the canvas-drawn play field in sync through the
  existing helper functions rather than duplicating state.

## Verifying changes

No automated tests exist. For gameplay or UI changes, open `index.html` in a
browser and check: start/pause/game-over flow, each difficulty, a stage
transition, a boss fight, bomb use, and touch controls at a narrow viewport.
Check the browser console for errors.

## Git

- Development branch for this session: `claude/gifted-tesla-jbw4tg`.
- Commit messages in this repo are imperative, descriptive summaries with
  optional bullet-point body.
