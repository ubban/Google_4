# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free browser game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The entire game lives in a single file, `index.html` (~1,670 lines: inline `<style>`, markup, and one IIFE `<script>`). `README.md` is a placeholder with no build or run instructions.

There is no build step, package manager, test suite, or linter configured. To run the game, open `index.html` in a browser (or serve the directory with any static server).

## Repository layout

| Path | Purpose |
| --- | --- |
| `index.html` | The whole game: CSS, HTML overlay/HUD/touch controls, and the game engine in one IIFE. |
| `README.md` | Placeholder title only. |
| `.git/` | Git history (`main` holds the initial commit; work happens on feature branches). |

Inside `index.html`, the `<script>` is wrapped in `(function () { 'use strict'; ... })();`. Nothing is exported to `window`, so all game state is closure-scoped.

## Architecture of the game script

Key sections, roughly in file order:

- **DOM references**: `const xEl = document.getElementById(...)` block at the top of the IIFE.
- **Persistence keys**: `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` (all prefixed `skyfighter.`) in `localStorage`.
- **Adaptive quality**: `trackPerf(dt)` samples the last 45 frame times and steps `quality` (0 full, 1 medium, 2 low) to keep frame rate up.
- **Tuning tables**:
  - `DIFFICULTIES`: `easy` / `normal` / `hard`, with `spawnBase`, `spawnMin`, `enemySpeed`, `enemyShootChance`, `lives`, `bombs`, `bossHpMul`.
  - `KILLS_PER_STAGE` (18): kills needed before a boss appears.
  - `THEMES`: six sky palettes, cycled per stage (`Daylight Front` → `Volcanic Ridge`).
  - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), `tank` (4 HP). Each has a `minStage` gate.
  - `BOSSES`: six boss designs (`VANGUARD`, `BEHEMOTH`, `SPECTER`, `DREADNOUGHT`, `WRAITH`, `TITAN`), picked by `(stage - 1) % BOSSES.length`. HP is `(70 + stage * 35) * difficulty.bossHpMul * design.hpMul`.
- **Audio**: `ensureAudio()` lazily creates the `AudioContext` on first user gesture. `beep()` and `noiseBurst()` synthesize all sound effects, with the `sfx`-style helpers keyed by event name. There are no audio files.
- **Game state**: module-level `let`s (`player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`, `boss`, `stage`, `kills`, `stageKills`, `bossWarned`, `frame`, …). `resetGame()` reinitializes them.
- **Entities and combat**: `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `fireWeapon`, `useBomb`, `addScore`, `breakChain`, plus boss attack patterns (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`).
- **Weapons**: the player has `VULCAN` (default) or `LASER` (`player.weapon`). Weapon level is shown in the HUD and raised by power-ups (`applyPowerUp`).
- **Loop**: `update(dt)` → `draw()` → `loop(now)`, driven by `requestAnimationFrame`. `togglePause()` handles pause.
- **Input**: keyboard (`window` keydown/keyup into a `keys` map), mouse on the canvas (`canvasPointFromEvent`), and touch (`joystick*` helpers plus FIRE/BOMB buttons).
- **Accessibility**: `announce()` writes to the `#srLive` aria-live region. A reduced-motion toggle (`#motionBtn`) disables shake, flash, and pulse effects. `prefers-reduced-motion` seeds the default.

## Controls (as shipped)

- Move: mouse (steer), or Arrow keys / WASD.
- Fire: click or hold mouse, or Space. Hold FIRE on touch.
- Bomb: `X` or Shift. BOMB button on touch.
- Pause: `P` or Esc.
- Touch: drag left zone to fly, tap FIRE and BOMB.

Keep the in-game `#controlsHint` text in sync with any change to these bindings.

## Conventions

- **Single file**: keep everything in `index.html` unless the user asks for a split. Don't add a bundler, framework, or npm dependencies without asking.
- **No external requests**: the game is self-contained. Don't add CDN links, fonts, or remote audio without explicit approval.
- **Vanilla JS, ES2015+ style**: `const`/`let`, arrow functions, template literals, and `'use strict'` are already in use. Match the surrounding style (2-space indent, single quotes in JS, semicolons).
- **Frame-rate independence**: update logic takes `dt`. Scale motion and timers by `dt` rather than assuming 60 fps.
- **Mobile-first safety**: the viewport disables zoom, and touch-action is `none`. Keep new UI compatible with `env(safe-area-inset-*)` and the touch controls.
- **Stored data**: any new persisted setting should use the `skyfighter.` key prefix and be added to the constants block.
- **Verify in a browser**: there are no automated tests. After gameplay changes, load the page in a browser and play through at least one stage transition and one boss fight.

## Making changes

- Prefer small, targeted edits; the file is one large script, so read the relevant section before editing.
- When tuning balance, change the values in `DIFFICULTIES`, `ENEMY_TYPES`, or `BOSSES` rather than hard-coding numbers in update logic.
- Don't reformat unrelated code.
- Work on the designated feature branch (`claude/gifted-tesla-d1bm3c`) and don't push to `main` without permission.
