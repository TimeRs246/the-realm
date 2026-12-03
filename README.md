# The Realm — Prototype 0.1

A small browser-based 3D fantasy-world prototype.

## Run it locally
Because the game loads Three.js as an ES module, open it through a local web server rather than double-clicking `index.html`.

One easy option:
1. Install Visual Studio Code.
2. Open this folder in VS Code.
3. Install the "Live Server" extension.
4. Right-click `index.html` and choose **Open with Live Server**.

You can also publish the files with GitHub Pages.

## Publish with GitHub Pages
1. Create a public repository named `the-realm`.
2. Upload `index.html` and `README.md` to the repository root (not the ZIP file).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/(root)`, then Save.
6. Wait for GitHub to provide the website URL.

## Controls
- WASD or arrow keys: move
- Click the ground: walk to that location

## Current prototype limitations
- Login screen is a visual prototype. Real accounts and password authentication are not implemented.
- Guest play runs locally in the browser. There is no multiplayer or server-side character saving yet.
- An internet connection is required to load Three.js from jsDelivr.
- This is an early prototype, not a complete MMORPG.
