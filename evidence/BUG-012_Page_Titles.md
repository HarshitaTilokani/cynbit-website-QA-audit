# BUG-012 – Page titles and descriptions

> Text evidence captured on 7 Dec 2026 from retrieved page content. No screenshot exists for this item because no browser session was available. Re-capture a screenshot in Chrome before relying on it.

Duplicated brand name in `<title>`:
- /careers: "Careers | Cynbit Technologies | Cynbit Technologies"
- /contact: "Contact Us | Cynbit Technologies - AI & Software Solutions | Cynbit Technologies"
- / : "Cynbit Technologies | AI Automation & Software Solutions Jaipur | Cynbit Technologies"
- Same pattern on /privacy, /story, /team, /navigation, /blog, /internship

Generic homepage title used instead of a page title: /diaries, /case-studies, /case-studies/wizhealth-ai-diagnostic.

Missing description: /internship head contained only the viewport tag (no description, no Open Graph). /diaries, /case-studies and the case study detail reuse the homepage description.

Encoding: in the stored copies of /blog (18 Oct) and /diaries (15 Oct) the title / og:title contained a literal `&amp;` ("Insights &amp; Ideas ...", "AI Automation &amp; Software ..."). /blog?page=5 showed a plain `&`. Check the browser tab title to see whether the entity is really shown.
