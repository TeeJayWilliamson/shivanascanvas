# Walk-in Gallery

A first-person 3D art gallery (three.js). Move with WASD / arrow keys, click to look around, Esc to release the mouse. On touch: left thumb moves, right thumb looks.

## Deploy on GitHub Pages
1. Create a new GitHub repo and upload everything in this folder (keep `index.html` at the top level and the `images` folder next to it).
2. Repo **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
3. After a minute the site is live at `https://<your-username>.github.io/<repo-name>/`.

## Changing the art
Pictures live in `images/`. Pairs are `sketch-01…09.jpg` (left) and `still-01…09.jpg` (right). Replace a file with the same name to swap a piece. Titles are the `TITLES` list in `index.html`.

Note: opening `index.html` directly from disk won't load the images (browser security). Use GitHub Pages or a local server such as `python3 -m http.server`.
