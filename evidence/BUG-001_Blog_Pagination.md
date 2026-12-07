# BUG-001 – Blog pagination has no boundary handling

> Text evidence captured on 7 Dec 2026 from retrieved page content. No screenshot exists for this item because no browser session was available. Re-capture a screenshot in Chrome before relying on it.

| URL | What was returned |
|---|---|
| /blog (stored copy, 18 Oct 2026 19:07 UTC) | Pagination block: "Previous Page" -> `/blog?page=0`; numbered links 1-5; "Next Page" -> `/blog?page=2` |
| /blog?page=0 | Empty state: "No insights matching your criteria were found." + "Browse all stories" link. Filter bar still shown |
| /blog?page=5 | One card only (IT Strategy, "Why "Efficiency" is Killing Your Digital Transformation.", Elena Vance, Aug 24). Previous -> `?page=4`, Next -> `?page=6` |
| /blog?page=6 | Same empty-state message. Previous -> `?page=5`, Next -> `?page=7` |

Numbered links stop at 5, but Next keeps generating new URLs (7, 8, ...), each of which would show the empty state.
