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
```

Parsed fields:

- `title` → defaults to `"Untitled Post"` if omitted
- `description` → defaults to an empty string
- `date` → shown as a small date label on the card
- `tags` → a comma-separated list; each one becomes its own `.tag` badge

If no frontmatter block (`--- ... ---`) is found, the entire file content is treated as the body (content) and metadata is left empty.

### Card and modal behavior

- The blog card on the grid shows the date, title, description, and tags.
- Clicking the card (or pressing `Enter`/`Space` on it via keyboard) converts the Markdown to HTML using `marked`, sanitizes it with `sanitizeHtml()`, and opens it in a modal (`#blog-modal`).
- The modal closes by clicking the overlay background or the close button.
- If a `getPostMeta()` request fails (404, etc.), that post is silently dropped from the list (`filter(Boolean)`) — it doesn't break the whole blog card.
- Multiple `blog` cards can exist on the same page; each is isolated with a unique `data-blog-id` based on `crypto.randomUUID()` (when supported).

### Markdown render errors

If `marked.parse()` throws, Wall falls back to HTML-escaping the raw text and converting double line breaks into `<p>` tags (so the page never breaks).

---

## Security: HTML Escaping & Sanitization

Every component runs user-supplied data (from `config.yaml` or Markdown) through the helpers in `src/scripts/core/html.js` before injecting it into HTML:

| Function | Purpose |
|---|---|
| `escapeHtml(value)` | Escapes `&`, `<`, `>`, `"`, `'` into HTML entities |
| `escapeAttribute(value)` | Same as `escapeHtml` (used for attribute values) |
| `escapeCssUrl(value)` | Escapes quotes/backslashes/line breaks for values placed inside `url(...)` |
| `safeUrl(value, fallback="#")` | Blocks empty values and `javascript:`/`data:`-scheme URLs, returning `fallback` if unsafe |
| `sanitizeHtml(html)` | Used only for blog Markdown output: strips `script`, `iframe`, `object`, `embed`, `link`, `meta` tags; removes all `on*` event attributes; strips `javascript:`/`data:` values from `href`/`src` |

This gives basic XSS / link-injection protection for content coming from `config.yaml` or blog Markdown files. However, the sanitization is scoped (only the listed tags/attributes are filtered), so content sources should still be trusted.

---

## Runtime & Asset URL Resolution

`resolvePackageUrl(path)` (`core/runtime.js`) converts relative paths — like `profile.avatar` or an `image` card's `image` field — into absolute URLs, resolved against the package's base URL:

- If `path` is empty, is already an external URL (starts with a scheme like `http:`, `https:`, or `//...`), or starts with `#`, it's returned **as-is**.
- Otherwise it's resolved via `new URL(path, packageBaseUrl)`.

`packageBaseUrl` is computed automatically at runtime by the `main.js` loader:

- If the script is loaded from a `.../assets/scripts/main.js` path (a built distribution), the base is taken two levels up.
- Otherwise (CDN/source usage), it's taken one level up.

This lets relative asset paths (like `docs/images/logo.png`) resolve correctly whether loaded via CDN (`<script src=".../public/main.js">`) or from a local build output. `window.__WALL_PACKAGE_BASE_URL__` can also be set manually if needed — `app.js` checks for it at startup and applies it via `setPackageBaseUrl()`.