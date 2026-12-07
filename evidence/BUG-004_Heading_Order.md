# BUG-004 – Heading order

> Text evidence captured on 7 Dec 2026 from retrieved page content. No screenshot exists for this item because no browser session was available. Re-capture a screenshot in Chrome before relying on it.

Heading order as it appears in the retrieved markup (DOM order). Confirm in DevTools / the accessibility tree.

/bitelevate (stored copy, 25 Nov 2026):
```
## BitElevate
# Stop Watching Tutorials. Start Doing the Work.
```
Footer on every page retrieved: `#### Explore`, `#### Impact`, `#### Stay Connected`, `##### Subscribe to our Briefing`.
Example: on /contact the last content heading is `## Ready to construct?` (H2), followed directly by the H4 footer headings, so H3 is skipped.
