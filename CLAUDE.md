# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a Raiden-style vertical shoot-'em-up built as a single-page HTML5 canvas game.

- `index.html` — the entire game: inline `<style>`, markup, and one inline `<script>`. No build step, no dependencies, no package manager.
- `README.md` — minimal placeholder.

There is no test suite, linter, or bundler configured.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Architecture (inside `index.html`)

The script is organized around a single game loop:

- **Loop**: `loop(now)` computes `dt` and calls `update(dt)` then `draw()` each frame via `requestAnimationFrame`.
- **Update**: `update(dt)` handles player movement, firing, enemy spawning (`spawnTimer`, ramped by `frame`), collisions, and scoring. `updateBoss(dt)` handles the stage boss and its multi-pattern attacks.
- **Draw**: `draw()` renders the background (`drawClouds`), planes (`drawPlane`), boss (`drawBossShip`), bullets, power-ups, and HUD effects.
- **Difficulty**: `DIFFICULTIES` holds per-level tuning (spawn rates, etc.). The active one is read from `difficulty`. Use `setDifficulty(name)` to change it.
- **Weapons**: Vulcan and Laser, each with 3 power levels. Power-ups raise weapon level, grant bombs, or grant an extra life.
- **Bombs**: limited smart bombs that clear the screen and damage bosses. Triggered by `useBomb()`.
- **Stages**: waves of enemies culminate in a boss battle with a health bar.
- **Score**: a kill-chain multiplier (`mult`) raises points for consecutive kills.
- **Audio**: sound effects are played through the `sfx` object, which uses a lazily created `AudioContext` (`audioCtx`). Respect the `muted` flag.

### Persistence

State is stored in `localStorage` under these keys. Keep them stable, since changing a key resets players' saved data:

| Key | Purpose |
| --- | --- |
| `skyfighter.bestScore` | Best score |
| `skyfighter.muted` | Mute flag (`'1'` / `'0'`) |
| `skyfighter.difficulty` | `easy` / `normal` / `hard` |
| `skyfighter.reducedMotion` | Reduced-motion flag (`'1'` / `'0'`) |

### Input

- **Keyboard**: `keys[e.code]` is set on `keydown`/`keyup`. Arrows or WASD move, Space fires, X or Shift bombs, P or Escape pauses.
- **Mouse**: move to steer, click to fire.
- **Touch**: left-side drag/joystick moves, FIRE and BOMB buttons on the right. Touch controls live in `#touchControls`.

Keyboard, mouse, and touch bindings are documented in the `#controlsHint` text. Update that text whenever bindings change.

## Conventions

- Keep the game as a single self-contained HTML file unless the user asks for a restructure. Do not add a build system or frameworks without an explicit request.
- Use `const`/`let` and modern browser APIs already used in the file. Match the existing style: two-space indentation, single quotes in JS, and section-level comments where helpful.
- Gate any new motion effect on `reducedMotion` so the reduced-motion toggle keeps working (screen shake, flash, and pulse effects).
- Honor `muted` for every new sound.
- Keep the UI accessible: new buttons need `title` attributes or visible labels, and status changes should go through `announce()` for screen readers.
- Keep layouts working at phone width. The page uses `touch-action: none` and `overflow: hidden`, so avoid introducing page scroll.
- Pause-related changes must respect `paused` and `running` (see `togglePause()`).

## Verification

There are no automated tests. After changing game logic or markup:

1. Open `index.html` in a browser (or a static server) and check the console for errors.
2. Start a game, then exercise the affected path: movement, firing, bombs, pause/resume, stage transitions, and boss fight as relevant.
3. Check the HUD at both desktop and narrow (phone) widths.
4. Confirm that saved settings (best score, mute, difficulty, reduced motion) still load and save.

## Git workflow

- Develop on `claude/gifted-tesla-iunpy0` and push there. Do not push to other branches without explicit permission.
- Do not open a pull request unless the user explicitly asks.
- Commit messages should be concise and describe the gameplay or code change they make.
