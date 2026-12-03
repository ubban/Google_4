# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

`Google_4` is a small, dependency-free browser game called **Sky Fighter**: a Raiden-style vertical shoot-'em-up. The player flies a plane up a scrolling sky, shoots enemies, collects power-ups, drops smart bombs, and defeats a boss at the end of each stage.

The entire game lives in one file, `index.html` (~1,670 lines). There is no build step, no package manager, no test suite, and no server-side code.

## Repository layout

| Path | Purpose |
| --- | --- |
| `index.html` | The whole game: HTML markup (lines ~1–421), inline CSS (lines ~10–361), and inline JavaScript in an IIFE (lines ~422–1668). |
| `README.md` | Project title only. |

Git history: `Initial commit`, then `Add Sky Fighter: Raiden-style vertical shoot-em-up game`.

## Running the game

No install is needed. Either:

- open `index.html` directly in a browser, or
- serve the directory with any static server, e.g. `python3 -m http.server 8000`, and visit `http://localhost:8000`.

Line numbers above are approximate and will drift as the file changes; search for identifiers instead of trusting exact lines.

## Architecture of `index.html`

### Markup

- `#container` holds everything. `#gameCanvas` is a fixed 480×720 logical canvas (`BASE_W`, `BASE_H`), scaled by `resize()` up to 1.6× to fit the window.
- HUD: `#hud` (score, best, multiplier, weapon, hearts, bombs), `#bossBarWrap` (boss health), `#comboPop`, `#stageBanner`.
- Top bar: `#muteBtn`, `#motionBtn` (reduced motion), `#pauseBtn`.
- Touch controls: `#touchControls` with a left-side joystick (`#moveZone`) and `#fireBtn` / `#bombBtn`. Shown on touch devices.
- Start/overlay screen: `#overlay`, with difficulty buttons (`.diffBtn`) and `#startBtn`.
- Accessibility: `#srLive` is an `aria-live` region used by `announce()`.

### Script structure

Everything runs inside a single IIFE. Key sections, in order:

1. **DOM references** and **storage keys**. Persisted settings use `localStorage` under the `skyfighter.*` prefix: `bestScore`, `muted`, `difficulty`, `reducedMotion`. Every read and write is currently unguarded, so keep them safe if you touch them (see Conventions).
2. **Tuning tables**
   - `DIFFICULTIES`: `easy` / `normal` / `hard`, controlling spawn rate, enemy speed, enemy fire chance, starting lives, starting bombs, and boss HP multiplier.
   - `KILLS_PER_STAGE` (18): kills needed to advance a stage and trigger a boss.
   - `THEMES`: six sky palettes that cycle per stage (Daylight Front, Sunset Corridor, Night Approach, Storm Front, Arctic Wastes, Volcanic Ridge).
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), `tank` (4 HP, from stage 2).
   - `BOSSES`: six bosses, VANGUARD → BEHEMOTH → SPECTER → DREADNOUGHT → WRAITH → TITAN, each with colors and an `hpMul`.
3. **Performance tracking**: `trackPerf()` samples frame times and sets `quality` (0 full, 1 medium, 2 low).
4. **Audio**: a lazily created Web Audio context (`ensureAudio()`), with `beep()` and `noiseBurst()` primitives and a `sfx` map. No audio files are used.
5. **HUD helpers**: `renderHearts`, `renderBombs`, `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake`.
6. **Input**
   - Keyboard: arrows / WASD move, Space fires, X or Shift bombs, P or Esc pauses. The `keys` map is keyed by `e.code`.
   - Mouse: `mousemove` steers the plane. Click or hold fires.
   - Touch: joystick drag on the left, FIRE and BOMB buttons on the right.
7. **Game state**: `resetGame()` initializes module-level `let` variables (`player`, `bullets`, `enemies`, `boss`, `score`, `stage`, `multiplier`, and so on). `weaponLabel()` returns `VULCAN` or `LASER`.
8. **Rendering**: `drawPlane`, `drawBossShip`, cloud and theme drawing, and `draw()`.
9. **Simulation**: `spawnEnemy`, `spawnBoss`, `spawnExplosion`, `useBomb`, `update(dt)`, `applyPowerUp(type)` (life, bomb, and weapon upgrades with level 1–3, then a swap between vulcan and laser), `updateBoss(dt)`, `endGame()`, `togglePause()`.
10. **Main loop**: `loop(now)` uses `requestAnimationFrame`, clamps `dt` to 0.05 s, and calls `update` then `draw` only while `running && !paused`.

Game flow: the start button calls `resetGame()`, which sets `running`. Losing all lives calls `endGame()`, which updates best score and shows the overlay with stats. `startBtn` also resumes from pause.

## Conventions and guidance

- **Keep it a single file.** The project is intentionally dependency-free. Do not add a bundler, framework, or npm dependencies unless the user explicitly asks.
- **Tune through the tables.** Balance changes (difficulty, enemy stats, boss HP, stage length) belong in `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, and `KILLS_PER_STAGE`, not scattered inline constants.
- **Preserve the mobile layout.** The UI must work at phone width with touch controls. Check `resize()`, the `clamp()` font sizes, and `touch-action: none` before changing layout.
- **Respect reduced motion.** Screen shake, flashes, and pulses are gated by `reducedMotion`. New visual effects should go through the same check.
- **Guard storage access.** `localStorage` can throw in private windows or when site data is blocked. Wrap new reads and writes in `try/catch` and fall back to in-memory state.
- **Keep the sound self-contained.** Sound effects are synthesized with Web Audio. Don't introduce audio assets without a reason.
- **Keep the accessibility hooks.** Announce important state changes through `announce()`, and keep the `aria-label` / `title` text on icon buttons accurate.
- **Edits are plain text.** Prefer targeted `Edit` changes over rewriting the file, since most of it is unrelated to any single feature.

## Verifying changes

There are no automated tests or linters configured. To verify a change:

1. Open `index.html` in a browser (or serve it locally) and check the console for errors.
2. Play through at least one stage transition, one boss fight, and a game over.
3. Check each difficulty, pause and resume, the mute and reduced-motion toggles, and reload to confirm the best score persists.
4. For layout changes, check desktop and a narrow phone-sized viewport, and confirm there is no horizontal scroll.

If you add a test or lint setup, document the command here.

## Git

- Default development branch for this session: `claude/gifted-tesla-g5vnxj`.
- Commit messages should be short and imperative, matching the existing history style (for example, `Add Sky Fighter: ...`).
