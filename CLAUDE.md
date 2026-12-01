# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a
Raiden-style vertical shoot-'em-up written as a single-page HTML5 canvas game.

- `index.html` — the entire game: markup, CSS, and JavaScript in one file (~1,650 lines).
- `README.md` — minimal placeholder (title only).

There is no framework, bundler, package manager, test suite, linter, or CI config.
Do not invent build or test commands. To verify a change, open `index.html` in a
browser (or serve the directory with any static server) and play it.

## Layout of `index.html`

- **`<head>`**: viewport meta (no user scaling, `viewport-fit=cover` for notched phones),
  theme color, and an inline SVG favicon. Styles are inline in a `<style>` block.
- **Markup**: a `#container` holding `<canvas id="gameCanvas">`, a `#hud` overlay
  (pill-style HUD with heart lives and bomb counters), the title/pause/game-over
  overlay card, and mobile touch controls (drag-left joystick, FIRE and BOMB buttons).
- **Script** (one inline `<script>` at the bottom, starts around line 422):
  - Constants and `STORAGE_*` keys at the top.
  - Audio: Web Audio helpers (`ensureAudio`, `beep`, `noiseBurst`). Sound is synthesized;
    there are no audio asset files.
  - HUD helpers (`renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`).
  - Input: keyboard listeners on `window`, pointer/mouse steering on the canvas, and a
    touch joystick.
  - Game state and loop: `resetGame`, `update(dt)`, `spawnEnemy`, `spawnBoss`,
    `maybeSpawnPowerUp`, and a `loop` driven by `requestAnimationFrame`.
  - Drawing: `drawPlane`, `drawBossShip`, plus particle/explosion helpers.
  - Weapons and bosses: `fireWeapon` (Vulcan/Laser, 3 power levels), `useBomb`, and a
    set of boss bullet patterns (`fireRadial`, `fireAimedSpread`, `fireSpiralBurst`,
    `fireCross`, `fireHomingSeeded`, `fireDoubleRing`, etc.) driven by `updateBoss`.

## Persistence

The game stores per-browser state in `localStorage` under these keys. Changing a key
name resets that setting for existing players, so treat them as a public contract.

| Key | Meaning |
| --- | --- |
| `skyfighter.bestScore` | High score |
| `skyfighter.muted` | Mute flag (`'1'` / `'0'`) |
| `skyfighter.difficulty` | Difficulty name (defaults to `normal`) |
| `skyfighter.reducedMotion` | Reduced-motion flag (`'1'` / `'0'`); defaults from OS preference when unset |

All storage reads and writes should tolerate failure (private browsing, blocked storage).

## Controls (keep the in-game hint in sync)

- Mouse: move to steer, click to fire.
- Arrows / WASD: move. Space: fire. X or Shift: bomb. P or Esc: pause.
- Touch: drag left side to fly, tap FIRE, tap BOMB.

The on-screen hint is the `#controlsHint` paragraph. If you change a binding, update that
text too.

## Conventions

- Keep the game as a single self-contained `index.html` unless the user asks for a split.
  Do not add external network dependencies such as CDNs or remote fonts.
- Keep the visual style consistent with the existing palette (navy/blue sky, `#0b1d3a`
  theme color) and the glassmorphic overlay card.
- Preserve mobile support: the layout must work at phone width, and touch controls must
  keep working alongside keyboard and mouse input.
- Respect the reduced-motion setting when adding screen shake, flashes, or other motion
  effects.
- Game-loop logic is frame-time based (`update(dt)`). New timers and speeds should scale
  with `dt` rather than assuming a fixed frame rate.
- Do not add comments that restate the code. Comment only non-obvious gameplay or
  browser-quirk reasoning.

## Git

- Development branch for this work: `claude/gifted-tesla-ip7d5h`. Push there; do not push
  to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.
- Commit messages should describe the gameplay or code change in the imperative mood,
  matching the existing history (for example, "Add Sky Fighter: ...").

## When updating this file

Keep `CLAUDE.md` accurate to the code. If the project gains a build step, tests, a
second page, or a split into multiple files, update the Layout, Commands, and
Conventions sections in the same change.
