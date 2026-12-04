# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a single-file browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up. Switch weapons, drop smart bombs, and take down stage bosses.

- `index.html` — the entire game: markup, CSS (inline `<style>`), and JavaScript (inline `<script>`). About 1,670 lines.
- `README.md` — minimal placeholder.

There is no build step, no package manager, no bundler, and no test suite. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000/`.

## Verifying changes

There are no automated tests or linters configured. To verify a change:

1. Load `index.html` in a browser and check the browser console for errors.
2. Exercise the affected path (start a game, fire, use a bomb, pause, lose a life, reach a boss, game over) on both desktop and a narrow/mobile viewport.
3. Check that touch controls (move zone, FIRE, BOMB) still work if input code was touched.

## Code layout (`index.html`)

- **Head**: meta tags (viewport disables user scaling; `theme-color` `#0b1d3a`), an inline SVG favicon, and the inline stylesheet.
- **Styles**: dark color scheme. HUD (`#hud`, `.stat`, hearts, bombs, weapon/multiplier readouts), boss bar (`#bossBarWrap`), overlays, touch controls, and `@keyframes` (`heartBeat`, etc.). Sizes use `clamp()` and `vw` so the HUD fits phones.
- **Body markup**: `#container` holds the `<canvas id="gameCanvas">`, the vignette and flash layers, the HUD, the boss bar, combo/stage banners, the top bar (mute, reduced-motion, pause buttons), a screen-reader live region (`#srLive`), touch controls (`#moveZone`, joystick, `#fireBtn`, `#bombBtn`), and `#overlay` (start/title/game-over screens with `#controlsHint`).
- **Script** (single IIFE-style block, no modules):
  - Persistent settings constants (`STORAGE_*`) and their load/save code.
  - Tuning tables: `DIFFICULTIES`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`, and `KILLS_PER_STAGE` (18).
  - Audio: lazily created via `ensureAudio()`; sound effects are synthesized with `beep()` and `noiseBurst()`, with `sfx.*` helpers. Respects the mute flag.
  - Input: keyboard (`keys` map, `keydown`/`keyup` on `window`), mouse on the canvas, and touch joystick/buttons.
  - Game state and loop: `resetGame()`, `update(dt)`, `draw()`, and `loop(now)` driven by `requestAnimationFrame`. Sizing is handled by `resize()` against a `BASE_W` × `BASE_H` (480 × 720) logical resolution.
  - Gameplay: `spawnEnemy`, `spawnBoss`, `fireWeapon`, `useBomb`, `applyPowerUp`, `addScore`/combo (`breakChain`), `loseLife`, `killBoss`, `endGame`, `togglePause`.
  - Rendering: `drawPlane`, `drawBossShip`, `drawClouds`, `spawnExplosion`, screen shake, and HUD helpers (`renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`).
  - Accessibility: `announce()` writes to `#srLive`; a reduced-motion toggle suppresses shake, flash, and pulse effects.
  - Performance: `trackPerf(dt)` tracks frame timing.

## Game facts worth keeping in mind

- **Difficulty** (`DIFFICULTIES`): `easy`, `normal` (default), `hard`. Each sets spawn rates, enemy shooting chance, starting lives (4/3/3), starting bombs (3/2/2), and a boss HP multiplier (0.8/1.0/1.3).
- **Enemies**: `grunt` (1 HP), `interceptor` (fast, weaving, 1 HP), `tank` (4 HP, from stage 2).
- **Bosses**: six entries in `BOSSES`, each with its own colors, HP multiplier, and attack pattern set in `BOSS_PATTERNS`.
- **Stages**: a boss warning appears after `KILLS_PER_STAGE` (18) kills; defeating the boss enters the next stage. The sky palette cycles through `THEMES` by stage number.
- **Controls**: Mouse move steers, click fires. Arrows/WASD move. Space fires. X or Shift uses a bomb. P or Esc pauses. Touch: drag left to fly, tap FIRE, tap BOMB.
- **Persistence**: `localStorage` keys `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Reads and writes are not wrapped in try/catch; if you change this, consider private-mode/blocked-storage failures.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not introduce a framework, build tool, or external dependency without a request.
- Match the existing style: 2-space indentation, `const` for tuning tables, `camelCase` for functions and variables, `UPPER_SNAKE_CASE` for constants and storage keys.
- Gameplay tuning belongs in the constant tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coded numbers in update logic when practical.
- New UI text should be exposed to assistive tech through `announce()` where it conveys game state.
- Keep the game playable on phones: preserve the `touch-action: none` on the canvas and controls, and the viewport meta settings.
- Canvas drawing uses the logical 480 × 720 space; do not assume the physical canvas size.

## Git

- Development branch for this session: `claude/gifted-tesla-67589e`. Push there with `git push -u origin <branch>`.
- Do not open a pull request unless the user asks for one.
