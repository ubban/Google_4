# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a single-page browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up. Everything lives in one file, `index.html` (about 1,670 lines: inline CSS, markup, and one inline `<script>`). `README.md` is only a stub.

There is no build step, package manager, bundler, test suite, or linter. Do not add one unless asked.

## Repository layout

- `index.html`: the whole game (HTML, CSS, and JavaScript).
- `README.md`: placeholder title only.
- `CLAUDE.md`: this file.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static file server.
- There are no automated tests. Verify changes by playing the game in a browser and checking the affected behavior (controls, HUD, audio, the relevant stage or boss).
- Keep the page working as a single file with no external network dependencies. It currently loads no external scripts, stylesheets, or fonts.

## Code structure inside `index.html`

The script is a single IIFE-style block of plain JavaScript that uses the canvas 2D API and Web Audio. Key sections, roughly in file order:

- **Storage keys** (`STORAGE_*`): `localStorage` keys for best score, mute, difficulty, and reduced motion. Reads and writes use `localStorage` directly, so wrap any new access in try/catch.
- **Config tables**:
  - `DIFFICULTIES`: spawn rates, enemy speed and fire chance, lives, bombs, and boss HP multiplier for `easy`, `normal`, and `hard`.
  - `KILLS_PER_STAGE` (18): kills needed to advance a stage.
  - `THEMES`: six sky palettes, cycled by stage.
  - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), and `tank` (4 HP, from stage 2).
  - `BOSSES`: six bosses (VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN), each with colors and an HP multiplier.
- **Audio**: `ensureAudio()` creates the `AudioContext` lazily on first user gesture. Sound effects come from `beep()`, `noiseBurst()`, and named `sfx` entries.
- **Game flow**: `resetGame()`, `update(dt)`, `draw()`, the `loop(now)` requestAnimationFrame loop, `loseLife()`, `endGame()`, and `togglePause()`.
- **Weapons**: `fireWeapon()`. Weapons are `vulcan` and `laser`, each with levels 1 to 3. `applyPowerUp()` upgrades the current weapon, then switches weapon type once maxed.
- **Bosses**: `spawnBoss()`, `updateBoss()`, and `killBoss()`. `BOSS_PATTERNS` is a list of per-boss attack sequences built from helpers such as `fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, and `fireDoubleRing`.
- **Input**:
  - Keyboard: arrows and WASD to move, Space to fire, X or Shift for bomb, P or Esc to pause.
  - Mouse: move to steer, click to fire.
  - Touch: drag left zone to fly (joystick), FIRE and BOMB buttons on the right.
  - Input is tracked through `keys[e.code]`, `firing`, and the joystick helpers.
- **Layout**: `resize()` fits a `BASE_W` x `BASE_H` (480 x 720) logical canvas into the viewport. Game coordinates use this base size, not CSS pixels.
- **Accessibility**: reduced-motion mode (also follows `prefers-reduced-motion`) turns off screen shake, flashes, and banner animations. `announce()` writes to a live region.
- **Adaptive quality**: `trackPerf(dt)` watches the average frame time over 45 frames and steps `quality` (0 full, 1 medium, 2 low) up or down. Drawing code checks `quality` to skip costly effects such as `shadowBlur`.

## Conventions

- Keep the game self-contained in `index.html` unless the user asks to split it. If you split it, update this file.
- Preserve the existing style: 2-space indentation, `const`/`let`, ES2017+ syntax, no transpilation.
- Put tunable numbers in the config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding them in logic.
- Use `dt`-based movement in `update()` so game speed does not depend on frame rate.
- When adding HUD elements, follow the existing `#hud`, `.stat`, and `#stageBanner` patterns and check the phone-width layout.
- Any new control must work on keyboard, mouse, and touch. Update the `controlsHint` text in the overlay if controls change.
- Don't add `localStorage` keys without adding a constant next to the existing `STORAGE_*` ones.

## Git

- Development branch for this work: `claude/gifted-tesla-hnb8ne`. Push there; do not push to other branches without permission.
- Recent history: `Initial commit`, then `Add Sky Fighter: Raiden-style vertical shoot-em-up game`.
- Don't create pull requests unless explicitly asked.
