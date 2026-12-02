# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small static web project. It contains one game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up rendered on a 2D `<canvas>`.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS, and JavaScript in one file (~1,670 lines). |
| `README.md` | Placeholder project title. Not yet a real description. |

There is no build system, package manager, bundler, test suite, or linter. Nothing needs to be installed.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/index.html
```

## Layout of `index.html`

- **`<head>` / `<style>` (lines ~1–361):** all CSS. Includes the HUD, overlays, touch controls, and responsive layout.
- **`<body>` markup (lines ~362–421):** `#container` holds the `#gameCanvas`, the HUD (`#hud`, `#topBar`, `#bossBarWrap`), the `#overlay` start/pause/game-over card, and the `#touchControls` for mobile.
- **`<script>` (lines ~422–1668):** one IIFE (`'use strict'`) containing all game logic. Sections, roughly in order:
  - DOM references and `STORAGE_*` localStorage keys
  - Adaptive quality (`trackPerf`) that lowers effect quality when frame time is high
  - Tuning tables: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`
  - Audio: `ensureAudio`, `beep`, `noiseBurst`, and a `sfx` object of named sounds
  - HUD helpers and screen effects (hearts, bombs, combo pop, stage banner, shake, flash)
  - Resize (fixed 480×720 logical canvas, scaled to fit) and input (keyboard, touch joystick, mouse)
  - Game state: `resetGame`, `update(dt)`, `draw()`, `loop(now)`
  - Drawing: `drawPlane`, `drawBossShip`, `drawClouds`
  - Spawning and combat: `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `fireWeapon`, `useBomb`, `addScore`/`breakChain`
  - Bosses: `BOSS_PATTERNS` (bullet patterns such as radial, spiral, cross, homing) and `updateBoss`/`killBoss`
  - Lifecycle: `loseLife`, `endGame`, `togglePause`

The game loop is `requestAnimationFrame(loop)`. `loop` clamps `dt` to 0.05 s, runs `update(dt)` then `draw()` only when the game is running and not paused.

## Conventions

- **Keep it a single file.** The project is deliberately dependency-free. Do not add a build step, framework, or external CDN dependency without asking.
- **Tune through the tables.** Balance changes belong in `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`, and `BOSS_PATTERNS`, not as magic numbers scattered through `update`/`draw`.
- **Logical resolution is 480×720.** Coordinates in game code assume this size. `resize()` handles scaling; don't change the canvas's internal size elsewhere.
- **Persisted settings use `localStorage` with the `skyfighter.*` prefix** (best score, mute, difficulty, reduced motion). Wrap new storage access in a way that tolerates it being unavailable (private mode, blocked storage).
- **Respect reduced motion.** Screen shake, flashes, and heavy effects should check the `reducedMotion` flag.
- **Keep input symmetric.** Any new keyboard action should also be reachable from touch and/or the on-screen buttons, and the `#controlsHint` text should be updated to match.
- **Accessibility.** Announce important state changes through `announce()` (the `#srLive` live region) rather than only visually.
- Match the existing style: 2-space indentation, single quotes in JS, section comments using `// ---------- Name ----------`.

## Controls (for reference when changing input)

- Move: mouse (steer), arrow keys, or WASD. Touch: drag in the left zone.
- Fire: Space (hold), mouse click, or the FIRE button.
- Bomb: X or Shift, or the BOMB button.
- Pause: P or Esc.

## Verifying changes

There are no automated tests. After editing the game:

1. Open `index.html` in a browser (or serve it locally) and check the browser console for errors.
2. Start a game, then check movement, firing, a bomb, pausing, losing a life, and game over.
3. For balance or boss changes, play through at least one boss fight on each difficulty you touched.
4. For layout changes, check both a desktop-sized window and a narrow phone-sized viewport.

If you add tests or tooling later, document the commands here.

## Git

- Development branch for this work: `claude/gifted-tesla-9rv5tf`. Push there; don't push to other branches without permission.
- Keep commits focused. Don't open a pull request unless asked.
