# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in a single HTML file, `index.html`, with no build step, no package manager, and no external dependencies.

Files:

- `index.html` — the whole game: markup, CSS (in `<style>`), and JavaScript (in one IIFE in `<script>`). About 1,670 lines.
- `README.md` — a placeholder title. It contains no setup or usage instructions.

There is no test suite, linter, or CI configuration in the repo.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There is nothing to install or compile.
- Verify changes by playing the game in a browser. For touch behavior, use a mobile viewport or device emulation. Automated checks are not set up.

## Code layout inside `index.html`

The script runs inside one `(function () { 'use strict'; ... })()` block. Sections appear roughly in this order:

1. **DOM references** — `const xEl = document.getElementById(...)` at the top.
2. **Storage keys** — `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`.
3. **Tuning data** — `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`.
4. **Audio** — `ensureAudio`, `beep`, `noiseBurst`, and the `EXPLODE_SFX` mapping. Audio is synthesized with the Web Audio API; there are no sound files.
5. **Layout and input** — `resize` (fixed `BASE_W` × `BASE_H` = 480 × 720 logical canvas), the joystick and touch handlers, and the keyboard listeners.
6. **Game state** — `resetGame`, spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), weapons (`fireWeapon`, `applyPowerUp`), bombs (`useBomb`), and scoring (`addScore`, `breakChain`).
7. **Update and draw** — `update(dt)` advances the simulation, `updateBoss(dt)` handles boss attacks, and `draw()` renders each frame. `drawPlane` and `drawBossShip` are the sprite routines.
8. **Lifecycle** — `loseLife`, `killBoss`, `endGame`, `togglePause`.
9. **Main loop** — `loop(now)` clamps `dt` to 0.05 s, runs `trackPerf`, then calls `update` and `draw`. The start button wires up `resetGame`.

Adaptive quality: `trackPerf` watches frame times and steps `quality` between 0 (full), 1 (medium), and 2 (low) when frame rate drops or recovers.

## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Move | Arrow keys or WASD (all four directions) | Left-side joystick; mouse drag also steers |
| Fire (hold) | Space (mouse click also fires) | Fire button |
| Smart bomb | X or Shift | Bomb button |
| Pause | P or Escape | Pause button (`#pauseBtn`) |
| Mute | — | Mute button (`#muteBtn`) |

Keep these in sync between the keyboard handler (`window.addEventListener('keydown', ...)`), the touch controls, and the on-screen help text if you change them.

## Persistence

The game stores settings and the high score in `localStorage` under the `skyfighter.*` keys listed above. Changing a key's name or meaning will reset existing players' saved values, so treat those keys as a public contract. Do not add network calls; the game is fully client-side.

## Conventions

- Keep the project a single self-contained HTML file unless there is a clear reason to split it. Do not add a build system, framework, or dependencies without asking.
- Match the existing style: 2-space indentation, `const`/`let`, arrow functions for callbacks, and short section comments using `// ---------- Name ----------`.
- Put new tuning values in the existing data tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding magic numbers in update logic.
- Keep the game loop frame-rate independent: scale movement and timers by `dt`.
- Accessibility features already exist and should be preserved: the `prefers-reduced-motion` setting (`reducedMotion`, `body.reduced-motion`), the screen-reader live region (`srLive`, via `announce`), and `aria` labels on controls.
- Do not add tracking, analytics, or external asset loading.

## Git

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-fhnxwd`). Do not push to other branches without explicit permission.
- Do not create pull requests unless the user asks for one.
- Commit messages: a short imperative subject line, then an optional body explaining why.
