# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs entirely in the browser as a single HTML5 canvas app.

- Everything lives in `index.html`: inline `<style>`, markup, and one inline `<script>` wrapped in an IIFE.
- `README.md` is a placeholder. Treat `index.html` as the source of truth.
- There is no build step, package manager, bundler, test suite, or linter. Do not add one unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server.
- To verify a change, load the page, click **Start Game**, and play through the affected code path. Check the console for errors.
- Test touch controls by emulating a mobile viewport. Keyboard and mouse are the desktop paths.

## Code layout (`index.html`)

- **CSS**: HUD (pill-style `.stat` elements), `#overlay` card, `#touchControls`, `#vignette`/`#flash` effects, `body.reduced-motion` overrides.
- **Markup**: `#container` holds the `<canvas id="gameCanvas">`, the HUD, the boss bar, the combo and stage banners, `#topBar` (mute, reduced-motion, pause), touch controls, and `#overlay` (title, difficulty buttons, Start button).
- **Script sections**, roughly in order:
  - Element references and `STORAGE_*` keys.
  - `announce()` for screen-reader live text.
  - `trackPerf()`: adaptive quality (`0` full, `1` medium, `2` low) driven by frame time.
  - `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`: game data tables.
  - Audio: `ensureAudio()`, `beep()`, `noiseBurst()`, and the `sfx` object. Audio is synthesized with the Web Audio API and has no asset files.
  - Input: keyboard, mouse, joystick, and the touch buttons.
  - Rendering: `drawPlane()`, `drawBossShip()`, and theme/background drawing.
  - Game logic: `resetGame()`, `spawnEnemy()`, `spawnBoss()`, `maybeSpawnPowerUp()`, `useBomb()`, `fireWeapon()`, `applyPowerUp()`, `update(dt)`.
  - `loop(now)`: the `requestAnimationFrame` loop.

## Game rules worth knowing

- **Difficulty** (`DIFFICULTIES`): `easy`, `normal` (default), and `hard` set spawn rates, enemy speed, shot chance, starting lives and bombs, and boss HP multiplier.
- **Stages**: each stage requires `KILLS_PER_STAGE` (18) kills, then a boss spawns. Bosses cycle through `BOSSES` by stage, and backgrounds cycle through `THEMES`.
- **Enemies**: `grunt`, `interceptor` (weaving), and `tank` (4 HP). Newer types unlock at higher `minStage`.
- **Weapons**: Vulcan and Laser, each with 3 power levels. A weapon power-up raises the level. At level 3, it swaps weapon and resets to level 1.
- **Power-ups**: `life`, `bomb`, and `weapon`.
- **Bombs** clear the screen and damage bosses. They are triggered by X, Shift, or the BOMB button.
- **Score**: kill-chain multiplier (`addScore`, `breakChain`).

## Persistence

`localStorage` keys, all prefixed `skyfighter.`:

| Key | Holds |
|---|---|
| `skyfighter.bestScore` | Best score (number) |
| `skyfighter.muted` | `'1'` if muted |
| `skyfighter.difficulty` | `easy`, `normal`, or `hard` |
| `skyfighter.reducedMotion` | `'1'` or `'0'`; if unset, the code uses the OS `prefers-reduced-motion` setting |

Keep these key names stable. Changing them silently drops players' saved data.

## Conventions

- Keep the single-file structure. Put new CSS in the `<style>` block and new JS in the existing IIFE.
- Follow the existing naming: `camelCase` for functions and variables, `UPPER_SNAKE_CASE` for constants and config tables.
- Gameplay tuning belongs in the data tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coded in logic.
- New UI text should go through `announce()` when it conveys game state, so screen-reader users get it.
- Respect reduced-motion. Screen shake, flashes, and pulses must check `reducedMotion` and the `body.reduced-motion` class.
- Keep the mobile and desktop input paths working. Changes to controls need checking on both.

## Git

- Develop on the branch assigned for the session. Do not push to other branches without permission.
- Commit messages in this repo are descriptive and use a short summary line, followed by bullet points or paragraphs for detail.
