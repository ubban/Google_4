# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a small, dependency-free single-page game: **Sky Fighter**, a Raiden-style
vertical shoot-'em-up that runs in the browser.

- `index.html` — the entire game: inline `<style>`, markup, and one IIFE-wrapped `<script>`.
- `README.md` — minimal placeholder.

There is no build step, package manager, test suite, or linter configured. Nothing needs
to be installed.

## Running locally

Open `index.html` directly in a browser, or serve the directory with any static server, e.g.:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Code layout inside `index.html`

- **Markup/CSS** (top of file): HUD pills (`#hud`, `#hearts`, `#bombs`, `#weaponStat`,
  `#multStat`), overlay card (`#overlay`), touch controls (`#touchControls`, joystick, fire and
  bomb buttons), vignette and flash layers, and boss bar (`#bossBarWrap`).
- **Config constants** (in the script): `DIFFICULTIES` (spawn rates, enemy speed/fire chance,
  lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (sky gradients, one per stage),
  `ENEMY_TYPES` (grunt / interceptor / tank), `BOSSES` (six bosses, cycled per stage).
- **Persistence**: `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`,
  `difficulty`, `reducedMotion`). Every access should stay tolerant of storage being unavailable.
- **Audio**: WebAudio synthesized via `beep()` / `noiseBurst()`; created lazily by `ensureAudio()`
  on the first user gesture. No audio files.
- **Simulation**: `update(dt)` advances state; `spawnEnemy`, `spawnBoss`, `fireWeapon`,
  `useBomb`, `applyPowerUp`, and the `BOSS_PATTERNS` bullet generators (`fireRadial`,
  `fireCross`, `fireSpiralBurst`, etc.) live here.
- **Rendering**: `draw()` plus helpers `drawPlane`, `drawBossShip`, `drawClouds`. Drawing is
  done on a single 2D canvas (`#gameCanvas`) sized by `resize()` to a 480×720 base
  (`BASE_W`, `BASE_H`).
- **Loop**: `loop(now)` clamps `dt` to 50 ms, calls `trackPerf(dt)` to adapt a `quality` level
  when frame time drifts, then runs `update` and `draw` while `running && !paused`.

## Controls

- Move: pointer/touch drag or joystick on touch devices; keyboard arrows/WASD via `keys[e.code]`.
- Fire: hold fire (Space triggers `preventDefault`).
- Smart bomb: `X` or either Shift key, or the bomb button on touch.
- Pause: `P` or `Escape`.

## Conventions

- Keep the game a single self-contained HTML file unless the user asks to split it. Do not add
  a bundler, framework, or npm dependency without an explicit request.
- Put tunable numbers in the config objects (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`)
  rather than inlining magic numbers in logic.
- Use `const`/`let`, the existing 2-space indentation, and single quotes in JS.
- Respect the existing reduced-motion path (`reduced-motion` body class, `reducedMotion` flag)
  when adding screen shake, flashes, or other motion effects.
- Keep the layout working at phone width: the page uses `touch-action: none`, safe-area insets,
  and `clamp()` font sizes. Verify HUD changes don't overflow narrow screens.

## Verification

There are no automated tests. For gameplay or rendering changes, open `index.html` in a browser
and exercise the affected path (start, fire, bomb, pause, stage transition, boss fight, game over)
on both desktop and a narrow viewport. Check the browser console for errors.

## Git workflow

- Develop on the branch assigned for the session. Don't push to other branches without permission.
- Don't open a pull request unless the user explicitly asks for one.
