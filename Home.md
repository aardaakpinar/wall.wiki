## Architecture Overview

Wall is a framework-free (vanilla JS, ES Modules) system that fetches `config.yaml` at runtime and dynamically builds the DOM from it. The flow is:

1. `main.js` (the loader) determines the package base URL (`__WALL_PACKAGE_BASE_URL__`) from its own script tag's `src`, appends the `public/main.css` stylesheet to `<head>`, and dynamically `import()`s `app.js`.
2. `app.js`'s `init()`:
   - Loads `config.yaml` via `loadConfig()` and parses the YAML into a JS object (`js-yaml`).
   - Applies `applyTheme()` if `config.theme` is present.
   - Requires `config.main`; if missing, logs an error to the console and stops.
   - Builds the `.container > main.bento-grid` DOM skeleton via `createLayout()`.
   - Passes each card in `config.main` to its matching renderer in `cardRenderers`, concatenates the resulting HTML strings, and writes them into `grid.innerHTML`.
   - Appends the footer via `createFooter()` (can be disabled).

The result: **no server is required** — any static file host (GitHub Pages, Netlify, Vercel, etc.) is enough.

## Update Check

`checkUpdates(config)` (`core/update.js`) only runs if `config.wall.version` is set:

1. Fetches the latest GitHub release info from `https://api.github.com/repos/aardaakpinar/wall/releases/latest`.
2. Strips the `v` prefix and compares the current version against the latest one semantically (major.minor.patch, dot-separated parts).
3. If the latest version is newer, logs an informational message to the console (`Wall vX.Y.Z is available: <release_url>`).

This check does not show any UI notification to the user — it only produces a `console.info` log; if the network request fails (`res.ok` is false), it silently aborts.

## Notes / Known Limitations

- If `config.main` is not defined, the page stays blank and only a `"main zorunlu!"` error is logged to the console (no visible error is shown to the user).
- Because the `blog` card fetches content via `fetch()`, it won't work when the page is opened directly with the `file://` protocol (like `config.yaml` itself) — it must be served over HTTP.
- The update check (`update.js`) only logs to the console; there's no UI notification (banner/toast) for available updates.
- The span limit in `cardClass` is hard-capped at 4, and the grid itself tops out at 4 columns on large screens, so `colSpan: 4` effectively means full width in practice.