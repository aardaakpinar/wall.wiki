## Blog System

The `blog` component turns standard Markdown files into Bento Grid preview cards and an integrated reading modal overlay.

In `config.yaml`, provide an array of item paths pointing to markdown files:

```yaml
- type: blog
  cols: 2
  items:
      - url: posts/get-started        # Fetches "posts/get-started.md"
      - url: posts/why-wall
      - url: posts/blog
```

> Note: Do not include the `.md` extension in the `url` property; it is automatically appended when fetching the content.

---

### Frontmatter Format

Each post should start with an optional YAML frontmatter header between `---` fences:

```markdown
---
title: Getting Started with Wall
description: Learn how to set up your Bento Grid portfolio in less than 5 minutes.
date: 2026-10-24
tags: tutorial, quickstart, setup
---

# Getting Started

Welcome to your new portfolio...
```

#### Metadata Fields

| Field | Fallback / Default | Description |
|---|---|---|
| `title` | `"Untitled Post"` | Main heading of the post card and modal. |
| `description` | `""` | Brief summary shown on the preview card (justified text). |
| `date` | `""` | Publication date string displayed in the card and header meta. |
| `tags` | `[]` | Comma-separated list of tags rendered as `.tag` badges. |

*If frontmatter is omitted, the entire file content is treated as Markdown body.*

---

### Card Behavior & Featured Layout

- **Reading Time:** Wall automatically estimates reading time based on total word count (~200 words per minute) and displays it on the card (e.g. `2 min read`).
- **Featured 3-Post Layout:** When a `blog` card has exactly 3 items and no explicit column/row override, the first post automatically becomes a featured card spanning 2 rows tall.
- **Resilience:** If an individual post fails to fetch (e.g. 404 or network issue), it is safely omitted without breaking the rest of the cards on the grid.

---

### Reading Panel (Modal)

When a visitor clicks a blog card or presses `Enter`/`Space` while focused on it:

1. The reading panel opens as a full-page accessible overlay (`#blog-modal`).
2. Post Markdown is parsed into HTML using Wall's built-in parser and passed through `sanitizeHtml()`.
3. If the Markdown body already begins with an `# H1` heading, Wall avoids duplicating the title; otherwise, it inserts an `<h1>` from the post metadata.
4. Body scrolling on `document.body` is locked while the reader is active.
5. **Accessibility & Keyboard Navigation:**
   - Focus is automatically placed on the close button (`&times;`).
   - The focus is trapped inside the modal during `Tab` / `Shift+Tab`.
   - Pressing `Escape` or clicking the overlay background smoothly closes the modal and returns focus back to the triggering card.

---

### Markdown & Security Details

Wall includes built-in Markdown rendering and security sanitization in `src/core/markdown.js` and `src/core/html.js`:

#### Built-in Markdown Engine
- Headings (`#` through `######`)
- Paragraphs & line breaks
- Blockquotes (`>`)
- Unordered (`-`, `*`, `+`) and ordered (`1.`) lists
- Fenced code blocks with language tagging (\`\`\`js ...)
- Inline code (\`code\`), bold (`**` or `__`), italic (`*` or `_`), strikethrough (`~~`)
- Safe links and images (`[text](url)` and `![alt](url)`)
- Horizontal rules (`---`, `***`, `___`)

#### HTML Escaping & Sanitization
Every component ensures all dynamic input is escaped:
- `escapeHtml(value)` escapes `&`, `<`, `>`, `"`, `'`.
- `safeUrl(url)` blocks dangerous URI schemes like `javascript:` and `data:`.
- `sanitizeHtml(html)` strips potentially hazardous tags (`<script>`, `<iframe>`, `<object>`, `<embed>`, `<link>`, `<meta>`) and removes all inline event handlers (`onclick`, `onload`, etc.) before presenting rendered Markdown content.
