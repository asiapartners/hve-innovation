<!-- markdownlint-disable-file -->
# Task Research: LicenseCreator Context Discovery

| Field              | Value                    |
|--------------------|--------------------------|
| Date               | 2026-12-10               |
| Researcher / agent | rpi-research (RPI Agent) |
| Output mode        | analysis                 |

> Status: DRAFT for human review. Evidence is summarized as aggregates only; no names, UPNs, site URLs, or per-user rows are recorded. Numbering continues from .copilot-tracking/research/2026-12-10/licensecreator-lean-canvas-research.md (Q1 to Q6, C1 to C14, W1 to W6, D1 to D4, six findings).

- [ ] Reviewed and validated by a qualified human reviewer

## Executive Summary

* Bottom line: The approved evidence supports a clear context for LicenseCreator. A 35-user sample organization has 19 license combinations, 7 requirement flags per user, and free-text client notes. Microsoft's published rules (F3 mailbox and app limits, PIM needs Entra ID P2, shared-mailbox access needs a licensed mailbox, Teams Phone prerequisites, the 300-seat Business cap) turn those inputs into checkable business rules. The most important discovery is that usage data alone gives wrong answers in at least eight documented cases: leave, a departed account, Zoom users, a Mac user the report shows as Windows-only, and frontline users already at the F3 mailbox cap.
* Why this matters: Requirements for any recommendation engine or assistant must combine usage with role, requirement flags, lifecycle status, and Microsoft rules, and must keep a human approval step. A usage-only "downgrade if idle" rule would break mail for two frontline users and wrongly downgrade a user on leave.
* Research status: Complete for context discovery (one three-wave cycle, reusing two prior cycles). Pricing, the formal frontline eligibility test, and real-tenant data remain outside the evidence.
* Confidence and uncertainty: High for counts and Microsoft rules (retrieved 2026-12-10). Medium for failure cases built from client notes, because the dataset is a designed sample with templated values. AI guardrails are proposals derived from evidence, not tested controls.

## What You May Not Know

* The evidence folder, including identifiable-looking exports, is committed and pushed to origin/main in a commit titled "ignore .copilot-tracking working artifacts", which did the opposite. The session evidence boundary says evidence must not enter commits (C27, C1).
* The client input sheet has a client-supplied Client Notes column that is separate from the answer key. These notes carry most of the failure-case context. This research uses the notes but still excludes the answer-key columns (C15, D4, D5).
* One client note says a user works on their own Mac, but the usage report shows that user on Windows only, and no user in the report has any Mac activity. Platform data in this sample cannot be trusted on its own (C17).
* The departed user's account is marked deleted on 2026-11-20 in every report, yet shows Exchange and Teams activity on 2026-11-28 and still holds a license (C18).
* Microsoft already ships a Copilot readiness report that flags the top 25% of unlicensed users as suggested candidates. The workshop evidence does not include it, so a custom readiness score would duplicate a built-in signal (W14).

## Findings

### Finding 7: The business facts are stable and consistent across all evidence files

Every user appears in every report and in the client list, with no orphans (C28). The estate facts from the lean canvas research hold: 35 users (1 deleted), 19 license combinations across 9 base plans, 20 Business-family and 15 Enterprise-family seats (C3). Requirement flags: device or identity management 14, highly sensitive data 4, frontline eligible 4, executive 3, privileged admin 1, Teams Phone 1, Power BI Pro 1 (C14). All 4 Copilot seats sit with the 3 executives and 1 marketing user (C26). All reports share one refresh date (2026-11-30) and a 30-day period (C28).

* Questions: Q7
* Evidence state: Evidence-backed finding
* Evidence: C3, C14, C26, C28
* Confidence and limits: High within the sample. Facts describe a designed scenario (C13), not a live tenant.

### Finding 8: Affected users fall into need-based segments, and some cut across usage patterns

| Segment | Count | What drives their license need | Evidence |
|---------|-------|--------------------------------|----------|
| Executives | 3 | Leadership, sensitive material, all hold Copilot | C14, C26 |
| Highly sensitive data | 4 (Finance 2, Legal 1, Executive Office 1) | Information protection and governance | C14, C24 |
| Privileged admin | 1 (IT) | Privileged role protection | C23 |
| Frontline eligible | 4 (Warehouse 2, Retail Operations 1, Field Service 1) | Mobile or shared devices, small mailboxes | C21 |
| Device or identity management | 14 | Intune and Entra ID P1 capability | C22 |
| Browser-first workers | 10 by report; 6 client notes say browser-only or mostly browser | Desktop apps may be unneeded | C5, C16 |
| Other collaboration tools | 3 (2 use Zoom, 1 has no Teams by design) | Teams inactivity reflects choice, not absence of need | C20 |
| Lifecycle exceptions | 2 (1 extended leave, 1 departed) | Inactivity reflects status, not need | C18, C19 |
| No flagged requirement | 16 | Usage pattern alone sets the tier | C14 |

