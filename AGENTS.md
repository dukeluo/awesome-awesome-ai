# AGENTS.md

This file provides repository-level guidance for AI coding agents working in this repository.

## What this repo is

A single-page curated "awesome list of awesome AI lists." The primary deliverable is `README.md` — there is no build, no tests, and no application code. Changes are usually edits to `README.md` (adding/removing/moving table rows, updating redirected repo links, fixing badges) or maintenance of curation documentation and GitHub automation.

## Curation & inclusion standards

All candidate repositories and PRs must satisfy `CONTRIBUTING.md` and `.coderabbit.yaml`:

- **Quality bar:** must be a genuine, well-maintained awesome list or curated AI resource (not archived, active within the last 12 months for time-sensitive directories — evergreen foundational guides/courses may be exempt if accurate and healthy — not a standalone SaaS/app repo, not an SEO/backlink-farm directory, and not a single-vendor promotional list).
- **Table schema (strict):** every category is a 4-column Markdown table with header `| Resource | Description | Stars | Last Commit |`.
- **Badges (exact format):**
  - Stars: `![stars](https://img.shields.io/github/stars/owner/repo?style=flat)`
  - Last commit: `![last commit](https://img.shields.io/github/last-commit/owner/repo?style=flat)`
- **Categories alphabetical** in both the Table of Contents and the body. Keep them in sync.
- **Within a category**, insert new rows in descending star-count order when stars are visible.
- **Bilingual tone:** existing entries mix English and Chinese descriptions. Match the surrounding style — concise, professional, no marketing fluff.
- **Canonical repo links:** a row that names a repo must link directly to `https://github.com/owner/repo` (the weekly audit keys off this exact pattern).
- **Before updating an existing row:** check the repository's current GitHub page for renames, redirects, and material changes in scope. Do not rewrite an accurate description merely for style.
- **When a repository moves or is renamed:** update the resource link and both shields.io badge paths together to the canonical `owner/repo`.

## Category boundaries

- **AI Coding & Agents:** AI coding tools, agent frameworks, coding/browser agents, sandboxes, agent instructions/configuration, project rules, and design context intended for coding agents.
- **AI Directories:** broad collections spanning multiple AI domains, tools, projects, or learning resources.
- **LLMs & Platforms:** resources centered on specific models, model families, or AI ecosystems.
- **Prompt Engineering:** material that teaches how to design and improve prompts, including techniques, patterns, research, and tooling.
- **Prompt Libraries:** ready-to-use prompts, examples, templates, and prompt managers. In short: Prompt Engineering teaches the method; Prompt Libraries provides reusable prompts.

## Weekly audit workflow

`.github/workflows/weekly-audit.yml` runs Sundays 16:00 UTC (also manually dispatchable) and opens a PR labeled `automated-audit` + `ai-curation` on branch `weekly-audit-pr`:

- Extracts every `(https://github.com/owner/repo)` link from `README.md`, queries the GitHub API for each.
- **404/451 -> row deleted** via `sed` matching `github.com/${repo}[^a-zA-Z0-9_-]`. Any link format that doesn't match this pattern (such as a trailing path segment) cannot be cleaned up automatically.
- **Archived repos** are kept but flagged in the PR body.
- Updates the `_Last audited: <timestamp>_` footer in place.

After a comprehensive manual audit, update the `_Last audited` footer using its existing format (`_Last audited: YYYY-MM-DD HH:MM UTC_`).

When reviewing/editing an `automated-audit` PR, CodeRabbit is configured to do a broader health check (low-activity entries, miscategorizations, broken badges) — expect comments beyond the diff.

## Conventions worth knowing

- Feature branches per addition (e.g. `add-awesome-example`); the audit owns `weekly-audit-pr`.
- Commit messages follow Conventional Commits (for example, `docs: reorganize categories and refresh resources`). Use `docs:` for `README.md` and repository-guidance changes unless another existing type is more accurate.
- License/PR/Twitter shields and `[x-url]`-style reference definitions live at the bottom of `README.md` — preserve them when editing the footer.
- `.idea/` and `.DS_Store` are gitignored; do not commit local IDE or OS state.
