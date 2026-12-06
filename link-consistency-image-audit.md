# Link, Consistency & Image SEO Audit — Dev9b (f9xr.org/dev9b)
**Date:** 2 Dec 2026 · **Scope:** all 269 built HTML pages in `public/` (full build), 22,322 link instances (2,186 unique), 1,898 `<img>` tags (332 unique sources). Live spot-checks via HTTP fetch.

---

## 1. Broken Links Audit

### Internal links
- **0 real broken internal links** across 1,124 unique internal URLs.
- One flagged item is a **false positive**: `/video/my-demo.mp4` in `/dev9b/p/useful-shortcodes-for-dev9b-articles/` is inside a code sample documenting syntax, not a rendered link.
- **5 genuinely broken links** — all in `/dev9b/p/apify-mcp-guide-ai-automation-workflow/`, pointing at posts that don't exist (planned but never published):
  - `/dev9b/p/top-mcp-servers-every-marketer-should-use/`
  - `/dev9b/p/ai-agents-automate-business-marketing-workflow/`
  - `/dev9b/p/best-claude-connectors-for-marketers-2026/`
  - `/dev9b/p/block-ai-crawlers-on-your-site/`
  - `/dev9b/p/pabbly-connect-social-media-automation-guide/`
  - **Fix:** publish these posts or remove the links (each currently lands on the 404 page).
- Cross-repo links to the root site (`f9xr.org/articles/…`, `/troolify/`, `/resumio/`, `/boredpup/`, `/directories/`, `/seo-audit-report-skill/`) verified **live (HTTP 200)** on the deployed root domain — not broken, but they break in local builds of this repo alone.

### External links
- 565 unique external URLs. Automated HTTP checking was blocked in this environment (sandbox); **verified by live fetch:** freebuff.com, neuform.ai, affonso.io, supastarter.dev, f9xr.org cross-links — all 200.
- Full list saved at `%TEMP%\dev9b-ext.txt` for periodic checking (recommend the Linkinator/Screaming Frog scheduled run noted below).
- No `http://` external links, no link farms, no `rel=nofollow` abuse detected on sampled content.

---

## 2. SEO Information Consistency Audit (269 pages)

| Check | Result |
|---|---|
| Titles present / unique | 269/269 · 2 duplicate pairs (see below) |
| Titles ≤ 60 chars | 269/269 ✅ |
| Meta descriptions present / unique | 269/269 ✅ · 0 duplicates |
| Descriptions ≤ 170 chars | 269/269 ✅ |
| Self-referencing canonical | 269/269 ✅ (404 canonicals to home — intentional) |
| title == og:title | 269/269 ✅ |
| description == og:description | 269/269 ✅ |
| Canonical/og:url protocol consistent | 269/269 ✅ **in this build** (live deploy still http — see fix) |
| Twitter card | 269/269 `summary_large_image` ✅ |
| Exactly one H1 | 267/269 (archives + search have 0 — acceptable utility pages) |
| noindex applied correctly | 19 pages (404, search, deep pagination) ✅ |

**Findings:**
1. **[Medium] Live site still serves http:// sitemap/og/JSON-LD URLs** — root cause confirmed: GitHub Pages `site_url` is `http://f9xr.org/dev9b`, and `deploy.yml` passed it to `--baseURL`, overriding the config. **Fixed in commit `eff7ee2`** (hardcoded `--baseURL "https://f9xr.org/dev9b/"`). Deploys after push will be protocol-consistent. Also fix the Pages site_url setting to `https://f9xr.org/dev9b` in repo Settings → Pages.
2. **[Low] Duplicate titles across category/tag namespaces:** "AI Tools - F9XR's Dev9b" exists as both `/categories/ai-tools/` and `/tags/ai-tools/` (same for "SaaS Tools"). Distinct URLs and content, so not duplication — but consider suffixing tag pages ("…Tag Archive") to differentiate in SERPs.
3. **[Low] `geo.region NO / Norway`** meta and `addressCountry: NO` in Organization schema — intentional or leftover? If F9XR is not Norway-based, remove (misleading entity data for AI extraction).
4. **[Low] dateModified vs sitemap lastmod** use GitInfo — consistent, verified.

---

## 3. Image SEO Audit (1,898 img tags, 332 unique images)

| Check | Result |
|---|---|
| Alt attribute present | **1,898/1,898 (100%)** ✅ |
| Alt is descriptive (no filename-ish alt, no placeholder) | ✅ 0 offenders |
| width/height attributes | **1,598/1,898** — **300 tags missing** (all from the 93 "Related content" card thumbnails in `layouts/_partials/seo/related-posts.html`, which use CSS `width:100%;height:150px` but no HTML attrs → CLS contributor) |
| Lazy loading | 1,805 lazy / 93 eager (heroes + above-fold) — correct split ✅ |
| fetchpriority="high" | 93 (LCP images only) ✅ |
| Formats | 592 jpg · 137 png · 9 webp · 3 svg — Hugo image pipeline generates resized `_hu_` variants ✅ |
| Largest images | 566 KB (skelementor customize-after) — acceptable; PNG→WebP conversion for content screenshots would cut ~30–50% |
| Filenames | 2 offenders: `MainOmniRoute.png` (uppercase), `GitHub-Mark_…png` (auto-generated hash name) — rename for readability |
| Image sitemap | **None** — sitemap-image.xml is declared only in the *root* site's robots.txt and 404s there; Dev9b has no image sitemap at all (optional; only worth it if image traffic matters) |
| og:image dimensions | width/height emitted on pages with featured images ✅ |

---

## Priority fixes
1. **P1** — Push commits `814c54e` + `eff7ee2` (blocked: no git credentials in this environment) → fixes live http:// URL inconsistency everywhere.
2. **P2** — Fix the 5 phantom links in `content/post/apify-mcp-guide-ai-automation-workflow/index.md`.
3. **P2** — Add `width`/`height` (or `aspect-ratio`) to the 93 related-content thumbnails (CLS).
4. **P3** — Suffix tag-page titles; review the Norway geo signals; rename 2 image files.
5. **P3** — Add a scheduled link check (e.g., Linkinator in CI) using the saved external URL list.
