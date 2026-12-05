# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free browser game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up.

- The entire game lives in a single file, `index.html` (~1,670 lines): inline CSS, markup, and one inline `<script>`.
- There is no build step, package manager, bundler, framework, or test suite. Open the file in a browser (or serve the directory with any static server) to run it.
- `README.md` is a one-line placeholder.

## Repository layout

```
index.html   # The whole game (HTML + CSS + JS)
README.md    # Placeholder
```

Inside `index.html`, the main sections are roughly:

| Area | Where to look | Notes |
| --- | --- | --- |
| Styles / HUD | top `<style>` block | HUD uses `#hud`, `.stat`, `#hearts`, `#bombs`; mobile touch controls under `#touchControls` |
| Storage keys | `STORAGE_*` constants (~line 463) | `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` |
| Accessibility | `announce()` (~line 468) | Writes to the `#srLive` aria-live region |
| Adaptive quality | `trackPerf()` (~line 476) | Drops/raises a `quality` level (0–2) based on frame time |
| Tuning tables | `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES` (~lines 485–515) | Most balance changes belong here |
| Audio | `ensureAudio`, `beep`, `noiseBurst` (~lines 545–600) | Web Audio API, synthesized; no audio files |
| Input | `keydown`/`keyup`, joystick and touch handlers, mouse handlers (~lines 769–862) | See controls below |
| Game state | `resetGame()` (~line 875) | Resets score, lives, bombs, weapon, stage |
| Entities / logic | `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `fireWeapon`, `useBomb`, `applyPowerUp`, `update(dt)` (~lines 1022–1300) | Core per-frame simulation |
| Boss attacks | `BOSS_PATTERNS`, `fire*` helpers, `updateBoss`, `killBoss` (~lines 1324–1455) | Each boss uses a pattern from `BOSS_PATTERNS` |
| Rendering | `drawPlane`, `drawBossShip`, `draw()` (~lines 913–1640) | Canvas 2D |
| Main loop | `loop(now)` (~line 1640) | `requestAnimationFrame` driven |

## Game facts (for reference when changing balance or behavior)

- **Canvas:** logical size 480×720 (`BASE_W`, `BASE_H`), scaled to fit the viewport.
- **Difficulty:** `easy`, `normal` (default), `hard`. Each sets spawn rate, enemy speed, enemy fire chance, starting lives, starting bombs, and a boss HP multiplier.
- **Enemies:** `grunt`, `interceptor` (weaving), `tank` (4 HP, appears from stage 2).
- **Stages:** 18 kills per stage (`KILLS_PER_STAGE`); each stage has a boss from `BOSSES` and a background theme from `THEMES`.
- **Weapons:** `vulcan` (spread grows with level) and `laser`; power-ups can raise weapon level up to 3.
- **Other power-ups:** extra life (`life`) and extra bomb (`bomb`), capped by `maxLives` and `maxBombs`.

## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Move | Arrow keys or WASD | Virtual joystick (left side) |
| Fire | Space (hold) | Fire button (hold) |
| Bomb | X or Shift | Bomb button |
| Pause | P or Escape | On-screen pause button |
| Mute | Mute button | Mute button |

Mouse also moves and fires on the canvas.

## Conventions

- **Keep it a single file.** Do not introduce a build system, package manager, or external runtime dependencies unless the user explicitly asks. Any external script or stylesheet must be pinned and justified.
- **Preserve the existing style:** 2-space indentation, single quotes in JS, `const` for constants, section comments in the form `// ---------- Name ----------`.
- **Accessibility and mobile matter.** Keep the aria-live announcements, the reduced-motion option, `touch-action`/safe-area handling, and phone-width layout working. Do not remove existing `aria-*` attributes or the touch controls.
- **Persist only through the existing `STORAGE_*` keys**, and wrap any new `localStorage` access in try/catch, since storage can be unavailable.
- **Balance changes go in the tuning tables** (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than being hard-coded in logic.

## Testing and verification

There is no automated test suite. To verify a change:

1. Open `index.html` in a browser (or serve the repo root with a static server) and check the console for errors.
2. Play through at least one stage, including a boss fight, and test pause, bomb, and game-over/restart.
3. For UI or layout changes, check both a desktop viewport and a phone-width viewport (no horizontal scroll, 16px side gutters).
4. Syntax-check the inline script after edits if a Node-based check is available, for example by extracting the `<script>` contents and running `node --check`.

## Git workflow

- Default working branch for this session: `claude/gifted-tesla-uckm6i`. Push there with `git push -u origin <branch>`.
- Do not create pull requests unless the user explicitly asks for one.
- Keep commits focused; describe gameplay changes by their effect (for example, "Raise tank HP on hard") in the commit message.
