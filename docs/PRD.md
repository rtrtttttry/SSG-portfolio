# Product Requirements Document (PRD)

**Product:** SSG-profolio — portfolio static site with a custom static site generator  
**Document owner:** project maintainers  
**Status:** agreed baseline for initial build  
**Related:** `.github/copilot-instructions.md` (contributor rules); implementation details in `docs/TECH.md`.

---

## 1. Summary

Ship a **fast, deployable portfolio website** whose pages and posts are authored as **Markdown** and produced by a **small custom static site generator** written in **JavaScript** and run via **NPM**. Internal planning and engineering notes stay in **`docs/`**; everything that ships on the public site lives under **`content/`** and is transformed by the generator into static HTML (and assets) deployed on **[Cloudflare Pages](https://pages.cloudflare.com/)**.

---

## 2. Problem and opportunity

- **Problem:** Portfolio and blog content should be easy to edit without a CMS, version-controlled, and cheap to host. Off-the-shelf generators are powerful but add learning curve and opinionated structure we do not need for a focused portfolio.
- **Opportunity:** A minimal custom generator keeps dependencies small, behavior explicit, and the repo a single place for product intent (`docs/`), site copy (`content/`), and build code.

---

## 3. Goals

| Goal | Description |
|------|-------------|
| **G1 — Static output** | Build produces a directory of static files (HTML, CSS, JS, images) with no server-side runtime requirement for the published site. |
| **G2 — Markdown-first content** | Authors add or change site material primarily by editing Markdown under `content/` (blog posts, pages, etc.). |
| **G3 — Custom SSG in JS + NPM** | The build is implemented in JavaScript, driven by `package.json` scripts and NPM dependencies; no mandatory third-party SSG framework (e.g. no requirement to use Hugo, Jekyll, or Eleventy unless we explicitly decide later). |
| **G4 — Clear repo layout** | `docs/` holds development documentation (this PRD, technical specs, ADRs). `content/` holds only what should appear on the generated site. |
| **G5 — Maintainability** | New contributors can understand scope from `PRD.md` and rules in `.github/copilot-instructions.md`; deeper build contract is documented in `docs/TECH.md` as the project grows. |

---

## 4. Non-goals (initial phase)

- **N1:** Full-featured CMS, database, or authenticated authoring in the browser.
- **N2:** Real-time collaboration or comments hosted inside this repo’s runtime (third-party embeds are acceptable later if desired).
- **N3:** Mandatory TypeScript or framework-specific app shell (React/Vue/Svelte) for the public site; plain HTML templates or minimal client JS are sufficient unless `docs/TECH.md` records a deliberate change.
- **N4:** Multi-tenant or multi-site generation from one codebase (single site per repo is enough).
- **N5:** **Plugin system** — no extensibility hooks or third-party plugin architecture for the generator; behavior lives in this repo’s code only.
- **N6:** **Multi-language / i18n** — single default language for the published site; no locale switching, translated content trees, or hreflang machinery.
- **N7:** **Built-in site search** — no client- or build-time search index, no search UI shipped as part of the product (external search remains fine).
- **N8:** **Sitemap generation** — no `sitemap.xml` (or equivalent) produced by the build unless this PRD is revised.

---

## 5. Target users and primary use cases

| User | Use case |
|------|----------|
| **Visitor** | Read portfolio home, project highlights, and optional blog posts; fast load on mobile and desktop. |
| **Author (you / maintainer)** | Add posts and pages as Markdown under `content/`; run a local build; deploy the output folder. |
| **Contributor** | Read `docs/` to understand requirements and architecture; change generator or styles without mixing dev docs into published URLs. |

---

## 6. Functional requirements

### 6.1 Content and information architecture

- **FR1:** Support at least **pages** (e.g. home, about) and **posts** (dated or ordered articles), sourced from `content/` as Markdown files.
- **FR2:** Support **YAML front matter** (or an equivalent agreed in `docs/TECH.md`) per file for title, description, date, tags, draft flag, and canonical URL slug where applicable.
- **FR3:** **Draft** or excluded content must not appear in production builds when a production mode or flag is used (exact mechanism specified in `docs/TECH.md`).
- **FR4:** Generated site must include **navigation** between main sections and a **post index** or listing if posts exist.
- **FR10:** **Site shell / layout** — shared chrome (e.g. document wrapper, header, footer, default `<head>`) lives in reusable templates so the overall look and feel is changed in one place.
- **FR11:** **Partials** — regions such as **navigation** are authored as separate include-able fragments, not copy-pasted across every page.
- **FR12:** **Repeatable blocks** — lists, cards, or other repeating UI can be rendered from data (e.g. post lists) via **`{{#each}}`** (and partials or block helpers as needed), without duplicating HTML by hand.
- **FR13:** **Images in Markdown** — image **files** live under **`content/images/`**, optionally grouped in a **nested folder** (e.g. `content/images/<folder>/…`); authors reference them from Markdown (or HTML `<img>` if supported); the build **resolves**, **copies or transforms**, and **rewrites** final `src` URLs. Details in `docs/TECH.md`.

### 6.2 Build and developer experience

- **FR5:** `npm` scripts perform at least: **develop** (watch or fast rebuild), **build** (full static output), **clean** (optional but recommended).
- **FR6:** Build output is written to a **single dedicated output directory** (name to be fixed in `docs/TECH.md`; e.g. `dist/` or `public/` — not mixed with source `content/`).
- **FR7:** Repository **root `README.md`** (when added) should briefly describe install, build, and where output goes; deep detail stays in `docs/TECH.md`.

### 6.3 Quality bar for the shipped site

- **FR8:** Reasonable **accessibility** defaults: semantic HTML, heading hierarchy, alt text for images supplied by content or build.
- **FR9:** **SEO basics:** unique `<title>` and meta description per page where front matter provides them; sensible default when missing.
- **FR14:** **404 page** — build emits a static **not-found** page suitable for **Cloudflare Pages** (conventionally `404.html` in the publish root unless `docs/TECH.md` documents otherwise), using the same site chrome as other pages where practical.
- **FR15:** **Favicon** — the default layout references at least one favicon asset (e.g. `favicon.ico` and/or `favicon.svg`) shipped with the static output.

---

## 7. Decisions (locked for v1 unless revised here)

| ID | Decision |
|----|----------|
| **D1** | **Stack:** custom static site generator in **JavaScript**, orchestrated with **NPM**. |
| **D2** | **`content/`** is the only home for **publishable** Markdown (and assets the generator copies or references from there, if we allow that). |
| **D3** | **`docs/`** is for **internal** documentation (`PRD.md`, `TECH.md`, notes); it is **not** part of the default published site tree. |
| **D4** | **Copilot / AI rules** for contributors live in **`.github/copilot-instructions.md`** and must stay consistent with this PRD. |
| **D5** | **Single-site** scope: one portfolio + optional blog in one output site. |
| **D6** | **No plugins, no i18n, no on-site search, no sitemap generation** — aligned with N5–N8; do not add these as “small” features without updating this PRD. |
| **D7** | **Hosting:** production deploys go to **Cloudflare Pages** (static output only; no Workers requirement for the baseline site). |
| **D8** | **Templating:** use an **existing, small server-side HTML template library** on NPM (not a from-scratch `{{…}}` parser, not a React/Vue/Nuxt app shell for v1 — see N3). **Chosen engine: [Handlebars](https://handlebarsjs.com/)** (`handlebars`): **partials** (e.g. `{{> nav}}`) for shared regions, **`{{#each}}`** (and helpers if registered) for repeatable lists, and **layout-style shells** composed in build code or via shared wrapper partials — document the exact pattern in `docs/TECH.md`. |
| **D9** | **Image storage:** all site images under **`content/images/`**; an extra **subfolder under `images/`** is optional for organization. |

---

## 8. Success criteria

- A new machine can clone the repo, run `npm install` and the documented build command, and obtain a **complete static folder** ready to publish on **Cloudflare Pages**.
- Adding a new Markdown file under `content/` following the agreed front matter results in a **new URL** on the built site without manual HTML duplication.
- No dev-only files under `docs/` are required at runtime for the live site.
- Published output includes a **404** page and **favicon** per **FR14** and **FR15**, and meets **FR9** for titles and descriptions.

---

## 9. Risks and mitigations

| Risk | Mitigation |
|------|------------|
| Custom SSG scope creep | This PRD + non-goals; defer features to explicit PRD/TECH updates. |
| Front matter inconsistency | Document canonical schema in `docs/TECH.md`; optional validation script later. |
| SEO gaps | FR9 + periodic review of meta and Open Graph if we add them in TECH. |

---

## 10. Open items (for `docs/TECH.md` or future PRD revision)

- Exact **output directory** name and **URL path** rules (pretty URLs, trailing slashes).
- **Template file layout** (directories for layouts vs partials), Handlebars partial registration / paths, and how Markdown body is injected into the layout shell — implement per D8 / FR10–FR12.
- **Styling** approach (vanilla CSS, CSS modules, etc.).
- **Cloudflare Pages** project wiring: build command, publish **output directory**, Node version, branch/preview behavior, and any env vars — document in `docs/TECH.md`.
- **Image pipeline** beyond copy + URL rewrite (e.g. raster resize, WebP, responsive `srcset`) — only if we add it explicitly; baseline is FR13 + `docs/TECH.md`.

---

## 11. Lightweight shipping checklist

This section locks the **“simple but complete”** bar agreed with `docs/TECH.md` (**Recommended scope**). Tiers B/C there are guidance until promoted here.

### v1 (must ship with first public version)

| # | Requirement | PRD ref |
|---|----------------|---------|
| 1 | **404** static page in publish output | FR14 |
| 2 | **Favicon** linked from default layout | FR15 |
| 3 | **`<title>`** and **meta description** per page (with fallbacks) | FR9 |

### Soon after v1 (when you have posts or care about link previews)

- **RSS or Atom** for the post list (one generated file; no server).
- **Open Graph / Twitter Card** meta (minimal tags; `og:image` when a hero exists under `content/images/`).

### Defer until needed

Syntax highlighting for code fences, `robots.txt`, `<link rel="canonical">`, broken-link CI checks — see **Tier C** in `docs/TECH.md`.

### Still excluded without PRD change

Plugins, i18n, on-site search, **sitemap.xml** — **N5–N8**, **D6**.

---

## 12. Revision history

| Date | Change |
|------|--------|
| 2026-05-15 | Initial PRD: product scope, requirements, and decisions aligned with repo rules. |
| 2026-05-15 | Removed from scope: plugin system, multi-language, site search, sitemap generation (N5–N8, D6). |
| 2026-05-15 | Deployment target: Cloudflare Pages (D7, summary, success criteria, open items). |
| 2026-05-15 | Templating: library over custom (D8); FR10–FR12 layouts/partials/repeatable blocks; default Nunjucks. |
| 2026-05-15 | Templating engine set to **Handlebars** (D8, FR12, open items). |
| 2026-05-15 | Markdown images: FR13; author/build contract in `docs/TECH.md`. |
| 2026-05-15 | Images constrained to `content/images/` with optional nested folder (D9, TECH, FR13). |
| 2026-05-15 | Lightweight checklist (§11); FR14–FR15 (404, favicon); success criteria updated. |
