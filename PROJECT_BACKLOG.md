# Information Matters Knowledge Hub — Build Register
Date: 11 December 2026. Status: initial prototype created; not deployed.

| ID | Deliverable | Status | Next action |
|---|---|---|---|
| HUB-001 | Working name and visual identity | Created — provisional | Check domain, trademark and name conflicts. |
| HUB-002 | Information architecture | Created — initial | Refine taxonomy/navigation. |
| HUB-003 | Responsive homepage | Created — prototype | Browser-test mobile/tablet/desktop. |
| HUB-004 | Core section pages | Created — scaffold | Populate verified resources and original content. |
| HUB-005 | Resource catalogue | Created — 9 source records | Add more verified resources with provenance. |
| HUB-006 | GitHub Pages integration | Blocked | Connected GitHub search did not expose the portfolio repository. |
| HUB-007 | Original guides/templates | Planned | Build first CDE/document-control checklist and TIDP/MIDP resource. |
| HUB-008 | Podcast cross-linking | Planned | Add validated public episode links. |
| HUB-009 | Accessibility, SEO and link QA | Pending | Run systematic checks before deployment. |
| HUB-010 | Affiliate monetisation | Deferred | Only after useful free content is live. |

QA: homepage, shared stylesheet/script, logo SVG, five section pages and JSON seed created. Semantic landmarks, skip link, responsive breakpoints and reduced-motion handling included. External links not yet added; external URL verification not applicable. Browser rendering and cross-device testing remain pending.


## Research and QA update — 11 December 2026
- Added `RESEARCH_001_STANDARDS_SOURCES.md` and five structured starting records to `data/resources.json`.
- Official NSAI, UK BIM Framework and buildingSMART endpoints were located and checked; generic ISO catalogue retained without asserting a specific current edition.
- Local navigation check: PASS (0 missing local targets).
- JSON parse check: PASS.
- Browser rendering, accessibility audit, mobile testing and individual external-link rechecks remain pending.

- Added ISO 19650-1 and -2 published edition records and separate second-edition draft records; the page explicitly distinguishes draft from published status.


## Independent brand and Cloudflare deployment update — 11 December 2026
- Public identity set to Information Matters Editorial Desk; About page and editorial policy updated.
- Cloudflare Pages deployment guide created for a separate GitHub repository, root-level static site, `main` branch, `exit 0` build command and `/` output directory.
- Added baseline security headers, `robots.txt` and a custom 404 page.
- Deployment remains blocked pending repository access through the connected GitHub integration, Cloudflare account authorisation, and final domain selection/registration.
- No account permissions, domain purchase or paid service has been initiated.
