# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free browser game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The entire game lives in one file, `index.html` (inline CSS, inline JavaScript, drawn on a `<canvas>`). `README.md` is a placeholder.

There is no build step, package manager, test suite, or linter. Do not add one unless asked.

## Running and testing

- Run it by opening `index.html` in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`) and visit it.
- Verify changes by playing in the browser. Check at least: keyboard controls, touch controls on a narrow viewport, pause (`P`/`Esc`), bomb (`X`/`Shift`), and game over / restart.

## Architecture (inside `index.html`)

- **Layout:** `#container` holds `#gameCanvas` (logical size `BASE_W` x `BASE_H` = 480 x 720, scaled by `resize()`), a `#hud` overlay (lives as hearts, bombs, weapon, score multiplier, stage), `#vignette` for damage flashes, and on-screen touch controls (joystick zone plus fire button).
- **Config constants** near the top of the script:
  - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rate, enemy speed, enemy fire chance, starting lives and bombs, boss HP multiplier.
  - `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`.
  - `BOSS_PATTERNS`: bullet-pattern functions (`fireRadial`, `fireSpiralBurst`, `fireCross`, etc.) used by `updateBoss`.
- **Main loop:** `loop(now)` calls `update(dt)` then `draw()`. `update` handles input, firing, spawning, collisions, and power-ups. `draw` renders everything, including clouds and planes (`drawPlane`, `drawBossShip`).
- **State reset:** `resetGame()` reinitializes all game state. Add any new state there.
- **Audio:** Web Audio API, created lazily by `ensureAudio()` (browsers require a user gesture first). Helpers: `beep`, `noiseBurst`, `panFor`. Mute is toggled through the `#muteBtn` button in `#topBar`.
- **Accessibility:** `announce()` feeds the `#srLive` live region for screen readers. Reduced motion is toggled with `#motionBtn` in `#topBar` (`updateMotionBtn`) and persisted.

## Controls

- Move: arrow keys or `WASD`. Touch: joystick on the left side.
- Fire: hold `Space`, or hold the on-screen fire button.
- Bomb: `X`, `Shift`, or the on-screen button.
- Pause: `P` or `Esc`.

## Persistence

Per-browser settings use `localStorage` with these keys (defined as `STORAGE_*` constants):

| Constant | Key | Purpose |
| --- | --- | --- |
| `STORAGE_BEST` | `skyfighter.bestScore` | Best score |
| `STORAGE_MUTE` | `skyfighter.muted` | Mute flag (`'1'` = muted) |
| `STORAGE_DIFF` | `skyfighter.difficulty` | Difficulty name |
| `STORAGE_REDUCED` | `skyfighter.reducedMotion` | Reduced-motion preference |

Wrap any new storage access in `try/catch`. Storage can be unavailable in private windows or with blocked site data, and the game should still run.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split files.
- No external network dependencies. Do not add CDN scripts or fonts; the game must work offline.
- Keep the layout working on phones: viewport meta with `viewport-fit=cover` is already set, and the page does not scroll (`overflow: hidden`, `touch-action: none`). Do not break that.
- Keep the code style of the file: 2-space indentation, `const`/`let`, single quotes, small named functions.
- Use the existing `DIFFICULTIES` and `BOSSES` tables for tuning rather than hard-coding new magic numbers.

## Git

- Development branch: `claude/gifted-tesla-cwz5i7`. Push there with `git push -u origin claude/gifted-tesla-cwz5i7`.
- Do not open a pull request unless explicitly asked.
