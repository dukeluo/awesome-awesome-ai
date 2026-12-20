# Contributing to Awesome Awesome AI

Thanks for your interest in contributing! This repository is a **meta-list**—an awesome list of high-signal, well-maintained awesome lists and curated learning resources related to AI.

To keep this list genuinely useful and free of noise, every pull request is reviewed against the criteria below.

## Inclusion Criteria (What Qualifies)

A candidate repository **must** meet all of the following requirements to be merged:

1. **It is a genuine awesome list or curated resource collection**
   - It must curate external resources, tools, papers, prompts, or guides on an AI topic.
   - **Not accepted:** standalone apps, SaaS tools, boilerplate templates, or repositories whose primary purpose is promoting a single commercial product or platform.
2. **Direct, high-signal curation (no SEO / backlink farms)**
   - Entries inside the candidate list should link directly to the underlying GitHub repositories or primary sources, not funnel every click through a third-party directory/aggregator website.
   - **Not accepted:** open-submission startup/product walls, "submit a PR for a backlink" directories, or lists with obvious duplicate/ad-copy entries.
3. **Active & maintained (with an exception for evergreen classics)**
   - The repository must **not** be archived (`archived: false`).
   - **Time-sensitive lists** (tool directories, agent frameworks, model rankings) must have meaningful commits within the **last 12 months** (lists inactive for 18–24+ months are periodically pruned).
   - **Evergreen / foundational classics** (completed guides, courses, or methodology references that don't depend on fast-changing tool links) may be kept or accepted even without recent commits, provided their core content remains accurate and links are healthy.
4. **Proven quality or exceptional early-stage craft**
   - **Established lists:** strong community adoption (typically 500+ stars) and broad, well-organized coverage.
   - **Early-stage lists (< 500 stars):** only accepted if the list shows exceptional curation craft—deep, well-structured taxonomy, clear inclusion rules, zero commercial/ad links, and active maintenance.
5. **Clean, non-promotional description**
   - The description added to `README.md` must be concise, objective, and free of marketing hype (matching the existing English/Chinese tone).

## Formatting & Placement Rules

When editing `README.md`, follow these exact conventions:

- **Pick the right category** (keep categories in alphabetical order):
  - **AI Coding & Agents:** AI coding tools, agent frameworks, coding/browser agents, agent rules, sandboxes, and design context for coding agents.
  - **AI Directories:** broad collections spanning multiple AI domains, tools, projects, or learning resources.
  - **LLMs & Platforms:** resources centered on specific models, model families, or AI ecosystems.
  - **Prompt Engineering:** material that teaches how to design and improve prompts (guides, patterns, techniques, research).
  - **Prompt Libraries:** ready-to-use prompts, templates, and prompt collections.
  - **New categories:** if a high-quality list covers a distinct AI domain that doesn't fit any existing category, you may propose a new category in your PR (explain why in the PR description, keep categories alphabetical in both the Table of Contents and body, and use the same 4-column table schema). New categories are added at maintainer discretion.
- **Table schema (strict 4 columns):**
  ```markdown
  | [Repo Name](https://github.com/owner/repo) | Concise objective description. | ![stars](https://img.shields.io/github/stars/owner/repo?style=flat) | ![last commit](https://img.shields.io/github/last-commit/owner/repo?style=flat) |
  ```
- **Canonical GitHub URL:** link directly to `https://github.com/owner/repo` (no trailing slash or subpath), and use the exact same `owner/repo` in both shields.io badges.
- **Sorting:** insert new rows in **descending star-count order** within the target category.

## Pull Request Checklist

- Use a descriptive branch name (e.g., `add-awesome-example`) and Conventional Commits (e.g., `docs: add awesome-example to AI Coding & Agents`).
- Only add one repository per pull request unless reorganizing or auditing existing entries.
- Check that the Table of Contents in `README.md` stays in sync if any heading changes.
