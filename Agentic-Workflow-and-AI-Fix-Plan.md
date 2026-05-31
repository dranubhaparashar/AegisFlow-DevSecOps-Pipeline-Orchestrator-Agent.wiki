# 🤖 Agentic Workflow and AI Fix Plan

AegisFlow uses an agentic workflow, but it remains human-controlled. The agent can inspect, explain, recommend, and prepare fixes, but risky changes require explicit approval.

## 1. Agentic Workflow

```mermaid
flowchart TD
    A[User Starts Run] --> B[Inspect Repository]
    B --> C[Run Validation Gates]
    C --> D[Normalize Results]
    D --> E{Any Failures?}
    E -- No --> F[Generate Evidence Pack]
    E -- Yes --> G[AI Error Intelligence]
    G --> H[Classify Severity]
    H --> I[Identify Probable Owner]
    I --> J[Generate Fix Plan]
    J --> K{Safe Fix?}
    K -- Yes --> L[Show Exact Diff]
    K -- No --> M[Manual Review Required]
    L --> N{User Approves?}
    N -- Yes --> O[Apply Patch]
    N -- No --> P[Keep Review Only]
    O --> Q[Rerun Affected Checks]
    Q --> F
    M --> F
    P --> F
```

## 2. AI Error Intelligence

For each failure, AegisFlow explains:

| Field | Meaning |
|---|---|
| Failure summary | Simple explanation of what failed. |
| Raw evidence | Logs or tool output that caused the failure. |
| Severity | low / medium / high / critical. |
| Probable owner | Developer, DevOps, Security, QA, Cloud Admin. |
| Root cause | Likely reason behind the failure. |
| Suggested fix | Recommended next step. |
| Automation safety | Whether AegisFlow can safely patch it. |

## 3. Fix Safety Levels

| Safety Level | Examples | Behavior |
|---|---|---|
| Safe | formatting, generated config, missing ignore pattern | Can propose exact patch and apply after approval. |
| Medium Risk | dependency version change, test config change | Requires careful review before approval. |
| High Risk | business logic change, auth/security behavior | Review-only by default. |
| Forbidden | secrets, credentials, production keys | Never generated or committed. |

## 4. Approved Fix Plan Rules

AegisFlow must follow these rules:

1. Always show the exact file diff before modifying files.
2. Never silently change business logic.
3. Never create or expose secrets.
4. Never mark skipped cloud checks as passed.
5. Rerun affected validations after applying approved changes.
6. Keep the final decision transparent: ready, conditional review, or blocked.

## 5. Example AI Fix Plan

```text
Failure: Ruff lint check failed
Severity: Medium
Owner: Developer
Root Cause: Import order and unused variable detected
Safe to automate: Yes
Proposed Fix:
  - remove unused variable
  - reorder imports
  - rerun Ruff lint check
Requires approval: Yes
```

## 6. Human-in-the-Loop Design

AegisFlow uses AI as an assistant, not an autonomous production actor.

| AI Can Do | AI Cannot Do Without Approval |
|---|---|
| Explain logs | Modify business logic |
| Classify severity | Commit code automatically |
| Suggest fix plan | Push to remote without confirmation |
| Prepare diff | Approve deployment |
| Generate evidence | Override security failures |

## 7. Aegis Chat

Aegis Chat lets users ask contextual questions such as:

- Why did the pipeline fail?
- Is this PR ready?
- What is blocking deployment?
- Why was Sonar skipped?
- Which file should be fixed first?
- What should I tell my teammate or reviewer?

## 8. Summary

The AegisFlow agentic workflow combines automation with governance. It accelerates DevSecOps validation while preserving human accountability for security, business logic, cloud deployment, and release decisions.
