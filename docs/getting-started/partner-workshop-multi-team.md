---
title: Partner Workshop Multi-Team Path
description: Extend the HVE partner workshop to multiple product teams with distinct outcomes and shared contracts
sidebar_position: 10
author: Microsoft
ms.date: 2026-11-29
ms.topic: tutorial
keywords:
  - multi-team workshop
  - product teams
  - measurable outcomes
  - team contracts
  - HVE Core
estimated_reading_time: 6
---

<!-- cspell:ignore leancanvas groundedness adrs nfrs secops -->

## Workshop Agenda

<!-- markdownlint-disable MD013 -->
| Step | Activity                                                                                  | Time    |
|------|-------------------------------------------------------------------------------------------|---------|
| 1    | [Workshop Overview](partner-workshop.md)                                                  | 30 min  |
| 2    | [Set up Codespaces or local VS Code](partner-workshop-setup.md)                           | 30 min  |
| 3A   | [Single Team: Plan, Envision, Design](partner-workshop-role-tracks.md)                       | 90 min  |
| 3B   | [**Multi-Team for Large Projects**](partner-workshop-multi-team.md)                          | 120 min |
| 4    | [Validation & Solution](partner-workshop-solution.md)                                     | 30 min  |
| 5    | [Microsoft Marketplace and Copilot Agent Store readiness](partner-workshop-publishing.md) | 60 min  |
| 6    | [Handoff to Implementation & Commercialization](partner-workshop-implementation.md)       | 30 min  |
<!-- markdownlint-enable MD013 -->

Use this path when the workshop covers a program with multiple product
teams.

* Start with one cross-functional product team by default.
* Add teams when separate teams can own distinct business outcomes.
* Organize around outcomes, not technical functions such as data, integration,
  or cloud engineering.
* Treat roles as responsibilities, not headcount; people and specialists can
  support more than one team.
* It is also useful when those teams need to coordinate through shared
  capabilities and contracts.

Do not create a dedicated shared capability team just because a technical
discipline appears in the architecture.

## HVE Multi-Team Structure

Consider a multi-team structure when a capability has multiple consumers,
needs an independent lifecycle, or has sustained engineering demand.
The two product teams shown are examples, not a limit. Add product teams when
they can own distinct business outcomes.

```mermaid
flowchart LR

    OWN["Direction & Ownership<br/>Business Owner · Domain SME · Architect"]

    subgraph HVE["HVE Teams"]
        direction LR
        T1["Team 1: Product/Domain A<br/>PM · Domain SME · UX · FDE"]
        T2["Team 2: Product/Domain B<br/>PM · Domain SME · UX · FDE"]
        T1 -. "Cross-team contract" .-> T2
    end

    subgraph SHARED["Shared Capability Teams"]
        direction LR
        APP["Application Services<br/>Platform · Agent · API · Front-End"]
        DATA["Data & AI<br/>Data Eng · Data Scientist<br/>AI Eng · AI Eval"]
        INT["Enterprise Integration<br/>Architecture · Connectors · Events"]
        OPS["Cloud Ops<br/>Cloud Eng · SRE/AIOps<br/>DevOps · FinOps"]
        SEC["Security, Trust & Compliance"]
    end

    OWN ~~~ HVE
    T1 -.-> APP
    T1 -.-> DATA
    T1 -.-> INT
    T1 -.-> OPS
    T2 -.-> APP
    T2 -.-> DATA
    T2 -.-> INT
    T2 -.-> OPS
    APP --> SEC
    DATA --> SEC
    INT --> SEC
    OPS --> SEC
```

## Run the role tracks

Use the role tracks as a discussion guide, not a completion checklist. Start by
reviewing the program direction, shared context, and intended outcome. Then
review the product-team and shared-capability roles together. Discuss how each
role aligns its work to the direction, uses the shared context, and contributes
to the outcome that binds the teams together. Capture dependencies, contract
needs, and unresolved questions. Choose only the exercises that help clarify
this alignment; participants do not need to complete every exercise during the
workshop.

### Expected artifact tree

Treat `/` as the project root and store workshop tracking artifacts under
`.copilot-tracking/`. Create supporting files in the closest matching folder
using their native file formats.

