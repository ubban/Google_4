# CLAUDE.md

Guidance for working in this repository.

## What this is

`Google_4` is a single-page browser game, **Sky Fighter** (a Raiden-style vertical shoot-'em-up). The whole game lives in one file:

- `index.html` (~1,670 lines): inline CSS in `<style>`, markup for the HUD/overlays/touch controls, and one inline `<script>` wrapped in an IIFE with `'use strict'`.
- `README.md`: a stub. Keep it accurate if you touch it.

There is no build step, no package manager, no bundler, no test suite, and no linter configured. Do not add any of these unless asked.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`). No dependencies are fetched; the page is self-contained.

To verify a change, load the page in a browser, start a game, and exercise the path you changed. There are no automated checks to run.

## Code structure (inside `index.html`)

The script is one closure. Key pieces, roughly in file order:

- **DOM references**: all element lookups are done once at the top of the IIFE (`canvas`, `overlay`, HUD spans, touch buttons, etc.). If you add an element that the script needs, add its lookup there too.
- **Persistence**: `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Every read and write should tolerate missing or blocked storage the same way the existing code does.
- **Tuning tables**:
  - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rates, enemy speed, enemy fire chance, lives, bombs, boss HP multiplier.
  - `KILLS_PER_STAGE` (18): kills needed to advance a stage.
  - `THEMES`: sky gradients, cloud and sun colors, and names for each stage's backdrop.
  - `ENEMY_TYPES` and `BOSSES`, plus `BOSS_PATTERNS` (bullet-pattern functions such as radial, spiral, cross, and homing).
- **Audio**: a lazily created `AudioContext` (`ensureAudio`) with synthesized sound through `beep()` and `noiseBurst()`. Sound is suppressed when muted.
- **Game loop**: `loop(now)` runs on `requestAnimationFrame`. It clamps `dt` to 0.05 s, then calls `update(dt)` and `draw()` only while the game is running and not paused.
  - `update(dt)` handles movement, firing, spawning, collisions, power-ups, and bosses.
  - `draw()` renders everything to the canvas, scaled to `BASE_W × BASE_H` (480 × 720) by `resize()`.
- **Input**: keyboard (`keys` map keyed by `KeyboardEvent.code`), mouse/pointer on the canvas, and touch controls (joystick plus FIRE/BOMB buttons, shown when `isTouchDevice` is true).
- **Game state**: `resetGame()` initializes it. `loseLife()`, `endGame()`, `killBoss()`, and `togglePause()` are the main state transitions.
- **Accessibility**: a reduced-motion toggle (`reducedMotion`) that dampens screen shake and similar effects. It defaults to the OS `prefers-reduced-motion` setting until the user chooses. There is also a live region (`srLive`) for announcements via `announce()`.

### Controls (also shown in-game)

- Mouse: move to steer, click to fire. Keyboard: Arrows or WASD to move, Space to fire.
- X or Shift: bomb. P or Esc: pause.
- Touch: drag left to fly, tap FIRE, tap BOMB.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split it. The single-file layout is deliberate for now.
- Follow the existing style: 2-space indentation, single quotes in JS, `const` by default, and small named functions in the IIFE.
- Put new tuning values in the existing tables (`DIFFICULTIES`, `THEMES`, `ENEMY_TYPES`, `BOSSES`) rather than as magic numbers in the logic.
- Don't add external CDNs, fonts, or libraries without a reason. The game currently works fully offline.
- Preserve the `prefers-reduced-motion` and mute behavior when you change effects or audio.

## Git workflow

- Develop on `claude/gifted-tesla-9oomrq`. Push there with `git push -u origin claude/gifted-tesla-9oomrq`. Do not push to `main` without explicit permission.
- Do not open a pull request unless the user explicitly asks for one.
- Commit messages: a short imperative summary line, then a body if the change needs context.
