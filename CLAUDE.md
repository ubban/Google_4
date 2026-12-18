# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free web game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up rendered on an HTML5 `<canvas>`.

The entire game lives in one file, `index.html` (~1,670 lines: inline `<style>`, markup, and one inline `<script>` wrapped in an IIFE). `README.md` is a placeholder and contains no project documentation.

There is no build step, package manager, test suite, or linter. Do not add one unless asked.

## Running the game

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- Desktop: mouse steers and clicks to fire; arrows/WASD move; Space fires; X or Shift drops a bomb; P or Esc pauses.
- Mobile/touch: drag on the left zone to fly (virtual joystick), tap FIRE, tap BOMB.

## Code layout (`index.html`)

- **`<style>`**: pill-style HUD (`#hud`, `.stat`), overlay card (`#overlay`, `#overlayCard`), touch controls, vignette/flash effects, and the `heartBeat` keyframes. Uses `clamp()` and `env(safe-area-inset-*)` for responsive sizing.
- **Markup**: `#gameCanvas`, HUD elements, boss bar, combo/stage banners, top-bar buttons (`#muteBtn`, `#motionBtn`, `#pauseBtn`), touch controls, and the start overlay with difficulty buttons (`.diffBtn`, `data-diff`).
- **`<script>`**: a single IIFE with `'use strict'`. Sections, roughly in file order:
  - DOM lookups and `STORAGE_*` keys.
  - Adaptive quality: `trackPerf()` steps `quality` (0 full, 1 medium, 2 low) based on average frame time.
  - Config tables: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled by stage).
  - Audio: lazily created via `ensureAudio()`, with `beep()` and `noiseBurst()` helpers; `muted` is persisted.
  - Rendering helpers: `drawPlane`, `drawBossShip`, `drawClouds`, and the main `draw()`.
  - Simulation: `update(dt)`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `useBomb`, `fireWeapon`, `applyPowerUp`, `updateBoss`, `killBoss`, `loseLife`, `endGame`, `togglePause`.
  - Boss attack patterns: the `BOSS_PATTERNS` array plus `fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`.
  - Main loop: `loop(now)` drives `update` and `draw` with a delta-time.

## Game rules and tunables

- Difficulty (`easy` / `normal` / `hard`) controls spawn rate, enemy speed, enemy fire chance, starting lives, starting bombs, and boss HP multiplier.
- Stages advance after `KILLS_PER_STAGE` (18) kills and end in a boss fight. Bosses are chosen from `BOSSES` and themes from `THEMES`.
- Enemy types gate on `minStage` (`tank` appears from stage 2).
- Power-ups have three types: `life` (red, +1 life up to max), `bomb` (amber, +1 bomb up to max), `weapon` (green). A weapon power-up raises the current weapon's level from 1 to 3; at level 3 it switches between Vulcan and Laser and resets the level to 1.
- Score uses a kill-chain multiplier (`addScore`, `breakChain`).

When changing balance, edit the tables near the top of the script rather than scattering magic numbers through the logic.

## Persistence

Stored in `localStorage` under these keys (all wrapped in plain reads/writes):

| Key | Meaning |
| --- | --- |
| `skyfighter.bestScore` | Best score |
| `skyfighter.muted` | `'1'` when muted |
| `skyfighter.difficulty` | `easy` / `normal` / `hard` |
| `skyfighter.reducedMotion` | `'1'`/`'0'`; defaults to `prefers-reduced-motion` when unset |

Keep these keys stable; renaming them loses players' saved data.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split files. Do not introduce frameworks, bundlers, or CDN dependencies without asking.
- Preserve the IIFE and `'use strict'` wrapper; game state is module-private.
- Respect the reduced-motion setting for any new screen shake, flashes, or pulses (check the `reducedMotion` flag and the `reduced-motion` body class).
- Keep touch and keyboard/mouse input paths in parity when adding controls.
- Keep the HUD and overlay responsive: it must work at phone width without horizontal scroll.
- Accessibility: announce important state changes through `announce()` (the `#srLive` live region).

## Git

- Development branch for this work: `claude/gifted-tesla-p2997x`.
- The initial history is `Initial commit` followed by `Add Sky Fighter: ...`. Write commit messages in the same imperative, descriptive style.
