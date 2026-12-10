# MRT-AFCS Software Quality Assurance Assignment

This repository contains the supporting materials for the **Dhaka Metro Rail Automated Fare Collection System (MRT-AFCS)** semester assignment for:

- **Course:** Software Quality Assurance and Testing
- **Course Code:** CIS431
- **Institution:** Daffodil International University
- **Department:** Department of Computing and Information System
- **Session:** Fall 2026
- **Total Marks:** 35

The assignment assesses an independent quality assurance engagement for Release 2 of the MRT-AFCS. The repository provides the official assignment brief and a development guide for producing an evidence-based, traceable submission.

## Project Scenario

Dhaka Metro Rail Line-6 uses an automated fare collection system that calculates fares, applies concessions, enforces a daily fare cap, processes exit gates, and communicates with top-up providers and a back-office revenue reconciliation module.

The quality assurance work must address incorrect fares, incorrect gate decisions, lost concession entitlements, unmatched journeys, revenue reconciliation problems, mobile top-up errors, and personal-data risks.

## Repository Contents

| File | Description |
|---|---|
| `assignment.txt` | Official CIS431 assignment brief and complete task specification |
| `development.md` | Development and reporting guidance for completing the assignment |
| `project instruction/assignment v1.html.docx` | Supplementary assignment instruction document |
| `README.md` | Project overview and submission guide |

## Assignment Scope

The submission covers five tasks mapped to course learning outcomes:

1. **Task 1 — Understand:** Error, defect and failure; testing versus debugging; static versus dynamic testing; and general testing principles.
2. **Task 2 — Apply:** Equivalence partitioning, boundary value analysis, and use-case-based testing.
3. **Task 3 — Analyze:** Gate decision tables, smart-card state transitions, cyclomatic complexity, data-flow anomalies, incident analysis, and impact analysis.
4. **Task 4 — Evaluate:** Product-risk assessment, exit-criteria evaluation, release ethics, stakeholder impact, and a viva recommendation.
5. **Task 5 — Create:** An IEEE 829 test plan extract and a test-tool automation proposal.

The assignment is graded out of 35 marks:

| Task | Bloom's Level | Marks |
|---|---|---:|
| Task 1 | Understand (C2) | 5 |
| Task 2 | Apply (C3) | 5 |
| Task 3 | Analyze (C4) | 15 |
| Task 4 | Evaluate (C5) | 5 |
| Task 5 | Create (C6) | 5 |

## Key Test Basis

### Fare Input Rules

- Number of stations, `S`: integer, valid range `1–16`
- Top-up amount, `A`: integer, valid range `100–5000` BDT
- Fare bands:
  - `S = 1–2`: 20 BDT
  - `S = 3–5`: 40 BDT
  - `S = 6–9`: 60 BDT
  - `S = 10–16`: 80 BDT
- Concession: 50% discount for passengers aged at most 25 or at least 60
- Daily fare cap: 200 BDT per card per calendar day

### Gate and Card Rules

- A blocked or expired card must be denied.
- A valid exit with an entry tap and a reached daily cap opens the gate with a 0 BDT deduction.
- Exit with insufficient balance must be denied.
- Exit without an entry tap must be denied, charged the maximum fare plus penalty, and flagged as unmatched.
- Card lifecycle: `New → Active → Blocked → Expired → Closed`

## Required Submission

Submit a **single consolidated PDF** containing:

- Cover page
- Student information
- Annex A — AI Use Disclosure Statement
- Answers for Tasks 1–5
- Test tables, diagrams, traceability, and assumptions
- References
- Viva release recommendation

The final PDF must be named:

```text
StudentID_Section_CIS431_Assignment.pdf
```

Example:

```text
2xx-16-001_19_A_CIS431_Assignment.pdf
```

The assignment is due **17 December 2026**. A 3-minute viva-voce presentation is required in Week 15.

## AI Use and Academic Integrity

The assignment is classified as **AMBER** under the course AI usage policy. AI tools may only be used for previously approved supportive purposes, such as:

- Clarifying terminology
- Summarising background literature or official documentation
- Improving the grammar or clarity of the student's own draft
- Explaining an error in a script or calculation created by the student
- Formatting a diagram specified by the student

AI must not generate assessed equivalence partitions, boundary values, decision tables, state-transition tests, cyclomatic-complexity calculations, anomaly analysis, risk evaluations, release decisions, test plans, or tool proposals.

Annex A must disclose all AI use and must include:

1. Tool name and version
2. Specific task performed with AI
3. Prompts or prompt log
4. Evaluation of the output, including what was kept, changed, verified or rejected
5. Signed ownership confirmation

Annex A is still required when no AI tool is used. Record the statement as: **“No AI tool used.”**

## Before Submission

- Make every answer traceable to the specification.
- Show assumptions and calculations clearly.
- Keep diagrams legible and tables complete.
- Verify that incident severity and priority are distinguished.
- Ensure the release recommendation considers fairness, safety, accessibility, revenue integrity, and privacy.
- Preserve drafts, calculations, prompt logs, and revision history as proof of process.
- Check the final PDF filename and submission channel.