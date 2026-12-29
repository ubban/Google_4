# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single-page HTML5 canvas app.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (`<style>`), and JavaScript (`<script>`) in one file (~1,700 lines). |
| `README.md` | Placeholder. Currently only a title and a stray timestamp line. |

There is no build step, no package manager, no bundler, no test suite, and no server requirement. Open `index.html` in a browser (or serve the directory with any static server) to run it.

## Working in this repo

- **Edit `index.html` directly.** Keep the game as a single self-contained file unless the user asks for a restructure.
- **No dependencies.** Do not add npm packages, CDN scripts, or frameworks without asking.
- **Verify in a browser.** There are no automated tests. For gameplay or UI changes, load the page in a browser (Playwright is preinstalled in the cloud environment) and check the affected screen or behavior. Say so explicitly if you could not verify.
- **Keep the code style.** Vanilla ES2015+ JavaScript inside one IIFE with `'use strict'`. Two-space indentation. Game tuning values live in named `const` tables near the top of the script (see below); prefer adding to those tables over scattering magic numbers.
- **Git.** Develop on the branch assigned for the session. Do not open pull requests unless the user asks.

## Architecture of `index.html`

The file is organized top-to-bottom as:

1. **`<head>` and `<style>`**: viewport meta (no zoom), theme color, the HUD pill styles, glassmorphic overlay card, touch-control layout, and the reduced-motion and screen-shake effects.
2. **`<body>` markup**: `#container` holds the canvas (`#gameCanvas`), the HUD (`#hud`: score, best, multiplier, weapon, hearts, bombs), the boss bar (`#bossBarWrap`), combo and stage banners, the top-right icon buttons (`#muteBtn`, `#motionBtn`, `#pauseBtn`), the touch controls (`#touchControls`: joystick zone, FIRE, BOMB), the start/game-over overlay (`#overlay`, `#startBtn`, difficulty buttons `.diffBtn`), and a screen-reader live region (`#srLive`).
3. **Script (single IIFE)**, in this order:
   - DOM lookups for every element above.
   - `STORAGE_*` keys in `localStorage` under the `skyfighter.` prefix: best score, mute, difficulty, reduced motion.
   - **Tuning tables**:
     - `DIFFICULTIES`: spawn rates, enemy speed, enemy fire chance, starting lives and bombs, boss HP multiplier (`easy`, `normal`, `hard`).
     - `KILLS_PER_STAGE` (18): kills needed to advance a stage.
     - `THEMES`: six sky palettes cycled by stage.
     - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), `tank` (4 HP, stage 2+).
     - `BOSSES`: six bosses (VANGUARD through TITAN), each with colors and an HP multiplier.
     - `BOSS_PATTERNS`: bullet patterns (radial, aimed spread, columns, spiral, cross, homing, double ring).
   - **Audio**: a lazily created `AudioContext` (`ensureAudio`), with `beep` and `noiseBurst` primitives and the `sfx` helpers. Audio stays silent while muted.
   - **Adaptive quality**: `trackPerf` watches frame times over 45 frames and steps `quality` between full, medium, and low.
   - **Input**: keyboard (arrows/WASD, Space fire, X or Shift bomb, P or Esc pause), mouse (move to steer, click to fire), and touch (left-side drag joystick, FIRE and BOMB buttons).
   - **Game state and loop**: `resetGame`, `update(dt)`, `draw()`, `loop(now)` driven by `requestAnimationFrame`. Helpers cover spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), weapons (`fireWeapon`, `applyPowerUp`), bombs (`useBomb`), score and kill chains (`addScore`, `breakChain`), lives (`loseLife`), boss lifecycle (`updateBoss`, `killBoss`), and end and pause (`endGame`, `togglePause`).
   - **Persistence**: best score is written to `localStorage` in `endGame`.

### Gameplay rules worth knowing

- Lives, bombs, and difficulty come from `DIFFICULTIES[difficulty]`. Changing the difficulty is persisted immediately.
- A kill chain builds a score multiplier. Taking damage breaks the chain.
- Bombs (`useBomb`) clear all enemy bullets and enemies on screen and deal 24 damage to the boss. Bomb count is set by difficulty.
- Weapons (Vulcan and Laser) have three power levels, raised through power-ups (`applyPowerUp`).
- Reaching `KILLS_PER_STAGE` (18) kills in a stage triggers the stage boss (`spawnBoss`, after a short warning). Defeating the boss (`killBoss`) increments `stage`.
- The sky theme is `THEMES[(stage - 1) % THEMES.length]`, so themes cycle after six stages. The boss is picked from `BOSSES` in the same way.

## Conventions

- Keep user-visible strings in English and keep the existing tone (short, arcade-style labels).
- Respect `prefers-reduced-motion`. Screen shake, flashes, and pulses must stay gated by the `reducedMotion` flag.
- Keep touch and keyboard paths working together. Any new control needs a keyboard binding, a mouse or touch equivalent where relevant, and an entry in the on-screen hint (`#controlsHint`).
- Keep accessibility hooks: announce major state changes (stage, boss, game over) through `announce()` so they reach `#srLive`.
- Do not commit secrets or external URLs that the game does not need.

## Known gaps

- `README.md` is a placeholder and should be replaced with a real description if the project grows.
- There is no test harness. Adding one would be a discussion first, since the project is intentionally dependency-free.
