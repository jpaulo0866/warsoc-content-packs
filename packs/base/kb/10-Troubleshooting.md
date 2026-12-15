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
