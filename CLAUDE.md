# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up rendered on an HTML5 `<canvas>`.

| Path | Purpose |
| --- | --- |
| `index.html` | The entire game: inline CSS (`<style>`, ~lines 10–359), markup (`<body>`, ~361–421), and game code (one inline `<script>`, ~422–end). |
| `README.md` | Minimal placeholder (title only). |
| `CLAUDE.md` | This file. |

There is no build step, no package manager (no `package.json`), no bundler, no framework, and no automated test suite. Open `index.html` directly in a browser to run it.

## Running and verifying

- Run: open `index.html` in a modern browser, or serve the directory with any static server (e.g. `python3 -m http.server` and visit `/index.html`).
- There are no tests or linters configured. Verify changes by loading the page and playing through the affected behavior (menu → start → gameplay → game over).
- Check at least one desktop viewport and one narrow/touch viewport when touching layout or controls, since the game scales to the window and has touch controls.

## Architecture of `index.html`

The inline script is organized as plain top-level functions and `let`/`const` state in a single scope. Key sections, in source order:

1. **DOM references** (`const xEl = document.getElementById(...)`) and storage keys (`STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED`, all prefixed `skyfighter.`).
2. **Accessibility/perf helpers**: `announce()` (writes to the `#srLive` live region) and `trackPerf()`, which sets a `quality` level (0 full, 1 medium, 2 low) from average frame time.
3. **Tuning tables**:
   - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rates, enemy speed, shoot chance, starting `lives`, `bombs`, and `bossHpMul`.
   - `KILLS_PER_STAGE` (18) controls stage progression.
   - `THEMES` (six sky palettes, selected by `(stage - 1) % THEMES.length`).
   - `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), with `minStage` gating.
   - `BOSSES` (six bosses, selected by `(stage - 1) % BOSSES.length`, with `hpMul`).
4. **Audio**: lazily created `AudioContext` (`ensureAudio()`), with `beep()` and `noiseBurst()` primitives and a named `sfx` map. Respect the `muted` flag.
5. **UI feedback**: HUD rendering (`renderHearts`, `renderBombs`), `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake`.
6. **Layout**: `resize()` scales the fixed `BASE_W × BASE_H` (480×720) playfield to fit the window (max scale 1.6).
7. **Input**: keyboard (`keys` map on `e.code`), touch joystick and fire/bomb buttons, and mouse/pointer targeting on the canvas.
8. **Game state**: `resetGame()` initializes `player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`, `boss`, plus score/lives/chain/multiplier/stage variables.
9. **Entities and combat**: `spawnEnemy()`, `spawnBoss()`, `spawnExplosion()`, `useBomb()`, `fireWeapon()` (Vulcan/Laser, 3 power levels), and boss attack patterns (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`).
10. **Main loop**: `update(dt)` → `draw()` → `loop(now)` driven by `requestAnimationFrame`.

### Controls (for reference when editing input code)

- Move: arrow keys or `WASD`; mouse/pointer also steers.
- Fire: `Space` (held) or the on-screen fire button.
- Bomb: `X` or either `Shift`, or the bomb button.
- Pause: `P` or `Escape`.

### Persistence

Only `localStorage` is used, under the `skyfighter.*` keys above. Every read must tolerate missing or invalid values (the code already uses `|| default` and `!== null` checks). Keep this pattern if adding new settings, and keep keys namespaced with `skyfighter.`.

## Conventions

- **Single file**: keep the game in `index.html` unless there is a clear reason to split it. Do not add a build system, dependencies, or a framework without the user asking.
- **Vanilla JS**: match the existing style (`const`/`let`, arrow functions for callbacks, plain function declarations). Do not introduce modules or external CDN scripts.
- **Naming**: `camelCase` for functions and variables, `UPPER_SNAKE_CASE` for constant tables and storage keys, DOM element variables end in `El` (or match their element id).
- **Tuning values** belong in the constant tables near the top of the script, not inlined in logic, so balance changes stay in one place.
- **Accessibility**: respect `prefers-reduced-motion` (the `reducedMotion` flag, which the user can also toggle, gates flash and similar motion effects), keep the `aria-live` announcements working, and keep the `sr-only` pattern for screen-reader-only text.
- **Mobile**: preserve `touch-action: none` on the body and the touch control zones. Don't break the 16px-gutter / no-horizontal-scroll layout.
- **Comments**: keep them short and only where the intent isn't obvious from the code.

## Git workflow

- Default working branch for this session: `claude/gifted-tesla-ljvn1u`. Commit there and push with `git push -u origin <branch>`.
- Do not push to other branches without explicit permission.
- Do not open a pull request unless the user explicitly asks for one.
- Commit messages: short imperative summary line, optional body explaining the why. Keep them focused on the change.

## Known gaps

- No tests, linting, or CI are configured. Adding any of these is a decision for the user.
- `README.md` is a placeholder and contains only a title plus a stray timestamp line; it could be replaced with real project documentation if the user wants.
