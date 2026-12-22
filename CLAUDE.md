# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only substantive content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up game built as a single self-contained HTML5 canvas page (`index.html`). There is no build step, no package manager, and no test suite.

Files:

- `index.html` — the entire game: inline `<style>`, markup for the HUD/overlays/touch controls, and one inline `<script>` IIFE (~1,700 lines).
- `README.md` — minimal project title.

## Running locally

Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`). Nothing needs to be installed.

## Architecture of `index.html`

The script is wrapped in a single `(function () { 'use strict'; ... })()` and has no globals or modules. Within it, the code is organized in these sections, roughly in file order:

1. **DOM references** — all `document.getElementById` lookups are cached as `const`s at the top.
2. **Persistence keys** — `localStorage` keys are namespaced `skyfighter.*` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Every access must stay wrapped so a missing or blocked storage does not break the game.
3. **Adaptive performance** — `trackPerf()` samples frame times and steps a `quality` level (0 full, 1 medium, 2 low).
4. **Tuning tables** — the main knobs for balance live here:
   - `DIFFICULTIES` (spawn rates, enemy speed, enemy fire chance, starting lives/bombs, boss HP multiplier)
   - `KILLS_PER_STAGE` (kills needed to trigger a boss)
   - `THEMES` (per-stage sky/cloud/sun palettes, cycled by stage)
   - `ENEMY_TYPES` (grunt, interceptor, tank)
   - `BOSSES` (name, colors, HP multiplier; cycled by stage)
   - `BOSS_PATTERNS` (boss bullet patterns: radial, aimed fan, columns, spiral, cross, homing, double ring)
5. **Audio** — a lazily created `AudioContext` (`ensureAudio()`), with procedural `beep()` / `noiseBurst()` helpers. Audio starts only after a user gesture.
6. **Input** — keyboard (`keys[e.code]`), mouse steering/firing on the canvas, and touch controls (virtual joystick, FIRE and BOMB buttons).
7. **Game state and logic** — `resetGame()`, `update(dt)`, `spawnEnemy()`, `spawnBoss()`, `applyPowerUp()`, `useBomb()`, `fireWeapon()`, `updateBoss()`, `killBoss()`, `loseLife()`, `endGame()`, `togglePause()`.
8. **Rendering** — `draw()` plus helpers `drawPlane()`, `drawBossShip()`, `drawClouds()`. The canvas is a fixed logical size (`BASE_W = 480`, `BASE_H = 720`) scaled by `resize()`.
9. **Main loop** — `requestAnimationFrame(loop)`, with `dt` computed per frame. The loop is started once at the bottom of the IIFE.

### Game rules worth knowing

- Controls: Mouse move steers, click fires; Arrows/WASD move; Space fires; X or Shift drops a bomb; P or Esc pauses. Touch: drag left to fly, FIRE and BOMB buttons.
- Lives are tracked as hearts; bombs as a count. Both are set from the chosen difficulty in `resetGame()`.
- Weapons have a name and level (Vulcan/Laser, 3 power levels). Power-ups include weapon level, bomb, and extra life.
- Score uses a kill-chain multiplier (`addScore`, `breakChain`).
- Stages advance after `KILLS_PER_STAGE` kills, ending in a boss fight with a health bar (`bossBarWrap`).
- Best score is persisted on game over.
- Accessibility: a reduced-motion toggle (disables screen shake, flashes, pulse), a `#srLive` live region for announcements, and respect for `prefers-reduced-motion` on first load.

## Conventions

- **Keep the game as one file.** The project is deliberately dependency-free and single-page. Do not add a bundler, framework, or external script/CDN dependency without asking.
- **Preserve the IIFE and `'use strict'`.** New code should live inside the existing closure rather than adding globals.
- **Balance changes belong in the tuning tables** (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`, `KILLS_PER_STAGE`) rather than hard-coded numbers in logic.
- **Use `dt`-based movement** in `update()` so behavior is frame-rate independent.
- **Keep the mobile layout working.** The page uses a viewport meta with `user-scalable=no` and `viewport-fit=cover`; check touch controls when changing the HUD or overlays.
- **Keep the HUD and overlays accessible.** Update `srLive` via `announce()` for important state changes, and keep the `title` attributes on icon buttons.

## Testing and verification

There is no automated test suite. To verify a change:

1. Load `index.html` in a browser and start a game.
2. Exercise the changed path (e.g. a weapon, boss pattern, difficulty, pause, mute, reduced-motion toggle).
3. Check the browser console for errors.
4. For layout changes, check both desktop and a narrow/touch viewport.

If you add automated tests, document how to run them here.

## Git workflow

- Default working branch for this session: `claude/gifted-tesla-ne4j3p`.
- Commit messages should describe the gameplay or code change in the imperative mood, with a short body when the change touches several systems (the existing history follows this style).
- Do not open pull requests unless explicitly asked.
