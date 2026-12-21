# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Sky Fighter is a Raiden-style vertical shoot-'em-up that runs in the browser as a
single-page HTML5 canvas app. The entire game (markup, CSS, and JavaScript) lives in
`index.html`. `README.md` is a placeholder.

There is no build step, no package manager, no bundler, no framework, and no test
suite. Do not add any of these unless the user asks for them.

## Repository layout

- `index.html` — the whole game:
  - `<style>` (around lines 10–362): HUD, overlay card, touch controls, and animations.
  - `<body>` markup (from around line 363): canvas, HUD elements, overlays, and touch controls.
  - `<script>` (from around line 422): one IIFE with `'use strict'` containing all game logic.
- `README.md` — placeholder.
- `CLAUDE.md` — this file.

## Running the game

Open `index.html` directly in a browser. No server or install step is needed.

## Code structure (inside the `<script>` IIFE)

Rough order of the file:

1. **DOM references** — `const xEl = document.getElementById(...)` at the top.
2. **Storage keys** — `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED`
   (all prefixed `skyfighter.`).
3. **Config tables** — `DIFFICULTIES` (easy/normal/hard), `KILLS_PER_STAGE`, `THEMES`
   (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`.
4. **Audio** — `ensureAudio`, `beep`, `noiseBurst`, and sound-effect maps such as `EXPLODE_SFX`.
   Audio is created lazily on first user gesture (`ensureAudio()` in the start handler).
5. **HUD and effects** — `renderHearts`, `renderBombs`, `flashHit`, `showComboPop`,
   `showStageBanner`, `screenShake`.
6. **Input and layout** — `resize` (canvas is scaled from a `BASE_W = 480`, `BASE_H = 720`
   logical space), joystick handling for touch, `canvasPointFromEvent`, and the keyboard
   handlers (`keys[e.code]`).
7. **Game state** — `resetGame`, then spawning (`spawnEnemy`, `spawnBoss`,
   `maybeSpawnPowerUp`), combat (`fireWeapon`, `useBomb`, `breakChain`, `addScore`), and
   per-frame `update(dt)`.
8. **Bosses** — `BOSS_PATTERNS` and `fireRadial`, `fireAimedSpread`, `fireColumns`,
   `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`, plus `updateBoss`
   and `killBoss`.
9. **Lifecycle** — `loseLife`, `endGame`, `togglePause`.
10. **Rendering** — `drawPlane`, `drawBossShip`, `drawClouds`, `draw()`.
11. **Main loop** — `loop(now)` calls `trackPerf`, `update`, and `draw` via `requestAnimationFrame`.
    `dt` is clamped to 50 ms.

## Controls

- Keyboard: arrow keys or WASD to move; Space to fire; X or Shift to drop a bomb;
  P or Escape to pause. Key state is tracked in `keys[e.code]`.
- Mouse: move over the canvas to steer (`canvasPointFromEvent`); click or hold to fire.
- Touch: drag in the left zone (`moveZone`) to fly using the joystick; tap FIRE and BOMB.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. If you do split it,
  update this file.
- Plain ES2017+ JavaScript and CSS, in the existing style: `const`/`let`, arrow
  functions, two-space indentation, and single quotes in JS.
- Keep the IIFE and `'use strict'` wrapper. Do not leak globals.
- Tuning values belong in the config tables (`DIFFICULTIES`, `BOSSES`, `ENEMY_TYPES`,
  `THEMES`) rather than being hard-coded in logic.
- Persistence goes through `localStorage` keys with the `skyfighter.` prefix. Wrap new
  storage access in try/catch if you add it, because storage can be unavailable (for
  example in private browsing).
- Accessibility: keep the `aria-live` announcer (`announce()` / `srLive`) in use for
  important state changes, and respect the reduced-motion setting (`reducedMotion`).
- Keep the layout usable on phones: the page uses `touch-action: none` and a
  `viewport-fit=cover` meta. Preserve those when changing UI.

## Verification

There are no automated tests or lint scripts. To check a change:

1. Open `index.html` in a browser and confirm there are no console errors.
2. Play through a start, a stage transition, a boss fight, a pause/resume, and a game over.
3. Check the touch controls with a touch-emulating device or a narrow viewport.

## Git

- Development branch for this work: `claude/gifted-tesla-3sfuwt`.
- Write clear commit messages that describe the gameplay or code change, and include the
  required attribution trailers.
- Do not open a pull request unless the user asks.