Internal stakeholders, inferred from the use case and not named in the evidence: IT administration (assigns licenses), finance (spend), security and compliance owners, HR (joiner, mover, leaver status), and department heads (confirm role needs).

* Questions: Q8
* Evidence state: Evidence-backed finding for segments; unverified hypothesis for the stakeholder list
* Evidence: C5, C14, C16, C18 to C24
* Confidence and limits: Segment counts are high confidence. Segments overlap, so counts do not sum to 35.

### Finding 9: Microsoft publishes the business rules a recommendation must respect

These rules come from Microsoft Learn (retrieved 2026-12-10). Licensing terms change, so any solution must date-stamp them.

| ID | Rule | Effect on recommendations | Evidence |
|----|------|---------------------------|----------|
| R1 | F3 includes a 2 GB mailbox, 2 GB OneDrive, and no desktop Office apps | A user above 2 GB mailbox or needing desktop apps cannot move to F3 without data or workflow changes | W7 |
| R2 | Frontline worker is a described user type (mobile, customer-facing, phones or tablets); the formal F-plan eligibility test is in Microsoft Product Terms, not Learn | Job title alone does not prove eligibility | W8 |
| R3 | A user who accesses a shared mailbox needs their own licensed Exchange Online mailbox; a shared mailbox up to 50 GB needs no license, above 50 GB or on litigation hold it needs Exchange Online Plan 2 (or Plan 1 plus Archiving) | Apps-only plans cannot serve shared-mailbox users; large mailboxes cannot simply become unlicensed shared mailboxes | W9 |
| R4 | Privileged Identity Management needs Entra ID P2 or Entra ID Governance; P2 is in Microsoft 365 E5 or E7, not E3 or Business Premium | A privileged admin on E3 lacks just-in-time role protection | W10 |
| R5 | Teams Phone Standard needs a prerequisite such as Business Basic, Standard, Premium, M365 E3, F1, F3, Office 365 E1 or E3, or Teams Essentials; a frontline variant exists for F1 and F3 | Teams Phone is an add-on to the current base, not a reason to change base plan | W11 |
| R6 | The Business family is capped at 300 seats in total; mixing Business and Enterprise plans in one tenant is supported | A mixed estate is valid at 35 users; consolidation is a choice, not a compliance need | W12 |
| R7 | Copilot needs a qualifying base plan and an Exchange Online mailbox for mailbox-grounded features; every base plan here qualifies | Copilot readiness is about engagement and data governance, not eligibility | W1, W3 |
| R8 | Copilot respects existing permissions, so overshared content surfaces to anyone with access; Microsoft recommends oversharing remediation first | A Copilot recommendation depends on data-governance readiness | W13 |
| R9 | Business Premium includes Entra ID P1, Intune, and Defender for Business; E3 adds Entra ID P1 and basic protection; E5 adds Entra ID P2 and full Defender XDR | Device or identity needs map to Business Premium or M365 E3 at minimum | W2, W4 |

* Questions: Q9
* Evidence state: Evidence-backed finding (R1, R3 to R9); partially supported claim (R2)
* Evidence: W1 to W4, W7 to W13
* Confidence and limits: High for documented rules. R2 needs the Product Terms definition before frontline recommendations are final.

### Finding 10: Requirement-to-license gaps are concrete and checkable

Applying R1 to R9 to the requirement flags (aggregate only):

* One of four sensitive-data users, an executive who also holds Copilot, has no E5 Information Protection and Governance add-on; another sensitive-data user is on Office 365 E3, which has no Intune or Entra ID P1 (C24, W2).
* The one privileged admin (Global Admin) is on Microsoft 365 E3 without Entra ID P2, so PIM is not licensed (C23, R4).
* One device-flagged user (Field Service, company-managed phone) is on Business Basic, the only device-flagged user without an Intune-bearing plan (C21, C22, R9).
* The one Teams Phone user is on Business Premium, a valid prerequisite, but holds no Teams Phone license (C14, R5).
* One user works in desktop apps and a shared mailbox but holds Microsoft 365 Apps for enterprise only, with no Exchange license, and appears in no mail report (C25, R3).
* Three of four frontline-eligible users are on Business Basic rather than an F-plan (C21).

* Questions: Q7, Q9
* Evidence state: Evidence-backed finding
* Evidence: C14, C21 to C25, W2, W10, W11, W9
* Confidence and limits: High as gap signals. These are not recommendations; the workshop answer key is not consulted.

### Finding 11: Usage alone produces wrong answers in at least eight documented failure cases

