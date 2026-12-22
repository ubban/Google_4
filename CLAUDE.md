# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a
Raiden-style vertical shoot-em-up written as a single-page HTML5 canvas game.

| File         | Purpose                                                        |
| ------------ | -------------------------------------------------------------- |
| `index.html` | The entire game: markup, inline CSS (`<style>`), inline JS (`<script>`). |
| `README.md`  | Repository title only.                                         |

There is no build step, package manager, bundler, framework, or test suite. Nothing
needs to be installed. Open `index.html` directly in a browser to play.

## Running and verifying changes

- Run: open `index.html` in a browser (or serve the directory with any static server,
  e.g. `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by loading the
  page and playing through the affected behaviour. For a visual or interactive check,
  the Playwright install in the sandbox can drive headless Chromium.
- Syntax-check the inline script after editing if you want a quick guard, for example by
  extracting the `<script>` block and running `node --check` on it.

## Code structure of `index.html`

- **CSS** (`<style>`, roughly lines 10–362): HUD pills, glassmorphic overlay card,
  touch controls, and animation keyframes. Colors and layout live here.
- **Markup** (roughly lines 363–421): `<canvas id="gameCanvas">`, HUD elements
  (`#score`, `#best`, `#mult`, `#hearts`, `#bombs`, `#weaponName`, `#weaponLvl`),
  overlay, boss bar, touch controls, and the stage banner / combo pop elements.
- **Script** (roughly lines 422–1668): one IIFE wrapped in `'use strict'`. Nothing is
  exported to `window`. Main sections, in file order:
  - Config constants: `DIFFICULTIES` (easy / normal / hard), `KILLS_PER_STAGE`,
    `THEMES` (six stage palettes), `ENEMY_TYPES`, `BOSSES` (six bosses, each with a
    palette and `hpMul`), `BOSS_PATTERNS` (bullet-pattern generators).
  - Audio: `ensureAudio`, `beep`, `noiseBurst`, and the `sfx` helpers. Audio is created
    lazily on the first user gesture.
  - Input: keyboard (`keys` map), touch joystick and fire/bomb buttons, and mouse on the
    canvas. See the controls section below.
  - Rendering: `resize` (scales to `BASE_W` × `BASE_H` = 480 × 720), `drawPlane`,
    `drawBossShip`, `drawClouds`, and the main `draw()`.
  - Simulation: `update(dt)`, `spawnEnemy`, `spawnBoss`, `fireWeapon`, `useBomb`,
    `updateBoss`, `killBoss`, `applyPowerUp`, `loseLife`, `endGame`, `togglePause`.
  - Game loop: `loop(now)` runs on `requestAnimationFrame`. `dt` is clamped to 0.05 s.
    Updates and draws run only when `running && !paused`.

## Gameplay and controls (for reference when changing behaviour)

- **Keyboard:** arrow keys or WASD to move, Space to fire (hold), `X` / Shift to bomb,
  `P` / Escape to pause.
- **Touch:** left-side joystick to move, fire button, bomb button.
- **Mouse:** move over the canvas to steer; mouse button to fire.
- **Progression:** stages advance every `KILLS_PER_STAGE` (18) kills and end in a boss.
  Stages cycle through `THEMES`.
- **Scoring:** a kill-chain multiplier (`breakChain` resets it), shown in `#mult`.
- **Weapons:** Vulcan and Laser, with power levels 1–3. Weapon power-ups raise the level
  until it reaches 3, then switch weapon and reset the level to 1 (see `applyPowerUp`).
- **Bombs:** limited per difficulty; they clear the screen and damage bosses.

## Persistence

The game stores these keys in `localStorage`. Changing a key name resets that setting
for existing players, so only rename one deliberately.

| Key                       | Meaning                          |
| ------------------------- | -------------------------------- |
| `skyfighter.bestScore`    | Best score (number)              |
| `skyfighter.muted`        | Mute flag (`'1'` / `'0'`)        |
| `skyfighter.difficulty`   | Selected difficulty name         |
| `skyfighter.reducedMotion`| Reduced-motion flag (`'1'` / `'0'`) |

Reads are not wrapped in `try/catch`. If you add storage access, guard it, because
`localStorage` can throw in some privacy modes.

## Conventions

- Keep the project as a single self-contained `index.html` unless there is a clear
  reason to split it. Don't add a build system or dependencies for small changes.
- Match the existing style: 2-space indentation, `const`/`let`, arrow functions for
  callbacks, and short section-comment-free helper functions grouped by responsibility.
- Keep gameplay tuning in the config objects (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`,
  `THEMES`) rather than hard-coding numbers in logic.
- Respect the accessibility features already present: the `srLive` live region for
  announcements, and the reduced-motion setting that gates screen shake and similar
  effects. New motion effects should honor the same flag.
- Mobile support is part of the design. Changes to layout or input should be checked
  at phone widths and with touch controls.

## Git

- Development branch for this work: `claude/gifted-tesla-v9ny7z`.
- Commit messages are imperative and descriptive, with a short summary line followed by
  bullet points for details, as in the existing history.
