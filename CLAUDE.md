# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small browser game, **Sky Fighter**: a Raiden-style vertical shoot-em-up. The entire game lives in one file, `index.html` (~1,670 lines): HTML markup, inline CSS in `<style>`, and inline JavaScript in a single `<script>` block wrapped in an IIFE.

Files:

- `index.html`: the whole game (markup, styles, script).
- `README.md`: a placeholder with no setup instructions.
- `CLAUDE.md`: this file.

There is no package manager, build step, bundler, test suite, or linter. Do not add one unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server.
- There are no automated tests. Verify changes by playing the game in a browser. Check at least: starting a game, firing, collecting power-ups, bombs, stage transitions, a boss fight, losing a life, game over, and pausing.
- Test on both desktop (keyboard and mouse) and a touch-sized viewport, since the game has touch controls.

## Code layout inside `index.html`

The script is one IIFE. Major sections, roughly in file order:

- **Constants and config** (around lines 420–530): `STORAGE_*` localStorage keys, `DIFFICULTIES` (`easy` / `normal` / `hard`), `KILLS_PER_STAGE`, `THEMES` (background palettes, cycled per stage), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), `BOSSES` (six bosses, cycled).
- **Audio**: `ensureAudio`, `beep`, `noiseBurst`, and the `EXPLODE_SFX` map. Audio is created lazily on first user gesture.
- **UI helpers**: hearts and bombs rendering, hit/bomb flashes, combo pop, stage banner, screen shake, mute and motion toggles, difficulty selection.
- **Layout and input**: `resize` (base logical size 480×720, scaled to the window), joystick and touch handling, `canvasPointFromEvent`.
- **Game state**: `resetGame`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `applyPowerUp`, `addScore`, `breakChain`, `useBomb`, `fireWeapon`, `loseLife`, `endGame`, `togglePause`.
- **Update loop**: `update(dt)` advances entities, collisions, and stage progression. `updateBoss(dt)` drives boss movement and attack patterns.
- **Boss attack patterns**: `BOSS_PATTERNS` and the `fire*` helpers (radial, aimed spread, columns, spiral, cross, homing, double ring).
- **Rendering**: `drawPlane`, `drawBossShip`, `drawClouds`, `draw()`.
- **Main loop**: `loop(now)` at the bottom, driving `update` and `draw` with a delta time.

## Conventions

- **Keep it one file.** New code goes into the existing `<script>` IIFE and `<style>` block unless the user asks for a split.
- **No dependencies.** Use the standard Canvas 2D and Web Audio APIs. Do not add CDN libraries.
- **Tuning lives in constants.** Difficulty numbers, enemy stats, boss HP multipliers, and theme colors belong in the config objects near the top of the script, not inlined in logic.
- **Persistence uses `localStorage`** under the `skyfighter.*` keys (best score, mute, difficulty, reduced motion). Keep reads and writes wrapped so a blocked storage environment does not break the game.
- **Accessibility matters.** The game respects `prefers-reduced-motion` and has a reduced-motion toggle that disables screen shake, flashes, and pulses. Announcements for screen readers go through the `#srLive` live region. New visual effects that shake or flash should honor the `reducedMotion` flag.
- **Mobile-aware.** Any new control must work with both mouse/keyboard and touch. Keep the HUD and touch buttons usable at small widths.
- **Match the existing style.** Two-space indentation, single quotes in JavaScript, `const`/`let`, and small named functions.

## Gameplay rules to preserve

- Difficulty affects spawn rate, enemy fire chance, lives, starting bombs, and boss HP.
- Reaching `KILLS_PER_STAGE` (18) kills in a stage triggers a boss. Defeating the boss enters the next stage and advances the theme (`THEMES`, cycled).
- Enemy availability is gated by `minStage` (for example, tanks appear from stage 2).
- Bosses cycle through `BOSSES` and use `BOSS_PATTERNS`.
- Score multiplier is `1 + min(9, floor(chain / 5))`. Each kill extends the chain. `breakChain()` resets it to 1.

## Git workflow

- Develop on the branch `claude/gifted-tesla-0i53pt`. Do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.
