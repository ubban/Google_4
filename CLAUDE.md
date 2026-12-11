# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project containing **Sky Fighter**, a Raiden-style
vertical shoot-'em-up that runs in the browser on a `<canvas>`.

- `index.html` — the entire game: markup, CSS, and JavaScript in one file (~1,670 lines).
- `README.md` — minimal placeholder.

There is no build step, no package manager, no bundler, and no test suite.
Nothing needs to be installed.

## Running the game

- Open `index.html` directly in a browser, or serve the directory with any static
  server (e.g. `python3 -m http.server` and visit `http://localhost:8000`).
- The page is designed for both desktop and mobile; the canvas scales to fit the
  viewport (base resolution 480×720, scaled up to 1.6×).

## Controls (as implemented)

| Action        | Desktop                                  | Touch                       |
|---------------|------------------------------------------|-----------------------------|
| Move          | Arrow keys or WASD; mouse steers the ship | Drag the left zone (joystick) |
| Fire          | Space (hold) or click/hold the mouse     | Tap / hold FIRE             |
| Bomb          | X or Shift                               | Tap BOMB                    |
| Pause         | P or Escape                              | Pause button (top bar)      |
| Mute / motion | On-screen buttons in the top bar         | Same                        |

## Code layout inside `index.html`

The file is organized in this order; keep new code in the matching section.

1. **`<style>`** — dark color scheme, HUD (`#hud`, `.stat` pills), overlays, touch
   controls, boss bar, vignette/flash effects, and keyframe animations.
2. **`<body>` markup** — `#container` holds `#gameCanvas`, HUD elements, boss bar,
   stage banner, top-bar buttons, touch controls, and the start/game-over `#overlay`.
3. **Main IIFE `<script>`** (starts around line 425) containing:
   - DOM lookups and `STORAGE_*` localStorage keys (`skyfighter.bestScore`,
     `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`).
   - Accessibility helpers (`announce` for the `aria-live` region, reduced-motion toggle).
   - Adaptive performance: `trackPerf` lowers `quality` (0 full / 1 medium / 2 low)
     when frame times are consistently slow.
   - **Config tables**: `DIFFICULTIES` (easy/normal/hard), `KILLS_PER_STAGE` (18),
     `THEMES` (six stage backgrounds, cycled by stage), `ENEMY_TYPES`
     (grunt, interceptor, tank — gated by `minStage`), `BOSSES` (six bosses, cycled by stage).
   - **Audio**: lazily created `AudioContext`; sound effects are synthesized with
     oscillators and noise bursts (`beep`, `noiseBurst`, `sfx`). No audio files.
   - **Input**: keyboard (`keys`), touch joystick, and mouse handlers.
   - **Game state and logic**: `resetGame`, spawning (`spawnEnemy`, `spawnBoss`,
     `maybeSpawnPowerUp`), drawing (`drawPlane`, `drawBossShip`), collision,
     chain/score multiplier, bombs, lives, stage progression, and the `loop` via
     `requestAnimationFrame`.

## Conventions

- **Single file on purpose.** Keep the game self-contained in `index.html` unless the
  user asks for a restructure. Do not introduce a build tool or framework without
  asking.
- **No external dependencies.** The only external resource is an inline SVG favicon.
  Avoid adding CDN scripts or fonts without explicit approval.
- **Tuning lives in the config tables.** Prefer changing `DIFFICULTIES`, `ENEMY_TYPES`,
  `BOSSES`, or `THEMES` over hard-coding numbers in the update loop.
- **Respect the stored preferences.** Mute, difficulty, best score, and reduced motion
  persist via `localStorage`; wrap any new storage use in try/catch since storage can
  be unavailable (private windows, blocked site data).
- **Accessibility.** Keep `aria-live` announcements for important state changes and
  honor `prefers-reduced-motion` for new screen-shake or flash effects.
- **Mobile first.** Keep `touch-action: none` on the game surface and make sure new
  UI works with the touch controls and safe-area insets.
- **Match the existing style.** Two-space indentation, single quotes in JS, short
  helper functions, and comments only where the intent isn't obvious.

## Verifying changes

There are no automated tests. After editing:

1. Open `index.html` in a browser (or a local static server) and check the browser
   console for errors.
2. Play through at least one full stage: start, fire, collect power-ups, use a bomb,
   and reach the boss.
3. Check the touch layout at a phone-sized viewport if the change touches HUD or
   controls.
4. Check pause, game over, and restart still work.

## Git

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-r0hxvn`).
- Commit with clear messages describing the gameplay or UI change.
- Do not open pull requests unless the user asks for one.