```text
/
├── .copilot-tracking/
│   ├── architecture/
│   ├── brd-sessions/
│   ├── contracts/
│   │   ├── api/
│   │   ├── data/
│   │   ├── domain/
│   │   ├── events/
│   │   └── mcp/
│   ├── details/
│   ├── docs/
│   ├── dt/
│   ├── github-issues/
│   ├── outcomes/
│   ├── plans/
│   ├── prd-sessions/
│   ├── research/
│   ├── security/
│   ├── teams/
│   │   ├── product-domain-a/
│   │   ├── product-domain-b/
│   │   └── shared-capabilities/
│   │       ├── application-services/
│   │       ├── cloud-operations/
│   │       ├── data-ai/
│   │       ├── enterprise-integrations/
│   │       └── security-trust-compliance/
│   └── ux-artifacts/
```

Create one folder under `.copilot-tracking/teams/` for each product
experience. The tree uses
`product-domain-a/` and `product-domain-b/` as examples; replace them with
stable product identifiers. Use these folders for product-team-owned artifacts.
Keep product source code and tests in their normal repository paths outside
`.copilot-tracking/`. Keep team-owned workshop artifacts in the matching
product folder and reusable capability artifacts under
`.copilot-tracking/teams/shared-capabilities/`; keep workshop state and history
in their corresponding tracking folders.

## Direction and Ownership Team

The Direction and Ownership Team sets program-level direction. Product teams make
decisions within the boundaries and contracts it approves.

### Roles and outputs

<!-- markdownlint-disable MD013 -->
| Role           | Ownership                                                                                                                              | Creates or owns                                                                                                               |
|----------------|----------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| Business Owner | Shared business outcomes, program scope, strategic priorities, investment direction, and measures of success across all product teams  | Program capability, shared PRD, lean canvas, outcome scorecard, cross-team roadmap, shared economics assumptions              |
| Domain SME     | Domain context, terminology, policies, and business rules that apply across all product teams                                          | Shared domain context, cross-team rules, canonical glossary, evidence for shared assumptions                                  |
| Lead Architect | Program boundaries, shared architecture principles, cross-team contracts and dependencies, NFR guardrails, and architecture governance | Program architecture, context diagram, boundaries, NFRs, cross-team contracts, dependency register, architecture review, ADRs |

### Decision rights

| Decision                                         | Accountable role          | Required consultation                                                                                  |
|--------------------------------------------------|---------------------------|--------------------------------------------------------------------------------------------------------|
| Program outcome, scope, and strategic priority   | Business Owner            | Domain SME, Lead Architect, all Product Leads                                                          |
| Shared domain policies and invariants            | Domain SME                | Business Owner, Lead Architect, affected team SMEs                                                     |
| Program boundaries and shared architecture       | Lead Architect            | Business Owner, Domain SME, all Team Solution Architects                                               |
| Cross-team contracts and ownership               | Lead Architect            | Affected Team Solution Architects and capability owners                                                |
| Investment and program-level priority changes    | Business Owner            | Lead Architect, Domain SME, all Product Leads                                                          |
| Exception to a shared architecture standard      | Lead Architect            | Security Architect, affected teams, Architecture Review Board                                          |
| Acceptance of shared program outcomes            | Business Owner            | Domain SME, all Product Leads, operational owner                                                       |
| Significant or cross-team architecture decisions | Architecture Review Board | Lead Architect, affected team architects, Business Owner, relevant security and operations specialists |

### Workshop Artifacts

The Direction team owns only program-level artifacts and decisions shared by
the product teams. Each product team creates the detailed requirements,
scenarios, experience, team architecture, implementation plans, and evidence
needed for its scope under its own team path. Teams also create team-specific
contracts and contribute to the consolidated use-case backlog and shared
contracts in their assigned project or capability paths. The Direction team
sets the shared program strategy and guardrails; it does not author these
team-level details.

| Role           | Artifacts                                                                  | Suggested HVE agent          | Inputs and dependencies                                                                           |
|----------------|----------------------------------------------------------------------------|------------------------------|---------------------------------------------------------------------------------------------------|
| Business Owner | `outcomes/capability.yaml`                                                 | PRD Builder                  | Confirmed use case, beneficiary, evidence, and outcome; depends on Domain SME and product leads   |
| Domain SME     | `contracts/domain/program-domain-context.md`                               | BRD Builder                  | Confirmed domain terms, rules, policies, and sources; depends on Business Owner and domain SMEs   |
| Business Owner | `research/workshop-input/leancanvas.md`                                    | RPI Agent                    | Research, customer evidence, and value assumptions; depends on the RPI Researcher and Domain SME  |
| Lead Architect | `architecture/program-architecture.md`; `architecture/context-diagram.mmd` | System Architecture Reviewer | Approved capability and domain context; depends on product architects and shared capability teams |
| Lead Architect | `contracts/mcp/cross-team-contract.yaml`                                   | System Architecture Reviewer | Shared capability boundaries and consumer needs; depends on API/MCP owners and affected teams     |
| Lead Architect | `details/<use-case>/integration-contracts.md`                              | System Architecture Reviewer | Confirmed systems and dependencies; depends on integration owners and affected teams              |

