# Technical notes (SSG-profolio)

Companion to `PRD.md`: conventions the static site generator should implement. Update this file when the build behavior changes.

---

## Images in Markdown

### Principles

1. **Raster and static image files live under `content/images/`** — not next to Markdown files and not under `docs/`. See **Layout** below.
2. **Authors write normal Markdown** — `![descriptive alt text](…)` (and optional HTML `<img alt="…" src="…">` if the pipeline supports parsing it). The `src` must point at a file under `content/images/` (after resolution).
3. **The build owns the public URL** — the tool **resolves** each reference, **reads** the file from `content/images/…`, **writes** it into the output directory (optionally after processing), and **rewrites** the HTML to the final site path.

That way you can later add resizing, format conversion, or cache-busting filenames without authors changing how they write prose.

### Layout (required)

All such images belong here:

```text
content/
  images/
    photo.png              ← OK: file directly under images/
    optional-folder/       ← optional nested folder for grouping (e.g. by post slug or topic)
      hero.png
      diagram.svg
```

- **Required base:** `content/images/`
- **Nested folder under `images/`:** optional — use when it helps grouping (e.g. `content/images/my-post-slug/cover.png`); otherwise place files directly in `content/images/`.

Markdown and front matter must **reference** these files with paths the build can resolve (typically **relative to the Markdown file**, e.g. from `content/posts/my-post.md` use `../images/my-post/cover.png`, or from `content/pages/about.md` use `../images/logo.svg`).

### Front matter (`image:`, OG, hero)

Use a path that resolves to a file under `content/images/` — for example, relative to the `.md` file (`../images/…`) or, if the generator supports it, a path **relative to `content/`** that starts with `images/` (e.g. `images/logo.svg` → `content/images/logo.svg`). **Document the supported form in the generator** and stay consistent.

### What the build should do (baseline)

| Step | Action |
|------|--------|
| 1 | After Markdown → HTML (or during AST pass), **collect** image URLs from `![]()` and any supported `<img src>`. |
| 2 | **Resolve** each path relative to the source `.md` file (or per your documented front matter rule); verify the file exists and lives **under** `content/images/` (warn or fail if not — catches stray paths). |
| 3 | **Emit** the binary into the output tree so Cloudflare Pages serves it (mirror or flatten URL layout under `dist/` or your chosen output dir). |
| 4 | **Rewrite** the HTML `src` (and `href` for linked downloads if applicable) to the **public** path, not the repo-relative path. |

### Optional processing (later)

- Resize, compress, or emit **WebP**/AVIF alongside originals.
- **Fingerprint** filenames for caching (`hero-a1b2c3.png`).
- Generate **`srcset`** from one source image.

Those are **not** required for v1 unless `PRD.md` is updated; the PRD open item tracks going beyond copy + rewrite.

### Anti-patterns

- Storing publishable images **next to** `.md` files or outside `content/images/` (breaks the agreed layout).
- Storing publishable images only under `docs/` or repo root outside `content/`.
- Hard-coding **absolute production URLs** in Markdown during drafting (breaks previews and local dev); prefer relative paths and let the build set the final origin.
- Relying on emitted HTML where `src` still points at **repository-only** locations instead of paths inside the **build output**.

---

## Recommended scope (keep it simple)

Aligned with **`PRD.md` §11 (Lightweight shipping checklist)**. Tier A below matches **v1 must** there; Tier B/C are implementation guidance until promoted in the PRD.

### Tier A — do for v1 (low cost, high payoff)

| Item | Recommendation |
|------|----------------|
| **`404.html`** | Emit a small branded page into the build output so unknown routes are not a bare host error. **FR14** |
| **Favicon** | Ship at least `favicon.ico` or `favicon.svg` from static assets so tabs look intentional. **FR15** |
| **`<title>` + meta description** | Implement from front matter with sensible fallbacks. **FR9** |

### Tier B — add soon if you have posts or share links often

| Item | Recommendation |
|------|----------------|
| **RSS or Atom** | If you publish **posts**, generate **one** feed file (e.g. `feed.xml`) at build time—still lightweight, no server. |
| **Open Graph + Twitter Card tags** | Minimal set: `og:title`, `og:description`, `og:url`, `og:type`, `twitter:card`; add `og:image` when a post has a hero under `content/images/`. |

### Tier C — defer until you feel pain

| Item | Recommendation |
|------|----------------|
| **Syntax highlighting** for fenced code | Add when technical posts exist; **Shiki** or **Prism** at build time keeps the runtime site static. |
| **`robots.txt`** | One line or allow-all file when you care about crawlers; not the same as a sitemap (still out of scope per PRD). |
| **`<link rel="canonical">`** | Useful if URLs could duplicate later; optional on day one. |
| **Broken-link check in CI** | Nice hygiene; run **after** the site structure stabilizes. |

### Explicitly still out (per PRD)

Do **not** add “because enterprise sites have them”: plugin architecture, i18n, on-site search, or **sitemap.xml** generation—unless you revise the PRD.

---

## Other topics

To be filled as the generator is implemented: output directory name, URL rules, Handlebars layout pattern, Cloudflare Pages build settings, front matter schema.
