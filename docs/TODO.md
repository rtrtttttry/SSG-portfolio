# Project TODO

Working checklist for **SSG-profolio**. Update checkboxes as you go. Requirements trace to `docs/PRD.md` and `docs/TECH.md`.

---

## Planning & documentation (done)

- [x] Product baseline in `docs/PRD.md` (stack, hosting, FRs, lightweight checklist §11)
- [x] Contributor rules in `.github/copilot-instructions.md`
- [x] Technical notes: images, recommended scope tiers in `docs/TECH.md`
- [x] Image storage convention: `content/images/` (+ optional subfolder) per D9 / TECH

---

## Generator & build (not started)

- [ ] `package.json` with dependencies (`handlebars`, Markdown parser, YAML front matter — exact picks in TECH)
- [ ] `npm` scripts: `build`, `develop` (watch), `clean` (FR5)
- [ ] Fix **output directory** name (e.g. `dist/`) and URL rules; document in `docs/TECH.md` (PRD §10)
- [ ] Load Markdown from `content/`; parse **YAML front matter** (FR2)
- [ ] **Draft** / prod mode: hide drafts in production builds (FR3)
- [ ] Render **pages** and **posts**; **post index** when posts exist (FR1, FR4)
- [ ] **Handlebars** layouts + partials (nav, footer); `{{#each}}` for post lists (FR10–FR12, D8)
- [ ] Markdown → HTML body; inject into layout shell (document pattern in TECH)
- [ ] **Images:** resolve `![]()`, validate under `content/images/`, copy to output, rewrite `src` (FR13)
- [ ] Emit **`404.html`** with site chrome (FR14)
- [ ] Ship **favicon** + layout `<link>` (FR15)
- [ ] Per-page **`<title>`** and meta **description** from front matter + fallbacks (FR9)
- [ ] **Accessibility** basics: landmarks, heading order, alt on images (FR8)
- [ ] Root **`README.md`**: install, build, output dir, link to docs (FR7)

---

## Cloudflare Pages

- [ ] Document in `docs/TECH.md`: build command, publish directory, Node version, branch previews, env vars (PRD §10)
- [ ] Connect repo to **Cloudflare Pages** and confirm production URL (D7)

---

## Soon after v1 (optional; PRD §11 / TECH Tier B)

- [ ] **RSS or Atom** feed for posts (one static file)
- [ ] **Open Graph / Twitter Card** meta (minimal set + `og:image` when hero exists)

---

## Defer (Tier C — only when needed)

- [ ] Syntax highlighting for fenced code (e.g. Shiki / Prism at build time)
- [ ] `robots.txt`
- [ ] `<link rel="canonical">` per page
- [ ] Broken-link check in CI

---

## Explicitly not doing (per PRD — do not check off as “done work”)

Plugins · i18n · on-site search · `sitemap.xml` — unless PRD is revised (N5–N8, D6).
