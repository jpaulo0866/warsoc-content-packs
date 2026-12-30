# Integrations and Cloud Accounts

The Integrations page lists every product and data source WarSOC supports, across cloud, vulnerability, identity, endpoint, network, data, application, SAP and threat intelligence. It shows what each one feeds and whether data is arriving. You also connect your organization's own AWS, Azure or GCP accounts here.

## Open Integrations

Select **Integrations** from the **Admin** menu (gear icon) in the header. The page has three parts:

- **The catalog.** One card per product or source, grouped by domain. The summary tiles at the top count sources with data, connected sources, sources that need attention and planned ones; select a tile to filter by it. You can also filter by domain, status, ingestion method or data format, or search by name, vendor or content pack.
- **Ingestion methods and formats.** How data reaches WarSOC (REST API, webhooks, streaming, object storage, agents, syslog, file import) and the formats it accepts. Select one to filter the catalog.
- **Connected cloud accounts.** Every AWS, Azure or GCP account your organization has onboarded.

## Read an integration's status

| Status | Meaning |
|---|---|
| Connected | An account you onboarded backs this source, and its data is current. |
| Active | Your organization activated this source. |
| Data available | The source's data is in WarSOC's canonical tables; no account of yours is connected for it yet. |
| Partial | Some of the source's tables hold data and others are empty or unreadable. |
| Stale | The newest record is older than the source's freshness window. |
| Failed | WarSOC could not read the source's tables. The record count shows *Unknown*, never zero. |
| Not configured | The source's tables are empty. |
| Planned | WarSOC's data model is ready but the connector is not built yet. |
| Built in | A platform service such as sign-in or SCIM, with no data feed to check. |

Only sources marked **Connected** ingest from an account your organization onboarded. A record count marked with an asterisk is the total for the shared table, not a count for that vendor alone.

## See what an integration provides

Select a card to open its detail page:

- **Overview**: status, record count, last sync, table coverage, the content pack and version that ships it, and links to the dashboards it powers.
- **Mapping**: how each source field maps onto WarSOC's canonical tables. Each mapping says whether the field is copied directly, normalized, derived, optional, sample-only (not yet verified against the vendor's API) or unavailable.
- **Schema**: each table the source fills, with its record count, key fields, tenant key, timestamp, relationships, handling of sensitive fields and data-quality rules.
- **Content and use cases**: the detections and MITRE ATT&CK techniques the source supports and the analyst use cases it enables.

Administrators can select **Activate source** to mark a source active for the account, and **Deactivate source** to undo that. Each change is recorded in the admin audit log.

Connecting an account or activating a provider requires an authorized role; viewing the page is available more broadly. See "Understand your access" below.

## Connect a cloud account

Select **New Connection** and work through the five steps:

1. **Provider** – name the connection and choose AWS, Azure, or GCP.
2. **Account & scope** – identify the account, subscription, or project, and the regions or scope you want collected.
3. **Authentication** – choose how WarSOC accesses your account. A trusted, federated identity (no shared secret) is preferred; a temporary credential is also supported as a fallback.
4. **Least-privilege setup** – WarSOC generates the exact prerequisites, console steps, CLI verification commands, and a downloadable policy or role document for the account you described. Complete these in your cloud provider's console before continuing.
5. **Test & activate** – run the connection test. On success, WarSOC seeds the account's dataset for Home and the domain dashboards.

A running summary of what you've entered stays visible next to the form as you go. Once a connection is created, its provider, account, and scope are locked — you cannot edit these fields afterward. If a connection was set up with the wrong account or scope, remove it and create a new one. You can create more than one connection per provider if you need to monitor multiple accounts.

## Understand credential handling

If your account supports federated authentication, no secret ever needs to be entered — WarSOC trusts a role or identity you configure in step 4. This is the recommended setup.

For AWS, you do not need to know WarSOC's identity: the wizard shows the exact identity your role must trust, detected from the WarSOC installation, with a copy button, and suggests the role to create (`warsoc-cloud-security-reader` in your account). If WarSOC runs outside AWS, it has no AWS identity to assume a role with; the wizard then explains this and offers an access key.

Federated connections trust WarSOC itself as an identity provider. WarSOC publishes an issuer URL, and your cloud trusts tokens from it for one connection only: an AWS role (**Web identity**), a Microsoft Entra application or managed identity (**Workload identity**), or a Google service account (**Workload identity**). The wizard shows the exact issuer, subject and audience, and the setup step generates the commands. No secret is stored anywhere.

For Azure, you can also connect with an application (app registration) and a client secret. For Google Cloud, you can also connect with a service account key; WarSOC keeps it encrypted and **Update service account key** replaces it. WarSOC signs in as the application, checks that it can read your subscription, and keeps the secret encrypted so it can discover your data sources again; select **Update client secret** on the connection to replace it.

### Values for workload identity

You do not need an identity provider of your own: WarSOC is the issuer. In step 3 the wizard shows, with copy buttons:

- **Issuer URL**: WarSOC's issuer, for example `https://<your WarSOC API>/api/v1/oidc`.
- **Audience**: `api://AzureADTokenExchange` for Azure; for Google Cloud, the full name of your pool provider, `//iam.googleapis.com/projects/<project number>/locations/global/workloadIdentityPools/<pool>/providers/<provider>`.
- **Subject**: `warsoc:<account ID>:<connection ID>`. It is unique to the connection, so step 4 shows the exact value once the connection exists.
- **Attribute mapping** (Google Cloud): `google.subject=assertion.sub`.

In step 4, the setup guide lists every step with these values filled in:

- **Google Cloud**: create the workload identity pool (default ID `warsoc`), add an OpenID Connect provider (default ID `warsoc-issuer`) with the issuer URL, allowed audience and attribute mapping, then grant the subject **Workload Identity User** on the collector service account. The commands do the same with `gcloud`.
- **Azure**: on the app registration (or the user-assigned managed identity), add a federated credential with the scenario **Other issuer**, the issuer URL, an explicit subject identifier, and the audience. The JSON document and `az` command do the same.

The guide stays available after you create the connection: open the connection and select **Setup guide** to see the steps, commands and files again, then select **Retest connection** once you have made the changes.

If workload identity is not set up on your WarSOC installation, the option is unavailable and the wizard says why; ask an organization administrator, or use a client secret or service account key.

The least-privilege policy (AWS) or custom role (Azure) in step 4 already includes the read-only permissions WarSOC needs to discover your data sources.

If you use an AWS access key instead, it is requested on the final step, checked against AWS, and then kept encrypted so WarSOC can discover your data sources again later. It is never shown again, saved to your browser, or written to any log, and it is deleted when you remove the connection. To replace it, open the connection and select **Update access key**: WarSOC checks the new key, replaces the stored one, and runs discovery again.

## Check connection status

Each connection shows one of these statuses:

- **Pending** – created, not yet tested.
- **Testing** – a test is in progress.
- **Provisioning** – the test passed and WarSOC is seeding data for Home and the domain dashboards.
- **Active** – ready. Open **Home** from the main navigation.
- **Failed** – the test or activation did not complete. Open the connection to see which stage failed and why.

Open a connection to see its capability checks: identity, target scope, inventory, findings, and compliance. A failed check shows exactly where the attempt stopped, so you know whether to revisit your least-privilege setup or your submitted account details.

## Review discovered data sources

Once a connection is **Active**, WarSOC looks through the account for everything that can hold security data. In AWS that means storage buckets and the log folders AWS services write into them, audit trails, flow, DNS, WAF and load balancer logging, security services such as GuardDuty and Security Hub, streams and queues, and databases. In Azure it means storage accounts and their containers, tables, queues and file shares, activity log exports and resource diagnostic settings, Log Analytics workspaces and their security tables, Microsoft Sentinel, Defender for Cloud plans, Key Vaults, Event Hubs, Service Bus, Event Grid, and Azure SQL, Cosmos DB, PostgreSQL, MySQL, Synapse and Data Explorer. In Google Cloud it means Cloud Storage buckets, log sinks and log buckets, subnets with VPC flow logs, Security Command Center, Pub/Sub topics and subscriptions, BigQuery datasets and tables, Cloud SQL, Spanner and Firestore. It only reads; it never changes or enables anything. Open the connection and select the **Data sources** tab.

- **Coverage** shows each kind of source by category. A number is how many WarSOC found; select it to list them. **Not enabled** means the service is off in your account, which is your choice. **No permission** means the role or key WarSOC uses cannot read that kind of source: select it to see the exact read-only permissions to add, with a button to copy them as a policy statement. Until then that kind of source counts as unknown, never as empty.
- **Sources** lists everything found, grouped by kind, with log folders under their bucket. Search by name, ARN or region, or filter by category or registration. Select a source to see why it matters, how it would be collected, its configuration, and where its data flows — for example the trail that delivers into a bucket.
- **Register** the sources WarSOC should collect and **Ignore** the ones it never should. You can select several rows and act on them together. Both choices are kept when discovery runs again.
- **Rediscover** checks the account again. A source that is no longer found is marked **Missing**, and **Gone** after three discoveries, but its registration is kept. When a new WarSOC version can look for more kinds of sources, the tab tells you so.
- **Discovery history** lists every run, who started it, how long it took and what each check found.

If discovery fails because the stored access key no longer works, the tab says so and offers **Update access key**.

## Retry a failed connection

Open the failed connection and select **Retest connection**. Review the failure message first: it names the stage that failed and says what to fix. Under **Response from the cloud** you see the reason AWS, Azure or Google gave, for example that the application has no role on the subscription, or that no federated credential matches the subject. **Open setup guide** shows the steps and values again. Fix the setup in your cloud before retrying. A successful retest completes seeding and activation the same way a first attempt does.

## Review connected data

Once a connection is **Active**, open **Home** and use the provider, account, or region scope filter. Findings remain in the canonical vulnerability model, and the application risk queue can show which affected applications carry the most risk.

## Activate a vulnerability management source

**Tenable VM**, **Qualys VMDR**, **Uptycs** and **Onapsis** appear in the catalog under **Vulnerability Management**. Open one to see how its findings map onto WarSOC's canonical vulnerability model, which powers the [Vulnerability Management dashboards](03-WarSOC%20Dashboards.md) and Home, and select **Activate source** to mark it active for your organization.

## Understand your access

- Viewing connections and their status requires the **Reader** role or an administrator role.
- Creating and testing cloud account connections, and activating or deactivating a source, requires an account or organization administrator.
- Viewing the integration catalog is available to every portal role.
- Viewing Home requires the **Reader** role or an organization administrator.

If **Integrations** is missing from your navigation, see [Troubleshooting](10-Troubleshooting.md).

## Where to go next

- [Cloud Security Posture](15-CSPM.md), [Endpoint Security](14-Endpoint%20Security.md), [Application Security](16-Application%20Security.md), [Data Security](17-Data%20Security.md), and [SAP Security](20-SAP%20Security.md)
- [My Dashboards](04-My%20Dashboards.md) and [WarSOC Dashboards](03-WarSOC%20Dashboards.md)
- [Admin Guide](09-Admin%20Guide.md) and [Troubleshooting](10-Troubleshooting.md)
