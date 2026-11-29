---
title: HVE Partner Workshop
description: Workshop for partners to create requirements, context, a backlog, Azure architecture, and publication plans with HVE Core
sidebar_position: 7
author: Microsoft
ms.date: 2026-11-29
ms.topic: tutorial
keywords:
  - partner workshop
  - HVE Core
  - role-based learning
  - Azure architecture
  - Microsoft Marketplace
  - Copilot Agent Store
estimated_reading_time: 8
---

Use this workshop to move a product idea to a connected set of delivery
artifacts. Participants work in one shared project, split into role tracks,
then combine their outputs into a requirements pack, prioritized backlog,
Azure architecture, and publication readiness plan.

The workshop teaches a repeatable workflow. It does not compress production
security review, Azure deployment, or Microsoft Marketplace certification
into a day.

Target publication within two weeks after the workshop. An Azure Managed
Application on Microsoft Marketplace is the preferred route; a Microsoft
Marketplace SaaS offer and the Microsoft 365 Copilot Agent Store are also
strong routes to consider. Confirm the route or combination of routes based on
the product and its distribution needs. Publication remains subject to
readiness, certification, and applicable approvals.

## Workshop Agenda

<!-- markdownlint-disable MD013 -->
| Step | Activity                                                                                  | Time   |
|------|-------------------------------------------------------------------------------------------|--------|
| 1    | [**Workshop Overview**](partner-workshop.md)                                              | 30 min |
| 2    | [Set up Codespaces or local VS Code](partner-workshop-setup.md)                           | 30 min |
| 3A   | [Single Team: Plan, Envision, Design](partner-workshop-role-tracks.md)                       | 90 min |
| 3B   | [Multi-Team for Large Projects](partner-workshop-multi-team.md)                              | 120 min |
| 4    | [Validation & Solution](partner-workshop-solution.md)                                     | 30 min |
| 5    | [Microsoft Marketplace and Copilot Agent Store readiness](partner-workshop-publishing.md) | 60 min |
| 6    | [Handoff to Implementation & Commercialization](partner-workshop-implementation.md)       | 30 min |
<!-- markdownlint-enable MD013 -->

Choose either Step 3A or Step 3B; they are alternative workshop formats, not
consecutive activities. The multi-team format reuses the single-team workflow
and organizes it across multiple teams. Its two illustrated product teams are
examples; the model supports additional product teams.

## Outcomes

By the end of the facilitated session, the team can:

* Provide HVE Core grounded business, user, domain, design, and technical context
* Create business and user requirements with testable acceptance criteria
* Convert requirements into a prioritized GitHub backlog
* Generate and review a Mermaid architecture diagram for an Azure solution
* Plan the steps and approval gates for the preferred Azure Managed Application
  route and evaluate SaaS and Copilot Agent Store routes
* Assign owners and follow-up work toward the two-week publication target

The team should leave with these core artifacts in production locations:

<!-- markdownlint-disable MD013 -->
```text
/
├── .copilot-tracking/
│   ├── architecture/
│   ├── brd-sessions/
│   ├── details/
│   ├── docs/
│   ├── dt/
│   ├── github-issues/
│   ├── plans/
│   ├── prd-sessions/
│   ├── research/
│   └── ux-artifacts/
```
<!-- markdownlint-enable MD013 -->

<!-- markdownlint-disable MD013 -->
| Outcome                | Workshop Artifact Location         | Post-Workshop Path                              |
|------------------------|------------------------------------|-------------------------------------------------|
| Architecture           | `.copilot-tracking/architecture/`  | Review and align the design to delivery phases  |
| Business requirements  | `.copilot-tracking/brd-sessions/`  | Validate business scope before product planning |
| Publication Readiness  | `.copilot-tracking/details/`       | Assess Marketplace and Agent Store readiness    |
| Publication Plan       | `.copilot-tracking/details/`       | Execute marketplace and agent store publication |
| Architecture Decisions | `.copilot-tracking/docs/`          | Implement and validate infrastructure           |
| Design Thinking        | `.copilot-tracking/dt/`            | Continue Design Thinking artifacts              |
| GitHub Backlog         | `.copilot-tracking/github-issues/` | Create approved external work items             |
| Implementation Plan    | `.copilot-tracking/plans/`         | Coordinate team delivery across phases          |
| Requirements and PRD   | `.copilot-tracking/prd-sessions/`  | Refine and lock PRD for development             |
| Context and research   | `.copilot-tracking/research/`      | Customer validation and approval                |
| UX Artifacts           | `.copilot-tracking/ux-artifacts/`  | Implement UI and validate with users            |
<!-- markdownlint-enable MD013 -->

