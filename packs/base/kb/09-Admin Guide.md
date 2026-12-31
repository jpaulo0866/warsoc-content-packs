# Admin Guide

Administrative tools appear only when you have the required role and the feature is enabled. Changes can affect other users, so confirm the account or user before saving.

The gear menu in the header holds **Integrations**, **User Management**, **Data Platforms**, **Waryn Activity** and, for organization administrators, **Organization Admin**. **Organization Admin** opens the **Admin Page**, whose tabs include **Accounts**, **Content packs**, **Feature toggles**, **Role mapping**, **Provisioning**, **Workload identity**, **Settings** and **Community boards**.

## Accounts

An organization can keep several **accounts** in WarSOC, for example one per subsidiary, region or environment. Each has its own data platform, inventory, detections, cases, members and feature toggles, and nothing in one can be seen from another. Most organizations need only the first one, the default account.

Organization administrators manage them on **Admin Page → Accounts**:

- **New account** asks for a name and an ID. The ID can't be changed later.
- **Rename** changes the name everywhere.
- **Archive** signs out everyone working in the account and stops its alert rules, detections and other background work. Its data is kept, and **Restore** brings it back. The default account can't be archived, and accounts can't be deleted.

After creating an account:

1. Open it and connect its data platform under **Admin → Data Platforms**. Until then its dashboards, Search and detections are empty, and a notice on every page says so.
2. Give people access under **User Management** in that account, or with a [role mapping](#role-mapping) rule.

**Two kinds of administrator.** An **organization administrator** (`PlatformAdmin`) opens every account and manages what they share: accounts, content packs, role mapping, provisioning and settings. An **account administrator** (`OrganizationAdmin`) manages the users, data platforms and integrations of one account.

## Your organization and WarSOC

When WarSOC runs your installation, or your own installation is connected to WarSOC, **Admin Page → Organization** shows organization administrators what was agreed and what is in use.

**Your plan.** The table lists what the plan includes and how much you use. At the limit, no more users, accounts, cloud accounts or enabled detection rules can be added. Everything else continues, and use above the plan appears on your statement. Log collection and detections never stop because of a limit. To change your plan, ask your WarSOC contact.

**What WarSOC sets.** Accounts are added, renamed and archived by WarSOC. A feature outside your plan, or one WarSOC keeps on or off for you, is locked on the **Feature toggles** page and says why. Some background job intervals have a shortest or longest value.

**Support access.** WarSOC staff can't open your portal on their own. They ask for access to one account with a reason, and you get a notification.

- **Approve** lets that person look for the time they asked for, four hours at most. They can only read: they can't change anything, ask Waryn or download files. Names of people, computers and addresses are replaced.
- **Deny** closes the request. One that isn't answered ends after 72 hours.
- **End access** stops an open session at once.
- In an emergency, two WarSOC staff members together can open a session without your approval. You are told at once and can end it.

The page keeps every request, who answered it, and how many pages and queries were read. Text you write yourself, such as case notes, can still contain a name that isn't replaced.

**Without internet access.** If your installation can't reach WarSOC, files are exchanged by hand on the same page: download the enrollment file once and send it to WarSOC, upload each configuration file you get, and send the usage file every month. The usage file holds daily totals, never security data.

## User Management

Account and organization administrators can open **User Management** from the **Admin** menu (gear icon) in the header. It shows the people of the account you are working in.

Use this page to:

- search and filter users
- create a user with a display name, email, and one or more available roles
- edit a user's details and roles
- reset a user's password and copy the temporary password
- delete a user after reviewing the confirmation details

- **Someone who already uses WarSOC** in another account is added with the same email. They keep their name and password, and their roles here are separate from their roles there.
- **People in several accounts.** Only an organization administrator can change their name or email, or reset their password. Removing them ends their access to this account only.
- **Organization administrators** can be edited, reset or deleted only by another one, in the default account. Everyone else sees those actions greyed out.

Share temporary passwords through an approved secure channel. Deleting a user who belongs to no other account cannot be undone from WarSOC.

## Role mapping

Organization administrators decide which identity-provider groups or roles give which WarSOC role on **Admin Page → Role mapping**.

- **Rules.** Each rule reads a claim your identity provider sends (for example `groups` from Entra ID or Okta, or `realm_access.roles` from Keycloak) and grants a portal role when the claim holds a value (**is**) or a value starting with it (**starts with**). Prefer immutable group IDs over group names. A user gets every role whose rule matches.
- **Accounts.** A rule grants its role in the accounts you pick, or in **Every account, also new ones**. A rule where you pick none covers the default account. A rule for **Organization administrator** always covers every account.
- **No match, no access.** A user that no rule matches cannot sign in; the message lists the claims their account sent so you know what to map.
- **Bootstrap mapping.** The rules at the top come from the installation configuration. They are read-only and always apply, so you can never lock every administrator out.
- **Preview.** Paste a sample token's claims to see which roles they would get in which account before you save.
- **When it applies.** Changes apply at each user's next sign-in or session refresh. Select **Sign everyone else out now** to apply them at once. Personal API tokens follow their owner's current roles: removing the rule that granted them cuts the token's access immediately.
- Your account dialog (user menu → Settings) shows each of your roles and the value that granted it.

## Provisioning from your identity provider (SCIM)

Organization administrators can let Entra ID, Okta or another SCIM 2.0 identity provider create, update and remove WarSOC users and groups on **Admin Page → Provisioning**.

1. Enter a name and choose **Issue token**. Copy the secret now: it is shown only once.
2. In your identity provider's provisioning settings, enter the **Tenant URL** shown on the page and the secret token, then test the connection.
3. Assign users and groups to the WarSOC application in your identity provider.
4. On **Role mapping**, add rules on `scim.groupExternalIds` (your identity provider's group ID, recommended), `scim.groupNames` (group name) or `scim.groups`, and preview a provisioned user's email to check the roles.

- **Deactivating or deleting a user** in your identity provider signs them out of WarSOC at once and blocks their API tokens.
- **Removing a user from a group** drops the roles that group granted at their next session refresh.
- **Revoke a token** on the same page if it leaks; the identity provider using it is refused immediately. Every token and provisioning change appears under **Recent provisioning changes**.
- **Read-only Users page.** When your installation uses the identity provider as its user directory, **User Management** lists the provisioned users and their roles read-only; add, change and remove users in the identity provider.
- The **SCIM provisioning** feature toggle turns the endpoints off entirely.

## Understand common roles

- **Reader** (`WarSOCRead`) provides access to Home and retained WarSOC data.
- **Account administrator** (`OrganizationAdmin`) manages the users, data platforms and integrations of an account.
- **Organization administrator** (`PlatformAdmin`) opens every account and manages what they share. See [Accounts](#accounts).
- **Data Engineer** (`DataEngineer`) designs, deploys and rolls back Data Studio pipelines. No other role can change pipelines, and no second approval is needed. Readers and administrators see pipelines and their health read-only.
- **Security Approver** (`SECURITY_APPROVAL`) will sign off project security approvals. It grants no edit rights on projects or components, and administrators don't get it automatically. See [Projects and Components](24-Projects%20and%20Components.md).
- **DevOps Manager** (`DEVOPS_MANAGER`) creates the Quality Gates pull requests are checked against, assigns them to projects, and manages CI tokens and connections. Account and organization administrators can do the same. See [Quality Gates and CI](25-Quality%20Gates%20and%20CI.md).
- **Detection Engineer** (`DETECTION_ENGINEER`) writes, previews, saves and enables detection rules. Everyone else, administrators included, sees rules read-only. See [Detection Rules](26-Detection%20Rules.md).

A user can have more than one role, and different roles in each account. Role mapping rules use the names in brackets. Account administrators can assign every role except **Organization administrator**; only organization administrators can assign that one, and only in the default account.

## Waryn activity

Account and organization administrators can review what the Waryn assistant did in the account they are working in. Select **Waryn Activity** in the **Admin** menu to see every tool call: who asked, which tool ran, on which dashboard, whether data masking was on, and whether the call succeeded. Filter by period (up to 90 days), user or tool. Entries are kept for 90 days.

Pay attention to calls with masking **Off**: those sent unmasked dashboard data to the AI provider.
 
## Personal API tokens and Headless MCP

Users can generate personal API tokens (`wsk_...`) by selecting **API Tokens** in the user menu. API tokens authenticate external AI coding tools and desktop assistants against your organization's WarSOC MCP server:

- Supports standard Model Context Protocol (MCP) tools for guided search, widget explanations, alert review, and case management.
- A token works in the account it was created in, with its owner's roles there.
- Every headless MCP tool call is recorded in **Waryn Activity** for full traceability and compliance.
- **Connecting a client.** The **API Tokens** dialog shows the ready-to-copy setup for Claude Code and Claude Desktop, pre-filled with your organization's MCP URL and newly issued token. Other MCP clients connect over Streamable HTTP using the URL shown in the dialog and an `Authorization: Bearer` header.
- Tokens can be set to expire in 7, 30, 90, 180, or 365 days, and can be revoked at any time.

## Searchable data catalog

Search, Alerts, and Waryn can query every connected security data source that records timestamps. WarSOC checks for newly onboarded sources and fields every 15 minutes, making new telemetry searchable without requiring a platform upgrade.

- **Control access at the source.** Any telemetry source connected to your organization becomes searchable to users with WarSOC read access. Restrict staging or non-security datasets before onboarding them, or use **Feature toggles** to turn specific data sources off in the portal.
- **Resilience during source maintenance.** If an upstream telemetry store is temporarily unreachable during a catalog check, WarSOC preserves the last known catalog so saved searches and scheduled alerts continue operating cleanly.

## Integrations

Connecting and testing a cloud account, managing enterprise ticketing & ITSM connections (Jira Cloud, ServiceNow, GitLab Issues, GitHub Issues), or activating and deactivating an integration source, requires an account or organization administrator. See [Integrations](08-Cloud%20Accounts.md) for the cloud access breakdown.

Ticketing connections are configured under **Integrations → Ticketing & ITSM Systems**. Live API credentials (API token, personal access token, or basic auth) are securely validated against upstream provider endpoints. Once connected, analysts can dispatch alerts, cases, notebooks, and Marschall response actions directly into engineering or ITSM workflows.

A cloud account connection's provider, account, and scope cannot be edited after creation. If a connection was set up with the wrong account or scope, remove it from the connection's detail page and create a new connection with the correct details.

## Workload identity

AWS, Microsoft Entra ID and Google Cloud can trust WarSOC itself as an identity provider, so a cloud connection needs no stored secret (see [Values for workload identity](08-Cloud%20Accounts.md#values-for-workload-identity)). Organization administrators check this on **Admin Page → Workload identity**:

- **Issuer URL** and **Signing key** show what the clouds trust. Each connection gets its own subject; the private key never leaves your installation. When the page says **The issuer is off**, federated connections can't be created; ask whoever runs your installation to set the issuer URL.
- **Check public issuer** fetches the discovery document and the key set from the issuer URL the way a cloud would, and says whether both are reachable and name this issuer.
- **Publish the documents yourself** applies when WarSOC runs on premises without inbound access: set the issuer URL to a public HTTPS location you control, such as a public bucket, and upload both files there as `application/json`. Upload them again whenever the signing key changes.

Changing the issuer URL breaks every federated connection that trusts the old one: each cloud must be told the new URL.

## Collectors (Streaming Layer)

Account and organization administrators connect the account's Cribl Stream Leader or Logstash on **Data Studio → Streams → Collectors**, and issue the Logstash config fetcher's tokens there. A Cribl password or API secret is stored encrypted and never shown again; a fetcher token is shown once. Data engineers then create and apply streams on those collectors. See [Streaming Layer](31-Streaming%20Layer.md).

## Data Platforms

On **Admin → Data Platforms**, account and organization administrators connect the account's own analytics platform. That is either a Databricks workspace (its URL, a SQL warehouse, the catalog that holds the WarSOC tables, and a service principal's client ID and secret or an access token) or a PostgreSQL database (host, database, user, password and TLS mode). The secret or password is stored encrypted and never shown again.

- **Test** signs in, finds the warehouse, runs a query and checks the catalog, and shows each check.
- **Use for dashboards** makes the platform the one dashboards, search and alerts read (the **Query store**). It is only possible after a passing test.
- **Run pipelines here** makes it the platform Data Studio deploys pipelines to (**Runs pipelines**), without changing what dashboards read. Use it to let pipelines fill a new platform before you switch dashboards to it. Without it, the query store runs pipelines. Pipelines already deployed keep running, and are checked and stopped, where they were deployed.
- Changing the platform's address, catalog or secret stops using it for dashboards and pipelines until you select them again.
- **Setup mode.** Pipelines read your buckets with the role of the cloud account they were discovered in (Cloud Accounts page). *Manual* means WarSOC only checks what pipelines need and shows the commands; *Auto* lets WarSOC register that role in your data platform and create schemas, storage locations and secret scopes itself. In both modes you add, once per role, the trust statement Data Studio shows: WarSOC never changes your cloud permissions.

- **PostgreSQL.** Dashboards read the tables your own pipelines write to the database; WarSOC only reads. It needs a few query functions in a `warsoc_sql` schema: in *Auto* mode **Test** installs them, in *Manual* mode the failed check shows the SQL to run (with **Copy SQL**). Dashboards, search, alerts, the Security Overview and Data Studio previews all read it. Pipelines run on your own Vector, which reads your buckets and writes the database: in *Auto* mode, issue a runtime token in the platform's Vector section and start Vector with the bootstrap file shown there (it picks up every deploy by itself); in *Manual* mode, download the configuration after each deploy. Set `WARSOC_POSTGRES_URL` on the Vector host to a database role that may insert into the pipeline tables. If you run Spark, choose **Spark Connect** as the pipeline runtime and enter your cluster's `sc://host:port`: WarSOC starts a run every 5 minutes, and your cluster reads the buckets and writes the database (it needs the PostgreSQL password in its `WARSOC_POSTGRES_PW` environment variable; setup shows the rest).

- **Managed by WarSOC.** If WarSOC runs the platform of an account, it is listed here, already used for dashboards and pipelines. You can test it, but not change it, and its address and credentials aren't shown. You can still connect a platform of your own; ask your WarSOC contact before you move an account.

### What each pipeline runtime runs

Not every runtime runs every part of a pipeline. Data Studio marks a step it can't run with an error before you deploy, so choose the runtime that fits your sources:

| | Databricks | PostgreSQL with Vector | PostgreSQL with Spark Connect |
|---|---|---|---|
| File layouts | One record per line, JSON array, CSV, Parquet, Avro | One record per line | One record per line, JSON array, Parquet |
| Compression | gzip, bzip2, zstd, snappy | gzip, zstd | gzip, bzip2 |
| Streams | Kinesis, Kafka, Event Hubs, Pub/Sub | SQS, Kafka, Event Hubs, Pub/Sub | Kafka, Event Hubs |
| HTTP API inputs | No | Yes | No |
| Parse, Validate, Derive, Filter, Map to table, Union, Route, Lookup | Yes | Yes | Yes |
| Dedupe | No | Yes | Yes |
| WarSOC table inputs, Join, Aggregate, Keep top, Select fields | Yes | No | Yes, in pipelines that read WarSOC tables |
| Union that removes duplicates | Yes | No | Yes, in pipelines that read WarSOC tables |
| Outputs that replace the table with the newest batch | Yes | No | No |
| Splunk HEC outputs | Yes | No | No |

On Databricks, Join, Aggregate, Keep top and a union that removes duplicates also work in a pipeline that reads files, if its output replaces the table with the newest batch. On Spark they work only in pipelines that start from WarSOC tables, and each run replaces the table in one step.

The **Dataset: …** sample templates read CSV exports and replace their tables on each run, so they need Databricks.

### Move dashboards to your platform

Switch in two stages, so your dashboards never go empty:

1. Connect the platform, **Test** it, and select **Run pipelines here**. Dashboards keep reading what they read today.
2. Build and deploy the pipelines that fill the tables your dashboards use (Data Studio's **Dataset: …** templates load WarSOC's sample datasets, and its **Dataset views: …** templates rebuild their views). Wait until each pipeline's status shows a successful run.
3. Select **Use for dashboards**. From then on dashboards, search, alerts and the Security Overview read only that platform: a table no pipeline has published shows as empty or as an error on the widgets that read it.

To go back, select **Stop using for dashboards** (dashboards return to WarSOC's built-in data) or **Use for dashboards** on another platform. Pipelines keep running where they were deployed.

See [Data Studio](22-Data%20Studio.md) for building pipelines on the platform.

## Content packs

Dashboards and other product content ship as **content packs**: versioned bundles you can install, upgrade, uninstall and export. Organization administrators manage them on **Admin Page → Content packs**.

- **Find a pack.** The **Domains** column says which security areas a pack belongs to (Cloud, SAP, Identity, Detection…) and **Covers** says what it covers: providers, products, use cases and kinds of content. Type in the filter box (for example `aws`, `okta`, `dlp` or `dashboards`) or select a domain chip to narrow the list; selecting a domain or tag in a row does the same. When you create a pack, or in a pack of your own, fill in **Domains** and **Covers** as comma-separated words.
- **Install or upgrade.** Select **Install** (or **Upgrade** when a newer version is available). WarSOC first shows what will change: which dashboards are created, updated or removed. Nothing changes until you select **Apply**.
- **Default packs are read-only.** Select **View** to browse what a pack contains: its data formats, data model, pipelines, dashboards, detection rules, alerts and knowledge-base articles.
- **Customize a pack to change it.** Select **Customize**: the pack becomes yours (marked *Customized*), its dashboards and other content keep working as before, and **Edit** lets you change any of its objects. WarSOC checks every change the way it checks a pack install and refuses one that would break the dashboard or object. New WarSOC versions of a customized pack are not installed over your changes. **Discard changes** puts the WarSOC version back after showing which objects change.
- **New versions.** **Check for updates** looks for newer WarSOC versions of your packs (WarSOC also checks every few hours). A default pack shows **Update to** a version: WarSOC shows what changes, and the new version's release notes when the pack has them, before you apply it. To let default packs update themselves, set **Content Pack Automatic Updates** to `true` on **Admin Page → Settings**; customized packs are never updated on their own.
- **Merge a new version into a customized pack.** When WarSOC publishes a newer version of a pack you customized, the pack shows **Merge**. The merge review shows the new version's release notes and lists every object the new version changes and what changes in it. Changes that don't touch what you changed are applied for you. Where the new version and you changed the same setting, choose **Keep mine**, **Take theirs** or **Edit** to write the value yourself. **Merge** applies everything at once, after WarSOC checks that every merged dashboard and object is valid; your changes outside the conflicts are kept.
- **Add your team's work to a pack.** On Search, Investigation Notebooks, Alerts and Data Studio, the package icon (**Add to content pack**) copies a saved search, notebook, alert rule, pipeline or table of your organization into a customized or custom pack: as a library query, a notebook template, an alert template, a pipeline template or a data model table. The same button in Detection Rules, on Threat Hunts and on Quality Gates adds a detection rule you wrote or imported (it ships disabled, without your exceptions), a threat hunt (as a notebook template with its queries) or a Quality Gate. WarSOC checks the queries against your data first. In the pack editor, **Open in Search**, **Start a notebook**, **Create an alert**, **Create a pipeline** and **Open dashboard** take you to where each object is used.
- **Create your own packs.** **New pack** creates an empty pack (its ID starts with `custom-`) for your team's runbooks, dashboards and other content. Add objects in its editor, set its version, and **Export** it to move it to another WarSOC installation. A new **DetectionRule** or **DetectionFieldMap** object starts from an example to edit; a detection rule you add appears in Detection Rules (disabled, like every pack rule) with **Open in Detection Rules**, and a field map teaches the rule importer how one of your log types maps onto WarSOC's tables.
- **Uninstall** removes every object of the pack, including your changes to a customized or custom pack (export it first to keep a copy). A pack that another installed pack needs cannot be uninstalled until that pack is removed. WarSOC does not bring an uninstalled pack back on its own; install it again from the list when you want it.
- **Upload** installs a pack file (`.warsocpack`) from your organization or a partner. **Export** downloads an installed pack, including your changes, to move it to another WarSOC installation.
- **Signed packs only.** An uploaded pack installs only when it is signed by a key your installation trusts: the WarSOC release key, your own installation's key, or a key you added under **Signing and trusted keys**. A pack changed after it was signed is refused.
- **Moving content between installations.** Export the pack on the source installation and send its file. On the target, compare the source installation's key fingerprint with its administrator through another channel (a call, not the same email), then select **Trust key** with the source's public key and upload the pack. **Revoke** a key to stop accepting new packs from it; packs already installed stay.
- **Where the default packs come from.** WarSOC's default packs are published as releases of the WarSOC content repository. Each WarSOC version brings the packs it was built with, so a new installation works without internet access. The **Available** column also shows **Latest release** when a newer version of a pack has been published; WarSOC checks for releases every few hours.
- **Recent content pack changes** lists who installed, upgraded or removed which pack and when.

## Community boards

**Admin Page → Community boards** fills the community board gallery of [My Dashboards](04-My%20Dashboards.md) from the GitHub repository your installation is set up with. Select **Sync community boards** to fetch the board templates again: every widget is checked as if a person had written it, boards that fail are listed with the reason, and the gallery is replaced with the boards that passed.

## Feature toggles

Organization administrators can turn any feature, domain, SAP module or dashboard on or off on **Admin Page → Feature toggles**. A feature that isn't in your plan, or that WarSOC sets for you, is locked ([Your organization and WarSOC](#your-organization-and-warsoc)).

- **Scope.** Choose **All accounts (defaults)** to change the default for every account, or the account you are working in to override the default for it only. **Inherit** removes an account's own value so the default applies again.
- **Domains turn off everything in them.** Turning off a domain (for example *SAP*) hides all of its modules and dashboards from navigation, the dashboard switcher, the assistant and the MCP tools; opening one of its pages shows *not found*. Turning it back on restores everything. Turning off one SAP module hides only that module.
- **Dependencies.** Some features need others: Alerts needs Search, and Agentic triage needs Alerts and the Waryn assistant. Before you save, WarSOC lists what else turns off with your change. A feature that is on but blocked by another one says which.
- **Data sources** (DNS, WAF, load balancer, …) hide the dashboards, widgets and Search tables that read that data.
- **Integration catalog** turns off the catalog on the Integrations page (the cloud-account table stays when *Cloud onboarding* is on). Uninstalling a domain or SAP module content pack removes its integrations from the catalog.
- **Inventory** (`category.inventory`) turns off the whole Inventory menu. Within it, **Projects** (`feature.projects`) also covers the Inventory Map, **Components** (`feature.components`) needs Projects, and **Security approvals** (`feature.security-approvals`) needs Projects. **Architecture discovery** (`feature.architecture-discovery`, under Projects) turns off AI discovery on project documents; documents stay. Document uploads also need file storage: without `OBJECT_STORE_BUCKET` the Documents tab says file storage is not configured.
- **Detections** (`category.detections`) turns off Detection Rules and Security Goals. Within it, **Detection rules** (`feature.detection-rules`) covers the rules themselves, **Near-real-time detections** (`feature.detection-nrt`, needs Data Studio) runs rules inside your pipelines, **Posture findings** (`feature.posture-findings`) the findings of posture rules, **Security Goals** (`feature.detection-intents`, needs Waryn) the goal library and the goals in progress, and **Detection content import** (`feature.detection-import`) the importer for public rule repositories and uploads.
- **Threat Detection** (`dashboard.threat-detection`) is off by default: the Detections Queue and the Threat Incidents dashboard show the same detections. Turn it on to bring the dashboard back.
- **DevSecOps** (`category.devsecops`) turns off the DevSecOps menu. Within it, **Quality Gates** (`feature.quality-gates`) needs Projects, and **CI integrations** (`feature.ci-integrations`) needs Quality Gates; turning CI integrations off makes pipelines' evaluation calls answer 404, so their quality gate step follows its on-error setting. See [Quality Gates and CI](25-Quality%20Gates%20and%20CI.md).
- **Streaming Layer** (`feature.streaming-layer`) needs Data Studio. Turning it off hides **Data Studio → Streams** and Waryn's stream tools, and makes the Logstash config fetchers' calls answer 404, so they keep their current files. Streams keep running on your collectors and landed events stay in their buckets. See [Streaming Layer](31-Streaming%20Layer.md).
- **Harbor** (`feature.harbor`) needs Data Studio. Turning it off hides **Data Studio → Harbor**, a project's **Data** tab, the component page's **Data locations** and Waryn's location tools, and stops new suggestions. Pipelines that read a location keep running and keep the address they were deployed with. See [Harbor](40-Harbor.md).
- **Ticketing & ITSM** (`feature.ticketing`) controls ticketing connections and external ticket creation modals across Alerts, Cases, Notebooks, and Marschall actions.
- Changes apply within seconds, without a restart. **Recent toggle changes** shows who changed which toggle, for which scope, from what to what.

Administration pages themselves can never be turned off.

After changing a feature, verify the experience as a user who has the intended role. A feature toggle and a role can both be required, so enabling a feature does not automatically grant every user access.

## Background jobs

**Admin Page → Settings → Background jobs** sets how often WarSOC works on its own, with nobody signed in:

- **Alert Rules: Minimum Interval** is the shortest time between two checks of any alert rule. A rule set to check every 15 minutes waits for this interval when it is longer. Each rule shows its **Next check** on the Alert Rules page.
- **Inventory Watch Interval** is how often new Critical and High detections, Threat Intel matches and open cases are matched to components, and their owners notified.
- **Security Approvals Drift Check Interval** is how often approved projects are checked against their gates again.
- **Data Studio Maintenance Interval** is how often expired samples are removed and failed pipeline runs are reported.
- **Search Catalog Refresh Cadence** is how often new warehouse tables become searchable.
- **Streaming Layer Status Interval** is how often stream health, event counts and landed data are read from your collectors and landing buckets. It doesn't start your warehouse.
- **Detection Rules: Pipeline Hit Ingest Interval** is how often the hits that near-real-time detection rules wrote in your pipelines are read and become alerts in the Detections Queue.
- **Content Pack Update Check Interval** is how often WarSOC looks for newer versions of your content packs. It doesn't start your warehouse.

Enter a duration such as `15m`, `1h` or `6h`, from one minute to 24 hours. Each job shows when it last ran, and **Run now** starts it at once, for example after you fix a connection; the last run updates when it finishes. If a job stops running for twice its interval, organization administrators get a notification. Changes apply within a minute, without a restart. Each run can start your Data Platform's warehouse, which then bills until it stops again, so longer intervals cost less; alerts, notifications and drift are found later in exchange.

## Safe administration practices

1. Make one focused change at a time.
2. Review names, scope, roles, and feature state before saving.
3. Verify the result from the affected user's perspective.
4. Avoid changing shared dashboards during an active investigation without notifying users.
5. Keep a separate record of approvals required by your organization.

For common access and loading issues, see [Troubleshooting](10-Troubleshooting.md).
