# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free repository. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-em-up built as a single-page HTML5 canvas app.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (`<style>`, ~lines 10–362), canvas element and HUD/overlay DOM (~lines 363–421), and all JavaScript (`<script>`, ~lines 422–1669). |
| `README.md` | One-line placeholder. |
| `CLAUDE.md` | This file. |

There is no build step, no package manager, no test suite, and no linter configuration. Do not introduce one unless the user asks.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example `python3 -m http.server` from the repo root. No install step is needed.

## Architecture of `index.html`

Everything runs inside one IIFE (`(function () { 'use strict'; ... })();`). Nothing is exported to `window`; keep it that way unless there is a reason to change it.

Key areas in the script, in rough order:

- **Element lookups and constants**: DOM handles are fetched once at the top. Storage keys use the `skyfighter.*` prefix (`STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED`).
- **Config tables**: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`, and `BOSS_PATTERNS` (~lines 485–530 and ~1372). Tune gameplay here rather than hard-coding numbers in logic.
- **Audio**: a lazily created `AudioContext` (`ensureAudio`), with helpers `beep`, `noiseBurst`, `panFor`, and a `sfx` object. Audio must be started from a user gesture.
- **Layout**: `BASE_W = 480`, `BASE_H = 720` define the logical playfield. `resize()` scales the canvas to fit the viewport. Coordinates in game logic use the logical size, not CSS pixels.
- **Input**: keyboard (`keys[e.code]`), mouse on the canvas, and touch via a virtual joystick (`joystickStart/Move/End`) plus fire and bomb buttons. Touch and mouse paths both need to keep working when you change input code.
- **Game state and update**: `resetGame()`, then `update(dt)` for simulation, `applyPowerUp`, the weapon functions (`fireWeapon`, `useBomb`), boss logic (`updateBoss`, `killBoss`), and `loseLife` / `endGame`.
- **Rendering**: `draw()` and helpers (`drawPlane`, `drawBossShip`, `drawClouds`). Screen shake and flash effects are handled here and in the DOM overlays.
- **Main loop**: `loop(now)` clamps `dt` to 0.05 s, runs `update` and `draw` only when `running && !paused`, and calls `requestAnimationFrame`.

Persisted state is limited to best score, mute, difficulty, and reduced-motion preference, all in `localStorage`. Reads and writes are not wrapped in try/catch today; if you touch them, consider guarding for environments where storage is blocked.

## Conventions

- Keep the game as a single self-contained HTML file. Do not split out modules, bundlers, or external dependencies without an explicit request.
- Use `const` and `let`, arrow functions for callbacks, and the existing 2-space indentation.
- Keep gameplay constants in the config tables near the top of the script, not inline.
- Respect the `reducedMotion` setting when adding new screen shake, flashes, or particle-heavy effects.
- Keep touch and keyboard controls in parity when adding actions. The bomb and pause controls both have touch paths.
- Preserve accessibility hooks: the `srLive` live region is used for announcements via `announce()`.

## Working in this repo

- Develop on the branch the session was assigned. Do not push to `main` without explicit permission.
- Commit messages in this repo are descriptive, with a short summary line and a body that explains the behavior change.
- Because there are no automated tests, verify changes by loading `index.html` in a browser and playing through the affected path: start, fire, bomb, pause, stage transition, boss, game over, and the touch controls if the change touches input.
- Do not commit anything under `.claude/settings.local.json` or other local config.

## Things to avoid

- Adding a framework, bundler, or package manifest for a single HTML file.
- Hard-coding difficulty or balance numbers outside the config tables.
- Changing the `skyfighter.*` storage key names, which would silently reset players' saved best score, mute, difficulty, and motion settings.
