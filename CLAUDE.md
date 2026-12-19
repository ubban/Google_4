# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up built as a single self-contained HTML5 canvas page.

- `index.html` — the entire game: markup, CSS, and JavaScript (~1,670 lines). No external dependencies, no build step.
- `README.md` — placeholder (title only).

There is no package manager, no test suite, no linter, and no CI configured. Verify changes by opening `index.html` in a browser (or serving the directory with any static server, e.g. `python3 -m http.server`).

## Layout of `index.html`

- **`<style>`** (≈ lines 10–362): HUD pill styles, overlay card, vignette, and animations. Colors and sizes are inline; the game is responsive via `clamp()` and `vw` units.
- **`<canvas id="gameCanvas">`** (≈ line 363): the single render target. Internal resolution is `BASE_W × BASE_H = 480 × 720` (see `resize()`), scaled to fit the viewport.
- **`<script>`** (≈ line 422 onward): one IIFE containing all game logic. Key sections, roughly in order:
  - Constants: storage keys (`skyfighter.*`), `DIFFICULTIES`, `THEMES` (six stage palettes), `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`.
  - Audio: Web Audio helpers (`ensureAudio`, `beep`, `noiseBurst`). Audio is created lazily on the first user gesture.
  - Input: keyboard handlers, a touch joystick, and pointer handling (`joystickStart/Move/End`, `canvasPointFromEvent`).
  - Simulation: `resetGame`, `update(dt)`, `spawnEnemy`, `spawnBoss`, `fireWeapon`, `useBomb`, `applyPowerUp`, `updateBoss`, `killBoss`, `loseLife`, `endGame`.
  - Rendering: `draw()` and the `draw*` helpers (`drawPlane`, `drawBossShip`, `drawClouds`).
  - Main loop: `loop(now)` drives `update` then `draw` via `requestAnimationFrame`, with `dt` clamped to 50 ms.

## Game rules worth knowing

- **Difficulty** (`easy` / `normal` / `hard`) sets spawn rate, enemy speed, enemy fire chance, starting lives, bomb count, and boss HP multiplier. Changing a value there changes balance for the whole game.
- **Stages**: each stage ends after `KILLS_PER_STAGE` (18) kills and culminates in a boss. Bosses cycle through `BOSSES`, and `THEMES` cycles the sky palette per stage.
- **Weapons**: Vulcan and Laser, each with three power levels, upgraded via power-ups.
- **Bombs** clear the screen and damage bosses; they are limited per difficulty.
- **Kill chain**: each kill increments `chain`; the multiplier is `1 + min(9, floor(chain / 5))`. The chain expires after 2.2 s without a kill (`chainTimer`), and `breakChain()` resets it.

## Controls

| Action | Keyboard | Touch |
|---|---|---|
| Move | Arrow keys / WASD (via `keys[e.code]`) | Virtual joystick |
| Fire | Space (held), or holding the pointer/touch on the canvas (`firing`) | Hold on the canvas |
| Bomb | `X` or Shift | — |
| Pause | `P` or `Esc` | — |

Pressing `Space` suppresses default page scrolling.

## Persistence

Settings and high score live in `localStorage` under these keys. Keep the names stable — changing them resets players' saved data.

- `skyfighter.bestScore`
- `skyfighter.muted`
- `skyfighter.difficulty`
- `skyfighter.reducedMotion`

Reduced motion defaults to the `prefers-reduced-motion` media query unless the player has set it explicitly. When it is on, the CSS pulses, pops, and flashes are disabled via the `body.reduced-motion` selectors in the stylesheet.

## Conventions

- **Keep it a single file.** The project is deliberately dependency-free. Don't add a bundler, framework, or external script/CDN dependency without the user asking for it.
- **Plain JavaScript** inside the existing IIFE. Follow the surrounding style: 2-space indentation, `const`/`let`, semicolons at statement ends.
- **Time-based updates.** Movement and timers use the `dt` argument (seconds). Don't introduce frame-count-based timing.
- **Mobile matters.** The page sets `touch-action: none` and `user-select: none` and must keep working on narrow portrait viewports. Check layout at phone width when changing HUD or overlay CSS.
- **Accessibility.** Respect `reducedMotion` for any new shake, flash, or pulse effect. Keep `announce()` in mind for status changes that screen readers should hear.
- **Performance.** The loop runs every frame. Avoid per-frame allocations in hot paths (`update`, `draw`) where a reused array or cached value works.

## Working in this repo

- Default branch is `main`. Development happens on `claude/gifted-tesla-weecos` unless told otherwise.
- Make small, focused commits with a clear subject line describing the gameplay or code change.
- Before committing a gameplay change, play a few minutes on each difficulty or at least exercise the affected path (e.g., a boss fight if boss code changed), since there are no automated tests.
- Don't commit generated or local-only files; the repo currently tracks only `README.md` and `index.html`.
