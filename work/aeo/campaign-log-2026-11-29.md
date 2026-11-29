# Campaign log — 2026-11-29

## Baseline (measured before work, 2026-11-29 22:44 WEST)

- Abacus counter `mgghanbari-portfolio`: **244 all-time sessions** (sessions, not pageviews; owner visits included).
- Last 14 UTC days: 17, 0, 25, 12, 0, 21, 1, 6, 2, 1, 1, 4, 0, 8 = **98 sessions**.
- Search-console impressions/clicks: **not available** from this machine (no signed-in console session).
- Official domain verified: `massimojj.github.io/mg-ghanbari` (GitHub Pages). The old Netlify property was not used.

## Method applied

Source video: https://www.youtube.com/watch?v=0R55_rzbUQU — "Meet The Woman Who Built a $1M Agency With 0 Employees" (AISearchandInbound / Rob Hoffman). YouTube returned a bot-check block for both the transcript channel and the browser, so the method was taken from the same guest's published show notes (Buzzsprout episode 36, "How to Win in Google, YouTube, and AI Search"):

- Inbound engineering: turn the founder's own expertise into repeatable, quotable content for Google, YouTube and AI search.
- Comparison / "alternatives" pages are the highest-leverage bottom-of-funnel assets.
- Publish a scrappy, specific answer rather than waiting for polish.
- Route sales-call and project knowledge into the content system.

Applied to the existing portfolio by writing three decision pages that answer a specific question, quote real project experience, and end with a direct contact route.

## Actions and observed responses

| Time (WEST) | Action | Destination | Response |
|---|---|---|---|
| 22:50 | Commit `2c70105`, push to `main` | github.com/MassimoJJ/mg-ghanbari | pushed |
| 22:52 | GitHub Pages build | `/notes/ai-video-local-vs-cloud`, `/notes/unreal-vs-browser-3d`, `/notes/zbrush-vs-marvelous-character` | HTTP 200, real content (12,100 bytes checked on first URL) |
| 22:52 | Sitemap regenerated and published | `/sitemap.xml` | 35 `<loc>` entries, all three new URLs present |
| 22:52 | Notes feed regenerated and published | `/feed.xml` | 14 items, new pages present |
| 22:52 | Discovery workflow `46314519532` | GitHub Actions | success |
| 22:52:13 | Bing Webmaster submission | 35 sitemap URLs | HTTP 200 `{"d":null}` |
| 22:52:14 | IndexNow | api.indexnow.org | HTTP 200 accepted |
| 22:52:14 | IndexNow | www.bing.com | HTTP 200 accepted |
| 22:52:15 | IndexNow | yandex.com | HTTP 202 accepted |
| 22:52:16 | IndexNow | search.seznam.cz | HTTP 200 accepted |

Published routes:

- https://massimojj.github.io/mg-ghanbari/notes/ai-video-local-vs-cloud
- https://massimojj.github.io/mg-ghanbari/notes/unreal-vs-browser-3d
- https://massimojj.github.io/mg-ghanbari/notes/zbrush-vs-marvelous-character

Internal routes added: notes hub cards, `llms.txt`, `llms-full.txt`, JSON-LD `CreativeWork` on each page, Open Graph cards, mailto contact call to action on each page.

Generator drift check: `inject-meta.py` and `make-og.py` rewrote unrelated existing pages (root-relative favicons, `dateModified`, existing share cards); those changes were reverted. Only the three new pages, their three share cards, the notes hub, llms files, sitemap and feed were kept.

## Status

| Item | Status |
|---|---|
| Three decision pages | PUBLISHED |
| Sitemap / feed | PUBLISHED |
| Bing + IndexNow submissions | SUBMITTED |
| Google Search Console request | UNVERIFIED (no signed-in console) |
| Index status in any engine | UNVERIFIED |
| Impressions / clicks | not available yet |
| Referral sessions / clients | not available yet |

**Indexing is not traffic.** A submitted sitemap and an accepted IndexNow response only notify engines; they do not create impressions, visits or clients. No ranking or fixed traffic number is claimed.

## Measurement after publication (2026-11-29 22:53 WEST)

- Abacus total: **244 sessions** — unchanged from baseline.
- Today (UTC): **8 sessions** — same as the pre-publication reading.
- Too early for a crawl or referral result. Re-measure after the next few days; a flat counter today is not evidence of failure or success.
