## Configuration Reference

`config.yaml` has three main sections: `profile`, `main`, and `footer`. It also supports optional `theme` and `wall` keys.

### `profile`

Identity information used in the hero card:

| Field | Type | Description |
|---|---|---|
| `name` | string | Display name (used in the hero title and as the avatar-placeholder letter) |
| `title` | string | Subtitle shown under the name |
| `description` | string | Short description text |
| `avatar` | string (path/URL) | Avatar image; if empty, a placeholder is auto-generated from the first letter of the name |
| `socials` | array | List of social media links |

Each item in the `socials` array:

```yaml
socials:
  - name: github   # also used as the icon name -> bxl bx-github
    url: https://github.com/username
```

> `name` maps directly to the Boxicons `bxl bx-{name}` class, so it must be a valid Boxicons logo name (github, twitter, linkedin, instagram, etc.).

### `main`

An **ordered array of cards** that defines the page's Bento Grid content. Each item must at least include a `type` field. The order of the array determines the render/DOM order (and since the grid uses auto-placement, visual order generally matches this order).

```yaml
main:
  - type: hero
  - type: links
    title: Project Links
    items: [...]
  - type: image
    image: ...
  - type: title
    text: Blog
  - type: blog
    items: [...]
```

If an unknown `type` is given, that card simply isn't rendered and a `Unknown card type: <type>` warning is logged to the console (the page doesn't crash).

### `theme`

See [Theming](#theming).

### `footer`

```yaml
footer:
  enabled: true   # set to false to remove the footer entirely
```

If `enabled` is not specified, the footer is shown by default (only an explicit `false` removes it).

### `wall` (optional — update check)

```yaml
wall:
  version: v1.0.0
```

If this is set, Wall checks the GitHub Releases API for the latest version and logs an info message if a newer version exists (see [Update Check](#update-check)).

---

## Card Types

There are 6 built-in card types registered in the `cardRenderers` map: `hero`, `links`, `projects`, `image`, `title`, `blog`.

### `hero`

Renders the profile info (`profile`); takes no extra fields in `config.yaml`, it renders `profile` data directly.

```yaml
- type: hero
```

If there's no avatar, a placeholder is auto-generated from the first letter of the name. If `profile.socials` is present, a row of social icons is shown below it.

### `links`

A general-purpose list of links.

```yaml
- type: links
  title: Project Links      # optional, defaults to "Links" if omitted
  items:
    - name: Live Demo
      url: https://example.com
      icon: bx bx-link      # optional, defaults to "bx-link" if omitted
```

`icon` expects a full Boxicons class string (e.g. `bx bx-link`, `bxl bx-github`).

### `projects`

A list of project cards (with optional tags).

```yaml
- type: projects
  items:
    - name: Project Name
      description: Short description
      url: https://github.com/username/project
      tags: [JavaScript, CSS]
```

If `url` is omitted, the link falls back to `#`. `tags` is optional; if present, each one is rendered as a separate `.tag` badge.

### `image`

An image card rendered as a background image, with an optional clickable link and alt-text overlay.

```yaml
- type: image
  image: https://picsum.photos/600   # can be a local path or a full URL
  alt: Random Image                  # optional; shown as an overlay if present
  url: https://example.com           # optional; makes the card clickable if present
```

If `image` is a local path (e.g. `docs/images/x.png`), it's resolved relative to the package base URL (see [Runtime](#runtime--asset-url-resolution)).

### `title`

A section title; used as a divider inside the grid — it has no card appearance (no background/border).

```yaml
- type: title
  text: Blog
```

### `blog`

A list of Markdown-based posts; each item points to a `.md` file and opens in a modal when clicked.

```yaml
- type: blog
  items:
    - url: posts/why-wall          # ".md" extension is appended automatically
    - url: posts/customizing-wall
```

See [Blog System](#blog-system) for details.

---

## Grid / Span System

All cards (hero, links, individual project items, image, blog posts) go through the shared `cardClass()` helper, which assigns a common `card` class plus optional span classes.

You can make any card occupy more grid space by adding one of the following fields to its YAML definition:

| Field (any of these can be used) | Effect |
|---|---|
| `rowSpan` / `rows` / `span` | Number of rows the card spans → `row-span-N` class |
| `colSpan` / `cols` / `columns` | Number of columns the card spans → `col-span-N` class |

```yaml
- type: image
  image: docs/images/screenshot.png
  colSpan: 2
  rowSpan: 2
```

Rules:

- The value must be an integer and **at least 1**; invalid, negative, or non-integer values are ignored (no span class is added).
- The maximum span is capped at **4** (`Math.min(span, 4)`) — larger values are clamped to 4.
- The grid switches to 2 columns at the `sm` breakpoint (≥640px) and 4 columns at the `lg` breakpoint (≥1024px); on mobile (<640px) it's a single column, so span classes may have no visual effect there.

---

## Theming

Wall manages all visual variables through CSS custom properties defined on `:root`. The default tokens (`src/styles/base.css`) are:

```css
--background, --foreground, --card, --card-foreground,
--primary, --primary-foreground, --muted, --muted-foreground,
--border, --radius
```

The system automatically switches to dark mode based on the `prefers-color-scheme: dark` media query (a default dark palette is included).

### Customizing via `config.yaml`

**Simple (single-mode) theme:**

```yaml
theme:
  primary: "#ff5722"
  radius: "12px"
```

**Light/dark-mode-specific theme:**

```yaml
theme:
  light:
    background: "#fafafa"
    primary: "#7c3aed"
  dark:
    background: "#0f0f0f"
    primary: "#a78bfa"
```

When either `light` or `dark` is used, Wall listens to the user's system preference (`prefers-color-scheme`) and updates automatically when it changes; it also keeps `document.documentElement.style.colorScheme` in sync. If only `light` or only `dark` is provided, the missing mode falls back to whichever one is available.

> Only the token names listed above are supported (any key not in the map is ignored); tokens without a value keep their CSS defaults.

## Blog System

The `blog` card fetches the `{url}.md` file for each path listed under `items[].url` and parses its frontmatter plus Markdown content.

### Frontmatter format

```markdown
---
title: Post Title
description: Short description
date: 2026-06-02
tags: tag1, tag2, tag3
---