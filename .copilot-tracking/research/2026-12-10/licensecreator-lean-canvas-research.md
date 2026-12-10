<!-- markdownlint-disable-file -->
# Task Research: LicenseCreator Lean Canvas

| Field              | Value                    |
|--------------------|--------------------------|
| Date               | 2026-12-10               |
| Researcher / agent | rpi-research (RPI Agent) |
| Output mode        | analysis                 |

> Status: DRAFT for human review. Evidence is summarized as aggregates only; no names, UPNs, site URLs, or per-user rows are recorded.

- [ ] Reviewed and validated by a qualified human reviewer

## Executive Summary

* Bottom line: Usage reports plus the client user list support a lean canvas for internal license optimization in a 35-user sample scenario: 19 license combinations, measurable under-use, and requirement-to-license mismatches (frontline, sensitive data, Teams Phone). Pricing is the main remaining unknown.
* Why this matters: The canvas is ready as workshop input; quantified savings and per-user recommendations still need pricing data and the workshop exercise itself.
* Research status: Complete for the lean canvas draft (two cycles); cost and savings blocks partial (no pricing evidence).
* Confidence and uncertainty: High for counts within the sample scenario; low for Teams engagement and Copilot candidate counts because Teams values are templated; findings describe the scenario, not a live tenant.

## What You May Not Know

* The client user list workbook includes an answer key (Expected Licence, Expected Change). The canvas deliberately does not use those columns so it does not pre-empt the workshop exercise (D4, C14).
* The dataset is a 35-user sample scenario (C13), which explains the templated Teams values (C6).
* The usage reports alone contain no department or role; those come only from the client user list (C11, C13).
* The exports use identifiable-looking UPNs; Microsoft hides user names by default, and the evidence folder is not gitignored (W6, C12).
* Every base plan present is an eligible Copilot prerequisite, so readiness, not eligibility, is the question (W1, W3).

## Findings

### License estate is fragmented for a small user base

35 users (1 deleted) hold 19 distinct license combinations across 9 base plans: 20 Business-family seats (Basic, Standard, Standard without Teams, Premium) and 15 Enterprise-family seats (Microsoft 365 E3, Office 365 E3 and E1, F3, Apps for enterprise). Add-ons include 4 Copilot, 3 E5 Information Protection and Governance, 4 Teams Essentials, and single Power BI Pro, Visio Plan 2, and Planner and Project Plan 3 seats. This fragmentation is the clearest evidence-backed problem statement for the canvas.

* Questions: Q1
* Evidence state: Evidence-backed finding
* Evidence: C3
* Confidence and limits: High for counts as of the 2026-11-30 refresh; the report shows assignment, not purchase cost or contract terms.

### Measurable under-use exists in several workloads

* Viva Engage (Yammer) is licensed for all 35 users with no recorded activity; OneNote shows no use on any platform (C4, C5).
* 6 of 33 Teams-licensed users have no Teams activity date; 2 users have no Teams license (C4).
* 3 of 27 users on desktop-app-capable plans used Office only on web or mobile, or not at all, in the 30-day period; 10 users overall are web or mobile only (C5).
* Mailbox pressure is uneven: 6 mailboxes exceed 40 GB, and 2 are at 80% or more of their quota (one Business Premium, one Office 365 E1). Archives are enabled on 11 mailboxes, all on E3-family plans (C8).

These support "right-size by usage" candidates, not decisions: a 30-day window cannot show seasonal or role-required use.

* Questions: Q1, Q5
* Evidence state: Partially supported claim
* Evidence: C4, C5, C8
* Confidence and limits: High for counts; medium for the implication, because usage does not equal business need and role data is missing (C11).

### Security and compliance coverage is uneven and not role-driven in the evidence

Only 3 users hold E5 Information Protection and Governance; no E5 Security, Defender, or Entra ID P2 add-ons appear in assigned products (C3). Microsoft 365 E3 provides Entra ID P1 and basic threat protection, while E5 adds Entra ID P2 and full Defender XDR (W2). Business Premium includes Entra ID P1, Intune, and Defender for Business (W4), which is designed for organizations up to 300 users (W5). Whether any user needs a higher security tier cannot be determined without role, data-sensitivity, or risk inputs.

