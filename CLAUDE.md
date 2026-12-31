# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs in the browser. The entire game is a single self-contained file, `index.html`, with inline CSS and one inline `<script>` (an IIFE). There is no build step, no bundler, no package manager, and no external assets. Audio is synthesized with the Web Audio API and all graphics are drawn on a `<canvas>`.

`README.md` is minimal and contains no setup instructions.

## Repository layout

```
index.html   # The whole game: markup, CSS (<style>, ~line 10), and JS (<script>, ~line 422)
README.md    # Project title only
CLAUDE.md    # This file
```

Branch for development: `claude/gifted-tesla-bq3126`.

## Running and testing

- **Run:** open `index.html` in a browser. No server is required, though serving it statically (for example `python3 -m http.server`) also works.
- **Build / lint / test:** none exist. Verify changes by loading the page and playing it. For automated checks, Playwright is available in the cloud environment (use the pre-installed Chromium, not a fresh `playwright install`).
- **Syntax check:** you can extract the script and run `node --check` on it, but there is no test suite.

## Code architecture (inside the `<script>` IIFE)

The script is wrapped in an IIFE, so nothing is global. Major sections, in rough file order:

| Section | Purpose |
| --- | --- |
| DOM refs (~426–461) | `getElementById` lookups for HUD, overlay, touch controls, and buttons |
| Storage keys (~463–466) | `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` |
| Perf tracking (`trackPerf`) | Frame-time sampling that drops render `quality` (0 full / 1 medium / 2 low) when frames are slow |
| Config tables (~485–516) | `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES` |
| Audio (~543–660) | `ensureAudio`, `beep`, `noiseBurst`, and the `sfx` helpers. Audio starts only after a user gesture. |
| UI feedback | `renderHearts`, `renderBombs`, `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake`, `announce` (ARIA live region) |
| Input (~766–866) | Keyboard, joystick and fire/bomb buttons for touch, and mouse on the canvas |
| Game state | `resetGame`, `player`, `bullets`, `enemies`, `powerUps`, and the other entity arrays |
| Rendering | `drawPlane`, `drawBossShip`, `drawClouds`, and `draw()` |
| Simulation | `update(dt)`, `spawnEnemy`, `spawnBoss`, `fireWeapon`, boss patterns (`fireRadial`, `fireAimedSpread`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`, …), `updateBoss`, `killBoss`, `loseLife`, `endGame` |
| Loop | `loop(now)` drives `update` and `draw` with `dt` clamped to 50 ms; pause is handled by `togglePause` |

### Game rules worth knowing

- **Difficulty** (`easy` / `normal` / `hard`) sets spawn rate, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier.
- **Stages** advance every `KILLS_PER_STAGE` (18) kills. Each stage has a theme from `THEMES`, and a boss from `BOSSES` appears; `ENEMY_TYPES` gate some enemies by `minStage`.
- **Weapons:** `vulcan` (spread shots, spread count grows with `player.level`) and `laser` (faster fire delay).
- **Power-ups** (`applyPowerUp`): `life` (+1 life up to max), `bomb` (+1 bomb up to max), `weapon` (raises `player.level` up to 3; at level 3 it switches vulcan ↔ laser and resets level to 1).
- **Score:** kills add score with a combo multiplier that resets via `breakChain`.
- **Best score** persists in `localStorage` under `skyfighter.bestScore`; update it only in `endGame`.

### Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Move | Arrow keys or WASD | Left-side joystick |
| Fire | Space (held) | Fire button (held) |
| Bomb | X or Shift | Bomb button |
| Pause | P or Esc | Pause button |
| Mute / reduced motion / pause | Icon buttons (`muteBtn`, `motionBtn`, `pauseBtn`) | Same |

Mouse: moving over the canvas steers the ship toward the pointer, and holding the mouse button down on the canvas fires (firing stops on `mouseup` anywhere in the window).

## Conventions

- **Keep it one file.** The project is deliberately a single `index.html`. Do not introduce a build system, framework, or separate asset folders unless the user asks.
- **Match the existing style:** two-space indentation, `const`/`let`, arrow functions for callbacks, and short helper functions with descriptive names.
- **Keep the game loop deterministic-friendly:** use `dt` (seconds) for movement and timers rather than frame counts.
- **Respect accessibility hooks:** new visual effects should honor `reducedMotion` (screen shake, flashes) and degrade under `quality`. Announce important state changes through `announce()`.
- **Do not break persistence keys.** Changing a `skyfighter.*` key name resets players' saved settings and best score.
- **Touch and keyboard parity:** any new control needs both a keyboard binding and a touch affordance, and must work with the `#touchControls` overlay shown on touch devices.
- **Mobile-safe layout:** the canvas scales with `resize()`; keep HUD changes compatible with `safe-area-inset` and narrow viewports.

## Verifying changes

Because there is no test suite, before reporting a change as done:

1. Load `index.html` in a browser (or Playwright with the pre-installed Chromium) and check the browser console for errors.
2. Start a game, play through the affected path, and confirm the HUD, overlay, and pause/resume behave.
3. Check both difficulty extremes if you touched balance, and check a boss stage if you touched boss logic.
4. Test with reduced motion enabled if you touched effects, and on a narrow/touch viewport if you touched layout or input.

State plainly in the final report what was and was not verified.

## Git

- Develop on `claude/gifted-tesla-bq3126` and push there with `git push -u origin <branch>`.
- Commit messages: short imperative subject line describing the gameplay or code change.
- Do not open pull requests unless the user explicitly asks.
