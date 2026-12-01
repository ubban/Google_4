# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only game is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single self-contained HTML5 canvas page:

- `index.html` (~1,670 lines) — all markup, CSS, and JavaScript for the game. There is no separate stylesheet, script, or asset file.
- `README.md` — currently just the project title.

There is no build step, package manager, test suite, linter, or CI config. Nothing needs to be installed to run the game.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- Verify gameplay changes by actually playing them in a browser, not only by reading the code. Check both desktop (keyboard) and touch/mobile layouts, since the HUD, joystick, and fire/bomb buttons are responsive.
- Since there are no automated tests, state explicitly in your final message what you did and did not verify.

## Code layout inside `index.html`

The JavaScript is one IIFE with a few logical sections, roughly in this order:

1. **Constants and config** — `STORAGE_*` keys, `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt / interceptor / tank), `BOSSES` (six boss definitions with `hpMul`).
2. **Persistent settings** — best score, mute, difficulty, and reduced-motion are stored in `localStorage` under the `skyfighter.*` keys. Reads are not guarded; keep that in mind if you add new keys.
3. **Audio** — a lazily created `AudioContext` (`ensureAudio`) with synthesized sound via `beep()` and `noiseBurst()`. Audio must start from a user gesture.
4. **HUD and feedback** — hearts/bombs rendering, combo pops, stage banners, screen shake, hit and bomb flashes.
5. **Input** — keyboard (`keys` map, pause on `P`/`Escape`, bomb on `X`/`Shift`), touch joystick and fire/bomb buttons, and mouse control on the canvas.
6. **Game state and update** — `resetGame()`, `update(dt)`, spawning, collisions, power-ups, the kill-chain multiplier, and bomb logic.
7. **Bosses** — `BOSS_PATTERNS` are bullet-pattern functions (radial, spread, spiral, cross, homing, etc.) driven by `updateBoss(dt)`; `killBoss()` advances the stage.
8. **Rendering** — `draw()` and helpers (`drawPlane`, `drawBossShip`, `drawClouds`) on a canvas sized by `resize()` against a `480 × 720` base resolution.
9. **Loop** — `loop(now)` uses a `dt` capped at 0.05 s and calls `trackPerf(dt)`, which lowers render `quality` (0 full / 1 medium / 2 low) when frame time is poor.

Conventions to keep consistent with the existing code:

- Gameplay tuning lives in the config constants at the top of the script (difficulty tables, enemy/boss stats). Prefer changing those over hard-coding numbers in update or draw logic.
- Game coordinates are in the 480 × 720 base space; scale only at the canvas/resize layer.
- Use `announce()` for screen-reader text and respect `reducedMotion` when adding screen shake, flashes, or other motion effects.

## Working in this repo

- Keep the game as a single self-contained file unless the user asks for a restructure. Don't introduce a bundler, framework, or external dependencies without asking.
- Don't add external network resources (CDN scripts, remote fonts, analytics). The only external-looking things today are inline `data:` URIs and system font stacks.
- Keep the mobile layout working: `touch-action: none`, safe-area insets, and the `clamp()`-based sizing are intentional.
- Make minimal, focused diffs. Don't reformat the file wholesale, because it's easy to lose track of changes in one large file.
- Branch: development happens on `claude/gifted-tesla-qs3f6x`. Don't push to other branches without explicit permission.

## Git

- Commit messages: short imperative subject, followed by a body explaining the gameplay or code change where it isn't obvious.
- Don't open pull requests unless the user asks for one.
