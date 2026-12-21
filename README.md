# Tetris
A simple tetris game using pygame, packaged with [pygbag](https://github.com/pygame-web/pygbag) so it runs in the browser on GitHub Pages.

## Controls
- **Left / Right arrows**: Move piece
- **Up arrow**: Rotate piece
- **Down arrow**: Soft drop

## Structure
- `src/` — Python/Pygame source files (`main.py`, `shapes.py`, `colors.py`, `dimensions.py`, `game_strings.py`, `values.py`)
- `index.html`, `src.apk`, `src.tar.gz`, `favicon.png`, `.nojekyll` — Prebuilt static web bundle for GitHub Pages
- `.github/workflows/pages.yml` — GitHub Actions workflow to rebuild and deploy to GitHub Pages

## Hosting on GitHub Pages
1. Go to **Settings → Pages** in this repository.
2. Under **Build and deployment → Source**, choose either:
   - **GitHub Actions** (recommended — automatically rebuilds from `src/` on every push to `master`), or
   - **Deploy from a branch** → `master` / `/ (root)` (uses the prebuilt `index.html` directly).

## Local development
Run the desktop game (Python 3 + `pygame` or `pygame-ce`):
```bash
python3 src/main.py
```

Rebuild the web bundle:
```bash
pip install pygbag==0.9.3
python3 -m pygbag --build --ume_block 0 --width 800 --height 700 --title "Tetris" --app_name "Tetris" src
cp src/build/web/index.html src/build/web/src.apk src/build/web/src.tar.gz src/build/web/favicon.png .
```

To preview the built site locally, serve the repo root and open `http://127.0.0.1:8000` (avoid `localhost`, because `pygbag` tries to load packages from a local `/cdn/` proxy on `localhost`):
```bash
python3 -m http.server 8000
```
