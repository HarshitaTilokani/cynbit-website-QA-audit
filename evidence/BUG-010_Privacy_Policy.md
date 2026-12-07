# BUG-010 – Privacy policy vs data actually collected

> Text evidence captured on 7 Dec 2026 from retrieved page content. No screenshot exists for this item because no browser session was available. Re-capture a screenshot in Chrome before relying on it.

/privacy (stored copy, 5 Dec 2026), "Last updated: May 20, 2026":
- Section 1: collects "the minimum information", typically name, email and professional context
- Section 4: names Resend (email) and Prisma (database) as partners
- Section 5: requests go to opportunities@cynbit.in
- No mention of payments, retention period, or any other processor

What the forms ask for:
- /careers/qa-testing-intern: full name, email, phone, WhatsApp, date of birth, gender, qualifications and scores, notice period, current city, permanent address, resume/portfolio link, LinkedIn
- /internship: same personal details plus permanent residential address
- /bitelevate: payment through Cashfree (UPI / cards / net banking)

Consent wording:
- Careers form: checkbox text says data will be processed for review, and links to /terms (Terms & Conditions), not /privacy
- Newsletter block on /blog: "By subscribing, you agree to our Privacy Policy." - "Privacy Policy" is plain text in the retrieved markup (no link). Confirm in the DOM.
