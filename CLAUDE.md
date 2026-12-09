# CLAUDE.md

Guidance for working in this repository.

## What this is

**Sky Fighter** — a Raiden-style vertical shoot-'em-up that runs in the browser on an HTML `<canvas>`. The entire game is one file: `index.html`.

- `README.md` is a placeholder and has no project description. Treat `index.html` as the source of truth.
- There is no build step, no `package.json`, no bundler, no framework, no test suite, and no linter configured. Do not add any of these unless asked.

## Layout of `index.html`

The file contains three regions, in this order:

1. **`<style>` (lines 10–359)** — all CSS, including the HUD, overlays, touch controls, and theme colors.
2. **`<body>` (lines 361–421)** — the DOM: the `#gameCanvas` canvas, the overlay (`#overlay`, `#startBtn`, stats), HUD elements (score, best, multiplier, weapon, hearts, bombs, boss bar), touch controls (`#touchControls`, `#moveZone`, `#fireBtn`, `#bombBtn`), and the `#srLive` aria-live region.
3. **`<script>` (lines 422–1667)** — one IIFE with `'use strict'`. Everything lives inside it; nothing is exported or attached to `window` except the event listeners.

Within the script, the code is organized roughly as:

| Area | Notes |
| --- | --- |
| DOM refs and `STORAGE_*` keys | Top of the IIFE. |
| Adaptive quality (`trackPerf`) | Measures frame time over 45 frames and steps `quality` 0–2 to reduce effects. |
| Tuning tables | `DIFFICULTIES`, `KILLS_PER_STAGE` (18), `THEMES` (6 sky palettes, cycled per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (6 bosses, `hpMul` each), `BOSS_PATTERNS`. |
| Audio | Web Audio via `ensureAudio()`, with `beep()`, `noiseBurst()`, and the `sfx` table. Audio starts only after a user gesture. |
| Input | Keyboard (`keys` map by `e.code`), touch joystick plus fire/bomb buttons, and mouse on the canvas. |
| Game state | `resetGame()` initializes module-level `let` variables (score, lives, stage, kills, chain/multiplier, arrays such as `enemies`, `bullets`, `enemyBullets`, `powerUps`). |
| Simulation | `update(dt)` handles movement, spawning, collisions, and cleanup. `updateBoss(dt)` drives boss phases. |
| Rendering | `draw()` renders everything to the canvas. `drawPlane`, `drawBossShip`, and `drawClouds` are helpers. |
| Loop | `loop(now)` runs under `requestAnimationFrame`. It clamps `dt` to 0.05 s, calls `trackPerf`, then `update` and `draw` (only when `running && !paused`). |

The logical playfield is **480 × 720** (`BASE_W`, `BASE_H`). `resize()` scales the canvas to fit the viewport, so game coordinates should always use the base size.

## Persistence

Settings and high score use `localStorage` with the keys:

- `skyfighter.bestScore`
- `skyfighter.muted`
- `skyfighter.difficulty`
- `skyfighter.reducedMotion`

The current `localStorage` reads and writes are **not** wrapped in `try/catch`. In private browsing or with blocked storage they can throw. If you touch this code, wrap access in a helper that falls back to in-memory defaults.

## Accessibility

- `announce(text)` writes to `#srLive` for screen readers. Use it for important state changes (stage start, boss warning, game over).
- Reduced motion is honored from `prefers-reduced-motion` by default and can be toggled by the player (`#motionBtn`). Screen shake, flashes, and similar effects should respect `reducedMotion`.
- Mute (`#muteBtn`) and difficulty (`.diffBtn`) are keyboard- and touch-operable buttons. Keep them that way.

## Working conventions

- **Keep it a single file.** Put new CSS in `<style>`, new markup in `<body>`, and new logic inside the existing IIFE, unless the user asks for a split.
- **Preserve the structure of the IIFE.** Don't introduce globals. Keep new tuning values in the existing tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding them in logic.
- **Frame-rate independence.** Movement and timers should use `dt` (seconds), not per-frame counts, unless the surrounding code already does it per frame.
- **Test by playing.** There is no automated test suite. For gameplay or rendering changes, open `index.html` in a browser (or use the `run` skill / Playwright) and check the start screen, a full stage, a boss fight, pause, game over, and the touch layout at phone width.
- **Check for regressions in both input modes.** Changes to controls must work with keyboard, mouse on the canvas, and touch.
- **Don't break the perf fallback.** New particle or effect code should consider `quality` so the game stays playable on slow devices.

## Git

- Develop on the branch `claude/gifted-tesla-21iknh` and push with `git push -u origin claude/gifted-tesla-21iknh`.
- Do not open a pull request unless the user asks for one.
