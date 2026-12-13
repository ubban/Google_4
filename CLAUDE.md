# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small static web project containing **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in a browser on a `<canvas>`.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: HTML markup, inline CSS, and inline JavaScript (~1,670 lines). |
| `README.md` | Placeholder stub. It has no real project description yet. |

There is no build step, no package manager (`package.json` does not exist), no bundler, no framework, and no test suite. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Code layout inside `index.html`

- **`<style>`**: All CSS is inline. Dark color scheme (`color-scheme: dark`). The canvas is scaled to fit the viewport and the HUD uses `safe-area-inset` for notched phones.
- **`<canvas id="gameCanvas">`**: The only render target. The logical play area is `BASE_W = 480` by `BASE_H = 720`, scaled by `resize()`.
- **Single IIFE**: All script code is wrapped in `(function () { 'use strict'; ... })()`. Nothing is exposed on `window`; keep it that way.
- **Config constants** (near the top of the script):
  - `DIFFICULTIES`: per-difficulty `spawnBase`, `spawnMin`, `enemySpeed`, `enemyShootChance`, `lives`, `bombs`, `bossHpMul`. Keys are `easy`, `normal`, `hard`.
  - `KILLS_PER_STAGE = 18`: kills needed to advance a stage.
  - `THEMES`: six sky palettes, cycled per stage.
  - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), `tank` (4 HP, stage 2+).
  - `BOSSES`: six bosses, each with its own colors and `hpMul`.
  - `BOSS_PATTERNS`: bullet-pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring).
- **Game loop**: `update(dt)` advances state, `draw()` renders, and `loop(now)` drives them via `requestAnimationFrame`. `trackPerf()` adapts a `quality` level (0/1/2) when frame times slip.
- **Audio**: Web Audio API, built lazily by `ensureAudio()` on the first user gesture. Sounds come from `beep()`, `noiseBurst()`, and the `sfx` table. Respect the `muted` flag.
- **Input**: keyboard (arrows/WASD move, Space fire, `X`/Shift bomb, `P`/Esc pause), mouse on the canvas, and on-screen touch controls (joystick, fire, bomb buttons).
- **Persistence**: `localStorage` keys are namespaced `skyfighter.*` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Every access must tolerate storage being unavailable.
- **Accessibility**: `announce()` writes to a live region (`srLive`). Respect `prefers-reduced-motion` through the `reducedMotion` flag and the `reduced-motion` body class.

## Conventions

- **Keep it one file.** Put new CSS, JS, and markup in `index.html` unless the user asks for a split. Splitting would require updating this document.
- **Plain JavaScript, ES2015+ syntax**, with no transpilation. Match the existing style: 2-space indent, single quotes, `const` by default, and `function` declarations for game helpers.
- **Tune through the constants**, not by hard-coding magic numbers in the loop. Difficulty changes belong in `DIFFICULTIES`.
- **Preserve the touch and mouse paths** when changing input. Mobile play is a primary target, so changes must work at phone widths without horizontal scroll.
- **Do not add external dependencies or CDN scripts** without a clear reason. The game is intentionally self-contained.

## Verifying changes

There are no automated tests. For any gameplay or rendering change:

1. Open `index.html` in a browser (or a static server) and check the console for errors.
2. Play through at least one stage and one boss on each difficulty you touched.
3. Check pause, mute, difficulty switching, and the game-over and best-score flow.
4. Check the touch controls with a mobile viewport if the change touches input or layout.

If you cannot run a browser in the environment, say so explicitly rather than claiming the change works.

## Git

- Development branch for this session: `claude/gifted-tesla-81qhne`. Push there and do not push to other branches without permission.
- Do not open pull requests unless explicitly asked.
- Do not commit secrets or local settings files.
