# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser on a 2D canvas.

- `index.html` (~1,670 lines): the entire game. HTML, CSS, and JavaScript are all inline in one file. There are no external scripts, no bundler, and no package manager.
- `README.md`: a placeholder stub. Don't treat it as documentation of the game.
- No build, lint, or test tooling exists. There is no `package.json`.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```sh
python3 -m http.server 8000
```

Then visit `http://localhost:8000/index.html`.

## Code layout inside `index.html`

The game script is a single IIFE-style block starting near line 426. Major sections, roughly in file order:

- **DOM refs**: `getElementById` lookups for the HUD, overlay, touch controls, and boss bar.
- **Storage keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. These are the only `localStorage` keys. Keep names stable, since they hold players' saved state.
- **Config tables**: `DIFFICULTIES` (easy/normal/hard), `THEMES` (six stage backgrounds), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses), and `KILLS_PER_STAGE` (18).
- **Audio**: a Web Audio synth (`beep`, `noiseBurst`, the `sfx` table). Audio is created lazily through `ensureAudio()`, which runs on the first user gesture.
- **Rendering helpers**: HUD (`renderHearts`, `renderBombs`), feedback effects (`flashHit`, `screenShake`, `showStageBanner`, `showComboPop`), and drawing (`drawPlane`, `drawBossShip`, `drawClouds`, `draw`).
- **Input**: keyboard (`keys` map keyed by `e.code`), mouse on the canvas, and touch (virtual joystick, fire button, bomb button).
- **Game logic**: `spawnEnemy`, `spawnBoss`, `spawnExplosion`, `useBomb`, `fireWeapon`, the boss attack patterns (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`), `updateBoss`, and `endGame`.
- **Main loop**: `update(dt)`, then `draw()`, driven by `loop(now)` via `requestAnimationFrame`.
- **Adaptive quality**: `trackPerf` samples frame times and lowers `quality` (full, medium, low) when the frame rate drops.

## Controls

- **Move**: arrow keys or WASD. On touch devices, a virtual joystick. With a mouse, moving over the canvas steers the ship.
- **Fire**: hold Space, or hold the fire button. With a mouse, hold the mouse button on the canvas.
- **Smart bomb**: X or either Shift key, or the bomb button.
- **Pause**: P or Escape.
- **Mute** and **reduced motion** are toggled by on-screen buttons and saved to `localStorage`.

## Conventions and cautions

- **Keep it one file.** The project deliberately ships as a single self-contained HTML file. Don't split out modules, add a build step, or add a package manager unless the user asks for it.
- **Canvas is fixed at 480×720** (`BASE_W`, `BASE_H`) and scaled to fit the window (capped at 1.6×). Positions and sizes are in base units, so use those constants rather than the window size.
- **Time-based updates.** `update(dt)` receives a delta time. Keep movement and timers frame-rate independent.
- **Respect reduced motion.** New screen shake, flashes, or heavy animation should check the `reducedMotion` flag.
- **Mind the mobile layout.** The page uses `touch-action: none` and `user-select: none`, and it must work at phone widths with the touch controls visible.
- **Audio starts on a gesture.** Don't create or resume `AudioContext` before a user interaction.
- **Verify in a browser.** Since there are no automated tests, check gameplay changes by loading the page and playing: start a run, fire, bomb, reach a boss, and check the HUD at both desktop and phone sizes.

## Git

- Development happens on the branch designated for this session (currently `claude/gifted-tesla-8yni9l`). Don't push to other branches without explicit permission.
- Commit messages are imperative and describe the change, for example `Add Sky Fighter: Raiden-style vertical shoot-em-up game`.
