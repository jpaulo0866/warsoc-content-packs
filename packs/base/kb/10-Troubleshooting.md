# Troubleshooting

Use these checks for common WarSOC problems. If the issue continues, record the page, approximate time, selected filters and range, and the exact message before contacting your administrator.

## I cannot sign in

- Confirm you are using the correct WarSOC URL.
- Complete sign-in in the same browser window.
- If access is denied, ask an administrator to confirm your account and roles.
- If the page reports that the session timed out, select **Login** to start a new session.
- If sign-in repeatedly returns to the login page, clear WarSOC site data or try a private browser window before reporting the problem.

## A navigation item is missing

Navigation depends on both your roles and your organization's enabled features.

- Ask an administrator whether the feature or dashboard is enabled.
- Open the user menu and **Settings** to review the roles shown for your account.
- Sign out and back in after a recent role change.

## A dashboard does not load

1. Refresh the page once.
2. Open another dashboard to determine whether the problem is isolated.
3. Remove filters, select all regions, and widen the time range.
4. Check whether the unavailable dashboard is still visible in navigation.
5. Report the dashboard name and displayed error to your administrator.

## A widget is empty

An empty widget often means that no data matches the current view.

- Clear restrictive filters.
- Select a wider time range.
- Return to all regions.
- Compare with another widget on the same dashboard.

Some widgets also depend on an optional data source. When that source is disabled, the widget may be hidden instead of showing an error.

## Dashboards are empty after switching to your data platform

When your organization's dashboards read your own data platform (Admin → Data Platforms, **Use for dashboards**), a widget only has data once a Data Studio pipeline has published the table it reads.

- Open **Data Studio** and check that the pipeline for that data shows a successful run. Tables are published after the first one.
- A widget that shows that a table does not exist reads a table no pipeline has published yet. It fills after that table's pipeline has run.
- If no pipeline fills the table yet, ask a data engineer to build one, or an administrator to select **Stop using for dashboards** until it exists, which returns dashboards to WarSOC's built-in data.
- If a pipeline step shows that your platform can't run it, see *What each pipeline runtime runs* in the [Admin Guide](09-Admin%20Guide.md).

For problems while building or deploying a pipeline, see the troubleshooting list in [Data Studio](22-Data%20Studio.md).

## A table cannot sort, filter, or pivot by a column

Only columns configured for that table can be used for those operations. Try another available column. If a required business field is missing, ask a dashboard administrator to update the dashboard configuration.

## CSV export fails

- Wait for the table to finish loading before exporting.
- Reduce the time range or filters if the request is unusually broad.
- Remember that one export contains at most 1,000 rows.
- Try again once; if it continues, report the dashboard and table name.

## The assistant does not appear

The assistant is controlled by an organization feature setting. Ask an administrator whether it is enabled.

If the assistant appears but shows a locked shield, documentation chat can still work while live dashboard-data access is disabled.

## The assistant cannot answer a dashboard question

- Open the relevant dashboard before asking.
- Confirm the widget has loaded successfully.
- State the widget or board name in the question.
- Check whether the shield indicates that dashboard-data access is locked.
- Try a smaller or more direct question.

The assistant cannot bypass your permissions or unavailable data sources.

## A board cannot be edited

Check the **Viewing** selector. Teammate boards show a **Read only** indicator and can be viewed but not renamed, rearranged, or changed. Switch back to **My dashboards** to edit your own boards.

## A custom widget query is rejected

The editor accepts only approved read-only queries and data fields.

- Open **Help** and use the listed aliases and field names.
- Keep the required time-range conditions.
- Review the highlighted query section and error message.
- Use **Generate with AI** or the repair action, then select **Run** again.
- Save only after the preview succeeds and shows the expected data.

## A cloud account connection fails

Open the connection and check which capability check failed — the failure is attributed to a specific stage.