* Questions: Q1, Q3
* Evidence state: Partially supported claim
* Evidence: C3, W2, W4, W5
* Confidence and limits: Licensing facts are from Microsoft Learn retrieved 2026-12-10 and can change; security need is unknown.

### Copilot eligibility is universal; readiness signals are weak

Every base plan present is an eligible Microsoft Copilot prerequisite (W1). Copilot needs a Copilot license plus a qualifying base, an Exchange Online mailbox for mailbox-grounded experiences, and a secure and governed data foundation is recommended (W3). The 4 current Copilot holders are all desktop users who are active in Teams and organize meetings; 14 other users match that engagement profile (C10). Because Teams meeting values are templated (C6), that profile is a hypothesis, not a validated readiness score.

* Questions: Q3, Q5
* Evidence state: Unverified hypothesis
* Evidence: W1, W3, C6, C10
* Confidence and limits: Low for candidate counts; no Copilot usage report or data-governance evidence was supplied.

### Department, role, and business requirements are available from the client user list

The six usage reports contain no department or role (C11), but the supplied client user list gives department and job title for all 35 users across 18 departments (largest: Finance 4, Sales 4, Engineering 3) with 33 distinct job titles (C13). Its client input sheet flags business requirements: 14 users need device or identity management, 4 handle highly sensitive data (Finance, Legal, Executive Office), 4 are frontline-eligible (Warehouse, Retail Operations, Field Service), 3 are executives, and 1 each needs a privileged admin role, Teams Phone, or Power BI Pro; 19 users have at least one requirement (C14). Compared with assigned licenses: only 1 F3 seat exists for 4 frontline-eligible users, 3 E5 Information Protection and Governance add-ons exist for 4 sensitive-data users, and no Teams Phone license is assigned for the 1 user who needs it (C3, C14). These are mismatch signals, not per-user recommendations.

* Questions: Q1, Q2
* Evidence state: Evidence-backed finding
* Evidence: C11, C13, C14, C3
* Confidence and limits: High for counts in the sample scenario; the answer-key columns were deliberately not used (D4).

### Business model blocks rest on the internal framing, not evidence

The use case defines an assessment objective (C2). With D1 confirming internal optimization, revenue becomes cost avoidance and channels are internal, but no pricing, contract, or spend data exists to quantify either.

* Questions: Q4
* Evidence state: Unresolved possibility
* Evidence: C1, C2
* Confidence and limits: Framing confirmed by the user; quantities unknown.

## Recommendation and Alternatives

* Recommendation or decision state: Analysis mode; no implementation recommendation. D1 confirmed internal optimization framing.
* Rationale: Evidence supports the problem and persona blocks (C3 to C10); business-model blocks lack evidence (C2).
* What could change this result: role or department data, Microsoft pricing or contract data, confirmation that the reports are real tenant data, and the D1 answer.

| Option | Benefits | Costs and risks | Evidence | Disposition |
|--------|----------|-----------------|----------|-------------|
| Frame canvas as internal license optimization for this organization | Matches the use case text; metrics are cost and coverage | Revenue block becomes cost avoidance; smaller audience | C2 | selected (D1, user) |
| Frame canvas as a repeatable partner service (LicenseCreator) for customer tenants | Uses all canvas blocks naturally; workshop-friendly | Revenue, channels, and advantage are all assumptions | C1, C2 | rejected (D1, user) |

## Scope and Questions

* Goal: Draft a lean canvas for the LicenseCreator use case (per-user M365, security and compliance, and Copilot readiness licensing assessment) from approved evidence, separating facts from assumptions.
* Audience and use: Workshop participants and the human reviewer; the canvas is workshop input, not a licensing decision.
* In scope: .copilot-tracking/research/2026-12-10/LicenseCreator-session-context.md; .copilot-tracking/research/workshop-input/m365-usage-reports/ (six usage reports, use case context.txt, and Client User List - Sample 35 Users (v2).xlsx), aggregate figures only; Microsoft Learn for licensing facts.
* Out of scope: per-user license recommendations, requirements drafting, backlog items, pricing quotes, and any reproduction of names, UPNs, site URLs, or per-user rows.
* Decision and evidence criteria: every canvas statement is labelled Fact (cited), Assumption, or Unknown; no unsupported claims.
* Requested output: lean canvas at .copilot-tracking/research/workshop-input/leancanvas.md marked for human review.

