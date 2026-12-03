# DOOM Web Edition

This fork builds the existing Chocolate Doom WebAssembly port and publishes it as a browser-based site using GitHub Actions and GitHub Pages.

## Play online

After the **Build and deploy Doom Web** workflow completes successfully, open:

**https://kevinonil.github.io/doom-wasm/**

On the page, choose a legally obtained shareware `DOOM1.WAD` file and press **Start game**. The WAD is read locally by your browser; the workflow does not download, commit, or redistribute game data.

## Controls

- Arrow keys: move and turn
- Ctrl: fire
- Space: use / open
- Shift: run
- Esc: menu
- Touchscreen: use the on-screen controls
- Fullscreen: use the Fullscreen button

## Build and deployment

Every push to `main`, and every manual run from **Actions → Build and deploy Doom Web → Run workflow**, does the following:

1. Uses the Emscripten SDK in a pinned container.
2. Installs the Autotools build dependencies.
3. Configures and compiles the existing C source into JavaScript and WebAssembly.
4. Packages the browser page and generated runtime files.
5. Deploys the static site to GitHub Pages.

No local compiler or game installation is required to build or play; GitHub Actions performs the compilation.

## Important notes

- The original port's WebSockets multiplayer integration is not a standalone server. GitHub Pages hosts static files only and cannot host the WebSocket game server. This deployment is intended for local single-player play in the browser.
- The repository does not include `DOOM1.WAD`. You must provide your own legally obtained WAD file in the browser. It is not uploaded to the repository or to this website.
- If Pages deployment is blocked, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**.
- The first build can take several minutes. Check the workflow logs if it fails.

## License

The source port remains distributed under the GNU GPL v2. See [COPYING](COPYING) and the original project for license details.
