# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only app is **Sky Fighter**, a
Raiden-style vertical shoot-'em-up written as a single self-contained HTML5
canvas page:

- `index.html` — the entire game: markup, CSS (in a `<style>` block), and
  JavaScript (in one IIFE `<script>` block). No build step, no bundler, no
  external dependencies.
- `README.md` — minimal project title.

There is no package manager, test suite, linter, or CI configuration in the
repository as of this writing.

## Running the game

Open `index.html` directly in a browser. No server is required.

## Architecture of `index.html`

Everything runs inside one `(function () { 'use strict'; ... })()` closure.
Key pieces, in roughly the order they appear in the script:

- **DOM references** are fetched once at the top (`canvas`, `overlay`, HUD
  elements, touch controls, etc.). Keep new element lookups in that block.
- **Persistence** uses `localStorage` with the keys `skyfighter.bestScore`,
  `skyfighter.muted`, `skyfighter.difficulty`, and `skyfighter.reducedMotion`.
  Reads and writes are not wrapped in try/catch; if you add storage use, wrap it.
- **Difficulty** is defined in the `DIFFICULTIES` table (`easy` / `normal` /
  `hard`), controlling spawn rate, enemy speed, shot chance, starting lives and
  bombs, and boss HP multiplier.
- **Stages** advance after `KILLS_PER_STAGE` (18) kills. Each stage reskins
  the background from `THEMES` and spawns the next boss from `BOSSES`
  (cycled by `(stage - 1) % BOSSES.length`). Boss attack patterns are in
  `BOSS_PATTERNS` and are keyed by boss index.
- **Enemies** are defined in `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`),
  with `minStage` gating when each type appears.
- **Weapons**: the player has `vulcan` or `laser` at levels 1–3. Weapon
  power-ups raise the level; past level 3 they swap the weapon and reset to
  level 1. Logic is in `fireWeapon()` and `applyPowerUp()`.
- **Power-ups** are spawned in `maybeSpawnPowerUp()`: `life`, `bomb`, and
  `weapon`.
- **Scoring** uses a kill-chain multiplier (`addScore`, `breakChain`).
- **Bombs** (`useBomb()`) clear enemy bullets and enemies and damage bosses.
- **Game loop**: `update(dt)` mutates state, `draw()` renders, and `loop()`
  drives both via `requestAnimationFrame`. `dt` is clamped to 50 ms. A simple
  frame-time monitor (`trackPerf`) adjusts a `quality` level (0–2) to reduce
  visual cost on slow devices.
- **Audio** is synthesized with the Web Audio API (`beep`, `noiseBurst`, and
  the `sfx` helpers). Audio is initialized lazily by `ensureAudio()` on the
  first user gesture; keep audio creation behind that call.
- **Input**: keyboard, mouse/pointer on the canvas, and on-screen touch
  controls (joystick, fire, bomb). Touch controls are shown for touch devices.

### Controls (for reference when testing)

| Action | Keyboard | Mouse (canvas) | Touch |
| --- | --- | --- | --- |
| Move | Arrow keys / WASD | Ship follows the cursor while over the canvas | Joystick (left zone) |
| Fire | Hold Space | Hold mouse button | Fire button |
| Bomb | `X` or Shift | — | Bomb button |
| Pause | `P` or Escape | — | Pause button |

Touch controls are shown only on touch-capable devices (`touchControls.enabled`).

## Conventions

- Keep the game in a single `index.html` unless the user asks for a split.
  Don't add a build tool or framework without being asked.
- Stay in the existing style: `const`/`let`, two-space indentation, arrow
  functions for callbacks, and UPPER_SNAKE_CASE for tuning tables.
- Gameplay numbers live in the constant tables near the top of the script
  (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`, `KILLS_PER_STAGE`). Prefer
  adjusting those over hard-coding values in logic.
- Preserve mobile support: the layout uses `viewport-fit=cover`, safe-area
  insets, `touch-action: none`, and on-screen controls. Check changes at phone
  width.
- Honour the reduced-motion setting (`body.reduced-motion`) when adding
  screen shake, flashes, or other motion effects.

## Verification

No automated tests exist. For gameplay or UI changes, open `index.html` in a
browser and exercise the affected path (start, fire, bomb, pause, stage
transition, boss, game over, and best-score persistence). Also check the
touch layout if the change touches HUD or controls.

## Git workflow

- Develop on branch `claude/gifted-tesla-ynfk3u`. Commit there and push with
  `git push -u origin claude/gifted-tesla-ynfk3u`.
- Do not push to other branches without explicit permission.
- Do not open a pull request unless the user explicitly asks for one.
- Commit messages should describe the change in plain language.

## Keeping this file current

Update this CLAUDE.md when the structure, storage keys, tuning tables, controls,
or workflow change. If a section no longer matches the code, fix it in the same
change.
