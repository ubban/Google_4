# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a single-file, Raiden-style vertical shoot-'em-up
game built with HTML5 Canvas and vanilla JavaScript.

- `index.html` — the entire game: markup, CSS (`<style>`, ~lines 10–360), and
  JavaScript (`<script>`, starts ~line 422). There is no build step, no
  dependencies, and no package manager.
- `README.md` — minimal placeholder; no setup instructions.

To run the game, open `index.html` in a browser. No server is required.

## Repository layout and conventions

- Keep the game as a **single self-contained HTML file** unless the user asks
  for a split. Do not add a bundler, framework, or npm dependencies without
  explicit approval.
- All game code lives inside one IIFE (`(function () { 'use strict'; ... })();`).
  Helpers are function declarations inside it; don't leak globals.
- The DOM is referenced once at the top of the script via `getElementById` /
  `querySelectorAll`. Add new element references there, next to the existing ones.
- Only inline `<script>` is used. There are no `<script src=...>` tags and no
  external CDN links.

## Key code areas (in `index.html`)

| Area | What it does |
| --- | --- |
| `DIFFICULTIES` | Per-difficulty tuning: spawn rates, enemy speed, shoot chance, starting lives/bombs, boss HP multiplier. Values: `easy`, `normal`, `hard`. |
| `KILLS_PER_STAGE` | Kills needed to advance a stage (18). |
| `THEMES` | Six sky palettes cycled per stage. |
| `ENEMY_TYPES` | `grunt`, `interceptor` (weaving, fast), `tank` (4 HP, stage 2+). |
| `BOSSES` | Six bosses (names, colors, HP multiplier). Attack patterns are in `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring). |
| `spawnEnemy` / `spawnBoss` / `maybeSpawnPowerUp` | Entity spawning. Power-up types: `life`, `bomb`, `weapon`. |
| `fireWeapon` / `applyPowerUp` | Vulcan/Laser weapon with power levels; bomb usage via `useBomb`. |
| `update(dt)` / `draw()` / `loop(now)` | Fixed-structure game loop. `dt` is clamped to 50 ms. `update` runs only when running and not paused. |
| `ensureAudio` / `beep` / `noiseBurst` / `sfx` | Web Audio sound effects. Audio is created lazily on the first user gesture. |
| `trackPerf` | Adaptive quality (`0` full, `1` medium, `2` low) based on frame-time averages. |
| `announce` | Writes to the `srLive` ARIA live region for screen readers. Use it for important state changes. |

## Persistence

`localStorage` keys (all prefixed `skyfighter.`):

- `skyfighter.bestScore` — high score
- `skyfighter.muted` — mute flag (`'1'` = muted)
- `skyfighter.difficulty` — selected difficulty
- `skyfighter.reducedMotion` — reduced-motion override; if absent, follows `prefers-reduced-motion`

Reads and writes to `localStorage` should keep working if storage is unavailable,
or be wrapped in try/catch if you add new ones. Don't rename these keys without a
migration plan, because existing players would lose their saved best score.

## Controls

- Keyboard: arrow keys or WASD to move; Space to fire (holding it fires);
  X, Shift to use a bomb; P or Escape to pause.
- Touch: joystick on the left (`moveZone`), fire and bomb buttons on the right.
- Mouse: pointer movement over the canvas moves the ship; mouse down fires.

Keep these three input paths working when you change controls or add actions.

## Development guidelines

- **Verify syntax after editing the script.** Extract the inline script and run
  `node --check` on it, for example:
  ```sh
  f=$(mktemp --suffix=.js) && awk '/<script>/{f=1;next}/<\/script>/{f=0}f' index.html > "$f" && node --check "$f" && echo SYNTAX_OK
  ```
- **Test gameplay in a browser.** There are no automated tests. For changes that
  affect rendering, input, or audio, open the page in a browser (or use Playwright)
  and check the change directly. Say clearly in your summary if you could not
  exercise it.
- Keep frame-time work cheap. The loop runs every frame, and adaptive quality
  exists to protect low-end devices. Avoid allocations inside hot loops where
  practical.
- Respect reduced motion: the `reducedMotion` flag toggles a `reduced-motion` body
  class, and CSS rules under `body.reduced-motion` disable the pulsing, flashing,
  and entrance animations (vignette, hit/bomb flash, combo pop, stage banner,
  overlay card, title icon, critical hearts). New animated UI effects should add
  a matching rule there.
- Keep the existing code style: 2-space indentation, single quotes in JS, `const`
  by default, and short comment headers (`// ---------- Section ----------`) to
  delimit sections.

## Git

- Development happens on the branch named in the session instructions. Don't push
  to other branches without explicit permission.
- Commit messages in this repo use a short imperative subject line followed by a
  blank line and a body describing the change.
- Don't open pull requests unless asked.
