# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free browser game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The entire game is a single self-contained file, `index.html` (~1,670 lines), containing inline CSS, markup, and one inline `<script>` block that runs the game inside a `<canvas>`.

Other files:
- `README.md` — minimal placeholder (only a title and a stray timestamp line).

There is no build system, package manager, test suite, linter, or CI configuration.

## Running the game

No build step is needed. Open `index.html` directly in a browser, or serve the folder with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Architecture of `index.html`

- **Canvas:** fixed logical resolution `BASE_W = 480`, `BASE_H = 720`. `resize()` scales the canvas to fit the window (capped at 1.6x). Drawing happens in `draw()`; state advances in `update()`; `loop()` drives the frame, with `trackPerf()` adjusting a `quality` level when frame times drift.
- **Config tables** (near the top of the script, ~lines 485–520):
  - `DIFFICULTIES` — `easy` / `normal` / `hard`: spawn rates, enemy speed, shoot chance, starting `lives`, `bombs`, and `bossHpMul`.
  - `KILLS_PER_STAGE` — kills needed to advance a stage.
  - `THEMES` — background palettes cycled per stage.
  - `ENEMY_TYPES` — `grunt`, `interceptor`, `tank`, with HP, speed, score, and the earliest stage each appears (`minStage`).
  - `BOSSES` — six bosses (VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN), each with colors and an `hpMul`.
  - `BOSS_PATTERNS` — bullet patterns used by bosses (~line 1372).
- **Weapons:** `fireWeapon()` dispatches to pattern helpers such as `fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, and `fireDoubleRing`. Power-ups are applied via `applyPowerUp()`.
- **Audio:** Web Audio API, lazily started by `ensureAudio()` on first user input. Sound effects (`beep`, `noiseBurst`, `sfx.*`) are synthesized; there are no audio files. Mute state is persisted.
- **Rendering helpers:** `drawPlane`, `drawBossShip`, `drawClouds`, `spawnExplosion`, `screenShake`, `flashHit`, `flashBomb`.
- **Touch support:** on touch devices, `touchControls` shows a virtual joystick (`joystickStart/Move/End`) plus fire and bomb buttons.
- **Accessibility:** an `aria-live` region (`srLive`) is updated through `announce()`; a reduced-motion toggle is honored, and `prefers-reduced-motion` is detected at startup.

### Persistence

The only persistent state is in `localStorage`, under these keys:

| Key | Purpose |
| --- | --- |
| `skyfighter.bestScore` | Best score |
| `skyfighter.muted` | Mute flag (`'1'` / `'0'`) |
| `skyfighter.difficulty` | Selected difficulty |
| `skyfighter.reducedMotion` | Reduced-motion preference |

Any change to these keys should keep existing saved values readable.

### Controls

- **Move:** Arrow keys or WASD
- **Fire:** Space (hold)
- **Bomb:** X or either Shift key
- **Pause:** P or Escape
- **Touch:** virtual joystick and on-screen fire/bomb buttons

## Conventions

- **Keep it one file.** The game is deliberately a single HTML file with no external dependencies. Do not add npm packages, bundlers, or external script/CSS URLs unless the user asks for that change.
- **Plain JavaScript, ES2015+.** Keep the existing style: one IIFE wrapper, `const`/`let`, arrow functions, and no framework.
- **Preserve the structure.** Put new tuning values in the existing config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding magic numbers in update/draw logic.
- **Mobile-first layout.** The UI must work on small touch screens (`viewport-fit=cover`, safe-area insets, `touch-action: none`). Check changes at phone-sized viewports.
- **Accessibility.** Announce important game events through `announce()`, and respect the reduced-motion setting when adding effects that shake, flash, or move heavily.

## Verification

There are no automated tests. For any gameplay or UI change:
1. Open `index.html` in a browser (or serve it locally) and confirm it loads without console errors.
2. Play through a few stages on each difficulty and check the affected behavior, such as weapons, bosses, HUD, pause, or game-over.
3. Check touch controls when touching UI code, ideally with a mobile-sized viewport.

## Git

- Development branch for this session: `claude/gifted-tesla-mlxvuq`.
- Commit messages should be short and imperative, for example `Add Sky Fighter: ...`.
- Do not create pull requests unless explicitly asked.
