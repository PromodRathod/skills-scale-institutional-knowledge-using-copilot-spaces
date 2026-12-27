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
UX/Design Leads represent users throughout discovery and delivery. They conduct or guide research, design accessible and usable experiences, and validate that implemented solutions meet user needs.

### Responsibilities
- Lead or coordinate user research, usability testing, and accessibility review
- Create interaction designs, prototypes, and design specifications
- Define usability acceptance criteria and validate completed experiences
- Surface design risks, constraints, and trade-offs during planning
- Maintain consistency with the product's design system and standards

### Goals
- Improve task success, usability, and accessibility
- Reduce late-stage design rework
- Ensure business priorities are translated into clear, user-centered solutions

### Interactions with Existing Roles
- Partner with **Product Managers** to frame problems, shape acceptance criteria, and prioritize user needs.
- Work with **Developers** on feasibility, implementation details, design reviews, and usability validation.
- Collaborate with **Project Managers** to plan discovery, review, and design-validation milestones and to identify user-experience risks.
- Participate most actively during initiation and planning, then in design reviews and acceptance validation throughout delivery.

### Typical Communication
- Research findings and usability reports
- Wireframes, prototypes, and design specifications
- Design critiques and usability-validation sessions

---

## Security/Compliance Leads

### Role Summary
Security/Compliance Leads establish and verify the controls needed to protect users, systems, and organizational obligations. They advise teams on secure design, compliance evidence, and risk treatment.

### Responsibilities
- Define applicable security and compliance requirements
- Conduct or guide threat modeling and control reviews
- Identify security risks and recommend proportionate mitigations
- Review remediation plans and required evidence
- Escalate unresolved high-risk findings to appropriate decision-makers

### Goals
- Prevent avoidable security and compliance exposure
- Make risk and control ownership explicit
- Enable timely, evidence-based risk decisions

### Interactions with Existing Roles
- Work with **Product Managers** to incorporate security and compliance considerations into priorities and trade-offs.
- Partner with **Developers** on secure implementation, code and dependency reviews, remediation, and verification evidence.
- Advise **Project Managers** on security milestones, dependencies, audits, and escalation paths.
- Participate during initiation and architecture planning, with focused reviews before and at release.

### Typical Communication
- Threat models and risk assessments
- Security and compliance checklists
- Control evidence and remediation status updates

---

## Release/Change Managers

### Role Summary
Release/Change Managers coordinate controlled delivery from release readiness through deployment and communication. They ensure changes are approved, reversible, supportable, and understood by affected audiences.

### Responsibilities
- Maintain the release or change plan and approval requirements
- Verify rollback, backout, and communication readiness
- Coordinate deployment windows, dependencies, and freeze periods
- Track change evidence and post-release status
- Communicate release impacts, timing, and known risks

### Goals
- Reduce deployment risk and failed-change impact
- Ensure every release has clear ownership and rollback options
- Improve predictability and stakeholder readiness

### Interactions with Existing Roles
- Coordinate with **Developers** on release candidates, verification evidence, deployment steps, and rollback readiness.
- Work with **Project Managers** to align change activities with schedules, dependencies, approvals, and status reporting.
- Partner with **Product Managers** on rollout strategy, customer impact, feature communication, and release decisions.
- Participate from planning through deployment and post-release review.

### Typical Communication
- Release and change plans
- Approval checklists and readiness reviews
- Deployment notices and rollback reports

---

## Operations/Site Reliability Leads

### Role Summary
Operations/Site Reliability Leads ensure delivered services are observable, supportable, recoverable, and operated within agreed reliability expectations.

### Responsibilities
- Define operational readiness, observability, and supportability requirements
- Review capacity, resilience, alerting, and incident-response readiness
- Coordinate runbooks, escalation routes, and service ownership
- Participate in incident analysis and prioritize operational improvements
- Recommend reliability goals and operational trade-offs

### Goals
- Improve availability, recovery time, and operational confidence
- Prevent undocumented or unsupported production dependencies
- Shorten detection and resolution of incidents

### Interactions with Existing Roles
- Partner with **Developers** on production telemetry, resilience patterns, runbooks, and incident remediation.
- Work with **Project Managers** to plan operational milestones, dependencies, and readiness reviews.
- Collaborate with **Product Managers** on reliability priorities, service expectations, and risk-versus-feature trade-offs.
- Participate during architecture and planning, readiness reviews, releases, incidents, and retrospectives.

### Typical Communication
- Operational readiness reviews
- Service-level and observability plans
- Runbooks, alerts, and incident postmortems

---

## Data/Analytics Leads

### Role Summary
Data/Analytics Leads define how project outcomes are measured and ensure teams have the instrumentation and analysis needed to make evidence-based decisions.

### Responsibilities
- Translate outcomes into measurable success indicators
- Define instrumentation, data-quality, and analysis requirements
- Create baselines and experiment or evaluation plans
- Interpret results and communicate limitations or uncertainty
- Identify follow-up decisions and measures as evidence changes

### Goals
- Make project outcomes measurable and comparable
- Increase confidence in prioritization and launch decisions
- Detect implementation or data-quality issues early

### Interactions with Existing Roles
- Work with **Product Managers** to define success metrics, hypotheses, experiments, and outcome interpretations.
- Partner with **Developers** on event instrumentation, data validation, and reliable measurement.
- Advise **Project Managers** on measurement milestones, reporting requirements, and decision checkpoints.
- Participate during initiation and planning, then through implementation, launch measurement, and retrospectives.

### Typical Communication
- Measurement plans and data dictionaries
- Experiment designs and dashboards
- Outcome summaries and recommendations

---

## Customer Support Leads

### Role Summary
Customer Support Leads represent customer-reported issues, adoption barriers, and operational feedback across delivery and release activities.

### Responsibilities
- Consolidate recurring customer issues and support trends
- Provide reproduction guidance and impact assessment
- Review known issues, release communications, and support readiness
- Identify adoption and documentation gaps
- Feed customer evidence into prioritization and retrospectives

### Goals
- Reduce customer friction and unresolved impact
- Improve the accuracy of launch and support plans
- Ensure customer evidence informs product and delivery decisions

### Interactions with Existing Roles
- Share customer insights with **Product Managers** to inform problem statements, prioritization, and success measures.
- Work with **Developers** on issue reproduction, severity assessment, validation, and known-issue updates.
- Coordinate with **Project Managers** on support readiness, communications, release timing, and follow-through.
- Participate during planning, release readiness, launch, and post-release retrospectives.

### Typical Communication
- Support trend and escalation summaries
- Known-issue updates and customer communications
- Issue reproduction and release-feedback reports

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

