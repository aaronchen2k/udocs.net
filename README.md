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

> The current release ships **0.1.7 on Windows, macOS, and Linux**.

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

### 2026-12-06 — Mobile navigation and isolated third-party banner (vNext)

- Mobile site headers now keep the brand and language switch on one row, with the primary navigation on a single swipeable row. Documentation and blog navigation items also stay on one line instead of collapsing into vertical text on narrow screens.
- The DevHunt banner now runs inside an isolated iframe, so its Tailwind reset can no longer override homepage headings or other UDocs template styles. The banner remains visible, including in preview, static export, and published pages.

### 2026-12-06 — Default UDocs brand mark (vNext)

- Documentation headers now fall back to the same UDocs mark used in the homepage whenever a project has not uploaded an icon. The fallback is shared by preview, static export, and published sites; uploaded project icons and configured brand logos still take priority.
- Republished the Chinese and English documentation sites, including the website homepages, `/docs/` user guides, and blogs. Desktop packages were not rebuilt.

### 2026-12-06 — English blog sync and blog language navigation (vNext)

- Synced the English blog with the three corresponding Chinese articles, including localized body images and covers.
- Added the opposite-language entry at the top of blog list and article pages. Article-page switches open the opposite blog list so mismatched article IDs cannot lead to a 404.
- Republished the Chinese and English documentation sites; desktop packages were not rebuilt.

### 2026-12-06 — Default blog cover (vNext)

- Blog cards without a custom cover now use a branded UDocs default cover in preview, static export, and published sites. The Chinese and English homepages, user guides, and blogs were republished; desktop packages were not rebuilt.

### 2026-12-06 — UDocs 0.1.7 (v0.1.7)

- Added a **Global styles** editor under website **Global properties**. Custom CSS applies live to the editor preview, site preview, and every published page, while existing website data and AI page rewrites remain compatible. Template CSS is bundled separately and layered, so ordinary user rules override template styles without automatic `!important`.
- Improved the blog experience: 1280px reading width, newest-first ordering, Markdown image editing with selectable widths and cover images, deduplicated cover display, and consistent image paths and body alignment across preview, export, and publishing.
- Added stable outline and requirement identities: outline nodes now have permanent UIDs, while SDD and Zentao sources use stable keys and independent content fingerprints so inserted sections do not shift later requirement IDs. Existing `udocs` and `udocs_en` document data remains readable.
- Updated the Chinese and English homepage copy to “Turn project assets into publishable help sites” and “Understand SDD specs, Zentao requirements, and file-based Office and Markdown materials”, then republished both complete sites and all four 0.1.7 installers.
- Blog cover layout, navigation entries, image preview paths, publish detail alignment, and other small refinements and bug fixes.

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
