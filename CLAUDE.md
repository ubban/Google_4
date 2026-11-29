# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free browser game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The entire game lives in one self-contained file, `index.html` (~1,670 lines: inline CSS, inline JavaScript, no build step, no external assets).

Files:

- `index.html` — the whole game (markup, styles, canvas rendering, game loop, audio, input).
- `README.md` — project title only.
- `CLAUDE.md` — this file.

## Running it

No build, install, or test tooling exists. Open the file directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/index.html
```

There is no test suite, linter, or package manifest. Verify changes by playing the game in a browser.

## Architecture of `index.html`

The script is a single IIFE (`(function () { … })();`) block of plain functions and `const`/`let` state, organized roughly in this order:

1. **Storage keys** (`STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED`) — all under the `skyfighter.*` prefix in `localStorage`. Reads are not wrapped in try/catch; keep that in mind if you add more storage use.
2. **Tuning tables** — `DIFFICULTIES` (spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`, and `BOSS_PATTERNS`. Balance changes should usually be made here rather than in logic.
3. **Audio** — `ensureAudio`, `beep`, `noiseBurst`, and per-enemy explosion sounds (`EXPLODE_SFX`). Audio is created lazily on first user gesture.
4. **Layout and input** — `resize` (fixed logical canvas `BASE_W` × `BASE_H` = 480 × 720, scaled to the viewport), keyboard handlers, a touch joystick (`joystickStart/Move/End`), a fire button, and mouse handling via `canvasPointFromEvent`.
5. **Game state and lifecycle** — `resetGame`, `update(dt)`, `loseLife`, `endGame`, `togglePause`, `useBomb`, `fireWeapon`.
6. **Entities and combat** — `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`/`applyPowerUp`, bullet patterns (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`), `updateBoss`, `killBoss`.
7. **Rendering** — `draw()` and helpers (`drawPlane`, `drawBossShip`, `drawClouds`), plus HUD helpers (`renderHearts`, `renderBombs`, banners, combo pops, screen shake, vignette flash).
8. **Main loop** — `loop(now)` drives `update` and `draw` each frame using a delta-time `dt`.

Accessibility and perf hooks: `announce()` writes to a live region, `trackPerf()` adjusts a `quality` level (full / medium / low) from frame timings, and the reduced-motion setting (`reducedMotion`, which defaults to the `prefers-reduced-motion` media query) scales down screen shake and flashes.

## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Move | Arrow keys or `WASD` | Joystick (left zone) |
| Fire (hold) | `Space` | Fire button |
| Bomb | `X` or `Shift` | — |
| Pause | `P` or `Esc` | — |

Keep these bindings consistent between the keyboard handlers, the on-screen hints, and any README/CLAUDE.md documentation when changing them.

## Conventions

- **Single file.** Keep the game in `index.html` unless the user asks for a split. Do not introduce a bundler, framework, or npm dependencies without explicit approval.
- **No external network dependencies.** Assets are inline (SVG data-URI favicon, canvas-drawn graphics, Web Audio sounds). Do not add CDN links or remote fonts/images.
- **Mobile-first.** Preserve the `viewport` meta with `viewport-fit=cover`, `touch-action: none` on the game surface, safe-area insets in the HUD, and the joystick/fire controls. Test layout at phone-portrait sizes as well as desktop.
- **Keep the loop frame-rate independent.** Game-speed values are multiplied by `dt`; do not hard-code per-frame increments.
- **Persist only the existing keys** unless adding a new one is required. Use the `skyfighter.` prefix for any new key.
- **Naming and style.** Match the existing style: 2-space indent, single quotes in JS, `camelCase` for functions and variables, `UPPER_SNAKE_CASE` for tuning constants and storage keys. Prefer small, named helper functions over inline logic in `update` or `draw`.
- **Respect reduced motion.** Any new screen shake, flash, or pulsing animation should check `reducedMotion`.

## Making changes

1. Read the relevant section of `index.html` before editing — the file is large and sections are tightly coupled through shared globals.
2. Prefer editing tuning tables over changing logic when adjusting difficulty or balance.
3. After changes, load the game in a browser and check: starting a run, firing, bombs, pausing, a boss fight, losing all lives, the game-over screen, and the best-score persistence. Test both keyboard and touch input when touching input code.
4. Keep commits focused. The development branch for this repo is `claude/gifted-tesla-x3rpmt`.