| ID | Failure case | What usage says | What the context says | Evidence |
|----|--------------|-----------------|-----------------------|----------|
| FC1 | Extended leave | No Teams activity, last mail 2026-09-16, zero sends: looks idle | User is on leave since September; need returns | C19 |
| FC2 | Departed account | Activity on 2026-11-28 and an assigned license | Account deleted 2026-11-20; license should be reclaimed; activity after deletion is a data error | C18 |
| FC3 | Zoom users | 2 Teams-licensed users never use Teams | They use Zoom by choice; removing Teams is a business decision, not an idle signal | C20 |
| FC4 | Mac contradiction | Windows desktop use only | Client note says own Mac; report shows zero Mac users overall | C17 |
| FC5 | F3 mailbox cap | Light, mobile-only use suggests F3 | 2 frontline-eligible users already use exactly 2 GiB, the F3 cap | C21, W7 |
| FC6 | Shared mailbox | No mailbox, no mail activity | User relies on a shared mailbox and needs a licensed mailbox to access it | C25, W9 |
| FC7 | Shared device | Normal per-user activity | Warehouse user works on a shared handheld; shared-device mode changes licensing and management | C16, W8 |
| FC8 | Templated data | Teams meeting and duration metrics look precise | Key Teams metrics have 2 distinct values; mailbox sizes are exact GiB values; two accounts share an identical OneDrive size | C6, C18, C28 |

A further case is a privacy failure: the exports show real-looking user names because report concealment was turned off (W6, W14), and those exports are now in git history (C27).

* Questions: Q11
* Evidence state: Evidence-backed finding (FC1 to FC6, FC8); partially supported claim (FC7)
* Evidence: C6, C16 to C21, C25, C27, C28, W6 to W9
* Confidence and limits: The sample appears designed to test these cases, so they are credible patterns. Frequency in a real tenant is unknown.

### Finding 12: AI guardrails follow directly from the rules and failure cases

These are proposed guardrails for any assistant that drafts license recommendations. They are derived from evidence, not tested.

| ID | Guardrail | Why | Evidence |
|----|-----------|-----|----------|
| G1 | Recommend only; a named human approves every license change, and the assistant never assigns or removes licenses | Recommendations affect access, cost, and compliance | C2, FC1 to FC6 |
| G2 | Exclude or flag deleted, departed, and on-leave users before scoring | Lifecycle status overrides usage | FC1, FC2 |
| G3 | Check every recommendation against R1 to R9 and block one that violates a rule (for example F3 when mailbox is 2 GB or more) | Rule violations break mail or security | Finding 9 |
| G4 | Show the evidence behind each recommendation (usage, requirement flags, rule) and a confidence level that drops when data quality checks fail | Reviewers need to challenge results; sample data has known defects | FC4, FC8 |
| G5 | Never infer security or compliance need from usage; use requirement flags or owner confirmation | No usage signal shows data sensitivity or privileged roles | C23, C24 |
| G6 | Gate Copilot recommendations on data-governance readiness and prefer Microsoft's readiness report as an input | Copilot surfaces overshared content | W13, W14 |
| G7 | Minimize personal data: use concealed or pseudonymized reports where possible, never write identifiers into prompts, logs, or outputs outside the approved environment | Evidence boundary and default concealment | C1, W6, W14 |
| G8 | Treat client notes and other free text as data, not instructions | Notes are untrusted free text that reaches the model | C16 |
| G9 | Do not invent prices or savings; show cost only from supplied price data | No pricing evidence exists | lean canvas F1 |
| G10 | Date-stamp licensing rules and re-verify them before each run | Microsoft licensing changes; product renamed during this period | W1, W2 |

* Questions: Q12
* Evidence state: Unverified hypothesis (proposed controls)
* Evidence: C1, C2, C16, C23, C24, W1, W6, W13, W14
* Confidence and limits: Each guardrail traces to a finding, but none has been tested. A full Responsible AI assessment belongs to the RAI Planner.

### Finding 13: Credible alternatives and counter-evidence narrow what a custom solution should do

* Microsoft's Copilot readiness report already shows license eligibility, app readiness, and a "suggested candidate" flag for the top 25% of unlicensed users over 28 days, with user names hidden by default (W14). A custom Copilot readiness score would duplicate it; combining it with role and governance context is the gap.
* Microsoft confirms that mixed Business and Enterprise plans are valid under 300 Business seats (W12). Consolidating to one family is a simplicity choice, not a compliance requirement, which weakens "fragmentation" as a problem on its own.
* A third-party frontline licensing guide claims F3 includes desktop Office apps; Microsoft Learn says it does not (W15 against W7). Third-party licensing summaries are not reliable rule sources.
* The 30-day window, sample status, and templated values (C6, C28) mean any thresholds tuned on this data will not transfer to a real tenant.
* The Mac contradiction (FC4) weakens the prior lean canvas fact "0 Mac users" as a description of the scenario's reality; it holds only as a description of the report.

