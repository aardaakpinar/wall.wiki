## Architecture Overview

Wall is a zero-dependency, framework-free (vanilla JS, ES Modules) engine that fetches `config.yaml` at runtime and dynamically builds a responsive Bento Grid DOM.

The lifecycle flow is:

1. **Loader (`src/main.js`):**
   - Injects the core stylesheet (`src/styles/main.css`) into `<head>` (which loads Google Fonts, Boxicons 3.0.8, design tokens, layout, and base card styles).
   - Dynamically imports `src/app.js`.
2. **Bootstrapper (`src/app.js`'s `init()`):**
   - Fetches configuration via `loadConfig()` (`src/core/config.js`). By default it looks for `config.yaml` in the same directory, or a custom file path specified by `<script data-wall-config="custom.yaml">`.
   - Parses the YAML content using a lightweight built-in YAML reader (`src/core/yaml.js`).
   - If `config.theme` is provided, applies CSS custom property overrides via `applyTheme()` (`src/core/theme.js`).
   - If `config.lang` is provided, sets `<html lang="...">`.
   - Validates `config.main`; if missing, logs `config.yaml needs a \`main\` list.` to console and stops execution.
   - Builds the layout container (`.container > main.bento-grid`) via `createLayout()` (`src/core/layout.js`).
   - Concurrently builds card slots via `buildSlot()`:
     - Resolves registered components from `src/core/component.js`.
     - Fetches card data via `component.load(card, ctx)` and stylesheet via `loadStyles(component.styles)` in parallel.
     - Creates `.slot[data-type="..."]`, injects HTML produced by `component.render(card, ctx, data)`, and triggers `component.mount(slot, card, ctx, data)`.
   - Sets `--i` stagger index CSS variable on each card for entrance animations.
   - Injects footer unless `config.footer.enabled` is explicitly set to `false`.

The result: **no server, build step, or bundler required** — simply host your `index.html` and `config.yaml` on any static host (GitHub Pages, Netlify, Vercel, Cloudflare Pages).

---

## Features

- **No Build Step:** Drop in a single `<script>` tag and write YAML.
- **Dynamic Component System:** Built-in modular components (`hero`, `links`, `projects`, `image`, `title`, `blog`). Each component's CSS is only loaded if that card type is used.
- **Reading Panel:** Markdown blog posts open seamlessly in an accessible side overlay panel with reading time estimation and keyboard traps (`Esc` to close).
- **Auto-Theme & Dark Mode:** Responsive to `prefers-color-scheme` with customizable theme tokens in `config.yaml`.
- **Zero External JS Dependencies:** Lightweight native YAML and Markdown parsers built into the core.
- **Extensible:** Create custom components using `defineComponent` and register them in `components/index.js`.

---

## Notes & Technical Considerations

- **HTTP Server Required:** Because `config.yaml` and blog posts (`.md`) are fetched using `fetch()`, opening `index.html` directly via the `file://` protocol will trigger browser CORS / protocol errors. Always serve over HTTP (e.g., `python3 -m http.server 8000` or via GitHub Pages).
- **Mandatory `main` Field:** `config.yaml` must contain a `main` array list of card objects.
- **Span System:** The Bento Grid tops out at 4 columns on desktop (`>= 1024px`) and 2 columns on tablets (`>= 640px`). Maximum `cols` / `rows` span is clamped to 4 (`Math.min(span, 4)`).