- If **identity** fails, recheck the account, subscription, or project details you submitted, and the authentication values from the least-privilege setup step.
- If **target scope** fails, recheck the scope you granted access to and confirm it matches what you submitted during onboarding.
- If a later check fails (inventory, findings, or compliance), confirm every prerequisite listed in the least-privilege setup step was completed in your cloud provider's console.

Fix the underlying setup, then select **Retest connection**. If it continues to fail after your setup looks correct, report the connection name, provider, and the exact failure message to your administrator.

## An integration source cannot be activated or deactivated

Activating or deactivating an integration card on **Admin → Integrations** updates your organization's active source state and records an entry in the admin audit log.

- Selecting **Activate source** or **Deactivate source** requires **OrganizationAdmin** or **PlatformAdmin** access. Users with read-only roles can inspect integration mappings, schemas, and coverage, while activation controls remain disabled.
- A status of **Data available** means canonical records are present for that source, whereas **Connected** indicates a live cloud account onboarded by your organization. See [Integrations](08-Cloud%20Accounts.md#read-an-integrations-status).

## A Marschall action cannot be approved

Marschall enforces separation of duties on controlled containment runs:

- **Self-approval is blocked.** The user who requested the dry run or execution cannot approve their own request. Ask a second authorized responder or administrator to review and approve the run.
- **Dual control requires two distinct approvers.** On two-approver actions, the same user cannot approve twice.

## A Marschall Plan step shows no matching data

Marschall Plans resolve each step against the newest matching telemetry in your environment. If a step reports that no matching record is currently available, check whether the underlying domain or SAP content pack is enabled and widen your active time window if investigating older activity.

## A detection rule doesn't raise alerts

Open the rule in **Detection Engineering** and check, in order:

- **Status.** Only an **Enabled** rule runs. If you changed what an enabled rule finds (its query, kind, entity, schedule, look back or alert window), saving it stopped the rule: run a new backtest on the **Backtest** tab and select **Enable** again.
- **Runs tab.** Each run shows the window it read, its hits and any error. No runs at all means the rule hasn't been enabled long enough: the first run starts within a minute of enabling. A run reads data up to two minutes before it starts, so a very recent event is picked up by the next run.
- **Effective schedule.** Your administrator's **Alert Rules: Minimum Interval** (Admin Page → Settings → Background jobs) also applies to detection rules. When it is longer than the rule's schedule, **Run every** in the editor shows how often the rule really runs.
- **Where it runs.** On the **Where it runs** tab, a pipeline marked **Near real time** runs the rule as data arrives; its hits reach the Detections Queue on the **Detection Rules: Pipeline Hit Ingest Interval**, so they can arrive later than the events. A rule that counts over a window raises its alert only after the window ends and later data arrives. **On schedule** means the pipeline can't run the rule (the reason is shown) and the rule runs as a batch on its schedule instead. **Added within a minute** means WarSOC is still updating the pipeline.
- **Exceptions.** Under **Doesn't alert on**, an entity with an active exception raises no alert even though backtests still show it.
- **Data.** Run a **Preview** over the last 7 days. If it finds nothing, check in **Search** that the table has recent rows for the values the rule matches.

A rule marked **Degraded** failed three runs in a row; whoever enabled it was notified. Read the error on the **Runs** tab (often a table or column that changed), fix the rule or the data, and the next good run clears it. A run that found more than 500 hits keeps the first 500: narrow the rule or add an exception for a noisy entity.

A posture rule never raises alerts: its results are on **Alert Center → Findings**. A finding is only resolved by a complete run, so a failed run, a cut-short run or a table without data leaves findings open.

See [Detection Engineering](26-Detection%20Engineering.md).

## A Security Intent doesn't start or stops

- **Security Intents** needs detection rules and Waryn enabled for your organization. Everyone who can read detections can open intents; only detection engineers can start one, answer its questions and create a draft rule from it.
- If the intent is marked **Needs data**, none of your data records the activity yet. **What's missing** lists the events and fields it needs and the integrations or Data Studio sources that could supply them. Select **Reopen** once the data arrives.
- While Waryn is writing, identifying values can appear masked (for example `user:1a2b3c4d`). The saved conversation, shown once the turn ends, has the real values.
- A draft can be valid and still catch the wrong thing. Read its preview and the **Changes since revision** view, and ask Waryn for a fix before you select **Create draft rule**. The draft rule still needs a backtest before you can enable it.

## A pull request gets no Quality Gate result, or the wrong one

- **The step can't authenticate.** Check that the pipeline's `WARSOC_CI_TOKEN` secret holds a token from **DevSecOps → CI Integrations → Tokens** that hasn't been revoked, and that the token's repository patterns (for example `github.com/acme/*`) include this repository.
- **"No component is bound to this repository".** Add a **Source repository** binding to the component the repository builds. Whether such a pull request passes with a warning or fails is chosen on the **Settings** tab.
- **Findings show as zero with a warning.** WarSOC has no findings data for repository bindings. A component bound only to its repository has its findings counted as zero, and the comment says so. Add a host, cloud resource or other binding WarSOC can check to the component.
- **Only Critical and High findings count.** Gates can't count Medium or Low findings.
- **The check passed but merging wasn't blocked.** WarSOC can't block a merge itself. Require the quality gate job, or the `warsoc/quality-gate` status, in branch protection, and turn on **enforce** in the step (unless the gate has **Enforcement required**).
- **WarSOC couldn't be reached.** The step's **on-error** option decides whether the job then fails or passes.

Open **DevSecOps → Evaluations** to see what WarSOC answered for a pull request. See [Quality Gates and CI](25-Quality%20Gates%20and%20CI.md).

## A Security Approval can't be granted, or a project shows Drifted

- **A gate shows Unknown (?).** WarSOC can't check that component: it has no bindings, its binding types have no data source (repositories, Kubernetes workloads and cloud identities for both gates; Azure, Google Cloud, domain, container image and application bindings for logging), or a check failed. Add a host, IP address, cloud account or resource binding, or ask a security approver to accept the risk. A project can only be approved when every gate passes or is accepted.
- **Approve is refused.** WarSOC evaluates every gate again when you approve; a finding that appeared since the request blocks it. You also can't approve a request you made yourself.
- **The project is Drifted.** A component was added or removed, a binding changed, a new finding appeared, logging stopped, or an accepted risk expired. Drift never removes the approval; a security approver reviews the project and approves again or revokes. The regular check runs every hour by default; your administrator can change it under **Security Approvals Drift Check Interval**.
- **Approvers get no notification.** Notifications reach approvers listed with the role in WarSOC's user directory. If your organization grants the role through identity-provider rules, approvers should check **Inventory → Security Approvals**.

See [Projects and Components](24-Projects%20and%20Components.md#security-approvals).

## Documents can't be uploaded

When a project's **Documents** tab says that file storage is not configured, this WarSOC installation has no file storage, so documents, AI architecture discovery and file uploads to **Import rules** are off. Ask your administrator to turn on file storage. Detection rules can still be imported from a Git repository.

## An external MCP client cannot connect

- Open **API Tokens** from the user menu and verify the token has not expired or been revoked.
- Confirm your account still holds the WarSOC roles required for the tools you are calling; role changes apply immediately to personal API tokens.
- Copy the exact server URL and `Authorization: Bearer` header format from the **API Tokens** dialog.

## Integrations is missing from navigation

Viewing Integrations requires a **WarSOCRead**, **OrganizationAdmin**, or **PlatformAdmin** role, and your organization must have the feature enabled. Ask an administrator to confirm both.

## Resource Center does not load

Refresh **Resource Center** and select another guide. If all guides fail, the documentation service may be temporarily unavailable. Waryn may also be unable to search guides until it is restored.

## What to include in a support request

- your WarSOC environment and company
- the page, dashboard, board, or widget name
- the approximate time and your selected time range
- active filters and region
- the exact error text
- whether the problem is repeatable after a refresh

Do not include passwords, access tokens, or sensitive raw security data in the request.