### Direction Team Sample Prompts

Use these prompts with the suggested HVE agent after applying the reusable
prompt pattern above. Resolve the use case and other known details from the
latest workshop session context; do not require manual placeholder
substitution. Ask only if the context is missing or ambiguous. Treat unknowns
as open questions rather than inventing decisions, measures, or technical
details.

#### Business Owner — RPI Agent

##### Create the Lean Canvas

```text
/rpi-research
Find the most recent workshop session-context artifact. If it is missing or
the latest session is ambiguous, ask me to identify the session before
continuing. Read the use case, evidence location, evidence boundary, and
output roots from that context.

Use the available approved evidence and any existing research for this session.
Update the latest related lean canvas if one exists; otherwise draft one. If the
latest canvas is ambiguous, ask me which one to use. Capture the problem, target
customer segments, value proposition, core offering, channels, revenue model,
costs, success metrics, and unique advantage. Separate facts from assumptions,
mark unknowns for follow-up, and avoid unsupported claims. For each unknown,
ask a human for clarification or research options on the web.

Save the output under
`.copilot-tracking/research/workshop-input/leancanvas.md` and mark it for human review.
```

#### Business Owner — PRD Builder

##### Program capability definition

```text
As the Business Owner, create the shared program capability definition for
the use case identified in the session context as `.copilot-tracking/outcomes/capability.yaml`. Capture the beneficiary,
their need, the measurable outcome, baseline and target if known, timeframe,
and how each product team contributes. Include scope boundaries, evidence,
assumptions, dependencies, and unresolved questions. Use only confirmed
information; mark unknowns clearly instead of inventing values. Keep this
program-level and concise.
```

#### Domain SME — BRD Builder

##### Shared program domain context

```text
As the Domain SME, document the domain context shared by the product teams
for the use case identified in the session context in
`.copilot-tracking/contracts/domain/program-domain-context.md`. 
Capture the relevant domain
concepts, actors, shared constraints and policies, canonical terminology,
evidence or sources, assumptions, and unresolved questions. Include only
context that applies across the teams. Mark uncertain details for follow-up;
leave team-specific scenarios, detailed rules, and acceptance criteria to each
team.
```

#### Lead Architect — System Architecture Reviewer

##### Program architecture and system context diagram

```text
As the Lead Architect, for the use case identified in the session context and its
related implementation plan, requirements, and experience draft.
If the session or relevant artifacts are missing or ambiguous, ask me to
identify them. Read the use case, evidence boundary, and approved output
roots from the session context. Use the approved capability definition and
shared program domain context for that use case.

Document the program architecture in `.copilot-tracking/architecture/program-architecture.md`
and create the Mermaid system context diagram in
`.copilot-tracking/architecture/context-diagram.mmd`. Show the actors,
systems, shared capabilities, team responsibilities, and important
interactions and boundaries. Separate confirmed facts from proposals, avoid
selecting technologies without evidence, and list unresolved architectural
questions. Keep team-internal design details in the teams' own artifacts.

Create architecture notes aligned to the implementation plan. For each
phase, describe the solution approach, major tradeoffs, cloud architecture,
and relevant Well-Architected concerns. Address Microsoft Marketplace and
Microsoft 365 Copilot Agent Store publication needs, including packaging,
discoverability, supportability, and integration expectations. Assess
whether Microsoft IQ has relevant implications; state assumptions and open
questions rather than inventing requirements.

Save the architecture design plan under `.copilot-tracking/architecture/` using an
approved output root from the session context and link it from the
architecture notes for human review.
```

## HVE Product Teams

Each HVE team owns an end-to-end product, bounded business capability, or domain
outcome. A small initiative may need only one team; a large program may use
several teams with the same structure.

