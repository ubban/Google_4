# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. The whole game is one self-contained file, `index.html` (inline CSS, inline JavaScript, one `<canvas>`). There is no build step, no bundler, no package manager, and no test suite.

Files:
- `index.html` — the entire game (markup ~lines 1–420, styles ~lines 10–359, game script ~lines 422–1667).
- `README.md` — placeholder; contains no real project documentation.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

There is no install step and no lint or test command. To verify a change, load the page and play it (see Verification below).

## Architecture

Everything lives in one IIFE-style `<script>` block. Major sections, in rough order of appearance:

- **Persistence keys**: `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED`. All use the `skyfighter.*` prefix in `localStorage`. Keep that prefix if adding new keys.
- **Adaptive quality**: `trackPerf()` samples frame times and steps `quality` (0–2) down when average frame time is above ~40 fps and up when it is above ~56 fps.
- **Difficulty**: `DIFFICULTIES` table (`easy` / `normal` / `hard`) controls spawn rate, enemy speed, enemy fire chance, starting lives, starting bombs, and boss HP multiplier.
- **Audio**: a Web Audio synth (`beep`, `noiseBurst`, and an `sfx` object). No audio files are loaded.
- **Content tables**: `ENEMY_TYPES` (each with a `minStage` gate), `BOSSES` (cycled by `(stage - 1) % BOSSES.length`).
- **Game state**: module-level `let` variables (`frame`, `kills`, `stage`, `stageKills`, `spawnTimer`, etc.). `resetGame()` reinitializes them. `KILLS_PER_STAGE` (18) controls stage progression.
- **Input**: keyboard (`keys[e.code]`), touch joystick (`joystickStart` / `joystickMove` / `joystickEnd`), and pointer via `canvasPointFromEvent`.
- **Weapons and bullets**: `fireWeapon()`, `applyPowerUp()`, and boss pattern helpers (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`).
- **Main loop**: `update(dt)` advances the simulation, `draw()` renders, and `loop(now)` drives them via `requestAnimationFrame`.
- **Overlays and HUD**: `renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`, `announce` (screen-reader live text), and `screenShake` / `flashHit` / `flashBomb` for feedback.

Coordinates use a fixed logical canvas of `BASE_W = 480` × `BASE_H = 720`, scaled to fit the viewport in `resize()`.

## Controls (keep the docs and the overlay in sync when changing these)

| Action | Keys / input |
| --- | --- |
| Move | Arrow keys or WASD; touch joystick on mobile |
| Bomb (smart bomb) | X, Shift (left or right) |
| Pause | P or Escape |

Space is `preventDefault`-ed on keydown to stop page scroll.

## Conventions

- **Single file.** Keep the game in `index.html` unless the user asks for a split. Do not introduce a build step, framework, or npm dependencies without a clear reason.
- **No external network dependencies.** Assets are inline (SVG favicon as a data URI, synthesized audio). Do not add CDN scripts or remote fonts.
- **Match the existing style.** Two-space indentation, single quotes in JavaScript, `const` by default, and section comments in the form `// ---------- Name ----------`.
- **Respect reduced motion and mute.** New visual effects should check `reducedMotion` (and the `reduced-motion` body class), and new sounds should go through the `sfx` / `beep` helpers so the mute toggle applies.
- **Mobile first.** The layout uses `touch-action: none`, safe-area insets, and `clamp()` sizing. Check phone-sized viewports when changing HUD or overlay layout.
- **Accessibility.** Status changes that matter to players are announced through `announce()`.

## Verification

No automated tests exist. To check a change:
1. Open `index.html` in a browser (or a local static server).
2. Start a run, confirm movement, firing, bomb use, pause, and game-over all still work.
3. Test at least one phone-sized viewport if the change touches layout or input.
4. Check the browser console for errors.

Headless Chromium with Playwright can be used for this when no display is available.

## Git

- Development branch for this session: `claude/gifted-tesla-e5vdiv`.
- Commit messages should be short and descriptive, in the imperative mood or in the style of the existing history (e.g. "Add Sky Fighter: Raiden-style vertical shoot-em-up game").
- Do not open pull requests unless explicitly asked.
