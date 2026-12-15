# Cloud Security Posture

Cloud Security Posture (CSPM) gives security teams one unified view of cloud configuration risk, exposure, compliance, attack paths, and remediation across AWS accounts, Azure subscriptions, and GCP projects. Open **Domains → Cloud Security Posture** from the main menu and use the provider switcher to move between **Global**, **AWS**, **Azure**, and **GCP**.

## Global cross-cloud views

Start in the **Global** provider scope for cross-hyperscaler leadership and audit reviews:

- **CSPM Enterprise Executive Overview** combines multi-cloud scope and resource inventory, deduplicated security findings, risk snapshots, internet exposure, validated attack paths, and remediation progress. Shared filters for cloud provider, account, subscription or project, region, environment, severity, vendor, and time window stay attached as you drill down.
- **CSPM Compliance Framework Overview** tracks technical control evaluations across CIS, NIST, ISO 27001, PCI DSS, and SOC 2. Framework versions remain explicit, pass rates are separated from assessment coverage, and approved exceptions appear in a dedicated accepted-risk view. Controls with `UNKNOWN`, `NOT_APPLICABLE`, or manual-evidence status remain visible as coverage gaps and never inflate pass percentages.

## AWS posture suite

Switch to **AWS** to access fifteen specialized dashboards organized around AWS organizations, Organizational Units (OUs), and accounts:

| Area | Dashboards and focus |
|---|---|
| **Inventory & Misconfigurations** | **Cloud Account & Resource Inventory** separates account onboarding from CSPM scan coverage; **Security Misconfiguration Analysis** isolates configuration drift from CVE or runtime threat findings. |
| **Identity, Network & Compute** | **IAM Security Posture** correlates principals, trust policies, and effective access; **Network Exposure Analysis** requires an observed exposure record before marking a resource internet-reachable; **EC2 & Compute Security** reviews IMDS hardening, storage protection, and compute risk. |
| **Data, Databases & Encryption** | **S3 & Data Security Posture** separates public-access flags from sensitive-data classification; **Database Security Posture** assesses RDS, Aurora, DynamoDB, and Redshift backup and encryption controls; **Encryption & Key Management** evaluates customer-managed, AWS-managed, and AWS-owned KMS keys separately. |
| **Logging & Compliance** | **Logging & Monitoring Posture** checks CloudTrail, Config, CloudWatch, VPC Flow Logs, GuardDuty, and Security Hub delivery; **Compliance & Benchmark Analysis** provides AWS framework scorecards and OU rollups. |
| **Attack Paths, Risk & Operations** | **Attack Path Analysis**, **Risk Prioritization**, **Remediation & SLA Management**, **Multi-Customer Security Posture**, and **Investigation & Findings Explorer** connect internet entry points to crown-jewel assets, rank remediation value, and trace vendor observations back to canonical findings. |

## Azure posture suite

Switch to **Azure** to access fifteen dashboards structured around Azure management groups, subscriptions, and resource groups:

- **Hierarchy and configuration** — executive posture, management-group and subscription rollups, and Azure resource configuration drift.
- **Identity and policy** — Microsoft Entra ID and Azure RBAC privilege analysis alongside Azure Policy assignment and compliance posture.
- **Exposure, data, and attack paths** — Defender for Cloud findings, network and vulnerability exposure, Storage and Key Vault secret protection, multi-hop attack paths, SLA remediation queues, source health, and evidence investigation.

## GCP posture suite

Switch to **GCP** to access fifteen dashboards where GCP projects serve as the account grain with organization and folder lineage preserved in every drilldown:

- **Hierarchy and assets** — executive posture, organization and folder posture, project comparisons, and Cloud Asset Inventory coverage.
- **IAM, policy, and SCC** — service-account key and IAM binding risk, Organization Policy drift, and Security Command Center findings.
- **Exposure, secrets, and remediation** — network and workload exposure, Cloud KMS and Secret Manager posture, validated attack paths, SLA tracking, source health, and evidence explorers.

## How to interpret posture and coverage

- **Canonical findings vs. source observations.** Multiple scanners reporting the same misconfiguration reconcile into one canonical finding while preserving each vendor's observation and freshness timestamp.
- **Unknown is never treated as compliant.** Unmonitored accounts, missing backup or logging evidence, and unscanned storage buckets remain visibly `UNKNOWN` rather than counting toward healthy posture.
- **Configuration vs. active compromise.** A permissive IAM binding, security group rule, or federation trust highlights exposure risk; WarSOC requires supporting runtime or flow evidence before treating a path as traversed.

## Related guides

- [Integrations](08-Cloud%20Accounts.md) to onboard AWS accounts, Azure subscriptions, and GCP projects
- [Attack Simulation and Query Composer](19-Attack%20Simulation%20and%20Query%20Composer.md) to model blast radius from exposed cloud assets
- [Governance and Compliance](21-Governance%20and%20Compliance.md) to seal CSPM control evidence into a Compliance Binder
