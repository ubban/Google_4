# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free web project. Its only game is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single HTML5 canvas page.

- `index.html` — the entire game: markup, CSS (inline `<style>`), and JavaScript (one inline `<script>` wrapped in an IIFE).
- `README.md` — minimal project readme.

There is no package.json, build step, bundler, test suite, or linter. Do not add tooling unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- Verify changes by playing the game in a browser, not only by reading the code. Check at least: desktop keyboard/mouse, and touch controls at a phone-sized viewport.
- Check the browser console for errors after any change.

## Architecture of `index.html`

Layout, top to bottom:

1. `<head>`: meta tags, an inline SVG favicon, and the `<style>` block. The `:root` sets `color-scheme: dark`; the game uses a fixed dark-blue palette.
2. `<body>`: a `#container` holding `<canvas id="gameCanvas">`, a HUD (`#hud`, with hearts, bombs, score, and stage), an overlay card for the title, pause, and game-over screens, and on-screen touch controls (`#fireBtn`, `#bombBtn`).
3. `<script>`: everything lives in one IIFE. Key sections, in order of appearance:
   - **Config constants**: `STORAGE_*` keys, `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`, `BASE_W`/`BASE_H` (the logical 480×720 playfield).
   - **Audio**: `ensureAudio()`, `beep()`, `noiseBurst()`, and the `sfx` table. Audio is created lazily on the first user gesture.
   - **HUD and feedback helpers**: `renderHearts`, `renderBombs`, `flashHit`, `showComboPop`, `showStageBanner`, `screenShake`.
   - **Input**: keyboard (`keydown`/`keyup` on `e.code`), mouse, and touch joystick; `resize()` scales the canvas to fit.
   - **Game state**: `resetGame()` and the `let` state block (`score`, `lives`, `bombCount`, `running`, `paused`, `gameOver`, …).
   - **Rendering**: `drawPlane`, `drawBossShip`, `drawClouds`, and `draw()`.
   - **Simulation**: `update(dt)` (player, bullets, enemies, collisions, power-ups, particles), `spawnEnemy`, `spawnBoss`, `updateBoss`, `killBoss`, `loseLife`, `endGame`, and the boss attack patterns in `BOSS_PATTERNS`.
   - **Main loop**: `loop(now)` drives `update` and `draw` with a delta-time step.

### Game rules to preserve

- Difficulty (`easy` / `normal` / `hard`) sets spawn rates, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier. Changing one difficulty value changes gameplay for that level only, so check all three rows.
- Each stage needs `KILLS_PER_STAGE` kills, then a boss fight with multiple attack patterns and a health bar.
- Weapons: Vulcan and Laser, each with power levels. Bombs clear the screen and damage bosses.
- Power-ups include weapon upgrades, bombs, and extra life. Lives are capped at `maxLives`.
- Score uses a kill-chain multiplier (`addScore`, `breakChain`).
- Controls: mouse or touch to steer; Arrows/WASD to move; Space to fire; X or Shift for a bomb; P or Esc to pause. Keep the on-screen hint (`#controlsHint`) in sync with any control change.

### Persistence

The game stores data in `localStorage` under these keys. Keep the names stable, since changing them erases saved player data:

- `skyfighter.bestScore`
- `skyfighter.muted`
- `skyfighter.difficulty`
- `skyfighter.reducedMotion`

Wrap all `localStorage` access in try/catch. Storage can be blocked in private windows or sandboxed previews, and the game must still run. Note that the initial reads near `let bestScore = …` (around line 517) are not currently wrapped; fix that when touching this code.

### Accessibility and responsiveness

- The in-game reduced-motion toggle (`#motionBtn`) adds `body.reduced-motion`, which disables screen shake, flashes, and pulses via CSS. There is no `prefers-reduced-motion` media query yet. New visual effects that flash or shake must respect the `reduced-motion` class.
- The layout must work on phones: `touch-action: none` on the canvas and body, safe-area insets on the HUD, and no page scrolling.

## Conventions

- Keep the game as a single self-contained `index.html` unless the user asks for a split. Do not add external network dependencies (CDNs, fonts, or APIs).
- Match the existing style: 2-space indent, single quotes in JS, `const` and `let` (no `var`), and small named functions.
- Use `dt` (seconds) for any time-based movement so behavior does not depend on frame rate.
- Put new tunable numbers in the config constants near the top of the script rather than inline.

## Git workflow

- Develop on the branch assigned for the session. Do not push to `main` without explicit permission.
- Commit messages: a short imperative subject line, optionally followed by a body explaining the why.
- Do not create pull requests unless the user asks for one.
