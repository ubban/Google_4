# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

Sky Fighter, a Raiden-style vertical shoot-'em-up written as a single self-contained HTML5 canvas page.

- `index.html` — the whole game: markup, CSS (inline `<style>`), and JavaScript (inline `<script>` wrapped in an IIFE). ~58 KB.
- `README.md` — minimal placeholder.

There is no build step, no package manager, no bundler, no test suite, and no dependencies. Open `index.html` in a browser to play.

## Working in this codebase

- Keep the game as one file unless the user asks for a restructure. Don't add a `package.json`, framework, or build tooling without being asked.
- Make small, targeted edits. The JS lives in one closure, so most state and helpers are private; add new code inside that IIFE.
- No linter or test runner is configured. Verify changes by loading `index.html` in a browser and playing the affected path.
- Keep the file's existing style: 2-space indentation, `const`/`let`, single quotes in JS, arrow functions for callbacks.

## Code map (`index.html`)

- **Config constants** (near top of script): `STORAGE_*` localStorage keys, `DIFFICULTIES` (spawn rate, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (6 sky palettes cycled per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (6 stage bosses).
- **Audio**: `ensureAudio()`, `beep()`, `noiseBurst()`, sound effects via Web Audio. Muted state persists.
- **Canvas sizing**: `BASE_W = 480`, `BASE_H = 720`; `resize()` scales to fit the window (max scale 1.6).
- **Input**: keyboard handler on `window`; touch joystick (`joystickStart/Move/End`) and pointer handling (`canvasPointFromEvent`).
- **Game state**: `resetGame()` initializes everything. `update(dt)` is the per-frame simulation; `draw()` renders; `loop(now)` drives both.
- **Weapons**: `fireWeapon()` (Vulcan/Laser, 3 power levels), `useBomb()` (clears screen, damages bosses).
- **Enemies and bosses**: `spawnEnemy()`, `spawnBoss()`, `updateBoss()`, `killBoss()`, boss attack patterns in `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring).
- **Power-ups**: `maybeSpawnPowerUp()` drops `life`, `bomb`, or `weapon` pickups; `applyPowerUp()` applies them.
- **Scoring**: `addScore()` with a kill-chain multiplier; `breakChain()` resets it.
- **Lifecycle**: `loseLife()`, `endGame()`, `togglePause()`.
- **Persistence**: best score, mute, difficulty, and reduced-motion preference via `localStorage`.
- **Accessibility**: `announce()` for screen-reader live region; reduced-motion toggle disables screen shake and similar effects; `prefers-reduced-motion` is respected by default.

## Controls

- Move: arrow keys or WASD. Touch: on-screen joystick.
- Fire: Space (hold to auto-fire). Touch: FIRE button.
- Smart bomb: X or Shift. Touch: BOMB button.
- Pause: P or Escape (also the pause button in the top bar).
- Top bar: mute (`#muteBtn`), reduced motion (`#motionBtn`), pause (`#pauseBtn`). Difficulty is chosen on the overlay card.

## Conventions

- Don't commit `localStorage` keys or game-balance tweaks without noting them in the commit message; balance lives in the `DIFFICULTIES`, `ENEMY_TYPES`, and `BOSSES` constants.
- Preserve the `prefers-reduced-motion` and `announce()` behavior when touching visuals or HUD text.
- The page is mobile-aware (`viewport-fit=cover`, safe-area insets, `touch-action: none`). Check touch layout after HUD or canvas changes.
