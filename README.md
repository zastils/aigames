# AIGames

**One click. No install. No internet. No GPU. Any hardware.**

A collection of tiny **single-file HTML5 games** with a retro CRT look. Every game is one `.html` file — no build, no downloads, no accounts, no tracking. High scores are saved locally in your browser (`localStorage`). Works in any browser on phone, PC, or old laptop, **offline**.

▶ **Play the menu:** open [`index.html`](index.html) in any browser, or visit **[itch.io/zastil/aigames](https://zastil.itch.io/aigames)**.
🎨 **Cards/List** toggle (top-right), games sorted A–Z. ☰ **MENU** on every game returns to the list. ☕ [Buy me a coffee](https://buymeacoffee.com/zastil).

---

## Games (16)

| Game | File | Type |
|---|---|---|
| Asteroids | `asteroids.html` | Arcade |
| Breakout | `breakout.html` | Arcade |
| Flappy | `flappy.html` | Arcade |
| Frogger | `frogger.html` | Arcade |
| Match-3 | `match3.html` | Puzzle |
| Memory match | `memory.html` | Puzzle |
| Minesweeper | `minesweeper.html` | Puzzle |
| Pac-Man | `pacman.html` | Arcade |
| Pong | `pong.html` | Arcade (2P) |
| Snake | `snake.html` | Arcade |
| Sokoban | `sokoban.html` | Puzzle |
| Solitaire (Klondike) | `solitaire.html` | Cards |
| Space Invaders | `invaders.html` | Arcade |
| Sudoku | `sudoku.html` | Puzzle |
| Tetris | `tetris.html` | Arcade |
| Tron | `tron.html` | Arcade (2P) |

### Highlights
- **Solitaire:** real-card look, drag whole runs (pointer-based) or click-click, any-ace foundations, undo + auto-complete, win animation + restart.
- **Sudoku:** unique generated puzzles, easy/medium/hard, conflicts, undo, **hints (10/5/3)**.
- **Sokoban:** 30 verified-solvable levels, undo.
- **Frogger:** retro cars/trucks/logs, frog, middle HUD, level-up + death countdowns, restart.
- **Flappy:** sky + clouds + sun + hills, splash game-over.

---

## Run / host

**Local:** double-click `index.html`. Or serve the folder:
```bash
python3 -m http.server -d . 8000     # http://localhost:8000
```
**Any static host:** GitHub Pages / Cloudflare Pages / Netlify / Vercel / Neocities — deploy this folder (no build).
**itch.io:** upload a zip of this folder as **HTML** + "play in browser" (`.itch.toml` included); `butler push`.

No build step. No npm. No external assets, fonts, or network at runtime.

## Structure
```
index.html        # menu (alphabetical; cards/list toggle)
*.html            # one self-contained game each
.itch.toml        # itch HTML5 config
logo.png/.svg     # itch logo        cover.png/.svg  # itch 1600×400 cover
aigames-itch.zip  # built itch bundle (not in repo)
```

## Source & license
**License:** MIT (or your choice). Retro clones (e.g. "Space Invaders"/"Pac-Man"/"Solitaire") are original implementations, not the trademarked originals.

**Support:** [Buy me a coffee](https://buymeacoffee.com/zastil).