| ID | Question | Source | Status |
|----|----------|--------|--------|
| Q1 | What problem does the evidence show (license-to-usage misalignment)? | Inferred from use case | answered |
| Q2 | Who are the target customer segments, and can department or role be derived from the evidence? | Explicit (topic) | answered (from client user list, C13, C14) |
| Q3 | What value proposition, core offering, and unique advantage does the use case support? | Explicit | answered as assumptions |
| Q4 | What channels, revenue model, and cost structure apply, and what is known versus assumed? | Explicit | answered as internal-framing assumptions; pricing unknown |
| Q5 | What success metrics can be baselined from the evidence? | Explicit | answered (baselines only; targets unknown) |
| Q6 | Does a prior lean canvas exist for this session? | Explicit | answered (none found; new draft) |

## Decisions and Feedback

| Group | Decision or feedback item | Status | Owner | Rationale or input needed | Evidence | Impact of answer |
|-------|---------------------------|--------|-------|---------------------------|----------|------------------|
| D1 | Canvas framing: internal optimization or partner service offering | confirmed: internal optimization (user, 2026-12-10) | user | Determines customer, channels, revenue, and unique advantage blocks | C1, C2 | Canvas reframed: customer is this organization; revenue is cost avoidance; channels internal |
| D2 | Source for department and role data | confirmed: Client User List - Sample 35 Users (v2).xlsx, sheet Client User List (user, 2026-12-10) | user | Topic requires role and department mapping | C11, C13 | Department and requirement segments now evidence-backed |
| D3 | Are the usage reports real tenant data or a sample? | resolved: sample scenario data (file title and answer-key sheet, C13, C14) | evidence | Templated Teams values explained | C6, C13, C14 | Findings describe the workshop scenario, not a live tenant |
| D4 | Use of the answer-key columns (Expected Licence, Expected Change, What the scenario tests) | proposed: excluded from canvas | agent | Per-user recommendations are out of scope; using the key would pre-empt the workshop exercise | C14 | Canvas uses requirement flags only; reviewer may override |

### D1: Canvas framing (answered: A, internal optimization)

Who is the lean canvas customer?

* A: Internal optimization for this organization; revenue becomes cost avoidance. (selected by user)
* B: Partner service offered to customer tenants; revenue becomes service fees.

### D2: Role and department source (answered)

The user supplied Client User List - Sample 35 Users (v2).xlsx in the evidence folder.

### D3: Data authenticity (resolved from evidence)

The file title and its answer-key sheet identify the dataset as a 35-user sample scenario.

## Risks and Open Questions

| Priority | Type | Risk, question, or research item | Impact | Smallest action or evidence needed | Owner |
|----------|------|----------------------------------|--------|------------------------------------|-------|
| H | risk | Identifiable per-user exports sit in an un-ignored repository folder | Accidental commit of personal data | Add .copilot-tracking/ to .gitignore or move exports outside the repo | user |
| H | open question | Department and role data | Resolved by client user list (D2) | none | user |
| M | open question | Sample versus real data | Resolved: sample scenario (D3) | Re-run on real exports before any live decision | user |
| M | further research | No pricing or contract data | Cost and revenue blocks remain Unknown | Current price list or CSP or EA pricing | user |
| M | further research | 30-day window only | Seasonal or periodic use may be missed | 90- or 180-day report exports | user |
| L | further research | No Copilot usage or data-governance evidence | Copilot readiness unvalidated | Copilot usage report; oversharing assessment | research |

## Planning Readiness and Next Step

| Field | Record |
|-------|--------|
| Research disposition | executed |
| Decision participation | user-owned (standalone rpi-research invocation) |
| Planning Readiness | Not applicable: analysis output for a workshop canvas; D1 to D3 resolved, D4 proposed |
| Research depth and helpers | Two cycles: Wider, Deeper, Contrarian completed each; no helpers |
| Blockers | Pricing data for cost and savings blocks |
| Output mode and planning support | analysis; does not prepare implementation planning |
| Continuation owner | user |
| Required gates or confirmations | Human review of canvas and this artifact; confirm D4 |
| Next action | Human review; supply pricing to quantify savings |
| Primary evidence file | .copilot-tracking/research/2026-12-10/licensecreator-lean-canvas-research.md (date source: session context) |

