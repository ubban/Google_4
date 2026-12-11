# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single-page HTML5 canvas game.

- Everything lives in `index.html`: markup, CSS (inline `<style>`), and game logic (inline `<script>`, wrapped in an IIFE).
- There is no build step, bundler, package manager, or test suite. No `package.json`, no lint config, no CI.
- `README.md` is a placeholder with no project description. Don't rely on it for context.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- Since there are no automated tests, verify changes by playing the game in a browser. For desktop, check keyboard controls. For touch, check the on-screen joystick and buttons (or emulate a mobile viewport).
- Check the browser console for errors after any change.

## Code structure (inside `index.html`)

The script is organized in commented sections, roughly in this order:

1. **DOM references and storage keys**: `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` (all `localStorage`, prefixed `skyfighter.`).
2. **Adaptive performance**: `trackPerf` lowers a `quality` level (0 full, 1 medium, 2 low) when frame times stay high, and raises it when they recover.
3. **Tuning tables**: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (sky palettes, one per stage), `ENEMY_TYPES`, `BOSSES`.
4. **Audio**: `ensureAudio`, `beep`, `noiseBurst`, and the `EXPLODE_SFX` map. Audio is generated with the Web Audio API, not audio files.
5. **HUD and effects**: hearts, bombs, combo popups, stage banner, screen shake, hit and bomb flashes.
6. **Input**: keyboard (`keys` map keyed by `e.code`), mouse on the canvas, and touch joystick plus fire/bomb buttons.
7. **Game state**: `resetGame`, drawing helpers (`drawPlane`, `drawBossShip`), spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), and collision (`rectsOverlap`).
8. **Weapons and bombs**: `fireWeapon` (Vulcan and Laser, each with 3 power levels), `useBomb`, `applyPowerUp`.
9. **Boss system**: `BOSS_PATTERNS` (radial, spread, spiral, cross, homing, and similar bullet patterns) driven by `updateBoss`, `killBoss`.
10. **Main loop**: `update(dt)`, `draw()`, `loop(now)`, and the start button handler. The loop runs on `requestAnimationFrame`.

### Game rules to keep in mind

- Score uses a kill-chain multiplier (`addScore`, `breakChain`).
- Lives and bombs depend on difficulty. Bombs clear the screen and damage bosses.
- Each stage ends after `KILLS_PER_STAGE` kills and ends in a boss fight with a health bar. Stage backgrounds cycle through `THEMES`.
- Power-ups raise weapon level, add bombs, or grant an extra life.
- Pause is `P` or `Escape`. Bomb is `X` or `Shift`. Fire is `Space` (or hold the fire button). Movement is arrows or `WASD`.

## Conventions

- **Keep it a single file** unless the user asks to split it. Don't add a build system, framework, or dependencies without asking.
- **Vanilla JS and canvas only.** Match the existing style: `const`/`let`, arrow functions for callbacks, `function` declarations for named helpers, and 2-space indentation.
- **Tuning lives in the tables.** Change balance (speeds, spawn rates, HP, scores) in `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, and `BOSS_PATTERNS` rather than hardcoding numbers in the logic.
- **Time-based updates.** Movement and timers use the `dt` passed to `update`. Keep new logic frame-rate independent.
- **Respect accessibility and input parity.** Keep the reduced-motion option working: `screenShake` scales intensity down to 15% and caps duration, and `flashHit` is skipped entirely. Any new control should work on both keyboard and touch.
- **Persistence is `localStorage` only**, under the `skyfighter.` prefix. Wrap new storage access so the game still runs if storage is unavailable.
- **Mobile first.** The canvas scales with the viewport (`resize`, `BASE_W = 480`, `BASE_H = 720`). Keep the UI usable at phone sizes, and keep `touch-action` and `user-select` settings intact so the game doesn't scroll or select text.
- **No external network calls or third-party assets.** The game is self-contained.

## Working in this repo

- Default development branch: `claude/gifted-tesla-9u5p9z`. Commit and push there unless told otherwise.
- Keep commits focused. The existing history uses descriptive, multi-line commit messages that explain the feature.
- Don't create pull requests unless explicitly asked.
