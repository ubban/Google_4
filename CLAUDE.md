# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a single-file, browser-based Raiden-style vertical shoot-'em-up. There is no build step, no package manager, and no external assets: everything (HTML, CSS, JavaScript, sound) lives in `index.html`.

Files:

- `index.html` — the entire game (~58 KB): markup, inline `<style>`, and one inline `<script>` wrapped in an IIFE.
- `README.md` — a short placeholder; it contains only a title and a timestamp.
- `CLAUDE.md` — this file.

## Running the game

No install or build is needed. Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/
```

There is no test suite, linter, or CI configured. Verify changes by playing the game in a browser.

## Architecture of `index.html`

The inline script is a single IIFE. Its major sections appear in this order:

1. **DOM references and constants** — cached element handles, `STORAGE_*` localStorage keys (prefixed `skyfighter.`), and tuning tables:
   - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn timing, enemy speed, shot chance, starting lives and bombs, boss HP multiplier.
   - `KILLS_PER_STAGE` (18) controls stage progression.
   - `THEMES` — six sky palettes, cycled by stage.
   - `ENEMY_TYPES` — `grunt`, `interceptor` (weaves), `tank` (4 HP; appears from stage 2).
   - `BOSSES` — six boss designs (VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN), selected by `(stage - 1) % BOSSES.length`.
2. **Adaptive performance** — `trackPerf()` samples frame times and sets `quality` (0 full, 1 medium, 2 low). `spawnExplosion` scales particle counts by this value.
3. **Audio** — a WebAudio synth (`beep`, `noiseBurst`, and the `sfx` table). No audio files. The `AudioContext` is created lazily by `ensureAudio()` on the first user gesture.
4. **Input** — keyboard, touch joystick (`moveZone`), on-screen fire and bomb buttons, and mouse steering. Keyboard and joystick input take priority over mouse steering.
5. **Game state** — `resetGame()` initialises the player, arrays (`bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`), and `boss`.
6. **Simulation** — `update(dt)` moves entities, spawns enemies and power-ups, and resolves collisions. Boss attacks are defined in `BOSS_PATTERNS` (one array of pattern functions per boss) and run by `updateBoss()`. Lifecycle helpers: `loseLife()`, `killBoss()`, `endGame()`, `togglePause()`.
7. **Rendering** — `draw()` renders the sky, clouds, sprites (`drawPlane`, `drawBossShip`), HUD effects, and screen shake. It runs only while the game is running and not paused.
8. **Main loop** — `loop(now)` computes `dt` (capped at 0.05 s), calls `trackPerf`, then `update` and `draw`, and reschedules itself with `requestAnimationFrame`.

### Key conventions

- **Coordinates:** the game draws on a fixed logical canvas of `BASE_W = 480` × `BASE_H = 720`. `resize()` scales the canvas to fit the window (capped at 1.6×). Mouse and touch input are converted through `canvasPointFromEvent`. Do not change the logical size without checking the HUD and touch-control layout.
- **Time:** all movement and timers are scaled by `dt` (seconds). Do not use frame counts for real-time behaviour, except where `frame` is intentionally used for patterns or difficulty ramping (`difficultyRamp = floor(frame / 300) * 4`).
- **Player power-ups:** `applyPowerUp()` handles `life`, `bomb`, and `weapon`. Weapon level goes 1→3, then toggles between `vulcan` and `laser`.
- **Boss telegraphing:** `b.telegraph > 0` marks the warning state drawn in `drawBossShip`.
- **Accessibility:** `announce()` writes to the `#srLive` live region. `reducedMotion` (defaults to the OS `prefers-reduced-motion` value, and can be toggled with the `#motionBtn` in the top bar) suppresses shake, flash, and pulse effects. The top bar also has `#muteBtn` (persisted) and `#pauseBtn`.

## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Move | Arrow keys or WASD | Left-side joystick |
| Fire (hold) | Space | Fire button |
| Bomb | X or Shift | Bomb button |
| Pause | P or Escape | Pause button |
| Steer | Mouse hover over canvas | — |

## Persistence

The game uses `localStorage` only, and every access is a plain call. Keys:

- `skyfighter.bestScore` — high score (written at game over when beaten)
- `skyfighter.muted` — `'1'` or `'0'`
- `skyfighter.difficulty` — `easy`, `normal`, or `hard`
- `skyfighter.reducedMotion` — `'1'` or `'0'`; absent means "follow the OS setting"

Changing a key's name or format will reset players' saved settings, so treat these as a public contract.

## Editing guidelines

- Keep the game in one file unless the user asks for a restructure. Do not add a bundler, framework, or npm dependencies for small changes.
- Keep the code style consistent with the surrounding code: 2-space indentation, `const`/`let`, single quotes, and short helper functions.
- When tuning balance, change the tables at the top of the script (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`) instead of hard-coding numbers in logic.
- Preserve the touch and keyboard paths together. A feature that works only with a keyboard breaks mobile play.
- Do not introduce external network requests, CDN scripts, or remote fonts. The game currently runs fully offline, and the only URL-like content is an inline SVG favicon `data:` URI.
- Before committing, play-test at least one full loop: start, fire, take a hit, collect a power-up, reach a boss, and game over. Also check the layout at a phone-sized viewport.

## Git workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-vmzeyd`). Do not push to `main` without explicit permission.
- Write clear, present-tense commit messages that describe the gameplay or code change.
