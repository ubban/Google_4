# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

**Sky Fighter** is a single-file, browser-based, Raiden-style vertical shoot-'em-up. There is no build step, no package manager, and no test suite.

- `index.html` — the entire game: markup, CSS (`<style>`, roughly lines 10–360), and JavaScript (`<script>`, roughly lines 422–1667).
- `README.md` — a stub with only a title.
- No dependencies. Everything (audio, rendering, input) uses browser APIs directly.

## Running it

Open `index.html` in a browser, or serve the directory with any static server, for example:

```
python3 -m http.server 8000
```

There is nothing to install or compile.

## Code layout (inside `index.html`)

The script is one IIFE (`(function () { 'use strict'; ... })();`). Within it, the sections are roughly:

| Area | What it holds |
| --- | --- |
| DOM refs | `const xxxEl = document.getElementById(...)` block at the top |
| Storage keys | `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` (all under the `skyfighter.*` prefix in `localStorage`) |
| Adaptive perf | `trackPerf` adjusts a `quality` level (0–2) from rolling frame times |
| Tuning data | `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage palettes), `ENEMY_TYPES`, `BOSSES` |
| Audio | `ensureAudio`, `beep`, `noiseBurst`, and the `sfx` object. Audio is created lazily on first user gesture. |
| UI helpers | hearts/bombs rendering, combo pop, stage banner, screen shake, flash, difficulty and mute/motion toggles |
| Layout | `resize()` scales a fixed `480×720` logical playfield to the viewport |
| Input | keyboard (`keys` map), virtual joystick and fire/bomb buttons for touch, mouse aim/fire on the canvas |
| Game state | `resetGame()` initialises state; `update(dt)` advances the simulation |
| Entities & combat | `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `applyPowerUp`, `fireWeapon`, `useBomb`, `spawnExplosion`, `addScore` (with combo multiplier via `breakChain`) |
| Boss AI | `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring), `updateBoss`, `killBoss` |
| Lifecycle | `loseLife`, `endGame`, `togglePause` |
| Rendering | `drawPlane`, `drawBossShip`, `drawClouds`, `draw()` |
| Main loop | `loop(now)` — clamps `dt` to 0.05s, runs `update` + `draw` when running and not paused; started via `requestAnimationFrame` |

### Game rules worth knowing

- **Difficulty** (`easy` / `normal` / `hard`) sets spawn rate, enemy speed, enemy fire chance, starting lives and bombs, and a boss HP multiplier.
- **Stages** advance every `KILLS_PER_STAGE` (18) kills. Each stage picks a theme from `THEMES` (cycled), unlocks tougher enemies (`tank` at stage 2+), and ends with a boss from `BOSSES`.
- **Power-ups** (dropped with probability in `maybeSpawnPowerUp`): `life`, `bomb`, and `weapon`. Weapon pickups raise the weapon level to 3, then swap between `vulcan` and `laser`.
- **Bombs** are triggered by `X`, Shift, or the touch/mouse bomb button; they are limited per difficulty.
- **Score** uses a combo chain: kills build a multiplier that breaks via `breakChain`.

### Controls

- Move: arrow keys / WASD (via `keys[e.code]`) or touch joystick / mouse.
- Fire: hold Space (or the fire button). Space's default is suppressed.
- Bomb: `X` or Shift.
- Pause: `P` or `Escape`.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split files. The project is intentionally dependency-free.
- Keep new tuning values in the existing data tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding them in logic.
- Persist user settings through the existing `skyfighter.*` `localStorage` keys; add a new key with the same prefix for any new setting.
- Respect the reduced-motion setting: effects that shake or flash should check `reducedMotion`.
- Announce important state changes for screen readers through `announce()` (the `#srLive` region).
- Use the existing `sfx` / `beep` / `noiseBurst` helpers for sound instead of creating new `AudioContext`s.
- Preserve the two-layer HUD and overlay structure in the markup; the overlay (`#overlay`) is shown for start, pause and game-over states.

## Verifying changes

There are no automated tests or linters. To verify a change:

1. Serve the file and open it in a browser.
2. Play through at least one full stage and one boss on the affected difficulty.
3. Check the console for errors.
4. For touch-related changes, test with device emulation or a touch device.

Gameplay balance changes should be made in the data tables and confirmed by playing.

## Git

- Development branch for this repo: `claude/gifted-tesla-cjx5i8`.
- Commit messages in this repo describe the feature or fix in the imperative mood (e.g. "Add Sky Fighter: ...").
