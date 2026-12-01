# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only real content is **Sky Fighter**, a
Raiden-style vertical shoot-'em-up that runs as a single-page HTML5 canvas app.

- `index.html` — the entire game: inline `<style>`, markup, and one inline `<script>`
  (~1,670 lines). No build step, no bundler, no dependencies.
- `README.md` — a bare title. It has no setup or usage instructions yet.

There is no `package.json`, test suite, linter, or CI configuration in the repo.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, e.g.:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

Nothing needs to be installed.

## Architecture of `index.html`

Everything is plain JavaScript in one inline `<script>` block (no modules). Key pieces:

- **Config tables** near the top of the script:
  - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rates, enemy speed, shoot chance,
    starting lives and bombs, boss HP multiplier.
  - `KILLS_PER_STAGE` (currently 18) controls stage progression.
  - `THEMES` — six sky palettes, one per stage, cycled through.
- **Persistence** uses `localStorage` with keys prefixed `skyfighter.`:
  `bestScore`, `muted`, `difficulty`, `reducedMotion`. Every access should tolerate
  storage being unavailable (private mode, blocked site data).
- **Game loop** — `requestAnimationFrame`-driven `loop()` → `update()` → `draw()`.
  An adaptive `quality` level lowers effects when frame times are slow (see `trackPerf`).
- **Weapons** — Vulcan and Laser, each with power levels; fire patterns are the
  `fire*` functions (`fireRadial`, `fireSpiralBurst`, `fireHomingSeeded`, etc.).
- **Bosses** — `spawnBoss`, `updateBoss`, `drawBossShip`, `killBoss`.
- **Scoring** — `addScore` with a kill-chain multiplier managed by `breakChain` and
  `showComboPop`.
- **Audio** — Web Audio via `ensureAudio`, `beep`, `noiseBurst`, `panFor`. Audio is
  created lazily on the first user gesture; keep it that way for autoplay policies.
- **Input** — keyboard (`keydown`/`keyup`), mouse/pointer on the canvas, and touch
  joystick plus buttons. Touch controls are shown only on touch devices.

### Keyboard controls

| Key | Action |
| --- | --- |
| Arrow keys / WASD | Move |
| Space | Fire (held) |
| X or Shift | Smart bomb |
| P or Escape | Pause |

## Conventions

- Keep the game in `index.html` unless the user asks for a split. Do not introduce a
  build tool, framework, or package manager without asking.
- Use the existing naming style: camelCase functions and variables, `UPPER_CASE` for
  config constants and storage keys.
- Match the existing visual language (HUD pills, glassmorphic overlay card, dark theme
  with colors set inline in the `<style>` block) when adding UI.
- Preserve mobile behaviour: the layout must work at phone width, `touch-action: none`
  on the game surface, and safe-area insets on the HUD.
- Respect the `reducedMotion` preference when adding screen shake, flashes, or other
  motion effects.

## Testing and verification

No automated tests exist. To verify a change:

1. Load `index.html` in a browser (or via the static server above) and check the browser
   console for errors.
2. Play through at least one stage transition and one boss fight on each difficulty you touched.
3. Check pause/resume, mute, difficulty switching, and best-score persistence after reload.
4. Test touch controls with device emulation when changing input code.

If you add a test harness later, document how to run it here.

## Git

- Development branch for this session: `claude/gifted-tesla-somfr3`. Do not push to other
  branches without explicit permission.
- Commit messages should describe the change in the imperative mood, with a short summary
  line followed by optional bullet points for details.
