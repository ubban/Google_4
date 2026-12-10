# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static project whose only app is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single self-contained HTML5 canvas page.

Files:

- `index.html` — the entire game: markup, inline CSS, and one inline `<script>` IIFE (roughly lines 1–420 are HTML/CSS, lines 422 onward are JavaScript).
- `README.md` — placeholder; contains only the title.
- `CLAUDE.md` — this file.

There is no build step, no package manager (no `package.json`), no bundler, no framework, and no test suite or linter configured. External assets are none; sounds are synthesized with the Web Audio API and graphics are drawn with canvas primitives.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests. Verify changes by playing the game in a browser, including the affected path (menus, pause, weapons, bombs, boss fights, game over), and check the browser console for errors.
- On the web, a headless Chromium with Playwright is available; use it for screenshots or smoke tests when asked.

## Architecture (inside `index.html`)

All game code lives in one IIFE. Key pieces, roughly in file order:

- **Persistence keys** (`localStorage`, all prefixed `skyfighter.`): `bestScore`, `muted`, `difficulty`, `reducedMotion`. Every read/write is a plain `localStorage` call; keep it that way unless adding a wider storage layer.
- **Config tables**:
  - `DIFFICULTIES` — `easy` / `normal` / `hard`, controlling spawn rate, enemy speed, enemy fire chance, starting `lives`, starting `bombs`, and `bossHpMul`.
  - `KILLS_PER_STAGE` (18) — kills needed to trigger a boss.
  - `THEMES` — six sky palettes cycled per stage (`(stage - 1) % length`).
  - `ENEMY_TYPES` — `grunt`, `interceptor` (weaving), `tank` (4 HP). Each has a `minStage` gate.
  - `BOSSES` — six boss designs cycled per stage; HP is `(70 + stage * 35) * design.hpMul * difficulty.bossHpMul`.
  - `BOSS_PATTERNS` — bullet-pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring) used by `updateBoss`.
- **Audio**: `ensureAudio()` lazily creates the `AudioContext` on the first user gesture. `beep()`, `noiseBurst()` and the `sfx` table generate all sounds. Do not add audio files.
- **Input**: keyboard (`keys[e.code]`), mouse (steer by moving over the canvas, click to fire), and touch (left-side joystick `moveZone`, `fireBtn`, `bombBtn`). Keyboard `Space` fires, `X`/`Shift` bomb, `P`/`Esc` pause.
- **Game state**: top-level `let`s around line 864 (`player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`, `boss`, `score`, `lives`, `stage`, `kills`, …). `resetGame()` reinitializes them.
- **Loop**: `update(dt)` advances simulation; `draw()` renders; `loop(now)` runs both once per frame. `update` is skipped while paused or not running.
- **Adaptive quality**: `trackPerf` samples frame times and steps a `quality` level up/down to shed work on slow devices.
- **Accessibility**: a polite live region (`#srLive`, fed by `announce()`) announces stage changes, boss defeat, and game over. Reduced-motion mode disables screen shake, hit flash, and the low-health pulse.
- **Layout**: the canvas uses a fixed logical size `BASE_W = 480`, `BASE_H = 720` and is scaled by `resize()` to fit the viewport.

## Conventions

- Keep the game as a single HTML file unless the user asks to split it. Do not introduce a build tool, framework, or npm dependency for this game.
- Prefer plain ES2017+ JavaScript that runs in current evergreen browsers, matching the existing style (2-space indent, `const`/`let`, arrow functions, single quotes in JS).
- Tune gameplay by editing the config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding numbers in logic.
- Any new user-visible string that announces a state change should also go through `announce()` for screen readers.
- Respect the existing `reducedMotion` and `quality` settings when adding visual effects or shake.
- Keep the mobile layout working: the HUD wraps, touch controls are shown on touch devices, and `touch-action: none` is set on the page.

## Git workflow

- Develop on the branch designated for the session (currently `claude/gifted-tesla-5ijh2s`). Do not push to other branches without explicit permission.
- Do not create a pull request unless the user explicitly asks for one.
- Commit only when asked, or as part of a task the user has requested to be committed and pushed.
