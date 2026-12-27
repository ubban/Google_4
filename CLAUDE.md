# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs entirely in the browser as a single self-contained page.

- `index.html` — the whole game: inline `<style>`, markup, and one IIFE-wrapped `<script>` (~1,670 lines). There is no build step, bundler, package manager, or test suite.
- `README.md` — a minimal stub (title only).

To run it, open `index.html` in a browser (or serve the directory with any static server). No install is needed.

## Repository layout

```
index.html   # The game (HTML + CSS + JS in one file)
README.md    # Stub
CLAUDE.md    # This file
```

## Architecture of `index.html`

**Markup** (`<body>`): a `#container` holding the `<canvas id="gameCanvas">`, visual overlays (`#vignette`, `#flash`), the HUD (`#hud`: score, best, multiplier, weapon, hearts, bombs), the boss bar (`#bossBarWrap`), transient banners (`#comboPop`, `#stageBanner`), the top-right icon buttons (`#muteBtn`, `#motionBtn`, `#pauseBtn`), touch controls (`#touchControls`: joystick zone, BOMB and FIRE buttons), and the start/game-over `#overlay` with difficulty buttons (`.diffBtn`) and `#startBtn`.

**Script** — everything lives in one `(function () { 'use strict'; ... })()` closure. Major sections, in source order:

| Section | Purpose |
|---|---|
| DOM refs + `STORAGE_*` keys | Cached element lookups; localStorage keys prefixed `skyfighter.` |
| Adaptive performance (`trackPerf`) | Rolling 45-frame average; steps `quality` 0→2 when slow, back when fast |
| Config tables | `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage palettes), `ENEMY_TYPES`, `BOSSES` |
| Audio (`ensureAudio`, `beep`, `noiseBurst`, `sfx`) | Web Audio synth sound effects; no audio files |
| HUD / FX helpers | `renderHearts`, `renderBombs`, `flashHit`, `showComboPop`, `showStageBanner`, `screenShake` |
| Input | Keyboard (`keys` map), touch joystick, FIRE/BOMB buttons, mouse steering/firing on the canvas |
| Game state | `resetGame()`, the `update(dt)` simulation step |
| Entities & weapons | `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `fireWeapon`, `useBomb`, `applyPowerUp`, boss attack patterns in `BOSS_PATTERNS` (`fireRadial`, `fireHomingSeeded`, etc.) |
| Boss logic | `updateBoss`, `killBoss`, boss HP bar |
| Lifecycle | `loseLife`, `endGame`, `togglePause`; best score persisted on game over |
| Rendering | `draw()` with `drawPlane`, `drawBossShip`, `drawClouds`, theme-based sky gradients |
| Main loop | `loop(now)` — `dt` clamped to 50 ms; `update` + `draw` run only when `running && !paused` |

### Game rules worth knowing

- **Difficulty** (`DIFFICULTIES`) sets spawn rate, enemy speed, enemy fire chance, starting lives, starting bombs, and boss HP multiplier. Chosen on the start overlay and saved to localStorage.
- **Stages**: after `KILLS_PER_STAGE` (18) kills in a stage, a boss is warned and spawned. Defeating it increments `stage`. The stage selects the `THEMES` entry and the boss design (both `(stage - 1) % length`, so they cycle), and enemy types unlock by `minStage` (tanks from stage 2).
- **Power-ups** (`maybeSpawnPowerUp`): `life` (~6%), `bomb` (~8%), `weapon` (~20%) drops. A weapon pickup raises the level to 3, then toggles between `vulcan` and `laser` and resets to level 1.
- **Score multiplier** builds through a kill chain (`addScore`, `breakChain`).
- **Reduced motion** (`reducedMotion`) disables screen shake, flashes, and pulses. It defaults to the OS `prefers-reduced-motion` setting until the user toggles it.
- **Pause** is `P` or `Esc`; the start button also resumes from pause.

### Controls (for reference when editing input code)

- Desktop: arrows / WASD to move, Space to fire (or hold the mouse button), X or Shift for bomb, P / Esc to pause. Mouse movement over the canvas steers the ship.
- Touch: drag in the left zone to fly, tap FIRE, tap BOMB.

## Conventions

- **Keep it one file.** The project is deliberately a single HTML file with no external dependencies. Do not introduce a build system, npm dependencies, or separate asset files unless the user explicitly asks for that change.
- **Match the existing style.** 2-space indentation, `const`/`let` (no `var`), arrow functions for callbacks, `'use strict'` inside the IIFE, and section divider comments of the form `// ---------- Name ----------`.
- **Keep the IIFE closed.** New globals should not leak onto `window`. Add new state inside the closure.
- **Persistence keys** use the `skyfighter.` prefix. Wrap any new localStorage access so it tolerates missing or corrupt values (the current code uses `Number(...) || 0` and `=== '1'` comparisons).
- **Audio** must go through the existing `sfx` / `beep` / `noiseBurst` helpers and respect `muted`. Call `ensureAudio()` from user-gesture handlers only (browsers block audio contexts otherwise).
- **Performance**: the loop runs every animation frame. Avoid allocating per-frame objects in hot paths beyond what the existing code already does, and respect `quality` (the adaptive level) when adding expensive effects.
- **Accessibility**: announcements for screen readers go through `announce()` and the `#srLive` region. New on-screen effects that flash or shake should check `reducedMotion`.
- **Touch and keyboard parity**: any new player action should be reachable from both keyboard and touch controls.

## Verifying changes

There is no automated test suite or linter. To verify a change:

1. Open `index.html` in a browser, or serve the repo with a static server (e.g. `python3 -m http.server`).
2. Check the browser console for errors. Syntax errors in the single script stop the whole game, so load the page after every edit.
3. Exercise the affected path: start a game, try each difficulty, change stages (18 kills), trigger a boss, use a bomb, pause/resume, and lose all lives to reach the game-over overlay and confirm best-score persistence.
4. For layout or input changes, check at a desktop size and a narrow/touch viewport (the canvas is a fixed 480×720 logical size scaled by `resize()`).

Headless browser checks (Playwright with the pre-installed Chromium) are a good fit for steps 2–3 when a visual or behavioral check is needed.

## Git

- Development branch for this work: `claude/gifted-tesla-tovm1j`. Commit and push there; do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.
- Commit messages in this repo are short, imperative summaries (e.g. "Add Sky Fighter: Raiden-style vertical shoot-em-up game").

## Things to avoid

- Do not split `index.html` into modules or add a bundler without being asked.
- Do not change the logical canvas size (480×720) or the difficulty tuning constants without a reason tied to the request; they are gameplay-tuned.
- Do not remove the `prefers-reduced-motion` handling or the `aria-live` announcements.
- Do not commit local scratch files (screenshots, Playwright traces) to the repository.
