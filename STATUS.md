# harpelle.com studio home

Updated: 2026-12-12 16:12 CST

**Stage:** `almost done`

Studio refresh, `/camstack/` showcase and download page, `parfectputt.com` link migration, SEO/AEO and `robots.txt` updates, self-hosted subpage fonts, contrast/focus/320px/404 fixes, and em-dash sweep are ready on feature branch `feat/harpelle-refresh-camstack`.

## Needs Jason
1. Upload the notarized `CamStack-1.2.dmg` (6.0 MB) and `CamStack-1.2-macOS.zip` (5.4 MB) from `~/Library/Mobile Documents/com~apple~CloudDocs/Livestream Assets/CamStack 1.2 Distribution/` to your public download host (for example Cloudflare R2 or a public GitHub Release) and replace the two `https://downloads.harpelle.com/camstack/...` placeholder URLs in `camstack/index.html`.
2. Review `feat/harpelle-refresh-camstack` and merge to `main` when ready to publish.
3. Optional follow-up: move or proxy `harpelle.com` behind Cloudflare Pages/Workers if you want HTTP security headers (`CSP`, `nosniff`, `Referrer-Policy`) and cookie-free Cloudflare Web Analytics (raw GitHub Pages does not emit custom headers).

## Delegable to another tool
- None.
