# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a tiny static web project containing one game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up.

- `index.html` — the entire game: markup, CSS (inline `<style>`), and JavaScript (inline `<script>`, wrapped in one IIFE). ~1,670 lines.
- `README.md` — a one-line title. Currently has no setup or usage docs.

There is no package manager, build step, bundler, test suite, linter, or CI configuration. Do not invent one. Nothing needs to be installed.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- To verify a change, play the game in a browser: start a run, check HUD updates, fire, use a bomb, and reach a boss. The game uses `requestAnimationFrame`, so headless smoke checks need a real browser (Playwright/Chromium works).
- There are no automated tests. Say so explicitly when reporting results instead of claiming the change was tested by a suite.

## Architecture of `index.html`

Layout of the file, top to bottom:

1. **`<style>`** — dark-only UI (`color-scheme: dark`). HUD pills, touch controls, overlay card, boss bar, and `@keyframes` for heart beat, flashes, and shake-related effects.
2. **`<body>`** — `#container` holds the `<canvas id="gameCanvas">`, the HUD (`#hud`), boss bar, combo/stage banners, top-bar buttons (mute, reduced motion, pause), touch controls (`#touchControls`), and the start/pause `#overlay`.
3. **`<script>`** — a single `(function () { 'use strict'; ... })();` block. Everything is private to the IIFE; nothing is exposed on `window`. Keep it that way unless there's a reason to change it.

Within the script, the main sections (in source order) are:

- **DOM refs and constants** — element lookups, `STORAGE_*` keys, `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (one per stage, cycling), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), `BOSSES` (six bosses, `hpMul` scaling).
- **Persistence** — `localStorage` for best score, mute, difficulty, and reduced motion. Every read/write should tolerate the storage being unavailable.
- **Adaptive quality** — `trackPerf(dt)` watches a rolling 45-frame average and steps a `quality` level (0–2) up or down to shed effects on slow devices.
- **Audio** — a WebAudio synth (`beep`, `noiseBurst`, and a `sfx` object of named effects). Audio is created lazily by `ensureAudio()`, which must be called from a user gesture.
- **Rendering helpers** — `drawPlane`, `drawBossShip`, `drawClouds`, and the main `draw()`.
- **Input** — keyboard (`keys[e.code]`), mouse on the canvas, touch joystick on the left (`moveZone`), and FIRE/BOMB buttons on the right.
- **Game state and entities** — `resetGame()` sets up the run from the selected difficulty. Top-level state is in `let` variables (`score`, `lives`, `maxLives`, `running`, `paused`, `gameOver`, and the entity arrays).
- **Spawning and entities** — `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `spawnExplosion`, `rectsOverlap` for collisions.
- **Scoring and combos** — `addScore`, `breakChain`. Multiplier resets on a chain break.
- **Weapons and bombs** — `fireWeapon()` (weapon level from `applyPowerUp`), `useBomb()`.
- **Boss patterns** — `BOSS_PATTERNS` and `fire*` helpers (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`). `updateBoss` drives them; `killBoss` handles the defeat sequence.
- **Main loop** — `update(dt)` (fixed game logic), `draw()`, and `loop(now)` which calls `trackPerf` and schedules the next frame.
- **Lifecycle** — `loseLife`, `endGame`, `togglePause`, and the `startBtn` handler at the bottom that starts the first run.

### Conventions to keep

- Game logic is in `update(dt)` and rendering is in `draw()`. Don't mix them.
- Game coordinates use a fixed logical canvas of `BASE_W = 480` × `BASE_H = 720`, scaled by `resize()` to fit the viewport. Positions in logic should use these units, not CSS pixels.
- New enemy types, bosses, or themes go into the existing constant tables (`ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coded branches.
- Respect the reduced-motion setting (`STORAGE_REDUCED` / `reducedMotionPreferred`) for any new screen shake, flash, or pulse. Use `screenShake` and `flashHit`/`flashBomb` rather than new ad-hoc effects.
- Accessibility: announce important state changes through `announce(text)` (the `#srLive` region). Buttons need `title` and text labels.
- Touch: keep `touch-action: none` and `preventDefault` on game touch handlers. The page is non-scrollable by design (`overflow: hidden`).
- The page must work at phone width and with `viewport-fit=cover` safe-area insets. Don't add horizontal scroll.

## Controls (for reference when testing)

- Mouse: move to steer, click to fire. Keyboard: arrows/WASD to move, Space to fire, X or Shift for bomb, P or Esc to pause.
- Touch: drag left side to fly, tap FIRE, tap BOMB.

## Editing guidelines

- Keep it a single self-contained file unless the user asks for a split. Do not add a build step, framework, or npm dependencies without being asked.
- Make minimal, targeted edits. The file is large; read the relevant section before changing it, and don't reformat unrelated code.
- Don't add external script or font loads without a reason. The game currently has none.
- Storage keys are prefixed `skyfighter.`. Keep existing keys stable so players' saved best score and settings survive.
- If you change game balance (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `KILLS_PER_STAGE`), mention the numbers you changed in your summary.

## Git

- Default development branch for this session: `claude/gifted-tesla-2p2mcl`. Push there with `git push -u origin <branch>`. Do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.
- Commit only when asked, or as part of a task that clearly calls for it.