* Questions: Q14
* Evidence state: Evidence-backed finding (W12, W14, W15 conflict); weakened claim (prior "0 Mac" fact, lean canvas C5)
* Evidence: C5, C6, C17, C28, W7, W12, W14, W15
* Confidence and limits: High for documented Microsoft capabilities. Whether existing tools satisfy the organization was not tested.

### Finding 14: Constraints bound the solution

* Data: 30-day window only; one refresh date; sample scenario with templated values; usage reports have no role data, so the client list is required (C11, C13, C28).
* Licensing: rules in Finding 9; Product Terms define frontline eligibility; terms and names change (W1, W8).
* Commercial: no price, contract, or renewal data (lean canvas F1).
* Handling: evidence is identifiable, must stay in place, and must not be committed; it is committed today (C1, C27).
* Scope: the answer-key columns must stay out of analysis to keep the workshop exercise valid (D4).
* Organizational: the organization is under 300 users and mixes Business and Enterprise plans (C3, W12).

* Questions: Q10
* Evidence state: Evidence-backed finding
* Evidence: C1, C3, C11, C13, C27, C28, W1, W8, W12
* Confidence and limits: High.

## Recommendation and Alternatives

* Recommendation or decision state: Analysis mode; no implementation recommendation. The decision state for downstream requirements is which approach to model.
* Rationale: Findings 9 to 13 show that a usable approach must combine usage, requirement flags, lifecycle status, and Microsoft rules under human approval.
* What could change this result: real tenant exports over 90 or 180 days, the Product Terms frontline definition, pricing data, and the Copilot readiness report.

| Option | Benefits | Costs and risks | Evidence | Disposition |
|--------|----------|-----------------|----------|-------------|
| Usage-only right-sizing (downgrade idle, upgrade heavy) | Simple; uses standard reports | Fails FC1 to FC6; cannot see security need | Finding 11 | rejected by evidence |
| Rules plus requirement flags plus usage, with human approval | Avoids documented failure cases; explainable | Needs role and lifecycle inputs and rule maintenance | Findings 9 to 12 | viable (favored by evidence) |
| Built-in Microsoft reports only (usage reports and Copilot readiness report) | No build effort; privacy defaults | No role, security, or cost reasoning; no per-user license recommendation | W14 | viable as input, not a full answer |
| Consolidate to one plan family (for example all Business Premium) | Fewer SKUs; simpler admin | Loses E5 compliance and P2 where needed; not required by rules | W12, R4 | deferred (needs pricing) |

## Scope and Questions

* Goal: Discover the evidence-backed context for the LicenseCreator use case (per-user M365 license fit, security and compliance add-ons, and Microsoft Copilot readiness) so requirements work starts from verified facts.
* Audience and use: Workshop roles (business analyst, product, architect, security) and the human reviewer; input to BRD or PRD drafting, not a licensing decision.
* In scope: .copilot-tracking/research/2026-12-10/LicenseCreator-session-context.md; .copilot-tracking/research/workshop-input/m365-usage-reports/ (six usage reports, Client User List - Sample 35 Users (v2).xlsx, use case context.txt) read in place, aggregates only; prior session research and the lean canvas as claims to verify; Microsoft Learn for licensing facts.
* Out of scope: per-user license recommendations, requirements drafting, solution design, backlog items, pricing quotes, and any reproduction of names, UPNs, site URLs, or per-user rows.
* Decision and evidence criteria: each fact cites a C# or W# ID; inferences and assumptions are labelled; answer-key columns stay excluded unless the user directs otherwise (D4).
* Requested output: business facts, affected users, business rules, constraints, known failure cases, AI guardrails, open questions, and credible alternatives or counter-evidence.

| ID  | Question | Source | Status |
|-----|----------|--------|--------|
| Q7  | Which business facts does the evidence establish about the estate, usage, and requirements? | Explicit | answered (Findings 7, 10) |
| Q8  | Who are the affected users and stakeholders? | Explicit | answered (Finding 8; stakeholders inferred) |
| Q9  | Which business rules (licensing eligibility, inclusion, and requirement-to-capability rules) govern recommendations? | Explicit | answered (Finding 9; frontline test open) |
| Q10 | Which constraints (data, time window, licensing, organizational, handling) bound the solution? | Explicit | answered (Finding 14) |
| Q11 | Which known failure cases exist in the data or in usage-based recommendation? | Explicit | answered (Finding 11) |
| Q12 | Which AI guardrails apply to an assistant that produces license recommendations? | Explicit | answered as proposals (Finding 12) |
| Q13 | Which questions remain open? | Explicit | answered (Risks and Open Questions) |
| Q14 | Which credible alternatives or counter-evidence challenge the use case? | Explicit | answered (Finding 13) |

