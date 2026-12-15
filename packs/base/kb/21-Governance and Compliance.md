# Governance and Compliance

WarSOC equips GRC, audit, and security leadership teams with cryptographic audit evidence packaging (**Govern → Compliance Binder**) and board-ready posture communication (**Govern → Executive Reports**).

## Compliance Binder

Open **Govern → Compliance Binder** from the main menu to continuously evaluate controls and assemble tamper-evident audit packages without manual screenshot collection.

### Supported frameworks and control evaluation

Select a regulatory or security framework — such as **SOC 2**, **ISO 27001**, **NIST CSF / 800-53**, **PCI DSS**, **GDPR**, **HIPAA**, or **SOX ITGC** — to review automated control evaluations mapped from cloud posture, identity governance, endpoint protection, application security, data security, and SAP compliance modules:

- **Control status** separates **Passing**, **Failing**, **Manual / Partial**, and **Unknown** controls clearly so unmonitored scope never inflates compliance scores.
- **Linked evidence** attaches live posture snapshots, exception approvals, Marschall containment logs, and closed incident cases directly to each control requirement.

### Seal and verify an audit binder

When preparing for an internal review or external assessment:

1. Scope the binder by framework, audit period, and business or cloud scope.
2. Review every control's collected evidence items, open exceptions, and analyst attestations.
3. Select **Seal binder** to generate an immutable snapshot with **SHA-256 cryptographic hashes** for each evidence artifact and a manifest digest covering the entire binder.
4. Export the sealed binder package so auditors can independently verify artifact integrity against the manifest hash.

## Executive Reports

Open **Govern → Executive Reports** from the main menu to translate operational security telemetry into concise leadership and board briefings.

### What an Executive Report covers

- **Enterprise risk trajectory** — period-over-period posture score movement across Cloud, Endpoint, Network, Identity, Application, Data, and SAP pillars.
- **Business and crown-jewel exposure** — highest-risk business applications, validated attack paths closed, and critical vulnerability or misconfiguration burn-down.
- **Operational performance** — Detections Queue volume, mean time to acknowledge and contain, SLA adherence in Cases, and Marschall containment outcomes.
- **Compliance and investment priorities** — framework readiness highlights, expiring risk exceptions, and high-leverage coverage gaps from the [MITRE ATT&CK matrix](18-Threat%20Intelligence%20and%20MITRE%20ATTACK.md#audit-mitre-attck-coverage).

### Draft narrative briefings with Waryn

Select **Generate summary with Waryn** on an Executive Report to draft an executive narrative grounded in the selected time period's verified metrics, then review, tailor, and export or print the report for leadership distribution.

## Related guides

- [Cloud Security Posture](15-CSPM.md) and [Data Security](17-Data%20Security.md) for domain-level compliance dashboards
- [CMP Production Readiness and Handover](12-CMP%20Production%20Readiness%20and%20Handover.md) for SAP financial and regulatory control governance
- [Admin Guide](09-Admin%20Guide.md) for Waryn Activity audit trails, SCIM provisioning, and role governance

