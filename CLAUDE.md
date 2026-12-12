# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small, dependency-free front-end project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single self-contained HTML5 canvas page.

- `index.html` — the whole game: markup, CSS (`<style>`, ~lines 10–362), and JavaScript (`<script>`, starting ~line 422). Roughly 1,670 lines.
- `README.md` — minimal title only.
- No build system, package manager, test suite, linter, or CI config exists yet.

## Running it

There is nothing to build or install. Open the file directly:

```bash
xdg-open index.html        # Linux desktop
open index.html            # macOS
python3 -m http.server 8000  # then visit http://localhost:8000
```

Serving over HTTP is preferred over `file://` so that `localStorage` and audio behave like they do for a deployed page.

## Architecture of `index.html`

The script is one IIFE (`'use strict'`) with no globals. Major sections, in order of appearance:

1. **DOM lookups and storage keys** — `STORAGE_*` constants (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`).
2. **Adaptive quality** — `trackPerf` samples frame times and steps a `quality` level (0–2) up or down.
3. **Tuning tables** — `DIFFICULTIES` (easy/normal/hard: spawn rate, enemy speed, shot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled by stage).
4. **Audio** — lazily created `AudioContext` (`ensureAudio`), with `beep` and `noiseBurst` helpers. Respects the mute toggle.
5. **Input** — keyboard (`keys[e.code]`), touch joystick plus fire/bomb buttons, and mouse/pointer aiming on the canvas.
6. **Game state** — `resetGame()` builds the `player` object and the entity arrays. `update(dt)` is the fixed-logic step; `draw()` renders each frame; `loop(now)` drives both via `requestAnimationFrame`.
7. **Weapons and bosses** — `fireWeapon()` (Vulcan or Laser, with levels 1–3), `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring), `updateBoss` and `killBoss`.
8. **Flow** — `loseLife`, `endGame`, `togglePause`, plus the overlay and stage banner UI.

Keep these conventions when extending it:

- **Game logic goes in `update`, drawing goes in `draw`.** Don't mutate entities from render code.
- **Tuning values belong in the tables** (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than as inline magic numbers.
- **Persist only through the `STORAGE_*` keys**, and keep the `skyfighter.` prefix.
- **Keep it a single file** unless the user asks for a split. Don't add a bundler, framework, or npm dependency without asking.

## Controls (for reference when testing)

| Action | Keyboard | Touch |
|---|---|---|
| Move | Arrow keys or WASD | Left-side joystick |
| Fire | Space (hold) | Fire button (hold) |
| Smart bomb | X or Shift | Bomb button |
| Pause | P or Esc | HUD pause button |
| Mute | Mute button only (no key binding) | Mute button only |

Power-ups drop as `life` (red), `bomb` (amber), or `weapon` (green). The weapon power-up toggles between Vulcan and Laser.

## Conventions

- **Language and style:** plain ES2015+ JavaScript and CSS inside the HTML file. Match the existing 2-space indentation, single quotes in JS, and `const`/`let` (no `var`).
- **Accessibility:** keep the `prefers-reduced-motion` handling and the `aria-live` announcements (`announce()`) working when you change UI or effects.
- **Responsiveness:** the canvas is sized from a `480×720` base (`BASE_W`, `BASE_H`) and scaled by `resize()`. Keep phone portrait and desktop both playable, and keep the touch controls out of the way of the play area.
- **Commits:** the history uses short imperative subject lines, with a body describing the change when it's non-trivial.

## Verification

Since there are no automated tests, verify changes by actually playing:

1. Load the page, start a run on each difficulty, and check that lives, bombs, and score update.
2. Exercise both weapons and at least one power-up of each type.
3. Reach a stage boss (18 kills) and confirm its health bar and pattern changes.
4. Pause and resume, lose all lives, and confirm the game-over overlay and best-score persistence after reload.
5. Check the layout at phone width (touch controls visible) and desktop width.

For UI changes, a screenshot is a useful check. Note in the summary which of these you could not exercise.

## Scope and safety

- Don't introduce network calls, analytics, or third-party scripts without asking. The game currently makes none.
- Don't commit generated or local-only files. There is no `.gitignore` yet, so check `git status` before committing.
- Work on the branch the session specifies; don't push to other branches without permission.
