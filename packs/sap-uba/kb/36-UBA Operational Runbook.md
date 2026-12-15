# UBA User Behavior Analytics Operational Runbook

Use this runbook for UBA-001 through UBA-012 detections. The UBA module (User Behavior Analytics: UEBA and machine learning) compares each SAP user's activity with their own history and with their peer group, and raises a detection when behaviour departs from it: score spikes, rare transactions, off-hours shifts, risky transaction sequences, first access to sensitive modules, shared accounts and suspicious approvals or payments. A UBA detection says that behaviour is unusual and explains why; it is not proof of wrongdoing. Treat it as the start of an investigation and confirm it with the underlying transaction evidence.

## Where to work

Open **SAP → UBA - UEBA & Machine Learning** in the main menu's **Modules** column; it lands on the UBA Command Center. The header switcher groups the module's dashboards:

- **Overview**: **UBA Dashboard 1 — UEBA & Machine Learning Risk Overview** (risk over time, the **Entity Risk Leaderboard**, **Explainability Evidence** and the **Priority Investigation Queue**) and **UBA Command Center - UEBA and Machine Learning** (open detections, high-risk users, the **Consolidated UBA Investigation Queue**, multi-signal users and the **Correlation Matrix**).
- **Use cases**: one dashboard per use case, UBA-001 to UBA-012, each with its own investigation queue and the transaction evidence behind it.
- **Operations**: **UBA Data and Model Health** (data freshness, quality checks, quarantined records and **Model Monitoring**) and **UBA Operational Readiness** (pipeline failures, models in drift, SLA-breached cases, unassigned detections, active suppressions and the false-positive rate by use case).

Every UBA detection also appears in the cross-module SAP views. In **SAP → Overview & SOC**, select a detection to open its page: what fired, on which system and for which user, its evidence and the correlations it belongs to. From there open **Connections** for the user's detections in every domain, **Open a case** with the detection attached, or start a recommended Marschall Action as a dry run. **SAP → Identities & Systems** shows everything the detections say about one user.

## Ownership and escalation

| Role | Responsibility |
|---|---|
| SOC L1 | Validate the detection, its explanation and evidence, severity and assignment |
| SOC L2 | Correlate the user across modules and domains, investigate and coordinate containment |
| Insider Risk / HR liaison | Handle departure-risk (UBA-003) and composite insider-threat (UBA-008) cases under a need-to-know process |
| SAP Security / Basis | Review roles, lock or restrict users, investigate shared accounts |
| Business Process Owner | Confirm whether transactions, approvals and payments were legitimate |
| Finance / Accounts Payable | Hold or verify payments (UBA-011, UBA-012) |
| Data Science / Model Owner | Review model health, drift and recurring false positives |
| Data Privacy / Legal | Assess confirmed data harvesting or exposure |

## Priority and SLA

Suggested defaults; adapt them to your organization's incident policy.

| Priority | Examples | Acknowledge | Contain | Update |
|---|---|---:|---:|---|
| P1 Critical | High-risk vendor payment about to run; corroborated pre-resignation data harvesting; privileged financial-fraud TCODE sequence | 15 min | 1 hour | 30 min |
| P2 High | Self-approval or approval under 10 seconds on a high-value item; composite insider score crossing tier one; shared privileged account | 30 min | 4 hours | 2 hours |
| P3 Medium | Peer-group outlier on a critical TCODE; sustained off-hours shift; first access to a sensitive module | 4 hours | 24 hours | Daily |
| P4 Low | Single score spike explained by a known business event | 1 business day | As agreed | As required |

Escalate at once when the user is privileged, a production system or payment is involved, several UBA use cases fire for the same user, or the user also has detections in other modules.

## Common triage

1. Open the detection and read **why** it fired: the contributing features and the model's explanation (**Explainability Evidence**, **Top Contributing Features**).
2. Confirm the user, SAP system, environment and time; check whether the user is privileged.
3. Open the use case's evidence table (for example **Underlying Transaction Investigation** or **Underlying STAD Evidence**) and check what was actually done.
4. Look for a business reason: month-end or year-end close, an approved project, a role change, a new job, coverage for a colleague.
5. Check the user's other detections in **Connections** and in **SAP → Identities & Systems**: several weak signals together matter more than one strong one.
6. Check model health on **UBA Data and Model Health**. A model in warning or critical state, or a stale data source, can produce spikes.
7. Decide: benign with reason, needs business confirmation, or suspicious. Contain suspicious activity (see the procedures below).
8. Record the explanation, evidence, decision and owners in the case.

## Use-case procedures

### UBA-001 — User behaviour score spike

