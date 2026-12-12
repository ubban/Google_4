# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, single-file HTML5 canvas game called **Sky Fighter**, a Raiden-style vertical shoot-em-up.

- `index.html` — the entire game: markup, CSS (`<style>`), and JavaScript (`<script>`, wrapped in an IIFE). About 1,670 lines.
- `README.md` — minimal placeholder.

There is no build step, no package manager, no framework, and no test suite. Open `index.html` in a browser to run the game.

## Repository layout

```
.
├── index.html   # Sky Fighter: all HTML, CSS, and JS
└── README.md
```

Keep the game as a single self-contained file unless the user asks for a restructure. Do not add a bundler, `package.json`, or dependencies without a clear request.

## Code structure inside `index.html`

The script is one IIFE. Major sections, in rough source order:

1. **Persistence keys** — `STORAGE_*` constants (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`). Reads and writes go through `localStorage`.
2. **Tuning tables** — `DIFFICULTIES` (spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`. Balance changes should usually happen here rather than in logic.
3. **Audio** — a lazily created `AudioContext` (`ensureAudio`), synthesized sounds via `beep` and `noiseBurst`. No audio files.
4. **HUD and feedback** — `renderHearts`, `renderBombs`, `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake`, `announce` (screen-reader text).
5. **Layout and input** — `resize` (canvas scaled from a `BASE_W × BASE_H` = 480×720 logical size), keyboard handlers, virtual joystick and fire/bomb buttons for touch, mouse handlers on the canvas.
6. **Game state** — `resetGame`, `update(dt)`, spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), weapons (`fireWeapon`, `useBomb`), power-ups (`applyPowerUp`), boss attacks, `loseLife`, `endGame`, `togglePause`.
7. **Rendering** — `draw()` and helpers (`drawPlane`, `drawBossShip`, `drawClouds`). Drawing is canvas 2D only.
8. **Main loop** — `loop(now)` driven by `requestAnimationFrame`, with a frame-time tracker (`trackPerf`).

## Controls (keep these in sync with the code and any on-screen help)

- **Move:** arrow keys / WASD via `keys[e.code]`, mouse over the canvas, or the touch joystick.
- **Fire:** hold on the fire button (touch or mouse). Check `firing` handling before changing.
- **Bomb:** `X` or Shift (keyboard), or the bomb button.
- **Pause:** `P` or `Escape`.

## Conventions

- **Language and style:** vanilla JavaScript and plain CSS in one file. Match the existing style: two-space indentation, `const`/`let`, semicolons, arrow functions for callbacks.
- **No external dependencies or CDN links.** The game must work offline from a single file.
- **Time-based updates:** movement is scaled by `dt` (for example, `en.y += en.speed * dt * 60`). Some spawn timers and patterns are counted in `frame` instead, so check which one a nearby piece of code uses before adding a new timer.
- **Persistence:** every new user setting should get a `skyfighter.*` key, be read with a fallback default, and be written on change. Wrap new storage access the same way existing code does, since `localStorage` can be unavailable (private mode, blocked storage).
- **Accessibility:** respect the `reducedMotion` setting for new screen-shake, flash, or motion effects. Announce important state changes through `announce()`.
- **Mobile:** any new control must work with touch, not just keyboard or mouse. Keep the 16px-equivalent gutters and no horizontal scroll in the layout.
- **Audio:** create the `AudioContext` only after a user gesture (`ensureAudio`). Respect the `muted` flag for every sound.
- **Balance:** change difficulty numbers in `DIFFICULTIES` and boss values in `BOSSES`/`BOSS_PATTERNS` rather than scattering constants through the logic.

## Testing and verification

There is no automated test suite. To verify a change:

1. Open `index.html` directly in a browser, or serve the folder with any static server.
2. Play through the title screen, at least one stage, a boss fight, a bomb, a pause/resume, and a game over.
3. Check the browser console for errors. A clean console is the minimum bar.
4. For layout or touch changes, test at phone width (for example, a 390px-wide viewport) and confirm there is no horizontal scroll and the controls respond to touch.
5. For visual changes, take a screenshot before and after when possible.

If you add a test harness later, document how to run it here.

## Git workflow

- Develop on the branch the session specifies (currently `claude/gifted-tesla-v71ky2`). Do not push to other branches without explicit permission.
- Commit messages should describe the gameplay or code change in the imperative mood, with a short body when the change is non-trivial, matching the style of the existing history.
- Do not create pull requests unless the user explicitly asks for one.

## Notes for future changes

- The git history has two commits: `Initial commit` and the Sky Fighter commit. The game's feature set (weapons, bombs, bosses, stages, combo multiplier, persistence, touch controls, audio, pause, difficulty) is already implemented; treat it as the baseline.
- When you touch a section listed above, update this file if the structure or conventions it describes have changed.
