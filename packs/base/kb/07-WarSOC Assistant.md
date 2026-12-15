# Waryn

Waryn helps you navigate documentation, understand dashboard data, and manage personal AI Visualization boards through conversation.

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

## Protect sensitive data

Data masking is on by default. When the assistant can access dashboard data, the shield in its header indicates whether supported sensitive values are replaced with stable tokens before they reach the AI provider.

- A protected shield means masking is on.
- A crossed shield means masking is off and authorized raw values can be sent to the AI provider.
- A locked shield means live dashboard-data access is disabled by your organization's administrator.

Turn masking off only when the assistant must reason about exact values and your organization's policy allows it.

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

## Triage alerts, build notebooks, and draft reports

Beyond conversational Q&A, Waryn accelerates core security workflows across the portal:

- **Alert triage.** Select **Triage with Waryn** on an alert in [Alert Center → Detections Queue](06-Alerts.md#work-the-detections-queue) to review correlated context, confidence, and recommended investigative steps.
- **Investigation notebooks and Search.** Ask Waryn to translate plain-language questions into guarded [Search](05-Search.md) queries or draft hypothesis cells in **Investigation Notebooks**; you always review and run queries yourself.
- **Case and executive summaries.** Summarize complex incident timelines in **Cases** or generate board-ready posture narratives in [Govern → Executive Reports](21-Governance%20and%20Compliance.md).
- **Projects and components.** On a project or component page, ask what is open on it; anywhere, ask which component or project a host or address belongs to (see [Projects and Components](24-Projects%20and%20Components.md#ask-waryn-about-a-project)). When Waryn triages an alert on a business-critical project, it escalates instead of closing it and links the case to the components involved.
- **Data Studio pipelines.** In the pipeline editor, **Ask Waryn** explains a pipeline or a step and helps fix errors; data engineers can have Waryn change the draft or preview a step on the captured sample, then review and deploy it themselves (see [Data Studio](22-Data%20Studio.md#ask-waryn)).
- **External AI tools via MCP.** Connect authorized desktop assistants or coding tools using personal API tokens (`wsk_...`) from the user menu; every tool call respects your permissions and is logged in **Waryn Activity** (see [Admin Guide](09-Admin%20Guide.md#personal-api-tokens-and-headless-mcp)).

## Access and limitations

The assistant, live dashboard tools, and AI Visualization tools can be enabled independently. You may be able to search documentation even when dashboard-data access is unavailable.

Answers are based on the data and documentation the assistant can access. Verify important operational decisions in the source dashboard and follow your organization's incident-response procedures.
