# BUG-003 – Blog filters do not cover post categories; dates ambiguous

> Text evidence captured on 7 Dec 2026 from retrieved page content. No screenshot exists for this item because no browser session was available. Re-capture a screenshot in Chrome before relying on it.

Filter chips on /blog: All Insights, IT Strategy, Marketing, Education, Cloud Architecture, Community.

Category labels on cards / post pages that have no chip:
- Web Development (card: "Top Web Development Trends in 2026")
- AI Chatbots (card: "Future of AI-Powered Customer Support Systems")
- Business Automation (card: "How Small Businesses Can Automate Operations Using AI")
- AI Agents (post page: /blog/ai-agents-business-operations, links to `/blog?category=AI Agents`)
- AI Automation (post page: /blog/ai-automation-trends-2026)

Date format on cards: "Apr 26", "Mar 26", "Feb 26", "Jan 26", "Jan 26" (page 1); "Aug 24" (page 5); "Nov 24" (Community filter).
These are month + two-digit year, but read like a day of the month. Post pages use full dates (e.g. "October 13, 2025").

Checked and working: /blog?category=Community returns "Showing 1 insight in Community" with a "Clear filters" link.
