# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a Raiden-style vertical shoot-'em-up played in the browser. The entire game is a single self-contained file, `index.html`, with inline CSS and JavaScript and no external assets, dependencies, or build step.

- `index.html` (~1,670 lines): markup, styles (`<style>` lines ~10–359), and game logic (`<script>` from ~line 422).
- `README.md`: a one-line placeholder. Keep it accurate if you change how the project is described.

There is no `package.json`, bundler, test suite, linter, or CI configuration in the repo.

## Running and testing

- **Run:** open `index.html` directly in a browser, or serve the directory with any static file server (for example `python3 -m http.server`).
- **Test:** there is no automated test suite. Verify changes by playing the game in a browser. Cover at least: start, movement, firing, bomb use, pause, game over, and the touch controls if you touched input or layout code.
- **Browser check:** if you need to verify rendering or behaviour headlessly, Playwright with the pre-installed Chromium works well. Don't install another Playwright browser.

## Code layout inside `index.html`

The script is one IIFE-style block with top-level `const`/`let` state. Key areas, in rough file order:

| Area | What it holds |
| --- | --- |
| DOM refs (~426–461) | `getElementById` lookups for HUD, overlay, touch controls, and buttons |
| Storage keys (~463–466) | `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` |
| Perf tracking (~474–483) | `quality` (0 full, 1 medium, 2 low) adapts to measured frame time via `trackPerf` |
| Tuning tables (~485–515) | `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES` |
| Audio (~543–660) | Lazy `AudioContext` (`ensureAudio`), `beep`, `noiseBurst`, and the `sfx` map |
| Feedback UI (~680–750) | Hearts/bombs rendering, hit and bomb flashes, combo pop, stage banner, screen shake, mute and difficulty setters |
| Sizing (~753–766) | `BASE_W = 480`, `BASE_H = 720`; `resize()` scales the canvas to fit the window |
| Input (~768–900+) | Keyboard `keys` map, virtual joystick and fire/bomb buttons for touch, mouse/pointer targeting |
| Rendering helpers (~913–1000) | `drawPlane`, `drawBossShip`, and other canvas drawing |
| `update(dt)` (~1148) | Per-frame simulation: player movement, firing, spawning, collisions, power-ups, scoring |
| `updateBoss(dt)` (~1411) | Boss movement and attack patterns |
| `endGame()` (~1469) | Game-over flow, best-score persistence, overlay stats |
| `draw()` (~1520) | Per-frame rendering: parallax clouds, sun glow, entities, HUD |
| `loop(now)` (~1640) | `requestAnimationFrame` driver; computes `dt` and calls `update` then `draw` |

## Gameplay reference

Use these values when changing balance, so the docs and code stay in sync.

- **Controls:** move with arrow keys or WASD; hold Space to fire (or the fire button / joystick on touch); `X`, `Shift`, or the bomb button drops a smart bomb; `P` or `Escape` pauses. Mouse and pointer input also target the ship.
- **Difficulties** (`DIFFICULTIES`): `easy`, `normal` (default), `hard`. Each sets spawn rates, enemy speed, enemy fire chance, starting lives and bombs, and a boss HP multiplier.
- **Weapons:** Vulcan and Laser, each with three power levels (`weapon` power-up raises level).
- **Power-ups:** `weapon`, `bomb`, and `life`.
- **Enemies:** `grunt` (stage 1+), `interceptor` (stage 1+, weaves), `tank` (stage 2+, 4 HP).
- **Stages:** a boss spawns once the stage reaches `KILLS_PER_STAGE` (18) kills. `BOSSES` holds six bosses, each with its own HP multiplier and colours. `THEMES` holds the sky palettes used for the stage backdrops.
- **Scoring:** each kill adds points multiplied by a kill-chain multiplier, `1 + min(9, floor(chain / 5))` (up to ×10). The chain resets when the chain timer (2.2 s) runs out.

## Conventions

- **Single file:** keep CSS and JS inline in `index.html` unless the user asks to split it. Don't add a bundler or framework without asking.
- **No dependencies:** use only browser APIs (Canvas 2D, Web Audio, `localStorage`, `matchMedia`). Don't add CDN scripts or fonts without asking.
- **Tuning in tables:** put balance numbers in the existing tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding them in logic.
- **Frame-rate independence:** the loop passes `dt`; new movement or timers should scale with `dt`.
- **Accessibility:** respect `prefers-reduced-motion` (the `reducedMotion` flag) for new screen shake or flashes, and keep the `srLive` announcements for important state changes.
- **Performance:** new per-frame effects should honour the `quality` level so low-end devices still run smoothly.
- **Persistence:** only write to `localStorage` under the `skyfighter.*` keys, and guard reads so a missing or corrupt value falls back to the default.
- **Mobile:** keep the touch controls and `safe-area-inset` handling working when changing HUD or layout.

## Git

- Follow the branch instructions given for the current session before committing or pushing.
- Write commit messages in the imperative mood, with a short summary line and a body that explains the why when it isn't obvious.
