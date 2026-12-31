# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, single-page web game called **Sky Fighter**: a Raiden-style
vertical shoot-'em-up rendered on an HTML5 `<canvas>`.

- The entire app lives in `index.html` (inline `<style>` and one inline `<script>`).
- There is no build step, no package manager, no framework, and no external
  dependencies. Open the file in a browser to run it.
- `README.md` is a placeholder; this file is the main project documentation.

## Repository layout

```
index.html   # The whole game: markup, CSS, and JavaScript
README.md    # Placeholder readme
CLAUDE.md    # This file
```

Inside `index.html`, the JavaScript is one IIFE (`(function () { ... })();`) that
starts around line 422. Major sections, in order of appearance:

- **DOM references and storage keys**: `const xEl = document.getElementById(...)`,
  plus `STORAGE_*` keys for `localStorage`.
- **Config tables**: `DIFFICULTIES`, `THEMES` (six stage backdrops), `ENEMY_TYPES`
  (grunt, interceptor, tank), `BOSSES` (six bosses), `KILLS_PER_STAGE` (18).
- **Audio**: lazily created `AudioContext` (`ensureAudio`), `beep`/`noiseBurst`
  helpers, and the `sfx` table. Sound is synthesized; there are no audio files.
- **Rendering**: `drawPlane`, `drawBossShip`, `drawClouds`, and `draw()`.
- **Simulation**: `update(dt)` and `updateBoss(dt)`, driven by `loop(now)` via
  `requestAnimationFrame`.
- **Input**: keyboard handlers on `window`, pointer/touch handling for the joystick
  and on-screen fire/bomb buttons, and mute/motion/pause buttons.
- **HUD and overlays**: `renderHearts`, `renderBombs`, the stage banner, combo
  popups, boss health bar, and the start/game-over overlay.

## Gameplay summary

- **Controls (keyboard):** arrow keys or WASD to move, `Space` to fire, `X` or
  `Shift` to use a smart bomb, `P` or `Escape` to pause.
- **Touch:** a joystick zone for movement plus on-screen fire and bomb buttons.
- **Weapons:** two types, `vulcan` (default) and `laser`. Each weapon power-up
  raises the weapon level from 1 to 3. At level 3, the next weapon power-up
  switches the type and resets the level to 1. Fire delay is 0.15 s for vulcan
  and 0.1 s for laser.
- **Bombs:** limited per life. They clear the screen and damage bosses.
- **Lives:** shown as hearts. The HUD pulses when health is critical.
- **Stages:** each stage spawns waves until `KILLS_PER_STAGE` kills, then a boss
  fight. A stage's backdrop comes from `THEMES`, and bosses come from `BOSSES`.
- **Scoring:** a kill-chain multiplier raises points for quick consecutive kills.
  Best score is saved in `localStorage`.
- **Difficulty:** `easy`, `normal` (default), `hard`. Each sets spawn rate, enemy
  speed, enemy fire chance, starting lives and bombs, and boss HP multiplier.

## Persistence

`localStorage` keys (all prefixed `skyfighter.`):

| Key | Meaning |
| --- | --- |
| `skyfighter.bestScore` | Best score (number) |
| `skyfighter.muted` | `'1'` when sound is muted |
| `skyfighter.difficulty` | `easy`, `normal`, or `hard` |
| `skyfighter.reducedMotion` | `'1'` or `'0'`; defaults to the OS `prefers-reduced-motion` setting |

Keep these keys stable. Changing a key name silently resets player data.

## Conventions

- **Keep it a single file.** Do not split `index.html` into modules or add a build
  step unless the user asks. The project's appeal is that it opens directly in a
  browser.
- **No dependencies.** Do not add libraries or CDN links without asking first.
- **Respect the tuning tables.** Balance changes belong in `DIFFICULTIES`,
  `ENEMY_TYPES`, and `BOSSES`, not hard-coded in the update loop.
- **Accessibility:** keep the `aria-live` announcements (`announce`), the
  reduced-motion setting, and keyboard pause working when you change UI.
- **Mobile:** keep `touch-action: none` on the canvas and the touch controls
  working. Test layout at narrow widths.
- **Style:** match the existing code: two-space indentation, `const` by default,
  single quotes in JavaScript, and small helper functions.

## Working in this repo

- There are no automated tests or linters. Verify changes by opening `index.html`
  in a browser (or a headless browser) and playing through the affected path:
  start, fire, bomb, pause, game over, and the difficulty buttons.
- When a change touches rendering or input, check it on both desktop and a
  touch-sized viewport.
- Development branch for this session: `claude/gifted-tesla-eb33ja`. Commit and
  push there unless told otherwise.
- Keep commits focused. Do not commit unrelated files.