## Research Record

### Method and Boundaries

| Field | Record |
|-------|--------|
| Research posture and provenance | focused; brief-based (bounded internal evidence set with a named deliverable) |
| Helper lane effort | auto; no helpers used |
| Completion basis | Every canvas block answered as Fact, Assumption, or Unknown with evidence IDs |
| Explicit limits or deadline | None stated |
| Codebase and external scope | Session context and workshop-input usage reports; Microsoft Learn |
| Initial candidate areas | Report columns (Assigned Products, activity dates, platform usage, storage); Copilot prerequisites; E3, E5, Business Premium security inclusions |
| Evidence root | .copilot-tracking/research/ (default); date source: session context 2026-12-10 |
| Constraints and excluded sources | Evidence read in place via in-memory XLSX parsing; aggregates only; no names, UPNs, site URLs, or tenant names recorded |
| Prior knowledge | Session context reviewed (draft, unreviewed). No prior research or lean canvas found under .copilot-tracking/. |

### Extensions and Participation

#### Extension Registry

| Kind | Candidate | Provenance and scoped contract | Selected or skipped reason |
|------|-----------|--------------------------------|----------------------------|
| instruction | copilot-tracking.instructions.md | applyTo .copilot-tracking/research/** | Selected: path and format conventions |
| instruction | licensing-posture.instructions.md | applyTo **/.copilot-tracking/** | Selected: attribution for cited Microsoft material (paraphrased, linked) |
| instruction | markdown / writing-style | applyTo **/*.md | Selected: writing conventions |
| skill | outcome-hypothesis | Research-time guidance for measurable outcomes | Skipped: canvas metrics are baselines only |
| skill | privacy-standards | Data handling reference | Skipped: evidence boundary already defines handling |

#### Direction and Participation Log

| Checkpoint or change | Question, direction, or rationale | Answer or no-interaction reason | Result and revalidation effect |
|----------------------|-----------------------------------|---------------------------------|--------------------------------|
| intake | Session context evidence location did not exist; use workshop-input usage reports? | User: agree | Session context evidence location updated |
| intake | use case context.txt was empty | User saved content; re-read | Use case recorded in session context |
| intake | Lean canvas ambiguity | No prior canvas found | New canvas drafted |

### Research Cycle Log

#### Cycle 1

* Active posture, controls, and limits: focused; aggregates only; no per-user output.

##### Wave 1: Wider

* Focus and questions: Report schemas, row counts, license mix, workload activity (Q1, Q2, Q6).
* Evidence: C3, C4, C11.
* Reflection: Problem evidence strong; role and department absent; prioritize usage-versus-tier cross-tabs.

##### Wave 2: Deeper

* Focus and questions: Platform usage, Teams, email, mailbox, OneDrive; license tier against usage; Copilot holder profile; Microsoft licensing facts (Q1, Q3, Q5).
* Evidence: C5, C7, C8, C9, C10, W1 to W5.
* Reflection: Right-size candidates and uneven security identified; Copilot proxy needs a validity check.

##### Wave 3: Contrarian

* Focus and questions: Is the data real and is usage a valid proxy for need? Is identifiable data appropriately handled?
* Evidence: C6 (two distinct values for key Teams metrics), W6 (concealment default), C11, C12.
* Reflection: Weakens Teams and Copilot findings; usage-only mapping is insufficient without role data.

##### Synthesis and Re-entry

| Material or claim | Evidence | Disposition | Rationale | User-facing effect |
|-------------------|----------|-------------|-----------|--------------------|
| Fragmented license estate | C3 | accepted | Direct counts | Problem block fact |
| Under-use candidates | C4, C5, C8 | accepted with limits | 30-day window, no role data | Problem and metrics blocks |
| Copilot candidate profile | C6, C10 | deferred | Templated data | Assumption, D3 |
| Role or department segments | C11 | rejected for now | No source | Unknown, D2 |
| Business model blocks | C2 | deferred | No evidence | Assumptions, D1 |

