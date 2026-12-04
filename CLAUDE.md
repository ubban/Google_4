# CLAUDE.md

Guidance for working in this repository.

## Project overview

Google_4 is a small, dependency-free browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up. The whole game is a single static file, `index.html` (inline CSS and one inline `<script>`). `README.md` is a placeholder.

There is no build step, package manager, test suite, or linter configured. Nothing needs installing.

## Repository layout

- `index.html` — the complete game: markup, styles, and game logic.
- `README.md` — placeholder, currently has no project documentation.
- `CLAUDE.md` — this file.

## Running and checking changes

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests. Verify changes by playing the game in a browser, including the touch controls if you touched input or layout.
- Check at phone width as well as desktop. The layout uses `viewport-fit=cover` and safe-area insets.

## Code structure inside `index.html`

- **Styles** (`<style>`, roughly lines 10–360): CSS custom colors are set on `:root`. `body.reduced-motion` disables animations, including the stage banner.
- **Markup** (roughly lines 360–420): canvas `#gameCanvas`, HUD elements (`#hud`, `#hearts`, `#bombs`, `#weaponLvl`, `#stageBanner`, `#bossBarWrap`), overlay/start screen, difficulty buttons (`.diffBtn`), and touch controls (`#touchControls`, `#moveZone`, `#fireBtn`, `#bombBtn`).
- **Script** (one IIFE, roughly lines 422–1668), in order:
  - Element references and `STORAGE_*` keys.
  - Adaptive quality (`trackPerf`): samples frame time and lowers or raises a `quality` level (0 full, 1 medium, 2 low).
  - Config constants: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (one per stage, cycled), `ENEMY_TYPES`, `BOSSES` (cycled).
  - Audio: a lazily created `AudioContext` (`ensureAudio`), with `beep` and `noiseBurst` helpers and a `sfx` object. Sound is muted by a stored preference.
  - Input: keyboard handlers, a virtual joystick, touch and mouse fire/bomb buttons, and canvas pointer tracking.
  - Game state and logic: `resetGame`, `update(dt)`, spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), weapons (`fireWeapon`, `applyPowerUp`), boss attack patterns (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`), `killBoss`, `loseLife`, `endGame`, and `togglePause`.
  - Rendering: `draw()` and its helpers (`drawPlane`, `drawBossShip`, `drawClouds`).
  - Main loop: `loop(now)` clamps `dt` to 50 ms, then calls `update` and `draw` while the game is running and not paused.

## Game rules and tuning

- **Difficulty** (`easy` / `normal` / `hard`) sets spawn rate, enemy speed, enemy fire chance, starting lives and bombs, and a boss HP multiplier.
- **Stages**: each stage ends after `KILLS_PER_STAGE` (18) kills and then spawns a boss. Boss HP scales with stage number. Stage themes and boss designs cycle with the stage number.
- **Weapons**: `vulcan` and `laser`, toggled by a power-up. Fire delay is 0.15 s for vulcan and 0.1 s for laser.
- **Score**: kills build a combo chain (`addScore`). The multiplier rises every 5 kills, up to 10×, and resets (`breakChain`) after 2.2 s without a kill. Best score persists in `localStorage`.

## Controls

- Keyboard: arrow keys or WASD to move, Space to fire, X or Shift for a smart bomb, P or Escape to pause.
- Touch: virtual joystick on the left, fire and bomb buttons on the right. Touch controls appear only on touch-capable devices.
- Mouse: pointer movement on the canvas steers the ship, and mouse-down fires.

## Persistence (`localStorage`)

| Key | Meaning |
| --- | --- |
| `skyfighter.bestScore` | Best score |
| `skyfighter.muted` | `'1'` when sound is muted |
| `skyfighter.difficulty` | Selected difficulty name |
| `skyfighter.reducedMotion` | `'1'` / `'0'` override; if unset, follows `prefers-reduced-motion` |

Keep these key names stable, because they are how players' saved settings survive updates.

## Conventions

- Keep the game self-contained in `index.html`. Do not add a build step, framework, or external dependency unless the user asks for one.
- Use the existing naming style: `camelCase` for functions and variables, `UPPER_CASE` for constants.
- Keep accessibility hooks working. Announcements go through `announce()` and the `#srLive` live region, and reduced-motion behavior is controlled by `body.reduced-motion`.
- Keep new UI usable with keyboard and touch, not only mouse.
- Do not commit generated files or local editor settings.

## Git

- Develop on the branch the session names (currently `claude/gifted-tesla-0opykg`). Do not push to other branches without permission.
- Do not open a pull request unless the user asks for one.
