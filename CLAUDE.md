# CLAUDE.md

Guidance for working in this repository.

## What this is

Sky Fighter, a Raiden-style vertical shoot-'em-up built as a single self-contained HTML5 canvas page.

- `index.html` contains all markup, CSS (`<style>`, roughly lines 10–421) and JavaScript (`<script>`, roughly lines 422–1668). The game logic is one IIFE.
- `README.md` is a placeholder with no setup instructions.
- There is no build step, no package manager, no bundler, no test suite, and no linter. Open `index.html` in a browser to run it.

## Running and checking changes

- Run: open `index.html` directly, or serve the folder with any static server (for example `python3 -m http.server`) and visit it.
- There are no automated tests. Verify changes by playing the game in a browser, at both desktop and touch-sized viewports, on the affected code path.
- For a quick syntax check of the script, extract the `<script>` block and run `node --check` on it.

## Code layout inside `index.html`

The script is organised in sections, in this order:

1. **DOM refs and storage keys.** `STORAGE_*` constants for `localStorage` (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`).
2. **Tuning tables.** `DIFFICULTIES` (spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (sky palettes per stage), `ENEMY_TYPES`, `BOSSES`. Balance changes usually belong here.
3. **Audio.** Lazily created `AudioContext` (`ensureAudio`), with `beep`, `noiseBurst`, and a named `sfx` table. Sound is gated by the mute setting.
4. **HUD and effects.** Hearts and bombs rendering, combo pop-ups, stage banner, screen shake, hit and bomb flashes.
5. **Input.** Keyboard (`keys` map), mouse aim via `mouseTarget`, and touch controls (joystick, fire and bomb buttons) shown when `isTouchDevice` is true.
6. **Game state and update.** `resetGame`, `fireWeapon`, `useBomb`, `update(dt)`, `applyPowerUp`, boss attack patterns (`fire*` helpers), `updateBoss`, `killBoss`, `loseLife`, `endGame`, `togglePause`.
7. **Rendering.** `draw()` and helpers `drawPlane`, `drawBossShip`, `drawClouds`.
8. **Loop.** `loop(now)` drives `update` and `draw` through `requestAnimationFrame`. `trackPerf` keeps a rolling frame-time average.

Game logical size is `BASE_W = 480` by `BASE_H = 720`. `resize()` scales the canvas to fit the window, capped at 1.6×.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not add a build step, framework, or external dependency without being asked.
- Keep the existing style: two-space indent, single quotes, `const` by default, and the IIFE wrapper. Keep the DOM-id lookups at the top of the script.
- Respect the accessibility features already present: the `prefers-reduced-motion` setting (`reducedMotion`), the `srLive` live region for `announce()`, and the keyboard and touch parity for controls.
- Persist user settings only through the existing `STORAGE_*` keys. Guard `localStorage` reads with the existing defaults.
- Keep changes to game balance in the tuning tables rather than scattering magic numbers through the update logic.

## Git

- Development branch for this session: `claude/gifted-tesla-6b3k23`. Do not push to other branches without explicit permission.
- Commit messages: short imperative summary, followed by a body that explains the why when it is not obvious.
- Do not open pull requests unless asked.
