# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` holds **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single self-contained HTML5 canvas page.

- `index.html` — the entire game: inline CSS (`<style>`), markup, and one IIFE in a `<script>` block. No build step, no dependencies, no bundler.
- `README.md` — placeholder; contains only the project name.

There is no test suite, linter, or package manifest. Verify changes by opening `index.html` in a browser (or with the `run` skill / Playwright).

## Layout of `index.html`

| Region | Approx. lines | Contents |
|---|---|---|
| `<head>` / `<style>` | 1–361 | Meta tags, theme colour, favicon (inline SVG), all CSS (HUD pills, overlay card, touch controls, reduced-motion styles) |
| Markup | 362–421 | `#container` with `#gameCanvas`, HUD (`#score`, `#best`, `#mult`, `#weaponName`/`#weaponLvl`, `#hearts`, `#bombs`), boss bar, `#topBar` buttons, `#touchControls`, `#overlay` (title card, difficulty buttons, `#startBtn`) |
| Script | 422–end | Single IIFE. Sections, in order: DOM refs → storage keys → `announce` (screen-reader live region) → adaptive quality (`trackPerf`) → config tables → audio (`ensureAudio`, `beep`, `noiseBurst`) → HUD helpers → resize / input (keyboard, mouse, joystick, touch) → `resetGame` → drawing (`drawPlane`, `drawBossShip`) → spawning and update loop (`update`) → weapons and bombs → power-ups → boss patterns (`BOSS_PATTERNS`, `updateBoss`, `killBoss`) → main `loop(now)` → start button wiring |

### Key constants (all inside the IIFE)

- `DIFFICULTIES` — `easy` / `normal` / `hard`: spawn rate, enemy speed, enemy shoot chance, starting lives, starting bombs, boss HP multiplier.
- `KILLS_PER_STAGE` — kills needed to advance a stage (18).
- `THEMES` — six sky palettes, cycled per stage.
- `ENEMY_TYPES` — `grunt`, `interceptor` (weaving), `tank` (4 HP, appears from stage 2).
- `BOSSES` — six bosses (VANGUARD → TITAN), each with a palette and `hpMul`.
- `BASE_W = 480`, `BASE_H = 720` — logical play-field size; the canvas is scaled to fit.

### Persistence

`localStorage` keys (all prefixed `skyfighter.`): `bestScore`, `muted`, `difficulty`, `reducedMotion`. Reduced motion defaults to the `prefers-reduced-motion` media query until the user toggles it.

## Controls

- **Keyboard:** arrows / WASD move, Space fire, X or Shift bomb, P or Esc pause.
- **Mouse:** move to steer, click to fire.
- **Touch:** drag in the left zone to fly (virtual joystick), tap FIRE, tap BOMB.

Keyboard handling is in `window` `keydown` / `keyup` listeners and writes to a `keys[e.code]` map. Space's default is prevented so the page does not scroll.

## Conventions

- **Keep it one file.** The project is deliberately a single `index.html`. Do not add a bundler, package.json, or split files unless the user asks.
- **Stay inside the IIFE.** New code should live in the existing script block. Avoid polluting `window`.
- **Plain JavaScript, ES2017+ style** (`const`/`let`, arrow functions, template literals). Match the existing 2-space indentation and single quotes.
- **Use the existing helpers.** Route sound through `beep` / `noiseBurst`, announcements through `announce`, and HUD updates through the `render*` / `flash*` helpers rather than touching the DOM ad hoc.
- **Respect reduced motion.** Any new screen shake, flash, or pulse must honour the `reducedMotion` flag, as `screenShake` and `flashHit` already do.
- **Respect the adaptive quality level.** Expensive effects should check `quality` (0 full, 1 medium, 2 low) so the frame-time governor keeps working.
- **Mobile first.** Keep touch targets large and avoid hover-only interactions. `touch-action: none` is set on the body; keep it that way.

## Working in this repo

- Default development branch for Claude Code sessions: `claude/gifted-tesla-htq2wz`.
- Commit history is short (`Initial commit`, then the Sky Fighter feature commit). Write clear, imperative commit messages that describe the gameplay or code change.
- Do not create pull requests unless the user asks.
- Open PRs are tracked on GitHub, not in this file, so this document describes the code as it is on the default branch. Check the PR list before assuming a feature is absent.

## Verifying changes

1. Open `index.html` directly in a browser, or serve the directory with any static server.
2. Start a game, then check: movement, firing, a weapon power-up, a bomb, a stage transition, a boss fight, game over, and the best-score update.
3. Test at least one mobile viewport with touch controls visible.
4. Toggle mute, reduced motion, and difficulty to confirm they persist across a reload.
