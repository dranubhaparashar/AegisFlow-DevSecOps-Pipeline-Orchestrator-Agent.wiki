# ✅ Acceptance Criteria Mapping

This page maps user-story acceptance criteria to AegisFlow validation outputs.

## 1. Purpose

Acceptance Criteria Mapping helps reviewers see which requirements are completed, which are partially complete, and which require manual/cloud validation.

## 2. Acceptance Criteria Table

| Acceptance Criteria | AegisFlow Validation | Expected Evidence |
|---|---|---|
| Delete unwanted files | Repo inventory + changed files | removed files list / clean repo structure |
| Restructure `src/`, `tests/`, `src/conf/` | Folder inspection | source/test/config tree |
| Update import paths | Compile + tests | compile result, Pytest result |
| Check `parameters.yaml` | Config inspection | validation result / missing warning |
| Split production/dev requirements | Dependency file check | `requirements.txt`, `requirements-dev.txt` |
| Update `.gitignore` | file check | required ignore patterns |
| Add pipeline config | file check | `azure-pipelines.yml` |
| Add Azure Function config | file check | `azure-function.config.yml` |
| Add Sonar config | file check | `sonar-project.properties` |
| Run Ruff format check | Ruff | pass/fail log |
| Run Ruff lint check | Ruff | pass/fail log |
| Run secret scan | detect-secrets / lightweight scan | scan summary |
| Run Bandit | Bandit | security report |
| Run Pytest | Pytest | `test-results.xml` |
| Generate coverage | coverage.py | `coverage.xml`, coverage card |
| Run Sonar | SonarScanner | quality gate or skipped reason |
| Publish evidence | Evidence pack builder | ZIP report |
| Validate Azure deployment | Cloud/manual check | manual or cloud result |
| Validate rollback | Cloud/manual check | manual or roadmap status |

## 3. Status Rules

| Status | Rule |
|---|---|
| Pass | Evidence exists and validation succeeded. |
| Fail | Validation ran and failed. |
| Partial | Some evidence exists, but requirement is incomplete. |
| Skipped | Tool or credential unavailable. |
| Manual | Requires Azure/Sonar/admin/human verification. |
| Blocked | Critical failure prevents readiness. |

## 4. Example Mapping Output

```text
Acceptance Criteria: Run Pytest coverage
Status: Pass
Evidence: coverage.xml generated, test-results.xml generated
Owner: Developer / QA
Notes: Coverage visible in dashboard and evidence pack
```

## 5. Cloud-Only Criteria

Some items cannot be honestly marked as passed by a local tool unless cloud access is configured:

- Azure branch policies
- Azure Function deployment
- production health endpoint
- rollback strategy
- Azure DevOps protected variables
- Sonar server-side quality gate enforcement

AegisFlow marks these as manual/cloud-only when credentials are unavailable.

## 6. Reviewer Summary

The Acceptance Criteria page helps teams close user stories with confidence because each checkbox is linked to actual evidence rather than verbal confirmation.