Use program-level files for
strategic artifacts shared across the teams. Each team creates its own detailed
requirements, scenarios, acceptance criteria, contracts, architecture, plans,
backlog, and evidence under its team paths, linking to shared program decisions
instead of duplicating them. Store each team's primary artifacts under
`teams/<product-domain>/`.
Keep source code and tests in their approved repository locations.

Follow the Single Team - Role Tracks for each HVE Team responsible for product domain outcome, aligned to the Direction and Ownership Team artifacts.

Goto **[Single Team: Plan, Envision, Design](partner-workshop-role-tracks)**.

## Shared Capability Teams

Shared capability teams provide reusable services, platforms, standards, and
guardrails to multiple HVE teams. Prefer self-service capabilities over
centralized approval bottlenecks.

When coordination spans multiple shared capability teams, consider one shared
Project Manager to track scope, milestones, risks, dependencies, and stakeholder
communication across them. This role supports delivery coordination without
replacing the technical decisions or ownership of the teams' specialists.

Review these shared-capability roles and artifact maps as a group. Discuss how
their responsibilities support the program direction and fit the shared context
and outcome. Identify where product teams need to align with capability owners,
and record key dependencies or contract questions. The listed exercises are
options for the discussion, not work that every participant must complete.

### Application Services Team

| Role              | Ownership                                                                                | Creates or owns                                                                                        |
|-------------------|------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|
| Platform Engineer | Shared application platform, reusable services, developer experience, platform standards | Platform blueprint, service catalogue, templates, golden paths, platform runbook                       |
| Agent Developer   | Reusable agents, orchestration, tools, memory patterns, agent lifecycle                  | Agent specification, tool catalogue, orchestration flow, evaluation plan, operating guide              |
| API Engineer      | Shared APIs, MCP services, schemas, versioning, interface reliability                    | OpenAPI/MCP specification, schemas, examples, error model, versioning policy, service-level objectives |
| Frontend Engineer | Product-specific UI components, accessibility implementation, front-end integration      | Component specifications and integration guides stored in the matching product-domain folder           |

#### Application Services artifact map

| Role              | Artifacts                                                                                                           | Suggested HVE agent                                            | Inputs and dependencies                                                                                                            |
|-------------------|---------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|
| Platform Engineer | `teams/shared-capabilities/application-services/platform-blueprint.md`; service catalogue, templates, golden paths  | System Architecture Reviewer                                   | Approved capability and NFRs; depends on Cloud Operations, Security, and product-team requirements                                 |
| Agent Developer   | `teams/shared-capabilities/application-services/shared-agent-specification.md`; evaluation plan and operating guide | RPI Agent; Copilot Agent Store Coach for publication readiness | Approved PRD and use case; depends on API/MCP contracts, Data & AI, Security, and evaluation requirements                          |
| API Engineer      | `contracts/api/shared-api.yaml`; shared contracts under `contracts/mcp/`                                            | System Architecture Reviewer                                   | Approved domain/data contracts and consumer needs; depends on Domain SME, Data & AI, and Security                                  |
| Frontend Engineer | `teams/<product-domain>/component-specification.md`; integration guide                                              | UX/UI Designer                                                 | Approved PRD, user flows, UX artifacts, and API contracts; depends on product team, API/MCP owners, and accessibility requirements |

#### Application Services prompt examples

* **Platform Engineer:** Design a reusable application platform for multiple
  HVE teams. Include supported workloads, platform services, self-service
  workflows, deployment templates, observability, security controls, operational
  ownership, service limits, and onboarding instructions. Save the draft as
  `teams/shared-capabilities/application-services/platform-blueprint.md`.
* **Agent Developer:** Design a reusable agent for [use case]. Document its
  goal, instructions, tools, data sources, memory, permissions, failure modes,
  human approvals, evaluation criteria, telemetry, and lifecycle ownership.
  Save the specification as
  `teams/shared-capabilities/application-services/shared-agent-specification.md`
  and MCP tool
  contracts under `contracts/mcp/`.
* **API Engineer:** Create an API or MCP contract for [shared capability].
  Include operations, schemas, authentication, authorization, validation, error
  responses, idempotency, rate limits, versioning, observability, examples, and
  ownership. Save OpenAPI contracts under `contracts/api/`; save MCP contracts
  under `contracts/mcp/`.
* **Frontend Engineer:** Using the approved PRD, user flows, UX artifacts, and
  API contracts for [product domain], define the component boundaries, data
  flow, API interactions, loading, empty, error, and success states, responsive
  behavior, accessibility requirements, validation, and acceptance criteria.
  Identify dependencies and open questions for the product team and API/MCP
  owners; do not invent contract behavior. Save the component specification
  and integration guide under `teams/<product-domain>/`.

