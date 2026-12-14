# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` holds **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser.

- `index.html` — the whole game: markup, CSS, and one inline `<script>` IIFE. There is no build step, bundler, or package manager.
- `README.md` — minimal project stub.

There are no tests, linters, or CI configuration in the repo today.

## Working on the game

- **Edit `index.html` directly.** Keep the single-file structure unless the user asks for a split. Do not introduce a framework, bundler, or npm dependencies without asking.
- **Open it in a browser to verify.** Changes to rendering, input, or audio can only be checked by running the page. Use the `run` skill or a headless Chromium to load it. Note in your summary when a change has been verified only by reading the code.
- **Keep the script in its IIFE.** Everything lives inside `(function () { 'use strict'; ... })()`. Do not leak globals.

## Code map (`index.html`)

| Area | Where to look |
| --- | --- |
| Storage keys | `STORAGE_*` constants near the top of the script (`skyfighter.bestScore`, `.muted`, `.difficulty`, `.reducedMotion`) |
| Difficulty tuning | `DIFFICULTIES`; `KILLS_PER_STAGE` and `THEMES` follow it |
| Enemies and bosses | `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`, `spawnEnemy`, `spawnBoss`, `updateBoss` |
| Weapons and power-ups | `fireWeapon`, `applyPowerUp`, `maybeSpawnPowerUp` |
| Bombs, lives, game flow | `useBomb`, `loseLife`, `killBoss`, `endGame`, `resetGame`, `togglePause` |
| Main loop | `update(dt)`, `draw()`, `loop(now)` |
| Audio | `ensureAudio`, `beep`, `noiseBurst`, and the `sfx` object (Web Audio, synthesized) |
| Input | Keyboard (`keys`), mouse on the canvas, and touch joystick + fire/bomb buttons |
| Layout and scaling | `BASE_W` × `BASE_H` (480 × 720) and `resize()` |

Game state is module-level `let` variables inside the IIFE. Game logic runs in `update(dt)` and rendering in `draw()`. Keep those two separate.

## Conventions

- **Persistence:** only through `localStorage` under the `skyfighter.*` keys. Add a new key as a `STORAGE_*` constant rather than an inline string. The existing reads and writes are not guarded, but storage can throw (private windows, blocked site data), so wrap new reads and writes in `try/catch`.
- **Accessibility:** respect the reduced-motion setting when adding screen shake, flashes, or particle effects. Keep the `srLive` live region updated for important announcements (`announce()`).
- **Mobile:** the page is `touch-action: none` and fills the viewport. Test touch controls whenever you change the HUD or control layout.
- **Style:** match the surrounding code: 2-space indent, single quotes in JS, `const` by default, arrow functions for callbacks.
- **Comments:** add them only where the logic is not obvious. Do not restate the code.

## Git and delivery

- Develop on the branch the session names (currently `claude/gifted-tesla-9karvx`). Do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.
- Commit messages: a short imperative subject, then a body that explains the why when it is not obvious.

## Out of scope unless asked

- Adding a backend, accounts, or online leaderboards.
- Replacing the synthesized audio with audio files.
- Reformatting or restructuring `index.html` wholesale.
