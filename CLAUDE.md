# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static project. Its only real content is **Sky Fighter**, a
Raiden-style vertical shoot-'em-up written as a single self-contained HTML5
canvas page.

| File        | Purpose                                                        |
|-------------|----------------------------------------------------------------|
| `index.html`| The entire game: inline CSS, markup, and JavaScript (~1,670 lines) |
| `README.md` | Minimal title-only readme                                      |

There is no build system, no package manager, no test suite, and no server-side
code. Nothing needs to be installed.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static
server (for example `python3 -m http.server` from the repo root) and visit
`http://localhost:8000/`.

For automated checks, use the pre-installed Playwright/Chromium in the cloud
environment (`require('playwright').chromium.launch()`), not a fresh
`playwright install`.

## Architecture of `index.html`

The file is organized in three blocks:

1. **`<style>`**: CSS only. Colors are hard-coded hex values. The HUD is a
   pill-style bar with heart lives, bomb counters, and a combo popup. The
   start/pause overlay is a glassmorphic card. Stage banners and hit flashes
   are CSS animations. A `body.reduced-motion` class disables most of them.
2. **Markup**: a `<canvas id="gameCanvas">`, the HUD, overlays, and touch
   controls (a joystick move zone, a fire button, and a bomb button).
3. **`<script>`**: the whole game, in a single IIFE-style scope with no
   modules. Key sections, in file order:
   - **Storage keys and config constants** (around lines 460–515):
     `STORAGE_*` keys, `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`,
     `ENEMY_TYPES`, `BOSSES`.
   - **Audio** (`sfx`, `beep`, `noiseBurst`): synthesized with the Web Audio
     API, so there are no audio asset files. Audio is created lazily through
     `ensureAudio()` after a user gesture.
   - **Input**: keyboard (`keys[e.code]`), touch joystick, mouse on the canvas,
     and device-motion controls (toggled by `motionBtn`).
   - **Game state and logic**: `resetGame`, `update(dt)`, `spawnEnemy`,
     `spawnBoss`, `applyPowerUp`, `useBomb`, `fireWeapon`, `loseLife`,
     `endGame`, `togglePause`.
   - **Boss patterns**: `fireRadial`, `fireAimedSpread`, `fireColumns`,
     `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`,
     driven by `updateBoss` and `killBoss`.
   - **Rendering**: `drawPlane`, `drawBossShip`, `drawClouds`, and `draw()`.
   - **Main loop**: `loop(now)` runs a fixed-logical-size game (`BASE_W` 480 ×
     `BASE_H` 720) scaled by `resize()` to fit the window.

### Persistence

Per-browser settings and high score use `localStorage` with these keys:

- `skyfighter.bestScore`
- `skyfighter.muted`
- `skyfighter.difficulty`
- `skyfighter.reducedMotion`

Every access is a bare `localStorage` call. If you add new persisted state, use
the same `skyfighter.*` prefix and keep the read/write pattern consistent. If
you touch these calls, consider wrapping them in `try/catch`, since storage can
be unavailable in private windows or with blocked site data.

### Gameplay constants to know

- Three difficulty levels are defined in `DIFFICULTIES` and selected through
  the in-game buttons (`setDifficulty`).
- Stages advance after `KILLS_PER_STAGE` (18) kills. Each stage ends in a boss
  fight, and the stage banner is shown with `showStageBanner`.
- Two weapons, Vulcan and Laser (toggled via `player.weapon`), each with a
  `player.level` that power-ups raise. At level 3 lasers pierce two targets.
- Smart bombs are limited, clear the screen, and damage bosses.
- A kill-chain score multiplier is managed by `addScore` and `breakChain`.

## Conventions

- **Keep it a single file** unless the user asks for a split. The project is
  deliberately dependency-free and opens by double-clicking `index.html`.
- **No frameworks or external dependencies.** Use vanilla JS, Canvas 2D, and
  Web Audio. The page loads no external scripts, stylesheets, or fonts; the
  favicon is an inline SVG data URI.
- **Match the existing style**: 2-space indentation, `const`/`let`, arrow
  functions for callbacks, and `camelCase` for functions and variables.
  Constants are `UPPER_SNAKE_CASE`.
- **Frame-rate independence**: game logic takes a `dt` argument. Scale movement
  and timers by `dt` rather than assuming a fixed frame rate.
- **Touch and desktop must both work.** Any new control needs a keyboard or
  mouse path and a touch path, and `touch-action: none` must stay on the game
  surface.
- **Respect reduced motion.** New animations should be disabled or simplified
  under `body.reduced-motion`.
- **Keep the logical resolution.** Draw in the `BASE_W` × `BASE_H` coordinate
  space. Do not hard-code pixel sizes that bypass `resize()`.

## Verifying changes

There is no automated test suite. Before reporting a gameplay change as done:

1. Open the page in a headless browser (Playwright with the pre-installed
   Chromium) and confirm there are no console errors on load.
2. Start a game, then exercise the path you changed: movement, firing, a bomb,
   a power-up, a boss, pause/resume, or game over.
3. For layout or HUD changes, check at a phone-sized viewport as well as a
   desktop one.

If you cannot run the browser, say so explicitly rather than claiming the
change works.

## Git

- Development branch for this repo: `claude/gifted-tesla-3ienx1`. Push with
  `git push -u origin <branch>`.
- Do not open a pull request unless explicitly asked.
- Commit messages should be short and imperative, with a body that explains the
  "why" for larger changes.
