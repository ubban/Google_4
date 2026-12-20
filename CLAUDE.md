# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single-page HTML5 canvas game.

- `index.html` — the entire game: markup, inline CSS, and one inline `<script>` (an IIFE). There is no build step, bundler, package manager, or test suite.
- `README.md` — minimal project stub.

To run the game, open `index.html` in a browser (or serve the directory with any static file server). There are no install or build commands.

## Repository conventions

- Keep the game as a self-contained static page. Do not add a build system, framework, or external runtime dependencies unless the user asks for them.
- Keep CSS and JavaScript inline in `index.html` unless the user asks to split files.
- Prefer small, targeted edits to the existing code over restructuring the IIFE.
- Work on the development branch specified for this session. Do not push to other branches without explicit permission. Do not open a pull request unless the user asks for one.

## Code structure in `index.html`

The script is wrapped in an IIFE and is organized roughly as follows:

- **Config constants** — `DIFFICULTIES` (spawn rates, enemy speed and fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six boss designs).
- **Persistence** — `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Every read and write should tolerate storage being unavailable.
- **Audio** — synthesized sound effects via the Web Audio API (`ensureAudio`, `beep`, `noiseBurst`, the `sfx` table). Audio starts only after a user gesture.
- **Input** — keyboard (arrows/WASD to move, Space to fire, X or Shift for a smart bomb, P or Escape to pause), mouse/pointer, and a touch joystick for mobile.
- **Game state** — `resetGame()` initializes `player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`, and `boss`.
- **Update/draw loop** — `update(dt)` advances the simulation, `draw()` renders the frame, and `loop(now)` drives both with a delta-time step.
- **Bosses** — `BOSS_PATTERNS` holds the bullet-pattern functions; `updateBoss` and `killBoss` manage the fight.

## Gameplay rules to preserve

- Power-ups: `life`, `bomb`, and `weapon`. Weapon power-ups raise the weapon level up to 3, then toggle between `vulcan` and `laser`.
- Smart bombs (`useBomb`) clear enemy bullets and enemies on screen and deal 24 damage to the boss.
- Score uses a kill-chain multiplier that resets via `breakChain()`.
- A boss spawns once `stageKills` reaches `KILLS_PER_STAGE` (18).

## Working style

- Test changes by loading `index.html` in a browser, ideally with Playwright (Chromium is preinstalled in the cloud environment). Check desktop and phone-width viewports, and confirm the HUD still fits.
- Keep the mobile layout working: the canvas scales to the viewport and touch controls must stay usable.
- Honor the reduced-motion setting when adding or changing screen effects (shake, flashes, pulses).
- Do not add analytics, network calls, or third-party assets.
