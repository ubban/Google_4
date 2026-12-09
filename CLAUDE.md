# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs entirely in the browser as a single self-contained file: `index.html`. It has no build step, no package manager, no test suite, and no external dependencies. `README.md` is a placeholder.

Everything lives in `index.html`, which has three parts:

- **Lines ~1–421:** the `<head>` metadata, a large inline `<style>` block (HUD, overlay card, touch controls, reduced-motion rules), and the HTML markup (`#container`, `#hud`, `#bossBarWrap`, `#topBar`, `#touchControls`, `#overlay`).
- **Lines ~422–end:** one inline `<script>` wrapped in an IIFE. It contains the game loop, input, audio, rendering, and persistence.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests, linters, or build commands. Verify changes by playing the game in a browser, ideally at both desktop and phone-sized viewports.
- When a change affects rendering or layout, check both light and dark system preferences and the reduced-motion toggle. The page is `color-scheme: dark` throughout.

## Architecture of the script

All game logic is inside `(function () { ... })()`, so nothing leaks to `window`. Keep new code inside that scope.

Key pieces, roughly in file order:

- **DOM references:** every element is looked up once at the top of the script. Add new lookups there, not inside functions.
- **Persistence:** `localStorage` keys are prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Always wrap access in try/catch if you add new storage, because it can throw in private windows or when site data is blocked.
- **Adaptive quality:** `trackPerf` watches frame time over 45 frames and steps `quality` between 0 (full), 1 (medium), and 2 (low). Respect `quality` when adding particles or expensive effects.
- **Config tables:**
  - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rate, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier.
  - `KILLS_PER_STAGE` (18): kills needed to advance a stage.
  - `THEMES`: six sky palettes, cycled per stage.
  - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), and `tank` (4 HP, appears from stage 2).
  - `BOSSES`: six bosses in order, each with its own colors and HP multiplier.
  - Canvas is a fixed 480×720 logical size, scaled to fit the window (capped at 1.6×).
- **Audio:** Web Audio API only, no audio files. `ensureAudio()` must run from a user gesture. Sound effects are in the `sfx` object, built on `beep()` and `noiseBurst()`.
- **Input:** keyboard (arrows/WASD, Space to fire, X or Shift for bomb, P or Esc to pause), mouse (move to steer, click to fire), and touch (left-side joystick, FIRE and BOMB buttons). The `keys` object tracks held keys by `e.code`.
- **Game state:** a set of module-level `let` variables (`player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`, `boss`, `score`, `lives`, `running`, `paused`, `gameOver`, and more). `resetGame()` reinitializes them.
- **Loop:** `update(dt)` advances the simulation, `updateBoss(dt)` handles boss patterns, `draw()` renders the frame, and `loop(now)` drives both via `requestAnimationFrame`. `endGame()` handles game over and best-score updates.
- **Power-ups** (`powerUps`, `type`: `life`, `bomb`, `weapon`) drop from enemies. A `weapon` pickup raises `player.level` up to 3; at level 3 it instead toggles `player.weapon` between `vulcan` and `laser` and resets the level to 1.
- **Scoring:** `addScore()` builds the kill chain (`chain`); `multiplier` is `1 + floor(chain / 5)`, capped at ×10. The chain breaks via `breakChain()` when `chainTimer` (2.2s after the last kill) runs out, and again when a boss is defeated.

## Conventions

- **Single file.** Keep the game in `index.html` unless the user asks for a split. Do not add a bundler, framework, or npm dependency without asking.
- **Vanilla JS.** Use `const`/`let`, arrow functions, and DOM APIs as the existing code does. No `var`.
- **Match the existing style:** two-space indentation, single quotes in JS, and config objects written as aligned literals.
- **Accessibility:** announce important state changes through `announce()` (the `#srLive` region). Respect `reducedMotion`: screen shake, flash, and pulse effects should be skipped or dampened when it is on. Keep buttons keyboard- and screen-reader-accessible with `title` or visible text.
- **Responsive layout:** the HUD wraps (`flex-wrap`) and uses `clamp()` font sizes. Preserve phone-width behavior: 16px side gutters, no horizontal page scroll, and safe-area insets.
- **Don't break the touch path.** `touch-action: none` and `user-select: none` are set on purpose to keep the game from scrolling or selecting text.

## Git workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-hhqpj5`). Do not push to other branches without permission.
- Commit messages in this repo are short imperative summaries followed by a body explaining the change, as in the existing "Add Sky Fighter" commit.
- Do not create pull requests unless explicitly asked.
