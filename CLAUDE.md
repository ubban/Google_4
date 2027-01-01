# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs entirely in the browser. The whole game is a single self-contained file, `index.html`, containing inline CSS, markup, and one inline `<script>`. There are no external dependencies, no bundler, no package manager, and no build step.

Other files:
- `README.md`: a one-line placeholder. It is not documentation.
- `.git/`: the repository metadata.

## Running and testing

- **Run:** open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- **Build:** none. Edit `index.html` and reload.
- **Tests:** none exist. Verify changes by playing the game in a browser. For automated checks, Playwright is available in the cloud environment (see the environment notes), and a headless Chromium can load the page and exercise the canvas.
- **Lint:** none configured.

## Code layout (`index.html`)

| Region | Approx. lines | Contents |
|---|---|---|
| `<head>` | 1–9 | Meta tags, `theme-color`, `<title>Sky Fighter</title>` |
| `<style>` | 10–362 | All CSS, including HUD, overlay, touch controls, and the `reduced-motion` class |
| Markup | 363–421 | `#container`, canvas `#gameCanvas`, HUD, boss bar, top-bar buttons, touch controls, start overlay |
| `<script>` | 422–1668 | One IIFE (`'use strict'`) holding all game logic |

Inside the script, the major sections are, in order:
1. **DOM refs and storage keys**: every element is looked up once at the top.
2. **Adaptive performance** (`trackPerf`): a `quality` level (0–2) is stepped from frame-time averages.
3. **Config tables**: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (six stage backdrops), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES` (six bosses).
4. **Audio**: `ensureAudio`, `beep`, `noiseBurst`, and the `sfx` table. Audio is synthesized with the Web Audio API. Nothing is loaded from disk.
5. **HUD and effects**: `renderHearts`, `renderBombs`, `flashHit`, `screenShake`, `showStageBanner`, and related helpers.
6. **Input and canvas sizing**: keyboard, mouse, and touch joystick handling, and `resize()`, which letterboxes a fixed **480×720** logical canvas.
7. **Game state**: `resetGame`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `spawnExplosion`, `addScore`, `breakChain`, `useBomb`, `fireWeapon`.
8. **Simulation**: `update(dt)`, `applyPowerUp`, `updateBoss`, `killBoss`, `loseLife`, `endGame`, `togglePause`.
9. **Boss attack patterns**: `fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`, and the per-boss `BOSS_PATTERNS` array.
10. **Rendering**: `drawPlane`, `drawBossShip`, `drawClouds`, `draw()`.
11. **Main loop**: `loop(now)` caps `dt` at 0.05 s, runs `update` and `draw` only while `running && !paused`, and then calls `requestAnimationFrame`.

## Game mechanics (for reference when changing balance)

- **Controls:** mouse moves and fires by click. Arrow keys or WASD move. Space fires. X or Shift uses a bomb. P or Esc pauses. On touch, drag the left zone to fly, then tap FIRE or BOMB.
- **Difficulty** (`DIFFICULTIES`): `easy`, `normal` (default), and `hard`. Each sets spawn timing, enemy speed, enemy fire chance, starting lives, starting bombs, and a boss HP multiplier.
- **Stages:** each stage lasts `KILLS_PER_STAGE` (18) kills, after which a boss spawns. Stage *n* uses `THEMES[(n-1) % 6]` and `BOSSES[(n-1) % 6]`, so the cycle repeats after six stages.
- **Power-ups** (`maybeSpawnPowerUp` and `applyPowerUp`): life (6% chance), bomb (8%), weapon (20%). A weapon pickup raises the level from 1 to 3. At level 3, the next pickup toggles between `vulcan` and `laser` and resets the level to 1.
- **Scoring:** `addScore` applies a combo multiplier, and `breakChain` resets it.
- **Best score** is stored in `localStorage`.

## Persistence

`localStorage` keys, all prefixed `skyfighter.`:

| Key | Values |
|---|---|
| `skyfighter.bestScore` | number |
| `skyfighter.muted` | `'1'` or `'0'` |
| `skyfighter.difficulty` | `easy`, `normal`, or `hard` |
| `skyfighter.reducedMotion` | `'1'` or `'0'`. If unset, the `prefers-reduced-motion` media query decides. |

Keep these names stable. Renaming a key silently resets players' saved data.

## Conventions

- **Keep it a single file.** Do not split `index.html` into modules, add a build step, or add dependencies unless the user asks. The no-build, open-and-play design is intentional.
- **Preserve the IIFE and `'use strict'`.** Game state lives inside the closure. Do not leak globals.
- **Game state names:** use the existing names (`lives`, `bombCount`, `player.weapon`, `player.level`, `enemyBullets`, `powerUps`). Grep before adding a new one to avoid shadowing.
- **Frame-rate independence:** movement and timers multiply by `dt` (seconds). Do not add per-frame increments that ignore `dt`.
- **Accessibility:** announce important state changes through `announce()`, which writes to the `#srLive` live region. Respect `reducedMotion` for any new screen shake, flashing, or pulsing effects.
- **Audio** goes through the `sfx` table and the `beep` / `noiseBurst` helpers. Do not add `<audio>` elements or file loads.
- **Canvas coordinates** are logical (480×720). Use `canvasPointFromEvent` for pointer input, not raw client coordinates.
- **Style:** match the surrounding code. It uses 2-space indentation, single quotes, and arrow functions for callbacks. Comments use `// ---------- Section ----------` dividers.

## Working in this repo

- Read the relevant function before editing. Most logic is in one long script, so a change in `update()` often interacts with `draw()` and the HUD.
- After any gameplay change, play at least one full run on each difficulty you touched, and check pause, game over, and restart.
- Keep the mobile layout in mind. Touch controls are positioned by CSS in `<style>`, and the `touch-action: none` and `user-select: none` rules on `body` are deliberate.
- Commit to the feature branch for the task (currently `claude/gifted-tesla-bkxlsg`), not to the default branch.
