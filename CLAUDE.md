# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser on a single HTML5 canvas.

- `index.html` is the entire game: markup, CSS, and JavaScript in one file (~1,670 lines).
- `README.md` is a short placeholder.
- There is no build step, package manager, test suite, or linter. Open `index.html` directly in a browser to run the game.

## Layout of `index.html`

| Section | Approx. lines | Contents |
| --- | --- | --- |
| `<head>` / `<style>` | 1–359 | Metadata, all CSS (HUD, overlay, touch controls, reduced-motion styles) |
| Body markup | 361–420 | `#container`, `#gameCanvas`, HUD, boss bar, top bar, touch controls, start/pause/game-over `#overlay` |
| Script | 422–1667 | One IIFE (`'use strict'`) containing all game logic |

Key script areas, in file order:

- **Setup and persistence** (~423–527): DOM references, `localStorage` keys (`skyfighter.bestScore`, `.muted`, `.difficulty`, `.reducedMotion`).
- **Config tables** (~485–515): `DIFFICULTIES`, `KILLS_PER_STAGE` (18), `THEMES` (6 sky palettes, cycled by stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (6 boss designs).
- **Audio** (~545–680): lazy `AudioContext` via `ensureAudio()`, synthesized `beep()` and `noiseBurst()`. There are no audio files.
- **Input** (~769–840): keyboard (`keys[e.code]`), mouse, and touch joystick/buttons.
- **Game state** (~875–910): `resetGame()` builds the `player`, enemies, bullets, power-ups, and score.
- **Spawning and combat** (~1022–1150): `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `fireWeapon`, `useBomb`.
- **Update** (~1148–1303): per-frame simulation, collisions, stage progression.
- **Power-ups** (~1304–1323): `applyPowerUp` handles `life`, `bomb`, and `weapon`.
- **Boss patterns** (~1324–1410): `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring), driven by `updateBoss`.
- **Lifecycle** (~1441–1507): `killBoss`, `loseLife`, `endGame`, `togglePause`.
- **Rendering** (~1507–1640): `draw()`, `drawPlane`, `drawBossShip`, `drawClouds`. A `quality` level (0–2) reduces effects when frame time is high.
- **Loop** (~1640–1665): `requestAnimationFrame` loop with `dt` and `trackPerf`.

## Game mechanics

- **Stages:** the player clears a stage by getting `KILLS_PER_STAGE` (18) kills. A boss then spawns and the next stage begins after it is defeated. Each stage changes the theme and boss.
- **Enemies:** grunt (1 HP), interceptor (fast, weaves), tank (4 HP, from stage 2).
- **Weapons:** `vulcan` and `laser`, switched by weapon power-ups. Fire delay is 0.15 s for vulcan and 0.1 s for laser.
- **Bombs:** a limited supply per difficulty. `useBomb()` clears all enemies and enemy bullets, awards small points per enemy, and deals 24 damage to the boss.
- **Difficulty:** `easy`, `normal` (default), `hard`. These set spawn rate, enemy fire chance, lives, bombs, and boss HP multiplier.
- **Scoring:** `addScore()` builds a chain on each kill. The multiplier is `1 + min(9, floor(chain / 5))`. The chain has a 2.2 s timer, and `breakChain()` resets it immediately. The best score is saved to `localStorage`.

## Controls

- **Keyboard:** arrows/WASD to move, Space to fire, X or Shift for bomb, P or Esc to pause.
- **Mouse:** move to steer, click to fire.
- **Touch:** drag on the left zone for the joystick, tap FIRE, tap BOMB.

## Conventions

- Keep the game in a single self-contained file unless the user asks for a split. Do not add a build system or dependencies without asking.
- The script runs inside one IIFE. Don't add globals. Expose anything new through the existing function structure.
- Use the existing `STORAGE_*` constants for `localStorage` keys. Don't hard-code new key strings.
- Respect the reduced-motion setting. Screen shake, flashes, and pulses should go through `screenShake()`, `flashHit()`, and related helpers, which check `reducedMotion`.
- Keep the `aria-live` region (`#srLive`, via `announce()`) updated for significant events such as stage changes and game over.
- Preserve the existing 2-space indentation and the style of the surrounding code.
- Canvas coordinates use `BASE_W` × `BASE_H` (480 × 720) as the logical size. `resize()` scales it to the viewport.

## Working on this repo

- To test a change, open `index.html` in a browser, or use the Playwright setup available in the environment. There is no automated test suite yet.
- Check the browser console for errors after changes, since there are no linters to catch them.
- Test on desktop and touch-sized viewports when changing input or layout code.
- Development branch for this session: `claude/gifted-tesla-6y8233`. Do not push to other branches without permission.
- Do not open pull requests unless the user asks for one.
