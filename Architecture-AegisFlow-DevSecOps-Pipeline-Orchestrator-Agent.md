# 🏗️ Architecture — AegisFlow DevSecOps Pipeline Orchestrator Agent

AegisFlow is a local-first, human-in-the-loop DevSecOps orchestration agent that validates repository readiness, runs quality/security gates, explains failures, proposes safe fixes, and generates review-ready evidence packs for CI/CD governance.

## 1. Architecture Goal

The platform is designed to answer one practical engineering question:

> Is this repository structurally, technically, and securely ready for CI/CD validation, PR review, and controlled deployment?

AegisFlow does not replace engineers, reviewers, or production approvers. It acts as a DevSecOps cockpit that reduces manual validation effort and makes pipeline readiness transparent.

## 2. High-Level System Architecture

```mermaid
flowchart LR
    U[Developer / Reviewer] --> UI[Streamlit Dashboard]
    UI --> ORCH[AegisFlow Orchestrator Agent]
    ORCH --> PREFLIGHT[Repo Preflight Engine]
    ORCH --> VALIDATE[Validation Engine]
    ORCH --> SECURITY[Security Gate Engine]
    ORCH --> TEST[Test & Coverage Engine]
    ORCH --> SONAR[SonarQube/SonarCloud Adapter]
    ORCH --> AI[AI Error Intelligence]
    ORCH --> FIX[Approved Fix Planner]
    ORCH --> EVIDENCE[Evidence Pack Builder]
    ORCH --> GOV[Governance Decision Engine]

    PREFLIGHT --> REPO[Local Git Repository]
    VALIDATE --> TOOLS[Ruff / Compile / Hadolint]
    SECURITY --> SECTOOLS[detect-secrets / Bandit]
    TEST --> PYTEST[Pytest / Coverage XML / JUnit XML]
    SONAR --> SQ[Sonar Quality Gate]
    AI --> CHAT[Aegis Chat]
    FIX --> HUMAN[Human Approval]
    HUMAN --> PATCH[Safe Patch Apply]
    EVIDENCE --> ZIP[Downloadable Evidence ZIP]
    GOV --> PR[PR Comment / Release Decision]
```

## 3. Core Components

| Component | Responsibility |
|---|---|
| Streamlit Dashboard | Provides the user interface, tabs, progress view, reports, downloads, and AI explanations. |
| Orchestrator Agent | Coordinates repo inspection, validation execution, error explanation, fix planning, reporting, and governance. |
| Repo Preflight Engine | Detects Git root, branch, remote origin, provider, changed files, repo structure, and required files. |
| Validation Engine | Runs compile checks, formatting checks, linting, pipeline file checks, and Dockerfile linting where applicable. |
| Security Gate Engine | Runs secret scanning and static security analysis using lightweight and standard tools. |
| Test & Coverage Engine | Executes Pytest, generates `coverage.xml`, `test-results.xml`, and coverage summaries. |
| Sonar Adapter | Runs SonarQube/SonarCloud scan when credentials and project configuration are available. |
| AI Error Intelligence | Converts raw tool failures into severity, probable owner, root cause, and actionable next steps. |
| AI Fix Planner | Generates safe fix plans and exact diffs, but applies patches only after user approval. |
| Evidence Pack Builder | Produces audit-ready Markdown, JSON, XML, logs, and ZIP evidence. |
| Governance Engine | Produces `ready`, `conditional_review`, or `blocked` decisions without overclaiming cloud/production sign-off. |

## 4. Runtime Flow

```mermaid
sequenceDiagram
    actor User
    participant UI as AegisFlow UI
    participant Agent as Orchestrator Agent
    participant Repo as Local Repo
    participant Tools as Validation/Security Tools
    participant AI as AI Intelligence
    participant Evidence as Evidence Pack

    User->>UI: Paste local repository path
    UI->>Agent: Start repo preflight
    Agent->>Repo: Inspect Git status, files, branch, remote
    Agent->>Tools: Run validations and security checks
    Tools-->>Agent: Return logs, pass/fail, metrics
    Agent->>AI: Explain failures and propose fix plan
    AI-->>UI: Severity, root cause, owner, suggested fixes
    User->>UI: Approve safe fix plan if desired
    UI->>Agent: Apply approved patch and rerun affected checks
    Agent->>Evidence: Build report and downloadable ZIP
    Evidence-->>UI: Markdown, JSON, XML, logs, ZIP
    Agent-->>UI: Governance status and PR summary
```

## 5. Data Flow

```mermaid
flowchart TD
    A[Repository Path] --> B[Repo Metadata]
    A --> C[File Inventory]
    C --> D[Validation Inputs]
    D --> E[Tool Outputs]
    E --> F[Normalized Result Model]
    F --> G[Dashboard Cards]
    F --> H[AI Explanation]
    F --> I[Evidence Report]
    H --> J[Fix Plan]
    J --> K[Human Approval]
    K --> L[Patch + Rerun]
    I --> M[Evidence ZIP]
    F --> N[Governance Decision]
```

## 6. Deployment Positioning

AegisFlow can be used in three modes:

| Mode | Description |
|---|---|
| Local Developer Mode | Developer runs AegisFlow before raising a PR. |
| PR Readiness Mode | Reviewer uses generated report and PR comment to validate merge readiness. |
| Enterprise Governance Mode | Teams use evidence ZIP and quality gate output as audit-supporting artifacts. |

## 7. Key Architectural Principles

- **Local-first validation:** validates repositories without requiring immediate cloud access.
- **Human-in-the-loop fixes:** no risky change is silently applied.
- **Evidence-first design:** every run produces traceable outputs.
- **Cloud-aware honesty:** Azure, Sonar, deployment, and rollback items are marked manual/cloud-only when credentials are unavailable.
- **Agentic but controlled:** AI explains and proposes; engineers approve and own final decisions.

## 8. Architecture Summary

AegisFlow is best described as a DevSecOps control plane for pipeline readiness. It combines repository inspection, CI/CD validation, security scanning, testing, coverage, AI failure explanation, safe fix planning, and governance reporting into one orchestrated workflow.
