# Cynbit Website QA Audit

QA assessment of https://www.cynbit.in/ for the QA Testing Intern role at Cynbit Technologies.

## What this is
A review of the public website covering content, links, forms (as far as safe), metadata, accessibility markup and basic security observations. Findings are written up as three documents plus supporting evidence.

## Scope
About 20 distinct pages were opened: home, services, products, case studies (list + 1 detail), BitElevate (program, learning paths, student diaries), student internship, careers (list + 1 role), blog (list, pagination, 1 filter, 2 posts), story, team, impact, contact, privacy, navigation map.
Not opened: Terms, Cookies, 11 of 12 case studies, 19 of 20 career role pages, individual diary entries, most blog posts.

## Method
Each page was retrieved and read as rendered text together with its head metadata (title, description, Open Graph tags) and link targets. Link destinations, labels, form fields, headings and cross-page consistency were compared against what a visitor would expect. Some pages came back as stored copies dated 14 Oct - 5 Dec 2026; dates are listed in the audit report.

**This was not a live browser session.** Responsive testing at the five required viewports, keyboard/focus testing, colour contrast, Lighthouse, network inspection, form submission/validation and back/forward behaviour are all marked **Not Tested**. No screenshots were taken; `evidence/` holds text captures of what was returned for each bug. Screenshots should be added from a browser before the findings are treated as final.

## Tools
Page retrieval (text, head metadata, link targets); manual comparison across pages. Chrome DevTools, Lighthouse and device emulation were not available in this run.

## Deliverables
| File | Contents |
|---|---|
| `QA_Audit_Report.md` | Scope, method, environment, execution summary (39 checks), user journeys, limitations |
| `Bug_Issue_Report.md` | 12 reported issues with reproduction steps, severity/priority, plus potential risks and observations |
| `Improvement_Recommendations.md` | Fixes grouped by priority and area, linked to bugs where applicable |
| `evidence/` | One text capture per bug (`BUG-001` ... `BUG-012`) |

## Structure
```
cynbit-website-qa-audit/
├── README.md
├── QA_Audit_Report.md
├── Bug_Issue_Report.md
├── Improvement_Recommendations.md
└── evidence/
    └── BUG-001_... to BUG-012_...
```

## Limitations
- Static review only; no interactive browser testing (see above).
- Several pages were stored copies, so a few findings need a live re-check.
- Form submissions, payment and newsletter sign-up were not attempted.
- Claims on the site (user counts, certifications, placement rates) could not be verified.