Compare the behavioural score with the user's baseline (**Behavioural Score versus Baseline**, **Maximum Z-Score**) and read the top contributing features. Check whether the spike is driven by downloads (**Download-Driven Spikes**) and whether the user is privileged or on a critical system. Close as benign when a known business event explains every contributing feature; otherwise investigate the underlying transactions.

### UBA-002 — Peer-group transaction outlier

Check the transaction codes the user ran that their peers rarely or never use (**Zero-Peer Transactions**, **Users and Rare TCODEs**) and their sensitivity, especially financial approvals. Confirm with the manager whether the user's job changed. A user whose peer group is wrong (recent transfer) is a common false positive: correct the peer group rather than suppressing the use case.

### UBA-003 — Pre-resignation data harvesting risk

Handle under your insider-risk process and restrict access to the case. Review the download trend (**Thirty-Day Download Trend**), off-hours activity, newly accessed systems and the sensitive systems touched. Coordinate with HR before contacting the user. If harvesting is corroborated, restrict downloads or lock the user and preserve the evidence.

### UBA-004 — Sustained temporal pattern shift

Compare current and historical peak hours (**Current versus Historical Peak Hour**, **Hourly Activity Comparison**) and how many weeks the shift has lasted. Shift work, a time-zone change or a new role explain most cases; night activity on sensitive transactions without a reason does not.

### UBA-005 — Unusual high-risk TCODE sequence

Review the sequence (**Transaction Sequence Events**), its risk domain and how fast it ran. Financial-fraud sequences (for example vendor change followed by a payment run) and privileged users are urgent: verify each step with the business owner and hold payments if needed.

### UBA-006 — First access to a sensitive SAP module

Confirm the access was granted on purpose (role request or ticket) and look at the first transactions used. HR, payroll and security administration modules need explicit approval. **Historical Module Verification** shows whether the user really never used the module before.

### UBA-007 — Transaction velocity exceeds baseline

Check the velocity ratio, whether the spike is sustained and whether it is read-heavy. **Automation Indicators** point to scripts or RPA. A read-heavy sustained spike on sensitive transactions can be data harvesting; an approved automation is a false positive that should be documented.

### UBA-008 — Composite insider-threat score

Review which feature families drive the score (**Feature-Family Contribution**), how much it rose and whether several signals agree. Treat a tier-one crossing by a privileged user as P2 and handle it under the insider-risk process.

### UBA-009 — Shared account through multiple behavioural clusters

Check the number of behavioural clusters, time zones, terminals and TCODE similarity. A named account used by more than one person breaks accountability: confirm with the owner, then have the account split or its password reset. Privileged and production candidates first.

### UBA-010 — Repeated access to a single business object

Compare actual access with what the role allows (**Actual Access versus Role Allowance**) and look at how many days the pattern lasted. Repeated access to one customer, employee or vendor record without a business reason may be snooping.

### UBA-011 — Self-approval or approval in under 10 seconds

Review the approval chain and workflow evidence, the approval time and the transaction value. Self-approval is a segregation-of-duties breach: escalate to the business owner and reverse or re-approve the item. Repeated instant approvals by one approver suggest rubber-stamping.

### UBA-012 — High-risk vendor with pending payment

Treat as P1 when a payment is about to run. Check the vendor's risk, recent bank-detail changes and whether the vendor is new. Ask Accounts Payable to hold the payment and verify the bank details through a known contact, not the details on file.

## Typical false positives

- Month-end, quarter-end and year-end close, audits and migrations that change volumes and transactions.
- Job changes, transfers and temporary coverage before the peer group or role is updated.
- Approved automation (batch users, RPA) running under a named user.
- New models or models in drift (check **Model Monitoring** before tuning).

Record the reason when you close a false positive. **UBA Operational Readiness** shows the false-positive rate by use case; a use case that stays high needs tuning by the model owner, not a blanket suppression.

## Correlation and severity escalation

Create a parent case when two or more UBA use cases, or a UBA detection and a detection in another module (for example sensitive data access in DAT or an authorization change in AUT), name the same user within a short time. **SAP → Correlations** shows chains the correlation rules found. Raise to Critical for privileged users on production, payment or bank-detail impact, corroborated data harvesting, or confirmed account sharing of a privileged account.

## Closure

Every closed detection records its classification (benign with reason, false positive, true positive), the explanation that was checked, the evidence, the business owner's confirmation where needed, containment and recovery actions, and a tuning recommendation. Keep insider-risk cases restricted to the people who need them.

## Related guides

- [SAP Security](20-SAP%20Security.md) for cross-module SAP views, correlations and the Detection Library
- [Alerts](06-Alerts.md) for Detections Queue triage, Marschall Actions and Cases
- [Entity Pages and Baselines](13-Entity%20Pages%20and%20Baselines.md) for a user's behavioural baseline across domains
