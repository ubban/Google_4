# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

**Sky Fighter** is a single-file, browser-based vertical shoot-'em-up (Raiden-style). The entire game lives in `index.html`: markup, CSS, and one inline `<script>` IIFE. There is no build step, no package manager, no test suite, and no external dependencies.

Other files:
- `README.md` — a stub (title plus a stray timestamp line). Not documentation of the game.
- `.git/` — the repository history.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server, e.g. `python3 -m http.server` and visit `http://localhost:8000`. No install or compile step is needed.

## Repository layout

```
index.html   # the whole game: <style> (~lines 10–362), <body> markup incl. <canvas id="gameCanvas"> (~363),
             # and one <script> IIFE (~422 to end)
README.md    # stub
```

Inside the script, the code is organized by comment-banner sections:

| Section | Approx. location | Contents |
|---|---|---|
| DOM refs and storage keys | ~426–466 | `getElementById` lookups; `STORAGE_*` keys |
| Adaptive performance | ~473–483 | `trackPerf` drops render `quality` (0 full, 1 medium, 2 low) when frame time is poor |
| Config tables | ~485–515 | `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES` |
| Settings UI | ~529–743 | mute, reduced motion, difficulty buttons |
| Audio | ~545–678 | lazy `AudioContext` (`ensureAudio`), `beep`, `noiseBurst`, pan helpers |
| HUD / effects | ~680–752 | hearts, bombs, flashes, combo pop, stage banner, screen shake |
| Layout and input | ~753–866 | `resize()` (480×720 logical canvas), keyboard, touch joystick, fire/bomb buttons, mouse |
| Game state | ~864–912 | `resetGame()` and the module-level state (`player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`, `boss`) |
| Entities and spawning | ~913–1147 | `drawPlane`, `drawBossShip`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `useBomb`, `fireWeapon` |
| Update loop | ~1148–1303 | `update(dt)` — movement, firing, collisions, scoring |
| Power-ups | ~1304–1323 | `applyPowerUp` (`life`, `bomb`, `weapon`) |
| Boss patterns | ~1324–1440 | `fire*` pattern helpers, `BOSS_PATTERNS`, `updateBoss`, `killBoss` |
| Game flow | ~1456–1506 | `loseLife`, `endGame`, `togglePause` |
| Rendering | ~1507–1639 | `drawClouds`, `draw()` |
| Main loop | ~1640–end | `loop(now)` via `requestAnimationFrame` |

Use these as search anchors; line numbers will drift as the file changes.

## Game rules and tuning (where to change them)

- **Difficulty** (`DIFFICULTIES`): `easy`, `normal` (default), `hard`. Each sets `spawnBase`, `spawnMin`, `enemySpeed`, `enemyShootChance`, `lives`, `bombs`, and `bossHpMul`.
- **Stages**: each stage requires `KILLS_PER_STAGE` (18) stage kills; then a boss spawns. Defeating the boss (`killBoss`) increments `stage`, and `showStageBanner` announces it.
- **Themes**: `THEMES[(stage - 1) % 6]` sets the sky palette.
- **Enemies** (`ENEMY_TYPES`): `grunt`, `interceptor` (weaves, faster), `tank` (4 HP, unlocks at stage 2). `minStage` gates spawning.
- **Bosses** (`BOSSES`): six bosses (VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN), chosen by `BOSSES[(stage - 1) % 6]` in `spawnBoss`; each has an `hpMul`. Attack patterns live in `BOSS_PATTERNS`.
- **Power-ups** (dropped by `maybeSpawnPowerUp`): `life` (red), `bomb` (amber), `weapon` (green; raises weapon level).
- **Scoring**: `addScore` applies a chain multiplier that `breakChain` resets.
- **Lives and bombs**: `loseLife` and `useBomb`; bomb count comes from the difficulty table.

## Controls

- **Keyboard**: Arrow keys or WASD to move; Space to fire (held); `X`, Shift to use a bomb; `P` or Escape to pause.
- **Touch**: left-side virtual joystick (`moveZone`), fire button, bomb button.
- **Mouse**: move over the canvas to steer (`mousemove`); press on the canvas to fire, release anywhere to stop (`mouseup` on window). The fire button also works with the mouse.

## Persistence

All state is in `localStorage`, under these keys (keep the names stable; changing one silently resets players' saved values):

| Key | Value |
|---|---|
| `skyfighter.bestScore` | number |
| `skyfighter.muted` | `'1'` / `'0'` |
| `skyfighter.difficulty` | `easy` / `normal` / `hard` |
| `skyfighter.reducedMotion` | `'1'` / `'0'`; if unset, defaults to the `prefers-reduced-motion` media query |

## Accessibility

- A hidden `aria-live` region (`srLive`) is updated via `announce(text)` for screen readers.
- Reduced-motion mode toggles a `reduced-motion` class on `<body>`, which hides flashes, vignette, combo pops, and stage banners via CSS. `screenShake` also dampens its magnitude and duration when `reducedMotion` is set.
- Keep new HUD text and status changes routed through `announce` where they matter.

## Conventions

- Keep everything in the single `index.html` unless the user asks to split it. Do not introduce a bundler, framework, or npm dependencies without discussion.
- The script runs inside `'use strict'` in an IIFE. Do not leak globals; keep helpers inside the IIFE.
- Game logic is frame-based with a delta time `dt`. Speeds are in logical pixels per second on the 480×720 canvas. Scale with `dt`, not frame count.
- Use `ctx` 2D drawing directly; there is no sprite system. Respect `quality` when adding expensive effects (particles, gradients, glows).
- Preserve the `localStorage` key names. Renaming a key silently resets saved values for players.
- Match the existing style: two-space indentation, single quotes, `const`/`let`, short helper functions, banner comments for sections.

## Verifying changes

There is no automated test or lint setup. Verify by:
1. Opening `index.html` in a browser (or a static server) and checking the browser console for errors.
2. Playing through: start, move/fire, collect a power-up, trigger a bomb, reach a stage change, fight a boss, lose a life, game over, pause/resume.
3. Toggling mute, reduced motion, and difficulty, and reloading to confirm they persist.
4. Checking touch controls at a narrow viewport when touching input code.

If you can run a headless browser (e.g. Playwright with the pre-installed Chromium), a smoke test that loads the page and starts a game is a good check.

## Git

- Develop on the branch assigned for the session; do not push to other branches without permission.
- Commit messages in this repo are short, imperative summaries (see `git log`).
