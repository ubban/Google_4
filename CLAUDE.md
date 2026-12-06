# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up built as a
single-file HTML5 canvas game.

- `index.html` — the entire game: markup, CSS (inline `<style>`), and JavaScript
  (inline `<script>` wrapped in an IIFE). There is no build step, no bundler, and no
  external dependencies.
- `README.md` — minimal project readme.

There is no test suite, package manifest, or linter configured.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server
(e.g. `python3 -m http.server`) and visit it. No install step is needed.

## Code layout inside `index.html`

The script is one IIFE. Roughly, in order:

1. **Storage keys** (`STORAGE_*`) — persisted under the `skyfighter.*` prefix in
   `localStorage`: best score, mute, difficulty, reduced-motion.
2. **Config tables** — `DIFFICULTIES` (spawn rates, enemy speed/fire chance, lives,
   bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`.
3. **Audio** — `ensureAudio`, `beep`, `noiseBurst`, and the `sfx` table (Web Audio,
   synthesized; no audio files).
4. **HUD / UI helpers** — hearts, bombs, banners, combo popups, screen shake, and the
   `announce` live-region helper.
5. **Input** — keyboard (`keys` map), touch joystick, fire/bomb buttons, and mouse on canvas.
6. **Game state & flow** — `resetGame`, `update(dt)`, `loseLife`, `endGame`,
   `togglePause`, `killBoss`.
7. **Entities & spawning** — `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`,
   `applyPowerUp`, `useBomb`, `fireWeapon`.
8. **Boss attack patterns** — `BOSS_PATTERNS` and the `fire*` helpers (radial, aimed
   spread, columns, spiral, cross, homing, double ring). `updateBoss` drives them.
9. **Rendering** — `draw()`, `drawPlane`, `drawBossShip`, `drawClouds`, all using
   canvas 2D primitives.
10. **Main loop** — `loop(now)` uses `requestAnimationFrame`, clamps `dt` to 50 ms, and
    only updates/draws when running and not paused.

Fixed logical resolution is `BASE_W = 480`, `BASE_H = 720`; `resize()` scales the canvas
to fit the viewport.

## Game rules worth knowing

- Stages advance after `KILLS_PER_STAGE` (18) kills; each stage ends in a boss fight
  with a health bar.
- Weapons: Vulcan and Laser, each with 3 power levels.
- Smart bombs clear the screen and damage bosses; count depends on difficulty.
- Score uses a kill-chain multiplier that resets via `breakChain()`.
- Difficulty is chosen on the title screen and persisted.
- Controls: Arrows/WASD move, `Space` fires (held), `X` / `Shift` bomb, `P` / `Esc` pause.
  Mouse steers by moving over the canvas and fires on click. Touch uses a left-side
  drag joystick plus FIRE and BOMB buttons.

## Conventions

- **Keep it a single file.** Don't split `index.html` into modules or add a build step
  unless the user asks. Inline CSS/JS is intentional.
- **No external dependencies or CDN scripts.** Everything, including sound, is
  generated in-page.
- **Preserve mobile support.** The layout uses `viewport-fit=cover`, safe-area insets,
  `touch-action: none`, and touch controls. Check changes to HUD or controls at phone
  width.
- **Respect reduced motion.** Effects like screen shake, vignette, and particles are
  gated by the `reducedMotion` setting, which defaults from
  `prefers-reduced-motion`. New motion-heavy effects should honor it.
- **Tune through the config tables.** Prefer adjusting `DIFFICULTIES`, `BOSSES`,
  `ENEMY_TYPES`, or `BOSS_PATTERNS` over hard-coding numbers in update logic.
- **Persisted keys are public contract.** Renaming a `skyfighter.*` storage key
  silently resets player data; avoid it unless intentional and noted.
- **Style:** 2-space indentation, `const`/`let`, arrow functions for callbacks, and
  short helper functions with descriptive names, matching the existing code.

## Verifying changes

Since there are no automated tests:

- Load `index.html` in a browser and check the console for errors.
- Play through at least one stage transition and one boss fight after gameplay changes.
- For layout or input changes, check both a desktop viewport and a phone-sized
  viewport, including touch controls.

## Git

- Development branch for this session: `claude/gifted-tesla-a4oqtg`.
- Write clear, imperative commit messages that describe the gameplay or UI change.