### Data & AI Team

| Role                   | Ownership                                                                                         | Creates or owns                                                                                     |
|------------------------|---------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|
| Data Engineer          | Data products, ingestion, transformation, quality, access, lineage, data contracts                | Data-product specification, catalog, schema, data contract, quality rules, lineage, pipeline design |
| Data Scientist         | Experimentation, analytical methods, model assumptions, metrics, limitations                      | Analysis notebook, synthetic dataset, generation code, experiment report, model card                |
| AI Engineer            | Models, retrieval, agentic AI implementation, prompt flows, AI integration                        | AI architecture, model configuration, retrieval design, prompt specification, deployment assets     |
| AI Evaluation Engineer | Evaluation framework, quality thresholds, safety tests, regression testing, production monitoring | Evaluation suite, test dataset, quality scorecard, release thresholds, monitoring specification     |

#### Data & AI artifact map

| Role                   | Artifacts                                                                                                 | Suggested HVE agent                                     | Inputs and dependencies                                                                                              |
|------------------------|-----------------------------------------------------------------------------------------------------------|---------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| Data Engineer          | `contracts/data/data-product.yaml`; `teams/shared-capabilities/data-ai/data-pipeline-design.md`           | Data Science and Engineering Coach                      | Approved domain sources and data needs; depends on Domain SME, data owners, and privacy/security requirements        |
| Data Scientist         | `teams/shared-capabilities/data-ai/experiment-report.md`; notebook, synthetic data, and model card        | Experiment Designer; Data Science and Engineering Coach | Approved hypothesis and outcome measures; depends on Data Engineer and Business Owner                                |
| AI Engineer            | `teams/shared-capabilities/data-ai/ai-implementation-design.md`; model configuration and retrieval design | Data Science and Engineering Coach                      | Approved use case, data contracts, and model constraints; depends on Data Engineering, API owners, and Security      |
| AI Evaluation Engineer | `teams/shared-capabilities/data-ai/ai-evaluation-plan.md`; test data, scorecard, and release thresholds   | Data Science and Engineering Coach                      | Approved AI design and success/safety criteria; depends on AI Engineer, product owners, and Responsible AI reviewers |

#### Data & AI prompt examples

* **Data Engineer:** Specify a data product for [domain]. Include sources,
  ownership, schema, meaning, quality rules, sensitivity, retention, lineage,
  transformations, access controls, service levels, consumers, and limitations.
  Save the data contract as `contracts/data/data-product.yaml` and the pipeline
  design as `teams/shared-capabilities/data-ai/data-pipeline-design.md`. Keep related schemas,
  quality rules, and lineage details under `contracts/data/`.
* **Data Scientist:** Design an evidence-based experiment for [business
  hypothesis]. Define the dataset, synthetic-data needs, baseline, metrics,
  method, assumptions, limitations, risks, analysis steps, and decision
  threshold. Do not invent unavailable production data. Save the report,
  report and model card under `teams/shared-capabilities/data-ai/`, using
  `teams/shared-capabilities/data-ai/experiment-report.md` for the report.
  Put runnable notebooks, generation code, and test datasets in approved
  repository locations outside `.copilot-tracking/`.
* **AI Engineer:** Design the AI implementation for [use case]. Compare model
  and retrieval options, then document the selected design, grounding sources,
  prompt structure, tool use, data flow, latency, cost, safety controls,
  deployment, and fallback behavior. Save the design as
  `teams/shared-capabilities/data-ai/ai-implementation-design.md`; keep model
  design notes and prompt specifications under
  `teams/shared-capabilities/data-ai/`. Put executable configuration and
  deployment assets in approved repository locations outside
  `.copilot-tracking/`.
* **AI Evaluation Engineer:** Create an evaluation plan for [AI capability].
  Include task-success metrics, quality criteria, groundedness, safety, fairness,
  latency, cost, test and adversarial cases, release thresholds, regression
  checks, and production-monitoring signals. Save the plan as
  `teams/shared-capabilities/data-ai/ai-evaluation-plan.md`; keep the evaluation
  suite, test data, scorecard, thresholds, and monitoring specification under
  `teams/shared-capabilities/data-ai/`.

### Enterprise Integration Team

