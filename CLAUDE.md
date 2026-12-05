# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a single-file, browser-based vertical shoot-'em-up (Raiden-style) built on the HTML5 Canvas 2D API. There is no build step, no package manager, no framework, and no test suite.

Files:

| Path | Purpose |
| --- | --- |
| `index.html` | The entire game: markup (~lines 1–421), CSS (inline `<style>`, ~lines 10–360), and JavaScript (inline `<script>`, ~lines 422–1669). |
| `README.md` | Placeholder. It currently holds only the title and a timestamp, not real documentation. |
| `CLAUDE.md` | This file. |

## Running the game

Open `index.html` directly in a browser. No server or install step is needed. For a quick local server, run `python3 -m http.server` in the repo root and visit `http://localhost:8000/`.

There is no lint, build, or test command. Verify changes by playing the game in a browser. The Playwright/Chromium setup in the cloud environment can drive it for screenshots or smoke tests.

## Code architecture (`index.html`)

All game logic lives in one IIFE (`(function () { 'use strict'; ... })();`). Nothing is exported to `window`. Keep new code inside that scope unless there is a clear reason not to.

Major sections, in file order:

- **DOM refs and constants**: element lookups (`canvas`, `hud`, `overlay`, touch controls) and `STORAGE_*` localStorage keys.
- **Adaptive performance** (`trackPerf`): keeps a 45-frame rolling average and steps a `quality` level (0 full, 1 medium, 2 low) up or down based on frame time.
- **Tuning tables**: `DIFFICULTIES` (spawn rate, enemy speed, shot chance, lives, bombs, boss HP multiplier), `THEMES` (six stage background palettes), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), `BOSSES` (six bosses with colors and `hpMul`), and `KILLS_PER_STAGE = 18`.
- **Audio** (`ensureAudio`, `beep`, `noiseBurst`, `sfx`): WebAudio synthesis only. No audio files are loaded. Audio is created lazily on first user gesture.
- **Layout and input**: `resize()` fits a `BASE_W × BASE_H` (480 × 720) logical playfield to the viewport. Keyboard state is kept in a `keys` map keyed by `KeyboardEvent.code`. Touch uses a joystick (`joystickStart/Move/End`) and fire/bomb buttons.
- **Game state**: `resetGame()` initializes the player, bullets, enemies, and boss. `update(dt)` runs one simulation step. `draw()` renders one frame.
- **Weapons and combat**: `fireWeapon()`, `useBomb()`, `applyPowerUp()`, `spawnEnemy()`, `spawnBoss()`, `maybeSpawnPowerUp()`, `addScore()` with a combo multiplier (`breakChain()` resets it).
- **Boss patterns**: `BOSS_PATTERNS` is an array of bullet-pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring). `updateBoss()` and `killBoss()` drive them.
- **Life and flow**: `loseLife()`, `endGame()`, `togglePause()`.
- **Main loop**: `loop(now)` clamps `dt` to 0.05 s, then calls `update`, `draw`, and `requestAnimationFrame(loop)`. It runs only while `running && !paused`.

### Controls

- Move: arrow keys or WASD. Touch: left-side joystick.
- Fire: hold Space. Touch: fire button (held).
- Bomb: `X` or Shift. Touch: bomb button.
- Pause: `P` or `Escape`.

### Persistence

The game stores these keys in `localStorage`. Use the same key names if you add to them:

- `skyfighter.bestScore`
- `skyfighter.muted`
- `skyfighter.difficulty`
- `skyfighter.reducedMotion`

Reads and writes are not wrapped in try/catch. Storage can throw in private windows or when site data is blocked, so wrap new storage access, and consider wrapping the existing access.

### Accessibility

- `prefers-reduced-motion` seeds the reduced-motion setting. The user can override it, and it is saved under `skyfighter.reducedMotion`.
- `announce(text)` writes to the `#srLive` `aria-live` region for screen readers. Use it for important state changes.
- The mute, motion, and pause controls are icon-only DOM buttons (`#muteBtn`, `#motionBtn`, `#pauseBtn`) with no `aria-label`. Add one when you touch them, and keep them keyboard-reachable.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. The single-file layout is intentional for this project.
- Use ES2015+ syntax already in use (`const`/`let`, arrow functions, template literals). Do not add a transpiler or bundler.
- Use `const` for tuning tables and add new enemy, boss, or difficulty entries as data in those tables, not as new branches in code.
- Keep the game logic frame-rate independent. Scale movement and timers by `dt`, as `update(dt)` does.
- Respect `reducedMotion` and `quality` when adding visual effects. Heavy particles and screen shake should degrade gracefully.
- Do not add external CDN scripts, fonts, or assets unless the user asks. The game currently has no external dependencies.
- Keep the 480 × 720 logical resolution. Position UI in logical coordinates, and let `resize()` handle scaling.

## Making changes

1. Read the relevant section of `index.html` before editing. The file is large, so search with `grep -n` for function names.
2. Make the smallest change that does the job. Do not reformat unrelated code.
3. Test in a browser. Check at least: start → play → take damage → bomb → pause/resume → game over → restart. On touch-sized viewports, check the controls too.
4. Check that the best score, mute, difficulty, and reduced-motion settings still persist across a reload.
5. Use `git diff` to review before committing. Commit only when asked, and follow the branch rules set for the session.

## Known gaps and notes

- `README.md` has no real documentation. Fill it in if the user wants one.
- There are no automated tests and no linting. Any test harness would be new, so ask before adding dependencies.
- `localStorage` access is not guarded by try/catch. See Persistence above.
