# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in a single HTML5 canvas page.

Files:

- `index.html` — the entire game: markup, CSS (inline `<style>`), and JavaScript (inline `<script>`, wrapped in one IIFE with `'use strict'`).
- `README.md` — minimal project title only.

There is no build step, package manager, bundler, test suite, or linter configured.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

Nothing needs to be installed.

## Architecture of `index.html`

The script is organized as plain functions inside one closure. Key sections, in file order:

- **DOM references** — `getElementById` lookups at the top of the script. If you add or rename an element in the markup, update these.
- **Config tables** — `DIFFICULTIES` (spawn rates, enemy speed and fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky/cloud/sun palettes), `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`. Prefer tuning values here rather than hard-coding numbers in logic.
- **Persistence** — `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Access must tolerate storage being unavailable.
- **Audio** — Web Audio synth helpers (`beep`, `noiseBurst`, `ensureAudio`). No audio files are shipped; sounds are generated at runtime.
- **Layout** — fixed logical resolution `BASE_W × BASE_H` (480 × 720), scaled to the viewport in `resize()`.
- **Input** — keyboard (`keys` map keyed by `e.code`), mouse/touch on the canvas, and an on-screen joystick plus fire/bomb buttons for touch devices.
- **Game state and loop** — `resetGame()`, `update(dt)`, `draw()`, and `loop(now)` driven by `requestAnimationFrame`. Update and draw are separate; keep them that way.
- **Weapons, power-ups, bombs** — `fireWeapon()`, `applyPowerUp()`, `useBomb()`.
- **Bosses** — `spawnBoss()`, `updateBoss(dt)`, bullet pattern helpers (`fireRadial`, `fireAimedSpread`, `fireSpiralBurst`, etc.), `killBoss()`.
- **Flow** — `loseLife()`, `endGame()`, `togglePause()`.

### Controls (for reference when testing)

| Action | Keyboard | Touch |
| --- | --- | --- |
| Move | Arrow keys / WASD (via `keys`); mouse steers | Drag left zone (joystick) |
| Fire | Space (hold); mouse click on canvas | Fire button |
| Bomb | `X` or Shift | Bomb button |
| Pause | `P` or `Esc` | Pause button |

## Conventions

- **Keep it a single file** unless the user asks for a split. Do not introduce a build system, frameworks, or npm dependencies without an explicit request.
- **Vanilla JS, ES2015+ syntax** consistent with the existing code: `const`/`let`, arrow functions for callbacks, `'use strict'` inside the IIFE.
- **Match the existing style**: two-space indentation, single quotes for JS strings, semicolons, and short section comments.
- **Respect the reduced-motion and mute preferences** when adding effects or sounds. Screen shake and flashes already check the reduced-motion setting; new visual effects should too.
- **Keep touch and keyboard parity.** Any new player action needs a keyboard binding and an on-screen control for touch devices.
- **Accessibility**: the page has a live region (`srLive`) used by `announce()`. Use it for significant state changes (stage clears, boss arrival, game over) rather than adding new unannounced UI.
- **Dynamic time step**: `update(dt)` takes a delta; new movement or timers should use `dt` rather than frame counts.

## Working on this repo

- **Verify changes in a browser.** There are no automated tests, so for gameplay or layout changes, load the page and play through the affected path (menu → play → relevant stage/boss → game over). Check both a desktop viewport and a phone-sized viewport, since the layout scales and touch controls appear on small screens.
- **Check the browser console** for errors after edits. A syntax error in the single script block disables the whole game.
- **Keep changes focused.** Avoid reformatting unrelated parts of `index.html`; the file is large and a diff-noisy change is hard to review.
- **Git**: the default working branch for this environment is `claude/gifted-tesla-18bphe`. Commit with clear messages describing the gameplay or code change. Do not open pull requests unless asked.

## Known gaps

- No automated tests, linter, or CI.
- `README.md` contains only the title; it could be expanded with the description and controls above if the user wants.
