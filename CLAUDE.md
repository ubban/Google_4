# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free project whose only real content is **Sky Fighter**, a Raiden-style vertical shoot-em-up built as a single-page HTML5 canvas game.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (`<style>`, ~lines 10–359), and JavaScript (`<script>`, ~lines 422–1667), all in one file. |
| `README.md` | Placeholder README (just the project name). |

There is no build step, no package manager, no test suite, and no external dependencies. The game runs by opening `index.html` in a browser.

## Running and verifying

- **Run:** open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`) and visit it.
- **Lint/build/test:** none are configured. Verify changes by loading the page and playing; check the browser console for errors.
- Keep it that way unless the user asks for tooling. Do not add `package.json`, bundlers, or frameworks without an explicit request.

## Architecture of `index.html`

The game logic is wrapped in one IIFE with `'use strict'`. Key pieces, in the order they appear:

- **DOM references** are captured once at the top (`canvas`, `overlay`, HUD elements, touch controls, boss bar).
- **Persistence** uses `localStorage` under the `skyfighter.*` prefix: `bestScore`, `muted`, `difficulty`, `reducedMotion`. Every read and write must tolerate storage being unavailable.
- **Adaptive quality** (`trackPerf`): a rolling 45-frame average drops the `quality` level (0 full, 1 medium, 2 low) when frames are slow and restores it when they are fast.
- **Tuning tables**, all plain data objects, are the place to change balance:
  - `DIFFICULTIES` — spawn rates, enemy speed, enemy fire chance, starting lives and bombs, boss HP multiplier.
  - `KILLS_PER_STAGE` — kills needed before a stage's boss spawns.
  - `THEMES` — sky/cloud/sun palettes cycled per stage.
  - `ENEMY_TYPES` — `grunt`, `interceptor` (weaving), `tank` (multi-hit); each has `minStage`, `hp`, `score`.
  - `BOSSES` — six bosses with colors and `hpMul`, cycled by stage.
  - `BOSS_PATTERNS` — bullet-pattern functions (radial, aimed spread, columns, spiral, cross, seeded homing, double ring).
- **Audio** is synthesized with the Web Audio API (`beep`, `noiseBurst`, `ensureAudio`). It is created lazily on the first user gesture; do not construct an `AudioContext` at load time.
- **Input**: keyboard (arrows/WASD to move, Space to fire, X/Shift to bomb, P/Esc to pause), mouse/pointer, and touch (virtual joystick, fire and bomb buttons). Keyboard state lives in a `keys` map keyed by `e.code`.
- **Game loop**: `requestAnimationFrame` → `loop(now)` clamps `dt` to 0.05s, then calls `update(dt)` and `draw()` only when running and not paused.
  - `update(dt)` handles movement, firing, spawning, collisions, power-ups, and stage progression.
  - `draw()` renders everything; `drawPlane` and `drawBossShip` render the sprites procedurally (no image assets).
- **Stages and bosses**: after `KILLS_PER_STAGE` kills a boss spawns (`spawnBoss`); `killBoss` increments `stage`, which advances the theme and boss design.
- **Lives, bombs, and score**: `loseLife`, `useBomb`, `addScore` (with a kill-chain multiplier reset by `breakChain`), and `endGame` which saves the best score.
- **Accessibility**: `announce()` writes to an aria-live region; `reducedMotion` disables screen shake and similar effects.

## Conventions

- **Single file.** Keep HTML, CSS, and JS in `index.html` unless the user asks for a split. Do not introduce new files for trivial helpers.
- **Vanilla JS only.** No libraries, no transpilation. Use `const`/`let`, arrow functions, and the existing style (2-space indent, single quotes, semicolons).
- **Data-driven tuning.** Put balance numbers in the existing tables rather than hard-coding them in logic.
- **Procedural graphics and audio.** Sprites are drawn with canvas primitives and sounds are synthesized. Do not add binary assets unless requested.
- **Keep the game fixed-size logically.** Coordinates are in the `BASE_W` × `BASE_H` (480 × 720) space; `resize()` scales the canvas to the viewport. New entities should use that logical space.
- **Mobile-first.** Any new control must work with touch and must not require a keyboard.
- **Respect existing storage keys.** Renaming a `skyfighter.*` key resets players' saved data; avoid it unless asked.

## Git workflow

- Develop on the branch specified by the session (currently `claude/gifted-tesla-3hzogr`). Do not push to other branches without permission.
- Commit only when asked. Do not open a pull request unless the user explicitly requests one.
- Keep commit messages descriptive, matching the style of the existing history (e.g. "Add Sky Fighter: …").

## Things to avoid

- Adding a build system, dependencies, or a framework.
- Splitting the game into many files or modules without being asked.
- Replacing canvas rendering with DOM-based rendering for game objects.
- Committing generated files, `node_modules`, or editor/OS junk.
