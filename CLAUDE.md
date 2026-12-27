# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a single-file, Raiden-style vertical shoot-'em-up that runs in the browser on an HTML `<canvas>`. There is no build step, no bundler, no package manager, and no test suite.

- `index.html` — the entire game: markup, CSS (`<style>`), and JavaScript (`<script>`, wrapped in one IIFE with `'use strict'`).
- `README.md` — minimal project readme.
- `CLAUDE.md` — this file.

To run the game, open `index.html` in a browser (or serve the directory with any static server). Nothing needs to be installed.

## Repository layout (inside `index.html`)

| Region | Approx. location | Contents |
| --- | --- | --- |
| `<head>` | lines 1–9 | Meta tags, theme color, inline SVG favicon |
| `<style>` | lines 10–~360 | HUD, overlay, touch controls, boss bar, vignette/flash, animations, reduced-motion rules |
| Markup | lines ~362–420 | `#container`, `#hud`, `#bossBarWrap`, `#topBar`, `#touchControls`, `#overlay` |
| `<script>` | lines 422–1669 | Game logic in one IIFE |

Key sections of the script, in order: DOM references and storage keys → adaptive performance → config tables (`DIFFICULTIES`, `THEMES`, `ENEMY_TYPES`, `BOSSES`) → audio (`ensureAudio`, `beep`, `noiseBurst`, `sfx`) → HUD rendering and effects → resize/canvas scaling → input (keyboard, joystick, mouse, touch) → game state (`resetGame`) → drawing helpers (`drawPlane`, `drawBossShip`) → spawning → combat (`fireWeapon`, `useBomb`, `update`) → power-ups → boss patterns (`BOSS_PATTERNS`, `updateBoss`, `killBoss`) → lives and game over (`loseLife`, `endGame`) → pause → `draw()` → `loop(now)`.

## Running and verifying changes

- No build, lint, or test commands exist. Verify changes by loading `index.html` in a browser and playing.
- For a quick syntax check of the script block, extract the `<script>` contents to a scratch file outside the repo and run `node --check` on it, e.g.:
  `sed -n '/<script>/,/<\/script>/p' index.html | sed '1d;$d' > <scratch>/check.js && node --check <scratch>/check.js`
- Test both desktop (keyboard/mouse) and touch layouts when changing input, HUD, or the overlay. The canvas scales via `resize()` with a base resolution of **480×720** (`BASE_W`, `BASE_H`).

## Gameplay systems and tuning constants

When changing balance, edit the config tables rather than hard-coding values in logic.

- **Difficulty** (`DIFFICULTIES`): `easy`, `normal`, `hard`. Each sets `spawnBase`, `spawnMin`, `enemySpeed`, `enemyShootChance`, `lives`, `bombs`, and `bossHpMul`. The selection is persisted.
- **Stages**: `KILLS_PER_STAGE = 18`. Reaching that many kills in a stage triggers a boss fight (`spawnBoss`, after a short warning delay). Defeating the boss increments `stage`. The theme is `THEMES[(stage - 1) % THEMES.length]` (six themes, cycled). Bosses come from `BOSSES` (six entries, with `hpMul` multipliers), selected by stage.
- **Enemies** (`ENEMY_TYPES`): `grunt`, `interceptor` (fast, weaving), `tank` (4 HP, unlocks at stage 2). Each has `w`, `h`, `hp`, `speedMul`, `score`, and `minStage`.
- **Weapons**: two types, `vulcan` and `laser`, each with levels 1–3 (`fireWeapon`). A weapon power-up raises the level; at level 3 it toggles to the other weapon and resets to level 1. Fire delay is 0.15 s for vulcan and 0.10 s for laser.
- **Power-ups** (`applyPowerUp`, `maybeSpawnPowerUp`): `life`, `bomb`, `weapon`.
- **Bombs** (`useBomb`): cleared with `X` or `Shift`, or the BOMB button on touch.
- **Bosses** (`BOSS_PATTERNS`, `updateBoss`): each boss cycles attack patterns (radial, aimed spread, columns, spiral burst, cross, seeded homing, double ring). `killBoss` handles defeat.
- **Scoring**: `addScore` increments a kill chain; the multiplier is `1 + min(9, floor(chain / 5))` (x1–x10). The chain resets via `breakChain` after a timeout (`chainTimer`) or when the player is hit. The HUD shows the multiplier (`#mult`).
- **Power-up drops** (`maybeSpawnPowerUp`): 6% life, 8% bomb, 20% weapon, otherwise nothing.

## Persistence

`localStorage` keys (defined near the top of the script). Keep these names stable, or migrate existing values if they must change:

- `skyfighter.bestScore`
- `skyfighter.muted`
- `skyfighter.difficulty`
- `skyfighter.reducedMotion`

The reduced-motion default comes from `prefers-reduced-motion` unless the user has set it explicitly.

## Controls (keep the in-game hint in sync)

- **Desktop**: mouse moves and fires on click; Arrows/WASD move; Space fires; `X` or Shift bombs; `P` or Esc pauses.
- **Touch**: drag left zone to fly (joystick), tap FIRE, tap BOMB.

The on-screen hint is `#controlsHint` in the overlay markup. Update it whenever a control changes.

## Performance and accessibility

- `trackPerf` samples frame time over 45 frames and steps a `quality` level (0–2) up or down. Expensive effects should respect `quality`.
- `dt` is clamped to 50 ms per frame in `loop`, so physics stays stable after tab switches.
- Reduced-motion mode disables screen shake, flashes, and pulses. Any new visual effect that moves the screen or flashes should check `reducedMotion`.
- A polite live region (`#srLive`) announces key events through `announce(text)`. Use it for new important state changes.

## Conventions for edits

- Keep everything in `index.html` unless the user asks for a split. Do not introduce a build step or external dependencies without discussion.
- Keep the code inside the existing IIFE and `'use strict'` mode. Do not add globals.
- Use `const` and `let`, arrow functions for callbacks, and the existing naming style (camelCase for functions and variables, UPPER_SNAKE_CASE for config constants).
- Prefer editing config tables over adding magic numbers.
- Keep the visual theme consistent: the sky gradient, HUD pill styling, and the existing enemy and boss palettes.
- Make small, focused changes, and check them in a browser before committing.

## Git

- Default development branch for this work: `claude/gifted-tesla-xs5xzb`.
- Write clear commit messages that describe the gameplay or code change.
