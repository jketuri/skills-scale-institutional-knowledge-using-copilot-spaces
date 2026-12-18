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

## Supporting personas

These personas are optional or project-specific. Teams should add only the roles needed for the work and confirm the accountable person for each responsibility.

### Release Manager

**Role Summary**
Release Managers coordinate release readiness across teams and ensure that deployment and rollback activities are planned and verified.

**Responsibilities**
- Confirm release scope, readiness evidence, deployment windows, and rollback plans
- Coordinate production rollout and post-release verification
- Track release blockers and communicate go/no-go recommendations

**Interactions with existing roles**
- Align release schedules and risks with Project Managers
- Confirm release candidates and mitigations with Developers
- Review acceptance and release evidence with QA
- Coordinate scope and stakeholder impact with Product Managers

**Typical Communication**
- Release readiness reviews
- Deployment runbooks and status updates
- Post-release verification and incident summaries

---

### DevOps / Platform Engineer

**Role Summary**
DevOps and Platform Engineers provide the automation, environments, observability, and operational capabilities needed to build and run the solution.

**Responsibilities**
- Maintain CI/CD pipelines and deployment automation
- Prepare and support test and production environments
- Establish monitoring, logging, and operational readiness
- Improve reliability and recovery capabilities

**Interactions with existing roles**
- Work with Developers on build, deployment, and observability requirements
- Coordinate test environments and automation with QA
- Partner with Release Managers on rollout and rollback procedures
- Surface infrastructure risks and constraints to Project Managers

**Typical Communication**
- Engineering and delivery planning
- Pipeline, environment, and incident channels
- Operational readiness reviews

---

### Scrum Master / Delivery Lead

**Role Summary**
Scrum Masters and Delivery Leads facilitate team processes, remove impediments, and improve the predictability and flow of delivery.

**Responsibilities**
- Facilitate planning, retrospectives, and team improvement
- Identify and remove delivery impediments
- Improve workflow and feedback loops
- Protect sustainable team cadence

**Interactions with existing roles**
- Coordinate dependencies and delivery reporting with Project Managers
- Work with Developers and QA on planning, capacity, and blockers
- Partner with Product Managers on backlog readiness and prioritization

**Typical Communication**
- Sprint or delivery ceremonies
- Team impedance and dependency discussions
- Continuous improvement follow-ups

---

### Security Lead

**Role Summary**
Security Leads establish security expectations and help teams identify, assess, and remediate security risks throughout delivery.

**Responsibilities**
- Guide threat modeling and security risk assessments
- Define required security checks and remediation standards
- Advise on security exceptions and residual risk
- Coordinate response for security issues that affect delivery

**Interactions with existing roles**
- Partner with Developers on secure design and implementation
- Work with QA on security testing and verification
- Coordinate risk, remediation, and release decisions with Project Managers
- Review customer and regulatory impact with Product Managers and stakeholders

**Typical Communication**
- Design and threat-model reviews
- Security findings and remediation tracking
- Release security-readiness reviews

---

### UX / UI Designer

**Role Summary**
UX and UI Designers turn customer needs into usable flows and interfaces and help teams define meaningful usability acceptance criteria.

**Responsibilities**
- Research user needs and validate usability assumptions
- Create and maintain interaction and visual design guidance
- Define accessibility and design acceptance criteria
- Evaluate prototypes and implemented experiences

**Interactions with existing roles**
- Collaborate with Product Managers on problems, outcomes, and priorities
- Work with Developers on feasibility and implementation details
- Review usability and accessibility with QA
- Identify customer-facing trade-offs for Project Managers and stakeholders

**Typical Communication**
- User research and design reviews
- Prototyping sessions
- Acceptance and usability feedback

---

### Technical Writer / Documentation Lead

**Role Summary**
Technical Writers and Documentation Leads ensure that user, operational, and release documentation is accurate and ready for each change.

**Responsibilities**
- Plan and maintain documentation for features and operations
- Keep technical content accurate and easy to find
- Coordinate documentation work with release milestones
- Prepare or review release notes and migration guidance

**Interactions with existing roles**
- Work with Product Managers to reflect feature intent and customer needs
- Confirm technical accuracy with Developers
- Validate documentation with QA
- Coordinate release notes and known changes with Release Managers

**Typical Communication**
- Documentation planning and reviews
- Feature readiness checks
- Release-note and migration-planning updates

---

### Support / Customer Success Representative

**Role Summary**
Support and Customer Success Representatives represent customer needs and operational experience, providing feedback before, during, and after delivery.

**Responsibilities**
- Surface recurring customer needs and reported problems
- Prepare support teams for feature changes
- Monitor post-release feedback and operational questions
- Communicate known issues and mitigation guidance

**Interactions with existing roles**
- Share customer priorities and feedback with Product Managers
- Keep Project Managers informed about stakeholder readiness and impacts
- Coordinate known issues and validation evidence with QA
- Partner with Release Managers on announcements and rollout guidance

**Typical Communication**
- Customer feedback and support reviews
- Release-readiness and stakeholder updates
- Post-release monitoring and issue summaries

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

