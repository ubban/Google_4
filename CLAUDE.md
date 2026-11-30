# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a single-file, dependency-free browser game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up.

- `index.html` — the entire game: inline `<style>`, markup, and one IIFE `<script>` (roughly lines 422–1669) that holds all game logic and rendering on a `<canvas id="gameCanvas">`.
- `README.md` — one-line title only.

There is no build step, package manager, test suite, or linter. Do not introduce one unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- Verify changes by playing the game in a browser (desktop and a mobile-width viewport). Syntax-check the script if you want a quick signal, e.g. extract the `<script>` body and run `node --check`.

## Code structure (inside `index.html`)

Top of the IIFE, in order:

1. DOM lookups (`getElementById` / `querySelectorAll`) for the HUD, overlay, touch controls, and boss bar.
2. `STORAGE_*` keys — the only persisted state, all under `skyfighter.*` in `localStorage`: best score, mute, difficulty, reduced motion.
3. Tuning tables: `DIFFICULTIES` (easy/normal/hard — spawn timing, enemy speed and fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six boss designs, selected by `(stage - 1) % BOSSES.length`).
4. Audio: lazily created `AudioContext` (`ensureAudio`), with `beep` / `noiseBurst` primitives and a `sfx` map.
5. Game state and HUD rendering (`renderHearts`, `renderBombs`, etc.).
6. Input: keyboard (`keys` map), mouse steering and click-to-fire on the canvas, and touch joystick / FIRE / BOMB buttons.
7. Spawning (`spawnEnemy`, `spawnBoss`, `spawnExplosion`), `update(dt)` for game logic, `updateBoss(dt)`, `draw()` for rendering, and `loop(now)` driving `requestAnimationFrame`.

Canvas coordinates use the `BASE_W` / `BASE_H` logical size; the element is scaled by CSS and `resize`.

## Controls (keep the in-game hint in sync)

- Move: Arrows or WASD; mouse steers; touch drag-to-fly on the left.
- Fire: Space (held) or mouse click; touch FIRE button.
- Bomb: X or Shift; touch BOMB button.
- Pause: P or Esc.
- Mute, reduced-motion, and pause are icon buttons in `#topBar`.

The control hint lives in the `#controlsHint` element in the overlay. If you change a binding, update that text too.

## Conventions

- Keep everything in the single `index.html` unless the user asks for a split. Keep styles inline and avoid external assets, CDNs, or fonts beyond the system font stack.
- Preserve the IIFE scope: don't add globals.
- Game balance lives in the constant tables above. Prefer changing those over hard-coding numbers in `update`/`draw`.
- Use `dt` (seconds or ms as already used in `update`) for any new time-based motion; don't tie movement to frame count.
- Any new `localStorage` access must stay wrapped so the game still works when storage is blocked or unavailable, and new keys go under the `skyfighter.` prefix with a `STORAGE_*` constant.
- Respect `prefers-reduced-motion` (`reducedMotion`) for new screen shake, flashes, or heavy effects.
- Touch and mobile support is a first-class requirement: keep `touch-action: none` on game surfaces and keep HUD/controls usable at phone widths.
- Keep the code plain ES2015+ with no transpilation.

## Git

- Development branch for this session: `claude/gifted-tesla-b7ohbp`. Push with `git push -u origin <branch>`.
- Do not open pull requests unless explicitly asked.
- Commit messages: short imperative summary line, then a body explaining the change when non-trivial.
