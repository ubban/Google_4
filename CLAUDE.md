# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a single-page HTML5 canvas game, **Sky Fighter** — a Raiden-style vertical shoot-em-up.

- Everything lives in one file: `index.html` (inline `<style>` and one inline `<script>` IIFE, ~1,700 lines). There is no build step, no package manager, no test suite, and no external dependencies.
- `README.md` is a placeholder and carries no project documentation.
- Git: default working branch for this session is `claude/gifted-tesla-kv5rqs`.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by loading the page and playing: check the title overlay, a full run through at least one stage, a boss fight, pause/resume, game over, and the high-score persistence.
- For headless checks, use the pre-installed Playwright/Chromium (no `playwright install`).

## Code layout (`index.html`)

Inside the main IIFE, the script is organized roughly in this order:

1. **DOM refs and constants** — element lookups (`overlay`, `scoreEl`, `heartsEl`, `bossBarFill`, …) and `STORAGE_*` keys (all prefixed `skyfighter.`).
2. **Tuning tables** —
   - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rate, enemy speed, shoot chance, starting lives and bombs, boss HP multiplier.
   - `KILLS_PER_STAGE` (currently 18) controls stage progression.
   - `THEMES` — six sky palettes cycled per stage.
   - `ENEMY_TYPES` — `grunt`, `interceptor` (weaving), `tank` (4 HP, stage 2+).
   - `BOSSES` — six bosses, cycled by stage, each with an `hpMul`.
3. **Persistence and audio** — best score, mute, difficulty, and reduced-motion preference are stored in `localStorage`. Audio is synthesized with Web Audio (`beep`, `noiseBurst`); nothing is loaded from disk.
4. **HUD and effects** — `renderHearts`, `renderBombs`, combo pops, stage banner, screen shake, hit/bomb flashes.
5. **Input** — keyboard (arrows/WASD move, Space fire, X/Shift bomb, P/Esc pause), mouse steering and click-to-fire, and touch joystick plus FIRE/BOMB buttons. Input is handled on `window` `keydown`/`keyup` and the canvas/touch elements.
6. **Game state** — `resetGame`, `update(dt)` (per-frame simulation), `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `applyPowerUp`, `fireWeapon` (Vulcan/Laser, 3 power levels), `useBomb`, `addScore` / `breakChain` (kill-chain multiplier), `loseLife`, `endGame`, `togglePause`.
7. **Boss AI** — `BOSS_PATTERNS` are bullet-pattern functions (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`); `updateBoss` and `killBoss` drive them.
8. **Rendering** — `draw()` renders parallax clouds, sun glow, planes (`drawPlane`), boss ships (`drawBossShip`), bullets, power-ups, and particles on a canvas scaled from a `480×720` base (`BASE_W`, `BASE_H`) by `resize()`.
9. **Main loop** — `loop(now)` clamps `dt` to 50 ms, runs `trackPerf` (adaptive quality 0–2), then `update` and `draw` while running and unpaused.

## Conventions

- Keep the game as a single self-contained HTML file unless the user asks for a split. Don't add a build system, bundler, or npm dependencies without explicit approval.
- Keep everything inside the existing IIFE; don't leak globals.
- Follow the existing style: `const`/`let`, arrow callbacks, 2-space indent, tuning values in the named tables at the top of the script rather than hard-coded in logic.
- Preserve the `skyfighter.*` localStorage key names so existing players keep their saved best score, mute, and difficulty settings.
- Preserve accessibility hooks: the `srLive` live region (`announce()`), the `prefers-reduced-motion` handling, and the controls hint text in `#controlsHint`.
- Time-based motion should use `dt`, not frame counts, except where the code already uses `frame` deliberately.

## Git workflow

- Develop on `claude/gifted-tesla-kv5rqs`. Push with `git push -u origin <branch>`.
- Don't create a pull request unless the user explicitly asks for one.
- Commit only when asked. Don't commit secrets or local settings files.
