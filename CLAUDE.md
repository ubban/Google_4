# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only app is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser on a `<canvas>`.

- `index.html` is the entire game: inline CSS, inline JavaScript, and an inline SVG favicon. There are no external scripts, stylesheets, or assets.
- `README.md` holds only the project name.

## Repository layout

```
index.html   # Sky Fighter: markup, styles, and game logic (~1,670 lines)
README.md    # Project title
```

Git history: `4efdad1` (initial commit) and `c4dc8f6` (adds Sky Fighter).

## Running and testing

- There is no build step, package manager, or test suite. No `package.json` exists.
- To run the game, open `index.html` in a browser. Serving it locally (for example `python3 -m http.server`) also works.
- Verify changes by playing the game in a browser. For UI or gameplay changes, check the desktop keyboard and mouse path and the touch path (joystick and fire/bomb buttons), since both are implemented.
- If you add tooling (a test runner, linter, or build), document the commands here and keep them current.

## Architecture of `index.html`

The script is one `(function () { … })();` block with `const`/`let` state inside it, so nothing is exposed on `window`. Major areas, in file order:

- **Persistence:** `localStorage` keys `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, and `skyfighter.reducedMotion`, accessed directly through the `STORAGE_*` constants. Keep the key names stable, since they hold player data.
- **Config tables:** `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES`. Balance changes usually belong here.
- **Audio:** a lazily created `AudioContext` (`ensureAudio`) with `beep` and `noiseBurst` helpers. Audio starts only after a user gesture.
- **Input:** keyboard (`keys[e.code]`; P/Escape pause, X/Shift bomb, Space fire), a virtual joystick and buttons for touch, and mouse move/down on the canvas.
- **Layout:** `resize()` scales a fixed `BASE_W × BASE_H` (480 × 720) logical canvas to the viewport.
- **Game state and loop:** `resetGame()` initializes state. `update(dt)` advances the simulation, `draw()` renders, and `loop(now)` drives both with `requestAnimationFrame`. `trackPerf` lowers the `quality` level (full, medium, low) when frame time is poor.
- **Combat:** `fireWeapon`, `spawnEnemy`, `spawnBoss`, `useBomb`, `applyPowerUp`, `addScore`/`breakChain` (combo multiplier), `loseLife`, and `endGame`.
- **Boss patterns:** `BOSS_PATTERNS` and the `fire*` helpers (radial, spread, spiral, cross, homing, and others) are used by `updateBoss`. `killBoss` advances the stage.
- **Accessibility:** `announce()` writes to the `#srLive` polite live region. A reduced-motion mode toggles `body.reduced-motion` and disables screen shake and banner animation.

When you edit game logic, keep the update/draw split: state changes go in `update`, and rendering reads state without changing it.

## Conventions

- Keep the project dependency-free and in plain HTML/CSS/JS unless the user asks otherwise. Do not add a bundler or framework without discussion.
- Match the existing style: two-space indentation, single quotes in JS, `const` by default, and short helper functions.
- Keep the page working on phones. The viewport meta disables zoom, and the layout uses `touch-action: none` and safe-area insets. Check any new UI at phone width.
- Use the existing `STORAGE_*` constants for any new persisted setting. The current `localStorage` reads and writes are not guarded, so wrap new ones in try/catch; storage can throw in some privacy modes or when blocked.
- Keep new tunable numbers in the config tables near the top of the script rather than scattered through the logic.

## Git workflow

- Develop on the branch assigned to the session. Do not push to other branches without explicit permission.
- Commit only when asked. Do not open a pull request unless the user asks for one.
- Write commit messages in the imperative mood, with a short subject line.
- Do not commit secrets or local settings files.

## Notes for Claude

- Read the relevant section of `index.html` before editing. The file is large, so search for a function name first rather than reading the whole file.
- Changes to `index.html` affect the whole game. Test the flow you changed from start screen through game over.
