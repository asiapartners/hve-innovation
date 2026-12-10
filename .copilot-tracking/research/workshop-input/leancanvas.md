<!-- markdownlint-disable-file -->
# Lean Canvas: LicenseCreator

> Status: DRAFT for human review. Workshop input only; not a licensing decision.

- [ ] Reviewed and validated by a qualified human reviewer

| Field | Value |
|-------|-------|
| Session | LicenseCreator (.copilot-tracking/research/2026-12-10/LicenseCreator-session-context.md) |
| Use case | Per-user M365 license fit, security and compliance add-ons, and Microsoft Copilot readiness |
| Evidence | Six M365 admin center usage reports (30-day period, refreshed 2026-11-30), use case context.txt, and Client User List - Sample 35 Users (v2).xlsx in .copilot-tracking/research/workshop-input/m365-usage-reports/; Microsoft Learn retrieved 2026-12-10 |
| Framing | Internal license optimization (D1) |
| Research record | .copilot-tracking/research/2026-12-10/licensecreator-lean-canvas-research.md |
| Date | 2026-12-10 |

Label key: **Fact** = evidence-backed, cited by ID from the research record. **Assumption** = plausible but unverified; validate in the workshop. **Unknown** = no evidence; follow up. All figures are aggregates; no per-user data is included.

## 1. Problem

* **Fact:** 35 users (1 deleted) hold 19 distinct license combinations across 9 base plans, mixing Business (20 seats) and Enterprise (15 seats) families (C3).
* **Fact:** Licensed capabilities go unused: Viva Engage 0 of 35 active; OneNote no use on any platform; 6 of 33 Teams-licensed users inactive in Teams (C4, C5).
* **Fact:** 3 of 27 users on desktop-app plans used Office only on web or mobile, or not at all, in 30 days (C5).
* **Fact:** Security and compliance add-ons are sparse and uneven: 3 users have E5 Information Protection and Governance; no E5 Security, Defender, or Entra ID P2 add-ons are assigned (C3, W2).
* **Fact:** 2 mailboxes are at 80% or more of quota, including one on a 50 GB plan (C8).
* **Fact:** Requirements and licenses diverge: 4 users are frontline-eligible but only 1 F3 seat is assigned; 4 users handle highly sensitive data but 3 hold E5 Information Protection and Governance; 1 user needs Teams Phone and no Teams Phone license is assigned (C3, C14).
* **Assumption:** Licenses were assigned by request or history rather than by role, leading to over- and under-licensing.

Existing alternatives:

* **Assumption:** Manual review of admin center reports and spreadsheets; ad hoc reseller recommendations.

## 2. Customer Segments

**Fact (decision D1):** The customer is this organization (internal license optimization).

By department and business requirement (C13, C14):

* **Fact:** 35 users across 18 departments; largest are Finance (4), Sales (4), and Engineering (3).
* **Fact:** Device or identity management needed: 14 users.
* **Fact:** Highly sensitive data: 4 users (Finance 2, Legal 1, Executive Office 1).
* **Fact:** Frontline-eligible: 4 users (Warehouse 2, Retail Operations 1, Field Service 1).
* **Fact:** Executives: 3 users; privileged admin: 1 (IT); Teams Phone: 1; Power BI Pro: 1.
* **Fact:** 16 users have no flagged special requirement (C14).

By usage pattern (C3, C5):

* **Fact:** Desktop knowledge workers: 24 users on Windows desktop apps.
* **Fact:** Web or mobile-only users: 10 users, including all Business Basic, Office 365 E1, and F3 seats.
* **Fact:** Current Copilot users: 4.
* **Assumption:** Copilot candidates: about 14 users match current Copilot holders' engagement, but Teams values are templated in this sample (C6, C10).

Internal stakeholders:

* **Assumption:** IT administration (assignment), finance (spend), and security and compliance owners.

Early adopters:

* **Assumption:** IT and the 4 sensitive-data users, where the security-coverage gap is clearest.

## 3. Unique Value Proposition

* **Assumption:** One per-user view that combines actual app usage, business role, security and compliance need, and Copilot readiness into a single, cost-justified license recommendation.
* **Fact:** All base plans present are eligible Copilot prerequisites, so value lies in readiness and targeting, not eligibility (W1, W3).

