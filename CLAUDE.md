# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single-page HTML5 canvas game.

- `index.html` — the entire game: markup, inline CSS, and one inline `<script>` IIFE (roughly lines 422–1669). No build step, no bundler, no dependencies.
- `README.md` — a one-line title stub.

There is no package manager, no test suite, and no linter configured.

## Running the game

Open `index.html` directly in a browser, or serve the folder with any static server, for example:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000/`.

## Code layout inside `index.html`

- **Markup** (`<div id="container">`…): HUD (`#hud` with score, best, multiplier, weapon, hearts, bombs), boss bar, combo/stage banners, top bar buttons (mute, reduced motion, pause), touch controls (`#touchControls`: joystick zone, FIRE, BOMB), and the start/overlay card (`#overlay`).
- **Styles** (`<style>`): all CSS is inline. HUD pills, overlay card, and keyframes (`heartBeat`, etc.) live here.
- **Script** (`<script>`): one IIFE. Key sections, in order:
  - DOM lookups and storage keys (`STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` — all prefixed `skyfighter.`).
  - Tuning tables: `DIFFICULTIES` (easy/normal/hard — spawn rates, enemy speed, shoot chance, lives, starting bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled by stage).
  - Audio: a lazily created `AudioContext` (`ensureAudio`) with `beep` and `noiseBurst` helpers. Sound is synthesized, no audio files.
  - Input: keyboard (`keys` map, `keydown`/`keyup`), mouse on the canvas, and touch (joystick + buttons).
  - Game state and loop: `resetGame`, `update(dt)`, `draw()`, `loop(now)`. Weapons (`fireWeapon`), bombs (`useBomb`), boss patterns (`fire*` helpers, `updateBoss`, `killBoss`), power-ups (`maybeSpawnPowerUp`, `applyPowerUp`: `life`, `bomb`, `weapon`), life loss (`loseLife`), and game over (`endGame`).
  - Adaptive quality: `trackPerf` samples frame times over 45 frames and steps `quality` (0 full / 1 medium / 2 low) down when frames are slow and back up when they are fast.

## Controls (for reference when testing)

- Desktop: mouse to steer and click to fire; arrows/WASD to move; Space to fire; X or Shift for a bomb; P or Esc to pause.
- Touch: drag the left zone to move; FIRE and BOMB buttons on the right.

## Conventions

- Keep the project dependency-free and buildless. Plain HTML, CSS, and JS only.
- Keep gameplay tuning in the constant tables near the top of the script (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`, `KILLS_PER_STAGE`) rather than hard-coding numbers in logic.
- Persist user settings only through the `skyfighter.*` localStorage keys. Do not rename existing keys without a migration, or players lose their saved best score and settings.
- Respect reduced motion: screen shake, flashes, and pulses are gated by the `reducedMotion` flag. New visual effects should honor it too.
- Keep touch and keyboard controls working together. Any new action needs both a key binding and a touch control.
- Keep the page accessible: announce status changes through the `#srLive` live region (`announce()`), and keep the buttons labelled.

## Verifying changes

There are no automated tests. After changing game logic or markup:

1. Open the page in a browser (or run the `run` skill) and start a game.
2. Check the console for errors while playing through at least one stage and a boss fight.
3. Check that the HUD, pause, mute, reduced-motion toggle, and game-over overlay still work.
4. For layout changes, check both a desktop viewport and a narrow mobile viewport, including touch controls.

## Git

- Development branch for this work: `claude/gifted-tesla-e7s2jf`. Commit and push there.
- Commit messages in this repo are short imperative subjects, with an optional bulleted body describing the change.
