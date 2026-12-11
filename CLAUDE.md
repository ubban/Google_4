# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-em-up written as a single-file HTML5 canvas game.

- `index.html` — the entire game: markup, CSS (`<style>`, ~lines 10–361), and JavaScript (`<script>`, ~lines 422–end).
- `README.md` — placeholder title only.

There is no build step, no package manager, no dependencies, no test suite, and no linter configured.

## Running the game

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There is nothing to install or compile.

## Architecture of `index.html`

The script is one IIFE (`(function () { 'use strict'; ... })();`). Everything lives inside it; nothing is exported or attached to `window`. Keep new code inside that closure.

Major sections, marked with `// ---------- ... ----------` comments:

- **Adaptive performance** — `trackPerf` samples frame times and steps a `quality` level (0/1/2) up or down.
- **Config tables** — `DIFFICULTIES` (spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled by stage).
- **Audio** — Web Audio synth helpers (`ensureAudio`, `beep`, `noiseBurst`, `sfx.*`). Audio is created lazily on first user gesture.
- **HUD** — `renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`, `screenShake`, `flashHit`, `flashBomb`.
- **Input** — keyboard (`keys` map keyed by `e.code`), touch joystick plus FIRE/BOMB buttons, and mouse steering/firing on the canvas. Touch controls are shown only when `isTouchDevice` is true.
- **Game state** — `resetGame`, `update(dt)`, `draw()`, and `loop(now)` drive the update/render cycle. `loop` uses a variable timestep with `dt` clamped to 0.05 s.
- **Weapons and power-ups** — `fireWeapon` (Vulcan and Laser, each with 3 levels), `applyPowerUp` (`life`, `bomb`, `weapon`), `maybeSpawnPowerUp`.
- **Bosses** — `BOSS_PATTERNS` is an array of 3-attack cycles, one per boss; helpers `fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`. `updateBoss`, `killBoss`.
- **Lifecycle** — `loseLife`, `endGame`, `togglePause`, `useBomb` (clears the screen and damages bosses).

### Persistence

`localStorage` keys (all prefixed `skyfighter.`):

| Key | Meaning |
| --- | --- |
| `skyfighter.bestScore` | high score |
| `skyfighter.muted` | `'1'` when muted |
| `skyfighter.difficulty` | `easy` / `normal` / `hard` |
| `skyfighter.reducedMotion` | `'1'`/`'0'`; defaults to `prefers-reduced-motion` when unset |

Reads and writes to `localStorage` should tolerate being unavailable (private mode, blocked storage).

### Accessibility

- A `#srLive` `aria-live` region announces key events via `announce(text)`. Use it for new status messages rather than adding ad-hoc DOM.
- Reduced-motion mode (`body.reduced-motion`, toggled by the 🎆 button or the `prefers-reduced-motion` default) turns off screen shake and hit/bomb flashes in JS, and sets `animation: none` on the low-health vignette, critical hearts, combo pop, stage banner, overlay card, and title icon via CSS (~lines 349–358). Any new shaking, flashing, or animated effect must respect this flag.

## Conventions

- Keep the single-file structure unless the user asks for a split. Do not introduce a build tool, framework, or npm dependency without asking.
- Match the existing style: 2-space indentation, `const` by default, `let` for mutable state, arrow functions for callbacks, and section banner comments.
- Game tuning lives in the config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) and the `BOSS_PATTERNS` array. Prefer editing those over hard-coding numbers in logic.
- Canvas logical size is `BASE_W = 480`, `BASE_H = 720`; `resize()` scales it to the viewport. Coordinates in game logic use these logical units.
- Reference code as `index.html:line` when reporting findings.

## Verifying changes

No automated tests exist. After editing `index.html`:

1. Check the inline script parses, e.g. extract the `<script>` body and run `node --check` on it.
2. Open the page in a browser (or Playwright, if available) and confirm: the title overlay renders, Start begins a game, the console has no errors, and the HUD updates when you fire, collect power-ups, or lose a life.
3. For changes that touch input or layout, also check the mobile layout (touch controls visible, no horizontal scroll).

## Git

- Development branch for this session is `claude/gifted-tesla-s96cib`. Do not push to other branches without explicit permission.
- Do not create pull requests unless explicitly asked.
