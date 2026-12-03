# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single-page HTML5 canvas game. The whole game lives in `index.html`: markup, CSS, and JavaScript, with no build step, no package manager, and no external dependencies.

Files:

- `index.html` — the entire game (~1670 lines). Structure: `<style>` (~line 10), HUD and overlay markup (~line 363), then one `<script>` block (~line 422) wrapped in an IIFE.
- `README.md` — minimal placeholder.

## Running the game

No build or install is needed. Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`) and visit it.

## Architecture (inside `index.html`)

- **Single IIFE.** All state and functions are private to the script block. Don't introduce globals or ES modules unless the user asks for a restructure.
- **Rendering:** one `<canvas id="gameCanvas">` drawn with 2D context. Planes and bosses are drawn procedurally (`drawPlane`, `drawBossShip`), not with image assets.
- **Game loop:** `update(dt)` advances all entities each frame. Keep frame-time-dependent logic scaled by `dt`.
- **Adaptive quality:** `trackPerf` samples frame times and steps `quality` between 0 (full), 1 (medium), and 2 (low) to reduce effects on slow devices. Visual effects should respect this level.
- **Audio:** Web Audio API, synthesized with `beep` and `noiseBurst`. Audio is only created after a user gesture via `ensureAudio()`. Keep it that way, since browsers block autoplay.
- **HUD:** pill-style elements (`#hud .stat`), hearts and bombs rendered via `renderHearts` and `renderBombs`.

### Tunable game data (top of the script block)

- `DIFFICULTIES` — `easy`, `normal`, `hard`. Each defines `spawnBase`, `spawnMin`, `enemySpeed`, `enemyShootChance`, `lives`, `bombs`, and `bossHpMul`. Change balance here rather than in the update logic.
- `KILLS_PER_STAGE` (18) — kills needed before a stage's boss appears.
- `THEMES` — sky gradients, cloud/sun tints, and names for each stage's background. Stages cycle through these.
- `BOSSES` — five boss designs (`VANGUARD`, `BEHEMOTH`, `SPECTER`, `DREADNOUGHT`, `WRAITH`) with colors and `hpMul`.

## Controls

- **Keyboard:** arrow keys or WASD to move; Space to fire (held); X, Shift to drop a smart bomb; P or Escape to pause.
- **Mouse:** move over the canvas to steer; mouse button fires.
- **Touch:** left-side joystick zone to move, on-screen fire and bomb buttons. The layout is designed for phones, so keep the 16px gutter and avoid horizontal scroll.

## Persistence

Values are stored in `localStorage` under the `skyfighter.*` prefix:

- `skyfighter.bestScore`
- `skyfighter.muted`
- `skyfighter.difficulty`
- `skyfighter.reducedMotion`

Reads and writes are not wrapped in try/catch today. If you add new storage or touch these, guard for private-mode or blocked-storage errors. Use the same prefix for new keys.

## Conventions

- Keep the game as a single self-contained HTML file unless the user asks otherwise. Don't add dependencies or a bundler.
- Match the existing style: 2-space indentation, `const`/`let`, small named functions, and comments that mark sections with `// ---------- Name ----------`.
- Use `prefers-reduced-motion`-style settings (`reducedMotion`) when adding screen shake, flashes, or other motion effects.
- Make sure any new UI works at phone width and with both touch and keyboard input.

## Testing and verification

There is no automated test suite. To verify changes:

1. Open the game in a browser and play through at least one full stage, including the boss fight.
2. Check each difficulty setting, pause/resume, mute, and game-over flow.
3. Check the touch controls with a mobile-sized viewport (for example, in browser devtools).
4. Confirm there are no console errors.

For visual changes, a headless browser screenshot is useful. Playwright is commonly available in this environment.

## Git

- Development branch for this work: `claude/gifted-tesla-w6hb4s`. Commit and push there with `git push -u origin <branch>`.
- Write clear commit messages that describe the gameplay or code change.
- Don't open a pull request unless the user asks for one.
