# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a single-page HTML5 canvas game called **Sky Fighter**, a Raiden-style vertical shoot-'em-up.

- The entire app lives in `index.html`: markup, CSS in a `<style>` block, and JavaScript in one IIFE `<script>` block (starts around line 422).
- `README.md` is a one-line placeholder.
- There is no build step, package manager, bundler, linter, or test suite. Do not add one unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests. Verify changes by loading the page and playing: check the start overlay, a full stage, a boss fight, pause, bombs, and game over.
- For mobile-layout changes, check touch controls at a narrow viewport.

## Code layout (inside `index.html`)

The script is one IIFE. Key sections, roughly in file order:

- **DOM refs and storage keys**: `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` (all under the `skyfighter.*` prefix in `localStorage`).
- **Tuning tables**:
  - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rates, enemy speed, shoot chance, starting lives and bombs, boss HP multiplier.
  - `KILLS_PER_STAGE` (18) controls stage progression.
  - `THEMES` cycles the sky palette per stage.
  - `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), with `minStage` gating when each appears.
  - `BOSSES` (six bosses, cycled by stage) with `hpMul`.
- **Audio**: a lazily created `AudioContext` (`ensureAudio`) with helpers `beep` and `noiseBurst`. Sound is generated, not loaded from files. Mute is persisted.
- **Performance**: `trackPerf` adjusts a `quality` level (0 full, 1 medium, 2 low) from frame times.
- **Accessibility**: `announce` writes to a live region. Reduced motion is respected from the OS setting and can be toggled.
- **Game state and loop**: `resetGame`, `update(dt)`, `draw()`, and `loop(now)`. `update` handles spawning, collisions, power-ups, and scoring. `draw` handles the background, planes, bosses, and HUD effects.
- **Weapons and bombs**: `fireWeapon` (Vulcan/Laser, three power levels), `useBomb` (clears the screen and damages bosses), and `applyPowerUp`.
- **Bosses**: `spawnBoss`, `updateBoss`, `killBoss`, and attack patterns (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`).
- **Lifecycle**: `loseLife`, `endGame`, and `togglePause`.
- **Input**:
  - Keyboard: arrows and WASD move, Space fires, X or Shift bombs, P or Esc pauses.
  - Mouse: move to steer, click to fire.
  - Touch: a left-side joystick (`moveZone`), with FIRE and BOMB buttons.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Keep CSS and JS inline.
- Keep the existing style: `const` and `let`, ES2017-level JavaScript, no external dependencies, no frameworks, and no CDN links.
- Put balance changes in the tuning tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `KILLS_PER_STAGE`) rather than hard-coding numbers in logic.
- Persisted player data uses `localStorage` with the `skyfighter.` prefix. Changing a key format needs a migration or a note to the user, because it orphans existing saves.
- Keep the game playable without a mouse (keyboard and touch) and without sound.

## Git

- Development branch: `claude/gifted-tesla-0ajqvf`. Push there with `git push -u origin claude/gifted-tesla-0ajqvf`.
- Do not open a pull request unless the user asks for one.
- Commit messages use the imperative mood and a short summary line. Follow the style of the existing history.
