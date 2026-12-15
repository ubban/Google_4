# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser as a single self-contained HTML5 canvas app.

- `index.html` — the entire game: markup (`<body>` overlay, HUD, controls hint), inline CSS (`<style>`), and inline JavaScript (`<script>`, wrapped in an IIFE). No external assets, scripts, or stylesheets.
- `README.md` — minimal placeholder; no setup docs.

There is no `package.json`, bundler, framework, or test suite.

## Running and verifying

- **Run:** open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- **Build:** none required.
- **Tests / lint:** none configured. Verify changes by loading the page in a browser and playing through the affected behaviour. For a change that touches rendering or input, a Playwright screenshot is a reasonable check.

## Code structure inside `index.html`

The script is one IIFE. Major sections, roughly in file order:

1. **Constants** — `STORAGE_*` localStorage keys, `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt / interceptor / tank), `BOSSES` (six boss definitions with HP multipliers).
2. **Persistence** — best score, mute, difficulty, and reduced-motion preference are stored in `localStorage` under `skyfighter.*` keys. Reads go through plain `localStorage.getItem`; keep any new reads/writes defensive in case storage is unavailable.
3. **Audio** — a lazily created `AudioContext` (`ensureAudio`) with `beep` / `noiseBurst` helpers. Audio starts only after a user gesture.
4. **Layout** — `BASE_W = 480`, `BASE_H = 720` logical resolution; `resize()` scales the canvas to fit the viewport.
5. **Input** — keyboard (`keys` map), mouse/touch (`canvasPointFromEvent`), and an on-screen joystick for mobile (`joystickStart/Move/End`).
6. **Game state & update** — `resetGame`, `update(dt)`, weapons (`fireWeapon`), bombs (`useBomb`), power-ups (`applyPowerUp`), score and kill-chain combo (`addScore`, `breakChain`).
7. **Bosses** — `BOSS_PATTERNS` are bullet-pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring); `updateBoss` / `killBoss` drive them.
8. **Rendering** — `draw()` with helpers `drawPlane`, `drawBossShip`, `drawClouds` (parallax layers). Low-health vignette and hit flash are CSS/DOM effects tied to the HUD.
9. **Loop** — `loop(now)` clamps `dt` to 50 ms, skips update/draw while paused, and calls `requestAnimationFrame`.

### Controls (keep the on-screen hint in sync)

| Action | Keys | Other |
|---|---|---|
| Move | Arrows / WASD | Mouse steers; mobile drag-left joystick |
| Fire | Space | Click / hold on canvas; mobile FIRE button |
| Bomb | X or Shift | Mobile BOMB button |
| Pause | P or Esc | — |

The controls text lives in `#controlsHint` in the markup. If you change a binding, update that line too.

## Conventions

- **Single file.** Keep the game in `index.html`. Do not split out JS/CSS files or add a build step unless the user asks for it.
- **No external dependencies.** Don't add CDN scripts or fonts; the game works offline as a single file.
- **Keep the game loop fixed-step-safe.** Movement and timers use `dt` (seconds). Don't introduce per-frame logic that ignores `dt`.
- **Tune through the constant tables.** Difficulty, enemy stats, stage themes, and boss stats belong in the constant objects at the top of the script rather than as magic numbers in logic.
- **Respect reduced motion.** New screen-shake, flashes, or animations should check `reducedMotion` / the `reduced-motion` body class.
- **Mobile matters.** The page sets `touch-action: none` and a viewport lock. Any new interaction should have a touch path, not just keyboard/mouse.
- **Commit style.** Short imperative subject line describing the change (e.g. "Add Sky Fighter: …"), with a body for anything non-trivial.

## Working in this repo

- Default development branch for this session: `claude/gifted-tesla-6bhe41`. Don't push to other branches without explicit permission.
- Don't open pull requests unless the user asks for one.
- Keep `README.md` and this file in sync if the project structure changes.
