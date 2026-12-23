# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single HTML5 canvas page.

- `index.html` — the entire game: markup, CSS (inline `<style>`), and JavaScript (one IIFE inside an inline `<script>`). About 1,670 lines.
- `README.md` — minimal placeholder.

There is no build step, no package manager, no bundler, and no test suite. Open `index.html` in a browser to run it.

## Running and verifying

- Run locally: open `index.html` directly, or serve the folder with any static server (for example `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by loading the page in a browser and playing through the affected behavior. Check the browser console for errors.
- For mobile-layout changes, test with touch emulation. The game uses a joystick zone (left) and fire/bomb buttons (right), shown on touch devices.

## Code structure (`index.html`)

Everything lives in one IIFE. Major sections, in file order:

1. **Head / CSS** — dark theme, HUD pills (`#hud`), vignette and hit-flash overlays, touch controls, overlay card.
2. **DOM** — `<canvas id="gameCanvas">`, HUD elements (`#score`, `#best`, `#hearts`, `#bombs`, `#weaponStat`, `#multStat`, `#bossBarWrap`), overlay (`#overlay`, `#startBtn`, `#diffRow`), controls (`#pauseBtn`, `#muteBtn`, `#motionBtn`, `#bombBtn`, `#fireBtn`).
3. **Constants** — `DIFFICULTIES` (easy/normal/hard: spawn rate, enemy speed, shot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six stage skies), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled by stage).
4. **Persistence** — `localStorage` keys prefixed `skyfighter.`: `bestScore`, `muted`, `difficulty`, `reducedMotion`. Keep the prefix and names stable; changing them resets player data.
5. **Audio** — Web Audio synthesized sound effects (`beep`, `noiseBurst`, `sfx.*`). Audio is created lazily by `ensureAudio()`, which must run from a user gesture.
6. **Input** — keyboard (`keys[e.code]`), touch joystick, touch/mouse fire and bomb, mouse aim on the canvas. Keys: arrows/WASD move, Space fires, X/Shift bombs, P/Escape pauses.
7. **Game state and logic** — `resetGame`, `update(dt)`, `spawnEnemy`, `spawnBoss`, `applyPowerUp`, `fireWeapon`, `useBomb`, `loseLife`, `endGame`, `togglePause`. Boss attacks are defined in `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring).
8. **Rendering** — `draw()` and helpers (`drawPlane`, `drawBossShip`, `drawClouds`). Parallax clouds and sun glow are drawn per theme.
9. **Loop and startup** — `loop(now)` runs a variable-`dt` update/draw cycle (`dt` capped at 50 ms) and pauses updates while `paused`. `resize()` scales the canvas to a fixed 480×720 logical resolution. `trackPerf()` adjusts an adaptive `quality` level (0 full, 1 medium, 2 low) based on frame times.

## Conventions

- Keep the game in a single self-contained `index.html` unless the user asks for a split. Do not add a build system or dependencies without asking.
- Use the existing style: `const` for tuning tables, `camelCase` for functions and variables, `UPPER_SNAKE_CASE` for constants and storage keys.
- Gameplay tuning belongs in the constant tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`), not hard-coded in the update loop.
- Respect the `reducedMotion` setting when adding screen shake, flashes, or particle effects.
- Keep all game-visible text announced through `announce()` or `#srLive` when it matters for screen readers.
- Preserve mute and pause behavior: new sounds should go through the `sfx`/`beep` helpers so they respect `muted`, and new timers should stop while paused.

## Git

- Development branch for this session: `claude/gifted-tesla-c8a6o4`. Commit and push there; do not push to other branches without permission.
- Do not create pull requests unless the user asks.
