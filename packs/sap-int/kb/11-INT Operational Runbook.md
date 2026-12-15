# INT Integration & Interface Security Operational Runbook

Use this runbook for INT-001 through INT-005 alerts. The analyst must preserve evidence, validate approvals, assess production impact, assign ownership, contain confirmed or likely abuse, and document closure.

## Ownership and escalation

| Role | Responsibility |
|---|---|
| SOC L1 | Validate the alert, evidence, severity and assignment |
| SOC L2 | Correlate entities, investigate and coordinate containment |
| Incident Response | Lead confirmed security incidents |
| SAP Integration / Basis | Review PI/PO objects, channels, ports, users and recovery |
| BTP Platform | Block source IPs and rotate or disable credentials |
| Business Process Owner | Assess and reverse affected business transactions |
| Change Management | Validate ServiceNow/JIRA approval and scope |
| Partner Manager | Coordinate with the external partner |
| Data Privacy / Legal | Assess confirmed data exposure or exfiltration |

## Priority and SLA

| Priority | Examples | Acknowledge | Contain | Update |
|---|---|---:|---:|---|
| P1 Critical | Successful unknown BTP access; payment IDoc from non-production | 15 min | 1 hour | 30 min |
| P2 High | Unauthorized mapping or partner-route change | 30 min | 4 hours | 2 hours |
| P3 Medium | Unknown IP with failed authentication | 4 hours | 24 hours | Daily |
| P4 Low | Informational or tuning event | 1 business day | As agreed | As required |

Escalate automatically for SLA breach, production documents, payment/invoice data, repeated entity activity, possible data exposure, or degraded integration availability.

## Common triage

1. Confirm the source event and timestamp.
2. Verify system, environment, entity and severity.
3. Open primary and contextual evidence.
4. Validate the change ticket, allowlist or migration exception.
5. Review related activity within plus or minus 60 minutes.
6. Determine production and business impact.
7. Assign the responsible technical and business owners.
8. Contain confirmed or likely malicious activity.
9. Record actions, timestamps, evidence and decisions.
10. Validate recovery before closure.

## Use-case procedures

### INT-001 — Unauthorized PI/PO change

Validate actor, source IP, object type/name, old/new versions, result, ticket scope and object criticality. Compare mapping changes for payment amounts, bank details, partner identity, order quantity or receiver destination. Identify messages processed after activation and correlate INT-002, INT-004 and INT-005.

Contain by deactivating the object/channel, restoring the last approved version and restricting the actor when misuse is suspected. Reprocess legitimate failures, validate business-document integrity and monitor one normal processing cycle.

Close only when authorization is established or the change is reverted, affected messages and business impact are assessed, the actor is reviewed, evidence is attached and root cause is documented.

### INT-002 — Queue overflow or DoS

Validate current depth, average, p99 ratio, oldest age, malformed count, message size, processing rate, partner and seasonal/month-end context. Classify the event as a legitimate burst, bottleneck, partner malfunction, oversized flood or potential DoS.

Contain with partner rate limiting, channel pause, malformed-message quarantine or partner blocking. Increase capacity only when operationally appropriate. Drain safely, reprocess legitimate messages and confirm depth returns below p99 with normal throughput.

Close when queue ratio and message age normalize, malformed traffic stops, legitimate messages are processed and monitoring remains stable.

### INT-003 — Unknown BTP source IP

Validate direct or CIDR approval, partner onboarding, authentication result, technical client, services, methods, paths, response codes and bytes transferred. Successful access from an unknown IP is Critical; check whether the same credential was used elsewhere.

Contain at the API gateway, rotate or revoke credentials, disable the technical client if necessary, terminate tokens and preserve gateway logs. Issue a new credential through the approved process, correct the allowlist, validate permissions and monitor the replacement.

Close when IP ownership and credential exposure are resolved, access is blocked or approved, services and data transfer are assessed, owners are informed and activity is normal.

### INT-004 — Non-production IDoc posted in production

Confirm production receiver, DEV/QAS/SBX sender, status 03/12, sender port, partner, message type, business document and migration exception. Identify all related IDocs and escalate payment, invoice, order or delivery postings.

Contain by blocking the sender port, disabling the partner profile and pausing inbound processing. Preserve IDoc control, data and status records. Reverse affected documents where possible, reconcile financial/logistical impact, restore approved routing and test with controlled messages.

Close when the route is blocked or formally approved, affected documents are handled, the profile is corrected, root cause is known and no further contamination is observed.

### INT-005 — Unknown partner destination

Validate onboarding ticket, actor, partner, old/new values, receiver port catalog status, destination owner and activation time. Identify all IDocs sent after the change and correlate INT-001, INT-003 and INT-004.

Contain by reverting the profile, disabling the destination, pausing outbound IDocs and restricting the actor when misuse is suspected. Restore the approved port, resend legitimate messages and confirm the unauthorized endpoint no longer receives data.

Close when the approved destination is restored, affected IDocs and exposure are assessed, ownership and approval are verified and monitoring confirms correct routing.

## Correlation and severity escalation

Create a parent incident when two or more INT use cases affect a related system, user, partner, IP, channel, port or business process within 60 minutes. Raise to Critical for successful unknown BTP access, payment/invoice impact, a non-production IDoc creating a production document, unknown destination delivery, financial mapping manipulation, multi-system impact, repeated actor activity or confirmed exposure.

## Evidence retention and closure

Retain detections, evidence, audit events, mapping versions, API/gateway logs, IDoc records, WE20 changes, queue snapshots, baselines, tickets, exceptions, analyst notes and containment/recovery timestamps for at least 365 days, subject to organizational policy.

Every closed alert must include closure classification, root cause, business impact, affected systems/documents, containment and recovery actions, evidence references, ticket/incident ID, analyst, technical owner, business approval, closure time and tuning recommendation.

## Related guides

- [SAP Security](20-SAP%20Security.md) for cross-module SAP views, module navigation, and detection backtesting
- [Alerts](06-Alerts.md) for Detections Queue triage, Marschall containment actions, and Cases
