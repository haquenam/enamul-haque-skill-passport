# Skill Passport branding alignment — 24 December 2026

Decision: Enamul Haque approved the homepage and assessment hub design preview v0.1 on 24 December 2026. Apply the approved Digital Home editorial identity across the Skill Passport website without changing operational behaviour.

## Scope
- Reorganise the homepage around assessments and certificate verification, retaining all learning resource destinations.
- Render the CSE assessment hub as a static page using the approved design and original six module cards, descriptions, exam criteria and destinations.
- Add a shared official website, Learning and Academy return-navigation bar to all 14 existing HTML pages.
- Apply editorial styling to existing assessment and verification interfaces.
- Keep certificate artwork, export canvas, inline scripts, form controls, registry scripts, question banks and data unchanged. Certificate display pages receive only shared navigation, hidden during print. External Google Apps Script applications are outside this repository and are unchanged.

## Evidence
- Baseline main commit: 604b18a1b8293e805762cf2f8d0ddae7fb7bfeda.
- 14/14 HTML pages contain the three parent-navigation links.
- Six CSE module cards, four live certificate examination labels.
- Original homepage and CSE hub anchor and link destinations preserved; all static local page and fragment links validated.
- 12 other HTML bodies can be restored byte-for-byte after removing the added navigation and stylesheet references; original form controls and scripts match exactly.
- Eight inline JavaScript blocks syntax-checked with Node.
- Browser rendering and live end-to-end exam or certificate issuance tests not performed; local Chromium binary is unavailable. No live learner records accessed or submitted.
- Risk: CSS changes may affect visual presentation. Desktop and mobile review and authorised non-production assessment/certificate smoke testing remain release gates.

## Release and rollback
Use feature branch and pull request. Main remains unchanged pending release acceptance. If regression is discovered after release, revert the branding commit/merge; do not alter learner data or certificate records. No DNS, external Apps Script, backend or WordPress change is required.
