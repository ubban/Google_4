# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs in the browser on an HTML5 `<canvas>`. The whole game is a single self-contained file:

- `index.html` — HTML markup, inline `<style>`, and one inline `<script>` (wrapped in an IIFE).
- `README.md` — minimal project readme.

There is no build step, no package manager, no bundler, no external dependencies, and no automated test suite. To run the game, open `index.html` in a browser (or serve the directory with any static file server).

## Repository layout

```
index.html   # the entire game: markup, CSS, and JS
README.md    # short project readme
CLAUDE.md    # this file
```

## Architecture of `index.html`

Within the main `<script>` the code is organized roughly as follows (search for these names to navigate):

- **Constants** — `BASE_W`/`BASE_H` (480×720 logical play field, scaled to fit the viewport in `resize()`), `DIFFICULTIES` (easy/normal/hard tuning: spawn rates, enemy speed, enemy fire chance, starting lives and bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (sky palettes cycled per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled by stage), `BOSS_PATTERNS` (bullet patterns).
- **Persistence** — `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Keep the prefix when adding new keys.
- **Audio** — a lazily created `AudioContext` (`ensureAudio()`), with `beep()` and `noiseBurst()` synth helpers. Audio must only start after a user gesture.
- **Input** — keyboard (`keys[e.code]`; arrows and WASD to move, Space to fire, `X`/Shift for smart bomb, `P`/Escape to pause), plus touch controls: a joystick zone, a fire button, and a bomb button. Pointer/touch handlers use `passive: false` where `preventDefault` is needed.
- **Game state and loop** — `resetGame()` initializes state; `update(dt)` advances the simulation; `draw()` renders a frame; `loop(now)` drives both via `requestAnimationFrame`, clamping `dt` to 0.05 s. Pausing is handled by `togglePause()` and skipped while `paused` or not `running`.
- **Weapons and power-ups** — `fireWeapon()` fires the player's weapon, which has power levels upgraded by `weapon` pickups. Power-up types are `life`, `bomb`, and `weapon` (`maybeSpawnPowerUp`, `applyPowerUp`).
- **Stages and bosses** — after `KILLS_PER_STAGE` kills a boss is spawned (`spawnBoss()`, `updateBoss()`, `killBoss()`). `killBoss()` increments `stage`; boss design and sky theme are chosen by `(stage - 1) % length` from `BOSSES` and `THEMES`.
- **Performance** — `trackPerf(dt)` averages recent frame times and steps a `quality` level down/up when the frame rate is poor/good. Keep per-frame allocations low in `update`/`draw`.
- **Juice/feedback** — hearts/bombs HUD (`renderHearts`, `renderBombs`), hit flash, screen shake (`screenShake`), combo popups and kill-chain multiplier (`addScore`, `breakChain`), stage banners, and a low-health vignette. Respect the reduced-motion setting (`reducedMotion`, `body.reduced-motion`) when adding new motion effects.

## Development guidelines

- **Keep it a single file** unless the user asks for a restructure. Do not introduce a build system, frameworks, or npm dependencies without explicit approval.
- **Plain ES2015+ JavaScript and CSS** that runs in current evergreen desktop and mobile browsers. Don't add transpilation.
- **Preserve the IIFE** around the game script so that internal state does not leak into `window`.
- **Preserve existing `localStorage` keys** and their formats; changing them would reset players' saved best scores and settings.
- **Mobile first:** the layout uses `viewport-fit=cover`, safe-area insets, `touch-action: none`, and responsive `clamp()` sizes. Check both touch and keyboard paths when changing input code.
- **Balance changes** belong in the constant tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`) where possible, rather than scattered magic numbers.
- Keep the code style consistent with the surrounding code: two-space indentation, single quotes in JS, `const`/`let`, and small named functions.

## Verifying changes

There are no automated tests or linters configured. To verify a change:

1. Open `index.html` in a browser (or serve the folder statically) and check the console for errors.
2. Play through at least one full stage and one boss fight on the affected difficulty.
3. Check the pause (`P`/Escape), bomb (`X`/Shift), and mute controls, and confirm the best score persists across reloads.
4. For layout or input changes, test at a narrow mobile viewport and with touch emulation.

When a headless browser is useful, Playwright with the pre-installed Chromium can load the page and capture screenshots.

## Git and workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-f8znaj`). Do not push to other branches without explicit permission.
- Do not open pull requests unless the user explicitly asks for one.
- Commit messages should be short and imperative in the summary line, with a body that explains the why when it isn't obvious.
