# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a single-file browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up. Everything (markup, CSS, JavaScript) lives in `index.html`. `README.md` is a placeholder and has no setup instructions.

- No build step, bundler, package manager, or dependencies.
- No test suite, linter, or CI configuration exists.
- To run it, open `index.html` in a browser, or serve the directory with any static file server.

## File layout

| Path | Purpose |
| --- | --- |
| `index.html` | The whole game: `<style>` (lines 10–359), DOM/HUD markup and `<canvas id="gameCanvas">` (~363–421), and one IIFE `<script>` (~422–end) |
| `README.md` | Placeholder title only |

Inside the game script, the code is organized into these sections (search for the `// ----------` comment headers):

- **Config constants:** `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`.
- **Persistence:** `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`).
- **Audio:** a lazily created `AudioContext` (`ensureAudio`) and a `sfx` object built from `beep` and `noiseBurst`. Audio starts only after a user gesture.
- **Input:** keyboard (`keys` map), touch joystick and fire/bomb buttons, and mouse on the canvas.
- **Game state and logic:** `resetGame`, `update(dt)`, spawners (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), weapons (`fireWeapon`, `applyPowerUp`), bombs (`useBomb`), bosses (`updateBoss`, `killBoss`), and lives/game over (`loseLife`, `endGame`).
- **Rendering:** `draw()` and helpers `drawPlane`, `drawBossShip`, `drawClouds`. `loop(now)` drives the frame and calls `requestAnimationFrame`.
- **Accessibility and UX:** `announce()` for screen readers, a reduced-motion toggle, `screenShake`, `flashHit`, and a responsive `resize()` against a `480×720` base resolution.

## Game rules worth knowing

- **Difficulty** (`DIFFICULTIES`) sets spawn rate, enemy fire chance, starting lives (3–4), starting bombs (2–3), and boss HP multiplier.
- **Stages** advance every `KILLS_PER_STAGE` (18) kills. Each stage cycles through `THEMES`. Bosses come from `BOSSES`.
- **Enemies:** `grunt` (stage 1+), `interceptor` (stage 1+, weaves), `tank` (stage 2+, 4 HP).
- **Controls:** arrow keys or WASD to move, Space to fire, `X` or Shift to bomb, `P` or Escape to pause.

## Conventions

- Keep the game in a single `index.html` unless the user asks for a split. Do not add a build step or dependencies without asking.
- Keep all code inside the existing IIFE. Do not add globals.
- Match the existing style: 2-space indent, `const` by default, arrow callbacks, and `localStorage` keys under the `skyfighter.` prefix.
- Put tunable numbers in the config constants at the top of the script, not inline in logic.
- Preserve the `prefers-reduced-motion` and mute behaviour when changing effects or audio.

## Verifying changes

There are no automated tests. Verify by loading `index.html` in a browser and playing through the affected path. Check at least:

1. Start, play, pause and resume, and game over with the high score saved.
2. Each difficulty, and a stage transition.
3. Touch controls, if the change touches input or layout.
4. The browser console shows no errors.

## Git

- Development branch for this work: `claude/gifted-tesla-3nxgd6`.
- Keep commits focused. Describe the gameplay or UI change in the message.