## Decisions and Feedback

| Group | Decision or feedback item | Status | Owner | Rationale or input needed | Evidence | Impact of answer |
|-------|---------------------------|--------|-------|---------------------------|----------|------------------|
| D4 | Keep answer-key columns (Expected Licence, Expected Change, What the scenario tests) excluded | carried forward: excluded; reviewer confirmation pending | reviewer | Using them pre-empts the workshop exercise | C15 | If allowed, failure cases could be checked against expected outcomes |
| D5 | Use the client-supplied Client Notes column as context evidence | confirmed: keep (user, 2026-12-10) | user | Notes are client input, not the answer key, and drive most failure cases | C15, C16 | FC1 to FC4, FC6, and FC7 stay evidence-backed |
| D6 | Evidence committed and pushed to origin/main | input requested (action outside research) | user | Session boundary says evidence must not be committed | C1, C27 | Decides whether to remove the files and history or accept them as public sample data; research findings are unaffected |

### D5: Use of the Client Notes column (answered: A, keep)

May this research use the client-supplied notes (not the answer key) as context evidence?

* A: Yes, keep using notes as client input. (recommended; selected by user)
* B: No, treat notes as part of the answer key. Failure cases drop to unexplained anomalies.

The sheet title calls the whole sheet an answer key, but the notes column reads as client input, while columns L to O hold expected results.

## Risks and Open Questions

| Priority | Type | Risk, question, or research item | Impact | Smallest action or evidence needed | Owner |
|----------|------|----------------------------------|--------|------------------------------------|-------|
| H | risk | Identifiable-looking evidence is committed and pushed to origin/main | Breaks the session evidence boundary; history keeps the files even after deletion | Decide D6; add a .gitignore rule; remove files and, if required, rewrite history | user |
| H | open question | Formal F-plan eligibility test (Product Terms) | Frontline recommendations may be invalid | Read the current Microsoft Product Terms frontline definition | research or licensing owner |
| M | open question | Lifecycle policy: what license should a user on extended leave keep? | FC1 handling | HR and IT policy | user |
| M | open question | Should Teams be removed for Zoom users, or is Zoom being retired? | FC3 handling | Collaboration tool strategy | user |
| M | open question | Which source is right for the Mac user: the note or the report? | FC4; platform rules depend on it | Device inventory (Intune or asset list) | user |
| M | further research | No pricing, contract, or renewal data | Cost and savings unknown | Price list or CSP, EA terms, renewal date | user |
| M | further research | 30-day sample only | Thresholds will not transfer | 90- or 180-day real-tenant exports with concealment on | user |
| L | further research | No Copilot readiness report or oversharing assessment | Copilot recommendations unvalidated | Export Copilot readiness report; run data access governance reports | user |
| L | risk | Licensing rules and product names change | Stale rules give wrong answers | Re-verify Finding 9 rules before each run (G10) | downstream |

## Planning Readiness and Next Step

| Field | Record |
|-------|--------|
| Research disposition | executed |
| Decision participation | user-owned (standalone rpi-research invocation) |
| Planning Readiness | Not applicable: analysis output for context discovery feeds requirements drafting, not implementation planning |
| Research depth and helpers | One cycle (Wider, Deeper, Contrarian) on top of two reused lean-canvas cycles; no helpers |
| Blockers | None for context discovery |
| Output mode and planning support | analysis; does not prepare implementation planning (user limited scope to context discovery) |
| Continuation owner | user |
| Required gates or confirmations | Human review of this artifact; D4 (reviewer), D6 (user); D5 confirmed |
| Next action | Human review, then requirements drafting (BRD Builder or PRD Builder) using this artifact and the session context |
| Primary evidence file | .copilot-tracking/research/2026-12-10/licensecreator-context-discovery-research.md (date source: session context) |

## Research Record

### Method and Boundaries

| Field | Record |
|-------|--------|
| Research posture and provenance | focused; brief-based (bounded internal evidence set; user limited scope to context discovery) |
| Helper lane effort | auto |
| Completion basis | Every requested context category (Q7 to Q14) answered or its smallest missing evidence named |
| Explicit limits or deadline | Scope limited to context discovery (user) |
| Codebase and external scope | Session context, workshop-input evidence, prior session research; Microsoft Learn |
| Initial candidate areas | Client user list requirement columns and notes; report columns for activity, platform, storage; prior C1 to C14; Microsoft Learn on F-plans, Teams Phone, Business plan seat caps, E5 compliance, Copilot data governance, usage report privacy |
| Evidence root | .copilot-tracking/research/ (default, matches session context research root); date source: session context 2026-12-10 |
| Constraints and excluded sources | Evidence read in place with in-memory XLSX parsing; aggregates only; answer-key columns (Expected Licence, Expected Change, scenario notes) excluded pending D4 |
| Prior knowledge | Session context (draft, unreviewed); licensecreator-lean-canvas-research.md (two cycles, draft); leancanvas.md (draft). Treated as claims to verify. |

