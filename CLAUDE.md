# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free browser game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up.

- `index.html` — the entire game: markup, CSS, and one inline `<script>` (an IIFE with `'use strict'`). No build step, no bundler, no external assets. Audio is synthesized with WebAudio.
- `README.md` — placeholder; contains only the project name.

There is no `package.json`, no test suite, no linter, and no CI configuration. Verification is manual: open the file in a browser.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`). Nothing needs to be installed.

## Code layout (inside `index.html`)

- **Markup (lines ~362–420):** `#container` holds the `#gameCanvas`, HUD (`#hud`: score, best, multiplier, weapon, hearts, bombs), boss bar, stage banner, top bar (mute / reduced-motion / pause buttons), touch controls (`#moveZone`, joystick, FIRE, BOMB), and the `#overlay` start/game-over card.
- **Script (lines ~422–1667):** sections marked by `// ---------- … ----------` comments, in order:
  - Element lookups and `STORAGE_*` keys (`localStorage` keys are prefixed `skyfighter.`).
  - Adaptive performance (`trackPerf` drops render quality when frame time is high).
  - Config tables: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (sky palettes per stage), `ENEMY_TYPES`, `BOSSES`.
  - Audio (`ensureAudio`, `beep`, `noiseBurst`, `sfx.*`).
  - Canvas sizing (`BASE_W = 480`, `BASE_H = 720`, `resize`).
  - Input: keyboard, joystick, mouse steering, touch buttons.
  - Game state: `resetGame`, `update(dt)`, `spawnEnemy`, `spawnBoss`, `fireWeapon`, `useBomb`, `applyPowerUp`.
  - Boss patterns: `BOSS_PATTERNS` and the `fire*` helpers, `updateBoss`, `killBoss`.
  - Life/game flow: `loseLife`, `endGame`, `togglePause`.
  - Rendering: `drawPlane`, `drawBossShip`, `drawClouds`, `draw()`.
  - `loop(now)` — the `requestAnimationFrame` main loop, started at the end of the script.

### Game rules worth knowing

- Stages advance after `KILLS_PER_STAGE` (18) kills, which spawns a boss. Defeating the boss increments `stage`; `BOSSES[(stage - 1) % BOSSES.length]` picks the next boss, so the roster cycles.
- Enemy types are gated by `minStage` (e.g. `tank` appears from stage 2).
- Difficulty (`easy` / `normal` / `hard`) controls spawn rate, enemy speed and fire chance, starting lives and bombs, and boss HP multiplier. Changing difficulty is disabled while a game is running.
- Best score persists in `localStorage` under `skyfighter.bestScore`.

## Conventions

- Keep the game as a single self-contained HTML file unless the user asks for a split. Do not introduce a build step, package manager, or external runtime dependencies without asking.
- Match the existing style: 2-space indentation, `const`/`let`, section-divider comments, and config objects for tunable numbers rather than magic values scattered through update/draw code.
- Keep the game playable on both desktop (keyboard/mouse) and touch devices. Any new control needs both input paths, and layout must work at phone width.
- Respect the reduced-motion setting: screen shake, flashes, and pulses go through the existing `reducedMotion` checks.
- Wrap `localStorage` access in a way that tolerates it being unavailable (private windows, blocked storage), or keep it to the existing reads/writes.
- Accessibility: announce important state changes through `announce()` (the `#srLive` region), and keep the start/pause controls labeled.

## Verifying changes

Since there are no automated tests:

1. Open `index.html` in a desktop browser and check the browser console for errors.
2. Play through a start → stage 1 → boss → stage 2 cycle to exercise spawning, weapons, bombs, and stage transitions.
3. For UI or layout changes, check a narrow (phone-width) viewport as well.
4. Check pause (`P`/`Esc`), mute, and the reduced-motion toggle if the change touches them.

## Git workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-bx00r0`). Do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.
- Commit messages should describe the change in the imperative mood.
