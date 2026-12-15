# Home

Home is the first page after sign-in. It provides a unified snapshot of your organization's current security risk, data coverage, and pillar status.

## What Home shows

- A greeting header with your organization's current provider, account, and region coverage, and when the data was last synced.
- **Today's Briefing**: An AI-synthesized operational digest delivered each morning, highlighting risk direction, new critical and high detections (SAP modules and threats), aged SLAs, and top KPI deltas with direct links.
- **Calibrated Security Score**: A 0–100 posture score computed with diminishing penalties across 6 grounded drivers (open criticals, SLA breaches, internet exposures, active threats, compliance failures, open highs). Select **View breakdown** to open the interactive drawer and trace points to underlying findings.
- Provider, account, and region filters to scope the page.
- A pillar strip showing each security pillar — Cloud Posture, Exposure, Vulnerability, Threat Detection, Attack Paths, Data Security, and Compliance & Remediation — and whether it is connected.
- A metric strip covering open findings, critical findings, total findings, connected providers, and connected accounts, each labeled with its data freshness.
- A risk direction panel showing whether open risk is trending up, down, or holding steady, with a trend chart. Use **Review findings** to open the underlying data, or **Explain with Waryn** to have the assistant explain the trend, using the figures on screen, and suggest where to start.
- An application risk queue listing open findings rolled up by the application they affect, ordered by severity, so you can see which applications carry the most risk.
- A personal-work section with **My Dashboards**, **My Saved Searches**, and **Alerts** cards summarizing your own boards, searches, and alert states, each linking to its full page.
- Finding breakdowns by severity and by cloud provider.

## Use Home effectively

1. Check coverage and freshness before interpreting metrics.
2. Review each pillar's status and the largest categories in the finding breakdowns.
3. Open the application risk queue to see which applications need attention first.
4. Use the My Dashboards, My Saved Searches, and Alerts cards to resume your own work — each card links to its full page.
5. Ask [Waryn](07-WarSOC%20Assistant.md) for a summary if you need help identifying where to start.

## If a widget is unavailable

Home respects your access and your organization's enabled data sources. Empty, partial, stale, unavailable, and API-failure states are shown explicitly. See [Troubleshooting](10-Troubleshooting.md) if the page does not load as expected.
