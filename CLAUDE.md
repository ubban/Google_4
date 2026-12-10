# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in a single HTML file on an HTML5 `<canvas>`.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (`<style>`, ~lines 10–362), and JavaScript (`<script>`, ~lines 422–1667). |
| `README.md` | Placeholder README. |

There is no build step, no package manager, no bundler, no test suite, and no server requirement. Opening `index.html` directly in a browser runs the game.

## Running and verifying

- Run: open `index.html` in a browser (or serve the directory with any static server, e.g. `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by loading the page and playing: check the start overlay, movement, firing, a bomb, pause, a game over, and the stage/boss transitions.
- For syntax-only checks of the inline script, extract it and run `node --check` on the extracted file.

## Code layout inside `index.html`

The JavaScript is one IIFE (`(function () { 'use strict'; ... })();`). Keep new code inside it; do not add globals.

Roughly in order:

1. **DOM references** — `getElementById` lookups at the top.
2. **Storage keys** — `skyfighter.*` keys in `localStorage` (best score, mute, difficulty, reduced motion).
3. **Adaptive performance** — `trackPerf` drops a `quality` level (0 full, 1 medium, 2 low) when frame time is poor.
4. **Config tables** — `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`.
5. **Audio** — a lazily created `AudioContext` (`ensureAudio`), with `beep` and `noiseBurst` helpers. Sound is created procedurally; there are no audio files.
6. **HUD helpers** — hearts, bombs, combo pop, stage banner, screen shake, flash.
7. **Layout and input** — `resize` scales a `480×720` base canvas; keyboard (`keydown`/`keyup`), mouse, and touch joystick/fire/bomb handlers.
8. **Game state** — `resetGame`, `update(dt)`, `draw()`, spawners, scoring/chain, bombs, weapons, power-ups.
9. **Bosses** — `BOSS_PATTERNS` (bullet-pattern functions), `updateBoss`, `killBoss`.
10. **Lifecycle** — `loseLife`, `endGame`, `togglePause`, then the `loop(now)` `requestAnimationFrame` loop and the start button handler.

### Conventions used in this file

- Time-based updates: `update(dt)` receives seconds; `dt` is clamped to `0.05` in the loop. Scale movement and timers by `dt`.
- Entities are plain objects in arrays; removal is done by filtering or swapping, consistent with the existing code.
- Gameplay tuning lives in the config tables at the top of the script. Prefer changing those over hard-coding numbers in logic.
- Accessibility hooks are deliberate: `announce()` writes to a live region, and `body.reduced-motion` gates visual effects. New visual effects should respect `reducedMotion`.
- Keep the game dependency-free. Do not add libraries or CDN links without a clear reason.

## Controls (keep the in-game hint in sync)

- Mouse: move to steer, click/hold to fire.
- Keyboard: Arrows/WASD move, Space fire, X or Shift bomb, P or Esc pause.
- Touch: drag left zone to fly, FIRE and BOMB buttons.

The on-screen hint is `#controlsHint` (around line 417). Update it if controls change.

## Editing guidelines

- Make the smallest change that does the job. The file is a single long script; avoid large reformatting or moving sections, which makes review hard.
- Preserve the `'use strict'` IIFE and the existing naming style (`camelCase` functions and variables, `UPPER_SNAKE` for constants and config tables).
- Do not change the `skyfighter.*` storage key names without a migration. Changing them silently resets players' saved best score, mute, and difficulty.
- Do not introduce `localStorage` access without guarding it for environments where storage is unavailable, if the change touches startup paths.
- Keep the page working at phone width; the touch controls are part of the layout.

## Git workflow

- Default development branch for this session: `claude/gifted-tesla-gunbi4`.
- Commit with clear messages describing the gameplay or code change.
- Do not open pull requests unless explicitly asked.