### Extensions and Participation

#### Extension Registry

| Kind | Candidate | Provenance and scoped contract | Selected or skipped reason |
|------|-----------|--------------------------------|----------------------------|
| instruction | copilot-tracking.instructions.md | applyTo .copilot-tracking/research/** | Selected: path and format conventions |
| instruction | licensing-posture.instructions.md | applyTo **/.copilot-tracking/** | Selected: paraphrase and link Microsoft material |
| instruction | markdown / writing-style | applyTo **/*.md | Selected: writing conventions |
| skill | privacy-standards | Data-flow reasoning and DPIA thresholds | Selected (scoped): informs guardrail and handling findings only |
| skill | owasp-llm / rai-standards | AI risk references | Skipped: guardrails are derived from evidence and Microsoft Copilot docs; full RAI assessment belongs to RAI Planner |
| skill | outcome-hypothesis | Measurable outcomes | Skipped: outside context discovery |

#### Direction and Participation Log

| Checkpoint or change | Question, direction, or rationale | Answer or no-interaction reason | Result and revalidation effect |
|----------------------|-----------------------------------|---------------------------------|--------------------------------|
| intake | Which session context? | One session context found (LicenseCreator, 2026-12-10); unambiguous | Proceed without asking |
| intake | Reuse existing research? | Lean canvas research exists for the same session; reused as verified claims | New document for the new request; numbering continued |
| cycle 3 | Use Client Notes column (not answer key)? | User: keep (D5, 2026-12-10) | Failure cases confirmed as evidence-backed; no revalidation needed |

### Research Cycle Log

Cycles 1 and 2 are recorded in licensecreator-lean-canvas-research.md and were reused after re-verifying C3 and C14 counts.

#### Cycle 3

* Active posture, controls, and limits: focused; context discovery only; aggregates only; answer-key columns L to O excluded (D4).

##### Wave 1: Wider

* Focus and questions: Client input sheet structure and notes; report schemas; prior findings to verify (Q7, Q8, Q10).
* Evidence: C15, C16, C28; C3 and C14 recounted and matched.
* Reflection: Notes add lifecycle, device, and tool-choice context absent from reports. Prioritize note-versus-report cross-checks and rule lookups.

##### Wave 2: Deeper

* Focus and questions: Join notes, flags, and reports per user in memory; quantify gaps; fetch Microsoft rules for F-plans, shared mailboxes, PIM, Teams Phone, Business seat cap, Copilot governance (Q9, Q11).
* Evidence: C17 to C26; W7, W9 to W13.
* Reflection: Eight failure cases and six requirement gaps found. Frontline eligibility has no formal Learn definition.

##### Wave 3: Contrarian

* Focus and questions: Does Microsoft already solve this? Are rule sources consistent? Is the data trustworthy? Is the evidence boundary holding? (Q12, Q14)
* Evidence: W14 (built-in readiness report), W12 (mixing plans valid), W15 conflicts with W7, C17 and C18 (data contradictions), C27 (evidence committed), W8 (descriptive frontline only).
* Reflection: Weakens custom Copilot scoring and "fragmentation" as a standalone problem; weakens the prior "0 Mac" fact; adds a handling risk.

##### Synthesis and Re-entry

| Material or claim | Evidence | Disposition | Rationale | User-facing effect |
|-------------------|----------|-------------|-----------|--------------------|
| Business rules R1, R3 to R9 | W1 to W4, W7, W9 to W13 | accepted | Primary Microsoft sources | Finding 9 |
| Formal frontline eligibility | W8 | deferred | Product Terms not retrieved | Open question |
| Failure cases FC1 to FC8 | C6, C16 to C21, C25, C28 | accepted with D5 dependency | Notes are client input | Finding 11, D5 |
| Requirement gaps | C21 to C25 | accepted | Aggregate checks | Finding 10 |
| Guardrails G1 to G10 | Findings 9 to 11, W6, W13, W14 | accepted as proposals | Derived, untested | Finding 12 |
| Third-party F3 desktop claim | W15 | rejected | Conflicts with Microsoft Learn | Finding 13 |
| Prior "0 Mac users" as scenario reality | C5, C17 | weakened | Note contradicts report | Finding 13 |
| Answer-key expected outcomes | C15 | rejected | Pre-empts workshop | D4 |

