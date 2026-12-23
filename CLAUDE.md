# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small static web project containing **Sky Fighter**, a Raiden-style
vertical shoot-'em-up built as a single HTML5 canvas page.

| File        | Purpose                                                        |
|-------------|----------------------------------------------------------------|
| `index.html`| The entire game: markup, CSS, and JavaScript in one file (~1,700 lines). |
| `README.md` | One-line project title. Keep it short.                         |

There is **no build step, no package manager, no bundler, and no test suite**.
Do not add `package.json`, a framework, or a build pipeline unless the user asks.

## Running the game

Open `index.html` directly in a browser, or serve the folder with any static server
(for example `python3 -m http.server` from the repo root) and visit `localhost:8000`.

## Code layout inside `index.html`

- `<head>`: meta tags, inline SVG favicon, and a large inline `<style>` block.
  Styles cover the HUD pills, hearts/bombs display, vignette and flash overlays,
  the start/pause overlay card, touch controls, and the `reduced-motion` class.
- `<body>`: the HUD, the `<canvas id="gameCanvas">`, overlay/menu markup, and
  touch controls (joystick, FIRE, BOMB). Element IDs are referenced directly by
  the script, so renaming an ID requires updating the `getElementById` call too.
- One `<script>` block wrapped in an IIFE (`'use strict'`). Everything is private
  to the closure; the only globals are the DOM and `localStorage`.

Key sections of the script, roughly in order:

1. **DOM refs and storage keys**: `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`,
   `STORAGE_REDUCED` (all prefixed `skyfighter.`).
2. **Adaptive performance** (`trackPerf`): samples frame time and steps a
   `quality` level (0 full, 1 medium, 2 low) to keep the frame rate up.
3. **Tuning data**: `DIFFICULTIES`, `KILLS_PER_STAGE` (18), `THEMES` (per-stage
   sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six designs).
4. **Audio**: a Web Audio synth (`beep`, `noiseBurst`, `sfx.*`). Audio starts on the
   first user gesture via `ensureAudio()`. Respect the mute toggle.
5. **Presentation helpers**: hearts/bombs rendering, combo pops, stage banners,
   screen shake, hit flash.
6. **Layout and input**: `BASE_W = 480`, `BASE_H = 720`. `resize()` scales the
   canvas to fit the window (max 1.6x). Keyboard state lives in `keys[e.code]`;
   pointer and joystick handling is separate.
7. **Simulation**: `resetGame`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`,
   `fireWeapon`, `useBomb`, `update(dt)`, `applyPowerUp`, `updateBoss`,
   `killBoss`, `loseLife`, `endGame`, `togglePause`.
8. **Boss patterns**: `BOSS_PATTERNS` is an array of bullet-pattern functions
   (radial, aimed spread, columns, spiral, cross, homing, double ring).
9. **Rendering**: `drawPlane`, `drawBossShip`, `drawClouds`, `draw()`. Rendering is
   pure canvas 2D drawing; there are no sprite assets.
10. **Main loop**: `loop(now)` clamps `dt` to 50 ms, updates and draws only when
    `running && !paused`, then calls `requestAnimationFrame`.

## Game rules to preserve

- **Controls**: mouse moves and clicks to fire; arrows/WASD move; Space fires;
  X or Shift drops a bomb; P or Esc pauses. Touch uses a left-side drag joystick,
  FIRE, and BOMB.
- **Difficulty** (`easy` / `normal` / `hard`) sets lives, bombs, spawn rate,
  enemy speed, enemy fire chance, and boss HP multiplier.
- **Weapons**: two types, Vulcan and Laser (fire delay 0.15 s vs 0.1 s). Each has
  power levels 1-3; Vulcan levels add spread shots. Weapon power-ups raise the
  level, and at level 3 they switch to the other weapon and reset to level 1.
- **Power-ups** dropped by enemies: `life` (~6%), `bomb` (~8%), `weapon` (~20%).
- **Stages**: each stage ends after `KILLS_PER_STAGE` kills and spawns a boss.
  Boss designs and themes cycle with `(stage - 1) % length`.
- **Scoring**: a kill-chain multiplier builds with consecutive kills and resets
  via `breakChain()`. Best score persists in `localStorage`.
- **Bombs** clear enemy bullets and enemies on screen and deal 24 damage to a boss.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Keep the
  single-file, no-dependency design.
- Use plain ES2017+ JavaScript and vanilla DOM APIs. Do not introduce libraries
  or a bundler.
- Keep the IIFE wrapper and `'use strict'`. Do not leak globals.
- Preserve the existing naming style: `camelCase` for functions and variables,
  `UPPER_SNAKE` for constants and tuning tables, and `skyfighter.*` for storage keys.
- Tuning numbers live in the constant tables near the top of the script. Prefer
  editing those over hard-coding new magic numbers in the update loop.
- Accessibility features are intentional: keep the `srLive` announcements, the
  `reduced-motion` toggle, and `prefers-reduced-motion` detection working.
- When changing storage keys, consider existing players' saved data. Migrate or
  keep the old key rather than silently resetting best score, mute, difficulty,
  or motion settings.

## Verifying changes

There are no automated tests. After editing `index.html`:

1. Open the page in a browser (or run a static server) and check the browser
   console for errors.
2. Play a few rounds on each difficulty. Check shooting, bombs, pause/resume,
   power-ups, a stage transition, and a boss fight.
3. Check the mobile layout with touch emulation (joystick, FIRE, BOMB).
4. For visual or gameplay changes, take a screenshot or record a short run and
   describe what changed.

## Git

- Development branch: `claude/gifted-tesla-o187zt`. Do not push to `main` without
  explicit permission.
- Write commit messages in the imperative mood with a short summary line,
  followed by a body that explains the gameplay or code change.
- Do not create pull requests unless the user asks for one.
