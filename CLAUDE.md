# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up built as a
single-page HTML5 canvas game.

- `index.html` — the entire game: markup, CSS (`<style>`, ~lines 10–362), and
  JavaScript (`<script>`, ~line 422 onward). No framework, no bundler, no dependencies.
- `README.md` — minimal project readme.

There is no package manager, build step, test suite, or linter configured. The game runs
by opening `index.html` directly in a browser (or serving the directory statically).

## Running and verifying changes

- Open `index.html` in a browser, or serve the folder, e.g. `python3 -m http.server`.
- Because there are no tests, verify changes by playing the game in a browser. For
  gameplay or UI changes, check at least: start, fire, bomb, pause, game over, stage
  transition, boss fight, and both desktop and touch controls.
- Check the browser console for errors after any change to the script.

## Code structure (inside `index.html`)

The script is one IIFE (`'use strict'`) with these sections, roughly in order:

1. **DOM references** — `getElementById` lookups for HUD, overlay, and touch controls.
2. **Storage keys** — `skyfighter.bestScore`, `skyfighter.muted`,
   `skyfighter.difficulty`, `skyfighter.reducedMotion` (all in `localStorage`).
3. **Adaptive performance** — `trackPerf` lowers the `quality` level (0–2) when frame
   time is high.
4. **Config tables** — `DIFFICULTIES` (easy/normal/hard), `THEMES` (per-stage sky
   palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, one per
   stage cycle), `KILLS_PER_STAGE` (18).
5. **Audio** — Web Audio via `ensureAudio`, `beep`, and `noiseBurst`. Audio is created
   lazily on the first user gesture.
6. **Input** — keyboard (`keys` map keyed by `e.code`), mouse, and touch joystick/buttons.
7. **Game state and logic** — `resetGame`, `update(dt)`, `spawnEnemy`, `spawnBoss`,
   `fireWeapon`, `useBomb`, `applyPowerUp`, `addScore` / combo chain (`breakChain`),
   `loseLife`, `endGame`, `togglePause`.
8. **Boss patterns** — `BOSS_PATTERNS` and its `fire*` helpers, driven by `updateBoss`.
9. **Rendering** — `draw()` and helpers (`drawPlane`, `drawBossShip`, `drawClouds`).
   Rendering is virtual-resolution based (`BASE_W = 480`, `BASE_H = 720`) and scaled by
   `resize()`.
10. **Main loop** — `loop(now)` via `requestAnimationFrame`.

Gameplay rules worth knowing before changing them:

- Difficulty changes spawn rate, enemy speed, enemy fire chance, starting lives and bombs,
  and boss HP multiplier.
- Weapons (Vulcan / Laser) have three power levels; power-ups raise the level, grant a
  bomb, or grant an extra life.
- Bombs clear the screen and also damage bosses.
- Score uses a kill-chain multiplier that resets via `breakChain`.

## Controls (keep in sync with the in-game hint)

- Mouse: move to steer, click to fire.
- Arrow keys / WASD: move. Space: fire. X or Shift: bomb. P or Esc: pause.
- Touch: drag left side to fly, FIRE and BOMB buttons on the right.

The control hint text lives in `#controlsHint` in the markup. Update it whenever controls
change.

## Conventions

- Keep the game as a single self-contained `index.html` unless the user asks for a split.
  Do not add dependencies or a build step without asking.
- Match the existing style: `const` for config, `let` for state, two-space indentation,
  single quotes in JS, and section comments using `// ---------- Name ----------`.
- Any new persistent value should use a `skyfighter.*` localStorage key and be added to
  the storage keys section.
- Respect the reduced-motion setting (`reducedMotion`) for any new screen shake, flash, or
  pulse effect.
- Keep touch controls working when adding new inputs. Do not rely on hover-only
  interactions.
- Preserve the accessibility hooks: `#srLive` announcements via `announce()`, and
  `aria-*` labels on icon buttons.

## Git workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-0w0421`).
- Commit with clear, descriptive messages. Do not open a pull request unless asked.
- Do not commit editor or OS files.
