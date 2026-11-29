# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

A single-page HTML5 canvas game, **Sky Fighter** (a Raiden-style vertical shoot-'em-up). The whole game lives in one file, `index.html`: markup, CSS, and one inline `<script>` IIFE. There is no build step, no bundler, no package manager, no test suite, and no external dependencies. `README.md` is a stub.

Open `index.html` directly in a browser to play it.

## Layout

- `index.html` (~1670 lines)
  - Lines ~1–359: `<head>` metadata (viewport, theme color, inline SVG favicon) and the `<style>` block. HUD, overlay card, touch controls, and the vignette/flash effects are styled here.
  - Lines ~361–421: `<body>` markup. Key ids: `#gameCanvas`, `#hud` (score, best, multiplier, weapon, hearts, bombs), `#bossBarWrap`, `#stageBanner`, `#topBar` (mute, reduced-motion, pause), `#touchControls` (joystick, FIRE, BOMB), `#overlay` (start card, difficulty buttons, stats).
  - Lines ~422–1667: the single `<script>` IIFE.
- `README.md`: placeholder, currently contains only a timestamp line.

## Code map inside the script

The script is one IIFE with shared module-level state. Most of it falls into these groups:

- **Config tables** (top of script): `DIFFICULTIES` (spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (sky palettes per stage, cycled), `ENEMY_TYPES` (grunt, interceptor, tank, with `minStage` gating), `BOSSES` (six designs, cycled by stage).
- **Persistence**: `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Every read and write is a bare call today; see "Conventions" below.
- **Audio**: lazily created `AudioContext` (`ensureAudio`), with `beep`, `noiseBurst`, and the `sfx` table. Audio starts only after a user gesture.
- **Input**: keyboard (`keys` map), touch joystick and buttons, and mouse steering/firing on the canvas. Keyboard and mouse input is also handled in `update`.
- **Game state**: `player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`, `boss`, plus scalars (`score`, `lives`, `bombCount`, `stage`, `chain`, `multiplier`, etc.). `resetGame()` initializes all of them.
- **Simulation**: `update(dt)` advances the world. `spawnEnemy`, `spawnBoss`, `updateBoss`, `fireWeapon`, `useBomb`, `applyPowerUp`, `killBoss`, `loseLife`, `endGame`, and the boss pattern helpers (`fireRadial`, `fireAimedSpread`, `fireSpiralBurst`, `fireHomingSeeded`, etc.).
- **Rendering**: `draw()` plus `drawPlane`, `drawBossShip`, `drawClouds`. Drawing is canvas 2D only.
- **Loop**: `loop(now)` runs on `requestAnimationFrame`. `dt` is clamped to 50 ms. `trackPerf` adapts a `quality` level (0 full, 1 medium, 2 low) from a 45-frame average, which reduces `shadowBlur` and particle counts.
- **Responsive scaling**: `resize()` fits a 480×720 logical canvas (`BASE_W`/`BASE_H`) into the window, scale capped at 1.6.

## Running and checking changes

- Run: open `index.html` in a browser (or serve the directory with any static server, e.g. `python3 -m http.server`).
- There are no automated tests or linters. Verify changes by playing: start a game, check the affected system, and test at least one mobile-width viewport if touch or layout code changed.
- Syntax sanity check for the script block (optional, if Node is available). Write the extracted file to a scratch directory, not into the repo:
  ```sh
  sed -n '/<script>/,/<\/script>/p' index.html | sed '1d;$d' > "$SCRATCH/sf.js" && node --check "$SCRATCH/sf.js"
  ```

## Conventions

- Keep the game as a single self-contained HTML file unless the user asks for a restructure. Do not add a build system, framework, or CDN dependency without asking.
- New tunables go in the existing config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than as magic numbers in logic.
- Gameplay values are per-difficulty where they affect balance. Add new knobs to all three `DIFFICULTIES` entries.
- Respect the reduced-motion setting (`reducedMotion`) for any new screen shake, flash, or pulse effect. Gate it the same way the existing `screenShake` and `flashHit` paths do.
- Respect mute (`muted`) for any new sound. Route new sounds through `beep`/`noiseBurst`/`sfx` so the master gain handles it.
- Keep touch and mouse parity: anything the keyboard can do should be reachable on touch, and vice versa.
- Accessibility: announce important state changes through `announce()` (the `#srLive` region). Icon-only buttons need `title` attributes, as the existing ones have.
- Use `const`/`let` and the existing style (2-space indent, single quotes in JS, semicolons).
- Stored values in `localStorage` must be validated on read; the current reads trust the stored type (`Number(...) || 0`, string compares). Don't assume storage is available; wrap new reads and writes in try/catch so private-window or blocked-storage cases don't break the game.

## Git

- Default development branch for this session: `claude/gifted-tesla-pes0bt`. Do not push to other branches without explicit permission.
- Do not open pull requests unless the user asks.
- Commit messages: short imperative summary, then a body describing the change. Match the tone of the existing commit history.
