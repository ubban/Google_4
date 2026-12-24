# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

`Google_4` is a single-page browser game, **Sky Fighter** — a Raiden-style vertical shoot-'em-up. The entire game (HTML, CSS, and JavaScript) lives in one file:

- `index.html` (~1,670 lines): markup in the top section, `<style>` block (~lines 10–362), canvas and overlay DOM (~363–421), and one inline `<script>` IIFE (~lines 422–1668).
- `README.md`: a placeholder. It contains only a title and a stray timestamp line.

There is no build step, no package manager, no test suite, and no dependencies. Open `index.html` in a browser to run it.

## Running and verifying

- Run: open `index.html` directly, or serve the directory with any static server (for example `python3 -m http.server`) and visit it.
- There are no automated tests or linters configured. Verify changes by playing the game in a browser, or with Playwright if a scripted check is needed. Check both desktop keyboard controls and touch controls when touching input code.
- The Playwright/Chromium setup in the environment is preconfigured; do not reinstall it.

## Code layout inside `index.html`

The script is a single `(function () { 'use strict'; ... })();` closure. Nothing is exposed on `window`, so there are no globals to coordinate. The main sections, in order:

1. **DOM references** — `getElementById` lookups for HUD, overlay, and touch controls.
2. **Persistence keys** — `localStorage` keys prefixed `skyfighter.`: `bestScore`, `muted`, `difficulty`, `reducedMotion`.
3. **Adaptive performance** — `trackPerf` samples frame time and steps a `quality` level (0 full, 1 medium, 2 low).
4. **Config tables** — `DIFFICULTIES` (easy/normal/hard), `THEMES` (six stage backgrounds), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses), `KILLS_PER_STAGE = 18`.
5. **Audio** — a lazily created `AudioContext` (`ensureAudio`) with `beep` and `noiseBurst` helpers and an `sfx` object. Sound is muted via the `muted` flag.
6. **HUD helpers** — hearts, bombs, combo popups, stage banner, screen shake, screen flash.
7. **Input** — keyboard (`keys` map keyed by `e.code`), a virtual joystick and fire/bomb buttons for touch, and mouse movement/fire on the canvas.
8. **Game state and logic** — `resetGame`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `applyPowerUp`, `fireWeapon`, `useBomb`, `update(dt)`, `loseLife`, `endGame`, `togglePause`.
9. **Boss patterns** — `BOSS_PATTERNS` is an array of per-boss bullet-pattern functions (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`). `updateBoss` and `killBoss` drive them.
10. **Rendering** — `draw()` plus helpers `drawPlane`, `drawBossShip`, `drawClouds`.
11. **Main loop** — `loop(now)` clamps `dt` to 0.05 s, runs `update` and `draw` only when `running && !paused`, then re-queues via `requestAnimationFrame`.

## Game rules worth knowing

- **Lives and bombs** depend on difficulty: easy has 4 lives and 3 bombs; normal and hard have 3 lives and 2 bombs. Hard also multiplies boss HP by 1.3.
- **Power-ups** drop from enemies: `life` (6%), `bomb` (8%), and `weapon` (20%). A weapon pickup raises the weapon level up to 3, then toggles between `vulcan` and `laser` and resets to level 1.
- **Stages** advance after `KILLS_PER_STAGE` kills, which triggers a boss fight. Stage backgrounds cycle through `THEMES`.
- **Bombs** can be triggered with `X`, `Shift`, or the touch bomb button.
- **Pause** is `P` or `Escape`.

## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Move | Arrow keys or `WASD` | Virtual joystick (left) |
| Fire | `Space` (held) | Fire button (held) |
| Bomb | `X` or `Shift` | Bomb button |
| Pause | `P` or `Escape` | — |

Mouse: move the pointer over the canvas to steer; hold the mouse button to fire.

## Conventions

- Keep everything in `index.html` unless the project grows enough to justify splitting it. If you do split it, update this file.
- Keep the single-IIFE structure and `'use strict'`. Add new config as entries in the existing tables (`DIFFICULTIES`, `THEMES`, `ENEMY_TYPES`, `BOSSES`) rather than hard-coding numbers in logic.
- New `localStorage` keys should use the `skyfighter.` prefix.
- Honor the existing reduced-motion setting: gate new screen shake, flashes, or particle-heavy effects on `reducedMotion`.
- Keep the adaptive `quality` level in mind when adding per-frame cost; cheap effects should degrade with it.
- Keyboard and touch must both work for any new player action.
- Don't add a build step, framework, or dependency without an explicit request.

## Git

- Development branch for this session: `claude/gifted-tesla-a2azgy`. Push there with `git push -u origin <branch>`.
- Do not open a pull request unless explicitly asked.
