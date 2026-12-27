# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its one real deliverable is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in a browser canvas.

- `index.html` — the entire game: markup, CSS (inline `<style>`), and JavaScript (one inline `<script>` wrapped in an IIFE with `'use strict'`). About 1,670 lines.
- `README.md` — a one-line project title. Nothing else documents the project yet.

There is no build step, no package manager, no bundler, no test suite, and no linter configuration. Do not add tooling unless the user asks for it.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000/index.html`.

## Code layout inside `index.html`

- **Markup** (≈ lines 360–420): a `<canvas id="gameCanvas">`, a HUD (score, best, multiplier, weapon, hearts, bombs, boss bar, stage banner, combo pop), an overlay for the title, pause and game-over screens, and touch controls (joystick, fire, bomb).
- **Game config** (≈ lines 453–530): `STORAGE_*` keys, `DIFFICULTIES` (easy / normal / hard), `KILLS_PER_STAGE`, `THEMES` (six stage palettes), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES` (six bosses).
- **Audio** (≈ lines 545–680): a lazily created `AudioContext` (`ensureAudio`), with `beep` and `noiseBurst` helpers for sound effects. Muting is persisted.
- **Input** (≈ lines 760–870): keyboard handlers on `window`, the touch joystick, and pointer-to-canvas mapping.
- **Simulation** (≈ lines 870–1500): `resetGame`, `spawnEnemy`, `spawnBoss`, `fireWeapon`, `update(dt)`, power-ups, boss attack patterns (`BOSS_PATTERNS`), `loseLife`, `endGame`, `togglePause`.
- **Rendering** (≈ lines 910–1640): `drawPlane`, `drawBossShip`, `drawClouds`, and `draw()`.
- **Main loop**: `loop(now)` driven by `requestAnimationFrame`, with an adaptive quality level (`trackPerf`) that lowers effects when frame times are high.

Helpers and state are private to the IIFE. Keep new code inside it. Do not add globals.

## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Move | Arrow keys or WASD | Joystick |
| Fire | Space (hold) | Fire button |
| Smart bomb | X or Shift | Bomb button |
| Pause | P or Esc | Pause button |

## Persistence

`localStorage` keys, all prefixed `skyfighter.`:

- `bestScore`: the high score, updated at game over.
- `muted`: `'1'` or `'0'`.
- `difficulty`: `easy`, `normal` or `hard`. Defaults to `normal`.
- `reducedMotion`: `'1'` or `'0'`. If unset, it follows `prefers-reduced-motion`.

Keep these keys and value formats stable. Existing players have saved data under them.

## Conventions

- **Single file.** Keep the game in `index.html` unless the user asks for a split. Do not introduce a framework or a build step.
- **Frame-rate independence.** Game logic takes a `dt` argument. Scale movement and timers by `dt`. Do not hard-code per-frame increments.
- **Accessibility.** Screen-reader status text goes through `announce()`, which writes to the `#srLive` region. Respect reduced motion: use `document.body.classList` `reduced-motion` and the `reducedMotion` flag, and do not add new screen-shake or flashing effects without honouring it.
- **Touch and pointer.** Elements that take touch input set `touch-action: none`. Keep that on new interactive areas.
- **Style.** Match the existing code: two-space indentation, single quotes in JavaScript, `const` by default, arrow functions for callbacks, and short descriptive section comments (`// ---------- Name ----------`).
- **Naming.** Config objects are `UPPER_SNAKE_CASE`. Functions and variables are `camelCase`. Stored keys use the `skyfighter.` prefix.

## Verifying changes

There are no automated tests. After changing game logic or rendering:

1. Open the page in a browser (or use the `run` skill) and check the title screen, start, pause, and game over.
2. Play through at least one stage transition, one boss fight, and one bomb use, since those paths touch the most state.
3. Check the console for errors. Also check the mobile layout with touch controls if the change touches input or layout.

If you cannot run the game in the environment, say so in your summary and describe what you verified by reading the code.

## Git

- Develop on the branch assigned for the session. Do not push to other branches without permission.
- Do not open a pull request unless the user asks for one.
- Commit messages should describe the change in the imperative mood, in the style of the existing history (for example, `Add Sky Fighter: Raiden-style vertical shoot-em-up game`).
