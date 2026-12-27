# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only substantial content is **Sky Fighter**, a Raiden-style vertical shoot-em-up written as a single self-contained HTML5 canvas page.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (`<style>`), and JavaScript (`<script>`) in one file (~1,670 lines). |
| `README.md` | Minimal project readme. |
| `CLAUDE.md` | This file. |

There is no build step, no package manager, no bundler, no test suite, and no server-side code. Nothing needs to be installed.

## Running the project

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/
```

## Code architecture (`index.html`)

The file is structured top to bottom as:

1. **`<style>`**: all CSS, including the pill-style HUD, glassmorphic overlay card, touch controls, and the low-health vignette / hit flash animations.
2. **Markup**: a single `<canvas id="gameCanvas">` plus HUD and overlay elements (score, best, multiplier, weapon, hearts, bombs, boss bar, pause/mute/motion buttons, touch controls, and a screen-reader live region `srLive`).
3. **One IIFE `<script>`** (`'use strict'`) containing all game logic. Nothing is exported and no globals are created; keep it that way.

Key pieces inside the script, roughly in file order:

- **DOM references** at the top of the IIFE (`const xxxEl = document.getElementById(...)`).
- **Persistence keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`, all stored in `localStorage`. Changing a key name orphans players' saved data, so treat these as a public interface.
- **Tunable config**:
  - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rates, enemy speed, enemy fire chance, starting `lives`, starting `bombs`, and `bossHpMul`.
  - `KILLS_PER_STAGE` (18): kills needed to advance a stage.
  - `THEMES`: six stage backgrounds (sky gradient, cloud and sun colours, display name).
  - `ENEMY_TYPES` and `BOSSES`: enemy and boss definitions.
- **Audio**: `ensureAudio()` lazily creates the `AudioContext` on first user gesture. Sound effects are synthesised with `beep()` and `noiseBurst()`, with stereo panning via `panFor()`. No audio files are loaded.
- **Layout**: `BASE_W = 480`, `BASE_H = 720` define the logical playfield. `resize()` scales the canvas to the viewport.
- **Input**:
  - Keyboard: arrows / WASD move, Space fires, X or Shift drops a bomb, P or Esc pauses.
  - Mouse: move to steer, click to fire, via `canvas` listeners.
  - Touch: a virtual joystick (`joystickStart/Move/End`) on the left, a FIRE button, and a BOMB button.
- **Simulation**: `resetGame()` initialises state; `update(dt)` advances everything; `spawnEnemy()`, `spawnBoss()`, `maybeSpawnPowerUp()`, `fireWeapon()`, `useBomb()`, `applyPowerUp()`, `addScore()` / `breakChain()` handle gameplay.
- **Boss patterns**: `BOSS_PATTERNS` is an array of bullet-pattern functions (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`). `updateBoss()` cycles through them.
- **Rendering**: `draw()` renders each frame, using `drawPlane()`, `drawBossShip()`, and `drawClouds()` for parallax layers.
- **Main loop**: `loop(now)` clamps `dt` to 50 ms, calls `trackPerf()` (an adaptive `quality` level that drops visual detail when frame time is high), then `update` and `draw` while the game is running and not paused.

### Conventions to preserve

- **Frame-rate independence**: all motion and timers use `dt` in seconds. Do not introduce per-frame constants that assume 60 fps.
- **Reduced motion**: visual effects like screen shake and flashes respect the `reducedMotion` setting (`screenShake`, `flashHit`, etc.). New effects that move the camera or flash the screen should honour it too.
- **Accessibility**: important state changes are announced via `announce()` into the `srLive` live region. Existing announcements cover stage/boss transitions, lives remaining, game over, and the reduced-motion toggle. Use it for new important state changes.
- **Quality gating**: heavy effects should consider the current `quality` level.
- **Single file**: keep CSS, markup and JS in `index.html` unless the user asks for a split. Do not add a build step or external dependencies without asking.

## Making changes

- Prefer small, targeted edits. The file is one long IIFE, so read the surrounding section before editing.
- Verify gameplay changes by actually running the page (a headless browser works) rather than relying on reading the code. Check the console for errors, and test at least one desktop and one touch-sized viewport if the change touches layout or input.
- Game balance lives in the constant tables listed above. Prefer changing those over hard-coding numbers in logic.
- Do not remove the `localStorage` keys or change their names without a migration plan.

## Git

- Default development branch for this work: `claude/gifted-tesla-cb22eb`.
- Commit messages should be short and imperative, with a body for anything non-trivial (the existing history uses this style, e.g. "Add Sky Fighter: Raiden-style vertical shoot-em-up game").
- Do not create pull requests unless explicitly asked.
