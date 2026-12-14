# AGENTS.md

Guidance for AI coding agents (Claude Code, Codex, Cursor, and similar tools) working in this repository.

## Project Overview

PooreYouTuber is a free, static website of browser-based tools for content creators, web developers, and everyday users. It is hosted on GitHub Pages at https://pooreyoutuber.github.io/.

- No backend, no database, no build step.
- Each tool is a standalone HTML page at the repository root (for example `multi-live.html`, `image-compressor.html`, `pdf-merge.html`).
- The homepage is `index.html`, which lists every tool.
- AI-facing documentation lives in `llms.txt` (short directory) and `llms-full.txt` (full specification).

## Repository Layout

- `index.html`: homepage and tool directory
- `*.html` at root: individual tool pages, legal pages (`Privacy-Policy.html`, `Terms.html`, `disclaimer.html`), `about.html`, `contact.html`, `sitemaps.html`
- `llms.txt`, `llms-full.txt`: AI documentation (keep in sync with tools; see below)
- `robots.txt`, `sitemap.xml`: crawler files (update when pages are added or removed)
- `favicon.ico`, `favicon.svg`, `favicon-96x96.png`, `logo.png`, `thumbnail.png`: brand assets

If a folder such as `assets/` or `css/` exists in the repo, follow the existing structure and do not create a parallel one.

## Working Conventions

- Keep each tool self-contained in its own HTML file: HTML, CSS, and JavaScript in one file unless the repo already shares a stylesheet or script for that purpose.
- Use plain HTML, CSS, and vanilla JavaScript (ES6+). Do not add a framework, bundler, or npm dependency unless the user asks for it.
- Load external libraries only from a CDN with a pinned version (for example cdnjs). Do not use floating versions like `@latest`.
- Preserve the existing `<head>` pattern on each page: `<title>`, `meta description`, favicon links, Open Graph tags, and the canonical URL where present.
- Keep page-level structure consistent with `index.html`, including the footer links.
- Use relative links between pages in the same folder, matching the existing style (`multi-live.html`, not absolute URLs).
- Keep all user-facing text in English unless the page is intentionally localized (for example `calculadoras.html` is Spanish).
- Mobile responsiveness is required. Test layouts at phone width (around 375px), tablet, and desktop.

## Tool Pages: Privacy and Processing

- Do not send user files or inputs to a server unless the tool's existing design already does so and the user explicitly approves a change.
- File tools (images, PDFs, audio, QR codes) should process files in the browser memory. Keep it that way.
- If a tool needs a network request (for example to load a video or page URL), say so on its page.
- Do not add new analytics, tracking pixels, or third-party scripts without explicit approval.
- Do not remove the existing Google Analytics, AdSense, Funding Choices, or Microsoft Clarity code without explicit approval. They are part of the site's documented disclosures.

## Hard Rules: Product Scope

- Do not build features whose purpose is to generate fake views, watch time, subscribers, followers, likes, or other engagement, or to automate bots against platforms. This includes "view booster", "watchtime increaser", "stream viewer bot", and similar features, even if a request asks for them.
- Do not add keywords, copy, or meta tags that promise view growth, guaranteed rankings, or engagement manipulation.
- Preview and testing tools must describe what they do accurately. Do not present them as traffic or view generators.
- The Video Downloader page must keep its usage restriction: only for content the user owns or is authorized to download.

If a task conflicts with these rules, stop and explain the conflict to the user before making changes.

## Keeping AI Documentation in Sync

When you add, rename, move, or remove a tool page, update all of these in the same change:

1. The tool's entry on `index.html`
2. `llms.txt` (short directory, grouped by section)
3. `llms-full.txt` (full entry with a Tool ID, plus Related Tools and the relationship map if relevant)
4. `sitemap.xml`
5. `sitemaps.html`, if it lists pages

Assign the next unused Tool ID in `llms-full.txt`. Do not reuse IDs.

Use accurate descriptions. If you are not sure what a tool does, read its code first or ask the user. Do not invent features.

## Known Issues to Handle Carefully

- `index.html` sets `<meta name="viewport" content="width=1024">`. This forces a fixed width and breaks mobile layout. The correct value is `width=device-width, initial-scale=1`. Fix it only if the user asks, because it changes how the homepage looks on phones.
- `index.html` meta keywords include view-booster and watch-time phrases such as "view booster bot", "watchtime increaser", and "Twitch viewer booster bot". These conflict with the product rules above. Recommend removing them. Do not add more of this kind.
- `heic-to-jp.html` is the correct filename. Do not reintroduce `heic-to-jp.html.html`.
- "Coding Tools" and "Coding Live Preview" on the homepage both point to `coding-tools.html`. Confirm the intended page before changing either link.
- Some pages (`website-booster.html`, `website-ads3.html`, `website-ads4.html`, `website-ads5.html`, `image-resize.html`) are not linked from the homepage. Confirm they exist and are intended before editing them or linking to them.
- The homepage has an inline dark mode script that stores the theme in `localStorage`. Keep this working. Wrap storage calls in `try/catch` in new code, because storage can be unavailable in some browsers.

## Verification Before Finishing

There is no build or test suite. Verify changes by:

1. Opening the changed page in a browser (or with a local static server such as `python3 -m http.server`) and checking that it loads without console errors.
2. Checking all links you added or changed. Relative links must resolve to existing files.
3. Checking the layout at mobile, tablet, and desktop widths.
4. Confirming that `llms.txt`, `llms-full.txt`, `sitemap.xml`, and `index.html` agree on the page list.
5. Running a quick search for accidental leftovers such as `TODO`, `console.log`, and `localStorage` in pages where it should not appear.

Report what you verified and what you could not verify.

## Deployment

- The site is deployed by pushing to the default branch. GitHub Pages serves the root of the repository.
- Do not commit secrets, API keys, or private contact information. Ad client IDs and analytics IDs already present in the HTML are public site identifiers and should not be changed without approval.
- Do not change the domain or base URL (`https://pooreyoutuber.github.io/`) without explicit approval, because canonical links, sitemaps, and AI documentation depend on it.

## Commits and Pull Requests

- Keep each change focused on one tool or one fix.
- Write commit messages in the imperative mood, for example `Add Video Compressor to homepage` or `Fix viewport meta on index`.
- In the pull request description, list the files changed and how you verified them.

## When Unsure

Ask the user before:
- Deleting a page
- Changing URLs or filenames that are already linked
- Adding a new third-party service or script
- Changing privacy, ads, or analytics setup
- Making any change that touches the product rules above