The Enterprise Integration Team owns reusable connections to confirmed
enterprise systems and coordinates integration dependencies across product
teams. Agree boundaries with Application Services, Data & AI, Cloud Operations,
and Security, Trust & Compliance. Keep authoritative API, MCP, data, and event
contracts with their owners; reference them rather than duplicating schemas.

| Role                       | Ownership                                                                             | Creates or owns                                                                             |
|----------------------------|---------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|
| Integration Architect      | Enterprise-system boundaries, integration patterns, dependencies, technical decisions | Integration architecture, system dependency register, contract references, ADRs             |
| Integration Engineer       | Reusable connectors, adapters, mappings, orchestration, integration lifecycle         | Connector design, mapping specification, implementation plan, connector code and runbook    |
| Event / Messaging Engineer | Event flows, delivery semantics, ordering, duplicate handling, replay and recovery    | Event contract, messaging design, recovery procedures, consumer onboarding guide            |
| Integration Test Engineer  | Cross-system contract verification, end-to-end tests, failure and recovery validation | Integration test plan, contract tests, safe test fixtures, acceptance and recovery evidence |

#### Enterprise Integration artifact map

| Role                       | Artifacts                                                                            | Suggested HVE agent          | Inputs and dependencies                                                                                         |
|----------------------------|--------------------------------------------------------------------------------------|------------------------------|-----------------------------------------------------------------------------------------------------------------|
| Integration Architect      | `teams/shared-capabilities/enterprise-integrations/integration-architecture.md`      | System Architecture Reviewer | Approved requirements and confirmed systems; depends on system owners, Domain SMEs, and product-team architects |
| Integration Engineer       | `teams/shared-capabilities/enterprise-integrations/connector-implementation-plan.md` | RPI Agent                    | Approved integration design and contracts; depends on Integration Architect, API/MCP owners, and Security       |
| Event / Messaging Engineer | `teams/shared-capabilities/enterprise-integrations/messaging-design.md`              | System Architecture Reviewer | Event needs and approved contracts; depends on producers, consumers, and contract owners                        |
| Integration Test Engineer  | `teams/shared-capabilities/enterprise-integrations/integration-test-plan.md`         | RPI Agent                    | Approved contracts, acceptance criteria, and test environment; depends on product teams and integration owners  |

#### Enterprise Integration prompt examples

* **Integration Architect:** Define the enterprise integration architecture for
  [use case] using approved requirements and confirmed source and destination
  systems. Identify producing and consuming teams, system owners, authoritative
  data, interaction sequences, protocol choices, dependencies, trust boundaries,
  resilience, and operational ownership. Reference owner-approved contracts
  under `contracts/api/`, `contracts/mcp/`, `contracts/data/`, and
  `contracts/events/`; record missing systems, owners, or contract details as
  open questions. Save the architecture as
  `teams/shared-capabilities/enterprise-integrations/integration-architecture.md`.
  Record significant decisions under `docs/planning/adrs/`.
* **Integration Engineer:** Plan a reusable connector for [confirmed enterprise
  system] from approved integration architecture and contracts. Include field
  mappings, validation, identity and permissions, secrets handling, timeouts,
  retries, idempotency where needed, rate limits, observability, deployment,
  rollback, and support ownership. Do not invent endpoints or credentials.
  Save the plan as
  `teams/shared-capabilities/enterprise-integrations/connector-implementation-plan.md`;
  keep mapping specifications and runbooks in that capability folder. Put
  runnable connector code, tests, and fixtures in their approved repository
  locations outside `.copilot-tracking/`.
* **Event / Messaging Engineer:** Design messaging for [confirmed cross-team
  interaction]. Identify producers, consumers, event meaning, schema owners,
  delivery guarantees, ordering, duplicate handling, retention, replay,
  failure handling, and authorization. Do not select a broker or assume event
  delivery is required without evidence. Save the design as
  `teams/shared-capabilities/enterprise-integrations/messaging-design.md`.
  Put agreed event contracts under `contracts/events/` and link them from the
  design; keep recovery and consumer onboarding guidance in the capability folder.
* **Integration Test Engineer:** Create an integration test plan for [confirmed
  integration] using approved contracts and acceptance criteria. Cover schema
  compatibility, mappings, authorized and denied calls, dependency outages,
  invalid responses, retries, duplicates, and recovery where applicable.
  Identify test owners, approved environments, safe synthetic fixtures, and
  evidence needed from each producing and consuming team. Do not use production
  data or contact live systems without authorization. Save the plan as
  `teams/shared-capabilities/enterprise-integrations/integration-test-plan.md`;
  keep acceptance evidence in that capability folder. Put runnable contract
  tests and fixtures in their approved repository locations outside
  `.copilot-tracking/`.

