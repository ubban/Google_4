# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs as a single-page HTML5 canvas game.

- Entire game lives in `index.html` (one `<style>` block, one `<script>` block, no external assets, no dependencies).
- `README.md` is a placeholder; there is no build step, package manager, bundler, linter, or test suite.
- Default branch: `main`. Development branch: `claude/gifted-tesla-yu4c4c`.

## Running and verifying

- Run by opening `index.html` in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests. Verify changes by playing the game in a browser: start, fire, bomb, pause/resume, take damage, clear a stage, fight a boss, game over, and check the best score persists after reload.
- For touch-related changes, test with touch emulation (the touch controls only appear when `ontouchstart` or `maxTouchPoints > 0`).

## Code layout (`index.html`)

The script is one IIFE with `'use strict'`. Keep that structure; do not leak globals.

Sections, in order of appearance:

1. **DOM lookups** – every element is fetched once at the top with `getElementById` / `querySelectorAll`. Add new element references here.
2. **Storage keys** – `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` (all prefixed `skyfighter.`). Changing a key's name resets that player's saved setting, so only rename deliberately.
3. **Adaptive performance** – `trackPerf` moves a `quality` level (0 full, 1 medium, 2 low) based on a 45-frame rolling average.
4. **Tuning tables** – `DIFFICULTIES` (spawn rate, enemy speed, enemy fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (sky gradient per stage, cycled), `ENEMY_TYPES` (grunt / interceptor / tank), `BOSSES` (six bosses, cycled by stage, with `hpMul`).
5. **Audio** – Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`, `sfx.*`, `EXPLODE_SFX`). No audio files. Audio starts only after a user gesture via `ensureAudio()`.
6. **UI feedback** – hearts/bombs rendering, hit/bomb flashes, combo pop, stage banner, screen shake, `announce()` for screen readers (writes to `#srLive`).
7. **Canvas sizing** – logical resolution is fixed at `BASE_W = 480`, `BASE_H = 720`; `resize()` scales the canvas CSS size to fit the viewport (max scale 1.6). Game coordinates always use the 480×720 space.
8. **Input** – keyboard (`keys[e.code]`), touch joystick + fire/bomb buttons, and mouse (`mouseActive`, `canvasPointFromEvent`).
9. **Game state** – `resetGame()` initialises `score`, `lives`, `running`, `paused`, `gameOver`, and related variables.
10. **Drawing** – `drawPlane`, `drawBossShip`, and `draw()` for the frame.
11. **Spawning and update** – `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `spawnExplosion`, `update(dt)`, `applyPowerUp`.
12. **Boss patterns** – `BOSS_PATTERNS` and the `fire*` helpers (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`), driven by `updateBoss(dt)`.
13. **Pause, loop, and start** – `togglePause()`, the `loop(now)` rAF driver (dt clamped to 50 ms), and the start button handler.

## Controls

The player-facing list lives in the `#controlsHint` element in `index.html`. Keep it in sync with the bindings below.

- Move: arrow keys / WASD (`keys`), mouse (move to steer, the plane follows the cursor on the canvas), or the touch joystick on the left.
- Fire: hold Space, or hold the mouse button, or hold the FIRE button on touch.
- Smart bomb: `X` or either Shift key, or the BOMB button.
- Pause: `P` or `Escape`, or the pause button (`#pauseBtn`).
- Mute (`#muteBtn`) and reduced motion (`#motionBtn`) are icon buttons in the top bar; difficulty buttons use the `.diffBtn` class.

## Conventions

- **Single file.** Keep the game in `index.html` unless the user asks for a split. Do not add a build system, framework, or npm dependencies without explicit approval.
- **Keep game logic frame-rate independent.** Multiply per-frame movement by `dt` (seconds) as the existing code does; do not hard-code per-frame step sizes.
- **Add tuning values to the tables**, not inline magic numbers: difficulty parameters go in `DIFFICULTIES`, enemy stats in `ENEMY_TYPES`, boss stats in `BOSSES`, boss attack patterns in `BOSS_PATTERNS`.
- **Respect reduced motion.** New screen shake, flashes, or particle effects should check the `reducedMotion` flag and the `quality` level.
- **Respect accessibility.** Announce important state changes through `announce()` and keep new buttons labelled (`title` / `aria-label`).
- **Respect the safe-area and touch layout.** HUD and touch controls use `env(safe-area-inset-*)` and `touch-action: none`; preserve these when editing CSS.
- **Style:** two-space indentation, single quotes in JS, semicolons at line ends, `const` by default, and comments only where the intent is not obvious. Match the existing `// ---------- Section ----------` dividers when adding a section.
- **Persistence:** only write to `localStorage` under the `skyfighter.` prefix, and wrap new reads in the same `Number(...) || default` / `=== '1'` patterns used today.

## Git

- Develop on `claude/gifted-tesla-yu4c4c`. Do not push to other branches without explicit permission.
- Commit messages: short imperative summary line, then a body explaining the gameplay or code change where useful.
- Do not open a pull request unless the user asks for one.
