# CMP Production Readiness and Handover

## Ownership

Compliance operations owns finding triage and closure. SAP Security validates SAP evidence. Data Engineering owns ingestion and quality. Compliance Governance owns thresholds, risk scoring and control mappings. Internal Audit provides independent assurance. The DPO owns privacy findings, Finance owns financial-control findings, BCM owns recovery findings, and the SAP licence manager owns licensing findings.

## Response targets

| Severity | Acknowledge | Investigation start | Remediation plan |
| --- | --- | --- | --- |
| Critical | 30 minutes | 2 hours | Same business day |
| High | 4 hours | 1 business day | 3 business days |
| Medium | 1 business day | 3 business days | 10 business days |
| Low | 3 business days | Scheduled review | According to policy |

Regulatory, financial and privacy deadlines take precedence over these defaults.

## Finding runbook

1. Acknowledge the finding and assign a finding owner and control owner.
2. Confirm framework, control, system, entity and regulatory deadline.
3. Validate evidence readiness; High and Critical findings require traceable source, baseline and calculation evidence.
4. Confirm the finding with the technical and control owners.
5. Record root cause, corrective action, remediation deadline and any approved exception.
6. Escalate Critical financial, privacy, legal-deadline and resilience findings immediately.
7. Perform the remediation and attach completion evidence.
8. Execute the retest and record the result.
9. Obtain compliance approval, disposition and closure approval before closing.

Use controlled dispositions: Confirmed Control Failure, Confirmed Policy Violation, Regulatory Exposure, Remediated, Approved Exception, Risk Accepted, Technical False Positive, Data Quality Issue, Duplicate, Test Activity and Insufficient Evidence.

## Deployment stages

1. Silent monitoring for one to two weeks.
2. Analyst pilot for two weeks on selected systems.
3. Controlled production for two to four weeks, with High and Critical notifications enabled first.
4. Full operation after dashboard reconciliation, evidence validation, access review and owner approval.

Automatic access revocation, payment blocking and financial-document reversal require separate approval.

## Release and rollback

Record the release ID, rule, score, control and framework versions, changed use cases, test evidence, approver, deployment time, rollback version and post-deployment validation. Roll back when critical false positives, deadline errors, currency errors, lost evidence links, unauthorized data exposure, correlation failures or unreconciled dashboard totals occur. Preserve existing findings, evidence, cases and audit history during rollback.

## Exception governance

Every exception requires an ID, use case, control, entity, system, framework, justification, risk assessment, compensating controls, approver, validity dates, review frequency and renewal or closure decision. Notify owners 30, 14 and 7 days before expiry. Exceptions never renew automatically.

## Handover checklist

- All ten CMP use cases and test results are available.
- Source mappings, refresh monitoring and data-quality checks are approved.
- Evidence, deduplication, correlation, risk scoring and deadlines are validated.
- Dashboard figures reconcile with backend records.
- Privacy, financial and HR data protections are tested.
- Runbooks, RACI, SLAs, contacts and rollback procedures are approved.
- Compliance, SAP Security, Data Platform, Internal Audit, DPO, Finance, BCM and control owners sign off.

The operational dashboard is **CMP Production Readiness and Handover**. It shows source health, Critical findings, overdue findings, missing evidence, test coverage, ownership, go-live readiness and release controls.

## Related guides

- [SAP Security](20-SAP%20Security.md) for cross-module SAP compliance, reports, and module navigation
- [Governance and Compliance](21-Governance%20and%20Compliance.md) for the Compliance Binder and Executive Reports
- [Alerts](06-Alerts.md) for case ownership and SLA tracking
