# Application Security

Application Security provides an end-to-end view of software and delivery risk across source code, open-source dependencies, exposed secrets, CI/CD pipelines, infrastructure-as-code, container images, runtime APIs, and remediation governance. Open **Domains → Application Security** from the main menu to investigate findings scoped to your organization.

## Redacted evidence by design

Findings retain their source identifiers, normalized severity, lifecycle status, CWE or CVE mappings, timestamps, and repository or service lineage. Sensitive values — including secret literals, tokens, authorization headers, cookies, full source snippets, and exploit payloads — are redacted before storage and never displayed in tables or detail views.

Empty widgets or unavailable fields indicate missing scanner coverage rather than a clean security gate.

## Application Security categories

Use the submenu and header switcher to move across Executive Overview and the ten specialized categories:

| Category | Key views and operational focus |
|---|---|
| **SAST** | Executive Summary, Open Findings, Scan & Repository Trends, Rules & CWE Analysis, and Developer Worklist & Remediation Aging. |
| **Secrets Detection** | Secrets Exposure Overview, Open Secrets by Repository & Branch, Secret Type & Recurrence, Exposure Age & Rotation Status, and Triage Queue. |
| **IaC Cloud** | Cloud Configuration Risk Overview, Findings by Provider Account & Environment, Policy Coverage, Internet-Facing Resource Risk, and Remediation Backlog. |
| **SBOM & Supply Chain** | Inventory Coverage Overview, Components by Application & Environment, Provenance & Supplier Risk, CVE Blast Radius, and License & End-of-Life Exposure. |
| **DevSecOps Quality Gate** | Release Readiness Overview, Pipeline Gate Outcomes, Blocked Releases & Failed Controls, Exceptions by Team & Age, and Control Effectiveness Trend. |
| **SCA** | Dependency Risk Overview, Vulnerable Packages, Direct vs. Transitive Dependencies, License & Policy Compliance, and Upgrade Backlog & SLA. |
| **DAST & API Security** | Runtime Risk Overview, Application & Endpoint Findings, OWASP API Risk, Scan Coverage, and Verification & Retest queues. |
| **Container Image Security** | Image Risk Overview, Image Vulnerabilities, Base Image Exposure, Secrets & Misconfiguration, and Promotion Gate Readiness. |
| **Vulnerability Remediation** | Remediation Portfolio Risk Overview, Owner & SLA Backlog, Aging & Burn-down, Exceptions & Accepted Risk, and Ticket Sync Health. |
| **Governance, Risk & Compliance** | Risk Posture Overview, Policy Compliance, Evidence & Control Coverage, Exceptions & Risk Acceptances, and Audit Trend & Export. |

## Triage and cross-domain correlation

1. Start in **Executive Overview** to identify applications or repositories with concentrated critical findings or blocked release gates.
2. Open the relevant category worklist (for example **SAST**, **SCA**, or **Secrets Detection**) and select a finding row to inspect redacted source-instance evidence, rotation or retest state, and owner SLA aging.
3. Correlate application findings with runtime exposure in **Vulnerability Management**, [Cloud Security Posture](15-CSPM.md), **Network Security**, and [Endpoint Security](14-Endpoint%20Security.md). Each domain remains authoritative for its own telemetry; a code or image finding linked to a deployed workload highlights risk priority rather than proving active exploitation.

## Related guides

- [Integrations](08-Cloud%20Accounts.md) for AppSec scanner onboarding and field mappings
- [Home](02-Home%20Page.md) for the application risk queue across pillars
- [Alerts](06-Alerts.md) to promote recurring pipeline or runtime findings into Cases
