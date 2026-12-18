# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only real content is **Sky Fighter**, a
Raiden-style vertical shoot-em-up written as a single-page HTML5 canvas game.

| File         | Purpose                                                          |
|--------------|------------------------------------------------------------------|
| `index.html` | The entire game: markup, CSS (`<style>`), and JavaScript (`<script>`) in one file (~1,670 lines). |
| `README.md`  | Minimal project readme (currently just a title).                 |

There is no build system, package manifest, test suite, linter, or CI config.
Nothing needs to be installed. Open `index.html` directly in a browser to play.

## Repository layout and conventions

- **Single-file app.** Keep the game self-contained in `index.html`. Do not split out
  CSS/JS files or add a bundler unless the user asks for it.
- **No dependencies.** The game uses only browser APIs (Canvas 2D, Web Audio,
  `localStorage`, `matchMedia`, Pointer/Touch/Keyboard events). Do not add libraries
  or CDN links without explicit approval.
- **Vanilla JS, ES2015+.** Code runs inside one IIFE with `'use strict'`. Keep that
  wrapper; avoid leaking globals.
- **Naming.** Constants that are configuration tables use `UPPER_SNAKE_CASE`
  (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`, `THEMES`, `KILLS_PER_STAGE`).
  Storage keys are `STORAGE_*` and namespaced as `skyfighter.<name>`.
- **Section comments.** Major areas are marked with `// ---------- Name ----------`
  banners. Follow that style when adding a new area.

## Game architecture (inside `index.html`)

Roughly in file order:

1. **CSS** (`<style>`, ~lines 10–360): HUD pills, hearts and bomb icons, glassmorphic
   overlay card, touch controls, reduced-motion and low-quality styling.
2. **Markup** (~lines 360–420): canvas `#gameCanvas`, overlay, HUD, touch controls.
3. **Script** (`<script>`, starts ~line 422):
   - DOM lookups at the top (`const xxxEl = document.getElementById(...)`).
   - Persistence: best score, mute, difficulty, and reduced-motion are stored in
     `localStorage` under `skyfighter.*` keys. Any new persisted setting should follow
     the same pattern.
   - Adaptive quality (`trackPerf`): averages frame times and steps `quality` between
     0 (full), 1 (medium), and 2 (low).
   - Tuning tables: `DIFFICULTIES`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`,
     `BOSSES` (name, palette, HP multiplier).
   - Audio: lazily created via `ensureAudio()`; `beep()` and `noiseBurst()` are the
     synth primitives. Respect the `muted` flag.
   - Input: keyboard (`keys[e.code]`), touch joystick plus fire/bomb buttons, and
     pointer/canvas position. Pause is `P` or `Escape`; bomb is `X` or `Shift`.
   - Game state and logic: `resetGame()`, `update(dt)`, `spawnEnemy()`, `spawnBoss()`,
     `fireWeapon()`, `useBomb()`, `applyPowerUp()`, `addScore()` / `breakChain()` for
     the kill-chain multiplier, `loseLife()`, `endGame()`, `togglePause()`.
   - Boss fights: `BOSS_PATTERNS` is an array of bullet-pattern functions
     (`fireRadial`, `fireAimedSpread`, `fireCross`, `fireHomingSeeded`, etc.) used by
     `updateBoss(dt)`. `killBoss()` advances the stage.
   - Rendering: `draw()` runs every frame after `update()`. `drawPlane`, `drawBossShip`,
     `drawClouds` do the actual canvas work.
   - Main loop: `loop(now)` clamps `dt` to 50 ms, runs `trackPerf`, then `update` and
     `draw` only while `running && !paused`.

### Game rules worth knowing

- After `KILLS_PER_STAGE` (18) kills in a stage, a boss warning fires and the boss
  spawns. Defeating the boss (`killBoss()`) increments `stage`. The stage number
  selects the theme and which enemy types are eligible (`minStage`).
- Lives and bombs depend on difficulty (`easy`, `normal`, `hard`).
- Score is multiplied by the kill-chain multiplier (`addScore` / `breakChain`).
- Best score is saved to `localStorage` when a game ends.

## Working in this codebase

- **Edit in place.** Prefer small, targeted edits to `index.html`. Preserve existing
  naming, comment banners, and the IIFE structure.
- **Test by running the game.** There is no automated test suite. To check a change,
  open `index.html` in a browser (or serve the folder with any static server) and play
  through start, pause, a stage transition, a boss fight, and game over. For
  browser-level checks, use the `run` skill or Playwright.
- **Check both input paths.** Any gameplay change that affects controls should be
  verified for keyboard and for touch (`touchControls` shows on touch devices).
- **Check both motion settings.** Visual effects should still respect
  `reducedMotion` (screen shake, flashes, pulses).
- **Mind performance.** The game runs on `requestAnimationFrame`. Avoid per-frame
  allocations in hot paths, and respect the `quality` level when adding particles or
  effects.
- **Keep the HUD accessible.** Announcements go through `announce()` into the
  `srLive` live region.

## Git and delivery

- Default development branch for this session: `claude/gifted-tesla-sdj8zk`.
  Commit and push there. Do not push to other branches without explicit permission.
- Write clear commit messages that describe the gameplay or UI change.
- Do not open a pull request unless the user explicitly asks for one.
- Do not commit secrets or local settings files.

## Things to avoid

- Do not add a framework, build step, or package manager without being asked.
- Do not split `index.html` into multiple files without being asked.
- Do not remove or rename the `skyfighter.*` `localStorage` keys. Doing so would
  silently reset players' saved best score, mute, difficulty, and motion preferences.
