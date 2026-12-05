# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Sky Fighter is a Raiden-style vertical shoot-'em-up that runs in the browser. The entire game is a single self-contained file, `index.html`, with inline CSS and one inline `<script>` IIFE. `README.md` is a placeholder with no setup or usage instructions.

There is no build step, no package manager, no bundler, no test suite, and no linter configuration. Do not add `package.json`, a build pipeline, or external dependencies unless the user asks for them.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static file server (for example `python3 -m http.server`). No install step is required.

## Code layout (`index.html`)

- **`<style>`** (about lines 10–362): all styling, including the HUD, overlay, touch controls, and the vignette/flash effects. Theme colors are hard-coded hex values.
- **Body markup** (about lines 363–421): the `#gameCanvas` element, the HUD (score, best, multiplier, weapon, hearts, bombs, boss bar), the start/pause overlay, and the touch controls (joystick, fire, bomb).
- **Script** (about lines 422–1668): one IIFE that holds everything. Its major sections, in order, are:
  - DOM references and `STORAGE_*` localStorage keys
  - Accessibility/perf helpers: `announce()`, `trackPerf()` (adaptive `quality` level)
  - Config tables: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`
  - Audio: lazy `ensureAudio()` Web Audio context, `beep()`, `noiseBurst()`, and the `sfx` table
  - HUD helpers: `renderHearts()`, `renderBombs()`, flash/shake/banner effects
  - Input: keyboard (`keys` map), mouse steering, touch joystick and buttons
  - Game state and `resetGame()`
  - Rendering: `drawPlane()`, `drawBossShip()`, `draw()`
  - Spawning and combat: `spawnEnemy()`, `spawnBoss()`, `fireWeapon()`, `useBomb()`, `update(dt)`
  - Boss patterns: `BOSS_PATTERNS` plus the `fire*` helpers, `updateBoss()`, `killBoss()`
  - Flow control: `loseLife()`, `endGame()`, `togglePause()`, and the `loop(now)` requestAnimationFrame driver

## Game rules to keep in mind

- **Canvas:** fixed logical size `480×720` (`BASE_W` × `BASE_H`). `resize()` scales the CSS size to fit the window, capped at 1.6×. All game coordinates use the logical size.
- **Difficulty:** `easy`, `normal` (default), `hard`. Each sets spawn rates, enemy shoot chance, starting lives and bombs, and a boss HP multiplier. The choice persists in localStorage.
- **Stages:** 18 kills (`KILLS_PER_STAGE`) trigger a boss. The boss cycles through `BOSSES` and `THEMES` by stage. Tanks appear from stage 2 (`minStage`).
- **Weapons:** `vulcan` and `laser`, each with power levels 1–3. The weapon power-up raises the level first, then toggles the weapon type at level 3.
- **Power-ups** (dropped by enemies): `life`, `bomb`, `weapon`.
- **Scoring:** points are multiplied by a chain-based `multiplier`. Kills extend the chain (`chain++` in `addScore()`); the chain resets via `breakChain()` when `chainTimer` runs out and when a boss is defeated.
- **Controls:** arrows or WASD to move, Space or hold fire to shoot, X or Shift for a smart bomb, P or Escape to pause. Mouse, touch joystick, and on-screen buttons are also supported.

## Conventions

- Keep all game code in `index.html` unless the user asks for a split. Preserve the single-file, no-build nature of the project.
- Keep the existing style: `const`/`let`, 2-space indentation, single quotes in JS, and config values grouped in the top-level tables near the start of the script.
- Persist user settings only through the existing `skyfighter.*` localStorage keys. Wrap new storage access in the same pattern the file already uses.
- Any new UI control needs keyboard and touch access, and state changes should be announced through `announce()` where the existing code does so. The game respects `prefers-reduced-motion` through `reducedMotion`; new motion effects should honor it.
- Audio must start from a user gesture. Call `ensureAudio()` from input handlers rather than creating an `AudioContext` on load.

## Verification

With no tests or linter, verify changes by loading `index.html` in a browser and playing through the affected path. For gameplay changes, check at least: start, shooting, a stage transition or boss fight, pause/resume, and game over. Check both desktop and a narrow (phone-width) viewport, since the HUD and touch controls are responsive. Use the `run` skill or a headless browser if you need an automated check.

## Git

- Development happens on the branch named in the session instructions (currently `claude/gifted-tesla-w2dohs`). Do not push to other branches without explicit permission.
- Do not create a pull request unless the user asks for one.
