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

## UX/Design Leads

### Role Summary
UX/Design Leads turn customer needs and product intent into usable experiences. They own user research, interaction design, prototypes, and usability validation.

### Responsibilities
- Plan and conduct user research and usability testing
- Create workflows, prototypes, accessibility requirements, and design specifications
- Validate that implementation matches the intended user experience
- Identify design risks and propose alternatives

### Goals
- Deliver clear, accessible, and usable experiences
- Align design decisions with customer needs and measurable product outcomes

### Typical Communication
- Design reviews and usability-readout sessions
- Design specifications, prototypes, and accessibility notes
- Handoff reviews with Developers and QA

### Interactions with Existing Roles
- Work with Product Managers to frame problems and define user-centered success criteria
- Partner with Developers on feasibility, implementation details, and design review
- Coordinate with QA to include usability and accessibility checks in acceptance criteria
- Raise unresolved design trade-offs to the Product Manager and Project Manager

---

## QA/Release Managers

### Role Summary
QA/Release Managers own test strategy and release readiness. They coordinate validation, release gates, rollback preparedness, and release communications.

### Responsibilities
- Define test approaches, quality gates, and acceptance evidence
- Coordinate regression, integration, end-to-end, and smoke testing
- Triage defects and confirm readiness for release
- Maintain rollback and release-checklist coordination

### Goals
- Prevent defects from reaching production
- Provide a consistent and repeatable release process

### Typical Communication
- Test plans and defect reports
- Release-readiness reviews and go/no-go checkpoints
- Release verification and rollback exercises

### Interactions with Existing Roles
- Collaborate with Developers on testability, defect triage, and fixes
- Partner with Project Managers on milestones, dependencies, and release schedules
- Review usability and accessibility acceptance with UX/Design Leads
- Coordinate with Operations/SRE Leads and Stakeholder/Customer Representatives on rollout and post-release verification

---

## Data/Analytics Leads

### Role Summary
Data/Analytics Leads define how project outcomes are measured. They own metrics, instrumentation requirements, reporting, and experiment analysis.

### Responsibilities
- Define success metrics and instrumentation requirements
- Validate data quality and ensure events support agreed reporting
- Analyze experiments and product outcomes
- Communicate findings and recommend follow-up actions

### Goals
- Produce reliable evidence for prioritization and delivery decisions
- Ensure teams measure outcomes rather than only output

### Typical Communication
- Metric definitions and analytics plans
- Instrumentation reviews and experiment reports
- Milestone dashboards and outcome updates

### Interactions with Existing Roles
- Work with Product Managers to establish success metrics and evaluate outcomes
- Partner with Developers on event instrumentation and data-quality implementation
- Provide Project Managers with evidence-based milestone and risk reporting
- Share findings with UX/Design Leads to guide research and experience improvements

---

## Security Leads

### Role Summary
Security Leads provide security direction across planning and delivery. They own threat modeling, security acceptance criteria, and remediation priorities.

### Responsibilities
- Define security requirements and threat-modeling expectations
- Review high-risk designs and recommend mitigations
- Coordinate security testing and remediation priorities
- Track unresolved security risks and escalate when needed

### Goals
- Reduce exploitable vulnerabilities and operational security risk
- Integrate security decisions into normal project planning

### Typical Communication
- Threat models and security reviews
- Security acceptance criteria and remediation plans
- Risk escalations and control-validation reports

### Interactions with Existing Roles
- Collaborate with Developers on secure design and implementation
- Partner with QA/Release Managers on security test coverage and release gates
- Work with Project Managers to track security risks, owners, and deadlines
- Coordinate with Operations/SRE Leads on incident response and security monitoring

---

## Operations/SRE Leads

### Role Summary
Operations/Site Reliability Engineering (SRE) Leads define operational readiness for production systems. They own reliability targets, observability, capacity, rollout support, and incident-response expectations.

### Responsibilities
- Define service-level objectives and operational acceptance criteria
- Review architecture for capacity, observability, and failure modes
- Prepare monitoring, alerts, runbooks, and incident procedures
- Support deployments and coordinate incident recovery

### Goals
- Improve availability, resilience, and operational confidence
- Detect and resolve production issues quickly

### Typical Communication
- Operational readiness reviews
- Architecture and capacity assessments
- Dashboards, runbooks, on-call plans, and incident updates

### Interactions with Existing Roles
- Work with Developers on reliability requirements, instrumentation, and failure recovery
- Partner with QA/Release Managers on resilience testing and rollback readiness
- Coordinate rollout dependencies and operational risks with Project Managers
- Provide incident and status updates to Security Leads and Stakeholder/Customer Representatives

---

## Stakeholder/Customer Representatives

### Role Summary
Stakeholder/Customer Representatives provide representative customer context and decision input. They communicate real-world needs, participate in reviews, and help validate that delivered outcomes meet expectations.

### Responsibilities
- Provide user, market, operational, or business context
- Review prototypes, milestones, and acceptance evidence
- Raise priority needs and unresolved constraints
- Support communication and adoption for the stakeholder groups they represent

### Goals
- Ensure the project addresses meaningful customer and business needs
- Improve decision quality through timely stakeholder input

### Typical Communication
- Discovery sessions and solution reviews
- Milestone demos and feedback
- Stakeholder decisions, approvals, and adoption updates

### Interactions with Existing Roles
- Work with Product Managers on discovery, prioritization, and outcome validation
- Provide feedback to UX/Design Leads throughout research and design review
- Participate with QA/Release Managers and Project Managers in readiness and acceptance reviews
- Escalate unresolved business impacts to Project Managers and sponsoring stakeholders

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

