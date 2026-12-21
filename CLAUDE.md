# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free web project. Its only real content is
**Sky Fighter**, a Raiden-style vertical shoot-em-up built as a single-page
HTML5 canvas app.

| File        | Purpose                                                        |
|-------------|----------------------------------------------------------------|
| `index.html`| The entire game: markup, CSS (`<style>`), and JS (`<script>`) |
| `README.md` | Minimal placeholder (title only)                               |

There is no build step, no package manager, no bundler, and no test suite.
Open `index.html` directly in a browser to play.

## Repository layout and branches

- `main` is the base branch. It holds the initial commit.
- Development for this session happens on `claude/gifted-tesla-b65nij`.
- Push with `git push -u origin <branch>`. Do not push to other branches
  without explicit permission.
- Do not create pull requests unless the user explicitly asks for one.

## Sky Fighter architecture

All game code lives in one IIFE inside `index.html`'s `<script>` block
(`'use strict'`). Keep it that way unless the user asks for a split; there is
no module system in use.

Major sections, in the order they appear in the script:

1. **DOM references and storage keys.** Element lookups by ID at the top.
   `localStorage` keys are prefixed `skyfighter.` (`bestScore`, `muted`,
   `difficulty`, `reducedMotion`).
2. **Adaptive performance.** `trackPerf` samples frame times and steps a
   `quality` level (0 full, 1 medium, 2 low) to keep frame rate up.
3. **Tuning tables.** `DIFFICULTIES` (spawn rate, enemy speed and fire
   chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES`
   (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), and
   `BOSSES` (six bosses, cycled by stage).
4. **Audio.** Web Audio synthesis (`beep`, `noiseBurst`, `sfx`). Audio is
   created lazily by `ensureAudio()`, which is called from user input.
5. **HUD and feedback.** Hearts, bombs, combo pop-ups, stage banner, screen
   shake, hit flash, and an `announce()` helper that feeds the `srLive`
   aria-live region.
6. **Input.** Keyboard, mouse (canvas), and touch (virtual joystick plus fire
   and bomb buttons). Keys are tracked in a `keys` map keyed by `e.code`.
7. **Game state.** `resetGame()`, `update(dt)`, `spawnEnemy`, `spawnBoss`,
   `applyPowerUp`, `useBomb`, `fireWeapon`, `loseLife`, `endGame`,
   `togglePause`.
8. **Boss patterns.** `BOSS_PATTERNS` is a list of bullet-pattern functions
   (radial, aimed spread, columns, spiral, cross, homing, double ring).
   `updateBoss` and `killBoss` drive them.
9. **Rendering.** `drawPlane`, `drawBossShip`, `drawClouds`, and `draw()`.
   Drawing is canvas-only; there is no DOM rendering of game objects.
10. **Main loop.** `loop(now)` clamps `dt` to 50 ms and runs `update` and
    `draw` only when running and not paused.

### Game rules worth knowing

- Controls: move with arrow keys or WASD (or the touch joystick); fire with
  Space (or hold the fire button / mouse); bomb with X or Shift (or the bomb
  button); pause with P or Escape.
- Kill chains build a score multiplier. Breaking the chain resets it.
- Each stage spawns a boss after `KILLS_PER_STAGE` (18) kills. The boss has a
  health bar and is chosen as `BOSSES[(stage - 1) % 6]`; the sky theme is
  chosen the same way from `THEMES`.
- Enemies and bosses are sized and balanced through the tuning tables above,
  so change balance there rather than in the update logic.

## Conventions

- **Single file.** Keep HTML, CSS and JS in `index.html` unless asked to
  restructure.
- **No dependencies.** Do not add libraries, CDN links, or a build tool
  without asking. Plain browser APIs only.
- **Naming.** `camelCase` for functions and variables, `UPPER_SNAKE_CASE` for
  constant tables and storage keys, and `skyfighter.*` for `localStorage`.
- **Tuning changes.** Prefer editing the constant tables over hard-coding
  numbers in functions.
- **Accessibility.** Preserve the `prefers-reduced-motion` handling
  (`reducedMotion`, the `reduced-motion` body class), the aria-live
  announcements, and keyboard operability when changing UI.
- **Responsiveness.** The canvas is sized by `resize()` against a fixed
  `BASE_W` x `BASE_H` (480 x 720) logical resolution. Keep touch controls
  working on narrow screens.
- **Persistence.** Only the best score and the three settings (mute,
  difficulty, reduced motion) are persisted in `localStorage`. Storage can be
  unavailable or throw (private windows, blocked site data), so wrap any new
  storage access in `try/catch` and keep the game working without it.

## Verifying changes

There is no automated test or lint setup. To check a change:

1. Open `index.html` in a browser (or serve the folder with any static
   server) and confirm there are no console errors.
2. Play through a start, a stage clear, a boss fight, a bomb, a pause/resume,
   and a game over.
3. Check the mobile layout and touch controls at a narrow viewport when the
   HUD or controls change.
4. For visual or balance changes, state clearly what was and was not
   exercised.

Syntax-check the inline script if you can, for example by extracting the
`<script>` block and running `node --check` on it.

## Git and commits

- Write short, imperative commit subjects that describe the change (the
  existing history uses this style, for example "Add Sky Fighter: ...").
- Keep commits focused. Do not commit secrets or local settings files.
- Do not force-push shared branches.
