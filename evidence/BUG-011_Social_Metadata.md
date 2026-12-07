# BUG-011 – Social-share and canonical metadata

> Text evidence captured on 7 Dec 2026 from retrieved page content. No screenshot exists for this item because no browser session was available. Re-capture a screenshot in Chrome before relying on it.

`og:url` is `https://cynbit.in` (the homepage) on every page retrieved except /bitelevate.

| Page | og:title / og:description | og:image |
|---|---|---|
| / | home | logo-official.png |
| /contact, /services, /products, /case-studies, /impact, /privacy, /bitelevate/paths, case study detail | homepage defaults (title and description) | logo-official.png |
| /careers (stored 21 Oct), /story, /team, /navigation, /diaries | page title, but `og:url` still homepage | logo.svg (SVG) |
| /bitelevate | own title / description, `og:url` and `canonical` = https://cynbit.in/bitelevate | /images/og-bitelevate.png |
| blog posts | own og:title, no og:url | Unsplash photo; but twitter:title/description/image are homepage defaults |

Other points seen:
- Fetching `https://cynbit.in/bitelevate` ended at `https://www.cynbit.in/bitelevate`, so the BitElevate canonical points at a URL that redirects back to the page itself.
- BitElevate sets `twitter:creator` to `@cynbit`; every other page uses `@Cynbit_in`, which is also the handle in the footer X link.
- No `canonical` tag appeared in the head of any other page retrieved.
- Several pages were served from stored copies of different dates, so pages that look different may reflect different deployments.
