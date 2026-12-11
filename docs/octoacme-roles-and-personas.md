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

## QA Leads / Quality Engineers

### Role Summary
QA Leads and Quality Engineers own the test strategy and provide evidence that the product meets functional, usability, performance, and accessibility expectations.

### Responsibilities
- Define test approaches, quality gates, and release readiness criteria
- Maintain test coverage and trace acceptance criteria to test cases
- Coordinate defect triage, prioritization, and verification
- Identify quality risks and recommend corrective actions
- Promote test automation and continuous quality practices

### Goals
- Prevent defects from reaching customers
- Provide fast, reliable feedback on release readiness
- Increase confidence in product behavior and operational quality

### Typical Communication
- Collaborate with Product Managers to clarify acceptance criteria and edge cases
- Work with Developers on testability, defect reproduction, and verification
- Coordinate with Project Managers on quality risks, dependencies, and release gates
- Consult Release Managers and Security Leads on environment, operational, and security testing

---

## UX Designers / User Researchers

### Role Summary
UX Designers and User Researchers represent customer needs and translate them into usable, accessible, and validated experiences.

### Responsibilities
- Conduct user research and translate findings into experience requirements
- Create and validate flows, prototypes, and interaction designs
- Define usability, content, and accessibility expectations
- Incorporate feedback from users and delivery teams
- Maintain continuity between discovery and implementation

### Goals
- Improve usability and customer satisfaction
- Validate solutions before and after implementation
- Ensure inclusive and accessible experiences

### Typical Communication
- Partner with Product Managers to shape problems, requirements, and success measures
- Work with Developers to align designs with technical constraints and implementation details
- Share research and design dependencies with Project Managers
- Support QA Leads with usability and accessibility acceptance criteria

---

## Security Leads

### Role Summary
Security Leads ensure that project decisions, implementation, and release activities address security, privacy, and compliance requirements.

### Responsibilities
- Define security requirements, threat models, and control expectations
- Review designs and changes for security risks
- Prioritize vulnerabilities and coordinate remediation
- Define security testing and evidence requirements
- Support incident preparation and secure operational practices

### Goals
- Reduce security and privacy risk
- Resolve vulnerabilities before they affect customers
- Make security requirements clear and measurable

### Typical Communication
- Collaborate with Product Managers on risk trade-offs and required security outcomes
- Work with Developers on secure design and implementation
- Coordinate with QA Leads on security test coverage and evidence
- Advise Project Managers and Release Managers on release blockers and compliance dependencies

---

## Release Managers / DevOps or SRE

### Role Summary
Release Managers, DevOps engineers, and Site Reliability Engineers own deployment readiness, operational stability, observability, and recovery support.

### Responsibilities
- Plan and coordinate deployments and environment readiness
- Maintain build, release, rollback, and recovery procedures
- Define operational monitoring and alerting requirements
- Coordinate capacity, infrastructure, and on-call needs
- Assess release risk and verify operational acceptance

### Goals
- Deliver repeatable, reversible releases
- Minimize customer disruption and recovery time
- Maintain reliable, observable services

### Typical Communication
- Align rollout plans with Product Managers and Project Managers
- Coordinate build, configuration, and runbook work with Developers
- Work with QA Leads on release and environment validation
- Engage Security Leads for security-sensitive releases and operational controls

---

## Data Analysts / Data Product Owners

### Role Summary
Data Analysts and Data Product Owners define how project outcomes are measured, validate data quality, and turn evidence into actionable insights.

### Responsibilities
- Define measurement plans, event instrumentation, and success metrics
- Validate dashboards, reports, experiments, and data quality
- Analyze adoption, performance, and customer outcomes
- Identify measurement gaps and recommend follow-up analysis
- Communicate findings and limitations clearly

### Goals
- Establish reliable evidence for product decisions
- Detect outcomes and regressions early
- Improve learning from releases and experiments

### Typical Communication
- Partner with Product Managers to define and interpret success metrics
- Work with Developers on instrumentation and data availability
- Coordinate with QA Leads to validate reporting and data correctness
- Share status and outcome evidence with Project Managers and stakeholders

---

## Stakeholder Sponsors

### Role Summary
Stakeholder Sponsors provide strategic direction, organizational sponsorship, and authority to resolve major scope, investment, or priority decisions.

### Responsibilities
- Define strategic objectives and organizational constraints
- Approve significant scope, funding, or timeline trade-offs
- Remove cross-organizational barriers and influence adoption
- Review outcomes and major risks at key checkpoints
- Reinforce accountability for decisions and follow-through

### Goals
- Keep projects aligned with business strategy
- Enable timely decisions on high-impact trade-offs
- Support adoption and sustained organizational benefit

### Typical Communication
- Align strategy and outcomes with Product Managers
- Receive delivery, risk, and decision summaries from Project Managers
- Resolve escalations with delivery leads and affected stakeholders
- Review major milestones and outcomes with the full delivery team

---

## Customer Success / Support Leads

### Role Summary
Customer Success and Support Leads represent current customer needs, surface adoption and support patterns, and prepare users for releases.

### Responsibilities
- Gather customer feedback, requests, and recurring support issues
- Assess release impact and coordinate customer communications
- Prepare support teams, documentation, and escalation paths
- Share adoption and satisfaction insights with delivery teams
- Escalate urgent customer, quality, or operational risks

### Goals
- Improve customer readiness and adoption
- Reduce avoidable support demand
- Feed real customer evidence into product decisions

### Typical Communication
- Share customer evidence and prioritization context with Product Managers
- Coordinate defect impact and validation with QA Leads and Developers
- Alert Project Managers to release readiness, communication, and support dependencies
- Work with Release Managers on rollout support and incident readiness

---

## Role Interaction Summary

- **Requirements and planning:** Product Managers, UX Designers, and Security Leads define expected customer and control outcomes; Project Managers coordinate work and dependencies.
- **Implementation:** Developers build the solution with guidance from UX, Security, and Data roles.
- **Validation:** QA Leads and Data Analysts verify behavior, quality, metrics, and accessibility; Release Managers confirm operational readiness.
- **Decision escalation:** Project Managers coordinate normal risk and dependency decisions; Stakeholder Sponsors resolve major scope, funding, or strategic trade-offs.
- **Release and operations:** Release Managers and Customer Success or Support Leads prepare operational and customer readiness, while Developers and QA Leads address issues found before or after release.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Select the personas needed for a project while preserving clear accountability for planning, implementation, validation, release, operations, and stakeholder decisions.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

