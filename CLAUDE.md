# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free browser game called **Sky Fighter**, a Raiden-style vertical shoot-'em-up.

- The entire game lives in a single file: `index.html` (inline `<style>` and `<script>`, no external assets, no libraries).
- `README.md` is a one-line placeholder.
- There is no build step, package manager, bundler, linter, or test suite. Open `index.html` in a browser to run it.

## Repository layout

| Path | Purpose |
| --- | --- |
| `index.html` | The full game: markup, CSS, and JavaScript |
| `README.md` | Placeholder title |
| `CLAUDE.md` | This file |

## Running and verifying

- Run: open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests. Verify changes by playing the game in a browser, or with a Playwright script that loads the file and exercises the relevant code path.
- Check the browser console for errors after any change. The game is written to be responsive, so check phone-width layouts too when touching CSS or the HUD.

## Code structure inside `index.html`

The script is one IIFE-style block of `const`/`let` state and functions. Key areas, roughly in file order:

- **Constants and config** (around lines 460–520): `STORAGE_*` keys, `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`.
- **Persistence**: best score, mute, difficulty, and reduced-motion preference, stored in `localStorage` under the `skyfighter.*` keys.
- **Audio**: a Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`, `sfx`). Audio is created lazily on the first user gesture.
- **HUD and feedback**: hearts/bombs rendering, hit and bomb flashes, combo pop-ups, stage banners, screen shake.
- **Input**: keyboard (`keydown`/`keyup` on `window`), mouse steering and click-to-fire on the canvas, and touch joystick plus FIRE/BOMB buttons.
- **Game state**: `resetGame`, `update(dt)` (the main simulation step), `spawnEnemy`, `spawnBoss`, power-ups, `addScore`/combo chain, `useBomb`, `fireWeapon`.
- **Boss patterns**: `fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`, driven by `updateBoss`. `killBoss`, `loseLife`, and `endGame` handle progression and game over.
- **Rendering**: `drawPlane`, `drawBossShip`, `drawClouds`, and `draw()`.
- **Main loop**: `loop(now)` runs on `requestAnimationFrame`. `trackPerf` monitors frame timing.

Controls (also shown in the in-game hint):

- Keyboard: Arrows/WASD move, Space fire, X or Shift bomb, P or Esc pause.
- Mouse: move to steer, click to fire.
- Touch: drag left to fly, tap FIRE, tap BOMB.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not add a build system or npm dependencies without being asked.
- Match the existing style: 2-space indentation, single quotes in JavaScript, `const` by default, and small named functions.
- Use `dt`-based movement in `update()`. Do not tie movement to frame count.
- Respect the reduced-motion setting when adding screen shake, flashes, or other motion effects.
- Keep `localStorage` access tolerant of failures (private windows and blocked storage), and namespace new keys as `skyfighter.*`.
- Do not change the `STORAGE_*` key names without a migration, because existing players would lose their saved best score, mute, difficulty, and motion settings.

## Git workflow

- Develop on the branch assigned to this session. Do not push to other branches without explicit permission.
- Commit with clear, imperative messages.
- Do not open a pull request unless the user explicitly asks for one.
