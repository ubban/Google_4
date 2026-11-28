# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single-page HTML5 canvas game.

- `index.html` — the entire game: markup, CSS, and JavaScript in one file (~58 KB, ~1,700 lines).
- `README.md` — a stub (title plus a stray timestamp line). Not user-facing documentation.
- No build system, package manager, test suite, or linter is configured.

## Repository layout

```
.
├── index.html   # Complete game (inline <style> + inline <script>)
├── README.md    # Stub
└── CLAUDE.md    # This file
```

## Running the game

There is nothing to build or install. Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/
```

## Architecture of `index.html`

**Markup (`<body>`)**
- `#container` holds `#gameCanvas` (the play field), plus overlay layers `#vignette` (low-health pulse) and `#flash` (hit/bomb flash).
- `#hud` shows score, best, multiplier (`#mult`), weapon name and level, hearts (lives), and bombs. `#bossBarWrap` is the boss health bar. `#comboPop` and `#stageBanner` are transient text.
- `#topBar` has mute (`#muteBtn`), reduced-motion toggle (`#motionBtn`), and pause (`#pauseBtn`).
- `#touchControls` is the mobile UI: a left-side joystick zone (`#moveZone`), `#fireBtn`, and `#bombBtn`.
- `#overlay` / `#overlayCard` is the title, difficulty (`.diffBtn`), and game-over screen, with `#startBtn`.
- `#srLive` is an `aria-live` region for screen-reader announcements.

**Script (single IIFE, `'use strict'`)**

All game code lives inside one immediately-invoked function. Nothing is exported to `window`.

- **Config constants:** `DIFFICULTIES` (easy / normal / hard: spawn rates, enemy speed and fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six sky palettes, one per stage cycle), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled by stage), `BOSS_PATTERNS` (bullet-pattern functions such as radial, spiral, cross, homing).
- **Persistence:** `localStorage` keys prefixed `skyfighter.` — `bestScore`, `muted`, `difficulty`, `reducedMotion`.
- **Audio:** a Web Audio API synth (`beep`, `noiseBurst`, `sfx`); audio is created lazily by `ensureAudio()` on first user gesture.
- **Adaptive quality:** `trackPerf()` watches frame time over 45 frames and steps `quality` between 0 (full), 1 (medium), and 2 (low).
- **Input:** keyboard (`keys` map keyed by `e.code`), mouse steering and click-to-fire on the canvas, and touch joystick and buttons.
- **Canvas sizing:** the internal resolution is fixed at `BASE_W × BASE_H` = 480 × 720. `resize()` scales the CSS size to fit the window (capped at 1.6×).
- **Simulation:** `update(dt)` advances entities, collisions, spawning, power-ups, and stage progression. `updateBoss(dt)` handles boss phases. `draw()` renders everything; `drawPlane` and `drawBossShip` are the sprite routines.
- **Main loop:** `loop(now)` clamps `dt` to 0.05 s, calls `trackPerf`, then `update` and `draw` while running and not paused, and re-queues itself with `requestAnimationFrame`.

Keep changes inside the existing IIFE and follow its style. Do not add globals.

## Controls (as shipped)

| Action | Desktop | Mobile |
|---|---|---|
| Move | Mouse (steer), Arrow keys / WASD | Drag on left zone (joystick) |
| Fire | Click / hold, Space | Hold FIRE |
| Bomb | X or Shift | Tap BOMB |
| Pause | P or Esc (or the pause button) | Pause button |

## Conventions

- **Single file.** Keep the game in `index.html` unless the user asks for a split. Do not introduce a build step, bundler, or framework without being asked.
- **No dependencies.** The game uses no external libraries and no CDN links. Keep it that way.
- **Style.** Match the existing code: two-space indentation, single quotes in JS, `const` by default, ES2015+ arrow functions, and `UPPER_SNAKE_CASE` for config tables.
- **Accessibility.** Preserve the reduced-motion path (`reducedMotion` class on `<body>`, which disables shake, flash, and pulse), the `aria-live` announcements, and the `title` attributes on icon buttons.
- **Mobile.** Preserve `touch-action: none`, the `touchControls` layout, and the safe-area insets in the HUD. Test layout changes at phone width.
- **Persistence keys.** If you rename a `skyfighter.*` storage key, existing players lose their saved best score and settings. Only do so deliberately, and mention it in the commit.

## Verifying changes

There are no automated tests. For any gameplay or rendering change:

1. Open `index.html` in a browser (or serve it locally) and check the console for errors.
2. Play through at least one stage transition and one boss fight on normal difficulty.
3. Check the game-over screen, the best-score update, and reload persistence.
4. For layout changes, check desktop and a narrow phone-width viewport.

If you have a headless browser available, you can script these checks, but the repo does not provide a harness for it.

## Git

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-9tljnh`). Do not push to other branches without explicit permission.
- Write commit messages in the imperative mood with a short summary line. The existing history uses a descriptive summary followed by bullet points for details.
- Do not open a pull request unless the user explicitly asks for one.

## Known gaps

- `README.md` is a placeholder and does not describe the project. Replace it with a real description if the user wants one.
- There is no `.gitignore`, license file, or test setup.
