# UDocs — AI Help Documentation Generator for Software Products

**English** | [中文](README.zh.md)

[Website (English)](https://en.udocs.net) · [Website (Chinese)](https://cn.udocs.net) · [Download](https://github.com/aaronchen2k/udocs.net/releases/latest) · [Changelog](#changelog)

UDocs is a local, single-user **help center and user guide generator** for software products. It turns product knowledge — documents, source code, and live UI exploration — into structured, publishable documentation.

Instead of writing help pages by hand, you import your product context, let UDocs extract a **module / function / scenario** outline, explore the real product UI in a controlled browser, and generate help chapters with AI. The result is a standalone static documentation site you can host anywhere.

## Key Features

- **Import product context** — read docs, code, and related materials from your project directory.
- **Outline generation** — extract a three-level structure (module → function → scenario) into an editable documentation outline.
- **Browser-based UI exploration** — drive a local controlled Chrome/Chromium session to walk through the product UI, recording sanitized intent traces and screenshot evidence.
- **AI help chapters** — generate documentation for each function and scenario node from context + exploration evidence, then refine with an AI assistant.
- **Markdown-first editing** — node content is stored as Markdown, with visual editing, version checks, and Docsify preview.
- **Static site export & publishing** — export a self-hostable documentation site (single `docs.css` + `docsify.min.js`, optional `sitemap.xml`, `robots.txt`, `_headers`), publish to CDN or a custom domain.
- **Multilingual & localized sites** — author and export localized documentation sites.
- **SDD-friendly workflow** — archive requirements and re-parse SDD requirement context while keeping stable item IDs.
- **Zentao project integration** — create a project directly from a Zentao product, sync all product requirements (API 1.0/2.0 compatible), and use the latest requirement snapshot whenever the outline is generated or regenerated.
- **Platform & team features** — account and project management, role-isolated admin console, professional licensing, and batch exploration.

## Download UDocs Desktop

Get the latest installers from **[GitHub Releases](https://github.com/aaronchen2k/udocs.net/releases/latest)**:

| Platform | Installer |
| --- | --- |
| Windows (x64) | `UDocs_x64-setup.exe.zip` |
| macOS (Apple Silicon) | `UDocs_aarch64.dmg.zip` |
| macOS (Intel) | `UDocs_x64.dmg.zip` |
| Linux (amd64, Debian/Ubuntu) | `UDocs_amd64.deb.zip` |

Each `.zip` contains the platform installer. Windows and macOS builds are desktop apps; the Linux package is a `.deb` for Debian-based distributions.

> The current release ships **0.1.6 on Windows, macOS, and Linux**.

## How It Works

1. **Import** — load product documentation, code, and materials into a product context.
2. **Extract & outline** — build an editable module / function / scenario outline.
3. **Explore** — walk the product UI in a controlled browser and capture evidence.
4. **Generate** — write help chapters per function/scenario with AI assistance.
5. **Edit & preview** — edit Markdown in a visual editor with Docsify preview.
6. **Publish** — export a standalone static site and publish to CDN or your domain.

## Architecture

UDocs is built from a Rust `serve` backend, a Next.js console, a Tauri desktop client, an `agent-runner` execution agent, and a `platform` service. The Rust side serves REST APIs, real-time progress, documentation sites, publishing, and embedded console assets, converging toward a single-binary runtime.

## System Requirements

- **Windows 10/11 (x64)**
- **macOS 12+** (Apple Silicon or Intel)
- **Linux** with Debian/Ubuntu-compatible package management (amd64)
- A local Chrome/Chromium installation for browser-based UI exploration

## Changelog

### 2026-12-06 — Blog reverse-chronological order (vNext)

- The blog preview now orders published articles by publication time, newest first, matching the published site.

### 2026-12-06 — Wider blog layout (vNext)

- Blog lists, article details, and article bodies now use a 1280px maximum width for more comfortable reading on wide screens.

### 2026-12-06 — Blog image width controls (vNext)

- Select an image in the shared Markdown editor to set its width to Original, 25%, 50%, 75%, or 100%. The width is stored in Markdown and applied consistently in the authoring preview, exported docs, and published blog articles, without exposing the internal width marker as a tooltip.

### 2026-12-06 — Compact blog cover editor (vNext)

- The blog cover preview now uses a compact fixed width, with the replace-image control to its right. The cover column is narrower so the title and summary fields keep a comfortable width.

### 2026-12-06 — Blog image preview path fix (vNext)

- Blog article bodies and cover images now resolve both `udocs-asset/...` and leading-slash `/udocs-asset/...` references, so pasted images no longer 404 in the preview site.

### 2026-12-06 — Website navigation and blog language entry (vNext)

- The project website navigation now labels the docs entry **Docs** and adds a **Blog** link after it, both as plain text links without the green filled button.
- Published blog index and article pages no longer receive an alternate-language link; blog headers keep the **Home** link when the project website is enabled.

### 2026-12-06 — Blog detail and editor polish (vNext)

- Blog article detail pages no longer repeat the cover image above the article body; covers remain on blog list cards in both authoring preview and published sites.
- The blog body editor now scrolls with the mouse wheel. Its flex sizing had collapsed the inner scroll area, leaving only keyboard scrolling available.
- The blog header now includes a **Home** link whenever the project has a website, and blog pages continue to hide the language switcher.

### 2026-12-06 — Outline requirement source badges (vNext)

- Outline rows now show a compact link badge with the number of associated requirement sources. Hovering the badge previews the first two source headings or stable keys.

### 2026-12-06 — Published blog detail width fix (vNext)

- Published blog article bodies now use the full article width at every breakpoint. Wide screens no longer shift the body away from the article header, narrow screens no longer clip content, and the exported page matches the authoring preview.

### 2026-12-06 — Blog image editing (vNext)

- Blog articles now use the shared documentation Markdown editor, with pasted and uploaded inline images.
- The blog dialog adds a cover image field with paste, upload, drag-and-drop, URL entry, and removal, matching the website image field.
- Preview and publishing resolve `udocs-asset/...` images to `website-assets/...`, including cover images; docs-only exports copy the referenced assets. Existing articles without a cover keep the dark placeholder.

### 2026-12-06 — Layered website template styles (vNext)

- Website template CSS is now split into shared styles and a `classic` template source, then bundled into one layered stylesheet for publishing. User global CSS remains unlayered inline CSS, so ordinary declarations override template rules without automatic `!important`; the editor preview, site preview, and published pages share the same template source.

### 2026-12-06 — Global stylesheet editor focus fix (vNext)

- **Global styles** now opens a dedicated CSS panel instead of the full page properties list. Editing the stylesheet keeps keyboard focus and caret position while changes render live.

### 2026-12-06 — Global stylesheet editing (vNext)

- The website editor now adds a **Global styles** item below **Global properties**. Open it to write site-wide CSS that appears immediately in the editor preview and applies to every page in the site preview and published static site. Existing website data remains compatible, and AI page rewrites preserve the custom stylesheet.

### 2026-12-06 — Stable outline and requirement identities (vNext)

- Outline nodes now keep a permanent UID across regeneration and title changes. SDD and Zentao requirement sources use stable keys plus independent content fingerprints, so inserting a section no longer shifts later requirement IDs.
- Project and scoped outline generation can cite known requirement sources, and generated chapters retain their provenance. Existing `udocs` and `udocs_en` file-backed document data remains readable; obsolete outline and chapter database tables were removed.

### 2026-12-06 — Chinese homepage hero copy refinement (vNext)

- Refined the Chinese homepage eyebrow and hero description to emphasize understanding SDD specs, Zentao requirements, Office, and Markdown project assets, plus one-stop generation of product homepages, help documentation, and technical blogs through batch direct writing, UI exploration, and AI chat.

### 2026-12-06 — Homepage hero title refinement (vNext)

- Changed the Chinese and English homepage hero titles to “让用户文档自动对齐研发资产” and “Automatically align user documentation with engineering assets”.

### 2026-12-06 — Homepage asset and source capability copy (vNext)

- The Chinese and English hero titles now describe turning **project assets** into a publishable help site, rather than project materials.
- The homepage capability label now states that UDocs understands SDD specs, Zentao requirements, and Office/Markdown files. Both complete sites were republished.

### 2026-12-05 — Download page version update (v0.1.6)

- Updated the version shown for all four platforms on the Chinese and English download pages from `0.1.0 Beta` to `0.1.6 Beta`, then republished the complete sites.

### 2026-12-05 — Sidebar hierarchy indentation (v0.1.6)

- Nested documentation sidebar levels now indent progressively at 32, 48, and 64 pixels, keeping deep outline sections visually distinct instead of aligning like siblings.
- Rebuilt the shared `agent-udocs` execution agent as 0.2.20 and republished it to the CDN so exported help sites use the corrected sidebar styling.
- Republished the complete Chinese and English documentation sites, including the website homepage, `/docs/` user guides, and blog, and published the 0.1.6 desktop installers for Windows, macOS (Apple Silicon and Intel), and Linux.

### 2026-12-05 — Single-node transcription drafts (v0.1.6)

- Outline nodes can now be transcribed individually into the twin project. The translated title, summary, and body are kept as a draft, and screenshot refresh runs only for that chapter; the target node is overwritten only after the user chooses **Apply draft**. If screenshot refresh is terminated midway, the draft is discarded and the target node keeps its original content.
- Reopening the same action while a twin-project screenshot refresh is running attaches to the existing session over WebSocket instead of starting a duplicate job; the dialog shows the node being transcribed and can terminate the screenshot refresh independently.
- Published the updated Chinese and English help sites to `cn.udocs.net` and `en.udocs.net`, and released the 0.1.6 desktop packages for macOS, Windows, and Linux.

### 2026-12-05 — Website Zentao capability copy (v0.1.6)

- The Chinese and English homepage “Read project materials” feature now mentions reading requirements from the Zentao project management system; the FAQ now asks which project management and SDD tools are supported and lists Zentao alongside OpenSpec, Spec Kit, Comet, and Superpowers. Both sites were republished to cn.udocs.net and en.udocs.net.

### 2026-12 — Zentao project integration (v0.1.6)

- The project overview now reads Zentao products and requirements live from the Zentao API, showing the product, API version, account mask, sync status, and requirement list; local projects still read from disk. Zentao projects automatically recreate their managed directories when local disk content is missing. API failures keep the overview usable and show a targeted error.
- Every server-side outbound HTTP request is recorded in `~/udocs/logs/outbound.log` with request/response status and elapsed time. URLs are redacted for userinfo and token/password query values; request bodies, response bodies, and auth headers are never logged.
- Added a forward-only schema repair for early `project_integration` tables, restoring the project list and paginated project endpoints on upgraded databases.
- The Zentao project form now follows the requested layout: URL on its own row, the managed-directory hint directly below it, username and password side by side, then the product name.
- Verified against the live Zentao instance with a `practice-software-testing` product containing 24 imported requirements: project creation, live overview, behavior-first outline generation, scoped AI outline adjustment, AI direct write, AI chat generation, UI exploration, and manual UI recording all pass in the Windows Parallels end-to-end scenario.
- Manual UI recording now guarantees that a recorded chapter includes at least one captured operation screenshot, keeping the generated guide visually verifiable even when the model omits image references.
- The Windows ZenTao scenario now uses model-assisted intent matching (with deterministic scoring fallback) to pick the best outline node for each generation mode, renames successful nodes with `(direct write)`, `(chat)`, `(explore)`, and `(record)` suffixes, and fails with an explicit missing-mode list instead of reporting a partial run as complete.
- Projects can now use either a local project directory (default) or a Zentao product as their source.
- Zentao projects are created from the product name, with automatic pinyin-based project codes (`<product_pinyin>_<UDocs project ID>`) and a managed directory under `~/udocs/projects`.
- The Zentao adapter supports API 1.0 and 2.0, prefers 2.0 when available, and falls back to 1.0 without treating authentication failures as version fallback.
- Credentials are encrypted at rest; the API exposes only a username mask and integration summary.
- Generating or regenerating an outline syncs every current product requirement first and keeps the existing outline unchanged when synchronization fails.
- Requirement snapshots are written atomically under `requirements/zentao/`, with stable UDocs IDs across syncs.

### 2026-12 — Website editor refinements & pricing

- UDocs 0.1.5 installers published for Windows x64, macOS Apple Silicon, macOS Intel, and Linux amd64.
- Chinese and English documentation sites republished with the 98 CNY pricing.
- Professional pricing updated to 98 CNY.
- Image blocks now support caption position (top/bottom) and heading style (H2/H3/H4), defaulting to top + H3.
- Footer link label and URL are grouped into one property cell.
- Custom code blocks show a title placeholder instead of previewing code in the editor.
- The English site now includes the WeChat group QR image block.
- Website editor height now follows the available shell height without an extra Puck portal scroll area.

### 2026-12 — Phase 5: Multilingual & site delivery

- Multilingual authoring docs and localized site clone/export.
- Pricing, download, and beta content.
- Screenshot refresh trial and Tauri device-key signature.
- Standardized API error localization.
- Chinese site https://cn.udocs.net and English site https://en.udocs.net.
- Mobile site navigation: narrow screens wrap instead of truncating, language switcher stays right-aligned.

### 2026-11 — Documentation sites, publishing & platform

- Docsify preview and static export with standalone assets, `sitemap.xml`, `robots.txt`, `_headers`.
- Documentation/blog themes with SEO support.
- CDN publishing and custom-domain certificates.
- Platform accounts, project management, admin console, PostgreSQL 18 storage, device signatures.
- Professional licensing and batch exploration.

### 2026-10 — Rust single-binary architecture rewrite

- Consolidated service capabilities into a Rust workspace under `serve/`.
- Split `udocs-config`, `udocs-db`, `udocs-domain`, `udocs-browser`, `udocs-migration` modules.

## Links

- English site: https://en.udocs.net
- Chinese site: https://cn.udocs.net
- Releases / downloads: https://github.com/aaronchen2k/udocs.net/releases
- CDN manifest: http://cdn.udocs.net/tools/manifest.json

## Feedback & Issues

Found a bug or want a feature? Open an issue at https://github.com/aaronchen2k/udocs.net/issues.
