# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. The whole game is a single self-contained file:

- `index.html` (~1,670 lines): inline `<style>`, DOM markup, and one IIFE `<script>` containing all game logic, rendering, audio, and input.
- `README.md`: a placeholder. Keep it accurate if you touch it.

There is no build step, package manager, bundler, test suite, or linter. Nothing needs to be installed. To run the game, open `index.html` in a browser, or serve the directory with any static server.

## Working in this repo

- **Keep it a single file.** Don't split out modules, add a build pipeline, or add dependencies unless the user asks. The no-dependency, open-and-play property is intentional.
- **Verify in a browser.** There are no automated tests, so for gameplay or UI changes, load the page and play it (a headless Chromium via Playwright works). Check both desktop and phone-width layouts. Say plainly in your summary when you could only verify by reading the code.
- **Preserve the existing style.** The code uses 2-space indentation, single quotes in JS, `const`/`let`, and small named functions. Match the surrounding code.
- **Don't rename DOM ids or storage keys** without updating every reference. The JS looks elements up by id at startup (`getElementById`), and players' saved data depends on the storage keys.

## Code map (`index.html`)

**CSS (top of file, ~lines 10–360):** dark theme via `:root { color-scheme: dark }`. HUD pills, hearts/bombs, boss bar, overlay cards, and touch controls. Keyframes include `heartBeat`, `vignettePulse`, `flashHit`, `flashBomb`, `comboPulse`, `stagePulse`, `cardIn`, and `iconBob`. The `body.reduced-motion` class turns off shake, flash, and pulse effects.

**DOM (~lines 362–420):** `#container` holds the `#gameCanvas`, the HUD (`#hud`: score, best, multiplier, weapon, hearts, bombs), the boss bar, the top bar (`#muteBtn`, `#motionBtn`, `#pauseBtn`), the touch controls (`#moveZone` joystick, `#fireBtn`, `#bombBtn`), and the start/game-over `#overlay` with difficulty buttons (`.diffBtn`).

**Script (~lines 422–1669):** one IIFE, `'use strict'`. The main sections, in order:

| Section | What it holds |
|---|---|
| Element refs and `STORAGE_*` keys | `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` |
| Adaptive performance (`trackPerf`) | Steps `quality` 0–2 when frame time drifts (45-frame window) |
| Config tables | `DIFFICULTIES` (spawn rates, enemy speed and fire chance, lives, bombs, boss HP multiplier), `THEMES` (six stage backgrounds), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled by stage) |
| Audio (`ensureAudio`, `beep`, `noiseBurst`, `sfx`) | Web Audio synth. No audio files. Respects the mute toggle. |
| Input | Keyboard (`keys[e.code]`), touch joystick and buttons, mouse steering and fire on the canvas |
| `resetGame` / `resize` | Fixed logical canvas of 480×720 (`BASE_W`/`BASE_H`), scaled to fit the viewport |
| `fireWeapon` | Two weapon families, `vulcan` and `laser`, each with levels 1–3 |
| `update(dt)` | Main simulation: player movement, firing, enemy spawns, collisions, scoring, stages |
| `applyPowerUp` / `maybeSpawnPowerUp` | Drops: `life`, `bomb`, `weapon` (weapon upgrade cycles level 1→3, then switches vulcan↔laser) |
| `BOSS_PATTERNS` / `updateBoss` / `killBoss` | Boss attack patterns (radial, aimed spread, columns, spiral, cross, homing, double ring) |
| `loseLife` / `endGame` | Damage, invulnerability, game over, best-score save |
| `togglePause` | Pause (P, Esc, or the pause button) |
| `draw` / `loop` | Canvas rendering and the `requestAnimationFrame` loop |

## Game rules to keep in mind

- **Stages:** after `KILLS_PER_STAGE` (18) kills in a stage, the boss spawns. Defeating it advances to the next stage. Enemy types unlock by `minStage` (tanks from stage 2). Boss and background theme are picked by `(stage - 1) % length` from `BOSSES` and `THEMES`.
- **Scoring:** base points per enemy type, multiplied by a combo chain that `breakChain()` resets.
- **Controls:** arrows/WASD move; Space fires; X or Shift drops a bomb; P or Esc pauses. On touch, the joystick moves, FIRE fires, and BOMB drops a bomb.
- **Difficulty** changes starting lives and bombs and scales spawn rate, enemy speed, shooting, and boss HP. It can only be changed from the start overlay (not mid-run).

## Conventions and cautions

- **Stored state:** `localStorage` keys are prefixed `skyfighter.`. Reads and writes are not wrapped in try/catch, so keep that in mind if you add new storage (private browsing can throw).
- **Accessibility:** announcements go through `announce()` into the `#srLive` live region. Keep new user-facing messages routed there.
- **Performance:** the game loop runs every frame. Avoid allocations and DOM writes inside `update`/`draw` where practical. Use the existing `quality` level for expensive effects.
- **Scope of changes:** make the smallest change that does the job. Don't restructure the IIFE or reformat unrelated code.

## Git

- Development branch for this session: `claude/gifted-tesla-bhhn2o`. Commit and push there. Don't push to `main`.
- Don't open a pull request unless the user asks.
