# AGENTS.md

## Project Overview

- This repository is a static academic homepage.
- Main entry page: `index.html`
- Global styles: `styles.css`
- Frontend behavior: `script.js`
- Structured content lives in `data/`
- Additional static pages live in `pages/`
- Paper landing pages live in `paper-pages/`

## Commands

- No build step, no package manager, no test framework. Pure static site (HTML/CSS/JS), deployed via GitHub Pages.
- Local preview: `python3 -m http.server 8001` from repo root, then open `http://localhost:8001/`.
- Subpages use relative `../` paths, so they only resolve correctly when served (not via `file://`).
- Validate JSON after editing a `data/*.json` file: `python3 -m json.tool data/<file>.json > /dev/null`.

## Architecture

- The page is static HTML hydrated at runtime: `index.html` ships empty containers, and `script.js` `fetch()`es the JSON files in `data/` on `DOMContentLoaded` to render content into the DOM. There is no server-side rendering.
- Content/behavior split: hand-written sections (Biography, Education, Research Interests, Honors, Services, Contact) are literal HTML in `index.html`; data-driven sections are rendered from JSON by `script.js`.
- `script.js` data loaders: `loadProfileInfo()` (`data/profile-info.json`), `loadPublications()` (`data/publications.json`), `renderNewsItems()` (`data/news.json`), `loadBlogNotes()` (`data/blogs.json`). It also handles publication filtering (All/Preprints/Accepted/First Author), smooth-scroll nav, and scroll-based active-link tracking.
- Path resolution: each loader detects whether it runs from the homepage or a `pages/` subpage and prefixes JSON paths with `../` accordingly. Reuse this pattern when adding loaders or new subpages.
- Styling: the homepage uses `styles.css`. Paper pages use the blog post template instead: `paper-pages/paper.css` and `paper-pages/paper.js`, copied from the blog's `assets/post.css` and `assets/post.js` with paper components added. Paper pages do not load `styles.css` and have no inline `<style>`. Their contents list collapses by default (only the current section expands), the same as blog posts. Add `data-toc-flat` to `.post-body` only if the user asks for a flat list. See `paper-pages/SKILL.md` for the paper-page skeleton and reusable classes.

## Content Map

- Update homepage biography, education, research interests, services, and similar hand-written sections in `index.html`.
- Update news items in `data/news.json`.
- A publication-status or CV update does not automatically require a News announcement. Add one only when explicitly requested. When removing a News item, preserve the publication status and CV entry.
- Update publication items in `data/publications.json`.
- Update profile metadata such as name, subtitle, social links, and avatar in `data/profile-info.json`.
- Update project or paper-specific landing pages inside `paper-pages/<paper-name>/`.
- Blog articles live in the separate `../04_blog/` repository. Homepage blog entries in `data/blogs.json` link to that site. The obsolete `blog-pages/moe-training-handbook-zh/` redirect directory was removed at the user’s request. Do not restore legacy blog-page directories or redirect stubs unless requested.

## Editing Rules

- Preserve the existing visual style and structure unless the user explicitly asks for a redesign.
- Prefer small, localized edits over broad rewrites.
- Keep wording concise and professional for academic content.
- When editing JSON content files, preserve valid JSON formatting and chronological ordering conventions already used in the file.
- When adding a new publication item, or changing an existing preprint to an accepted paper, move it to the front of the relevant/top publication group unless the user says otherwise. Preserve explicit user-defined ordering during later metadata updates. CP-Guard+ is ordered immediately after InfoReasoner (ICML 2026) and before GCP in the 2026 accepted group. Do not add extra resource tags, such as PDF or Code, as a side effect of a status update unless requested. CP-Guard+ has no PDF tag. V2VCrafter (AAAI 2027) is ordered immediately after Learning Mutual View Information Graph for Adaptive Adversarial Collaborative Perception on the homepage only. Its `year` is `2026`, the acceptance group, while the venue label and citation use `AAAI'27` and `2027`, consistent with existing AAAI entries grouped by acceptance year. Verify this adjacency in the rendered group and preserve the CV's independent ordering rules.
- Keep the Honors & Awards items in `index.html` sorted by date in descending order, with the newest honor first.
- When adding links to paper pages or homepage cards, reuse existing button/link patterns instead of inventing new markup.
- When updating a paper project page venue/status, follow existing paper-page nav style: place the venue/status text in the center of the nav bar when needed. Do not add extra badge-like buttons under the title unless the user explicitly asks.
- On the CP-Guard+ project page, omit IEEE membership titles and equal-contribution stars/notes from the author block. Hangcheng Cao uses affiliation 1, Department of Computer Science, City University of Hong Kong. Preserve the eight-author order and corresponding-author note.
- Keep paper project page nav bars visually consistent with the homepage nav color and treatment.
- Keep paper project page nav bars minimal: only include `Home`, the centered publication venue/status when available, and `Related Work` when the page has related-work links. Do not add section anchors such as Abstract, Method, Results, or BibTeX unless explicitly requested.
- When building paper project pages from source files, use only figures that are actually referenced or used in the paper text. Do not add figures just because they exist in the source repository.
- Preserve figure grouping from the source paper. If the paper uses one caption for a multi-panel figure, the project page should also use one group caption instead of separate captions for each subfigure.
- Keep figure captions visually close to their figures, especially for grouped figures. Avoid large vertical gaps between a figure group and its caption.

## Publishing Rule

- Keep homepage changes local by default. Push only after the user explicitly says to push.
- Do not automatically trigger remote deployment or ask for push confirmation after every edit. Report local completion and wait for the user's instruction.
- Preserve unrelated working-tree edits when preparing any later commit or push.

## Preview Rule

- Do not automatically open previews after page-related changes.
- Only preview when the user explicitly asks for preview.
- When preview is requested, first check whether the local preview server is already running.
- If the local preview server is not running, start it with `python3 -m http.server 8001` from the repository root.
- If the same page has already been opened during the current turn, do not open it again.
- Otherwise, open the relevant page in the browser so the user can review the change.

## Verification

- After editing `data/news.json`, `data/publications.json`, or `data/profile-info.json`, validate that the JSON is still parseable.
- After editing `index.html`, `styles.css`, `script.js`, or any file under `paper-pages/`, preview locally only if the user explicitly asks.
- Blog links on the homepage are relative (`blog/...`). Live, they resolve to the `dl-m9/blog` site at `/blog/`. Locally, `blog` is a symlink to `../04_blog`, excluded through `.git/info/exclude`, so the homepage preview also serves the blog. Never commit the symlink.

## Communication Style

- Use simplified Chinese for responses about this repository.
- Use short, concise wording, avoid filler and excessive politeness, keep tone direct.
