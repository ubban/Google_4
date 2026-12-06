# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its main content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up rendered on an HTML5 canvas. The whole game lives in one self-contained file, `index.html` (inline CSS and JavaScript, no external dependencies).

Files:

- `index.html` — the entire game: markup, styles, and the game script (one IIFE in a `<script>` block).
- `README.md` — minimal project readme.
- `CLAUDE.md` — this file.

## Running and verifying

- There is no build step, package manager, bundler, or test suite. Open `index.html` directly in a browser, or serve the directory with any static server.
- There are no automated tests. Verify changes by playing the game in a browser: check the title screen, difficulty selection, firing, bombs, stage transitions, the boss fight, game over, and pause/resume.
- Check changes on both desktop (keyboard and mouse) and a narrow mobile viewport (touch controls). The layout must not scroll horizontally.

## Code structure (`index.html`)

- **Styles**: inline `<style>` in `<head>`. The page is a fixed, non-scrolling full-screen container; the canvas is centered and scaled to fit. The HUD and overlay cards are absolutely positioned on top of the canvas.
- **Markup**: canvas `#gameCanvas`, HUD elements, title/pause/game-over overlays, touch joystick and fire/bomb buttons, and a hidden ARIA live region (`srLive`) used by `announce()` for screen-reader updates.
- **Script**: a single IIFE. Major sections, roughly in order:
  - DOM lookups and `STORAGE_*` key constants.
  - Adaptive performance (`trackPerf`, `quality` 0–2) that lowers visual detail when frame times slip.
  - Tuning tables: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`.
  - Audio: WebAudio `beep()` and `noiseBurst()`, created lazily by `ensureAudio()` after a user gesture.
  - Input: keyboard (`keys` map keyed by `e.code`), mouse on the canvas, and touch joystick/buttons.
  - Game state and loop: `resetGame()`, `update(dt)`, and the draw functions (`drawPlane`, `drawBossShip`, and others).
  - Weapons and power-ups: `fireWeapon()`, `applyPowerUp()`, `useBomb()`, and the kill-chain multiplier (`addScore`, `breakChain`).

Keep these conventions when editing:

- Game tuning values belong in the constant tables near the top of the script (`DIFFICULTIES`, `THEMES`, `ENEMY_TYPES`, `BOSSES`), not inlined in update or draw code.
- Time-dependent logic uses the `dt` passed to `update(dt)`. Do not key movement or timers to frame counts alone.
- All sounds go through the existing audio helpers and respect the mute setting.
- Screen-reader announcements go through `announce()`.
- Respect the reduced-motion setting when adding new screen shake, flashes, or animations.

## Persistence

The game stores these keys in `localStorage`. Preserve their names so existing players keep their data:

| Key | Meaning |
| --- | --- |
| `skyfighter.bestScore` | Best score (number) |
| `skyfighter.muted` | `'1'` when muted |
| `skyfighter.difficulty` | `'easy'`, `'normal'`, or `'hard'` |
| `skyfighter.reducedMotion` | `'1'` or `'0'`; if absent, the OS preference is used |

Every `localStorage` access should tolerate storage being unavailable (private mode or blocked storage).

## Gameplay reference

- Difficulty affects spawn rate, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier.
- Each stage requires `KILLS_PER_STAGE` kills, then a boss fight. Stages cycle through `THEMES` and `BOSSES`.
- Controls: mouse move steers and click fires; arrows/WASD move; Space fires; X or Shift drops a bomb; P or Esc pauses. Touch: drag the left zone to fly, tap FIRE and BOMB.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not add a build system, framework, or external dependency without a clear request.
- Match the existing code style: two-space indentation, single quotes in JavaScript, `const`/`let`, and small named functions.
- Keep UI text and comments in English.
- Make small, focused changes, and check the surrounding code before refactoring.

## Git workflow

- Develop on the branch assigned to the session (currently `claude/gifted-tesla-cepvzj`). Do not push to other branches without explicit permission.
- Do not create a pull request unless the user explicitly asks for one.
- Commit only when asked, or when the current task calls for it. Do not commit secrets or local configuration files.
