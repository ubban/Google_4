# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only real content is **Sky Fighter**, a
Raiden-style vertical shoot-'em-up that runs in the browser on a 2D `<canvas>`.

- `index.html` is the whole game: markup, CSS (in a `<style>` block), and game logic
  (in one inline `<script>` block starting around line 422). About 1,670 lines.
- `README.md` is a placeholder title only.
- There is no build step, bundler, package manager, framework, or test suite.
- The game makes no network requests. Persistence is `localStorage` only.

## Running and verifying changes

- Open `index.html` directly in a browser, or serve the directory with any static
  server, for example `python3 -m http.server` from the repo root.
- There are no automated tests or linters configured. Verify changes by loading the
  page and playing through the affected behaviour. Check the browser console for errors.
- For touch behaviour, test with device emulation or a real touch device. Touch and
  keyboard code paths are separate.

## Code layout inside `index.html`

- **Configuration constants** (near the top of the script): `DIFFICULTIES`,
  `KILLS_PER_STAGE`, `THEMES` (one per stage, cycled), `ENEMY_TYPES`, and `BOSSES`.
  Balance changes usually belong here, not in the update loop.
- **Storage keys**: `skyfighter.bestScore`, `skyfighter.muted`,
  `skyfighter.difficulty`, `skyfighter.reducedMotion`. Changing a key drops saved
  player data, so treat renames as breaking.
- **Canvas sizing**: fixed logical resolution `BASE_W` x `BASE_H` (480 x 720), scaled
  to fit the window by `resize()`.
- **Audio**: Web Audio API, created lazily by `ensureAudio()`. Sound helpers are
  `beep`, `noiseBurst`, and the `sfx` table. Audio must start from a user gesture.
- **Input**: keyboard (`keydown`/`keyup` on `e.code`), mouse (move to steer, click or
  hold to fire), and touch (drag-left joystick, FIRE and BOMB buttons). Keys: arrows or
  WASD to move, Space to fire, `X` or Shift to bomb, `P` or Escape to pause.
- **Game loop**: `update(dt)` advances state, `updateBoss(dt)` handles boss patterns,
  and `draw()` renders. Boss attack patterns are the `fire*` functions
  (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`,
  `fireHomingSeeded`, `fireDoubleRing`).
- **Performance**: `trackPerf()` samples frame times and sets a `quality` level
  (0 full, 1 medium, 2 low) that reduces effects. Keep new effects compatible with it.
- **Accessibility**: a reduced-motion toggle (screen shake, flashes, pulses) that
  defaults to the OS `prefers-reduced-motion` setting. Game state changes are also
  announced through the `#srLive` live region via `announce()`. Preserve both when
  adding visual effects or messages.

## Conventions

- Keep the game as a single self-contained HTML file unless the user asks for a
  split. Do not add a build step or dependencies without asking.
- Match the existing style: two-space indentation, `const` by default, camelCase
  names, and `UPPER_SNAKE` for configuration constants.
- Do not use `alert`, `confirm`, or `prompt`. Use the existing overlay and HUD elements.
- Keep the layout working at phone width. The HUD and touch controls are sized with
  `clamp()` and `env(safe-area-inset-*)`.
- Keep the page free of external scripts, stylesheets, and fonts unless the user asks
  for them. The current page depends on none.

## Git

- Default development branch for this session: `claude/gifted-tesla-rhxsld`.
- Commit with clear messages that describe the change. Push with
  `git push -u origin <branch>`.
- Do not open pull requests unless the user asks.
