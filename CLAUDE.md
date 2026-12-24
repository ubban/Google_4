# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. The entire game is a single self-contained file, `index.html`, with inline CSS and JavaScript. There is no build step, bundler, package manager, or test suite.

Files:

- `index.html` — the full game (markup, styles, and one IIFE-wrapped `<script>` block, roughly lines 422–1669).
- `README.md` — minimal project title only.
- `CLAUDE.md` — this file.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by loading the game in a browser and playing through the affected behavior. For UI or gameplay changes, a Playwright screenshot or short scripted run is a reasonable check.
- Keep the game working as a single static file. Do not introduce a build step, external runtime dependencies, or a module split unless the user asks for it.

## Code layout inside `index.html`

- **Markup** (`<div id="container">` onward): canvas `#gameCanvas`, HUD (`#hud`, with `#score`, `#best`, `#mult`, `#weaponName`, `#weaponLvl`, `#hearts`, `#bombs`), boss bar (`#bossBarWrap`), top buttons (`#muteBtn`, `#motionBtn`, `#pauseBtn`), touch controls (`#touchControls`, `#moveZone`, `#fireBtn`, `#bombBtn`), and the start/pause overlay (`#overlay`, `#startBtn`, difficulty buttons in `#diffRow`).
- **Config constants**: `DIFFICULTIES` (spawn rates, enemy speed and fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes; cycled per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses with colors and HP multipliers), and `BOSS_PATTERNS` (bullet patterns).
- **Persistence**: `localStorage` keys are prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Keep the prefix and keep existing key names stable so saved player data keeps working.
- **Audio**: a Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`, and the `sfx` object). Sound effects are generated, not loaded from files. Respect the mute setting.
- **Rendering**: `drawPlane`, `drawBossShip`, and related draw helpers, called from the main `loop` via `requestAnimationFrame`.
- **Simulation**: `update(dt)` drives movement, spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), collisions (`rectsOverlap`), and scoring (`addScore`, `breakChain`). `updateBoss(dt)` drives boss phases, and `killBoss()` handles stage progression.
- **Weapons and power-ups**: `fireWeapon()` handles the two weapon types, `vulcan` and `laser`, each with levels 1–3. `applyPowerUp(type)` handles `life`, `bomb`, and `weapon` pickups. Collecting a weapon pickup at max level switches weapon type and resets the level to 1.
- **Bombs**: `useBomb()` clears enemy bullets, destroys all regular enemies on screen, and deals a flat 24 damage to the boss. It is triggered by the BOMB button, `X`, or `Shift`.
- **Input**: keyboard (`keys` map; arrows/WASD move, `Space` fires, `X`/`Shift` bomb, `P`/`Esc` pause), mouse (`canvas` mousemove/mousedown), and touch (`joystick*` helpers, `#fireBtn`, `#bombBtn`).
- **Responsive sizing**: `resize()` scales the fixed `BASE_W` × `BASE_H` (480 × 720) logical canvas to the viewport.
- **Accessibility**: `announce()` writes to the `#srLive` live region. A reduced-motion mode disables screen shake, flashes, and pulses. It defaults to the OS `prefers-reduced-motion` setting until the player toggles it.

## Conventions

- Keep the existing style: 2-space indentation, `const`/`let`, plain ES2015+ JavaScript, and no framework.
- Put new tuning values in the existing config constants (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding them in logic.
- Gameplay must work with both keyboard/mouse and touch. If you add a control, wire up both.
- Any new visual effect must respect the reduced-motion setting.
- Any new sound must respect the mute setting.
- Keep the 480 × 720 logical coordinate space in mind when changing positions, sizes, or spawn logic.

## Git

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-fz7biw`). Do not push to other branches without explicit permission.
- Write commit messages that describe the gameplay or code change in the imperative mood.
- Do not open a pull request unless the user asks for one.
