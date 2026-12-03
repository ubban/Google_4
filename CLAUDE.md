# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a single-page browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up. The whole game lives in one file, `index.html` (~1,670 lines: inline `<style>` and one inline `<script>`, no external assets). `README.md` is a placeholder.

There is no build step, package manager, bundler, framework, or test suite. Open `index.html` in a browser to run the game.

## Repository layout

- `index.html` — the entire game: markup, CSS, and JavaScript.
- `README.md` — minimal project title.
- `CLAUDE.md` — this file.

## Architecture of `index.html`

Everything is plain JavaScript inside one `<script>` block, roughly in this order:

- **Config & storage keys** (~line 460): `STORAGE_*` constants for `localStorage` keys (all prefixed `skyfighter.`): best score, mute, difficulty, reduced motion.
- **Data tables**: `DIFFICULTIES`, `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES` (six stage bosses: Vanguard, Behemoth, Specter, Dreadnought, Wraith, Titan), plus `BOSS_PATTERNS` bullet patterns.
- **Audio**: a small Web Audio synth (`sfx`), created lazily via `ensureAudio()` after a user gesture.
- **Input**: keyboard (arrows/WASD move, Space or hold to fire, X/Shift bomb, P/Esc pause), mouse (move and click-to-fire on the canvas), and touch (joystick zone, fire and bomb buttons).
- **Game state & loop**: `resetGame()` initializes state; `update(dt)` advances the simulation; `draw()` renders; a `requestAnimationFrame` `loop` drives both. Fixed-ish `dt` is used for frame-rate independence.
- **Weapons**: `vulcan` and `laser`, toggled from pickups. Fire cadence is set in `update()`.
- **Bosses**: `spawnBoss()` / `updateBoss()` cycle through `BOSS_PATTERNS`; a stage ends when its boss dies.
- **Persistence**: best score is written to `localStorage` on game over; mute, difficulty, and reduced-motion settings persist the same way.

Rendering is drawn directly on a single `<canvas id="gameCanvas">`. HUD elements (hearts, bombs, weapon, multiplier, score) are DOM overlays positioned with CSS.

## Conventions

- **Keep it a single file** unless the user asks for a split. New CSS goes in the existing `<style>` block; new logic goes in the existing `<script>` block.
- **No new dependencies or CDN links** without asking. The game is intentionally self-contained and works offline.
- **Match the existing style**: 2-space indentation, single quotes in JS, `const`/`let` (no `var`), small named helper functions, and tables for tunable values (enemy stats, bosses, difficulty) rather than magic numbers scattered through logic.
- **Preserve mobile support.** Layout uses `clamp()`, `vh`/`vw`, `env(safe-area-inset-*)`, and `touch-action: none`. Check that changes still work at phone widths and with touch input.
- **Respect the reduced-motion setting** when adding animations or screen effects; the toggle is stored under `skyfighter.reducedMotion`.
- **Keep `localStorage` access tolerant.** Reads already coerce with `Number(...) || 0` or `=== '1'`; follow that pattern so a missing or corrupt value doesn't break startup.

## Verifying changes

There are no automated tests or linters. To verify a change:

1. Open `index.html` directly in a browser (or serve the directory with any static server).
2. Play through at least one stage, including a boss fight, and check both weapons.
3. Exercise the changed feature on desktop (keyboard/mouse) and, if it touches input or layout, in a mobile-sized viewport with touch emulation.
4. Check the browser console for errors.

If you add a test or build step later, document the command here.

## Git workflow

- Default development branch for this session: `claude/gifted-tesla-y6k70e`. Commit and push there; do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.
- Keep commits focused, with a short imperative subject line describing the gameplay or code change.
