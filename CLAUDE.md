# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. The entire game is one self-contained file, `index.html`, with inline CSS and JavaScript. There is no framework, no bundler, no package manager, no external assets, and no test suite.

Repository layout:

- `index.html` — the whole game: markup (`#container`, `#hud`, `#overlay`, touch controls), styles, and one IIFE `<script>` (about lines 422–1667).
- `README.md` — a one-line placeholder.
- `CLAUDE.md` — this file.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`). Nothing needs to be installed.
- There are no build, lint, or test commands. Verify changes by loading the page and playing it. For headless checks, Playwright with the pre-installed Chromium works; see the environment notes for the browser path.
- Check the browser console for errors after any change to the script.

## Code structure inside `index.html`

The script is wrapped in an IIFE and organized roughly as follows:

- **Constants and config** — `STORAGE_*` keys, `DIFFICULTIES` (lives, bombs, spawn rates, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES` (six bosses, cycled by stage), `BASE_W = 480` / `BASE_H = 720` (logical playfield size).
- **Persistence** — best score, mute, difficulty, and reduced-motion preference are stored in `localStorage` under `skyfighter.*` keys. Keep reads and writes defensive, since storage can be unavailable.
- **Audio** — a WebAudio synthesizer (`ensureAudio`, `beep`, `noiseBurst`, the `sfx` table). No audio files. Audio starts only after a user gesture.
- **Input** — keyboard (`keys` map, `keydown`/`keyup` on `window`), mouse steering on the canvas, and touch (virtual joystick in `#moveZone`, fire and bomb buttons).
- **Game state** — `resetGame()` initializes `player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`, `boss`, and counters.
- **Simulation** — `update(dt)` advances everything per frame. Helpers include `spawnEnemy`, `spawnBoss`, `fireWeapon`, `useBomb`, `applyPowerUp`, and `rectsOverlap`.
- **Boss attacks** — `BOSS_PATTERNS` and the `fire*` pattern helpers (radial, aimed spread, columns, spiral, cross, homing, double ring), driven by `updateBoss(dt)`. `killBoss` and `loseLife` handle progression and damage.
- **Rendering** — `draw()` renders everything to the canvas. `drawPlane` and `drawBossShip` draw the ships, and `drawClouds` draws the background.
- **Main loop** — `loop(now)` runs `requestAnimationFrame` and clamps `dt` to 0.05s. `trackPerf` samples the last 45 frames and steps an adaptive `quality` level down when frames are slow and back up when they are fast.
- **Accessibility** — `announce()` writes to the `#srLive` live region. `reducedMotion` (user setting, defaulting to `prefers-reduced-motion`) adds `body.reduced-motion`, which suppresses vignette, flash, combo, and banner animations. `screenShake` scales shake to 15% and caps its duration at 0.1s.

## Conventions

- Keep the game as a single file unless the user asks for a split. Do not add a bundler, framework, or package manager without asking.
- Match the existing style: two-space indentation, single quotes in JS, `const`/`let`, and small named helper functions.
- Keep the 480×720 logical resolution in mind. Gameplay coordinates use it, and `resize()` scales the canvas to the viewport.
- Preserve mobile behavior. Touch targets, `touch-action: none`, safe-area insets, and phone-width layout are all intentional.
- Do not add external scripts, fonts, or images. Graphics are drawn with canvas primitives and audio is synthesized, so the game stays offline-capable.
- Any new persisted value should use a `skyfighter.*` key and be read and written through try/catch-safe code.
- Preserve the difficulty table and boss/stage progression unless the change is an explicit balance update, and call that out in the commit.

## Git workflow

- Develop on `claude/gifted-tesla-nq2edd`. Push there with `git push -u origin <branch>`.
- Do not create pull requests unless the user explicitly asks.
- Commit messages should be short and imperative, with a body when the change needs explanation.
