# 📦 Evidence Pack and Reporting

AegisFlow creates an evidence pack so developers, reviewers, DevOps teams, and auditors can review the validation result after each run.

## 1. Evidence Pack Purpose

The evidence pack answers:

- What checks were run?
- Which checks passed?
- Which checks failed?
- Which checks were skipped?
- Why did failures happen?
- What files prove the validation result?
- Is the repository ready, conditionally ready, or blocked?

## 2. Evidence Folder Structure

```text
orchestrator_reports/
  devsecops_orchestration_report_<timestamp>.md
  devsecops_orchestration_report_<timestamp>.json
  aegisflow_evidence_pack_<timestamp>.zip
  coverage.xml
  test-results.xml
  sonar-scanner-output.txt
```

## 3. Markdown Report

The Markdown report is human-readable and includes:

- repository details
- branch and remote
- validation summary
- acceptance criteria table
- test results
- coverage results
- security scan results
- Sonar status
- failure explanations
- AI fix plan summary
- governance decision

## 4. JSON Report

The JSON report is machine-readable and can be used for:

- dashboard reload
- integration with other tools
- audit traceability
- future automation
- PR bot integration

## 5. XML Artifacts

| Artifact | Purpose |
|---|---|
| `coverage.xml` | Code coverage reporting and Sonar import. |
| `test-results.xml` | JUnit-style test result publishing. |

## 6. Sonar Output

When Sonar is configured, AegisFlow saves scanner output in:

```text
sonar-scanner-output.txt
```

If Sonar is not configured, the report records the skipped reason instead of pretending the check passed.

## 7. Evidence ZIP

The ZIP file bundles all validation outputs into one downloadable artifact.

Typical contents:

- Markdown report
- JSON report
- coverage XML
- test XML
- security logs
- Sonar logs
- validation logs
- PR comment summary

## 8. PR Comment Summary

AegisFlow generates a copyable PR comment with:

- validation status
- pass/fail checklist
- coverage summary
- security summary
- Sonar summary
- manual/cloud-only items
- final governance recommendation

## 9. Governance Reporting

| Governance Result | Meaning |
|---|---|
| Ready | Local checks passed and no known blocker exists. |
| Conditional Review | Local checks passed or partially passed, but manual/cloud checks remain. |
| Blocked | Critical quality, test, security, or configuration failure exists. |

## 10. Reporting Summary

AegisFlow evidence reporting makes DevSecOps validation reusable, shareable, and audit-ready. It gives reviewers proof instead of screenshots or informal status messages.
