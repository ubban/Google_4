# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

**Sky Fighter** — a Raiden-style vertical shoot-'em-up that runs in the browser on a 2D canvas. The whole game is a single file: `index.html` (HTML, CSS and JavaScript inline). `README.md` is a placeholder.

Tracked files:

- `index.html` — the entire game (~1,670 lines)
- `README.md` — minimal placeholder

## Running it

There is no build step, package manager, or dependency. Open the file directly:

```sh
xdg-open index.html        # Linux
open index.html            # macOS
```

Or serve the directory with any static server (for example `python3 -m http.server`) and visit `http://localhost:8000/`.

## Testing

There is no test suite, linter, or CI configuration in the repo. Verify changes by loading the game in a browser and playing through the affected path. For UI or rendering changes, check both desktop (keyboard and mouse) and touch layouts. The touch controls only appear when the device reports touch support.

## Code layout (`index.html`)

- **`<style>`** (about lines 10–359) — all CSS. The HUD, overlay card, touch controls, and icon buttons are styled here.
- **`<body>`** (about lines 360–421) — static DOM: the `#gameCanvas` canvas, the HUD (`#hud`), boss bar, stage banner, combo popup, top-bar buttons (mute / reduced motion / pause), touch controls, and the start/pause overlay (`#overlay`) with difficulty buttons.
- **`<script>`** (about lines 422–1667) — one IIFE that holds all game state and logic. Sections, in order:
  - DOM references and `STORAGE_*` keys (`skyfighter.*` in `localStorage`)
  - `quality` / `trackPerf` — adaptive rendering quality based on frame time
  - Config tables: `DIFFICULTIES`, `THEMES` (one per stage, cycled), `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`
  - Audio: `ensureAudio`, `beep`, `noiseBurst`, and the `sfx` table (Web Audio, synthesized — no audio files)
  - HUD helpers: `renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`, `screenShake`
  - Input: keyboard (`keys`), mouse (`canvasPointFromEvent`), virtual joystick and buttons (touch)
  - Game state (`score`, `lives`, `bombCount`, `stage`, `chain`/`multiplier`, …) and `resetGame`
  - Drawing helpers: `drawPlane`, `drawBossShip`, `drawClouds`
  - Spawning and combat: `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `fireWeapon`, `useBomb`, `addScore`/`breakChain`
  - Enemy bullet patterns (`fireRadial`, `fireAimedSpread`, `fireCross`, `fireDoubleRing`, …) used by bosses
  - `update(dt)` — per-frame simulation; `updateBoss(dt)`, `killBoss`, `loseLife`, `endGame`, `togglePause`
  - `draw()` — per-frame rendering
  - `loop(now)` — `requestAnimationFrame` driver; `dt` is clamped to 50 ms

Everything is inside one closure, so nothing is global. Add new code inside that IIFE.

## Game rules worth knowing

- **Difficulty** (`DIFFICULTIES`) sets spawn rate, enemy speed, enemy fire chance, starting lives, starting bombs, and boss HP multiplier. The choice is saved to `localStorage`.
- **Stages**: a stage ends after `KILLS_PER_STAGE` (18) kills and then a boss fights. Bosses cycle through `BOSSES` and their attack patterns. Each stage uses the next entry in `THEMES`.
- **Enemies**: `grunt` (1 HP), `interceptor` (fast, weaves), `tank` (4 HP, appears from stage 2). Enemies can drop power-ups.
- **Power-ups** (`applyPowerUp`): `life` (up to `maxLives`), `bomb` (up to `maxBombs`), and `weapon`. Weapon power-ups raise the weapon level from 1 to 3, then switch between `vulcan` and `laser` and reset to level 1.
- **Chain / multiplier**: consecutive kills build `chain`, which raises `multiplier`. Getting hit breaks the chain.
- **Score / best**: `bestScore` is stored under `skyfighter.bestScore`.
- **Accessibility**: the reduced-motion toggle (`skyfighter.reducedMotion`) disables screen shake, flashes, and pulses. It defaults to the `prefers-reduced-motion` media query. Screen-reader announcements go through `announce()` into the `#srLive` region.
- **Quality scaling**: `trackPerf` drops render quality when the average frame time is above ~40 FPS and restores it when it is above ~56 FPS.

## Conventions

- Keep everything in `index.html`, unless the project grows enough to justify splitting it. Don't add a build step or dependencies without a good reason.
- Match the existing style: 2-space indentation, single quotes in JS, `const`/`let`, and small named helper functions.
- Use the existing `localStorage` keys and wrap storage access the way the current code does, so the game still works when storage is unavailable.
- Keep the game playable on touch devices. Any new control needs a touch path as well as keyboard and mouse.
- Keep the per-frame cost low. Particles and bullets live in plain arrays that are trimmed as they expire; respect `quality` when adding new effects rather than adding unbounded work.

## Git

- Development branch: `claude/gifted-tesla-upnu5n`. Commit and push there.
- Do not open a pull request unless the user asks for one.
