# Labor Market ML — SOC Coding Knowledge Base

This repository consolidates the project knowledge and deliverables for **Labor Market ML** — a logic + machine-learning approach for standardizing messy, employer-entered job titles into **U.S. Department of Labor SOC codes** to support labor market statistics workflows.

It is intended as a single place to understand the **why**, **what**, and **how** of the project: goals and success criteria, data preparation and annotation approach, architecture and operating model, release-by-release progress, and transition/handoff context (including known risks and next steps).

---

## What this repo covers

### Problem & objective
- Standardize free-text job titles into consistent **SOC code** outputs
- Improve downstream labor market reporting and operational efficiency
- Define success metrics and practical constraints for real-world use

### Solution approach
- Combined **rule/logic-based normalization** and **ML-based classification**
- Iterative experimentation, evaluation, and quality tracking
- Clear documentation of assumptions, limitations, and expected failure modes

### Data & workflow
- Data cleaning/sanitization strategy (messy titles, abbreviations, noise)
- Annotation/labeling approach and guidance used during development
- End-to-end workflow from intake → normalization → coding → output

### Architecture & operations
- High-level system architecture for ingestion, inference, and delivery
- Operating model (how the system is run, monitored, and handed off)
- Deployment context, dependencies, and practical operational considerations

### Releases & project progression
- Release-by-release notes capturing:
  - scope changes
  - progress updates
  - key decisions
  - risks/issues discovered
  - rollout and transition milestones

### Security, privacy, and risk notes
- Security posture considerations (e.g., HTTPS/SSL, permissions/access)
- Sensitive data handling and operational guardrails
- Known risks, mitigations, and recommended follow-ups

---

## How to use this repository

If you are new to the project:
1. Start with the **project overview** materials to understand the business need and goals.
2. Review the **architecture + workflow** to see how the process works end-to-end.
3. Read the **release materials** in order to understand how and why decisions evolved.
4. Use the **handoff / walkthrough** docs for operational context, ownership, and next steps.

If you are taking ownership:
- Focus on the **handoff notes**, **known issues**, and **risk/mitigation** items first.
- Then review the **latest release** artifacts to understand current scope and expectations.

---
