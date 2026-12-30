# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs entirely in the browser. It is a single self-contained file:

- `index.html` (~1,670 lines): inline `<style>`, the `<canvas id="gameCanvas">`, and one inline `<script>` IIFE containing all game logic, rendering, audio, and input.
- `README.md`: a placeholder. Currently only a title line.

There is no build step, no package manager, no bundler, no test suite, and no external dependencies. Open `index.html` directly in a browser to play.

## Running and verifying

- Run: open `index.html` in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests or lint commands. Verify changes by playing the game in a browser. For UI or gameplay changes, exercise the affected path (start, fire, bomb, boss, pause, game over) and check the console for errors.
- Keep it a single file unless the user asks for a split. Do not add a build system or dependencies without asking.

## Code layout (inside the `<script>` IIFE)

- **Persistence keys** (`localStorage`): `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Changing these key names resets saved player data, so treat them as a stable interface.
- **`DIFFICULTIES`**: `easy` / `normal` / `hard` tune spawn rate, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier.
- **`KILLS_PER_STAGE`** (18) controls stage progression. **`THEMES`** is a list of six sky palettes that cycle with stages.
- **`ENEMY_TYPES`** and **`BOSSES`** define enemy and boss stats. **`BOSS_PATTERNS`** holds boss bullet-pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring).
- **Audio**: `ensureAudio`, `beep`, `noiseBurst` use the Web Audio API. Audio is created lazily on first user gesture.
- **Game loop**: `update(dt)` advances state, `draw()` renders, `loop(now)` drives both via `requestAnimationFrame`. `resetGame()` restores initial state.
- **Input**: keyboard (`keys[e.code]`), touch joystick (`joystickStart/Move/End`), and pointer via `canvasPointFromEvent`.
  - Move: arrow keys / WASD. Fire: Space (or hold pointer/touch).
  - Pause: `P` or `Escape`.
  - Smart bomb: `X` or either Shift.
  - Weapon swap: toggles between `vulcan` and `laser` (`player.weapon`).
- **Canvas scaling**: `resize()` fits a logical `BASE_W` x `BASE_H` (480 x 720) playfield to the viewport.
- **Accessibility**: a reduced-motion toggle (`updateMotionBtn`) and `announce()` for screen-reader text. Keep both working when touching effects or HUD.

## Conventions

- Keep the existing style: 2-space indentation, `const`/`let`, camelCase names, and `STORAGE_*` constants for storage keys.
- Put new tunables in the existing config objects (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding magic numbers in logic.
- Respect `reducedMotion` for any new screen shake, flashes, or particle-heavy effects.
- Respect `muted` for any new sound.
- Do not introduce network calls, analytics, or third-party scripts without the user's explicit request.

## Git workflow

- Development branch for this task: `claude/gifted-tesla-2avr5h`. Push only to that branch unless told otherwise.
- Commit messages should be short and imperative, following the existing history (for example, "Add Sky Fighter: ...").
- Do not open a pull request unless the user asks for one.