* Another complete three-wave cycle needed: yes, triggered by new user-supplied evidence (D2)
* Trigger or stop basis: New evidence source for department, role, and requirements.
* Readiness or revalidation effect: Revalidate segments, problem, and data-quality findings.

#### Cycle 2

* Active posture, controls, and limits: focused; D1 internal framing; answer-key columns excluded (D4).

##### Wave 1: Wider

* Focus and questions: Structure of the client user list workbook (Q2).
* Evidence: C13 (two sheets; department and title for 35 users), C14 (requirement and answer-key columns).
* Reflection: Supplies the missing role dimension and identifies the dataset as a sample.

##### Wave 2: Deeper

* Focus and questions: Aggregate requirement flags by department; compare with assigned licenses (Q1, Q2, Q5).
* Evidence: C14 against C3.
* Reflection: Frontline, sensitive-data, and Teams Phone mismatch signals found.

##### Wave 3: Contrarian

* Focus and questions: Does using the answer key overreach scope? Does sample status invalidate earlier findings?
* Evidence: C14 column descriptions; C6.
* Reflection: Answer-key columns excluded (D4). Sample status explains C6 and limits findings to the scenario, but does not invalidate counts.

##### Synthesis and Re-entry (Cycle 2)

| Material or claim | Evidence | Disposition | Rationale | User-facing effect |
|-------------------|----------|-------------|-----------|--------------------|
| Department and requirement segments | C13, C14 | accepted | Direct counts | Customer segments block updated |
| Frontline, sensitive-data, Teams Phone mismatch signals | C3, C14 | accepted | Aggregate comparison only | Problem and metrics blocks updated |
| Expected licence answers | C14 | rejected for canvas | Out of scope; pre-empts workshop | D4 |
| Data is a sample scenario | C13, C14 | accepted | File title and answer-key sheet | D3 resolved |

* Another complete three-wave cycle needed: no
* Trigger or stop basis: Remaining gaps (pricing, longer usage window) need new evidence, not further search.
* Readiness or revalidation effect: Canvas refreshed; pricing still Unknown.

### Evidence Log

* Helpers: none

