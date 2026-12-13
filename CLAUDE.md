# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a small, dependency-free browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up.

- The entire game is a single file, `index.html` (~1,670 lines): inline CSS in `<style>`, markup, and one inline `<script>` wrapped in an IIFE.
- Rendering is a 2D `<canvas id="gameCanvas">`. The logical play field is `BASE_W = 480` x `BASE_H = 720`, scaled by `resize()`.
- `README.md` is a stub. There is no build step, package manager, bundler, test suite, or linter.

## Running and testing

- No build. Open `index.html` directly in a browser, or serve the folder with any static server (for example `python3 -m http.server`).
- There are no automated tests. Verify changes by playing the game in a browser, ideally at both desktop and phone-sized viewports, and checking the console for errors.
- Keep it that way unless the user asks for tooling. Do not add `package.json`, a build system, or external dependencies without asking.

## Code structure (inside `index.html`)

The script is organized by section. Keep new code in the matching section.

| Area | Key identifiers |
| --- | --- |
| Persistence keys | `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` (all `localStorage`, prefixed `skyfighter.`) |
| Difficulty | `DIFFICULTIES` (easy / normal / hard): spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier |
| Stage progression | `KILLS_PER_STAGE` (18), `THEMES` (six sky palettes that cycle per stage), `BOSSES` (six bosses, cycled) |
| Enemies | `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), `tank` (4 HP, from stage 2) |
| Audio | `ensureAudio()`, `beep()`, `noiseBurst()`, `sfx.*`. Audio is synthesized with the Web Audio API; there are no audio files. |
| Input | Keyboard (`keys`), touch joystick and buttons (`joystickStart`, `fireBtn`, `bombBtn`), mouse (`canvasPointFromEvent`) |
| Game state | `resetGame()`, `update(dt)`, `loseLife()`, `endGame()`, `togglePause()` |
| Weapons and power-ups | `fireWeapon()`, `applyPowerUp()` (`life`, `bomb`, `weapon`), `useBomb()`, `breakChain()` |
| Bosses | `spawnBoss()`, `BOSS_PATTERNS` (radial, spread, spiral, cross, homing, double ring), `updateBoss()`, `killBoss()` |
| Rendering | `draw()`, `drawPlane()`, `drawBossShip()`, `drawClouds()`, plus HUD helpers (`renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`) |
| Loop | `loop(now)` drives `update(dt)` and `draw()` via `requestAnimationFrame`. `trackPerf(dt)` tracks frame timing. |

## Controls (keep the in-game hint in sync)

The hint lives in `#controlsHint`. If you change controls, update it.

- Mouse: move to steer, click to fire. Keyboard: arrows or WASD to move, Space to fire, X or Shift for a bomb, P or Esc to pause.
- Touch: drag the left zone to fly, tap FIRE, tap BOMB.

## Conventions

- **Single file.** Keep HTML, CSS, and JS in `index.html` unless the user asks for a split.
- **Vanilla JS only.** No frameworks, libraries, or CDN scripts. Use `const` and `let`, arrow functions where they already appear, and the existing naming style (camelCase functions, UPPER_SNAKE constants).
- **Persistence.** Store state under `skyfighter.*` keys in `localStorage`. Wrap storage access so the game still runs if storage is unavailable, as the current code does for reads that fall back to defaults.
- **Accessibility.** Respect the reduced-motion setting (`reducedMotion`). Announce important events through the existing `announce()` live region.
- **Frame-rate independence.** Game logic uses the `dt` passed to `update(dt)`. Do not hard-code per-frame step sizes.
- **Mobile first.** The viewport is locked (`user-scalable=no`). Test touch controls when changing input or layout, and keep the HUD readable on small screens.
- **Balance changes** belong in the `DIFFICULTIES`, `ENEMY_TYPES`, or `BOSSES` tables, not scattered through the logic.

## Git workflow

- Develop on the branch assigned to the session (currently `claude/gifted-tesla-20sxq6`). Do not push to `main` without explicit permission.
- Do not open a pull request unless the user asks for one.
- Commit messages: imperative subject line, optional bullet-point body describing what changed and why.
