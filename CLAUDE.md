# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-em-up built as a single-page HTML5 canvas app.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (`<style>`, ~lines 10–362), and JavaScript (`<script>`, ~lines 422–end). |
| `README.md` | Minimal placeholder (title only). |
| `CLAUDE.md` | This file. |

There is no build step, package manager, test suite, or bundler. Everything is inline; the game loads no external assets (audio is synthesized with WebAudio).

## Running the game

Open `index.html` directly in a browser, or serve the folder with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Architecture of `index.html`

The script is one IIFE (`(function () { 'use strict'; ... })();`). Within it, the code is organized by `// ---------- Section ----------` comments:

- **Setup / DOM refs**: cached element handles (`canvas`, HUD elements, overlay, touch controls, boss bar).
- **Persistence**: `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Every access must stay wrapped so the game still works when storage is unavailable.
- **Adaptive performance**: `trackPerf(dt)` adjusts effects based on frame timing.
- **Difficulty**: `DIFFICULTIES` table (`easy` / `normal` / `hard`) controls spawn rates, enemy speed, enemy fire chance, starting lives, bombs, and boss HP multiplier.
- **Content tables**: `THEMES` (stage palettes), `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS` (bullet-pattern functions such as `fireRadial`, `fireSpiralBurst`, `fireHomingSeeded`). `KILLS_PER_STAGE` sets wave progression.
- **Audio**: `ensureAudio`, `beep`, `noiseBurst`, plus `EXPLODE_SFX`. Audio is created lazily on the first user gesture.
- **Input**: keyboard (`keys` map), mouse steering toward the pointer, and touch joystick/fire/bomb buttons. Keyboard/joystick input takes priority over mouse steering.
- **Canvas sizing**: `BASE_W = 480`, `BASE_H = 720` logical resolution, scaled in `resize()`.
- **Game state**: `resetGame()`, `update(dt)`, `updateBoss(dt)`, `killBoss()`, `loseLife()`, `endGame()`, `togglePause()`.
- **Rendering**: `draw()` plus helpers `drawPlane`, `drawBossShip`, `drawClouds`.
- **Main loop**: `loop(now)` drives `update` and `draw` each frame.

Keep the game in this single file unless the user asks for a restructure. Do not introduce a build system or external dependencies without explicit approval.

## Controls (for reference when testing)

- Move: arrow keys or `WASD`; the mouse also glides the plane toward the pointer.
- Fire: `Space` (hold) or hold the on-screen fire button on touch devices.
- Bomb: `X` or `Shift` (clears the screen, damages bosses).
- Pause: `P` or `Escape`.

## Conventions

- **Single-file, no dependencies.** Prefer plain JavaScript and the canvas 2D API. Do not add `<script src=...>` or stylesheet links to external CDNs unless the user asks.
- **Match the existing style.** Two-space indentation, single quotes in JS, `const` by default, section headers in the `// ---------- Name ----------` form.
- **Keep the game loop allocation-light.** Avoid creating new objects or arrays per frame in `update`/`draw` where an existing pool or in-place update will do.
- **Preserve accessibility hooks.** The `announce()` helper (writes to the `#srLive` `aria-live` region) and the reduced-motion toggle (`#motionBtn`, controls screen shake / flash / pulse) should keep working when you change UI. Give any new button a `title` or visible text.
- **Respect the difficulty table.** When tuning gameplay, change values in `DIFFICULTIES`, `ENEMY_TYPES`, or `BOSSES` rather than hard-coding numbers in logic.
- **Mobile must still work.** Any new control must have a touch path, and the layout must fit the portrait canvas at phone widths.

## Testing and verification

There is no automated test suite. To verify a change:

1. Open `index.html` in a browser (or serve it locally) and check the browser console for errors.
2. Play through at least one stage and one boss fight on the affected difficulty.
3. Confirm pause, mute, difficulty switching, and best-score persistence across a page reload.
4. For layout changes, check both a desktop viewport and a narrow phone-sized viewport.

If you have Playwright available, a headless smoke test that loads the page and asserts there are no console errors is a reasonable minimal check.

## Git workflow

- Develop on the branch specified by the session (currently `claude/gifted-tesla-o803o4`). Do not push to other branches without permission.
- Do not create pull requests unless the user explicitly asks.
- Commit messages should describe the gameplay or code change in the imperative mood, with a short summary line and a body for anything non-obvious.