### Cloud Engineering & Operations Team

| Role                      | Ownership                                                                                         | Creates or owns                                                                                   |
|---------------------------|---------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|
| Cloud / Platform Engineer | Landing zones, cloud foundations, network, identity integration, compute, shared infrastructure   | Cloud architecture, Infrastructure as Code, environment strategy, capacity plan, platform runbook |
| SRE / AIOps Engineer      | Reliability, service levels, observability, incident management, automation, operational learning | SLOs, service-health dashboard, telemetry plan, runbook, alert design, incident-response process  |
| DevOps Engineer           | CI/CD, environments, release automation, configuration, testing gates, rollback                   | Pipeline definition, branching strategy, environment plan, release process, rollback procedure    |
| FinOps / AI FinOps        | Cloud and AI unit economics, budgets, optimization, allocation, value-to-cost measurement         | Cost model, budget, unit-economics scorecard, tagging/allocation model, optimization backlog      |

#### Cloud Operations artifact map

| Role                      | Artifacts                                                                        | Suggested HVE agent                                         | Inputs and dependencies                                                                               |
|---------------------------|----------------------------------------------------------------------------------|-------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| Cloud / Platform Engineer | `teams/shared-capabilities/cloud-operations/cloud-foundation-design.md`          | System Architecture Reviewer                                | Approved architecture, NFRs, and security guardrails; depends on Security and platform owners         |
| SRE / AIOps Engineer      | `teams/shared-capabilities/cloud-operations/service-reliability-plan.md`         | System Architecture Reviewer                                | Service requirements and architecture; depends on Cloud Platform, DevOps, and product-team owners     |
| DevOps Engineer           | `teams/shared-capabilities/cloud-operations/delivery-pipeline-design.md`         | RPI Agent                                                   | Approved architecture, test gates, and security requirements; depends on platform and security owners |
| FinOps / AI FinOps        | `teams/shared-capabilities/cloud-operations/cost-model.md`; budget and scorecard | System Architecture Reviewer; no dedicated HVE FinOps agent | Workload and cost assumptions; depends on Business Owner, Cloud Operations, and Data & AI teams       |

#### Cloud Operations prompt examples

* **Cloud / Platform Engineer:** Design the cloud foundation for [solution].
  Include subscription/resource organization, networking, identity, compute,
  storage, regional deployment, resilience, backup, policy, secrets, monitoring,
  capacity, infrastructure as code, and operational ownership. Save the design
  as `teams/shared-capabilities/cloud-operations/cloud-foundation-design.md`;
  put runnable infrastructure code and deployment assets in their approved
  repository locations outside `.copilot-tracking/`.
* **SRE / AIOps Engineer:** Create the production-reliability plan for [service].
  Define SLIs, SLOs, error budgets, telemetry, alerts, dashboards, failure
  modes, automated remediation, incident roles, runbooks, recovery objectives,
  and post-incident learning. Save the plan as
  `teams/shared-capabilities/cloud-operations/service-reliability-plan.md` and
  update shared SLOs
  in `architecture/nfrs.yaml`.
* **DevOps Engineer:** Design CI/CD for [solution]. Include repository
  structure, branching, pull-request checks, builds, automated tests, security
  scans, artifact management, environment promotion, approvals, deployment,
  rollback, and audit evidence. Save the design as
  `teams/shared-capabilities/cloud-operations/delivery-pipeline-design.md`;
  keep workflow and
  pipeline definitions in their approved repository locations.
* **FinOps / AI FinOps:** Create a cost model for [solution]. Include workloads,
  cost drivers, token and compute assumptions, fixed and variable costs,
  allocation, budgets, alerts, unit cost per business outcome, optimization
  options, and scale/stop thresholds. Save the model as
  `teams/shared-capabilities/cloud-operations/cost-model.md`; keep budgets,
  scorecards, and the optimization backlog in
  `teams/shared-capabilities/cloud-operations/`.

## Security, Trust & Compliance Team

