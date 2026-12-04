# OctoAcme Project Management Docs

This folder contains OctoAcme's project management guidance. Use this README as an entry point to the lifecycle, team practices, and supporting process documents.

## Project management process at a glance

OctoAcme manages cross-functional work through an iterative lifecycle: **initiation, planning, execution, release, and close/retrospective**. Initiation validates the business need and measurable outcome, identifies stakeholders and a champion, outlines risks, resources, and milestones, and confirms alignment before planning begins. Planning turns approved work into an actionable, prioritized backlog with acceptance criteria, estimates, a Definition of Done, release milestones, and identified dependencies.

During execution, teams deliver small, testable increments and track work on a shared project board. Project Managers coordinate schedules, risks, dependencies, and communications; Product Managers define outcomes, prioritize the backlog, and measure success; Developers build and test the solution; QA/testing validates quality and acceptance; and stakeholders provide input and approvals. Daily standups, regular delivery and PM/Product syncs, demos, and stakeholder updates keep progress visible. Risks are recorded, reviewed regularly, and escalated through the agreed path when needed.

Quality practices include unit and applicable integration tests, CI checks for tests and linting, security scanning, end-to-end smoke tests for critical flows, and manual QA when needed. Pull requests should be small where possible, linked to issues and acceptance criteria, and reviewed before merging. Releases require acceptance criteria to be met, passing CI and security checks, release notes, smoke tests, and a rollback or mitigation plan; teams verify deployments and communicate outcomes. Retrospectives after sprints, releases, milestones, or incidents capture learnings and turn a small number of prioritized actions into owned, trackable improvements.

## Process documents

- [Project Management Overview](octoacme-project-management-overview.md) — principles, roles, lifecycle, core artifacts, and communication cadence.
- [Project Initiation Guide](octoacme-project-initiation.md) — validating a proposal, aligning stakeholders, and deciding whether to proceed to planning.
- [Project Planning](octoacme-project-planning.md) — backlog creation, estimation, Definition of Done, milestones, risks, and dependencies.
- [Execution & Tracking](octoacme-execution-and-tracking.md) — team rhythm, project board workflow, pull requests, testing, metrics, and blocker escalation.
- [Risk Management & Communication](octoacme-risks-and-communication.md) — risk register, stakeholder updates, incident communication, and escalation paths.
- [Release & Deployment Guide](octoacme-release-and-deployment.md) — release readiness, deployment checks, verification, rollback, and release notes.
- [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md) — retrospective structure and tracking improvement actions.
- [Roles and Personas](octoacme-roles-and-personas.md) — responsibilities, goals, and typical communication for Developers, Product Managers, and Project Managers.
