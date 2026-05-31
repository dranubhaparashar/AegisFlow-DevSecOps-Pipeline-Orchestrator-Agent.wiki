# 📘 Complete Technical Specification — AegisFlow

## 1. Product Name

**AegisFlow: DevSecOps Pipeline Orchestrator Agent**

## 2. Product Definition

AegisFlow is an AI-assisted DevSecOps orchestration platform for validating software repositories before CI/CD execution, pull request review, and deployment governance. It automates repository preflight checks, code quality gates, security scans, test execution, coverage reporting, SonarQube integration, AI failure explanation, approved fix planning, and evidence generation.

## 3. Target Users

| User | Need |
|---|---|
| Developer | Validate repository readiness before PR. |
| DevOps Engineer | Confirm pipeline files, dependencies, and validation gates. |
| Security Engineer | Review secrets, static analysis, and security evidence. |
| QA Engineer | Review test results and coverage output. |
| Engineering Lead | Understand release readiness and blockers. |
| Auditor / Compliance Reviewer | Review evidence pack and traceable reports. |

## 4. Functional Scope

### 4.1 Repository Preflight

AegisFlow inspects:

- Git root
- current branch
- remote origin
- provider type
- changed files
- source folder structure
- test folder structure
- config files
- pipeline files
- Sonar config
- Python dependency files
- coverage/test configuration

### 4.2 DevSecOps File Validation

AegisFlow validates or generates expected files:

- `azure-pipelines.yml`
- `azure-function.config.yml`
- `sonar-project.properties`
- `pytest.ini`
- `.coveragerc`
- `.gitignore`
- `requirements.txt`
- `requirements-dev.txt`

### 4.3 Validation Gates

| Gate | Tool / Method |
|---|---|
| Python compile check | `python -m compileall` |
| Formatting | Ruff format check |
| Linting | Ruff lint check |
| Dockerfile linting | Hadolint where Dockerfile exists |
| Unit testing | Pytest |
| Coverage | Coverage XML + summary |
| Test result artifact | JUnit XML |

### 4.4 Security Gates

| Gate | Purpose |
|---|---|
| Lightweight secret scan | Detect accidental secrets in files. |
| detect-secrets | Baseline-style secret detection. |
| Bandit | Python static security analysis. |
| Governance warnings | Explain manual/cloud-only security items. |

### 4.5 SonarQube / SonarCloud Integration

AegisFlow supports Sonar execution when these values are available:

```bash
SONAR_HOST_URL
SONAR_TOKEN
SONAR_PROJECT_KEY
```

When credentials are missing, Sonar execution is marked as skipped, not passed.

### 4.6 Evidence Pack

Each run can generate:

```text
orchestrator_reports/
  devsecops_orchestration_report_<timestamp>.md
  devsecops_orchestration_report_<timestamp>.json
  aegisflow_evidence_pack_<timestamp>.zip
  coverage.xml
  test-results.xml
  sonar-scanner-output.txt
```

### 4.7 AI Error Intelligence

For each failed gate, AegisFlow provides:

- failure summary
- likely root cause
- severity
- probable owner
- suggested fix
- whether fix is safe to automate
- whether manual/cloud review is required

### 4.8 AI Fix Plan

The AI fix plan must:

- show exact proposed file changes
- separate safe fixes from risky fixes
- wait for user approval
- apply only approved changes
- rerun affected checks
- never generate or commit secrets

## 5. Non-Functional Requirements

| Area | Requirement |
|---|---|
| Security | Never expose or create secrets. |
| Safety | Risky code changes require explicit approval. |
| Auditability | Reports must be saved as Markdown/JSON/XML/log artifacts. |
| Usability | Dashboard must show pass/fail/blocked status clearly. |
| Extensibility | Tool adapters should be modular. |
| Reliability | Failed tools should not crash the full orchestration. |
| Transparency | Skipped cloud checks must be clearly marked as skipped/manual. |

## 6. Dashboard Modules

1. Repo Preflight
2. Acceptance Criteria
3. Live Progress
4. Report & Downloads
5. AI Error Intelligence
6. AI Fix Plan
7. Aegis Chat
8. SonarQube
9. Governance
10. PR Comment
11. Industry Use Cases

## 7. Status Model

| Status | Meaning |
|---|---|
| `pass` | Check completed successfully. |
| `fail` | Check ran and failed. |
| `partial` | Some requirements completed, some pending. |
| `skipped` | Check could not run due to missing input/tool/credential. |
| `manual` | Human/cloud validation required. |
| `blocked` | Critical failure prevents readiness. |

## 8. Governance Decision Model

| Decision | Meaning |
|---|---|
| `ready` | Local validations passed and no known blockers remain. |
| `conditional_review` | Local evidence exists but cloud/manual checks remain. |
| `blocked` | Critical quality/security/test failure exists. |

## 9. External Tooling

AegisFlow integrates with:

- Python
- Streamlit
- Git
- Pytest
- Coverage.py
- Ruff
- Bandit
- detect-secrets
- Hadolint
- SonarQube/SonarCloud
- Azure DevOps
- Azure Functions
- Ollama / local LLMs where configured

## 10. Technical Summary

AegisFlow turns DevSecOps validation from a scattered manual process into a structured, explainable, evidence-backed workflow. It is especially useful for teams onboarding repositories to enterprise CI/CD templates, Azure Function deployments, and security-governed PR workflows.
