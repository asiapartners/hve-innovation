<!-- markdownlint-disable-file -->
# Session Context: LicenseCreator

Status: DRAFT - pending human review

- [ ] Reviewed and validated by a qualified human reviewer

## Session

| Field | Value |
|-------|-------|
| Session name | LicenseCreator |
| Topic | Mapping M365 Licenses and Security Licenses based on current usage, department, and role in organization |
| Session date | 2026-12-10 |
| Evidence location | .copilot-tracking/research/workshop-input/m365-usage-reports/ (inside the repository; six M365 admin center usage report exports dated 2026-12-04, Client User List - Sample 35 Users (v2).xlsx, plus use case context.txt; approved by the user 2026-12-10) |
| Use case | Per-user licensing assessment: align application usage with business needs to recommend the most cost-effective M365 license per user, identify required security and compliance add-ons or higher tiers, and assess Microsoft 365 Copilot readiness (source: use case context.txt) |

## Evidence Boundary

* Source evidence stays in the evidence location above and is read in place. It is not copied into any other repository path, production output, documentation, or commit.
* Sensitive evidence (user names, email addresses, tenant identifiers, per-person license assignments, usage reports, department or role rosters, costs, and credentials) is not reproduced in any tracking or production artifact. Downstream artifacts reference evidence by file name and aggregate findings only.
* The evidence location must be excluded from version control before any evidence is placed there. No gitignore rule currently matches .copilot-tracking/ in this repository.
* External sources (Microsoft licensing documentation, service descriptions) may be cited by public URL.

## Production Output Roots

| Output | Root |
|--------|------|
| Session context and research | .copilot-tracking/research/2026-12-10/ |
| Workshop deliverables (lean canvas) | .copilot-tracking/research/workshop-input/ |
| Plans | .copilot-tracking/plans/2026-12-10/ |
| Changes | .copilot-tracking/changes/2026-12-10/ |
| Reviews | .copilot-tracking/reviews/ |
| Requirements (BRD/PRD) sessions | .copilot-tracking/brd-sessions/ and .copilot-tracking/prd-sessions/ |
| Backlog handoffs | .copilot-tracking/workitems/ or .copilot-tracking/github-issues/ |

## Scope of This Artifact

* This artifact records session context only.
* Not started: research, requirements drafting, backlog item creation.

## Open Items for Human Review

* Add a gitignore exclusion for .copilot-tracking/ (or at least the evidence folder) before placing any evidence in the repository.
