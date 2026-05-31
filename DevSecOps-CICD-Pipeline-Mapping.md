# 🔁 DevSecOps CI/CD Pipeline Mapping

This page maps AegisFlow capabilities to a standard DevSecOps CI/CD pipeline.

## 1. Pipeline Overview

```mermaid
flowchart LR
    A[Developer Commit] --> B[Repo Preflight]
    B --> C[Dependency Install]
    C --> D[Format Check]
    D --> E[Lint Check]
    E --> F[Secret Scan]
    F --> G[Bandit Security Scan]
    G --> H[Unit Tests]
    H --> I[Coverage Report]
    I --> J[Sonar Scan]
    J --> K[Evidence Pack]
    K --> L[PR Comment]
    L --> M[Governance Decision]
    M --> N[Deploy / Manual Approval]
```

## 2. CI/CD Stage Mapping

| CI/CD Stage | AegisFlow Functionality | Output |
|---|---|---|
| Checkout / Repo Context | Repo preflight inspection | Git root, branch, remote, changed files |
| Install Dependencies | Validate `requirements.txt` and `requirements-dev.txt` | dependency readiness |
| Formatting | Ruff format check | pass/fail logs |
| Linting | Ruff lint check | lint errors and fix hints |
| Secret Scanning | lightweight scan + detect-secrets | secret findings / clean result |
| SAST | Bandit | security issues by severity |
| Unit Testing | Pytest | test pass/fail summary |
| Coverage | Coverage XML | coverage percentage and XML artifact |
| Sonar Quality Gate | SonarScanner | quality gate status or skipped reason |
| Evidence Publishing | Evidence Pack Builder | Markdown, JSON, XML, logs, ZIP |
| PR Governance | PR Comment Generator | copyable PR validation summary |
| Deployment Readiness | Governance Engine | ready / conditional_review / blocked |

## 3. Azure DevOps Mapping

| Azure DevOps Area | AegisFlow Support |
|---|---|
| Azure Repos | Git remote and branch inspection. |
| Azure Pipelines | `azure-pipelines.yml` validation/generation support. |
| Pipeline Variables | Sonar and deployment credential checks marked clearly. |
| Test Results | Generates JUnit-style `test-results.xml`. |
| Code Coverage | Generates `coverage.xml`. |
| Artifacts | Produces downloadable evidence ZIP. |
| PR Review | Produces copyable PR summary. |
| Branch Policies | Marked manual/cloud-only unless Azure API integration is configured. |

## 4. Local vs Cloud Validation

| Check | Local AegisFlow | Cloud Pipeline |
|---|---|---|
| Repo structure | ✅ Yes | ✅ Yes |
| Python compile | ✅ Yes | ✅ Yes |
| Ruff | ✅ Yes | ✅ Yes |
| Pytest | ✅ Yes | ✅ Yes |
| Coverage XML | ✅ Yes | ✅ Yes |
| Secret scan | ✅ Yes | ✅ Yes |
| Bandit | ✅ Yes | ✅ Yes |
| Sonar scan | ✅ If credentials exist | ✅ With pipeline secret variables |
| Azure deployment | ⚠️ Manual/cloud-only | ✅ Pipeline stage |
| Rollback validation | ⚠️ Roadmap/manual | ✅ Pipeline strategy |
| Branch policy enforcement | ⚠️ Manual/cloud-only | ✅ Azure DevOps policy |

## 5. Pipeline Evidence Flow

```mermaid
flowchart TD
    A[Tool Execution Logs] --> B[Normalized Results]
    B --> C[Dashboard Summary]
    B --> D[Markdown Report]
    B --> E[JSON Report]
    B --> F[Test XML]
    B --> G[Coverage XML]
    B --> H[Sonar Output]
    C --> I[PR Comment]
    D --> J[Evidence ZIP]
    E --> J
    F --> J
    G --> J
    H --> J
```

## 6. Recommended Pipeline Gates

AegisFlow recommends these minimum PR validation gates:

1. repository structure check
2. dependency installation
3. Ruff format check
4. Ruff lint check
5. secret scan
6. Bandit static security analysis
7. Pytest unit tests
8. coverage threshold check
9. SonarQube quality gate
10. evidence artifact publish
11. manual approval for cloud deployment

## 7. Mapping Summary

AegisFlow acts as a local and review-time mirror of enterprise CI/CD behavior. It helps teams catch pipeline failures earlier, explain them clearly, and produce evidence that can be attached to PRs, user stories, or audit documentation.
