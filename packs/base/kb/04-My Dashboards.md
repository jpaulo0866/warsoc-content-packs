# My Dashboards

My Dashboards (AI Visualizations) are personal dashboards that you control. A board can combine widgets from several WarSOC dashboards with custom widgets created for a specific question or workflow.

Open **My Dashboards** from the main menu. Your recent boards also appear on [Home](02-Home%20Page.md).

## Create your first board

If you do not have a board, select **Create dashboard**, enter a clear name, and confirm. You can also ask [Waryn](07-WarSOC%20Assistant.md) to create a board or add a widget; Waryn can create a board when needed.

Use names that reflect a purpose, such as “Weekly Compliance Review” or “Network Incident”.

## Manage boards

Your boards appear as tabs.

- Select a tab to change boards.
- Select **+** to create another board.
- Double-click a board name to rename it.
- Select **×** on a tab to delete the board, then confirm.

Deleting a board removes that personal layout and its custom widgets. It does not change the source WarSOC dashboards.

## Start from a community dashboard

Below your own boards, **Community Dashboards** lists ready-made board templates. Select one to copy it: under **Destination**, choose **+ Create as new dashboard** and give it a title, or append its widgets to one of your boards. The copy is yours to change; later changes to the template don't reach it. Administrators refresh the templates with **Sync Community** (see [Community boards](09-Admin%20Guide.md#community-boards)).

## Add existing WarSOC widgets

Open a source dashboard and ask the assistant to add or pin a useful widget to your board. The new board widget remains connected to its source dashboard and uses the board's current time range, filters, and region when loading data.

If you have several boards, include the board name in your request.

## Create a custom widget

On one of your own boards, select **New widget**. Then:

1. Choose a widget type.
2. Enter a concise title.
3. Write the query or select **Generate with AI**.
4. Open **Help** to review the available data aliases and fields.
5. Select **Run** to validate the query and preview the chart and data.
6. Correct any highlighted query error, or use the AI repair action when offered.
7. Select **Save** when the preview is correct.

Available types include KPI, bar, column, donut, tree map, bar timeline, line, area, heatmap, scatter, map, selectable group, percentage, table, compliance summary, and domain-gauge visualizations.

Custom queries are restricted to approved read-only data and must include the required time range. A rejected query is not saved or executed.

## Edit or remove a widget

- Select the pencil on a custom widget to edit its type, title, or query. Preview the change before saving.
- Select the remove control to unpin or delete a widget from the board.

Removing a referenced widget does not affect its source dashboard. Editing is available only for custom widgets created on your board.

## Arrange the board

Drag a widget by its header to move it. Drag its resize handle to change its size. The board saves the resulting layout automatically after the interaction finishes.

Charts and table controls remain interactive; start a move from the header rather than the content area.

## Use board controls

Personal boards support the same time range, filters, region, widget expansion, table paging, pivoting, and CSV export as standard dashboards. Filters are merged from the widgets on the board, so a filter affects only compatible widgets.

## View a teammate's boards

When teammate sharing is available, use the **Viewing** selector to switch from **My dashboards** to a teammate. Their board tabs and widgets are read-only. You can change view controls for your analysis, but only the owner can change board names, layout, or contents.

## If a board is empty

Select **New widget** to build a custom visualization, or ask the assistant to add a widget from a standard dashboard. If you are viewing a teammate's empty board, wait for the owner to add content.

For loading or permission problems, see [Troubleshooting](10-Troubleshooting.md).
