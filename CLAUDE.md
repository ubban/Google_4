# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web game, **Sky Fighter**: a Raiden-style vertical
shoot-'em-up that runs in the browser. The whole game lives in one file,
`index.html` (~1,670 lines: inline `<style>`, markup, and a single inline
`<script>`). There is no framework, bundler, package manager, or server.

Files:

- `index.html` — the entire game (markup, CSS, JavaScript).
- `README.md` — minimal placeholder.
- `CLAUDE.md` — this file.

## Running the game

No build step is needed. Open `index.html` directly in a browser, or serve the
directory with any static file server (for example `python3 -m http.server`)
and visit it at `http://localhost:8000`.

## Build, test, and lint

There are currently **no build, test, lint, or type-check commands** in this
repository. Do not invent them. If you add tooling, document the exact commands
here and keep them in sync.

Verifying a change means loading `index.html` in a browser and playing through
the affected behavior. For UI or gameplay changes, check both desktop (keyboard
and mouse) and mobile (touch) layouts.

## Code structure inside `index.html`

The inline script is organized roughly in this order:

1. **Storage keys** — `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`,
   `STORAGE_REDUCED`, all under the `skyfighter.*` prefix in `localStorage`.
2. **Tuning tables** — `DIFFICULTIES` (spawn rates, enemy speed, shoot chance,
   lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky
   palettes), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES`
   (six bosses, cycled by stage).
3. **Audio** — a lazily created `AudioContext` (`ensureAudio`) and procedural
   sound effects built from `beep` and `noiseBurst`. Nothing is loaded from disk.
4. **Input** — keyboard (`keydown`/`keyup` on `e.code`), mouse on the canvas,
   and a touch joystick plus FIRE and BOMB buttons.
5. **Game state and loop** — `resetGame`, `update(dt)`, `draw()`, and `loop(now)`.
   Time is delta-based in seconds.
6. **Combat** — `fireWeapon` (vulcan and laser, with level-based spread and lanes),
   `useBomb`, `spawnEnemy`, `spawnBoss`, `BOSS_PATTERNS` and `updateBoss`, and
   power-ups applied through `applyPowerUp`.
7. **Rendering** — procedural drawing for planes, boss ships, clouds, and
   effects. Everything is drawn on a `<canvas id="gameCanvas">` with no image assets.

Key game rules to preserve unless a change intentionally alters them:

- Scoring uses a combo chain and a multiplier (`addScore`, `breakChain`).
- Weapons: **vulcan** (spread) and **laser** (piercing). `KeyP`/`Escape` pause.
- Bombs are a limited stock (`bombCount` / `maxBombs`, set by difficulty). Bomb key: `X` or Shift.
- Bosses are chosen by stage: `BOSSES[(stage - 1) % BOSSES.length]`.
- Adaptive quality (`trackPerf`, `quality`) lowers effects when frame time is high.
- `prefers-reduced-motion` and the in-game reduced-motion toggle disable screen
  shake and similar effects. Keep those paths working.
- Best score is persisted to `localStorage` when a game ends.

## Conventions

- **Keep it a single file** unless the user asks for a split. Don't introduce a
  framework, bundler, or external dependencies without a clear reason and approval.
- Match the existing style: 2-space indentation, single quotes in JavaScript,
  `const`/`let`, and descriptive camelCase names. Keep tuning values in the
  constant tables above rather than hard-coding them in logic.
- Keep CSS inline in the `<style>` block, as the current file does. Preserve the
  `#hud`, `#stageBanner`, `#bossBarWrap`, and overlay element IDs, since the script
  looks them up with `getElementById`.
- Keep the touch layout working: `touch-action: none`, a `viewport-fit=cover`
  viewport meta, and safe-area insets in the HUD.
- Don't add external network requests or third-party assets. The game is
  self-contained, and all sound and graphics are generated in code.
- Store user preferences only under the existing `skyfighter.*` keys, and wrap
  `localStorage` access so the game still runs if storage is unavailable.

## Git workflow

- Default working branch for this repository's cloud sessions:
  `claude/gifted-tesla-55gnjx`. Push there with `git push -u origin <branch>`.
- Commit messages: short imperative summary line, then an optional body explaining
  why. Match the style of existing commits (for example, "Add Sky Fighter:
  Raiden-style vertical shoot-em-up game").
- Don't open pull requests unless explicitly asked.
