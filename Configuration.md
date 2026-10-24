## Configuration Reference

A Wall site is configured through `config.yaml` located alongside your `index.html`. It consists of root keys: `profile`, `main`, optional `theme`, `lang`, and `footer`.

---

### Root Configuration Options

| Key | Type | Description |
|---|---|---|
| `profile` | Object | Personal and site branding info (used primarily in the `hero` card). |
| `main` | Array | **Required.** The ordered list of cards rendered in the Bento Grid. |
| `theme` | Object | Custom CSS token values for single or light/dark themes. |
| `lang` | String | Sets the `lang` attribute on `<html>` (e.g. `en`, `tr`). |
| `footer` | Object | Footer settings (e.g., `enabled: false` to hide). |

---

### `profile`

Defines author identity for the `hero` card:

```yaml
profile:
    name: Arda Akpınar
    title: Software Developer & Designer
    description: One or two sentences summarizing who you are.
    avatar: images/logo.svg          # Relative path or external URL. Generates placeholder letter if omitted.
    socials:
        - name: github               # Boxicons brand name (used for bxl bx-{name})
          label: GitHub              # Optional visible label (defaults to name)
          url: https://github.com/aardaakpinar
```

#### Social Links

Each item under `socials`:
- `name`: Matches Boxicons logo name (e.g. `github`, `twitter`, `linkedin`, `instagram`, `discord`).
- `label`: Optional text shown next to the icon.
- `url`: Destination URL.

---

### `main` (Card List)

An ordered array of card objects. Order in YAML determines placement order in the grid:

```yaml
main:
    - type: hero

    - type: image
      image: https://picsum.photos/600
      alt: Preview description
      cols: 2
      rows: 2

    - type: links
      title: Project links
      cols: 4
      items:
          - name: Documentation
            icon: bx-book
            url: https://github.com/aardaakpinar/wall/wiki
          - name: Repository
            icon: bxl bx-github
            url: https://github.com/aardaakpinar/wall

    - type: title
      text: Featured Projects

    - type: projects
      items:
          - name: Wall Engine
            description: YAML-driven Bento Grid portfolio.
            tags: [vanilla-js, css-grid]
            url: https://github.com/aardaakpinar/wall

    - type: title
      text: Blog

    - type: blog
      items:
          - url: posts/get-started
          - url: posts/why-wall
          - url: posts/blog
```

If an unknown card `type` is specified, Wall logs `Unknown card type: <type>` to console and skips it without interrupting the rest of the page.

---

### Card Types

#### 1. `hero`
Displays avatar, title, name, description, and socials from `profile`:
```yaml
- type: hero
```
*Supports grid span attributes (`cols`, `rows`).*

#### 2. `links`
A card displaying a list of external or internal resource links:
```yaml
- type: links
  title: Quick Links                 # Optional (defaults to "Links")
  cols: 4                            # Grid width (1-4)
  items:
      - name: GitHub
        icon: bxl bx-github          # Boxicons icon class (defaults to "bx-link")
        url: https://github.com/you
```

#### 3. `projects`
A collection of project cards with optional descriptions and tag badges:
```yaml
- type: projects
  items:
      - name: Project Name
        description: Short overview of the project.
        tags: [Open Source, JavaScript]
        url: https://github.com/you/repo
```
*Each project item in `items` also supports individual `cols` / `rows` spans.*

#### 4. `image`
Full-bleed image card with optional overlay text and hyperlink:
```yaml
- type: image
  image: images/screenshot.png      # Relative path or external URL
  alt: Project Screenshot            # Optional caption overlay
  url: https://example.com          # Optional link target
  cols: 2
  rows: 2
```
*Relative paths are resolved relative to your host page URL.*

#### 5. `title`
Divider header separating sections in the Bento Grid:
```yaml
- type: title
  text: Latest Articles
```

#### 6. `blog`
Loads Markdown articles and displays them as interactive cards that open in a reading modal:
```yaml
- type: blog
  cols: 2                            # Default column span (defaults to 2)
  items:
      - url: posts/get-started       # Path without ".md" (resolved relative to page)
      - url: posts/why-wall
```
*Special layout rule: When exactly 3 posts exist and no explicit `cols`/`rows` is defined on the card, the first post automatically becomes a featured card spanning 2 rows tall.*

---

### Grid Span System

Wall's layout uses a responsive Bento Grid (1 column on mobile, 2 columns on tablet `>= 640px`, 4 columns on desktop `>= 1024px`).

Any card can specify column or row spanning using flexible aliases:

| Dimension | Accepted Property Names | Valid Values |
|---|---|---|
| **Columns** | `cols`, `colSpan`, `columns` | Integer `1` to `4` (values > 4 clamped to 4) |
| **Rows** | `rows`, `rowSpan`, `span` | Integer `1` to `4` (values > 4 clamped to 4) |

Example:
```yaml
- type: image
  image: images/banner.jpg
  cols: 4
  rows: 2
```

---

### Theming

Wall provides CSS custom property tokens configured in `src/styles/base.css`:

```css
--background, --foreground, --card, --card-foreground,
--primary, --primary-foreground, --muted, --muted-foreground,
--border, --radius
```

#### Single Scheme Theme
```yaml
theme:
    primary: "#ff5722"
    radius: "12px"
```

#### Dual Scheme (Light & Dark Mode)
```yaml
theme:
    light:
        background: "#fafafa"
        foreground: "#18181b"
        primary: "#7c3aed"
    dark:
        background: "#0f0f0f"
        foreground: "#fafafa"
        primary: "#a78bfa"
```
When `light` and/or `dark` are specified, Wall automatically listens to the browser's `prefers-color-scheme` media query and updates styles dynamically without page reload.

---

### `footer`

```yaml
footer:
    enabled: true                    # Set to false to omit the footer
```
The footer defaults to enabled (`Built with Wall`). Set `footer: { enabled: false }` to disable.
