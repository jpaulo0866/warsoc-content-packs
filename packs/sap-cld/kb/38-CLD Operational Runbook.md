# CLD SAP Cloud Posture Operational Runbook

Use this runbook for CLD-001 through CLD-010 detections. The CLD module (SAP Cloud Security) watches the cloud infrastructure your SAP landscape runs on and the data platforms that receive SAP data: storage buckets and backups, network exposure of SAP workloads, IAM roles, deployment regions, infrastructure-as-code drift, cloud identity sign-ins, and Databricks workspaces, clusters and notebooks. Most CLD detections are misconfigurations to fix; CLD-004, CLD-009 and CLD-010 are activity that may be an attack.

## Where to work

Open **SAP → CLD - Cloud Posture** in the main menu's **Modules** column; it lands on **CLD Cloud Posture & Exposure Overview** (findings by severity, cloud provider and use case, the **Cloud Account Risk Matrix**, exposure categories, **Evidence-Source Coverage** and the **Priority Investigation Queue**). The header switcher lists one dashboard per use case, CLD-001 to CLD-010, each ending in a remediation or investigation queue.

Every CLD detection also appears in the cross-module SAP views. In **SAP → Overview & SOC**, select a detection to open its page with its evidence and correlations, then open **Connections**, **Open a case**, or start a recommended Marschall Action as a dry run. For the wider cloud posture of the same accounts, see [Cloud Security Posture](15-CSPM.md).

## Ownership and escalation

| Role | Responsibility |
|---|---|
| SOC L1 | Validate the finding, the resource, account, environment and data classification |
| SOC L2 | Investigate activity findings (CLD-004, CLD-009, CLD-010) and coordinate containment |
| Cloud Platform team | Fix storage, network, IAM, encryption and region settings |
| SAP Basis / SAP on Cloud team | Confirm what the resource is for and plan changes to SAP workloads |
| Data Platform (Databricks) owners | Remove unauthorized administrators, restrict clusters, stop notebooks |
| Infrastructure-as-Code owners | Reconcile Terraform state with the cloud (CLD-008) |
| Identity team | Reset credentials and review cloud sign-ins (CLD-009) |
| Data Privacy / Legal | Assess restricted-data exposure, residency violations and exfiltration |

## Priority and SLA

Suggested defaults; adapt them to your organization's incident policy.

| Priority | Examples | Acknowledge | Contain | Update |
|---|---|---:|---:|---|
| P1 Critical | Public-write or restricted-data SAP storage; notebook sending SAP data outside; unauthorized Databricks admin who accessed SAP data | 15 min | 1 hour | 30 min |
| P2 High | SSH/RDP open to the internet on a production SAP workload; public Databricks cluster in production; admin sign-in from an unusual country | 30 min | 4 hours | 2 hours |
| P3 Medium | Root or administrator role on an SAP workload; unencrypted backup without public access; deployment outside approved regions | 4 hours | 1 week | Weekly |
| P4 Low | Non-production drift without security impact | Next sprint | As agreed | As required |

Escalate at once when restricted data, production, public write access or an external destination is involved.

## Common triage

1. Confirm the resource, cloud provider, account, region and environment (production or not).
2. Check the data classification and whether SAP HANA or backup data is involved.
3. For a misconfiguration: is it exposed now, and since when? Look for activity that used the exposure (for example **Matching Inbound Connection Attempts** on CLD-002).
4. For activity: who did it, from where, and what happened afterwards.
5. Identify the owner and whether a change ticket or exception covers it.
6. Contain or fix, verify the next evaluation no longer reports it, and record the evidence.

## Use-case procedures

### CLD-001 — Publicly accessible SAP HANA storage bucket

Check whether access is public read or public write, the data classification and encryption. Remove public access at once for restricted data or public write, then review access logs for downloads during the exposure.

### CLD-002 — SAP workload exposes SSH or RDP to the internet

Confirm the public address and the open port, then look at **Matching Inbound Connection Attempts**. Restrict the rule to a bastion or VPN range. Successful connections from unknown sources turn this into an investigation of the host.

### CLD-003 — SAP workload using a root or administrator IAM role

Review the role, its attached policies (wildcards) and **Recent Risky-Role Activity**. Replace it with a least-privilege role; recent use of administrator permissions should be reviewed with the workload owner.

### CLD-004 — Unauthorized user added to the Databricks admin group

Check who added the administrator, whether an approval ticket exists, and what the new administrator did (**Post-Addition Actions**, **Admin Activity Timeline**), especially access to SAP data. Remove unapproved administrators and review every action they took.

### CLD-005 — Databricks cluster with a public IP and an exposed port

Check the cluster's IP access list, cluster policy, exposed ports and observed internet connections. Restrict or terminate the cluster and apply a cluster policy so new clusters can't be public.

### CLD-006 — SAP cloud backup storage is not encrypted

Check the storage type, data classification, whether a KMS key is missing and whether the storage is also public (**Public and Unencrypted Resources**). Enable encryption with a managed key; fix public-and-unencrypted resources first. **Encryption-Change Investigation** shows who turned encryption off.

### CLD-007 — SAP deployment outside approved cloud regions

Confirm the region, the data classification and whether HANA data is stored there. Residency violations with restricted data go to Data Privacy. Plan the migration with the workload owner (**CLD-007 Migration Queue**) and find out how the workload was created outside policy.

### CLD-008 — Terraform/IaC drift on SAP infrastructure

Compare the drift type (cloud-only, Terraform-only or changed) and whether it touches security settings or network exposure (**Related Network Exposure**). Find the manual change, then either bring it into code or revert it.

### CLD-009 — SAP cloud identity login from an unusual country

Check the identity's home country, the source country, VPN or Tor use and what the session did afterwards. Contact the user through a known channel; if they didn't sign in, end sessions, reset credentials and review the actions taken.

### CLD-010 — Databricks notebook exfiltrating SAP data

Review the notebook run, the data volume, external destinations and ports, and the notebook code indicators. Stop the run, block the destination, restrict the user and preserve the notebook and run history. Involve Data Privacy for SAP personal or financial data.

## Typical false positives

- Public buckets that hold only published, non-sensitive content (document them as exceptions).
- Temporary access during an approved migration or vendor support session.
- Break-glass administrator roles used under an approved procedure.
- Approved Databricks administrators added through a ticket that wasn't linked.
- Traveling users and corporate VPN exit points in other countries.

## Correlation and severity escalation

Create a parent case when an exposure (CLD-001, CLD-002, CLD-005) and activity (CLD-004, CLD-009, CLD-010) concern the same account, workspace or identity, or when CLD findings appear together with SAP detections for the same user. Raise to Critical for restricted-data exposure, data sent to an external destination, or an unauthorized administrator who touched SAP data.

## Closure

Every closed detection records its classification, the resource and its owner, the exposure window, the fix and its verification (the next evaluation no longer reports it), any activity found during the exposure, exceptions with their expiry, and a tuning recommendation.

## Related guides

- [SAP Security](20-SAP%20Security.md) for cross-module SAP views and correlations
- [Cloud Security Posture](15-CSPM.md) for multi-cloud posture of the same accounts
- [Alerts](06-Alerts.md) for Detections Queue triage, Marschall Actions and Cases
