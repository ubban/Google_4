# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` holds **Sky Fighter**, a Raiden-style vertical shoot-em-up built as a single-page HTML5 canvas game.

- `index.html` is the entire game: markup, CSS (`<style>`), and JavaScript (`<script>`) in one file (~58 KB).
- `README.md` is a placeholder with no setup instructions.

There is no build step, package manager, test suite, linter, or external dependency. The only external reference is an inline SVG favicon data URI.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/index.html
```

Verify changes in a real browser. There are no automated tests to run.

## Code layout inside `index.html`

The script is a single classic `<script>` block (not a module) with top-level `const`/`function` declarations.

- **Persistence keys** (`localStorage`): `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. The current reads at the top of the script (around lines 517–523) are **not** wrapped in try/catch, so storage failures would throw there. Wrap any new or changed access.
- **Tuning tables**:
  - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rates, enemy speed, shoot chance, starting `lives`, starting `bombs`, and `bossHpMul`.
  - `KILLS_PER_STAGE` (18) controls stage progression.
  - `THEMES`: six sky palettes cycled per stage.
  - `ENEMY_TYPES` and `BOSSES`.
  - `BOSS_PATTERNS`: bullet-pattern generators (radial, spread, columns, spiral, cross, homing, double ring).
- **Audio**: Web Audio synthesis (`ensureAudio`, `beep`, `noiseBurst`, `panFor`). No audio files. Audio starts only after a user gesture (`ensureAudio()`), which browsers require.
- **Rendering**: `draw()` renders everything to one canvas, sized by `resize()` against a fixed logical space of `BASE_W = 480` × `BASE_H = 720`. Helpers include `drawPlane`, `drawBossShip`, and `drawClouds` (parallax layers).
- **Simulation**: `update(dt)` advances the game each frame. `loop(now)` drives the `requestAnimationFrame` loop.
- **Game flow**: `resetGame`, `loseLife`, `killBoss`, `endGame`, `togglePause`.
- **Accessibility**: `announce()` feeds an ARIA live region. `updateMotionBtn()` toggles reduced motion, which affects screen shake and effects.
- **Input**:
  - Keyboard: arrow keys / WASD move, Space fires, `KeyP`/`Escape` pause, `KeyX`/`Shift` bomb.
  - Reduced motion defaults to the `prefers-reduced-motion` media query and can be toggled with the 🎆 button. It shortens screen shake and hides flash, vignette pulse, and banner animations.
  - Mouse: canvas `mousemove` / `mousedown` (`canvasPointFromEvent` maps coordinates to the logical space).
  - Touch: virtual joystick on the move zone, plus fire and bomb buttons.
- **Adaptive quality**: `trackPerf(dt)` samples frame times and steps the `quality` level (0 = full, 1 = medium, 2 = low) when frames run slow.

## Conventions

- Keep the game in one self-contained `index.html` unless the user asks for a split. Do not add a build system, bundler, or framework without a request.
- Use no new external CDN scripts or fonts without asking. The game currently loads nothing external.
- Preserve the logical 480×720 coordinate space. Gameplay values are in logical pixels and frame-scaled by `dt`.
- Put new tuning constants in the existing tables (`DIFFICULTIES`, `THEMES`, `ENEMY_TYPES`, `BOSSES`) rather than as scattered magic numbers.
- Wrap all `localStorage` access in try/catch, including the existing reads. The game must still run when storage is unavailable.
- Keep the game playable on touch devices. Any new control needs a touch equivalent.
- Respect `reducedMotion` for any new screen shake, flash, or particle effect.
- Start audio only from a user gesture.

## Git

- Develop on `claude/gifted-tesla-gvf7y4` and push with `git push -u origin claude/gifted-tesla-gvf7y4`.
- Commit messages should be descriptive and follow the style of the existing history (a short summary line, then a body explaining the why).
- Do not open a pull request unless the user asks for one.
