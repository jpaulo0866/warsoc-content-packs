# Waryn

Waryn is WarSOC's assistant. Ask it how the portal works, what a dashboard or alert means, which project a host belongs to, or how to write a detection; depending on your role it can also build your boards, open cases and notebooks, help with Data Studio pipelines and draft detection rules. It works only with what you are allowed to see, and every tool call it makes is recorded in **Waryn Activity**.

## Open the assistant

Select **Ask me anything** in the top bar to open Waryn. The panel opens along the right edge of the screen; drag its left edge (or use the arrow keys while it is focused) to resize it. Select the button again to close the panel without losing your current conversation.

The same conversation remains available as you navigate between WarSOC pages.

## Ask useful questions

On any page, try questions such as:

- “How do I filter a dashboard?”
- “What can I do in My Dashboards?”
- “Where can an administrator manage users?”

While viewing a dashboard, try:

- “Summarize this dashboard for the selected period.”
- “Which category has the highest count?”
- “Compare the current KPI with the previous period.”
- “Show the details behind this widget.”
- “Add this widget to my incident review dashboard.”

## Explain a widget or the Home page

Every dashboard widget has a sparkle button in its header. On KPI tiles, it appears when you point at the tile. Select it to have Waryn explain that widget. You get what it shows, how to read it, what its current numbers mean, and why they matter. The panel opens and sends the question for you.

On **Home** and **Security Overview**, select **Explain with Waryn** to get an explanation of the risk trend and figures on screen, with suggested next steps.

Some widgets withhold row-level labels, such as user or host names, from the assistant to protect sensitive data. Waryn can still describe totals and timing for those widgets.

The assistant knows which dashboard you are viewing and receives its active time range, filters, region, and current board as context. It fetches authorized data only when needed.

## Follow tool progress

When the assistant searches documentation, reads dashboard data, or changes a board, progress appears below its response. A navigation button may appear after a relevant action so you can open the affected dashboard or board.

If a tool fails, the assistant shows the failure without applying a partial change. You can adjust the request and try again.

Waryn takes a limited number of steps in one reply, and more on a Security Intent, where it reads the data, records facts, drafts and previews in one go. When it reaches the limit it says so: send **continue** and it picks up from what it already found.

## Protect sensitive data

Data masking is on by default. When the assistant can access dashboard data, the shield in its header indicates whether supported sensitive values are replaced with stable tokens before they reach the AI provider.

- A protected shield means masking is on.
- A crossed shield means masking is off and authorized raw values can be sent to the AI provider.
- A locked shield means live dashboard-data access is disabled by your organization's administrator.

Turn masking off only when the assistant must reason about exact values and your organization's policy allows it.

With masking on, Waryn also sees users, hosts and accounts in alerts, SAP detections and connections as tokens such as `user:1a2b3c4d`, and you see the same tokens in its answers. You can keep asking about one ("tell me more about the first user"): Waryn uses the token, and WarSOC looks up the real value for that question without showing it to the model.

## Manage the conversation

- Press **Enter** to send and **Shift+Enter** to add a new line.
- Use the up and down arrow keys at the first or last line to recall earlier questions.
- Use the stop control to cancel a response that is still streaming.
- Select **Clear** to end the current thread and start a new conversation.

Clearing a conversation does not delete dashboards or widgets created during the conversation.

## Work with My Dashboards

The assistant can list, create, rename, and delete your boards; add or remove existing dashboard widgets; and create or edit custom generated widgets when those capabilities are enabled.

Be specific about the target board when you have more than one. The assistant will use the board currently on screen when that context is unambiguous.

See [My Dashboards](04-My%20Dashboards.md) for direct board and widget controls.

## What Waryn can do for you

What Waryn can reach depends on your roles and on the features your organization has turned on. It always works with your permissions, never more.

| You are | Waryn can |
|---|---|
| Anyone signed in | Search these guides and explain how WarSOC works. |
| Analyst (dashboard access) | List and explain alerts in the Detections Queue and propose a status change; read and explain dashboard widgets; list, create and change your AI Visualization boards; draft Search queries; list cases and propose new ones; propose investigation notebooks and add cells to them. |
| Analyst (also) | Look up an indicator in your Threat Intel feeds, show ATT&CK coverage for a tactic or technique, read your threat hunts; list Marschall actions, plans and runs, and propose a dry run of an action on the alert or case you have open; read the latest briefing, the Security Overview and the executive report figures. |
| Anyone who reads integrations, cloud accounts or Data Studio | Ask why there is no data: which integrations are stale or empty, what discovery found in a cloud account, and whether a pipeline is deployed, drifted or failing. |
| Quality Gates reader | List gates, say which gate a project uses, and explain the latest CI evaluations of a repository or project. |
| Inventory reader | List projects, explain a component, show a project's or component's open detections, findings and approvals, show connection telemetry, and say which project or component a host, address or ARN belongs to. |
| Security approver | List the approvals waiting for you and propose an approval, a rejection, a revocation or a risk acceptance (see below). |
| Detection reader | List detection rules and explain one: what it looks for, where it runs, its last runs and alerts. |
| Detection engineer | Build a rule with you for a **Security Goal**: ask questions, look at the columns and values in your tables, draft the rule and preview it (see [Security Goals](41-Security%20Goals.md)). |
| Data Studio reader | List pipelines and streams, explain a pipeline, a step or a stream, and describe known source formats. |
| Data engineer | Draft a pipeline, change the draft on screen, and preview a step on the captured sample. Deploying stays with you. |

