# ABP ABAP Code and Runtime Security Operational Runbook

Use this runbook for ABP-001 through ABP-010 detections. The ABP module (ABAP Security) watches custom ABAP code from two sides: what static checks find in the source (dynamic code, missing authorization checks, unsafe SQL, hard-coded secrets, ATC findings) and what the code actually does at runtime (OS commands, outbound HTTP, file access, short dumps, blacklisted programs). A finding matters most when vulnerable code is reachable in production and has actually run there.

## Where to work

Open **SAP → ABP - ABAP Code & Runtime Security** in the main menu's **Modules** column; it lands on **ABP-D08 - Executive & Secure-Code Overview** (overall ABP risk score, production-exposed programs, dangerous runtime executions, **Use-Case Risk Matrix**, **Top Risky Programs** and **Static Risk versus Runtime Execution**). The header switcher groups the other dashboards:

| Dashboard | Use cases |
|---|---|
| **ABP-D01 — Dynamic Code & OS Command Execution** | ABP-001, ABP-003 |
| **ABP-D02 - Outbound HTTP & External Communication** | ABP-002 |
| **ABP-D03 - Authorization & SQL Security** | ABP-004, ABP-005 |
| **ABP-D04 - Hardcoded Secrets & Source-Code Exposure** | ABP-006 |
| **ABP-D05 - Runtime Stability & Blacklisted Programs** | ABP-007, ABP-008 |
| **ABP-D06 - Logical Files & OS Path Security** | ABP-009 |
| **ABP-D07 - ATC Quality & Secure Development Governance** | ABP-010 |
| **ABP Cross-Use-Case Correlation Workspace** | Correlated incidents and attack chains across use cases |
| **ABP Detection Workbench** | The queue of every ABP detection |

## The detection workbench and detail page

**ABP Detection Workbench** lists new findings, open critical findings, findings executed in production, SLA breaches, transports recommended for blocking and credentials awaiting rotation. Its **ABP Detection Results** table shows each detection's program, package, SAP system, user, transport request, whether the program is production-reachable and has run, whether an approved exception matches, its age and SLA status.

Select a row to open the detection's detail page. It shows the severity, risk score, status, SAP system, program, **Runtime executed**, **Production reachable** and SLA, the program and governance details, the **Program timeline** and **Program risk**, other detections on the **Same program and system**, and the recommended remediation for the use case. From there open **Connections**, **Open a case**, or start a recommended Marschall Action as a dry run.

ABP detections also appear in the cross-module SAP views (**SAP → Overview & SOC**), where they can correlate with detections in other modules for the same user or system.

## Ownership and escalation

| Role | Responsibility |
|---|---|
| SOC L1 | Validate the detection, program, system, runtime and production flags, and assignment |
| SOC L2 | Investigate runtime activity (commands, outbound calls, file access) and coordinate containment |
| ABAP Development team / code owner | Fix the code and confirm the fix with a new scan |
| SAP Basis | Block transports, lock programs or users, restrict OS commands, destinations and logical file paths |
| Change Management | Hold transports that carry vulnerable code into production |
| Credential owners | Rotate exposed secrets (ABP-006) |
| Incident Response | Lead confirmed exploitation or malicious code |

## Priority and SLA

Suggested defaults; adapt them to your organization's policy.

| Priority | Examples | Acknowledge | Contain | Update |
|---|---|---:|---:|---|
| P1 Critical | Unapproved OS command that succeeded in production; outbound call to a threat-intelligence destination; hard-coded production credential | 15 min | 1 hour | 30 min |
| P2 High | Dynamic code executed in production; missing authorization check on a sensitive table reachable in production; blacklisted program executed | 30 min | 4 hours | 2 hours |
| P3 Medium | Native or dynamic SQL finding not yet executed; unapproved file path access; dump storm without security impact | 1 business day | Next release | Weekly |
| P4 Low | ATC quality findings, non-production only | Next sprint | As agreed | As required |

