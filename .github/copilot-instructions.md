# Project rules — static site generator

## Purpose

This repository is a **static site** built with a **custom static site generator** implemented in **JavaScript** and managed with **NPM** (Node package manager, `package.json` scripts, and dependencies).

## Folder layout and responsibilities

### `docs/`

- **Use for:** development-facing documentation only.
- **Examples:** `PRD.md`, `TECH.md`, architecture notes, ADRs, runbooks, and other material meant for contributors and maintainers.
- **Do not use for:** public website pages, blog posts, or end-user marketing copy that belongs on the generated site.

### `content/`

- **Use for:** all **website** material that the generator turns into the published static site.
- **Format:** primarily **Markdown** (`.md` and related front matter conventions as the project defines).
- **Includes:** blog articles, pages, and any other site content authored as Markdown (or paths the generator is configured to consume).

## Rules for assistants and contributors

1. **Respect the split:** keep internal/dev docs under `docs/`; keep publishable site copy under `content/`.

2. **Generator stack:** prefer plain JavaScript and NPM for the build pipeline unless the project explicitly adopts TypeScript or another toolchain later—then follow `docs/TECH.md` (or equivalent) as the source of truth.

3. **New features:** document non-trivial design or product decisions in `docs/` (e.g. extend `PRD.md` / `TECH.md` or add focused docs there) rather than only in code comments.

4. **Content changes:** add or edit Markdown under `content/` for anything that should appear on the built site; wire new content types through the generator as documented in `docs/TECH.md` when that file exists.

---

# Task execution workflow (`TODO.md`)

When working on this repository, always follow the checklist in `TODO.md`.

## Workflow rules

1. Before starting work:
   - Read `TODO.md`
   - Identify the next unchecked task
   - Confirm the task scope before making changes

2. While working:
   - Only work on the current approved task
   - Do not start unrelated tasks
   - Keep changes minimal and focused

3. After completing a task:
   - Update `TODO.md` immediately
   - Change completed tasks from:
     - `[ ]` → `[x]`
   - Add short implementation notes if useful

4. Reporting back:
   - Summarize:
     - completed work
     - changed files
     - blockers or follow-up tasks

5. Task progression:
   - Do not automatically continue to the next TODO item
   - Wait for explicit approval before continuing

6. Documentation:
   - If implementation changes architecture, workflow, or developer setup:
     - update relevant files in `docs/`

## Required execution order

Always follow this sequence:

1. Read `TODO.md`
2. Select the next unchecked task
3. Implement only that task
4. Update `TODO.md`
5. Report completion
6. Wait for approval before continuing

## Example TODO update

Before:

```md
- [x] Load Markdown from `content/`; parse YAML front matter (FR2)