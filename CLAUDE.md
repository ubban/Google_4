# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-em-up built as a
single self-contained HTML5 canvas page.

- `index.html` — the entire game: inline CSS (`<style>`), markup, and one inline
  `<script>` IIFE. No build step, no dependencies, no bundler.
- `README.md` — minimal project readme.

There is no package.json, test suite, linter, or CI configuration in the repo.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static
server (e.g. `python3 -m http.server`) and visit it. No install step is needed.

## Code layout (inside `index.html`)

The script is organized into commented sections. Keep new code in the matching section:

| Section | What it holds |
| --- | --- |
| DOM lookups | `const x = document.getElementById(...)` at the top of the IIFE |
| Storage keys | `STORAGE_*` constants for `localStorage` persistence |
| Adaptive performance | `trackPerf` / `quality` (0 full, 1 medium, 2 low) |
| Config tables | `DIFFICULTIES`, `THEMES`, `ENEMY_TYPES`, `BOSSES`, `KILLS_PER_STAGE` |
| Audio | `ensureAudio`, `beep`, `noiseBurst` (Web Audio, synthesized — no audio files) |
| HUD / FX | `renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`, `screenShake` |
| Canvas sizing | `BASE_W = 480`, `BASE_H = 720`, `resize()` |
| Touch controls | joystick + fire/bomb buttons, shown on touch devices |
| Game state | `resetGame()`, `update(dt)`, `draw()`, `loop(now)` |
| Bosses | `spawnBoss`, `BOSS_PATTERNS` (bullet-pattern functions), `updateBoss`, `killBoss` |

Key structure:

- `update(dt)` advances simulation; `draw()` renders. `loop` calls both each frame
  while `running && !paused`. `dt` is clamped to 50 ms.
- Game state lives in module-level `let` variables inside the IIFE, not in a class
  or store. Reset via `resetGame()`.
- Lives and bombs per run come from `DIFFICULTIES[difficulty]`.
- Stages advance after `KILLS_PER_STAGE` kills; each stage cycles `THEMES` and
  ends in a boss from `BOSSES`.

## Persisted settings

Stored in `localStorage` under these keys (defined near the top of the script):

- `skyfighter.bestScore`
- `skyfighter.muted`
- `skyfighter.difficulty` (`easy` | `normal` | `hard`)
- `skyfighter.reducedMotion`

Any new persisted setting should use the `skyfighter.*` prefix and be read/written
through the same pattern as the existing keys. Writes to `localStorage` are not
wrapped in try/catch today; if you add new ones, consider guarding them for
private-browsing environments.

## Controls

- Move: Arrow keys or WASD; touch joystick on touch devices
- Fire: Space (held); touch fire button
- Bomb: X or Shift; touch bomb button
- Pause: P or Escape

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split files.
  Adding a build step or external dependency is a significant change — ask first.
- Match the existing style: 2-space indentation, single quotes in JS, `const` by
  default, section comments of the form `// ---------- Name ----------`.
- Keep the game loop allocation-light; it runs every frame. Prefer reusing
  arrays/objects and avoid creating closures inside `update`/`draw`.
- Respect the `reducedMotion` setting when adding screen shake, flashes, or other
  motion effects.
- Preserve accessibility hooks: announcements go through `announce()` into the
  `srLive` live region.

## Verifying changes

There are no automated tests. To verify a change:

1. Open `index.html` in a browser (or serve it statically).
2. Play through start → gameplay → a boss → game over, and check the HUD, score,
   and best-score persistence after a reload.
3. Toggle mute, difficulty, reduced motion, and pause.
4. For layout or input changes, check both desktop (keyboard) and a touch-sized
   viewport.

Keep the browser console free of errors during these checks.

## Git workflow

- Develop on the branch designated for the session (currently
  `claude/gifted-tesla-pgdipq`). Do not push to other branches without permission.
- Do not open a pull request unless explicitly asked.
