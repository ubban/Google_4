# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs in the browser. The entire game is a single self-contained file, `index.html`, with inline CSS and an inline `<script>`. There are no external libraries, no build step, and no package manager.

Files:

- `index.html` — the whole game (markup, styles, and game logic, about 1,670 lines).
- `README.md` — minimal project title.
- `CLAUDE.md` — this file.

## Running and verifying

- There is no build, install, lint, or test command. Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- For changes to gameplay, HUD, or layout, verify in a real browser at both desktop and phone-sized viewports. The canvas is fixed at 480×720 (`BASE_W`/`BASE_H`) and scaled to fit the window.
- A headless Chromium with Playwright is available in the cloud environment if you need to script checks. Use `--trace off` unless you are debugging a failure.

## Code layout inside `index.html`

All game code sits inside a single `(function () { 'use strict'; ... })()` block that starts near line 425. Key sections, roughly in file order:

- **DOM references** — element lookups at the top of the script (`canvas`, `#hud` pieces, touch controls, overlay).
- **Persistence keys** — `STORAGE_*` constants (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`). Always read and write these through `localStorage`, guarded so a blocked storage environment does not break the game.
- **Tuning tables** — `DIFFICULTIES`, `THEMES`, `ENEMY_TYPES`, `BOSSES`, `KILLS_PER_STAGE`. Most balance changes belong here rather than in the update loop.
- **Audio** — a Web Audio context created lazily by `ensureAudio()`, with `beep`, `noiseBurst`, and a `sfx` table. Sound is muted by the `muted` flag and the mute button.
- **Rendering** — `drawPlane`, `drawBossShip`, and related draw helpers that paint with the 2D canvas context. `trackPerf` adjusts a `quality` level (0 full, 1 medium, 2 low) when frame times slip.
- **Input** — keyboard (`keys` map keyed by `e.code`), mouse, and touch (virtual joystick plus fire and bomb buttons). `isTouchDevice` decides which controls are shown.
- **Game state and loop** — `resetGame()` initializes state. `update(dt)` runs each frame from `loop(now)` via `requestAnimationFrame`. The `running`, `paused`, and `gameOver` flags control progress, and pause is toggled by `togglePause()`.
- **Weapons and enemy fire** — `fireWeapon()` for the player (`vulcan` or `laser`), and `fire*` helpers (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`) that boss attack patterns use.
- **Power-ups** — `maybeSpawnPowerUp()` produces `life`, `bomb`, and `weapon` pickups.

## Controls (for testing)

- Move: arrow keys or WASD. Touch: virtual joystick on the left.
- Fire: Space (hold). Touch: fire button.
- Bomb: X or Shift. Touch: bomb button.
- Pause: P or Escape.

## Conventions

- Keep the game in one file unless the user asks to split it. Do not add a bundler, framework, or dependency without asking.
- Match the existing style: 2-space indentation, single quotes in JS, `const` by default, and small named helper functions.
- Prefer editing the tuning tables over hard-coding numbers in the loop.
- Keep the UI responsive: the HUD uses `clamp()` sizes and wraps on narrow screens, and touch input must keep working at phone width.
- Respect `prefers-reduced-motion`. The `reducedMotion` flag (seeded from the media query, overridable by the user and persisted) scales screen shake down to about 15% and short-circuits some hit and bomb flashes. New visual effects that flash or shake should check this flag.
- Use `announce()` (the live region) for any new state change that a screen reader should hear.
- Keep the game accessible: maintain text contrast on the HUD and do not rely on color alone to convey state.

## Git

- Development branch for this work: `claude/gifted-tesla-vkqq8u`. Commit and push there.
- Commit messages should be short and describe the gameplay or code change.
- Do not open pull requests unless the user asks.
