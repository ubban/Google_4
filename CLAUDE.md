# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs in the browser. The entire game is a single self-contained file, `index.html`, with inline CSS and a single inline `<script>` that draws everything on a `<canvas>` (2D context). There is no build step, bundler, framework, package manager, or test suite.

Repository layout:

- `index.html` — the whole game (markup, styles, and logic, ~1,670 lines).
- `README.md` — a one-line placeholder.
- `CLAUDE.md` — this file.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`) and visit it.
- There are no automated tests, linters, or build commands. Verify changes by loading the page and playing: check the title overlay, start/pause/resume, each difficulty, a stage transition, a boss fight, bomb use, power-up pickup, game over, and the best-score persistence across reloads.
- When a change affects layout or touch handling, also check a narrow viewport and the mobile controls (joystick, FIRE, BOMB).

## Code structure (inside `index.html`)

Everything in the script lives in one IIFE (`'use strict'`). Key sections, in file order:

1. **DOM references and constants** — `STORAGE_*` keys (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`), `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`.
2. **Adaptive quality** — `trackPerf` samples frame times and steps a `quality` level (0 full, 1 medium, 2 low) up or down to hold frame rate.
3. **Audio** — `ensureAudio`, `beep`, `noiseBurst`, and a named `sfx` table. Audio is created lazily on the first user gesture.
4. **UI helpers** — hearts/bombs rendering, hit/bomb flashes, combo pop-ups, stage banner, screen shake, mute and reduced-motion toggles, and `announce` for screen readers (via `#srLive`).
5. **Input** — keyboard (arrows/WASD, Space fire, X/Shift bomb, P/Esc pause), mouse (steer and click to fire), and touch (`joystickStart`/`joystickMove`/`joystickEnd`, FIRE and BOMB buttons).
6. **Game state and lifecycle** — `resetGame`, `resize` (fixed logical canvas of `BASE_W` × `BASE_H` = 480 × 720, scaled to fit), `endGame`, `togglePause`, `loseLife`.
7. **Entities and spawning** — `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `spawnExplosion`, `rectsOverlap` for collisions.
8. **Weapons and scoring** — `fireWeapon` (Vulcan and Laser, each with 3 power levels), `useBomb` (clears the screen and damages bosses), `addScore` with a kill-chain multiplier that `breakChain` resets.
9. **Power-ups** — `applyPowerUp` handles `life`, `bomb`, and `weapon` (weapon upgrades to level 3, then toggles Vulcan/Laser).
10. **Bosses** — `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, seeded homing, double ring) driven by `updateBoss`; `killBoss` ends a stage.
11. **Main loop** — `update(dt)` (logic), `draw()` (rendering, including parallax clouds and the sun glow), and `loop(now)` (driven by `requestAnimationFrame`, with `dt` clamped to 0.05 s).

The `DOM` IDs and CSS classes are coupled to the script. When you rename or remove an element, update the `getElementById` / `querySelector` calls and any matching CSS together.

## Conventions

- **Single-file constraint.** Keep the game in `index.html` unless the user asks for a restructure. Do not introduce a build step, npm dependencies, or external assets without asking.
- **No external network dependencies.** The icon is an inline SVG data URI. Keep it that way so the game works offline.
- **Preserve the IIFE and `'use strict'`.** Keep new state inside the closure rather than on `window`.
- **Frame-rate independence.** Movement and timers use `dt` in seconds. New timers should follow that pattern instead of counting frames.
- **Persist through the existing keys.** Store settings only under the `skyfighter.*` keys, and wrap `localStorage` access so a blocked storage environment does not crash the game (the current code reads it directly, so keep any new reads defensive).
- **Accessibility.** Respect `prefers-reduced-motion` (the reduced-motion toggle gates screen shake, flashes, and pulses). Announce important state changes through `announce()`.
- **Mobile-first input.** Every action must be reachable on touch as well as keyboard and mouse. Keep touch targets large enough and avoid hover-only interactions.
- **Match the existing style.** Use `const`/`let`, two-space indentation, and the compact one-line object literals used in `DIFFICULTIES`, `ENEMY_TYPES`, and `BOSSES`.

## Tuning

Gameplay balance is data-driven. Prefer adjusting these tables over touching the logic:

- `DIFFICULTIES` — spawn rate, enemy speed and fire chance, starting lives and bombs, and boss HP multiplier per difficulty.
- `ENEMY_TYPES` — size, HP, speed multiplier, score value, and the earliest stage each type appears in.
- `BOSSES` — names, colors, and HP multiplier per boss. Stage N uses `BOSSES[(N - 1) % BOSSES.length]`, so the list cycles.
- `KILLS_PER_STAGE` — kills required to advance a stage.

## Git and delivery

- Develop on the branch `claude/gifted-tesla-b9wh5h`. Push with `git push -u origin claude/gifted-tesla-b9wh5h`.
- Commit messages should be short and imperative in the summary line, with a body that explains the why when the change is not obvious.
- Do not open a pull request unless the user asks for one.
