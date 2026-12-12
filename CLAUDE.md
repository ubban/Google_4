# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static repo containing **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser.

- `index.html` — the entire game: markup, CSS, and JavaScript in one file (~1,670 lines). The game logic is one inline `<script>` block starting around line 422.
- `README.md` — a stub (title only).

There is no build system, package manager, test suite, or linter. Nothing needs to be installed.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`). Keep it a single self-contained file: no external scripts, stylesheets, or assets. Audio is synthesized with WebAudio, and the icon is an inline SVG data URI.

## Code layout inside `index.html`

- **Config tables** (around lines 463–515): `STORAGE_*` localStorage keys, `DIFFICULTIES` (easy/normal/hard tuning), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, and `BOSSES`.
- **Persistence**: best score, mute, difficulty, and reduced-motion preference are stored in `localStorage` under the `skyfighter.*` keys. Every access must tolerate storage being unavailable.
- **Audio**: `// ---------- Audio` section (around line 542). A lazily created `AudioContext`, started on the first user gesture via `ensureAudio()`.
- **Game state and loop**: `resetGame()`, `update(dt)`, `updateBoss(dt)`, `draw()`, and `loop(now)`. Rendering is canvas 2D; `quality` adapts to frame time.
- **Input**: keyboard (arrows/WASD move, Space fire, X or Shift bomb, P or Esc pause), mouse (move to steer, click to fire), and touch (left-side joystick drag, FIRE and BOMB buttons).

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split it. If you do split it, update this file.
- Match the existing style: 2-space indentation, single quotes in JS, `const` for config, and section comments like `// ---------- Name ----------`.
- Gameplay numbers (spawn rates, lives, bombs, boss HP multipliers, per-stage kill counts) live in the config tables. Prefer changing those over hard-coding values in logic.
- Preserve mobile behavior: the page uses `touch-action: none`, safe-area insets, and responsive canvas sizing. Test layout changes at phone width.
- Respect `prefers-reduced-motion` and the in-game reduced-motion toggle when adding screen effects (shake, flashes, pulses).

## Verifying changes

There are no automated tests. For any change:

1. Load `index.html` in a browser and check the browser console for errors.
2. Play through at least one stage start to boss, and confirm: firing, bombs, pausing, game over, and the persisted best score.
3. Check the touch controls with browser device emulation if the change touches input or HUD layout.

## Git

- Development branch for this session: `claude/gifted-tesla-7c2mar`. Commit and push there.
- Do not open pull requests unless explicitly asked.
- Commit messages should be short and imperative, following the existing history (for example, "Add Sky Fighter: ...").
