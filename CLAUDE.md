# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, self-contained browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up. Switch weapons, drop smart bombs, and take down stage bosses.

- The entire game lives in **`index.html`** (one file: inline `<style>`, markup, and one inline `<script>`).
- `README.md` is a stub with only a title.
- There is no package manager, build step, bundler, test suite, linter, or CI configuration. Do not invent commands for these; if you add tooling, document it here.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static file server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/index.html
```

Verify changes by playing them in a real browser, not only by reading the code. Check at least:

- Desktop: mouse steering and click-to-fire, arrow/WASD movement, Space fire, X or Shift bomb, P/Esc pause.
- Mobile/touch layout: left-side drag to fly, FIRE and BOMB buttons. The canvas is scaled to fit, so check narrow viewports.
- Difficulty selection (Easy / Normal / Hard), game over, and restart.
- Audio still works after the first user gesture, and the mute toggle works.

## Code layout (`index.html`)

Sections of the inline script are marked with `// ---------- Name ----------` comments. Key areas, in rough file order:

| Area | What it holds |
| --- | --- |
| Storage keys | `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` (`skyfighter.*` in `localStorage`) |
| Adaptive performance | `trackPerf(dt)` |
| Config tables | `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES` |
| Audio | `ensureAudio`, `beep`, `noiseBurst`, `panFor`, `EXPLODE_SFX` (Web Audio) |
| HUD / effects | `renderHearts`, `renderBombs`, `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake` |
| Layout | `BASE_W = 480`, `BASE_H = 720`, `resize()` (logical canvas size scaled to the viewport) |
| Input | `keys` map, keyboard handlers, joystick and touch handling, `canvasPointFromEvent` |
| Game state | `resetGame`, `update(dt)`, `applyPowerUp`, `useBomb`, `fireWeapon`, `addScore` / `breakChain` (kill-chain multiplier) |
| Enemies and bosses | `spawnEnemy`, `spawnBoss`, `BOSS_PATTERNS` and `fire*` pattern helpers, `updateBoss`, `killBoss` |
| Rendering | `drawPlane`, `drawBossShip`, `drawClouds`, `draw()` |
| Main loop | `loop(now)` (requestAnimationFrame) |

When changing game balance, prefer editing the config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) over hard-coding numbers in logic.

## Conventions

- **Keep it a single file** unless the user asks for a restructure. Do not add a bundler, framework, or external dependencies without explicit approval; the game is deliberately dependency-free.
- Match the existing style: plain modern JavaScript, `const`/`let`, semicolons, 2-space indentation, and section divider comments as above.
- Game loop uses delta time (`dt`). Keep new per-frame logic frame-rate independent.
- Persisted player settings use `localStorage` with the `skyfighter.` prefix. Wrap new storage access so the game still works when storage is unavailable (private mode, blocked site data).
- Respect the reduced-motion setting: effects that shake, flash, or pulse should be gated on `reducedMotion`.
- Keep the mobile experience working. Any new control needs a touch path as well as a keyboard/mouse path, and the `controlsHint` text should be updated when controls change.
- Do not add external network calls, analytics, or third-party assets without explicit approval.

## Git workflow

- Develop on the branch designated for this session (currently `claude/gifted-tesla-d7luzx`). Do not push to other branches without permission.
- Commit with clear, imperative messages. The existing history uses short summaries followed by a bulleted body for larger changes.
- Do not open a pull request unless explicitly asked.
