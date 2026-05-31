# 🔐 Security and Governance

AegisFlow is designed for secure, controlled DevSecOps validation. It helps find issues, explain risk, and generate evidence without bypassing human accountability.

## 1. Security Objectives

- detect accidental secrets
- identify insecure Python patterns
- prevent unsafe automated changes
- separate local validation from cloud sign-off
- produce traceable evidence
- avoid false approval of production readiness

## 2. Security Scanning

| Security Check | Purpose |
|---|---|
| Lightweight secret scan | Fast detection of likely leaked tokens or credentials. |
| detect-secrets | Structured secret scanning. |
| Bandit | Python static application security testing. |
| Sonar Security Rules | Additional code-quality/security analysis when configured. |

## 3. Secret Handling Rules

AegisFlow must never:

- generate secrets
- commit secrets
- display hidden secret values
- write tokens into config files
- mark missing secret configuration as passed

Recommended approach:

- use Azure DevOps secret variables
- use Azure Key Vault
- use environment variables
- keep `.env` files ignored
- rotate exposed credentials immediately

## 4. Governance Decision Model

```mermaid
flowchart TD
    A[Validation Results] --> B{Critical Failure?}
    B -- Yes --> C[Blocked]
    B -- No --> D{Cloud/Manual Checks Pending?}
    D -- Yes --> E[Conditional Review]
    D -- No --> F[Ready]
```

## 5. Governance Statuses

| Status | Meaning |
|---|---|
| Ready | Local evidence supports PR readiness. |
| Conditional Review | Some cloud/manual validation still required. |
| Blocked | Merge/deployment should not proceed. |

## 6. Manual / Cloud-Only Items

The following require human or cloud-platform verification unless API integration is configured:

- Azure branch policies
- Azure DevOps pipeline variable security
- production deployment approval
- Azure Function health endpoint after deployment
- rollback validation
- environment approvals
- Sonar server-side quality gate enforcement

## 7. Human-in-the-Loop Controls

AegisFlow keeps engineers in control:

| Action | Control |
|---|---|
| Apply patch | Requires approval. |
| Change business logic | Review-only by default. |
| Commit changes | Requires repo confirmation. |
| Push branch | Requires safety confirmation. |
| Deploy production | Manual/cloud approval required. |
| Override security finding | Human decision required. |

## 8. Risk Classification

| Risk | Example | Recommended Action |
|---|---|---|
| Low | formatting issue | automated fix after approval |
| Medium | dependency or test config issue | review and rerun validation |
| High | auth/security/business logic change | manual review required |
| Critical | secret leak or failing security gate | block until fixed |

## 9. Audit Readiness

The evidence pack supports audit review by storing:

- what was checked
- when it was checked
- which files were produced
- which checks passed/failed/skipped
- why manual review was required
- what governance status was assigned

## 10. Security Summary

AegisFlow improves DevSecOps governance by making security checks visible, explainable, and evidence-backed. It accelerates validation without falsely approving production, security, or compliance decisions.