| ID | Claim or finding | Source or location | Retrieved and version | Tool | Confidence | Notes |
|----|------------------|--------------------|-----------------------|------|------------|-------|
| C1 | Session name, topic, evidence boundary, output roots | .copilot-tracking/research/2026-12-10/LicenseCreator-session-context.md `Session`; `Evidence Boundary` | not applicable | read | high | Draft, unreviewed |
| C2 | Use case: per-user license fit, security and compliance needs, Copilot readiness | .copilot-tracking/research/workshop-input/m365-usage-reports/use case context.txt | not applicable | read | high | 765 bytes |
| C3 | 35 users, 1 deleted, refresh 2026-11-30; 19 combos, 9 base plans; 20 Business, 15 Enterprise; add-on counts | Office365ActiveUserDetail report `Assigned Products` | not applicable | in-memory XLSX aggregate | high | UPNs identifiable |
| C4 | Viva Engage 0 of 35 active; Teams 27 of 33 licensed active; 2 without Teams license | Office365ActiveUserDetail report `Has * License`; `* Last Activity Date` | not applicable | aggregate | high | |
| C5 | 30-day: 24 Windows desktop, 0 Mac, 10 web or mobile only, 1 none; OneNote 0; 3 of 27 desktop-capable seats without desktop use | ProPlusUsageUserDetailV2 report platform and app columns | not applicable | aggregate | high | |
| C6 | Among 27 Teams-active users, audio, video, and meetings-organized have 2 distinct values each | TeamsUserActivityUserDetail report duration and meeting columns | not applicable | aggregate | high | Suggests templated data |
| C7 | 30-day email: median 46 sent, 318 received; 2 users sent none | EmailActivityUserDetail report `Send Count`; `Receive Count` | not applicable | aggregate | medium | |
| C8 | 34 user mailboxes; quotas 2, 50, 100 GB; 6 over 40 GB; 2 at 80% or more of quota; 11 archives, all E3-family | MailboxUsageDetail report storage and quota columns | not applicable | aggregate | high | |
| C9 | OneDrive median 10 GB used; allocations 2 GB and 1 TB; 1 account with no active files | OneDriveUsageAccountDetail report storage columns | not applicable | aggregate | high | |
| C10 | 4 Copilot holders all desktop, Teams-active, organizers; 14 non-holders match | Cross-report join on UPN in memory | not applicable | aggregate | low | Depends on C6 data quality |
| C11 | No department, role, job title, or manager column in any report | Header rows of all six reports | not applicable | read | high | |
| C12 | .copilot-tracking/ not matched by .gitignore; evidence files untracked | git check-ignore; git status | not applicable | git | high | |
| C13 | 35 users with department and job title; 18 departments; 33 distinct titles; dataset titled Sample 35 Users (v2) | .copilot-tracking/research/workshop-input/m365-usage-reports/Client User List - Sample 35 Users (v2).xlsx `Client User List` | not applicable | in-memory XLSX aggregate | high | Supplied by user for D2 |
| C14 | Requirement flags: device or identity management 14, sensitive data 4, frontline 4, executive 3, privileged admin 1, Teams Phone 1, Power BI Pro 1; 19 users with any flag; sheet described as an answer key | Same workbook `Client Input Answers` requirement columns | not applicable | aggregate | high | Expected Licence, Expected Change, and scenario columns not used (D4) |
| W1 | All base plans present are eligible Copilot prerequisites; Copilot Business add-on for up to 300 users | [License options for Microsoft Copilot](https://learn.microsoft.com/copilot/plan/copilot-license-options) | 2026-12-10 | microsoft_docs_search | high | Product renamed Microsoft Copilot |
| W2 | E3: Entra ID P1 and basic threat protection, core Purview; E5: Entra ID P2, full Defender XDR, advanced Purview | [Compare Microsoft Copilot in Microsoft 365 E3, E5, and E7](https://learn.microsoft.com/copilot/plan/compare-copilot-e3-e5-e7) | 2026-12-10 | microsoft_docs_search | high | |
| W3 | Copilot needs a Copilot license plus qualifying base, Exchange Online mailbox for mailbox experiences; governed foundation recommended | [Microsoft Copilot requirements](https://learn.microsoft.com/copilot/plan/microsoft-copilot-requirements) | 2026-12-10 | microsoft_docs_search | high | |
| W4 | Business Premium includes Entra ID P1, Intune, and Defender for Business | [Microsoft 365 Business Premium security FAQ](https://learn.microsoft.com/microsoft-365/admin/security-and-compliance/m365bp-security-faq) | 2026-12-10 | microsoft_docs_search | high | |
| W5 | Defender for Business is designed for organizations up to 300 users | [What is Microsoft Defender for Business?](https://learn.microsoft.com/defender-business/mdb-overview) | 2026-12-10 | microsoft_docs_search | high | |
| W6 | User information is hidden in usage reports by default since 2021-09-01 | [Microsoft 365 reports show anonymous user names](https://learn.microsoft.com/troubleshoot/microsoft-365/admin/miscellaneous/reports-show-anonymous-user-name) | 2026-12-10 | microsoft_docs_search | high | Exports show real UPNs |

#### Contradictions and Conflicts

* none

### Artifact Self-Check

* [x] The user-facing sections explain the result, scope, findings, alternatives, decisions, risks, readiness, and next action without requiring the Research Record.
* [x] Every question is answered or names the smallest missing evidence, and every material result has one canonical evidence state.
* [x] Findings keep explanation, evidence state, confidence, and counter-evidence together.
* [x] Every codebase finding has a C# ID and workspace-relative path; every external finding has a W# ID, title, URL, and retrieval date.
* [x] The executed cycle records Wider, Deeper, and Contrarian waves, reflections, dispositions, and a re-entry decision.
* [x] Method, posture, candidate areas, evidence root, constraints, extensions, and participation are recorded.
* [x] Analysis mode preserves decision state without forcing a selection.
* [x] Decision groups D1 to D3 have persisted answers; D4 is an agent-proposed exclusion pending reviewer confirmation.
* [x] Research disposition, Planning Readiness, blockers, continuation owner, and next action are recorded.
* [x] No secrets or per-user data recorded; untrusted content remained inert; writes stayed in the research root.
* Checked sections: all
* Missing or limited sections: Cost and savings (no pricing evidence)