## 4. Solution (Core Offering)

* **Assumption:** Ingest standard M365 usage reports (the six used here) and join per user.
* **Assumption:** Classify users into usage personas and flag right-size candidates (unused workloads, desktop versus web-only, mailbox capacity).
* **Assumption:** Map security and compliance need by role or data sensitivity to Business Premium, E3, or E5-level capabilities (W2, W4).
* **Assumption:** Score Copilot readiness from engagement and data-governance readiness (W3).
* **Fact:** Role and requirement inputs are available from the client user list (department, job title, and requirement flags) (C13, C14).

## 5. Channels

* **Assumption:** Internal workshops and review sessions with IT, finance, and security owners.
* **Assumption:** Recommendations delivered as a per-user license register, applied through the Microsoft 365 admin center at renewal or true-up.
* **Unknown:** Renewal or true-up date that sets the timing for changes.

## 6. Revenue Streams

Internal framing (D1): value is measured as cost avoidance and better coverage, not revenue.

* **Assumption:** Savings from removing or downgrading unused or over-tiered licenses (see Key Metrics baselines).
* **Assumption:** Risk reduction from closing security and compliance gaps where roles justify higher tiers.
* **Assumption:** Productivity gains from targeted Copilot assignment.
* **Unknown:** License prices and contract terms; no pricing evidence supplied, so savings cannot be quantified.

## 7. Cost Structure

* **Fact:** Inputs needed per assessment: six admin center report exports plus a client user list with roles and requirements (C3 to C9, C13).
* **Assumption:** Analyst effort to join reports, obtain role data, and review recommendations.
* **Assumption:** Data-protection overhead: exports contain identifiable user data because report concealment was turned off (W6).
* **Unknown:** Current license spend and unit prices.

## 8. Key Metrics

Baselines from evidence (30-day period, refresh 2026-11-30):

| Metric | Baseline | Label | Evidence |
|--------|----------|-------|----------|
| Distinct license combinations | 19 for 35 users | Fact | C3 |
| Teams-licensed users with no Teams activity | 6 of 33 | Fact | C4 |
| Desktop-plan users without desktop use | 3 of 27 | Fact | C5 |
| Licensed but unused workloads | Viva Engage, OneNote | Fact | C4, C5 |
| Mailboxes at 80% or more of quota | 2 | Fact | C8 |
| Users with E5 security or compliance add-ons | 3 (compliance only) | Fact | C3 |
| Copilot seats | 4 | Fact | C3 |
| Frontline-eligible users on an F-plan | 1 of 4 | Fact | C3, C14 |
| E5 compliance add-on seats versus sensitive-data users | 3 seats for 4 flagged users | Fact | C3, C14 |
| Teams Phone needs without a Teams Phone license | 1 | Fact | C3, C14 |
| Target values and cost savings | Not set | Unknown | none |

## 9. Unfair Advantage

* **Assumption:** Internal context no outside party has: knowledge of roles, data sensitivity, and business priorities to combine with usage telemetry.
* **Unknown:** Whether existing Microsoft admin tools already cover enough of this; not researched.

## Data Quality and Handling Notes

* **Fact:** The dataset is a 35-user sample scenario (file title and answer-key sheet), which explains templated Teams values (C6, C13). Figures describe the scenario, not a live tenant.
* **Fact:** The client user list includes answer-key columns (Expected Licence, Expected Change). This canvas does not use them, so the workshop exercise is not pre-empted (D4).
* **Fact:** Evidence covers 30 days only; seasonal use is not visible (C5).
* **Fact:** The evidence folder is not excluded by .gitignore (C12). Exclude it before committing.

## Follow-Up Items

| ID | Item | Owner |
|----|------|-------|
| D1 | Framing confirmed: internal optimization (2026-12-10) | user |
| D2 | Role source confirmed: Client User List - Sample 35 Users (v2) | user |
| D3 | Resolved: sample scenario data | evidence |
| D4 | Confirm answer-key columns stay excluded from the canvas | reviewer |
| F1 | Supply pricing or contract data for cost and savings blocks | user |
| F2 | Export 90- or 180-day reports for a live tenant before real decisions | user |
| F3 | Gitignore or relocate identifiable evidence | user |
