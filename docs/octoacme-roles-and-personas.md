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
- Facilitate project-level meetings (kickoff, cross-team planning, retrospectives)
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

## Delivery Leads

### Role Summary
Delivery Leads, such as Scrum Masters or iteration leads, facilitate team execution and help remove delivery impediments. They improve flow and make commitments, capacity, and blockers visible.

### Responsibilities
- Facilitate team-level sprint or iteration planning, daily coordination, reviews, and retrospectives
- Manage team-level blockers and coordinate escalation for unresolved impediments
- Help the team maintain a sustainable pace and respect capacity
- Monitor progress, dependencies, and delivery risks with the Project Manager
- Encourage continuous improvement of team processes

### Goals
- Reduce preventable delays and delivery friction
- Improve predictability and team collaboration
- Maintain a healthy balance of scope, quality, and capacity

### Typical Communication
- Daily team coordination and planning sessions
- Iteration health and blocker updates
- Retrospective facilitation and follow-up

### Interactions with Existing Roles
- Partners with the **Project Manager** on schedules, dependencies, risks, and escalation
- Helps **Developers** surface technical blockers and coordinate capacity
- Works with the **Product Manager** to keep priorities and backlog readiness clear

---

## UX and Design Leads

### Role Summary
UX and Design Leads represent customer needs in the product experience. They translate research and product goals into usable, accessible interaction and visual designs.

### Responsibilities
- Research user needs and validate usability assumptions
- Create workflows, prototypes, interaction specifications, and design assets
- Define accessibility and usability requirements
- Resolve design trade-offs with technical and product constraints

### Goals
- Deliver intuitive and accessible customer experiences
- Reduce rework caused by unclear or untested design decisions
- Ensure implemented experiences match agreed designs and principles

### Typical Communication
- Design reviews and usability testing
- Handoff sessions with engineering
- Collaboration on acceptance criteria and quality checks

### Interactions with Existing Roles
- Works with the **Product Manager** to frame problems and acceptance criteria
- Partners with **Developers** on feasibility and implementation details
- Defines usability and accessibility checks for **QA/Testing** contributors
- Reviews scope and delivery impact with the **Project Manager**

---

## Release Managers

### Role Summary
Release Managers coordinate release planning and readiness across technical, operational, and stakeholder teams. They help ensure that deployments and announcements are controlled and repeatable.

### Responsibilities
- Maintain the release plan, deployment window, and go/no-go checklist
- Coordinate deployment steps, rollback procedures, and post-release verification
- Ensure release notes and stakeholder communications are prepared
- Track unresolved release blockers and required approvals

### Goals
- Minimize release risk and downtime
- Provide consistent and observable release processes
- Ensure customers and internal teams are prepared for changes

### Typical Communication
- Release readiness reviews
- Deployment coordination and status updates
- Stakeholder and support announcements

### Interactions with Existing Roles
- Partners with the **Project Manager** on release timing and stakeholder dependencies
- Coordinates technical readiness and rollback details with **Developers**
- Works with **QA/Testing** contributors on smoke tests and acceptance verification
- Hands production changes, known issues, and monitoring expectations to Support or Operations Leads

---

## Support and Operations Leads

### Role Summary
Support and Operations Leads represent operational readiness and the customer experience after release. They connect production incidents and feedback to product and delivery improvements.

### Responsibilities
- Plan support readiness, documentation, and operational handoffs
- Monitor production health and coordinate incident response
- Triage customer-impacting issues and communicate status
- Gather support trends and feedback for prioritization

### Goals
- Improve production reliability and supportability
- Reduce time to detect, communicate, and resolve incidents
- Ensure operational needs inform product and delivery decisions

### Typical Communication
- Operational readiness reviews
- Incident updates and post-incident retrospectives
- Support trend and customer feedback reports

### Interactions with Existing Roles
- Provides customer and operational impact context to the **Product Manager**
- Partners with **Developers** on diagnostics, observability, fixes, and handoffs
- Coordinates production readiness and known issues with **Release Managers**
- Supplies operational risks and dependencies to the **Project Manager**

---

## Security and Compliance Leads

### Role Summary
Security and Compliance Leads ensure that project plans account for security, privacy, and regulatory obligations. They help teams identify and address obligations early rather than at release.

### Responsibilities
- Identify applicable security, privacy, and compliance requirements
- Advise on threat modeling, secure design, controls, and remediation
- Review risk findings and approve required exceptions or mitigations
- Coordinate audits, evidence collection, and required validation

### Goals
- Reduce security and compliance risk
- Embed appropriate controls into normal delivery work
- Provide clear traceability for requirements and approvals

### Typical Communication
- Security and compliance reviews
- Risk and exception discussions
- Release readiness checks and audit support

### Interactions with Existing Roles
- Works with the **Product Manager** to define constraints and acceptable scope
- Advises **Developers** on secure implementation and remediation
- Helps **QA/Testing** contributors plan validation for security and compliance requirements
- Reports significant risks and approval needs to the **Project Manager**

---

## Data and Analytics Leads

### Role Summary
Data and Analytics Leads ensure that projects have measurable success criteria, reliable instrumentation, and evidence for decision-making. They turn outcomes into metrics and reporting.

### Responsibilities
- Define analytics plans and success measurement approaches
- Specify required events, dimensions, data quality checks, and reporting
- Analyze experiments and post-release outcomes
- Communicate findings and recommendations to delivery and stakeholder teams

### Goals
- Improve the accuracy and usefulness of success measurements
- Detect unexpected customer or product impact quickly
- Support evidence-based prioritization and iteration

### Typical Communication
- Success metric and instrumentation reviews
- Experiment or release outcome analysis
- Stakeholder updates and decision summaries

### Interactions with Existing Roles
- Partners with the **Product Manager** to define and interpret success metrics
- Coordinates event instrumentation and data availability with **Developers**
- Defines data validation checks with **QA/Testing** contributors
- Provides measurable risks and outcomes to the **Project Manager** and stakeholders

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

