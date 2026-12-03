# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-em-up that runs in a single HTML file.

- `index.html` (~1,670 lines): all markup, CSS, and JavaScript for the game. No external assets.
- `README.md`: placeholder title only.

There is no `package.json`, no build step, no bundler, no test suite, and no linter configured.

## Running it

Open `index.html` directly in a browser. No server or install is needed.

For a quick check with a local server:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/index.html
```

## Layout of `index.html`

- **`<style>` (around lines 10–361):** all CSS. Responsive layout is based on a fixed logical canvas of `BASE_W = 480` × `BASE_H = 720` (see `resize()`), with a `reduced-motion` body class that toggles animation.
- **`<body>` markup (around lines 363–421):** the `<canvas id="gameCanvas">`, HUD elements, start/pause/game-over overlay, touch controls (joystick, fire, bomb), and mute/motion/pause buttons.
- **`<script>` (starts around line 422):** a single IIFE with `'use strict'`. Sections, roughly in order:
  - DOM lookups and constants: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`.
  - Persistence via `localStorage` (keys prefixed `skyfighter.`): best score, mute, difficulty, reduced motion.
  - Audio: Web Audio helpers (`ensureAudio`, `beep`, `noiseBurst`). Audio is created lazily on the first user gesture.
  - Input: keyboard, mouse, and touch handlers.
  - Game state and loop: `resetGame`, `update(dt)`, and the draw functions (`drawPlane`, `drawBossShip`, and others).
  - Weapons and bosses: `fireWeapon`, `useBomb`, `applyPowerUp`, and the `BOSS_PATTERNS` bullet-pattern functions.

Keep the code in this single file unless the user asks for a split. Do not add a framework, bundler, or dependency without an explicit request.

## Controls (keep in sync with `#controlsHint` in the markup)

- Keyboard: Arrows/WASD to move, Space to fire, X or Shift for bomb, P or Esc to pause.
- Mouse: move to steer, click to fire.
- Touch: drag left side to fly, FIRE and BOMB buttons on the right.

If you change a control, update the `#controlsHint` text and the `keydown`/`keyup` and touch handlers together.

## Conventions

- **Tuning lives in constants.** Difficulty numbers, enemy stats, boss HP multipliers, and palette values belong in the top-of-script constant objects, not inline in logic.
- **Keep the game loop allocation-light.** `update(dt)` runs every frame. Avoid creating new objects in hot paths where a reuse is simple, and keep `dt`-based movement so behaviour is frame-rate independent.
- **Respect reduced motion.** New screen-shake, flash, or particle effects should check `reducedMotion` and scale down or skip.
- **Persist only through the existing `skyfighter.*` keys.** Wrap any new `localStorage` access in a `try/catch`, since storage can be unavailable (private windows, blocked site data).
- **Accessibility:** status changes go through the `announce()` helper, which feeds the `srLive` live region. Use it for new player-facing messages.
- **Mobile:** the layout must work at phone width without horizontal scroll. Test touch changes in a narrow viewport.

## Verifying changes

There is no automated test suite. For any gameplay or UI change:

1. Open `index.html` in a browser (or serve it locally as above).
2. Check the affected path in both desktop and a narrow/touch viewport.
3. Check the browser console for errors.
4. For difficulty or boss changes, play through at least one stage transition, since `KILLS_PER_STAGE` and `BOSSES` drive progression.

Say in the final report which of these checks were run, and which were not.

## Git

- Develop on the branch assigned for the session. Do not push to other branches without permission.
- Commit only when asked. Keep commits focused; one logical change per commit.
- Do not open a pull request unless the user explicitly asks for one.
