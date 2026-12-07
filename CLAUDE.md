# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free browser game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The entire game lives in a single self-contained file, `index.html` (inline `<style>` and one inline `<script>`, drawn on a `<canvas>`). There is no build step, no package manager, no bundler, no test suite, and no external network requests.

Files:

- `index.html` – the whole game (markup, CSS, and JS).
- `README.md` – minimal project title.
- `CLAUDE.md` – this file.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`) and visit it. Nothing needs to be installed.

## Architecture of `index.html`

The script is one IIFE (`(function () { 'use strict'; ... })();`). Within it, roughly in order:

1. **DOM references** – `const xEl = document.getElementById(...)` for HUD, overlay, touch controls, and buttons. Keep these at the top of the IIFE.
2. **Storage keys** – `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`, all accessed via `localStorage`.
3. **Adaptive performance** – `trackPerf(dt)` sets a `quality` level (0 full / 1 medium / 2 low) from a rolling frame-time average.
4. **Config tables** – `DIFFICULTIES` (spawn rates, enemy speed/shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt / interceptor / tank), and `BOSSES` (six bosses cycled by stage).
5. **Audio** – `ensureAudio()`, `beep()`, `noiseBurst()`, and an `sfx` object built on the Web Audio API. Audio is created lazily on the first user gesture.
6. **Game state and logic** – `resetGame()`, `spawnEnemy()`, `spawnBoss()`, `update(dt)`, `fireWeapon()`, `useBomb()`, `applyPowerUp()`, `updateBoss(dt)`, `killBoss()`, `loseLife()`, `endGame()`, `togglePause()`.
7. **Boss attack patterns** – `BOSS_PATTERNS` (an array of functions such as `fireRadial`, `fireAimedSpread`, `fireSpiralBurst`, `fireHomingSeeded`).
8. **Rendering** – `draw()`, `drawPlane()`, `drawBossShip()`, `drawClouds()`. Rendering is pure canvas 2D drawing.
9. **Main loop** – `loop(now)` clamps `dt` to 50 ms, runs `update` and `draw` only when `running && !paused`, and re-schedules via `requestAnimationFrame`.
10. **Input wiring** – keyboard (`keydown`/`keyup`), mouse on the canvas, and touch controls (joystick, FIRE, BOMB buttons).

### Controls (keep in sync with the on-screen hint)

- Mouse: move to steer, click to fire.
- Arrows / WASD: move. Space or held fire: shoot.
- X or Shift: smart bomb. P or Esc: pause.
- Touch: drag the left zone to fly, tap FIRE, tap BOMB.

The on-screen hint is `#controlsHint` in the markup. If you change a binding, update that hint too.

### Game mechanics worth knowing

- Weapons: `vulcan` and `laser`, each with levels 1–3. A weapon power-up raises the level; past level 3 it toggles the weapon and resets the level to 1.
- Power-ups: `life`, `bomb`, and `weapon`.
- Lives, bombs, and the score multiplier are shown in the HUD (`#hearts`, `#bombs`, `#mult`).
- Each stage ends with a boss once `KILLS_PER_STAGE` kills are reached. Defeating the boss advances `stage` and the theme in `THEMES` (indexed by `(stage - 1) % THEMES.length`).
- Bosses cycle through `BOSSES`, show a health bar (`#bossBarWrap`), and attack using the patterns in `BOSS_PATTERNS`.

## Conventions

- **Single-file constraint.** Keep the game in `index.html`. Do not introduce a build tool, package manager, or external script/style dependency unless the user explicitly asks for it.
- **No external network calls.** Do not add CDN links or fetches.
- **Style to match the file.** Two-space indentation, single quotes in JS, `const`/`let` (no `var`), arrow functions for callbacks, and the existing `// ---------- Section ----------` comment banners.
- **Accessibility.** Respect `prefers-reduced-motion` (via the `reducedMotion` flag and the `reduced-motion` body class). Announce important state changes through `announce()`, which writes to the `srLive` live region.
- **Mobile first.** The layout must work at phone widths with `touch-action: none` on the game surface. Test touch-related changes at small viewports.
- **Keep the `'use strict'` IIFE.** Do not leak globals; expose nothing on `window` unless required.
- **Persist only through the existing storage keys** so saved best score, mute, difficulty, and motion preferences keep working.

## Making changes

- Read the relevant section of `index.html` before editing; most logic is in one long IIFE, so search with `grep -n` for function names instead of reading the whole file.
- When tuning gameplay, change the values in `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, or `BOSS_PATTERNS` rather than hard-coding numbers in the update loop.
- Verify changes by loading the page in a browser and playing through the affected path (start, fire, bomb, pause, game over, and a stage/boss transition if relevant). There are no automated tests.
- Keep commits focused. Commit messages should describe the gameplay or UI change in the imperative mood.
