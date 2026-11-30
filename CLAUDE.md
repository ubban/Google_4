# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only real content is **Sky Fighter**, a
Raiden-style vertical shoot-em-up built as a single-page HTML5 canvas app.

| File        | Purpose                                                        |
|-------------|----------------------------------------------------------------|
| `index.html`| The entire game: markup, CSS (`<style>`), and JS (`<script>`) |
| `README.md` | Minimal project readme                                         |
| `CLAUDE.md` | This file                                                      |

There is no `package.json`, bundler, framework, test suite, linter, or CI config.
Do not add build tooling unless the user asks for it.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static
server (for example `python3 -m http.server` from the repo root). No install step.

## Code layout inside `index.html`

- **`<style>`** (lines 10–359): all styling. The HUD is pill-shaped, the
  overlay is a glassmorphic card, and there are keyframe animations for hit flash,
  vignette pulse, and screen shake.
- **Markup** (lines 361–421): `#gameCanvas`, the HUD elements, `#overlay`
  (title, stats, difficulty buttons, start button), touch controls, and
  mute/motion/pause buttons.
- **`<script>`** (starts around line 422): a single IIFE with `'use strict'`. Nothing
  is exposed on `window` except event listeners. Keep it that way.

Major sections of the script, in order:

1. DOM references and constants: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`,
   `ENEMY_TYPES`, `BOSSES`, and the `STORAGE_*` keys.
2. Persistence and settings (best score, mute, difficulty, reduced motion) via `localStorage`.
   Also the adaptive performance system (`trackPerf`, a `quality` level 0–2 that lowers effect cost on slow frames).
3. Audio: a lazily created `AudioContext` (`ensureAudio`), with `beep` and `noiseBurst` helpers and a `sfx` object.
4. HUD and effect helpers: hearts, bombs, combo pops, stage banner, screen shake, flashes.
5. Input: keyboard, a virtual joystick and buttons for touch, and mouse steering on the canvas.
6. Game state and simulation: `resetGame`, `update(dt)`, `spawnEnemy`, `spawnBoss`,
   `fireWeapon`, `useBomb`, power-ups (`applyPowerUp`), the scoring chain (`addScore`, `breakChain`).
7. Boss patterns: the `BOSS_PATTERNS` array and the `fire*` helpers, driven by `updateBoss`.
8. Rendering: `draw()` and its helpers (`drawPlane`, `drawBossShip`, `drawClouds`).
9. Main loop: `loop(now)` calls `trackPerf(dt)`, then `update` and `draw`, then requests the next frame.

## Gameplay and controls (keep the in-game hint in sync)

- Keyboard: arrows or WASD to move, Space to fire, X or Shift for a bomb, P or Esc to pause.
- Mouse: move to steer, click to fire.
- Touch: drag on the left to fly, tap FIRE, tap BOMB.
- Difficulty (`easy` / `normal` / `hard`) changes spawn rate, enemy speed, enemy fire
  chance, starting lives, starting bombs, and boss HP multiplier. Change values in
  `DIFFICULTIES`.
- Stages advance every `KILLS_PER_STAGE` kills. A boss appears at the end of a stage.
- The `controlsHint` paragraph in the markup describes the controls. Update it whenever
  you change a binding.

## Persistence

`localStorage` keys, all prefixed `skyfighter.`:

- `skyfighter.bestScore`
- `skyfighter.muted`
- `skyfighter.difficulty`
- `skyfighter.reducedMotion`

Every read and write must be safe. Accessing `localStorage` can throw in private
windows or when site data is blocked. Wrap new accesses in `try/catch`, or make sure
the game still works without them. Do not rename existing keys, because that would
silently reset players' saved data.

## Conventions when editing

- **Single file.** Put new code in `index.html` unless the user asks for a split.
  Don't introduce external dependencies, CDN scripts, or fonts without asking.
- **Keep the IIFE and `'use strict'`.** Put new state and helpers inside the IIFE.
- **Use named constants** in the existing tables (`ENEMY_TYPES`, `BOSSES`,
  `DIFFICULTIES`, `THEMES`) rather than adding magic numbers to logic.
- **Time-based updates.** `update(dt)` takes a delta time. Scale movement and timers
  by `dt` so the game runs at the same speed regardless of frame rate.
- **Reduced motion.** Respect the `reducedMotion` setting for new screen shake,
  flashes, or particle-heavy effects.
- **Audio.** Route new sounds through the existing `sfx` helpers. Respect `muted`, and
  don't create new `AudioContext`s.
- **Accessibility.** Announce important state changes through the existing `srLive`
  live region, as `announce()` does.
- **Mobile.** Keep the layout working at portrait phone sizes. `resize()` scales the
  `BASE_W` × `BASE_H` (480 × 720) logical canvas to fit the viewport.
- **Don't use `innerHTML` with untrusted input.** The current HUD writes only numeric
  values. Use `textContent` for any text you add.

## Verifying changes

There is no automated test suite. After a change:

1. Open the page in a browser (or use a headless browser) and check the console for errors.
2. Play through at least one stage, and check the affected feature: a weapon, a boss
   pattern, a power-up, the HUD, pause, or the overlay.
3. For a UI change, check both a desktop viewport and a narrow phone-sized viewport.
4. Confirm that mute, difficulty, best score, and reduced-motion settings still persist across reloads.

## Git

- Development branch: `claude/gifted-tesla-t4vb1v`. Commit and push there. Don't push to
  other branches without explicit permission.
- Write clear commit messages that describe the gameplay or UI change, not just the file touched.
- Don't create a pull request unless the user asks for one.
