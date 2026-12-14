# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a single-file browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up rendered on an HTML5 `<canvas>`.

- `index.html` (~1,670 lines) — the entire game: markup, CSS in one `<style>` block, and vanilla JavaScript in one `<script>` block wrapped in an IIFE (`(function () { 'use strict'; ... })()`).
- `README.md` — a one-line title. No build, package, or test tooling exists.

There is no build step, no bundler, no dependencies, and no test suite. To run the game, open `index.html` in a browser (or serve the directory with any static server).

## Repository layout

```
.
├── index.html   # The whole game (HTML + CSS + JS)
├── README.md    # Title only
└── CLAUDE.md    # This file
```

Keep the game in a single self-contained file unless the user asks for a restructure. Do not add a package manager, bundler, or framework without explicit request.

## Architecture of `index.html`

All game code lives inside one IIFE. Major sections, in source order:

| Section | Purpose |
|---|---|
| DOM lookups | Caches elements by id (`canvas`, `#hud` pieces, overlay, touch controls, boss bar). |
| Storage keys | `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. |
| Adaptive performance | `trackPerf` averages the last 45 frame times and steps `quality` (0 full, 1 medium, 2 low). |
| Config tables | `DIFFICULTIES`, `THEMES` (6 sky palettes), `ENEMY_TYPES`, `BOSSES` (6 bosses), `KILLS_PER_STAGE = 18`. |
| Audio | Lazily creates an `AudioContext` on first user gesture (`ensureAudio`); SFX built from `beep` and `noiseBurst`. |
| HUD helpers | `renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`, `screenShake`, `flashHit`/`flashBomb`. |
| Resize | Fixed logical resolution `BASE_W × BASE_H` = 480 × 720, CSS-scaled to fit the window (max scale 1.6). |
| Input | Keyboard, touch joystick + fire/bomb buttons, and mouse drag on the canvas. |
| Game state | `resetGame`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `spawnExplosion`, `addScore`/`breakChain`. |
| Weapons & bombs | `fireWeapon` (Vulcan and Laser, 3 levels each), `useBomb` (clears the screen, damages bosses). |
| Update / draw | `update(dt)` advances simulation; `draw()` renders everything; `loop(now)` drives both via `requestAnimationFrame`. |
| Boss | `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring) run by `updateBoss`; `killBoss`. |
| Lifecycle | `loseLife`, `endGame` (persists best score), `togglePause`. |

### Core loop

`loop(now)` clamps `dt` to 0.05 s, calls `trackPerf`, and when the game is `running && !paused` calls `update(dt)` then `draw()`. Simulation is frame-rate-dependent only through `dt`; keep new motion code `dt`-scaled.

### Game flow

1. Overlay shows the title and difficulty choice. `startBtn` calls `resetGame()`.
2. Enemies spawn on a timer. The interval starts at `DIFFICULTIES[...].spawnBase`, drops toward `spawnMin` as `difficultyRamp` grows, and never goes below `spawnMin`.
3. After `KILLS_PER_STAGE` (18) kills in a stage, `bossWarned` is set and a boss spawns 1.2 s later. Its health bar is shown in `#bossBarWrap`.
4. Defeating the boss (`killBoss`) advances `stage` and shows the stage banner. The sky theme is `THEMES[(stage - 1) % THEMES.length]`, so it cycles through six palettes.
5. Losing all lives calls `endGame()`, which updates `bestScore` in `localStorage` if beaten and shows the overlay.

### Power-ups

Dropped by `maybeSpawnPowerUp` with these probabilities per kill (roll `r`):

- `life` — `r < 0.06`: +1 life, capped at `maxLives`.
- `bomb` — `0.06 ≤ r < 0.14`: +1 bomb, capped at `maxBombs`.
- `weapon` — `0.14 ≤ r < 0.34`: raises weapon level 1→3; past level 3 it toggles Vulcan ↔ Laser and resets to level 1.

### Difficulty

`DIFFICULTIES` defines `easy`, `normal` (default), and `hard`, each setting spawn rate, enemy speed, enemy shoot chance, starting lives, starting bombs, and a boss HP multiplier. The selection is stored in `localStorage` under `skyfighter.difficulty`.

## Controls

| Action | Keyboard | Touch |
|---|---|---|
| Move | Arrow keys / WASD | Left-side joystick |
| Fire | Hold Space | Fire button (hold) |
| Bomb | `X` or Shift | Bomb button |
| Pause | `P` or Escape | Pause button |
| Pointer | Mouse move over canvas positions the ship; mouse-down on canvas or fire button fires | — |

Touch controls are enabled only when `ontouchstart` or `maxTouchPoints > 0` is detected.

## Persistence

Only four keys are written to `localStorage`. The current code reads and writes them without try/catch, so storage that is blocked or unavailable (some private-browsing modes) can throw. Guard any new storage access, and consider guarding the existing calls when you touch them.

| Key | Values |
|---|---|
| `skyfighter.bestScore` | Number |
| `skyfighter.muted` | `'1'` or `'0'` |
| `skyfighter.difficulty` | `easy` \| `normal` \| `hard` |
| `skyfighter.reducedMotion` | `'1'` or `'0'`; defaults to the OS `prefers-reduced-motion` setting when unset |

When reduced motion is on, screen shake is scaled to 15% of its magnitude and capped at 0.1 s, and hit/bomb flashes are skipped.

## Accessibility

- `#srLive` is an ARIA live region. Announce important state changes (stage, game over, new best) with `announce(text)`.
- Respect `reducedMotion` for any new screen shake, flash, or pulsing animation.
- Keep HUD text legible over any sky theme; the HUD uses text-shadow and translucent pills.

## Conventions for editing this code

- **Single file.** Add CSS to the `<style>` block and JS inside the existing IIFE. Do not split into modules unless asked.
- **Keep tuning in the config tables.** Enemy stats, boss HP multipliers, difficulty values, and themes belong in `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, and `THEMES`, not hard-coded in update logic.
- **Use `dt`** for all time-based movement, cooldowns, and timers.
- **Do not introduce `innerHTML` with dynamic data.** Use `textContent` for scores, names, and labels.
- **Pointer and touch parity.** Any new control needs both keyboard and touch paths, and touch handlers should call `preventDefault` where the existing ones do.
- **Audio starts on gesture.** Call `ensureAudio()` from input handlers; do not create an `AudioContext` on page load.
- **Preserve the adaptive quality system.** If you add expensive draw work, check whether it should respect `quality`.

## Verifying changes

There is no automated test or lint setup. Verify changes by:

1. Opening `index.html` in a browser and playing through at least one stage transition and one game over.
2. Checking the browser console for errors on load and during play.
3. Testing on a narrow viewport and with touch emulation for any layout or input change.
4. Confirming the best score and difficulty persist after reload.

If the user wants automated checks, propose adding them rather than assuming they exist. Playwright is available in the cloud environment (`require('playwright')`, Chromium at `/opt/pw-browsers/chromium` if needed).

## Git

- Default branch: `main`. Development in this session happens on `claude/gifted-tesla-y9dnlj`.
- Write clear commit messages describing the gameplay or code change.
- Do not open pull requests unless the user asks.
