# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

`Google_4` is a small, dependency-free browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up. The entire game lives in one file, `index.html` (~1,670 lines, inline `<style>` and one inline `<script>`). `README.md` is a one-line stub.

There is no build step, package manager, bundler, framework, or test suite. Open `index.html` in a browser to play.

## Repository layout

| Path         | Purpose                                                        |
| ------------ | -------------------------------------------------------------- |
| `index.html` | The whole game: markup, CSS, and JavaScript                    |
| `README.md`  | Minimal project readme                                         |
| `CLAUDE.md`  | This file                                                      |

Git history: `Initial commit`, then `Add Sky Fighter: Raiden-style vertical shoot-em-up game`.

## Working on the game

Code is organized inside `index.html`'s single `<script>` block. Key areas, roughly in file order:

- **Persistence keys** (`STORAGE_*` constants, ~line 463): `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Reads and writes to `localStorage` must stay guarded, since storage can be unavailable (private windows, blocked site data).
- **Difficulty table** (`DIFFICULTIES`, ~line 485): `easy`, `normal`, and `hard`, each setting spawn rates, enemy speed, shoot chance, starting lives and bombs, and boss HP multiplier. Balance changes belong here.
- **Stage data** (`THEMES`, `ENEMY_TYPES`, `BOSSES`, ~lines 493–512): background palettes per stage, enemy definitions (`grunt`, `interceptor`, `tank`), and boss definitions with HP multipliers. `KILLS_PER_STAGE` (18, ~line 491) sets how many kills trigger the boss.
- **Audio** (`ensureAudio`, `beep`, `noiseBurst`, `sfx`): synthesized with the Web Audio API. No audio files.
- **Player and weapons** (`fireWeapon`, `useBomb`, `applyPowerUp`): two weapon types, `vulcan` and `laser`, each with levels 1–3. Collecting a weapon power-up raises the level; past level 3 it toggles the weapon type and resets to level 1.
- **Bosses** (`spawnBoss`, `BOSS_PATTERNS`, `updateBoss`, `killBoss`): bullet patterns are individual `fire*` helper functions.
- **Main loop** (`update`, `draw`, `loop`): `requestAnimationFrame`-driven, with delta-time `dt`. Drawing is plain canvas 2D.
- **Input**: keyboard (window `keydown`), mouse/pointer on the canvas, and on-screen touch controls (`#touchControls`, joystick plus FIRE and BOMB buttons) enabled on touch devices.
- **Layout**: canvas is a fixed logical size `BASE_W × BASE_H` (480 × 720), scaled by `resize()`. HUD elements are absolutely positioned DOM overlays.

### Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not introduce a build step or external dependencies without an explicit request.
- Match the existing style: 2-space indentation, single quotes in JS, `const`/`let`, section comments where useful.
- Preserve the `reduced-motion` option. Screen shake, flashes, and banners all have reduced-motion paths (`body.reduced-motion` in CSS, `reducedMotion` in JS).
- Keep the layout working at phone width. The page disables zoom and uses `touch-action: none` on the game surface.
- Game-feel numbers (speeds, HP, spawn rates) are tuned by eye. When changing one, mention the change and why in the commit message.

## Verifying changes

There are no automated tests or linters configured. To verify:

1. Open `index.html` in a browser (or serve the directory with any static server).
2. Play through at least one stage to exercise spawning, weapon pickups, bombs, and a boss.
3. Check the HUD, the pause menu (`P`/`Esc`), and the game-over overlay.
4. For layout or touch changes, check at a phone-sized viewport and with touch emulation enabled.
5. Check the browser console for errors. The page should run with no uncaught exceptions.

If you add a test or lint setup, document the command here.

## Git

- Development branch for this session: `claude/gifted-tesla-sfvelv`. Push with `git push -u origin <branch>`.
- Write commit messages in the imperative mood, with a short subject line that describes the gameplay or code change.
- Do not commit local artifacts or editor files; there is no `.gitignore` yet, so check `git status` before committing.
