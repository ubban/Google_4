# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single-page HTML5 canvas app.

- `index.html` — the entire game: markup, CSS (inline `<style>`), and JavaScript (inline `<script>`, wrapped in an IIFE with `'use strict'`).
- `README.md` — placeholder title only.

There is no build step, no bundler, no `package.json`, no framework, and no test suite. Do not add one unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by loading the page and playing: check the title overlay, a full stage, a boss fight, pause/resume, game over, and the difficulty buttons.
- For headless checks, Playwright is available in the cloud environment; use the pre-installed Chromium (see environment notes) rather than installing a browser.
- Check browser console output for errors after any change to the game loop or DOM code.

## Code layout inside `index.html`

The script is organized by section comments. Key pieces, roughly in file order:

- **DOM references and constants** — element lookups at the top of the IIFE, `STORAGE_*` keys, `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (six stage palettes), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), and `BOSSES` (six bosses, each with `hpMul`).
- **Adaptive performance** — `trackPerf()` steps a `quality` level (0 full / 1 medium / 2 low) based on a 45-frame rolling average.
- **Audio** — Web Audio synthesis via `ensureAudio()`, `beep()`, and `noiseBurst()`. No audio files are loaded. Respect the `muted` flag.
- **Rendering** — `drawPlane()`, `drawBossShip()`, `drawClouds()`, and `draw()`.
- **Game logic** — `resetGame()`, `spawnEnemy()`, `spawnBoss()`, `maybeSpawnPowerUp()`, `fireWeapon()`, `update(dt)`, `applyPowerUp()`, and `useBomb()`.
- **Boss attacks** — `BOSS_PATTERNS` is an array of pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring). `updateBoss(dt)` cycles through them.
- **Input** — keyboard handlers (`keydown`/`keyup` on `window`), mouse/pointer steering and firing, and a touch joystick plus on-screen FIRE and BOMB buttons.
- **Loop** — `loop(now)` drives `update()` and `draw()` via `requestAnimationFrame`.

### Controls (also shown in the in-game hint)

- Mouse: move to steer, click to fire.
- Arrows / WASD: move. Space: fire.
- X or Shift: smart bomb. P or Esc: pause.
- Touch: drag left to fly, tap FIRE, tap BOMB.

### Persistence

State lives in `localStorage` under these keys. Keep the names stable, because changing them wipes player data:

- `skyfighter.bestScore`
- `skyfighter.muted`
- `skyfighter.difficulty`
- `skyfighter.reducedMotion`

All `localStorage` reads and writes should tolerate being unavailable (private windows, blocked storage). Wrap them in `try/catch` if you add new ones.

## Conventions

- Keep the game a single self-contained HTML file unless the user asks for a split. Do not add external CDN scripts or fonts.
- Keep the code style already present: 2-space indentation, single quotes in JS, `const`/`let` only, and section comments using `// ---------- Name ----------`.
- Game tuning values belong in the `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, or `THEMES` tables rather than as magic numbers scattered through the logic.
- Accessibility features are part of the game, not extras. Keep the `aria-live` announcements (`announce()`), the reduced-motion path (`body.reduced-motion` and `reducedMotion` checks), and the keyboard controls working when you change nearby code.
- Mobile support matters: keep `touch-action: none` on the canvas and HUD-safe-area handling intact.

## Git and delivery

- Development branch for this task is `claude/gifted-tesla-148t76`. Push there with `git push -u origin <branch>`. Do not push to `main` without explicit permission.
- Do not open a pull request unless the user explicitly asks for one.
- Commit messages should describe the change in plain words. Do not include model identifiers in commits, PRs, or code comments.
