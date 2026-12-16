# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in a single HTML file on an HTML5 `<canvas>`.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup (~lines 1–420), inline CSS (lines 10–~360), and one inline IIFE `<script>` (line 422 onward) holding all game logic. |
| `README.md` | Placeholder title only. |
| `CLAUDE.md` | This file. |

There is no build system, package manager, bundler, test suite, or linter. Nothing needs to be installed.

## Running the game

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- Do not add a build step or external dependencies unless the user asks. The game is intentionally one self-contained file with no external network requests.

## Architecture of `index.html`

- **Structure:** a fixed full-screen `#container` holds a `#gameCanvas`, a `#hud` (score, best, multiplier, weapon, hearts, bombs), an `#overlay` for menus, `#touchControls` for mobile, a `#vignette`/`#flash` for hit feedback, and a `#srLive` region for screen readers.
- **Scripts:** a single IIFE with `'use strict'`. Nothing is exported to `window`; keep new logic inside that IIFE.
- **Config tables** (near the top of the script) are the main tuning knobs:
  - `DIFFICULTIES`: `easy` / `normal` / `hard`, controlling spawn rate, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier.
  - `KILLS_PER_STAGE`: kills needed to advance a stage.
  - `THEMES`: sky gradient, cloud, and sun colors per stage (cycles through six themes).
  - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), `tank` (4 HP, appears from stage 2).
  - `BOSSES`: six bosses (VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN) with colors and `hpMul`.
  - `BOSS_PATTERNS`: per-boss attack sequences built from helpers such as `fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, and `fireDoubleRing`.
- **Main loop:** `loop(now)` clamps `dt` to 0.05 s, calls `trackPerf` (adaptive `quality` level), then `update(dt)` and `draw()` while running and not paused. `requestAnimationFrame` drives it.
- **Persistence:** `localStorage` keys are prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Every access should tolerate storage being unavailable.
- **Accessibility:** respect `prefers-reduced-motion` (`reducedMotionPreferred`, plus the in-game motion toggle). Announce important state changes through `announce()` / `#srLive`.

### Controls

- Keyboard: arrows or WASD to move, Space to fire (hold), `X` / Shift to bomb, `P` or Escape to pause.
- Mouse: move the pointer over the canvas to steer; mouse-down on the canvas fires.
- Touch: on-screen joystick (`#moveZone`), fire button, and bomb button.
- Input state lives in the `keys` object and the `firing` / `mouseActive` flags.

### Audio

Sound effects are synthesized with the Web Audio API (`beep`, `noiseBurst`, and the `sfx` object). `ensureAudio()` must run from a user gesture before audio starts. There are no audio files to manage. The mute toggle is persisted.

## Conventions

- Keep the game as a single self-contained `index.html` unless the user asks for a restructure. If you split files, update this document.
- Match the existing style: 2-space indentation, `const`/`let`, arrow functions for callbacks, and camelCase names. Keep the `(function () { 'use strict'; ... })();` wrapper.
- Prefer editing the config tables over hard-coding numbers in update logic when adding tunable values.
- Keep the mobile layout working: the game canvas scales with `resize()`, and the HUD wraps. Check phone-width viewports when changing layout or CSS.
- Keep the README minimal. Put new behavior notes here, not in the README.

## Verifying changes

There are no automated tests. For changes to gameplay, UI, or layout:

1. Open `index.html` in a browser (or a headless browser) and start a game.
2. Exercise the changed path: movement, firing, bombs, pausing, stage transitions, boss fights, and game over.
3. Check the touch layout at a phone-sized viewport if the HUD, overlay, or controls changed.
4. Check the browser console for errors.

## Git

- Development branch: `claude/gifted-tesla-5kb0yt`. Commit and push there. Do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.
