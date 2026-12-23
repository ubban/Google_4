# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up built as a
single-file HTML5 canvas game. There is no build step, no package manager, and no
test suite.

- `index.html` — the entire game: markup, CSS (`<style>`), and JavaScript (`<script>`).
- `README.md` — minimal placeholder; no usage docs yet.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static
  server (e.g. `python3 -m http.server`) and visit it.
- There are no npm scripts, linters, or automated tests. Verify changes by playing
  the game in a browser, ideally at both desktop and mobile viewport sizes.
- For a quick syntax check of the inline script, extract the `<script>` block and
  run it through `node --check` (it is a single IIFE wrapped in `'use strict'`).

## Architecture of `index.html`

The file is organized top to bottom as:

1. **`<style>`** — layout, HUD pills, overlay card, touch controls, and animations.
   Mobile layout relies on `viewport-fit=cover` and touch-control zones.
2. **`<body>` markup** — `#container` holds the `<canvas id="gameCanvas">`, the HUD
   (`#hud`: score, best, multiplier, weapon, hearts, bombs), the boss bar
   (`#bossBarWrap`), transient popups (`#comboPop`, `#stageBanner`), top-bar buttons
   (mute, reduced motion, pause), a screen-reader live region (`#srLive`), touch
   controls (`#touchControls`), and the start/pause overlay (`#overlay`).
3. **`<script>`** — one IIFE containing all game logic. Major sections, in order:
   - **DOM refs and constants**: `STORAGE_*` keys, `DIFFICULTIES`, `KILLS_PER_STAGE`,
     `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank),
     `BOSSES` (six bosses with colors and HP multipliers).
   - **Persistence**: best score, mute, difficulty, and reduced-motion preference are
     stored in `localStorage` under the `skyfighter.*` prefix.
   - **Audio**: a lazily created `AudioContext` (`ensureAudio`), with `beep` and
     `noiseBurst` helpers feeding an `sfx` object. Audio starts only after a user
     gesture.
   - **Input**: keyboard (`keys` map), a virtual joystick for touch, FIRE/BOMB buttons,
     and mouse steering/firing on the canvas.
   - **Game state and lifecycle**: `resetGame`, `update(dt)`, `draw()`, `loop(now)`
     (driven by `requestAnimationFrame`, with `dt` clamped to 0.05 s), `loseLife`,
     `endGame`, `togglePause`.
   - **Weapons and bombs**: `fireWeapon` (Vulcan/Laser with 3 power levels),
     `useBomb` (limited smart bombs that clear the screen and damage bosses),
     `applyPowerUp` (weapon level, bomb, extra life).
   - **Spawning and waves**: `spawnEnemy`, `maybeSpawnPowerUp`, stages advance after
     `KILLS_PER_STAGE` kills, and `spawnBoss` runs the stage boss.
   - **Bosses**: `BOSS_PATTERNS` is an array of per-boss attack pattern lists built from
     helpers (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`,
     `fireCross`, `fireHomingSeeded`, `fireDoubleRing`). `updateBoss` handles entry,
     attack timing, and cycling through `patternIndex`; `killBoss` handles defeat.
   - **Scoring**: `addScore` applies a kill-chain multiplier; `breakChain` resets it.
   - **Rendering**: `drawPlane`, `drawBossShip`, `drawClouds` (parallax layers), and
     `draw()`. Visual effects include screen shake, hit flash, and a low-health
     vignette pulse. Reduced motion disables shake, flash, and pulse.
   - **Adaptive quality**: `trackPerf` averages the last 45 frame times and steps a
     `quality` level (0 full, 1 medium, 2 low) up or down to keep the frame rate
     stable. The level scales bullet counts and shadow glow, so new effects should
     respect it.
   - **Accessibility**: `announce()` writes to the `#srLive` region for key events
     (lives, stage changes, boss defeat, reduced-motion toggle).

### Conventions in this file

- Everything lives in one IIFE; do not add top-level globals.
- Fixed logical resolution: `BASE_W = 480`, `BASE_H = 720`. `resize()` scales the
  canvas to fit the viewport. Game coordinates should use these base units.
- Time-based motion uses `dt` (seconds). Do not tie movement to frame count.
- Persisted settings use the `skyfighter.` key prefix. Keep new keys under it.
- Difficulty tuning lives in `DIFFICULTIES`; enemy and boss stats live in
  `ENEMY_TYPES` and `BOSSES`. Prefer adding data there over hard-coding numbers in logic.
- User-facing state changes should call `announce()` so screen readers get updates.

## Git workflow

- Development branch for this work: `claude/gifted-tesla-idhucs`. Push there with
  `git push -u origin claude/gifted-tesla-idhucs`.
- Commit history uses short, imperative subject lines describing the feature or change.
- Do not open pull requests unless explicitly asked.

## Things to watch for

- Keep the game playable with touch and keyboard; changes to input handling should be
  tested on both.
- The file is large (~58 KB). When editing, prefer targeted replacements over
  rewriting whole sections, and re-check that `</script>` and `</style>` remain intact.
- Audio creation must stay behind a user gesture to satisfy browser autoplay policies.
