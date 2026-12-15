# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single-page HTML5 canvas game.

- `index.html` is the entire game: markup, CSS (inline `<style>`), and JavaScript (inline `<script>`, wrapped in an IIFE). It is about 1,670 lines.
- `README.md` is a placeholder and contains no project documentation.
- There is no build step, no package manager, no bundler, and no test suite. There is no `package.json`.

## Running the game

Open `index.html` directly in a browser. No server or install is needed. For a quick check with a local server:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Verifying changes

Since there are no automated tests or linters, verify by running the game:

1. Load the page and confirm there are no console errors.
2. Start a game, then check movement, firing, the weapon switch, bombs, pause, and game over.
3. Reach a stage boss (`KILLS_PER_STAGE` kills per stage) to exercise the boss patterns and HP bar.
4. Check the layout at phone width and in landscape. The page uses touch controls and `touch-action: none`.

For visual or interaction checks, a headless Chromium/Playwright run is fine.

## Code layout inside `index.html`

The script is organized by section comments. Keep new code in the matching section:

- **Config constants** near the top: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`.
- **Persistence keys**: `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` (all `skyfighter.*` in `localStorage`).
- **Audio**: `ensureAudio`, `beep`, `noiseBurst`, and the `EXPLODE_SFX` mapping. Audio is created lazily on the first user gesture.
- **Input**: keyboard handlers (`keys[e.code]`), mouse/touch via `canvasPointFromEvent`, and the virtual joystick (`joystickStart/Move/End`).
- **Game state and reset**: `resetGame()`, `endGame()`, `togglePause()`, `loseLife()`.
- **Update** (`update(dt)`): player movement, firing, enemy and boss spawning, collisions, power-ups, and score.
- **Boss logic**: `BOSS_PATTERNS` (bullet pattern functions such as `fireRadial`, `fireCross`, `fireHomingSeeded`), `updateBoss`, `killBoss`.
- **Draw** (`draw()`): planes (`drawPlane`), bosses (`drawBossShip`), clouds, and screen effects.
- **Main loop**: `loop(now)` uses `requestAnimationFrame`, clamps `dt` to 0.05 s, and calls `trackPerf`.

### Controls (for reference when testing)

- Move: arrow keys or WASD. Mouse moves the ship toward the cursor. Touch uses the on-screen joystick.
- Fire: hold Space, hold the mouse button on the canvas, or hold the on-screen fire button.
- Bomb: `X` or Shift.
- Pause: `P` or Escape.

## Game systems to keep consistent

- **Difficulty** (`easy` / `normal` / `hard`) sets spawn rates, enemy speed, enemy shoot chance, starting lives and bombs, and a boss HP multiplier. Changing one value affects all three modes, so review the table as a whole.
- **Weapons**: `vulcan` and `laser`, each with power levels. The laser fires every 0.1 s and vulcan every 0.15 s.
- **Adaptive quality**: `trackPerf` lowers the `quality` level when the average frame time is too slow. Visual effects should respect this level and the reduced-motion setting.
- **Reduced motion**: honors `prefers-reduced-motion` unless the user has set a stored preference. Screen shake and flashes must respect it.
- **Accessibility**: `announce()` writes to a live region for screen readers. Use it for important state changes (stage start, boss arrival, game over).
- **Scores and combos**: kill chains multiply score (`addScore`, `breakChain`). Best score is stored in `localStorage`.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split it. Do not add a build system without asking.
- Use `const`/`let`, plain JavaScript, and no external dependencies. The page has no CDN imports.
- Game logic should use `dt` (seconds) so it stays frame-rate independent.
- Wrap `localStorage` access in try/catch. Storage can be unavailable in private windows or when site data is blocked. Current code calls it directly, so new code should be defensive.
- Keep the visual style consistent: pill-style HUD, glassmorphic overlay card, and the existing color palettes.

## Git

- Develop on the branch assigned for the session. Do not push to `main` directly.
- Commit messages should describe the gameplay or code change in the imperative mood, matching the existing history (for example, "Add Sky Fighter: ...").
- Do not open pull requests unless asked.