| Role                                   | Ownership                                                                                             | Creates or owns                                                                                         |
|----------------------------------------|-------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| Security Architect                     | Security architecture, trust boundaries, control selection, exceptions, cross-team security direction | Security architecture, threat model, control matrix, trust-boundary diagram, exception register         |
| Security Engineer                      | Implementation and verification of preventative and detective security controls                       | Security-control implementation plan, test evidence, secure configuration, remediation backlog          |
| Identity / SecOps Engineer             | Identity lifecycle, privileged access, runtime detection, investigation, response                     | Identity model, access matrix, security-monitoring requirements, incident playbook, response automation |
| Responsible AI / Compliance Specialist | Responsible AI, privacy, regulatory obligations, policy interpretation, evidence                      | RAI assessment, privacy assessment, compliance matrix, guardrails, testing requirements, evidence plan  |

### Security team artifact map

| Role                                   | Artifacts                                        | Suggested HVE agent                                                               | Inputs and dependencies                                                                                           |
|----------------------------------------|--------------------------------------------------|-----------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|
| Security Architect                     | `security/policies/security-architecture.md`     | Security Planner                                                                  | Approved architecture and data flows; depends on Lead Architect and affected product teams                        |
| Security Engineer                      | `security/policies/security-controls-plan.md`    | Security Planner                                                                  | Approved threat model and security requirements; depends on Security Architect and control owners                 |
| Identity / SecOps Engineer             | `security/policies/identity-and-secops-plan.md`  | Security Planner                                                                  | Identity model and operational requirements; depends on identity owners, Cloud Operations, and Security Architect |
| Responsible AI / Compliance Specialist | `security/policies/rai-compliance-assessment.md` | RAI Planner; Privacy Planner or Accessibility Planner for those specialist scopes | Approved use case and data flows; depends on product, privacy, accessibility, and compliance stakeholders         |

### Security, Trust & Compliance prompt examples

* **Security Architect:** Create a security architecture for [solution]. Identify
  assets, identities, trust boundaries, threats, abuse cases, controls, data and
  network protection, secrets, monitoring, residual risks, exceptions, and
  accountable owners. Save the architecture and threat model under
  `security/policies/`, using `security/policies/security-architecture.md` as
  the main file.
* **Security Engineer:** Translate the approved threat model into implementable
  controls. Map each threat to preventative, detective, and recovery controls,
  validation tests, evidence, owner, delivery milestone, and residual risk. Save
  the plan and related test evidence under `security/policies/`, using
  `security/policies/security-controls-plan.md` as the main file.
* **Identity / SecOps Engineer:** Design the identity and runtime-security model
  for [solution]. Include users, workloads, managed identities, roles, least
  privilege, privileged access, logging, detections, investigation, containment,
  recovery, and evidence retention. Save the plan and supporting access matrix
  and incident playbook under `security/policies/`, using
  `security/policies/identity-and-secops-plan.md` as the main file.
* **Responsible AI / Compliance Specialist:** Review [AI solution] for
  Responsible AI, privacy, accessibility, and regulatory requirements. Identify
  impacted principles, potential harms, affected groups, mitigations, human
  oversight, transparency, data controls, tests, evidence, unresolved risks, and
  approval owners. Save the assessment and supporting privacy, compliance, and
  evidence artifacts under `security/policies/`, using
  `security/policies/rai-compliance-assessment.md` as the main file.
<!-- markdownlint-enable MD013 -->

## Expected outcome

By the end of the workshop, teams should have:

* A shared understanding of how product and capability roles align to the
  program direction, shared context, and intended outcome
* Team-owned requirements and plans traceable to measurable outcomes
* Documented shared contracts and cross-team dependencies
* Initial integrated acceptance criteria spanning the teams, where useful

These are workshop outcomes, not a requirement to finish every listed artifact
or exercise. Keep all outputs marked as drafts until a responsible human reviews
them.

## Working session reminder

Keep the output concise and action-oriented. Do not wait for perfect
information. The goal is to produce a reviewed draft that the team can refine
after the workshop.

Proceed to the [solution guide](partner-workshop-solution.md).

## Related guidance

* [Partner Workshop Setup](partner-workshop-setup)
* [Partner Workshop Role Guide](partner-workshop-role-tracks)
* [Partner Workshop Solution](partner-workshop-solution)

---

<!-- markdownlint-disable MD036 -->
*🤖 Crafted with precision by ✨Copilot following brilliant human instruction,
then carefully refined by our team of discerning human reviewers.*
<!-- markdownlint-enable MD036 -->
