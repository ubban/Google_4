# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. The entire game is a single self-contained file, `index.html` (~1,670 lines): inline CSS in `<style>`, markup, and one inline `<script>` that holds all game logic, rendering, audio, and input handling.

- `README.md` is a stub (title only).
- `index.html` has no external dependencies: no frameworks, no CDN scripts, no build step, no package manager.
- Git history: `4efdad1` Initial commit, `c4dc8f6` Add Sky Fighter game.

## Running the game

There is no build, install, or test step. Open the file directly in a browser:

```bash
xdg-open index.html        # Linux desktop
open index.html            # macOS
```

Or serve the directory with any static server, for example `python3 -m http.server` from the repo root, then visit `http://localhost:8000/`.

## Code structure (inside `index.html`)

The script is organized as plain top-level functions and `const`/`let` state with no modules. Key areas, roughly in file order:

- **DOM references** (~line 434): `document.getElementById` lookups for the HUD, overlays, buttons, and canvas.
- **Persistence keys** (~line 463): `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Always read these with a fallback, since storage may be unavailable.
- **Difficulty table** (~line 486): `easy` / `normal` / `hard` control spawn rates, enemy speed, enemy fire chance, starting lives, bomb count, and boss HP multiplier.
- **Enemy types** (~line 503): `grunt`, `interceptor` (weaving), `tank` (4 HP, appears from stage 2).
- **Boss list** (~line 508): six bosses (`VANGUARD`, `BEHEMOTH`, `SPECTER`, `DREADNOUGHT`, `WRAITH`, `TITAN`), each with colors and an `hpMul`.
- **Audio** (~line 545–680): Web Audio synthesis via `ensureAudio()`, `beep()`, and `noiseBurst()`. Sound effects are named entries in an object (`bomb`, `bossHit`, `bossTelegraph`, `bossDown`, `stageClear`, and others). No audio files.
- **HUD and effects** (~line 680–730): hearts, bomb icons, screen flash, combo popups, stage banner, screen shake.
- **Input** (~line 769–860): keyboard (`keydown`/`keyup` on `window`), touch joystick on the left move zone, touch and mouse fire button, bomb button, and mouse steering on the canvas.
- **Game state** (~line 864): `player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`, `boss`, plus stage/kill counters. `resetGame()` initializes these.
- **Spawning and combat**: `spawnEnemy()`, `spawnBoss()`, `fireWeapon()` (weapons `vulcan` and `laser`), `useBomb()`, and the boss attack patterns (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`).
- **Update loop**: `update(dt)` advances the simulation; `updateBoss(dt)` drives boss phases and telegraphs.
- **Rendering**: `draw()` plus helpers `drawPlane`, `drawBossShip`, `drawClouds`.
- **Main loop**: `loop(now)` at the end of the file, driven by `requestAnimationFrame`.

Each stage requires `KILLS_PER_STAGE` (18) kills. When the quota is reached, the boss warning is set and `spawnBoss()` runs about 1.2 seconds later (`update()`, around line 1204).

## Conventions

- **Keep it a single file.** Unless the user asks for a split, add new CSS to the `<style>` block and new JavaScript to the existing `<script>` block. Do not introduce a bundler, framework, or external dependency without asking.
- **Match the existing style:** 2-space indentation, single quotes in JavaScript, `const` for constants and `let` for mutable state, and UPPER_CASE for config tables and enum-like names.
- **Frame-rate independence:** game-logic changes should use the `dt` passed into `update()` rather than fixed per-frame increments where practical.
- **Preserve accessibility and responsiveness:** respect the `reducedMotion` setting (`body.reduced-motion` class) for new visual effects, keep the mobile layout working (touch controls, safe-area insets), and keep `user-select: none` and `touch-action: none` on the game surface.
- **Persistence:** new settings go in `localStorage` under the `skyfighter.` prefix, read with a default value.

## Testing and verification

There is no automated test suite. When changing gameplay or UI:

1. Open the page in a browser and play through at least one stage transition and one boss fight.
2. Check all three difficulty levels if you changed balance values.
3. Check the mobile layout (touch controls, HUD placement) at a phone-sized viewport.
4. Check the browser console for errors.

If you add tests later, document the command here.

## Git workflow

- Develop on the branch assigned for the session. Do not push to other branches without explicit permission.
- Make small, focused commits with descriptive messages that explain the gameplay or UI change.
- Do not create pull requests unless the user explicitly asks for one.
