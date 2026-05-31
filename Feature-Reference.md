# 🧭 Feature Reference

This page lists the major features of AegisFlow and what each feature does.

## 1. Repo Preflight

Checks whether the selected folder is a valid repository and extracts key metadata.

**Outputs:**

- Git root
- branch name
- remote origin
- provider type
- changed files
- source/test/config inventory
- missing expected files

## 2. Acceptance Criteria Cockpit

Maps user-story requirements to implementation evidence.

**Statuses:**

- pass
- fail
- partial
- skipped
- manual
- blocked

## 3. DevSecOps File Generation

Validates or generates common DevSecOps files:

- `azure-pipelines.yml`
- `azure-function.config.yml`
- `sonar-project.properties`
- `pytest.ini`
- `.coveragerc`
- `.gitignore`
- `requirements-dev.txt`

## 4. Quality Gates

Runs code-quality checks:

- Python compile validation
- Ruff format check
- Ruff lint check
- Hadolint Dockerfile check when applicable

## 5. Security Gates

Runs security checks:

- lightweight secret scan
- detect-secrets
- Bandit static security scan
- security explanation and owner mapping

## 6. Unit Testing and Coverage

Runs Pytest and coverage reporting.

**Artifacts:**

- `test-results.xml`
- `coverage.xml`
- test summary
- coverage percentage
- failure logs

## 7. SonarQube / SonarCloud

Runs scanner when configured.

**Required environment variables:**

```bash
SONAR_HOST_URL
SONAR_TOKEN
SONAR_PROJECT_KEY
```

If missing, the check is marked as skipped with an explanation.

## 8. Evidence Pack

Creates a downloadable ZIP with:

- Markdown report
- JSON report
- coverage XML
- test XML
- validation logs
- Sonar output
- PR summary

## 9. AI Error Intelligence

Explains failed checks in human-readable form:

- what failed
- why it likely failed
- severity
- probable owner
- suggested fix
- whether safe automation is possible

## 10. AI Fix Plan

Prepares exact diffs and applies only approved fixes.

Safe examples:

- formatting fixes
- import ordering
- generated config updates
- `.gitignore` cleanup
- deterministic test config fixes

Risky examples remain review-only:

- business logic edits
- auth changes
- security policy changes
- deployment changes

## 11. Aegis Chat

Lets users ask questions about:

- pipeline failures
- PR readiness
- Sonar status
- coverage status
- deployment blockers
- fix priority

## 12. Git Automation

Can support:

- branch creation
- branch switching
- commit preparation
- push readiness
- PR summary generation

Git actions require repository confirmation and safety checks.

## 13. Governance Decision Support

Produces one of three decisions:

| Decision | Meaning |
|---|---|
| ready | Local validation evidence is good. |
| conditional_review | Some manual/cloud items remain. |
| blocked | Critical failure exists. |

## 14. Industry Use Cases

AegisFlow is useful for:

- Azure Function onboarding
- DevSecOps PR validation
- MLOps API readiness
- security evidence generation
- quality-gate troubleshooting
- compliance evidence packs
- developer self-service DevOps
