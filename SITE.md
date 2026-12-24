# HarpElle

Live: https://harpelle.com   Repo: `HarpElle/harpelle.github.io`   Stack: Static HTML/CSS/JS on GitHub Pages

## What this site is for
HarpElle.com is the studio home for HarpElle LLC, an independent product studio. It introduces visitors to the HarpElle standard, connects them to our apps (including GetVolleyApps and CamStack for Mac), and invites inquiries for brand, web, and custom app work.

## Audience
Coaches, gym coordinators, church livestream volunteers and admins, families, and prospective studio clients looking for reliable tools or a careful builder behind them.

## Brand relationship
HarpElle parent. Uses the HarpElle Balanced Craft visual system documented in [DESIGN.md](DESIGN.md). Sub-brand product pages hosted under `/volleytally/` and `/volleytrack/` inherit only the shared chrome rules.

## Voice
Plainspoken precision: warm, calm, specific, and human. American English. Sentence case everywhere except 11px uppercase overlines. No hype words, no exclamation marks, no pricing on the studio home, and no em dashes in public copy or UI text.

## Pages and their jobs
| Page or route class | Visitor task | Observable success |
|---|---|---|
| `/` | Understand HarpElle LLC and jump to the right product or contact the studio | Clicks into a product, CamStack, or `mailto:info@harpelle.com` |
| `/camstack/` | Evaluate CamStack 1.2 for church PTZOptics control, download, and set up | Downloads DMG/ZIP, follows setup guide, or connects with other HarpElle work |
| `/volleytally/` | Learn about VolleyTally | Reaches App Store, Google Play, or the policy at volleytallyapp.com |
| `/volleytally/privacy.html`, `/privacypolicy.html` | Old VolleyTally policy addresses | Reaches the current policy at volleytallyapp.com |
| `/volleytrack/privacy.html` | Old VolleyTrack policy address | Reaches the current policy at volleytrackapp.com |
| `/volleytrack/*` | Legacy product, help, demo, feedback, and legal pages | Reaches help documentation or legal pages without broken links |
| `/404.html` | Recover from a broken or mistyped URL | Returns to `/` or `/camstack/` |

## Recorded decisions
- Analytics: None currently active while hosted directly on GitHub Pages (`server: GitHub.com`). Moving behind Cloudflare Pages/Workers would enable cookie-free Cloudflare Web Analytics and HTTP security headers (`CSP`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`).
- AI crawlers: Search and user-directed retrieval bots (`Googlebot`, `Bingbot`, `OAI-SearchBot`, `ChatGPT-User`, `Claude-SearchBot`, `Claude-User`, `PerplexityBot`, `Perplexity-User`) explicitly allowed; automated training crawlers (`GPTBot`, `ClaudeBot`, `CCBot`, `Meta-ExternalAgent`, `Applebot-Extended`, `Google-Extended`) disallowed in `robots.txt` (Jason, 2026-12-12).
- Performance budget: Skill defaults (`< 1 MB` total, `< 150 KB` JS, self-hosted WOFF2 fonts with metric-matched fallbacks, zero Google Fonts runtime requests).
- Supported browsers: Current Chromium, Safari, and Firefox on phone, tablet, laptop, and desktop; full readable content with JavaScript disabled.
- Search visibility by route class: `/`, `/camstack/`, `/volleytally/`, and `/volleytrack/` legal/help routes indexable; `404.html` `noindex,follow`; internal docs and tooling excluded via `_config.yml`.
- Dark mode: Light-first (`#F7F5F2`) with intentional Dark Anchor (`#35312E`) contrast bands; no user-toggled dark theme.
- Pipeline products: Active pipeline products (`DriveLogging` beta, `Vibral` web player / iOS waitlist, `SundaySent` interest signup, `VolleySignal` coming soon) are listed with honest status labels alongside shipped products.
- Binary downloads: Large app installers (starting with CamStack `.dmg` and `.zip`) are hosted in Cloudflare R2 bucket `harpelle-downloads` and served via custom domain `https://downloads.harpelle.com/<product>/<filename>` instead of committing binaries to git or relying on third-party release hosts (Jason, 2026-12-12).

## Do not
- Do not use em dashes in copy, titles, metadata, or `llms.txt`.
- Do not promote VolleyTrack or mention analytics/stats analysis on `/` or `/volleytally/`.
- Do not claim affiliate status with PTZOptics (always keep `"Not affiliated with PTZOptics."` on `/camstack/`).
- Do not load runtime fonts from external CDNs like `fonts.googleapis.com`.
- Do not publish internal repo files (`status/`, `workers/`, `scripts/`, `SITE.md`, `DESIGN.md`, `STATUS.md`).

## History
- 2026-08-29: Studio Home v2 launched on GitHub Pages.
- 2026-11-21: `DESIGN.md` Balanced Craft contract and contrast/touch-target alignment merged (PR #16).
- 2026-12-12: Full audit, `SITE.md` created, `/camstack/` showcase/download page built, `parfectputt.com` links updated, pipeline products added, `404.html` and `manifest.webmanifest` added, subpage Google Fonts replaced with self-hosted WOFF2, contrast/focus/320px/768px/em-dash fixes applied (`feat/harpelle-refresh-camstack`).