> [!IMPORTANT]
> HVE Core custom agents run in GitHub Copilot and VS Code. They are not
> Microsoft 365 Copilot agents and cannot be uploaded directly to the Agent
> Store. The team should build the customer-facing agent with a supported
> Microsoft 365 agent tool, package it, validate it, and follow the applicable
> organizational catalog or Partner Center publishing route.

## Audience and Roles

Form multidisciplinary teams of four to six people.

<!-- markdownlint-disable MD013 -->
| Track                 | Suggested Participants                                                 | Primary Workshop Output                                                 |
|-----------------------|------------------------------------------------------------------------|-------------------------------------------------------------------------|
| Project Management    | PM, Program manager, Product owner                                     | Outcomes, requirements, priorities, backlog structure                   |
| Subject Matter Expert | Industry SME, Compliance Lead, Operations Lead                         | Domain context, terminology, constraints, evidence                      |
| Design                | UX Designer, Service Designer, Design Thinking Facilitator, Researcher | Personas, User Journey, Accessibility, Responsible AI, Agent experience |
| Technical             | Architect, Forward Deployed Engineer, Security, Platform Lead          | Azure design, diagram, deployment and publication plan                  |
<!-- markdownlint-enable MD013 -->

Review the broader [HVE role guides](../hve-guide/roles/) after the workshop
for ongoing role-specific workflows.

### Sample Scenario

Use this scenario when participants do not bring a project:

> A financial services partner wants to offer a Relationship Manager Intelligence
> Experience to enterprise customers. Relationship managers ask questions in
> Microsoft 365 Copilot and receive consolidated account insights, risk indicators,
> growth opportunities, and recommended next actions from CRM systems, email,
> transaction history, and internal knowledge sources. Each customer deploys the
> Azure data, search, model, API, identity, and monitoring resources into its own
> subscription through an Azure Managed Application. The solution must preserve
> source citations, respect user access controls per account, avoid using customer
> data for model training, and provide operational audit evidence.

Do not use production customer data during the workshop. Use synthetic or
public sample content.

## Participant Flow

1. Review the [workshop overview](partner-workshop.md), choose a scenario, and
   confirm the workshop outcomes.
2. Complete [shared setup](partner-workshop-setup.md) and create the shared
   session context.
3. Follow either the [single-team role guide](partner-workshop-role-tracks.md)
   or the [multi-team guide](partner-workshop-multi-team), based on the chosen
   Step 3 format.
4. Complete the [cross-role solution guide](partner-workshop-solution.md) to
   integrate and validate the role outputs.
5. Complete the [publication guide](partner-workshop-publishing.md), confirm the
   publication route, and record the follow-up work for the two-week target.
6. Complete the [implementation handoff](partner-workshop-implementation.md)
   for approved engineering and commercialization follow-up.

## Completion Standard

The workshop is complete when the team has:

* Reviewed the research and context, business and user requirements, design
  outputs, implementation plan and backlog, architecture, and publication plan
* Completed a UX prototype under `.copilot-tracking/ux-artifacts/` using the
  requirements and design outputs, with synthetic data or mock responses
* Identified unresolved assumptions and assigned owners for publication
  follow-up

Target publication within two weeks after the workshop, subject to deployment,
validation, certification, and applicable approvals.

## Related Guidance

* [Installing HVE Core](install.md)
* [Your First Full Workflow](first-workflow.md)
* [Architecture Diagrams Skill](../agents/project-planning/arch-diagram-builder.md)
* [MCP Configuration](mcp-configuration.md)

---

<!-- markdownlint-disable MD036 -->
*🤖 Crafted with precision by ✨Copilot following brilliant human instruction,
then carefully refined by our team of discerning human reviewers.*
<!-- markdownlint-enable MD036 -->
