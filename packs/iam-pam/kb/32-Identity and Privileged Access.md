# Identity and Privileged Access

The **IAM** domain shows who your identities are, what they can reach, how privileged access is managed, and where identity risk is building up. It brings together your identity providers, your identity governance platform and your privileged access management (PAM) platform into one view. Open it from **Domains → IAM** in the main menu; it lands on **IAM Identity Overview**, and the switcher in the page header moves between the IAM dashboards.

## What the IAM domain covers

- **Identities and accounts**: people, service accounts and guests, the accounts they hold in each source system, MFA registration and dormant accounts.
- **Effective access**: which identities hold privileged access, how they got it (directly or through groups and roles) and which critical resources they can reach.
- **Privileged access**: privileged accounts, credential rotation, privileged sessions and PAM coverage.
- **Governance**: joiner-mover-leaver events, access requests, access reviews and revocations.
- **Risk and attack paths**: risky identities and the identity paths that lead to critical resources.
- **Activity**: sign-ins and other access activity, including failures and risky sign-ins.

## The dashboards

| Dashboard | Use it to |
|---|---|
| **IAM Identity Overview** | Start here: total identities, active and privileged accounts, accounts without MFA, dormant accounts, critical findings, and the **Risky Accounts Requiring Attention** table. |
| **IAM Executive Summary** | Give leadership the headline identity figures. |
| **IAM Trends** | See how identity figures move over time. |
| **Effective Access** | Find identities with privileged access, direct privileged grants, unused privileged access, guest identities with access, and the most exposed critical resources. |
| **Privileged Access** | Review privileged accounts, unmanaged privileged accounts, overdue and failed credential rotations, active and unapproved privileged sessions, and PAM management coverage. |
| **Identity Governance** | Follow lifecycle events and SLA violations, pending and high-risk access requests, overdue access reviews and pending revocations in the **Governance work queue**. |
| **Identity Risk** | Rank critical and high-risk identities, risky service accounts, risk by department and the **Top Risky Identities**. |
| **Identity Attack Paths** | See critical attack paths, privilege-escalation paths, guest-to-production paths and paths through unmanaged PAM accounts, with the **Identity Access Relationship Map** and the common chokepoints. |
| **Access Activity** | Investigate sign-ins and access activity. |
| **IAM Remediation** | Track identity findings through remediation. |
| **IAM Compliance** | Check identity controls for compliance. |
| **IAM Data Health** | Check that every identity source is connected and fresh: stale datasets, rejected records, unmatched accounts and failed jobs, with the **IAM Data Issue Queue**. |

**Domains → Data & Identity Security** adds two cross-domain views: **Data Security** and **IAM / Identity Security**.

## What to look at first

1. **IAM Data Health**: before you trust an empty widget, confirm that the sources behind it are healthy. A source that stopped delivering makes its figures look better than they are.
2. **IAM Identity Overview → Risky Accounts Requiring Attention**: the accounts with the most urgent problems.
3. **Privileged Access**: unmanaged privileged accounts, failed rotations and unapproved sessions are the quickest wins.
4. **Identity Attack Paths**: the chokepoints. Removing one privileged assignment there can close many paths at once.

An attack path is a chain of access that exists in your identity data, not proof that anyone used it.

## Where the data comes from

The IAM dashboards read one normalized identity model, so figures agree whichever product sends the data. The supported sources are in the integration catalog (**Integrations** in the **Admin** menu):

- **Microsoft Entra ID**
- **Okta**
- **SailPoint Identity Security Cloud**
- **CyberArk Privilege Cloud**

Open an integration to see its status, how its records map onto WarSOC's identity tables and which dashboards use it. See [Integrations](08-Cloud%20Accounts.md#read-an-integrations-status).

## Detections and investigation

- **Detections Queue.** Unresolved identity findings (privileged, dormant, risky and misconfigured accounts) appear in **Alert Center → Detections Queue** in the **Identity findings** feed, each with the identity as its entity. See [Work the Detections Queue](06-Alerts.md#work-the-detections-queue).
- **Starter detection rules.** The IAM pack ships two rules in **Detection Engineering**, disabled until you enable them: **Failed password sign-in** and **Sign-in from an unmanaged device**. Backtest them before you enable them. See [Detection Engineering](26-Detection%20Engineering.md).
- **Connections.** Select a row in an IAM table and a user in its **Connections** strip to see that user's detections, cases, notebooks and dashboards. See [Follow the connections](06-Alerts.md#follow-the-connections).
- **Entity pages.** A user's page shows their behavioural baseline and timeline across domains. See [Entity Pages and Baselines](13-Entity%20Pages%20and%20Baselines.md).
- **Search.** Every widget's **Open in Search** opens its table with the dashboard filters. The identity tables are named `iam_…`, for example:

```
iam_authentication_events
| where result == "failure"
| summarize count() by source_country
```

## Ask Waryn

Open Waryn on an IAM dashboard, or use the sparkle button on a widget:

- "Explain the Risky Accounts Requiring Attention widget. Who should I look at first?"
- On **Privileged Access**: "Which privileged accounts are not managed by PAM?"
- "Write a search for failed password sign-ins by country over the last 7 days."
- "Which detection rules watch sign-ins, and are they enabled?"

Waryn reads the dashboards you can open and nothing more. See [WarSOC Assistant](07-WarSOC%20Assistant.md).
