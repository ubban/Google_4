# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a single-file, browser-based, Raiden-style vertical shoot-'em-up. The entire game (HTML, CSS, JavaScript) lives in `index.html`. There is no build step, no bundler, no package manager, no test suite, and no external runtime dependencies.

- `index.html` (~1,670 lines): the whole game.
- `README.md`: a one-line placeholder. It currently contains a stray timestamp line rather than real documentation.
- Git branch for development: `claude/gifted-tesla-edzpjk`.

## Running the game

No build is needed. Open `index.html` directly in a browser, or serve the directory with any static file server (for example `python3 -m http.server`) and visit it. Verify changes by playing in a browser. There are no automated tests or linters to run.

## Code layout inside `index.html`

- **`<style>`** (around lines 10–362): all CSS, including the layout, HUD, overlay, touch controls, and the `.reduced-motion` class.
- **`<body>`** (from around line 363): the `#gameCanvas` canvas, HUD elements (score, best, multiplier, weapon, hearts, bombs, boss bar), the start/pause overlay, touch controls (`#touchControls`, `#moveZone`, `#fireBtn`, `#bombBtn`), and an `aria-live` region (`#srLive`) for screen-reader announcements.
- **`<script>`** (from around line 422): one IIFE with `'use strict'`. Its sections, in order:
  1. DOM references and `STORAGE_*` keys.
  2. `announce()` and adaptive quality (`trackPerf`, `quality` 0–2).
  3. Tuning constants: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (background palettes cycled per stage), `ENEMY_TYPES`, `BOSSES`.
  4. Settings: mute, difficulty, reduced motion (persisted to `localStorage`).
  5. Audio: `ensureAudio()`, `beep()`, `noiseBurst()`, and the `sfx` object. Audio uses the Web Audio API and is created lazily on first user gesture.
  6. HUD helpers and effects: `renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`, `screenShake`, `flashHit`, `flashBomb`.
  7. Input: keyboard (`keys`), touch joystick, fire/bomb buttons, and mouse aiming on the canvas.
  8. Game state: `resetGame()`, the entity arrays (bullets, enemies, enemy bullets, power-ups, explosions), and `player`.
  9. Rendering: `drawPlane`, `drawBossShip`, `drawClouds`, and `draw()`.
  10. Simulation: `update(dt)`, spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), weapons (`fireWeapon`, `applyPowerUp`), boss attack patterns (`BOSS_PATTERNS`, `updateBoss`, `killBoss`), and `loseLife()` / `endGame()`.
  11. Pause and the main loop: `togglePause()`, `loop(now)` (uses `requestAnimationFrame`, clamps `dt` to 50 ms), and the start button handler.

## Game mechanics (for reference when changing balance)

- **Difficulty** (`DIFFICULTIES`): easy, normal (default), hard. Each sets spawn rate, enemy speed, enemy shoot chance, starting lives, starting bombs, and boss HP multiplier.
- **Stages**: every `KILLS_PER_STAGE` (18) kills triggers a boss, spawned 1.2 s later. Beating a boss increments `stage` and advances the theme. Boss list is `BOSSES`; attack patterns are in `BOSS_PATTERNS`.
- **Enemies**: `grunt`, `interceptor` (fast, weaving), `tank` (4 HP, appears from stage 2).
- **Power-ups** (`maybeSpawnPowerUp`, roughly 6% life, 8% bomb, 20% weapon upgrade): `life`, `bomb`, `weapon` (raises weapon level up to 3).
- **Weapons**: `vulcan` (spread shot) and laser (pierce). Level affects spread count and lane count.
- **Bombs** (`X`, `Shift`, or the bomb button; see `useBomb()`): clear all enemy bullets, destroy every on-screen enemy (+5 score each), and deal 24 damage to the boss.
- **Score**: base values per enemy, with a combo multiplier that resets on `breakChain()` (called when the player is hit).
- **Lives and invulnerability**: `loseLife()` grants 1.5 s of invulnerability.

## Controls

- Move: arrow keys or WASD (checked in `update()`), mouse on the canvas, or the touch joystick.
- Fire: Space (hold), or hold the fire button on touch.
- Bomb: `X` or Shift, or the bomb button.
- Pause: `P` or Escape, or the pause button.

## Persistence

All persistence is `localStorage`, under these keys (keep them stable, since they hold players' saved data):

- `skyfighter.bestScore`
- `skyfighter.muted` (`'1'` or `'0'`)
- `skyfighter.difficulty` (`easy` / `normal` / `hard`)
- `skyfighter.reducedMotion` (`'1'` or `'0'`; defaults to the `prefers-reduced-motion` media query if unset)

## Conventions and guidance

- **Keep it a single file.** Add new CSS to `<style>`, markup to `<body>`, and logic inside the existing IIFE. Do not split out modules or add a build step unless the user asks.
- **No dependencies.** Do not add libraries or CDN links without explicit approval.
- **Keep the IIFE scope.** Helpers stay inside the IIFE and are not exposed on `window`.
- **Preserve accessibility hooks.** Keep `announce()` calls for significant events (stage change, game over, lives), the `aria-live` region, keyboard controls, and the reduced-motion path. `flashHit()` and `flashBomb()` return early when `reducedMotion` is set, and `screenShake()` scales magnitude down and caps duration.
- **Preserve performance adaptivity.** Visual effects should scale with `quality`. Keep frame-time-sensitive logic in `update(dt)` and use `dt` rather than fixed per-frame steps for movement.
- **Touch support.** Anything new that needs input should work on touch as well as keyboard and mouse. Touch controls are shown only when `isTouchDevice` is true.
- **Preserve the `localStorage` keys above** unless a migration is intended.
- **Verify in a browser.** After gameplay or rendering changes, open the page and play through at least one stage and a boss, on desktop and in a touch-sized viewport if the change touches input or layout.
- **Scope.** Keep edits minimal and local to the feature being changed. Do not reformat unrelated code.

## Known notes

- `README.md` contains only a placeholder title and a timestamp line. Replace it with real project documentation if the user asks.
- Git history: an initial commit, then the Sky Fighter game commit.
