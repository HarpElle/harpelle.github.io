# harpelle.com studio home

Updated: 2026-12-12 17:45 CST

**Stage:** `almost done`

Studio refresh, `/camstack/` showcase and download page (wired to Cloudflare R2 bucket `harpelle-downloads` on `https://downloads.harpelle.com/camstack/` hosting the Apple-notarized DMG and ZIP), `parfectputt.com` link migration, SEO/AEO and `robots.txt` updates, self-hosted subpage fonts, contrast/focus/320px/404 fixes, and em-dash sweep are committed on feature branch `feat/harpelle-refresh-camstack`.

## Needs Jason
1. Review `feat/harpelle-refresh-camstack` (or push and open a PR) and merge to `main` when ready to publish.
2. Optional follow-up: move or proxy `harpelle.com` behind Cloudflare Pages/Workers if you want HTTP security headers (`CSP`, `nosniff`, `Referrer-Policy`) and cookie-free Cloudflare Web Analytics (raw GitHub Pages does not emit custom headers).

## Delegable to another tool
- None.
