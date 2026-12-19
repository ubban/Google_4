# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs in the browser. The whole game is a single self-contained file, `index.html`, with inline `<style>` and one inline `<script>` wrapped in an IIFE (`'use strict'`). `README.md` is a placeholder and is not a source of truth for behavior.

There is no build step, package manager, test suite, linter, or CI configuration. To run the game, open `index.html` in a browser (or serve the directory with any static server).

## Repository layout

- `index.html` — the entire game: markup (HUD, overlay, touch controls, pause button, live region), CSS, and JavaScript.
- `README.md` — placeholder.
- `CLAUDE.md` — this file.

## Architecture of `index.html`

Within the main script, the structure is roughly:

1. **DOM lookups and constants** — element references, `STORAGE_*` localStorage keys, `DIFFICULTIES`, `KILLS_PER_STAGE` (18), `THEMES` (six sky palettes that cycle by stage), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`, gated by `minStage`), and `BOSSES` (six designs that cycle by stage).
2. **Persistent state** — best score, mute, difficulty, and reduced-motion preference are read from and written to `localStorage` (keys prefixed `skyfighter.`).
3. **Audio** — a Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`, and the `sfx` table). Audio is created lazily on the first user gesture.
4. **Presentation helpers** — HUD rendering (`renderHearts`, `renderBombs`), flashes, combo pops, stage banners, screen shake, and `announce()` for screen-reader updates through the `srLive` region.
5. **Adaptive quality** — `trackPerf` samples frame times and steps a `quality` level (0–2) up or down based on average frame time.
6. **Canvas sizing** — the logical resolution is fixed at 480×720 (`BASE_W`/`BASE_H`) and scaled by CSS to fit the viewport, capped at 1.6×.
7. **Input** — keyboard (`keys[e.code]`), mouse (move to steer, click to fire), and touch (a left-side joystick plus FIRE and BOMB buttons). Keyboard and joystick input take priority when active.
8. **Game state and logic** — `resetGame`, `update(dt)`, spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), weapons (`fireWeapon`), bombs (`useBomb`), power-ups (`applyPowerUp`), boss attack patterns (`BOSS_PATTERNS`, `updateBoss`), `killBoss`, `loseLife`, `endGame`, and `togglePause`.
9. **Rendering** — `draw()` with helpers such as `drawPlane`, `drawBossShip`, and `drawClouds`.
10. **Loop** — `loop(now)` is driven by `requestAnimationFrame`. It caps `dt` at 0.05 s, calls `trackPerf`, and runs `update` and `draw` only while the game is running and not paused.

### Gameplay facts to keep consistent

- Controls: arrows or WASD move, Space fires, X or Shift drops a bomb, P or Esc pauses, and the mouse steers and fires.
- Power-up types are `life`, `bomb`, and `weapon`.
- Difficulty (`easy`/`normal`/`hard`) sets lives, starting bombs, spawn rate, enemy shot chance, and boss HP multiplier.
- Each stage requires `KILLS_PER_STAGE` kills before a boss spawns. A stage's boss HP is `70 + stage * 35`, scaled by the boss's `hpMul` and the difficulty multiplier.

## Conventions

- **Keep it a single file** unless the user asks for a restructure. Styles stay in the `<style>` block and logic stays in the single IIFE.
- **Use the existing naming**: `camelCase` for functions and variables, `UPPER_SNAKE_CASE` for constants, and `STORAGE_*` for localStorage keys with the `skyfighter.` prefix. Keep the existing 2-space indentation.
- **Don't break persistence**: changing a `STORAGE_*` key or the stored value format will orphan players' saved best score, mute, difficulty, and motion settings. Read stored values defensively, as the current code does.
- **Preserve accessibility hooks**: the `srLive` live region, the reduced-motion class and preference, and the `aria`/`title` attributes on controls should keep working when you change UI.
- **Preserve mobile behavior**: the layout must work on touch devices with `touch-action: none` and safe-area insets. Test touch changes at phone-sized viewports.
- **Frame-rate independence**: game logic scales with `dt`. Keep new movement and timers `dt`-based, not frame-based.

## Working in this repo

- **Verify changes in a browser.** There are no automated tests, so open `index.html` and play through the affected path: menu, start, shooting, bombs, pause, a boss fight, game over, and the best-score update. For touch changes, check a mobile-sized viewport.
- **Syntax check** the inline script if you want a quick sanity check without a browser, for example by extracting the `<script>` block and running `node --check` on it.
- **Git**: develop on the branch the session specifies. Commit with clear messages and push with `git push -u origin <branch>`.
- **Don't add tooling** (bundlers, frameworks, or test runners) without asking. The single-file, no-build design is intentional.
