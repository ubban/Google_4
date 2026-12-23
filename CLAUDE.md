# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a single-page, Raiden-style vertical shoot-em-up built as one HTML5 canvas file with no build step, no package manager and no external dependencies.

- `index.html` — the entire game: markup, CSS (`<style>`, lines 10–359) and JavaScript (`<script>`, ~lines 422–end). Game code sits inside one IIFE with `'use strict'`.
- `README.md` — currently just a title and a stray timestamp line. Not documentation of the game.
- No tests, linter, CI config or `package.json` exist.

To run it, open `index.html` in a browser (or serve the directory with any static server). There is nothing to install or compile.

## Repository layout and git

- Default branch: `main`. Feature work for this task lives on `claude/gifted-tesla-5q57nf`.
- Commit history is short (`Initial commit`, then the Sky Fighter feature commit). Write commit messages in the same imperative, descriptive style as the existing ones.
- Do not create a pull request unless the user explicitly asks for one.

## Code map (`index.html`)

The script is organized by `// ----------` section comments and plain function declarations. Useful anchors:

| Area | What it does |
| --- | --- |
| DOM refs (top of IIFE) | Cached `getElementById` lookups for HUD, overlay, touch controls, boss bar. |
| `STORAGE_*` keys | `localStorage` keys: `skyfighter.bestScore`, `.muted`, `.difficulty`, `.reducedMotion`. |
| `trackPerf` / `quality` | Adaptive quality: drops quality level (0 full → 2 low) when average frame time is above ~40 FPS budget, restores it when comfortably under. |
| `DIFFICULTIES` | Per-difficulty spawn rate, enemy speed, shoot chance, lives, bombs and boss HP multiplier (`easy`, `normal`, `hard`). |
| `KILLS_PER_STAGE` | Kills needed to advance a stage (18). |
| `THEMES` | Six sky palettes cycled per stage. |
| `ENEMY_TYPES` | `grunt`, `interceptor` (weaving), `tank` (4 HP, unlocks at stage 2). |
| `BOSSES` | Six boss definitions (name, colors, HP multiplier); a boss fight appears at stage boundaries. |
| Audio (`ensureAudio`, `beep`, `noiseBurst`) | Web Audio API synthesis only; no audio files. Created lazily on first user gesture. |
| Input (`keys`, joystick, touch handlers) | Keyboard, plus on-screen joystick and fire/bomb buttons shown when `ontouchstart` or `maxTouchPoints` is detected. |
| `resetGame`, `update(dt)`, `draw()` | Game reset, per-frame simulation, and rendering. |
| Weapons / power-ups (`fireWeapon`, `applyPowerUp`) | Vulcan and Laser weapons, 3 power levels each. |
| Boss patterns (`BOSS_PATTERNS`, `updateBoss`, `killBoss`) | Bullet-pattern functions (radial, spread, columns, spiral, cross, homing, double ring). |
| `loseLife`, `endGame`, `togglePause` | Game-over and pause flow. |
| `loop(now)` | `requestAnimationFrame` loop. `dt` is clamped to 50 ms. |

### Controls (for reference when testing)

- Move: arrow keys or WASD. Fire: Space (hold). Bomb: X or Shift. Pause: P or Escape.
- Touch: left-zone joystick, fire button, bomb button.

## Conventions

- **Single file.** Keep the game in `index.html`. Do not split out JS/CSS files, add a bundler, or add dependencies unless the user asks for it.
- **No frameworks.** Plain DOM, canvas 2D and Web Audio. Match the existing style: `const`/`let`, arrow functions for callbacks, two-space indent, single quotes in JS.
- **Keep the IIFE.** New game state and helpers belong inside the existing `(function () { ... })()` so nothing leaks to `window`.
- **Tune through the tables.** Balance changes should go into `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES` or `BOSS_PATTERNS` rather than hard-coded numbers in update logic.
- **Persist through the `STORAGE_*` keys.** If you add a setting, add a key with the `skyfighter.` prefix and read it with a safe default.
- **Respect reduced motion.** Visual effects that shake or flash should check the `reducedMotion` flag, as existing effects do.
- **Accessibility hooks.** Announcements for screen readers go through `announce()` into the `srLive` live region. Use it for new state changes that matter to players.
- **Keep the frame loop cheap.** Entities live in plain arrays that are pruned with `filter`/`splice` each frame, and there is no object pooling. Avoid allocating per-frame closures or large temporary arrays inside `update`/`draw`.

## Verifying changes

There is no automated test suite. For any gameplay or rendering change:

1. Open `index.html` in a browser, or serve the folder with a static server.
2. Play through at least one stage transition and one boss fight on `normal`, and check the `easy` and `hard` settings if the change touches balance.
3. Check touch controls with a touch-emulated viewport if the change touches input or layout.
4. Check the browser console for errors.

Where a headless browser is available, a Playwright script that loads the page and clicks `#startBtn` is a quick smoke test. Do not commit throwaway test scripts into the repo.

## Things to be careful about

- The `<script>` is large and stateful. Changing `resetGame()` means checking that every module-level `let` it touches is reset, or a second game will carry state from the first.
- `localStorage` access is not wrapped in try/catch. Private-mode or disabled-storage browsers may throw; if you touch that code, consider guarding it.
- Audio must start from a user gesture. `ensureAudio()` is called from key, touch and start handlers; keep that pattern for any new sound.
- The file has been edited by hand throughout. Prefer small, targeted edits over rewriting large blocks, so the diff stays reviewable.