Waryn knows the page you are on. On a dashboard it gets the time range, filters, region and the widget you asked about; in the pipeline editor, the pipeline and step; on an alert, case, project, component, detection rule, Security Goal or stream page, that record; on **Security Approvals**, the queue. Elsewhere, name what you mean.

## What Waryn does by itself, and what you confirm

- **Done directly, at your request:** creating and renaming your own boards, pinning and generating widgets on them, and adding a cell to a notebook you started. A notebook cell runs its query and writes a takeaway, as if you had added it yourself.
- **Shown on a card for you to confirm:** opening a case, adding a note to it or changing its status, starting a notebook, deleting a board, changing an alert's status, creating an alert rule, accepting, resolving or reopening a posture finding, starting a Marschall dry run. Waryn checks the request and shows a card with what it will do; nothing happens until you press its button. A card can be used once and expires after 10 minutes.
- **Drafted, never applied:** Search queries, pipeline drafts and detection rules. A draft pipeline is deployed by a data engineer; a drafted rule becomes a rule only when you select **Create draft rule**, and you still backtest and enable it yourself.
- **Proposed, then confirmed by you:** approval decisions and risk acceptances. Waryn checks the request and shows a confirmation card; nothing happens until you select **Confirm** on the card. A card can be used once and expires after 10 minutes.
- **Never:** Waryn never approves, enables or deploys anything on its own, never changes manual links between data and components, and never sees another person's notebooks or boards unless they are shared with you.

## Triage, investigate and report with Waryn

- **Alert triage.** Select **Triage with Waryn** on an alert in [Alert Center → Detections Queue](06-Alerts.md#work-the-detections-queue) to review correlated context, confidence, and recommended investigative steps. For alert rule breaches, Waryn's pre-investigation verdict appears on the notification (see [Check Notifications](06-Alerts.md#check-notifications)). When Waryn triages an alert on a business-critical project, it escalates instead of closing it and links the case to the components involved.
- **Investigation notebooks and Search.** Ask Waryn to turn a plain-language question into a guarded [Search](05-Search.md) query and run it: with masking on you get counts and summaries, with masking off the matching rows too, and a link that opens the query on the Search page. It can also start an **Investigation Notebook** and add cells to it.
- **Case and executive summaries.** Select **Summarize with Waryn** on a case for a hand-off summary, or generate board-ready narratives in [Govern → Executive Reports](21-Governance%20and%20Compliance.md).
- **Connections.** Ask what is connected to a host, address, user or account: Waryn lists its detections, the rules and techniques that fired, the cases that mention it, your notebooks about it and the components it belongs to.
- **Projects and components.** On a project or component page, ask what is open on it; anywhere, ask which component or project a host or address belongs to (see [Projects and Components](24-Projects%20and%20Components.md#ask-waryn-about-a-project)).
- **Detection rules.** Ask what a rule detects or why it fired. Ask Waryn to write a rule anywhere and it offers **Start the Security Goal**, which opens a new goal with your words; or select **Start a goal** or **Detect this next time** on an alert, a case, a hunt, an ATT&CK technique or a Search result to have Waryn help you write a new rule (see [Security Goals](41-Security%20Goals.md)).
- **Data Studio pipelines and streams.** In the pipeline editor, **Ask Waryn** explains a pipeline or a step and helps fix errors (see [Data Studio](22-Data%20Studio.md#ask-waryn)); ask about a stream to see where its events land and which pipelines read them.

## Use WarSOC from other AI tools (MCP)

Desktop assistants and coding tools that speak the Model Context Protocol can use WarSOC with a personal API token (`wsk_...`) from your user menu (see [Admin Guide](09-Admin%20Guide.md#personal-api-tokens-and-headless-mcp)). They get these tools, each limited to what your token's account may see:

| Tool | What it does |
|---|---|
| `search` | Runs a Search query. |
| `explain_widget` | Explains a dashboard widget and its current data. |
| `list_alerts` | Lists your organization's alert rules and their state. |
| `list_cases`, `create_case` | Lists cases and opens a new one. |
| `list_detection_rules`, `explain_detection_rule` | Lists and explains detection rules. |
| `get_project_security`, `attribute_value` | Shows a project's security state and which component a value belongs to. |
| Waryn's read tools | Detections Queue, Connections, cases, findings, alert rules, SAP Command Center, Threat Intel, ATT&CK, hunts, Marschall, Quality Gates, integrations, cloud discovery, pipeline status and governance: the same answers Waryn gives you, without masking. |

Tools that change something (status changes, notes, dry runs, alert rules), approval and Security Goal tools are never available over MCP: those decisions stay in the portal. Every MCP call is recorded in **Waryn Activity**.

## Access and limitations

The assistant, live dashboard tools, and AI Visualization tools can be enabled independently. You may be able to search documentation even when dashboard-data access is unavailable.

IP addresses, email addresses and keys you type into the chat are removed before Waryn sees them, so Waryn can't act on them: open the alert, case or record that holds the value and ask from there, or make the change on the page yourself.

Answers are based on the data and documentation the assistant can access. Verify important operational decisions in the source dashboard and follow your organization's incident-response procedures.
