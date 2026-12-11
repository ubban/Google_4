# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up, implemented as a single self-contained file:

- `index.html` (~1,670 lines): all HTML, CSS, and JavaScript for the game, inline in one `<script>` block. Rendering is on a `<canvas id="gameCanvas">`, base logical size 480×720, scaled to fit.
- `README.md`: a one-line placeholder title.

There is no build step, no package manager, no bundler, no framework, no external assets, and no test suite. Audio is synthesized with the WebAudio API.

## Running the project

Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`). Nothing needs to be installed.

## Repository layout

```
index.html   # the entire game (markup, styles, script)
README.md    # placeholder
```

## Code map inside `index.html`

The script is organized by `// ---------- Section ----------` comments. Useful anchors:

- **Storage keys**: `STORAGE_*` constants (best score, mute, difficulty, reduced motion) persisted in `localStorage`.
- **Adaptive performance**: `trackPerf` adjusts work based on frame timing.
- **Tuning data**: `DIFFICULTIES` (spawn rates, enemy speed, shot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`.
- **Audio**: `ensureAudio`, `beep`, `noiseBurst`, and the `EXPLODE_SFX` mapping.
- **Canvas sizing**: `BASE_W`/`BASE_H` and `resize`.
- **Input**: keyboard handlers, touch joystick (`joystickStart/Move/End`), fire/bomb buttons, mouse steering (`canvasPointFromEvent`).
- **Game state**: `resetGame`, `update(dt)`, `fireWeapon`, `useBomb`, `applyPowerUp`, `loseLife`, `endGame`, `togglePause`.
- **Enemies and bosses**: `spawnEnemy`, `spawnBoss`, `BOSS_PATTERNS` (fire-pattern helpers such as `fireRadial`, `fireCross`, `fireHomingSeeded`), `updateBoss`, `killBoss`.
- **Rendering**: `drawPlane`, `drawBossShip`, `drawClouds`, `draw`, and the main `loop(now)`.

Controls (also shown in the in-game hint): mouse or arrows/WASD to move, click or Space to fire, X or Shift for a bomb, P or Esc to pause. Touch: drag on the left to fly, tap FIRE and BOMB.

## Conventions

- Keep the game in a single file unless the user asks for a restructure. Do not add a build system, framework, or dependencies without a clear request.
- Match the existing style: 2-space indentation, `const`/`let`, single quotes in JS, and section-comment headers.
- Put new tuning numbers in the existing data objects (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`) rather than scattering magic numbers through logic.
- Keep the layout working at phone width and with touch input. Changes to input or HUD must not break mobile controls.
- Respect the `reducedMotion` setting when adding screen shake, flashes, or pulses.
- Any user-visible text (HUD, banners, hints) should stay consistent with the existing copy and the `announce` accessibility helper.

## Verification

There are no automated tests or linters configured. To verify a change:

1. Open `index.html` in a browser (or a local static server) and check the console for errors.
2. Play through at least one stage on Normal, and check the affected behavior (controls, HUD, pause, game over).
3. For layout or input changes, also check a narrow/mobile viewport.

If you add tests or tooling, document the commands here.

## Git

- Default development branch for this work: `claude/gifted-tesla-k216hu`.
- Write clear commit messages describing the gameplay or code change.
