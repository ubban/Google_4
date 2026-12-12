# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up built as a single self-contained HTML5 canvas page.

- `index.html` — the entire game: inline CSS (`<style>`), markup (HUD, overlay, touch controls), and one IIFE-wrapped `<script>` (starts around line 422).
- `README.md` — minimal placeholder.

There is no build step, no package manager, no bundler, no test suite, and no external assets. Audio is synthesized with WebAudio. Do not introduce any of these without the user asking.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server. No install step is needed.

## Code layout inside `index.html`

The script is organized by `// ---------- Section ----------` comments. Keep new code in the matching section:

- **Adaptive performance** (~line 473): `quality` level 0/1/2 derived from average frame time.
- **Config tables** (~lines 485–516): `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (one per stage, cycled), `ENEMY_TYPES`, `BOSSES`. Balance changes usually belong here.
- **Audio** (~line 542): `ensureAudio`, `beep`, `noiseBurst`. Audio is created lazily on first user gesture.
- **Canvas sizing** (~line 752).
- **Input** (~line 767): keyboard, mouse steering, touch joystick/fire/bomb buttons.
- **Game state** (~line 863) onward: entities, spawning, collisions, boss patterns (boss attack functions are commented per boss), rendering, and the main `loop` (driven by `requestAnimationFrame`).

## Controls (for reference when changing input)

- Move: Arrow keys or WASD; mouse hover steers the plane (keyboard/joystick take priority).
- Fire: Space (held).
- Smart bomb: X or Shift.
- Pause: P or Escape.
- Touch: left-side joystick zone, fire button, bomb button.

## Persistence

`localStorage` keys, all prefixed `skyfighter.`:

- `skyfighter.bestScore`
- `skyfighter.muted`
- `skyfighter.difficulty`
- `skyfighter.reducedMotion`

Any new storage key should use the same prefix. Reads and writes should tolerate storage being unavailable (private mode, blocked site data).

## Conventions

- Keep the game as one file unless the user asks for a split. Match the existing style: 2-space indentation, `const`/`let`, single quotes in JS, and small section-comment headers.
- Preserve the accessibility hooks already present: the `srLive` live region via `announce()`, the reduced-motion toggle, and `prefers-reduced-motion` detection.
- Keep the layout working at phone width (viewport meta and touch controls are already set up). Verify touch and keyboard paths both still work after input changes.
- Keep the `touch-action`/`user-select` rules on the page intact; they prevent scroll and selection during play.
- Don't add external scripts, fonts, or images. Everything stays inline.

## Verifying changes

There is no automated test suite. After editing `index.html`:

1. Open it in a browser (or a headless browser) and confirm there are no console errors.
2. Start a game, then check movement, firing, bomb use, pause, a stage transition, and a boss fight.
3. Check that the best score and settings persist across a reload.
4. For layout changes, check a narrow (phone-width) viewport as well as desktop.

## Git

- Development branch for this work: `claude/gifted-tesla-uesklx`. Commit and push there; don't push to other branches without permission.
- Write commit messages in the imperative mood with a short summary line and a body that explains the why.
