SOL'S RNG COMPENDIUM + INSTALLABLE OFFLINE TETRIS

FILES
- index.html: guide website (upload this at repository root)
- tetris/: installable Tetris mini-app
  - index.html
  - manifest.webmanifest
  - sw.js
  - icon.svg

PUBLISH
1. Extract this ZIP.
2. Upload the guide file as index.html in your GitHub Pages repository root.
3. Upload the entire tetris folder beside index.html. Keep its name exactly "tetris".
4. Enable GitHub Pages for the main branch and /(root).
5. Open the guide's Tetris link. Visit the game once while online.
6. If the browser offers an Install app button, click it. If not, use the browser menu's Install app / Add to Home Screen option.
7. The first online visit caches the game. It can then open offline from the installed app.

IMPORTANT
- PWAs require HTTPS (GitHub Pages provides HTTPS) or localhost. They do not install from a file:// opened HTML file.
- Offline play works after the first successful online visit and cache setup.
- Tetris is self-contained and does not need an AI service or external assets.
- The guide's checklists remain saved locally per browser/device.
