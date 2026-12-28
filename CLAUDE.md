# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

**Sky Fighter** — a Raiden-style vertical shoot-'em-up that runs in the browser. The whole game is a single self-contained file, `index.html` (inline CSS, inline JavaScript, canvas rendering, Web Audio sound effects). `README.md` is a stub.

There is no build step, no package manager, no bundler, no framework, and no test suite. Do not add one unless asked.

## Running it

- Open `index.html` directly in a browser, or serve the folder with any static server (for example `python3 -m http.server`).
- For UI checks, load the page with Playwright (Chromium) and take screenshots at `deviceScaleFactor: 2`.

## Code layout (`index.html`)

- **Lines ~1–362:** CSS. Includes the HUD, touch controls, and responsive canvas sizing.
- **Lines ~363–421:** DOM markup (canvas, HUD elements, menus, touch joystick and buttons).
- **Lines ~422 onward:** one IIFE containing all game logic:
  - Constants: `STORAGE_*` keys, `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (sky palettes per stage), `ENEMY_TYPES`, `BOSSES`.
  - Audio: `ensureAudio`, `beep`, `noiseBurst`, and the `sfx` table.
  - Input: keyboard (`keys`), touch joystick, fire and bomb buttons, mouse aiming on the canvas.
  - Game state and flow: `resetGame`, `update(dt)`, `draw()`, `loop(now)`, `endGame`, `togglePause`.
  - Weapons and power-ups: `fireWeapon`, `applyPowerUp`, `useBomb`.
  - Bosses: `BOSS_PATTERNS` (bullet patterns), `updateBoss`, `killBoss`, `drawBossShip`.
  - Adaptive quality: `trackPerf` lowers effects quality when frame time is high.

## Game facts to keep consistent

- **Difficulties** (`DIFFICULTIES`): `easy`, `normal` (default), `hard`. They set spawn rate, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier.
- **Stages:** each stage ends after `KILLS_PER_STAGE` (18) kills, then a boss fights. Six bosses in `BOSSES`, each with its own theme colours.
- **Enemies:** `grunt`, `interceptor` (weaving), and `tank` (4 HP, appears from stage 2).
- **Weapons:** `vulcan` and `laser`, each with levels 1–3. A weapon power-up raises the level; past level 3 it switches weapon and resets to level 1.
- **Power-ups:** `life`, `bomb`, `weapon`.
- **Persistence:** `localStorage` keys `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Keep these names stable, since saved player data depends on them.
- **Controls:** arrows/WASD move, Space fires, `X` / Shift drops a bomb, `P` / Esc pauses. Touch and mouse are also supported.

## Conventions

- Keep the single-file structure. Put new CSS in the `<style>` block and new logic inside the existing IIFE.
- Use `const` for constants and keep the existing naming style (camelCase for functions, UPPER_SNAKE for constants).
- Respect the `reducedMotion` setting when adding screen effects. Screen shake and flashes should be gated on it.
- Any new sound should go through the existing `beep` / `noiseBurst` helpers and honour the `muted` flag.
- Keep touch targets usable on phones; the layout uses `env(safe-area-inset-*)`.

## Git workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-rem7dw`). Push only to that branch unless told otherwise.
- Do not open pull requests unless explicitly asked.
- Keep commits focused. Commit messages are short imperative summaries.
