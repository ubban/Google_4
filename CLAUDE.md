# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser on an HTML5 canvas. The whole game is one self-contained file:

- `index.html` (~1,670 lines): inline `<style>`, the HUD/overlay markup, and one inline `<script>` wrapped in an IIFE with `'use strict'`.
- `README.md`: a stub. Keep it accurate if you touch it, but don't treat it as documentation.

There is no build step, no bundler, no package.json, no npm dependencies, and no test suite or linter configured. To run the game, open `index.html` in a browser (or serve the directory with any static server). Verify changes by playing them in a browser.

## Layout of `index.html`

| Region | Lines (approx.) | Contents |
|---|---|---|
| `<style>` | 10–361 | All CSS, including HUD, overlay, touch controls, and theme styling |
| Markup | 362–421 | `#container`, `#hud`, `#bossBarWrap`, `#topBar` (mute/motion/pause), `#touchControls`, `#overlay` with difficulty buttons and `#startBtn` |
| `<script>` | 422–1667 | Game engine, in one IIFE |

Inside the script, the flow is roughly: DOM lookups and `STORAGE_*` keys → adaptive quality → config tables (`DIFFICULTIES`, `THEMES`, `ENEMY_TYPES`, `BOSSES`) → persisted settings → audio (`ensureAudio`, `beep`, `noiseBurst`, `sfx`) → HUD helpers → input (keyboard, touch joystick, mouse) → `resetGame` → drawing (`drawPlane`, `drawBossShip`, `draw`) → spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`) → `update(dt)` → weapons (`fireWeapon`, `applyPowerUp`) → boss patterns (`BOSS_PATTERNS`, `updateBoss`, `killBoss`) → `loseLife` / `endGame` / `togglePause` → `loop(now)` driven by `requestAnimationFrame`.

## Key design points

- **Fixed logical resolution:** `BASE_W = 480`, `BASE_H = 720`. The canvas is scaled to fit the viewport in `resize()`. Game coordinates are always in base units; don't use CSS pixels for game logic.
- **Frame-rate-independent updates:** `loop` clamps `dt` to 0.05 s. All movement and timers should scale by `dt`.
- **Adaptive quality:** `trackPerf` keeps a 45-frame rolling window and steps `quality` (0 full, 1 medium, 2 low) down when frames run slow and back up when they run fast. Effects that are expensive should check `quality`.
- **Difficulty:** `DIFFICULTIES` controls spawn rate, enemy speed and shooting, lives, bombs, and boss HP multiplier. Adding a difficulty means adding an entry here and a matching `.diffBtn` in the markup.
- **Progression:** `KILLS_PER_STAGE` (18) advances the stage. `THEMES` cycles background palettes per stage. `BOSSES` is a list of boss definitions with their own `hpMul` and colors; `BOSS_PATTERNS` holds their attack functions.
- **Enemies:** `ENEMY_TYPES` defines `grunt`, `interceptor` (weaving), and `tank` (multi-hit, from stage 2). `minStage` gates when each type appears.
- **Accessibility:** `prefers-reduced-motion` seeds the reduced-motion toggle, which disables screen shake, flashes, and pulses. `announce()` writes to the `#srLive` aria-live region for screen readers. Keep new feedback accessible, and respect the reduced-motion flag for any new motion effects.
- **Audio:** Web Audio is created lazily by `ensureAudio()`, which must run from a user gesture. Mute is persisted.

## Controls (must stay in sync with `#controlsHint`)

- Keyboard: Arrows / WASD move, Space fires, X or Shift drops a bomb, P or Escape pauses.
- Mouse: move to steer, hold/click to fire (`fireBtn` and canvas mousedown).
- Touch: drag left zone to fly with the joystick; FIRE and BOMB buttons on the right.

If you change a control, update the handlers (around lines 769–861) and the hint text in the overlay together.

## Persistence

`localStorage` keys, all prefixed `skyfighter.`:

- `skyfighter.bestScore`: best score, read at startup and written in `endGame`.
- `skyfighter.muted`: `'1'` when muted.
- `skyfighter.difficulty`: last chosen difficulty name.
- `skyfighter.reducedMotion`: `'1'` or `'0'`. Unset means "follow the OS preference."

Don't rename these keys without a migration; players' saved bests and settings are stored under them.

## Editing guidance

- Keep it a single file unless the user asks for a restructure. Don't add a build system, framework, or dependencies without an explicit request.
- Preserve the IIFE and `'use strict'`. Don't introduce globals.
- Keep the code in the existing style: `const` / `let`, arrow functions for callbacks, two-space indentation, and short section comments (`// ---------- Name ----------`).
- Game-balance numbers live in the config tables near the top of the script. Prefer changing those over hard-coding values in logic.
- Use `hidden` attributes and existing overlay helpers to show or hide UI, rather than adding new display logic.
- When you change anything user-visible, check the desktop and touch paths, and check reduced-motion mode.

## Verification

No automated tests exist. Before reporting a gameplay change as done:

1. Open `index.html` in a browser, or use the Playwright browser on this machine, and confirm the page loads with no console errors.
2. Start a game on each difficulty you touched, and exercise the code you changed (firing, bombs, power-ups, bosses, pause, game over).
3. Confirm the best score and settings still persist across a reload.

## Git

- Development branch for this repo: `claude/gifted-tesla-87v3li`. Push there; don't push to other branches without explicit permission.
- Don't open pull requests unless the user asks for one.
