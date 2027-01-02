# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small, dependency-free browser game, **Sky Fighter** (a Raiden-style vertical shoot-'em-up). The entire game lives in one file:

- `index.html` (~1,670 lines): inline `<style>`, HTML overlay/HUD/touch controls, and one inline `<script>` wrapped in an IIFE with `'use strict'`.
- `README.md`: a placeholder with no usage instructions.

There is no build step, package manager, test suite, linter, or bundler. Nothing is fetched from a CDN. Audio is synthesized with the Web Audio API, and graphics are drawn on a 2D `<canvas>`.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`). No install step is required.

## Code layout inside `index.html`

The script is organized by section comments and `const` blocks. Roughly, top to bottom:

| Area | Where (approx.) | Notes |
| --- | --- | --- |
| DOM references | `index.html` ~L426–461 | `getElementById` lookups for HUD, overlay, touch controls. |
| Storage keys | ~L463–466 | `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` in `localStorage`. |
| Adaptive quality | ~L473–483 | `trackPerf` samples frame time and steps `quality` 0 (full) → 2 (low). Effects such as shadows and particle counts read `quality`. |
| Tuning tables | ~L485–515 | `DIFFICULTIES`, `KILLS_PER_STAGE` (18), `THEMES` (six stage backdrops), `ENEMY_TYPES`, `BOSSES`. **Most balance changes belong here.** |
| Audio | ~L545–680 | `ensureAudio`, `beep`, `noiseBurst`, and the `sfx` object. Audio starts only after a user gesture. |
| HUD and feedback | ~L680–760 | Hearts/bombs rendering, flashes, combo pop, stage banner, screen shake, difficulty and mute buttons. |
| Input | ~L766–866 | Keyboard, on-screen joystick and fire/bomb buttons, and mouse aiming on the canvas. |
| Game state | ~L867–912 | `resetGame()` holds the mutable state (`lives`, `bombCount`, `player`, `stage`, `kills`, …). |
| Drawing helpers | ~L913–1021 | `drawPlane`, `drawBossShip`. |
| Spawning and pickups | ~L1022–1147 | `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, explosions, scoring and combo chain, `useBomb`, `fireWeapon`. |
| Main update | ~L1148–1303 | `update(dt)`: movement, firing, collisions, stage progression. |
| Power-ups | ~L1304–1323 | `applyPowerUp`: `life`, `bomb`, and `weapon` (three levels, then toggles vulcan ↔ laser). |
| Boss patterns | ~L1324–1410 | Bullet-pattern helpers and `BOSS_PATTERNS`, one array of pattern functions per boss. `updateBoss` drives them. |
| Game flow | ~L1441–1506 | `killBoss`, `loseLife`, `endGame`, `togglePause`. |
| Rendering | ~L1507–1639 | `draw()` renders the whole frame, including clouds, sky gradient per theme, and HUD-independent sprites. |
| Loop and start | ~L1640–end | `loop(now)` runs `requestAnimationFrame`; the start button wires up the first game. |

### Game flow in brief

1. A run starts from the overlay with a chosen difficulty.
2. Enemies spawn on a timer whose interval depends on difficulty; `tank` enemies appear from stage 2.
3. Every `KILLS_PER_STAGE` (18) kills triggers a boss warning, then `spawnBoss()` about 1.2 s later. Defeating the boss advances `stage`, and the theme cycles through `THEMES`.
4. Losing all lives ends the run. The best score is written to `localStorage` when beaten.

## Conventions

- **Keep it a single file.** Do not split out modules, add a bundler, or add a `package.json` unless the user asks for it.
- **No external dependencies.** Do not add CDN scripts, fonts, or libraries without explicit approval.
- **Preserve the IIFE and `'use strict'`.** Game state is intentionally private to the closure.
- **Respect reduced motion and quality tiers.** New visual effects should scale with `quality` and be dampened when `reducedMotion` is on (see `screenShake` for the pattern).
- **Accessibility hooks matter.** Announce important state changes through `announce()` (the `srLive` region), and keep the touch controls working alongside keyboard input.
- **Persist settings through the existing `STORAGE_*` keys** rather than inventing new ones, and guard `localStorage` reads with fallbacks as the current code does.
- **Match the existing style:** two-space indentation, single quotes in JS, `const`/`let`, arrow functions for callbacks, and short section comments with `// ---------- Name ----------` headers.

## Controls (for reference when changing input)

- Move: Arrow keys or WASD. Touch: on-screen joystick (left).
- Fire: Space (hold), or the fire button (touch, mouse down).
- Bomb: `X` or Shift, or the bomb button.
- Pause: `P` or Escape.
- Mouse: move to aim/steer on the canvas.

## Verifying changes

There are no automated tests. After editing, at minimum:

1. Open `index.html` in a browser (or a headless Chromium) and confirm there are no console errors on load.
2. Start a run, play through a few kills, trigger a boss (or temporarily lower `KILLS_PER_STAGE` locally, without committing that change), and confirm pause, mute, difficulty selection, and game over all still work.
3. Check the touch controls if the change touches input.

## Git

- Develop on the branch specified for the session (currently `claude/gifted-tesla-d62p5c`). Do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.
