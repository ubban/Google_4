# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up built as a single-file HTML5 canvas game.

- `index.html` — the entire game: markup, CSS (inline `<style>`), and JavaScript (inline `<script>` starting around line 422).
- `README.md` — minimal; just the repo title.

There is no build step, package manager, bundler, linter, or test suite. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`). No install is required.

## Code layout inside `index.html`

- **Setup and DOM refs** (~lines 426–461): canvas and HUD/overlay/touch-control element lookups.
- **Persistence keys** (~lines 463–466): `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Changing a key name orphans players' saved data; keep them stable.
- **Tuning tables**: `DIFFICULTIES`, `THEMES`, `ENEMY_TYPES`, `BOSSES`, and `KILLS_PER_STAGE` (~lines 485–491). Balance changes should usually happen here.
- **Audio**: lazily created `AudioContext` (`ensureAudio`), with `beep`, `noiseBurst`, and a `sfx` map. Audio must only start after a user gesture.
- **Input**: keyboard (`keydown`/`keyup` on `window`), touch joystick and fire/bomb buttons, and mouse on the canvas.
- **Main loop**: driven by `requestAnimationFrame(loop)`. `trackPerf` adapts a `quality` level (0 full, 1 medium, 2 low) when frame times slip.

### Controls (for reference when changing input code)

| Action | Keyboard | Touch |
|---|---|---|
| Move | Arrows / WASD | Joystick |
| Fire | Space (hold) | Fire button |
| Bomb | X or Shift | Bomb button |
| Pause | P or Escape | Pause button |

## Conventions

- Keep the game as a single self-contained `index.html` unless the user asks for a split. Don't add external network dependencies (CDN scripts, web fonts) to the game.
- Match the existing style: plain ES2015+ JavaScript, `const`/`let`, no framework, two-space indentation in the HTML/CSS/JS blocks.
- Preserve mobile support: the layout uses `viewport-fit=cover`, safe-area insets, and `touch-action: none`. Test any HUD or control change at phone width.
- Respect accessibility hooks already present: the `prefers-reduced-motion` setting (`reducedMotion`), the `srLive` live region used by `announce()`, and the screen-shake and flash effects that reduced motion should suppress.
- Keep per-frame work allocation-light. The loop runs every frame; avoid creating new objects or arrays in hot paths when a reuse is straightforward.

## Verifying changes

Since there are no automated tests:

1. Open `index.html` in a browser and check the browser console for errors.
2. Play through at least one stage and one boss fight after gameplay changes.
3. Check pause/resume, mute, difficulty switching, and that the best score persists across reloads.
4. For layout or input changes, check both desktop keyboard/mouse and a phone-sized touch viewport.

If you cannot run a browser in the environment, say so explicitly and verify by reading the code instead.

## Git

- Development branch for this work: `claude/gifted-tesla-5d8ml1`.
- Write clear, imperative commit subjects that describe the gameplay or code change.
- Do not open pull requests unless asked.