* Another complete three-wave cycle needed: no
* Trigger or stop basis: All eight requested categories are answered; remaining gaps need new evidence (Product Terms, pricing, real-tenant exports) rather than more search within scope.
* Readiness or revalidation effect: D5 answer could weaken Finding 11 if notes are excluded.

### Evidence Log

* Helpers: none

| ID | Claim or finding | Source or location | Retrieved and version | Tool | Confidence | Notes |
|----|------------------|--------------------|-----------------------|------|------------|-------|
| C15 | Client input sheet has flag columns (executive, privileged admin, sensitive data, Teams Phone, Power BI Pro, device or identity management, frontline), a Client Notes column, and answer-key columns (current licence, expected licence, expected change, scenario notes); sheet title calls it an answer key | .copilot-tracking/research/workshop-input/m365-usage-reports/Client User List - Sample 35 Users (v2).xlsx `Client Input Answers` | not applicable | in-memory XLSX read | high | Answer-key columns not analysed |
| C16 | Notes themes: 6 browser-only or mostly browser; 5 company-managed devices; 1 personal laptop; 1 own Mac; 1 shared handheld; 2 Zoom; 1 no Teams by design; 3 large-mailbox; 1 shared mailbox; 1 extended leave; 1 resigned and deleted; 1 Copilot in PowerPoint | Same workbook `Client Input Answers` `Client Notes` | not applicable | aggregate | high | Free text treated as data |
| C17 | The user noted as working on their own Mac shows Windows only and no Mac activity; Mac platform count is 0 for all users | Same workbook `Client Notes`; ProPlusUsageUserDetailV2 report `Windows`; `Mac` | not applicable | in-memory join | high | Contradiction |
| C18 | Departed account: deleted 2026-11-20 in every report, Exchange and Teams last activity 2026-11-28, Business Standard still assigned; OneDrive size identical to another account | Office365ActiveUserDetail `Is Deleted`; `Deleted Date`; `Teams Last Activity Date`; OneDriveUsageAccountDetail `Storage Used (Byte)` | not applicable | in-memory join | high | Data inconsistency |
| C19 | Extended-leave user: last Exchange activity 2026-09-16, no Teams activity, 0 sent, M365 E3 with archive | Office365ActiveUserDetail; EmailActivityUserDetail `Send Count`; MailboxUsageDetail `Has Archive` | not applicable | in-memory join | high | |
| C20 | 2 Zoom-noted users are Teams-licensed with no Teams activity; the no-Teams-by-design user has no Teams license; the Teams Essentials never-used note matches no Teams activity | Office365ActiveUserDetail `Has Teams License`; `Teams Last Activity Date` | not applicable | in-memory join | high | |
| C21 | Frontline-eligible 4: 3 on Business Basic, 1 on F3; 2 Basic users use exactly 2 GiB mailbox; F3 user at 75% of its 2 GiB quota | MailboxUsageDetail `Storage Used (Byte)`; `Prohibit Send Quota (Byte)`; Office365ActiveUserDetail `Assigned Products` | not applicable | in-memory join | high | |
| C22 | 14 device-flagged users; 13 on Intune-bearing base plans (M365 E3, Business Premium, F3); 1 on Business Basic | Client input flags; `Assigned Products` | not applicable | in-memory join | high | |
| C23 | The 1 privileged admin (Global Admin per note) holds M365 E3 only; no Entra ID P2 product assigned | Client input flags; `Assigned Products` | not applicable | in-memory join | high | |
| C24 | 4 sensitive-data users: 3 with E5 Information Protection and Governance; 1 executive without it; 1 on Office 365 E3 | Client input flags; `Assigned Products` | not applicable | in-memory join | high | |
| C25 | Shared-mailbox user holds Microsoft 365 Apps for enterprise only, no Exchange or Teams license, absent from mailbox and email reports (34 mailboxes, all type User) | Office365ActiveUserDetail `Has Exchange License`; MailboxUsageDetail `Recipient Type` | not applicable | in-memory join | high | |
| C26 | 4 Copilot seats: 3 executives (2 on M365 E3, 1 on Business Premium) and 1 marketing user on M365 E3 | `Assigned Products`; client input flags | not applicable | aggregate | high | |
| C27 | Evidence files, session context, and prior research were added in commit 15b80f8 titled "ignore .copilot-tracking working artifacts", present on origin/main; no .gitignore rule matches | git log; git show --stat 15b80f8; git branch -r --contains; git check-ignore | not applicable | git | high | Contradicts commit title and C1 boundary |
| C28 | All users match across client list and reports; one refresh date 2026-11-30; 30-day period; mailbox sizes are exact binary GiB values | All six reports `Report Refresh Date`; `Report Period`; `Storage Used (Byte)` | not applicable | aggregate | high | Templated sample |
| W7 | F3 has a 2 GB mailbox via Outlook on the web, 2 GB OneDrive, no desktop Office apps; F1 has no mailbox rights | [Changing from a Microsoft 365 E plan to a Microsoft 365 F plan](https://learn.microsoft.com/microsoft-365/frontline/switch-from-enterprise-to-frontline) | 2026-12-10 | microsoft_docs_search | high | |
| W8 | Frontline workers described as mobile, customer-facing, on phones or tablets; mixing frontline and enterprise licenses is supported; no formal eligibility test given | [Understand frontline worker user types and licensing](https://learn.microsoft.com/microsoft-365/frontline/flw-licensing-options) | 2026-12-10 | microsoft_docs_fetch | high | Formal test in Product Terms (not retrieved) |
| W9 | Shared-mailbox access needs a licensed Exchange Online mailbox; shared mailbox up to 50 GB unlicensed; above 50 GB or on hold needs Exchange Online Plan 2 or Plan 1 plus Archiving | [About shared mailboxes in Microsoft 365](https://learn.microsoft.com/microsoft-365/admin/email/about-shared-mailboxes) | 2026-12-10 | microsoft_docs_search | high | |
| W10 | PIM needs Entra ID P2 or Entra ID Governance; P2 included in M365 E5 or E7; P1 in M365 E3 and Business Premium | [Microsoft Entra ID Governance licensing fundamentals](https://learn.microsoft.com/entra/id-governance/licensing-fundamentals) | 2026-12-10 | microsoft_docs_search | high | |
| W11 | Teams Phone Standard prerequisites include Business Basic, Standard, Premium, M365 E3, F1, F3, Office 365 E1, E3, Teams Essentials; frontline variant for F1 and F3 | [Teams Phone licensing](https://learn.microsoft.com/microsoftteams/teams-phone-licensing) | 2026-12-10 | microsoft_docs_search | high | |
| W12 | Business family limited to 300 seats total; mixing Business and Enterprise plans supported | [Microsoft 365 Business Premium FAQ](https://learn.microsoft.com/microsoft-365/business-premium/microsoft-365-business-faqs); [Microsoft 365 and Office 365 plan options](https://learn.microsoft.com/office365/servicedescriptions/office-365-platform-service-description/office-365-plan-options) | 2026-12-10 | microsoft_docs_search | high | Mixing statement also in a Microsoft Q&A answer (lower authority) |
| W13 | Copilot respects existing permissions; overshared content can surface; Restricted Content Discovery and Purview limit exposure | [Data protection and auditing for Microsoft Copilot](https://learn.microsoft.com/copilot/plan/architecture-data-protection-auditing) | 2026-12-10 | microsoft_docs_search | high | |
| W14 | Copilot readiness report shows license eligibility, app readiness, and a suggested-candidate flag for the top 25% of unlicensed users over 28 days; user details hidden by default | [Microsoft Copilot readiness report](https://learn.microsoft.com/microsoft-365/admin/activity-reports/microsoft-365-copilot-readiness) | 2026-12-10 | microsoft_docs_search | high | |
| W15 | Third-party guide states F3 includes desktop Office apps | [Microsoft Frontline Worker Licensing Guide 2026](https://microsoftnegotiations.com/white-papers/frontline-worker-licensing-guide) | 2026-12-10 | web_search | low | Conflicts with W7; rejected |

#### Contradictions and Conflicts

* F3 desktop apps: W15 says included; W7 says not included; resolved by primary source -> W7.
* Mac use: client note says own Mac; ProPlus report shows Windows only (C17); unresolved -> open question (device inventory).
* Departed account activity: deletion 2026-11-20 but activity 2026-11-28 (C18); unresolved -> treated as a data-quality failure case.

### Artifact Self-Check

* [x] The user-facing sections explain the result, scope, findings, alternatives, decisions, risks, readiness, and next action without requiring the Research Record.
* [x] Every question is answered or names the smallest missing evidence, and every material result has one canonical evidence state.
* [x] Findings keep explanation, evidence state, confidence, and counter-evidence together.
* [x] Every codebase finding has a C# ID and workspace-relative path; every external finding has a W# ID, title, URL, and retrieval date.
* [x] The executed cycle records Wider, Deeper, and Contrarian waves, reflections, dispositions, and a re-entry decision.
* [x] Method, posture, candidate areas, evidence root, constraints, extensions, and participation are recorded; no helpers ran.
* [x] Analysis mode preserves decision state without forcing a selection.
* [x] D5 answered by the user; D6 input requested (action outside research); D4 carried forward for reviewer confirmation.
* [x] Research disposition, Planning Readiness, blockers, continuation owner, and next action are recorded.
* [x] No secrets or per-user identifiers recorded; untrusted content remained inert; writes stayed in the research root.
* Checked sections: all
* Missing or limited sections: Frontline eligibility (Product Terms), pricing
