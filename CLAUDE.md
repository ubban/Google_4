# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only app is **Sky Fighter**, a
Raiden-style vertical shoot-'em-up built as a single self-contained HTML5
canvas page.

- `index.html` — the whole game: markup (`<body>` HUD and overlays), CSS in a
  `<style>` block, and game logic in one IIFE `<script>` block.
- `README.md` — minimal project readme.
- No build step, no package manager, no test suite, no dependencies.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static
file server (for example `python3 -m http.server`). No install step is needed.

## Code layout (inside `index.html`)

- **Config tables** near the top of the script: `DIFFICULTIES` (spawn rate,
  enemy speed, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES`,
  `ENEMY_TYPES`, `BOSSES`.
- **Persistence** via `localStorage` under keys prefixed `skyfighter.`
  (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Changing a key name
  will orphan players' saved data, so treat these as a stable interface.
- **Audio**: Web Audio helpers `beep()` and `noiseBurst()`; the context is
  created lazily in `ensureAudio()` after a user gesture.
- **Game state and loop**: `resetGame()`, `update(dt)`, `draw()`, and the
  `requestAnimationFrame` driver `loop(now)`. Rendering helpers include
  `drawPlane()`, `drawBossShip()`, and `drawClouds()`.
- **Weapons and power-ups**: `fireWeapon()` (Vulcan/Laser, 3 levels),
  `applyPowerUp()`, `useBomb()`.
- **Bosses**: `BOSS_PATTERNS` is an array of attack-pattern functions
  (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`,
  `fireCross`, `fireHomingSeeded`, `fireDoubleRing`) driven by `updateBoss()`.
  `killBoss()` advances the stage.
- **Input**: keyboard (`WASD`/arrows to move, `Space` to fire, `X`/`Shift` for
  a bomb, `P`/`Esc` to pause) and touch (joystick in `moveZone`, fire and bomb
  buttons). Pointer coordinates are mapped through `canvasPointFromEvent()`.
- **Layout scaling**: the canvas uses a fixed logical size (`BASE_W` 480 ×
  `BASE_H` 720) and is scaled to fit by `resize()`.
- **Accessibility**: a reduced-motion setting and a polite live region via
  `announce()` for screen readers.

## Conventions

- Keep the game as a single file unless the user asks for a split. Do not add a
  build tool, framework, or package manager without explicit approval.
- Match the existing style: 2-space indentation, `const`/`let`, plain ES2017+
  JavaScript, no modules, no transpilation.
- Game tuning lives in the config tables; prefer changing those over hard-coding
  numbers in logic.
- Keep the logical canvas size and touch/keyboard controls working on both
  desktop and mobile when changing input or layout code.
- Preserve existing `localStorage` key names.

## Verifying changes

There are no automated tests. After changing game code:

1. Open `index.html` in a browser (or a static server) and check the browser
   console for errors.
2. Play through at least one stage: movement, firing, a bomb, a pause/resume,
   a power-up pickup, and a stage transition into the boss.
3. Check the touch controls with a mobile viewport if input or layout changed.
4. Confirm the best score, mute, difficulty, and reduced-motion settings persist
   across a page reload.

## Git workflow

- Develop on the branch designated for the session (currently
  `claude/gifted-tesla-gu86m4`). Do not push to other branches without
  permission.
- Write commit messages in the imperative mood with a short summary line, and
  describe gameplay or UI changes in the body.
- Do not create pull requests unless explicitly asked.
