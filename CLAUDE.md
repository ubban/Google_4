# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. The entire game is a single self-contained file, `index.html`, with inline CSS and one inline `<script>` block (an IIFE in strict mode). There is no framework, no bundler, no `package.json`, and no test suite.

Other files:
- `README.md` — a placeholder; it contains no setup instructions.

## Running and testing

- **Run:** open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server` and visit `/index.html`).
- **Build:** none. Edit the HTML file and reload.
- **Tests / lint:** none exist. Verify changes by playing the game in a browser, including the affected difficulty, weapon, boss, and mobile-touch paths where relevant.

## Code layout (`index.html`)

- **CSS** (~lines 10–362): HUD pills, glassmorphic overlay card, touch controls, boss bar, and animation keyframes.
- **Markup** (~lines 363–421): the `<canvas id="gameCanvas">`, overlay, HUD elements, and touch controls.
- **Script** (~lines 422–1667): everything else, grouped by section comments:
  - DOM lookups and `STORAGE_*` keys
  - Adaptive performance (`trackPerf`, `quality` 0–2)
  - Tuning tables: `DIFFICULTIES`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`
  - Audio (`ensureAudio`, `beep`, `noiseBurst`, and the `sfx` helpers)
  - HUD and effects (hearts, bombs, combo pop, stage banner, screen shake, flashes)
  - Input (keyboard, joystick, fire/bomb buttons, mouse on canvas)
  - Game state: `resetGame`, `update(dt)`, `draw()`, `loop(now)`
  - Entities and mechanics: spawning, power-ups, weapons (`fireWeapon`), bombs (`useBomb`), score/chain (`addScore`, `breakChain`)
  - Bosses: `BOSS_PATTERNS`, `updateBoss`, `killBoss`
  - Lifecycle: `loseLife`, `endGame`, `togglePause`

The game loop is a `requestAnimationFrame` loop. `dt` is clamped to 0.05 s. `update(dt)` runs only when the game is running and not paused.

## Game design constants

Keep these in mind when changing balance:
- Logical canvas is **480 × 720**, scaled to fit the window (max 1.6×).
- Difficulty (`easy` / `normal` / `hard`) controls spawn rate, enemy speed, enemy fire chance, starting lives, starting bombs, and boss HP multiplier.
- `KILLS_PER_STAGE = 18`. Each stage advances the theme and eventually triggers a boss from `BOSSES` (six bosses, each with a multi-pattern attack set).
- Enemy types: `grunt`, `interceptor` (weaves), and `tank` (4 HP, appears from stage 2).

## Persistence

State is stored in `localStorage` under these keys. Wrap any new storage access in `try/catch` if it could run in a restricted context.

| Key | Meaning |
| --- | --- |
| `skyfighter.bestScore` | High score |
| `skyfighter.muted` | `'1'` when muted |
| `skyfighter.difficulty` | Selected difficulty name |
| `skyfighter.reducedMotion` | `'1'` / `'0'`; if unset, falls back to `prefers-reduced-motion` |

Existing reads in the code are not wrapped in `try/catch`. Preserve these key names so saved scores and settings keep working.

## Conventions

- Keep the game a single self-contained file unless the user asks for a restructure. Do not add a build step or dependencies without a clear reason.
- Match the existing style: 2-space indentation, single quotes, `const`/`let`, arrow callbacks, and `// ---------- Section ----------` comment headers.
- Tuning values live in the constant tables at the top of the script (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`). Prefer editing those over hard-coding numbers in logic.
- Accessibility hooks should be kept working: the `srLive` live region (`role="status"`, written via `announce()`) and reduced-motion handling (`reducedMotion`). Controls currently carry no other ARIA attributes, so add them when touching a control.
- Mobile support uses both touch controls and keyboard/mouse. Test changes to input code on both paths.

## Git

- Development branch: `claude/gifted-tesla-kn1x7h`. Commit and push there (`git push -u origin <branch>`).
- Do not open a pull request unless the user explicitly asks for one.
