# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Release Manager

### Role Summary
Release Managers coordinate release readiness and ensure that software moves into production through a controlled, observable process.

### Responsibilities
- Confirm that acceptance criteria, tests, and security checks are complete
- Coordinate deployment windows, release notes, and stakeholder announcements
- Maintain rollback and mitigation plans
- Facilitate go/no-go decisions and post-deployment verification

### Goals
- Improve release predictability and reduce deployment risk
- Ensure clear ownership for release preparation and recovery
- Provide consistent, timely communication throughout releases

### Typical Communication
- Release readiness reviews and go/no-go meetings
- Release plans, notes, and status updates
- Incident coordination and rollback decisions

### Interactions with Existing Roles
- Works with the Project Manager to align timelines, dependencies, communications, and escalation needs.
- Coordinates with Developers and QA/Testing to confirm implementation, test, and verification readiness.
- Coordinates with Security on required security approvals and risk acceptance.
- Shares release plans and outcomes with Product Managers and Stakeholders.

---

## QA Lead

### Role Summary
QA Leads define quality strategy and help teams build testable features that meet acceptance and operational requirements.

### Responsibilities
- Define test strategies, quality gates, and coverage priorities
- Coordinate unit, integration, end-to-end, smoke, and manual testing activities
- Validate acceptance criteria and track quality risks and defects
- Coach teams on testability and continuous quality practices

### Goals
- Reduce escaped defects and production risk
- Ensure consistent, evidence-based acceptance decisions
- Improve quality coverage while maintaining delivery flow

### Typical Communication
- Test-plan and quality-risk reviews
- Sprint planning and defect-triage sessions
- Release and acceptance-readiness updates

### Interactions with Existing Roles
- Partners with Product Managers to clarify acceptance criteria and desired outcomes.
- Collaborates with Developers on testability, automation, defect reproduction, and resolution.
- Provides quality status and risk updates to the Project Manager.
- Coordinates with the Release Manager on release gates and post-deployment smoke verification.
- Works with the Security Lead on security testing and the UX/Design Lead on usability and accessibility validation.

---

## Security Lead

### Role Summary
Security Leads establish security requirements and provide guidance for identifying, managing, and escalating security risks throughout the project lifecycle.

### Responsibilities
- Define security requirements and review security-sensitive designs
- Coordinate threat modeling and security testing
- Track remediation of security findings
- Support incident response and security-related escalation

### Goals
- Reduce preventable security risks
- Integrate security considerations into planning and delivery
- Ensure timely, accountable risk decisions and incident response

### Typical Communication
- Threat-model and security-review sessions
- Risk-register and remediation updates
- Security incident coordination and post-incident reviews

### Interactions with Existing Roles
- Works with Developers to embed secure design and implementation practices.
- Partners with QA/Testing on security tests and acceptance evidence.
- Advises the Project Manager and Product Manager on security risks, mitigations, and trade-offs.
- Supports the Release Manager with security readiness and approval decisions.
- Escalates material risks to Sponsors or designated security leadership through the Project Manager.

---

## UX/Design Lead

### Role Summary
UX/Design Leads represent user needs and guide the team through research, interaction design, visual consistency, and accessibility decisions.

### Responsibilities
- Facilitate user research and translate findings into design direction
- Define interaction, visual, and accessibility requirements
- Review designs for usability and product consistency
- Validate that implemented experiences match approved designs

### Goals
- Improve usability and accessibility
- Ensure customer value is reflected in product decisions
- Reduce rework caused by late usability or design findings

### Typical Communication
- Design and research reviews
- Sprint planning and implementation check-ins
- Usability, accessibility, and acceptance-validation sessions

### Interactions with Existing Roles
- Collaborates with Product Managers on problem framing, priorities, success measures, and acceptance criteria.
- Works with Developers to clarify designs, feasibility constraints, and implementation details.
- Partners with QA/Testing on usability and accessibility acceptance.
- Shares research and design rationale with Stakeholders and incorporates approved feedback.
- Coordinates with the Project Manager on design dependencies and review schedules.

---

## Data/Analytics Lead

### Role Summary
Data/Analytics Leads ensure that project outcomes, experiments, and operational behavior can be measured reliably and interpreted consistently.

### Responsibilities
- Define success measures, instrumentation requirements, and reporting plans
- Validate event definitions and data quality
- Analyze usage and experiment results
- Recommend product or delivery adjustments based on evidence

### Goals
- Improve confidence in success metrics and impact estimates
- Increase visibility into customer behavior and system performance
- Support timely, data-informed decisions

### Typical Communication
- Metrics and instrumentation reviews
- Dashboard and experiment-readout sessions
- Weekly delivery and stakeholder reporting

### Interactions with Existing Roles
- Partners with Product Managers to align metrics with product outcomes and prioritization.
- Coordinates with Developers on telemetry, event schemas, dashboards, and observability.
- Works with QA/Testing to validate instrumentation and data quality.
- Provides evidence and reporting to Project Managers and Stakeholders.
- Supports Release Managers with post-release verification and adoption or usage analysis.

---

## Technical Writer

### Role Summary
Technical Writers create and maintain accurate, approachable documentation for users and delivery teams.

### Responsibilities
- Produce and maintain user documentation, API documentation, and runbooks
- Coordinate release communications and migration guidance
- Apply documentation standards and review processes
- Validate that documentation matches implemented behavior

### Goals
- Improve the completeness and usability of documentation
- Reduce support burden and adoption friction
- Keep operational and customer-facing information synchronized with releases

### Typical Communication
- Documentation and release-readiness reviews
- Developer and design interviews
- User-support and stakeholder feedback sessions

### Interactions with Existing Roles
- Works with Developers to verify technical accuracy and document APIs, workflows, and runbooks.
- Partners with Product Managers to reflect feature intent and customer needs.
- Coordinates with QA/Testing and the UX/Design Lead to validate task flows and acceptance documentation.
- Supports Release Managers with release notes and migration instructions.
- Uses Stakeholder and support feedback to prioritize documentation improvements.

---

## Scrum Master / Delivery Facilitator

### Role Summary
Scrum Masters and Delivery Facilitators help the delivery team maintain effective cadence, collaboration, and continuous improvement.

### Responsibilities
- Facilitate agreed ceremonies and planning activities
- Identify and help remove impediments
- Coach teams on iterative delivery and healthy team practices
- Monitor delivery flow and improvement actions

### Goals
- Improve flow, predictability, and team effectiveness
- Reduce avoidable impediments and meeting friction
- Reinforce psychological safety and continuous improvement

### Typical Communication
- Standups, sprint planning, retrospectives, and refinement sessions
- Impediment and delivery-flow reviews
- Continuous-improvement action tracking

### Interactions with Existing Roles
- Supports Developers and QA/Testing in planning, refinement, retrospectives, and delivery flow.
- Aligns with the Project Manager on risks, dependencies, schedules, and escalations.
- Helps Product Managers maintain backlog clarity and an achievable iteration cadence.
- Coordinates improvement actions with Stakeholders when changes affect broader teams or commitments.
- Connects with the UX/Design Lead and Technical Writer to ensure cross-functional work is included in planning.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
