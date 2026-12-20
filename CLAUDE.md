# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

**Sky Fighter** — a Raiden-style vertical shoot-'em-up that runs in the browser on a `<canvas>`. The whole game is one self-contained file:

- `index.html` — markup, CSS (`<style>`, ~lines 10–360), and the game script (`<script>`, ~lines 422–1668, wrapped in a single IIFE with `'use strict'`).
- `README.md` — a stub.

There is no build step, bundler, package manager, test suite, or linter. Do not add one unless asked. No external scripts, fonts, or stylesheets are loaded; everything is inline (the favicon is an inline SVG data URI). Keep it that way.

## Running and checking changes

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests. Verify behavior by playing the game in a browser. For a quick syntax check of the script block:
  ```bash
  T=$(mktemp -d) && sed -n '/<script>/,/<\/script>/p' index.html | sed '1d;$d' > "$T/sf.js" && node --check "$T/sf.js" && rm -rf "$T"
  ```

## Code layout inside `index.html`

The script is organized into commented sections. Keep new code in the matching section:

| Section (comment) | Contents |
| --- | --- |
| DOM refs and `STORAGE_*` keys | `document.getElementById` lookups; localStorage keys prefixed `skyfighter.` |
| Adaptive performance | `trackPerf` drops/raises a `quality` level (0–2) based on frame times |
| Config tables | `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES` |
| Audio | `ensureAudio`, `beep`, `noiseBurst`, the `sfx` object, `EXPLODE_SFX` |
| HUD / effects | `renderHearts`, `renderBombs`, `flashHit`, `showComboPop`, `showStageBanner`, `screenShake` |
| Difficulty / resize | `setDifficulty`, `resize` (fixed logical size `BASE_W=480`, `BASE_H=720`) |
| Input | `keys` map, touch joystick, fire/bomb buttons, mouse steering |
| Game state | `resetGame`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `addScore`, combo chain |
| Weapons / bombs | `useBomb`, `fireWeapon`, `applyPowerUp` |
| Update | `update(dt)` — per-frame simulation; `updateBoss(dt)`, `killBoss`, `loseLife`, `endGame` |
| Boss patterns | `BOSS_PATTERNS` and the `fire*` helpers (radial, spread, columns, spiral, cross, homing, double ring) |
| Render | `drawPlane`, `drawBossShip`, `drawClouds`, `draw()` |
| Loop and start | `loop(now)` (dt capped at 0.05s), `startBtn` click handler |

State is kept in `let` variables inside the IIFE. There are no modules or exports; do not introduce globals.

## Gameplay facts (keep docs and code in sync)

- **Difficulty** (`DIFFICULTIES`): `easy`, `normal` (default), `hard`. Each sets spawn timing, enemy speed, enemy fire chance, starting lives, starting bombs, and a boss HP multiplier.
- **Stages**: after `KILLS_PER_STAGE` (18) kills in a stage, a boss spawns (~1.2s later). Defeating it advances `stage`. The sky theme is `THEMES[(stage-1) % 6]`, and the boss is `BOSSES[(stage-1) % 6]`.
- **Enemies**: `grunt` (1 HP), `interceptor` (fast, weaving), `tank` (4 HP, appears from stage 2).
- **Score and combo**: kills add score scaled by a chain multiplier shown as `mult`; the chain breaks via `breakChain`.
- **Best score** persists in `localStorage` under `skyfighter.bestScore`.

### Controls

| Action | Keyboard | Touch / mouse |
| --- | --- | --- |
| Move | Arrow keys or WASD | Virtual joystick (touch); plane glides toward pointer (mouse over canvas) |
| Fire | Space (held) | Fire button (hold) |
| Bomb | X, or Shift | Bomb button |
| Pause | P or Escape | Pause button |

Mute, reduced-motion, and difficulty are saved to localStorage (`skyfighter.muted`, `skyfighter.reducedMotion`, `skyfighter.difficulty`). Reduced motion defaults to the OS `prefers-reduced-motion` setting until the user toggles it.

## Conventions

- **Single file.** Keep HTML, CSS, and JS in `index.html` unless the user asks to split it.
- **Style** matches the existing code: 2-space indent, single quotes in JS, `const` by default, `let` only for mutated state, arrow functions for callbacks, and short comment banners (`// ---------- Name ----------`) to delimit sections.
- **Config over magic numbers.** Tunable values belong in the config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than inline in logic.
- **Frame-rate independence.** Movement and timers use `dt` (seconds). Do not hard-code per-frame increments.
- **Accessibility.** Announcements go through `announce()` into the `srLive` live region. Respect `reducedMotion` for screen shake and flashes.
- **Performance.** Hot paths run every frame; avoid allocating new arrays or objects inside `update`/`draw` where a reused value works. The `quality` level is the existing hook for scaling visual effects down on slow devices.
- **Mobile.** Keep the layout working on touch screens and in both orientations; `resize()` handles scaling to the logical 480×720 canvas.

## Git

- Development branch for this work: `claude/gifted-tesla-ht84gp`. Commit and push there; do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.
- Commit messages: short imperative subject line; describe gameplay or UI changes in the body when non-trivial.
