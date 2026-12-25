# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a single-file, Raiden-style vertical shoot-'em-up built as an HTML5 canvas game. There is no build step, no bundler, no package manager, and no test suite.

- `index.html` (~1,670 lines): the entire game. Inline `<style>`, the canvas and HUD markup, and one inline `<script>` wrapped in an IIFE with `'use strict'`.
- `README.md`: a one-line placeholder. Keep it accurate if you expand it.
- `CLAUDE.md`: this file.

## Running and checking changes

- Run the game by opening `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests, linters, or build commands. Verify changes by playing the game in a browser, and check both desktop (keyboard and mouse) and touch layouts when touching input or HUD code.
- Keep the game working as a single self-contained file. Do not split it into modules or add a build step unless the user asks for that.

## Code structure (`index.html`)

The script is organized into sections, roughly in this order:

1. **DOM references and constants**: element lookups, `STORAGE_*` localStorage keys, and the `announce()` screen-reader helper.
2. **Adaptive performance**: `trackPerf()` samples frame times and steps a `quality` level (0 full, 1 medium, 2 low).
3. **Tuning tables**:
   - `DIFFICULTIES` (easy / normal / hard): spawn rates, enemy speed, shoot chance, starting lives and bombs, and boss HP multiplier.
   - `KILLS_PER_STAGE` (18) controls stage progression.
   - `THEMES`: six sky palettes that cycle by stage.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), and `tank` (4 HP, unlocks at stage 2).
   - `BOSSES`: six bosses (VANGUARD through TITAN), each with its own colors and `hpMul`.
   - `BOSS_PATTERNS`: bullet-pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring).
4. **Audio**: `ensureAudio()` creates the AudioContext lazily on the first user gesture. `sfx` holds the sound effects, built from `beep()` and `noiseBurst()`. Mute state persists.
5. **UI effects**: hearts and bombs rendering, hit flash, bomb flash, combo pop, stage banner, and screen shake.
6. **Layout and input**: `resize()` scales a `BASE_W` × `BASE_H` (480 × 720) logical canvas to fit the window. Touch joystick, fire and bomb buttons, and mouse targeting are handled here.
7. **Game state**: `resetGame()` initializes state. `update(dt)` runs game logic. `draw()` renders each frame. `loop(now)` is the `requestAnimationFrame` driver, with `dt` capped at 50 ms.
8. **Weapons and bombs**: `fireWeapon()` handles the Vulcan/Laser system with three power levels. `useBomb()` clears the screen and damages bosses.
9. **Bosses**: `spawnBoss()`, `updateBoss()`, `killBoss()`. A boss fight starts at the end of each stage.
10. **Game flow**: `loseLife()`, `endGame()`, `togglePause()`.

Game entities are plain objects in arrays that `update()` advances and `draw()` renders. Collisions use `rectsOverlap()`.

## Controls

| Action | Keyboard | Touch |
|---|---|---|
| Move | Arrow keys or WASD | Left-side joystick |
| Fire | Space (hold) | Fire button (hold) |
| Bomb | X or Shift | Bomb button |
| Pause | P or Escape | Pause button |

Mouse: moving over the canvas steers the plane, and mouse down fires.

## Persistence

All persistent state uses `localStorage` with these keys. Do not rename them without a migration, because it would reset players' saved data.

- `skyfighter.bestScore`
- `skyfighter.muted` (`'1'` = muted)
- `skyfighter.difficulty`
- `skyfighter.reducedMotion` (falls back to `prefers-reduced-motion` when unset)

## Conventions

- Match the existing style: 2-space indentation, `const`/`let`, arrow functions for callbacks, and section comments using `// ---------- Name ----------`.
- Keep everything inside the existing IIFE. Do not add globals.
- Respect reduced motion. Effects like screen shake and flashes should check the `reducedMotion` flag.
- Keep tuning values in the constant tables rather than hardcoding them in logic.
- Keep the HUD and overlays accessible: use `announce()` for important state changes such as stage starts and game over.

## Git workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-xfjo76`). Do not push to other branches without explicit permission.
- Do not create a pull request unless the user asks for one.
- Commit messages should describe the gameplay or code change in the imperative mood, with a short body when the change is larger than a single tweak.