Escalate at once when vulnerable code has run in production, data or credentials left the system, or a transport is about to carry the code to production.

## Common triage

1. Open the detection from the workbench and read the use case, program, package and SAP system.
2. Check **Production reachable** and **Runtime executed**: static-only findings are fixed through development; executed findings are also investigated.
3. Check whether an approved exception matches and whether it is still valid.
4. Look at the **Program timeline** and other detections on the same program and system; the correlation workspace shows chains across use cases.
5. Identify the code owner and the transport request.
6. Contain runtime risk, assign the code fix, and verify with a new scan and the next runtime window.

## Use-case procedures

### ABP-001 — Dynamic code generation

Find where the program generates or calls code at runtime and whether it ran in production (**Static Finding to Runtime Execution Correlation**). Remove or strictly control dynamic code generation, and review what it executed in production.

### ABP-002 — Outbound HTTP and external communication

Check the destination, its risk and threat-intelligence matches, the data volume sent and the calling program. Validate the destination against the allowlist; block confirmed malicious or unapproved destinations at the SAP and network level.

### ABP-003 — OS command execution

Review the command, the application server and whether the command was approved. Disable unauthorized OS-command execution and escalate successful unapproved commands as possible compromise.

### ABP-004 — Missing authorization check

Check which sensitive tables or functions the code reaches without an `AUTHORITY-CHECK` and whether it is production-reachable. Add the required check and block the release until sensitive access is protected.

### ABP-005 — Native or dynamic SQL

Review the native or dynamic SQL and whether user input reaches it. Replace unsafe native SQL with parameterized Open SQL and test the input boundaries.

### ABP-006 — Hard-coded secret in source

Treat the secret as exposed: rotate the credential first, then remove the secret from the source, before closing the finding. Check where else the same credential is used and whether the program is in production.

### ABP-007 — Runtime instability and dump storms

Review the dump rate, the dominant runtime errors, programs and application servers. Stabilize the system, find the input channel that triggers the dumps and investigate whether the storm is deliberate (for example fuzzing an interface).

### ABP-008 — Blacklisted program executed

Check who ran the blacklisted program, where and why. Disable the program and move remaining callers to its replacement.

### ABP-009 — Logical file and OS path access

Compare the logical file mapping with the physical path accessed and whether the path is sensitive or unapproved (**Logical-to-Physical Path Deviations**). Correct the mapping and restrict access to approved operating-system paths; successful writes or deletes on sensitive paths are P2.

### ABP-010 — ATC quality deterioration

Review the trend of critical and high ATC findings, the packages and checks involved, and the remediation rate. Assign a remediation sprint and track the deterioration to closure; findings older than 30 days need an owner and a date.

## Typical false positives

- Standard or approved framework code that uses dynamic calls by design (document it as an exception with an expiry).
- Approved OS commands and outbound destinations missing from the allowlist.
- Test credentials in non-production-only code (still remove them; rotate if they were ever valid elsewhere).
- Dump storms caused by a known incident or a failed transport.

## Correlation and severity escalation

Create a parent case when several ABP use cases fire on the same program and system (for example a hard-coded secret and an outbound call, or dynamic code and an OS command), or when an ABP detection correlates with a transport or authorization change in another module. **ABP Cross-Use-Case Correlation Workspace** and **SAP → Correlations** show these chains. Raise to Critical for executed malicious behaviour in production, data sent outside, or exposed production credentials.

## Closure

Every closed detection records its classification, the program, package and transport, whether it ran in production, the code fix and the scan that verified it, credentials rotated, exceptions with their expiry, and a tuning recommendation. Don't close an executed finding on the code fix alone: also record what the execution did.

## Related guides

- [SAP Security](20-SAP%20Security.md) for cross-module SAP views and correlations
- [Application Security](16-Application%20Security.md) for secure development and scanning outside SAP
- [Alerts](06-Alerts.md) for Detections Queue triage, Marschall Actions and Cases
