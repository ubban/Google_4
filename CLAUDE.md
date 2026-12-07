# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

**Sky Fighter** is a single-page, Raiden-style vertical shoot-'em-up that runs in the browser on an HTML `<canvas>`. Stages scroll vertically, enemies come in waves, and each stage ends in a boss fight. The player can switch weapons, drop smart bombs, and collect power-ups.

The entire game is one file: `index.html`. Its CSS is in a `<style>` block (roughly lines 1–360), its markup is in the body, and its game logic is in one inline `<script>` block (roughly lines 422–1667). There is no framework, no bundler, no `package.json`, and no test suite.

`README.md` contains only a title line and a stray timestamp. It is not documentation.

## Repository layout

```
index.html   # The whole game: markup, styles, and inline JS
README.md    # Stub (title plus a stray timestamp)
CLAUDE.md    # This file
```

Do not add build tooling, a package manager, or external dependencies unless the user asks for them. The game is meant to open directly from disk.

## Running and checking changes

- **Run it:** open `index.html` in a browser. No server or install step is needed.
- **Verify:** there are no automated tests or linters. Check changes by playing in a browser. For gameplay or rendering changes, prefer a real browser check (Playwright with the pre-installed Chromium works) over reading the code alone. Verify on both desktop and a narrow/mobile viewport, because the layout and touch controls change with screen size.
- **Syntax check:** if you only need to confirm the inline script parses, extract the `<script>` block and run `node --check` on it.

## Controls (keep in sync with `#controlsHint` in the markup)

| Action | Keyboard | Mouse / touch |
|---|---|---|
| Move | Arrow keys or WASD | Mouse: move to steer. Touch: drag in the left zone |
| Fire | Space (hold) | Click or hold to fire. Touch: FIRE button |
| Smart bomb | X or Shift | Touch: BOMB button |
| Pause | P or Esc | Pause button in the top bar |

If you change a control, update the key handler (around `window.addEventListener('keydown', …)`), the on-screen hint text, and this table together.

## Code map (inside `index.html`)

- **Persistence:** all saved state goes to `localStorage` under keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Keep that prefix for new keys. Wrap storage access so the game still works when storage is unavailable.
- **Tuning constants** (top of the script): `DIFFICULTIES` (spawn rate, enemy speed and fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), and `BOSSES` (per-stage boss names, colors, HP multipliers). Change balance here rather than in the update loop.
- **Canvas size:** `BASE_W = 480`, `BASE_H = 720`. `resize()` scales the canvas to fit the window.
- **Game loop:** `update(dt)` handles movement, firing, collisions, and spawning. The `draw…` functions (for example `drawPlane`, `drawBossShip`) render each frame.
- **Weapons and bosses:** `fireWeapon()` and the `fire…` pattern helpers (`fireRadial`, `fireAimedSpread`, `fireCross`, and others) define boss and player attack shapes. `applyPowerUp()` handles pickups.
- **Audio:** a small Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`, and the `sfx` table). Audio starts only after a user gesture, so call `ensureAudio()` from input handlers before playing sounds.
- **Performance:** `trackPerf(dt)` lowers a `quality` level (0 full, 1 medium, 2 low) when frame time is high. Keep new effects compatible with that scaling.
- **Accessibility:** `announce()` writes to the `#srLive` live region for screen readers. The reduced-motion toggle (`reducedMotion`) and screen shake (`screenShake`) must both respect it.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Match the existing style: two-space indentation, `const` for constants and `let` for mutable state, and UPPER_SNAKE_CASE for tuning tables.
- Do not introduce external scripts, fonts, or network calls. The game currently makes none, and its only external reference is the inline favicon.
- Keep touch and mouse input working alongside keyboard input. New controls need a touch path too.
- Do not reformat unrelated code. The file is large, so keep diffs focused.

## Git workflow

- Develop on the branch `claude/gifted-tesla-guowco`. Do not push to other branches without explicit permission.
- Push with `git push -u origin claude/gifted-tesla-guowco`.
- Do not open a pull request unless the user asks for one.
- Commit only when asked, or when the task is to deliver a change.
