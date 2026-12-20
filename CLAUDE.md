# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser on an HTML5 `<canvas>`. The whole game is one static file, `index.html`. `README.md` is a placeholder with no project description.

## Repository layout

```
index.html   # The entire game: markup, CSS, and JavaScript
README.md    # Placeholder
```

There is no build step, package manager, framework, bundler, or test suite. There is no `package.json`.

## Running the game

- Open `index.html` directly in a modern browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There is nothing to install and no compile step.

## Verifying changes

- No automated tests exist. Verify changes by playing the game in a browser.
- For a quick syntax check of the inline script, extract the `<script>` block and run `node --check` on it.
- Check both desktop and mobile layouts. The HUD, overlay, and touch controls all reflow for narrow screens.

## Architecture of `index.html`

- **`<style>`** (top of file): CSS custom styling for the HUD (pill-shaped `.stat` badges, heart and bomb icons), the overlay card, touch controls, the hit/bomb flash, the low-health vignette, and the `body.reduced-motion` overrides.
- **`<body>` markup**: canvas `#gameCanvas`, the HUD (`#score`, `#best`, `#mult`, `#weaponStat`, `#hearts`, `#bombs`), the overlay (`#overlay`, `#startBtn`, difficulty buttons `.diffBtn`), the boss bar (`#bossBarWrap`), touch controls (`#touchControls`, `#moveZone`, `#fireBtn`, `#bombBtn`), and an `aria-live` region `#srLive`. Keep these IDs stable because the script looks them up by ID.
- **`<script>`**: a single IIFE with `'use strict'`. Its sections are:
  - DOM lookups and `STORAGE_*` keys.
  - Adaptive performance (`trackPerf`): lowers a `quality` level (0 full, 1 medium, 2 low) when frame times slip, and raises it again when frames are fast.
  - Config tables: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`.
  - Audio: a lazily created `AudioContext` (`ensureAudio`), with `beep` and `noiseBurst` synthesis. Nothing is loaded from disk.
  - Rendering: `draw()`, `drawPlane`, `drawBossShip`, `drawClouds`, plus the parallax and sun background.
  - Simulation: `update(dt)` runs the per-frame logic. It covers movement, firing, spawning, collisions, and scoring. `updateBoss(dt)` drives the boss, and `BOSS_PATTERNS` holds its bullet patterns (radial, aimed spread, columns, spiral, cross, homing, double ring).
  - Game flow: `resetGame`, `loseLife`, `killBoss`, `endGame`, `togglePause`, and the main `loop(now)` loop.

## Gameplay and controls

| Action | Desktop | Mobile |
| --- | --- | --- |
| Move | Mouse (steer) or Arrow keys / WASD | Drag on the left zone (joystick) |
| Fire | Click (hold) or Space | Hold FIRE |
| Bomb | X or Shift | Tap BOMB |
| Pause | P or Esc | Pause button |

- **Difficulty** (`DIFFICULTIES`): `easy`, `normal` (default), `hard`. Each sets spawn rates, enemy speed, enemy shot chance, starting lives, starting bombs, and a boss HP multiplier.
- **Stages**: after `KILLS_PER_STAGE` (18) kills in a stage, a boss from `BOSSES` spawns about 1.2 s later. Stage backgrounds use the palettes in `THEMES`.
- **Weapons**: `vulcan` and `laser`. Each weapon has levels 1–3. A weapon power-up raises the level. At level 3, the next weapon power-up switches to the other weapon and resets the level to 1 (`applyPowerUp`).
- **Scoring**: kills score per `ENEMY_TYPES` and boss values. A kill chain builds a score multiplier (`#mult`), which breaks when the chain ends.
- **Persistence** (`localStorage`): best score (`skyfighter.bestScore`), mute (`skyfighter.muted`), difficulty (`skyfighter.difficulty`), and reduced motion (`skyfighter.reducedMotion`). Reduced motion defaults to the OS `prefers-reduced-motion` setting until the user chooses.

## Conventions

- **Keep it a single file.** Do not add a build system, npm dependencies, or extra source files unless the user asks for them.
- **Tune with the config tables.** Balance changes (enemy stats, difficulty, boss HP, stage length) belong in `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, and `KILLS_PER_STAGE` rather than scattered magic numbers.
- **Use `dt`-based movement.** `update(dt)` takes a delta time, so new movement and timers should scale with `dt` to stay frame-rate independent.
- **Respect accessibility settings.** Screen-reader announcements go through `announce()`. Visual effects such as screen shake, flashes, and pulses must honor `body.reduced-motion`.
- **Keep the canvas responsive.** The logical play area is `BASE_W` × `BASE_H` (480 × 720), scaled by `resize()`. Draw in logical coordinates.
- **Protect the touch and mouse paths.** Input handling is split between keyboard, mouse, and touch listeners. A change to one path should be checked against the others.
- **Use plain JavaScript and CSS.** Match the existing style: `const`/`let`, arrow functions where they already appear, and no transpilation.

## Git

- Development happens on `claude/gifted-tesla-wgwr0d`. `main` is the base branch.
- Keep commits focused. Write commit messages in the imperative mood.
- Do not open a pull request unless the user asks for one.
