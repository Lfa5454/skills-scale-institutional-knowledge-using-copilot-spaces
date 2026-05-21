# OctoAcme Project Management Docs

Welcome to the centralized documentation for OctoAcme's project management practices. This README summarizes our approach and provides quick links to all core process docs.

## Project Management Process Overview

OctoAcme follows a structured, lifecycle-based approach to project management that emphasizes customer value, iterative delivery, and clear ownership. The methodology encompasses five core phases: **Initiation** (validating business need and stakeholder alignment through a lightweight One-pager), **Planning** (breaking work into shippable increments with defined acceptance criteria and risk management), **Execution** (daily standups, sprints, and continuous testing), **Release** (standardized deployment with smoke tests and rollback plans), and **Closure & Retrospectives** (capturing learnings and driving continuous improvement). This phased approach ensures that projects have explicit decision gates and that scope, timeline, and success metrics are validated before significant investment occurs.

OctoAcme operates with three core roles that define accountability and decision-making: **Project Managers** coordinate delivery, manage schedules and risks, and facilitate cross-team communication; **Product Managers** define what should be built, prioritize backlogs, and measure outcomes using data-driven metrics; and **Developers** implement features, write tests, and collaborate on technical design and risk mitigation. Each role has clear responsibilities, and the organization emphasizes psychological safety and collaborative problem-solving. Weekly alignment between PM and Product Manager, twice-weekly standups for delivery teams, and monthly stakeholder updates form the communication backbone, with ad-hoc escalation paths for blockers (team-level → PM → Product Lead → Sponsor).

Quality and observability are embedded throughout execution: the team uses GitHub Projects with standardized columns (Backlog, Ready, In Progress, In Review, QA, Done), enforces small PRs (≤400 lines), requires at least one approval before merge, and runs automated CI/CD tests, linting, and security scanning. End-to-end smoke tests precede releases, and manual QA validates feature acceptance when needed. The Definition of Done and acceptance criteria are documented for every backlog item, ensuring shared understanding of quality expectations before work begins.

Risk management is continuous rather than one-time: risks are captured in a simple register (with ID, description, impact, likelihood, owner, and mitigation plan) during planning and reviewed weekly. Cross-team dependencies are marked on the project board and escalated during syncs. This, combined with blameless retrospectives after sprints and releases, creates a feedback loop where process improvements, incident learnings, and metric-driven decisions are systematized, tracked with assigned owners and due dates, and measured for impact—embedding continuous improvement into the team's operating rhythm.

## Core Documents

- [Project Management Overview](octoacme-project-management-overview.md) — High-level introduction to OctoAcme's approach, roles, and key artifacts
- [Project Initiation Guide](octoacme-project-initiation.md) — Steps to validate and authorize work, align stakeholders, and create a lightweight plan
- [Project Planning](octoacme-project-planning.md) — Breaking work into shippable increments with acceptance criteria and risk management
- [Execution & Tracking](octoacme-execution-and-tracking.md) — Guidance for managing day-to-day execution and tracking progress toward milestones
- [Risk Management & Communication](octoacme-risks-and-communication.md) — How to identify, manage, and communicate risks and dependencies
- [Release & Deployment Guide](octoacme-release-and-deployment.md) — Standardized processes for releasing features to production
- [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md) — Capturing learnings and converting them into actionable improvements
- [Roles and Personas](octoacme-roles-and-personas.md) — Definition of typical roles and responsibilities

## Getting Started

**New to OctoAcme?** Start with the [Project Management Overview](octoacme-project-management-overview.md) to understand our core principles and how the lifecycle works.

**Starting a new project?** Follow the path: [Initiation](octoacme-project-initiation.md) → [Planning](octoacme-project-planning.md) → [Execution & Tracking](octoacme-execution-and-tracking.md) → [Release](octoacme-release-and-deployment.md) → [Retrospective](octoacme-retrospective-and-continuous-improvement.md).

**Managing risks or stakeholders?** See [Risk Management & Communication](octoacme-risks-and-communication.md) for templates and escalation paths.

Each document contains templates and checklists to help teams deliver consistently. Use these docs as a reference during your project lifecycle, and contribute improvements back to keep our knowledge base current.
