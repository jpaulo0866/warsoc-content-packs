# Home

Home is the first page after sign-in. Each person chooses what their Home shows: the work waiting for them in the part of WarSOC they spend their day in. People in the same organization can use different Homes.

## Choose your Home

Select **Home layout ▾** at the top of Home, or open **Settings → Home**. Only you see your choice, and you can change it at any time. You see the layouts your roles allow:

| Layout | What it shows | Who can use it |
|---|---|---|
| **SOC desk** | Detections to triage, your open cases, Marschall Plans in progress | Analysts (the Detections Queue roles) |
| **Detection engineering** | Rule health, noisy and failing rules, Security Intents, ATT&CK coverage and rules waiting for data | Detection engineers |
| **Data** | Pipelines with failed runs or drift, streams, source freshness, newly discovered sources, background jobs | Data engineers |
| **Approvals & DevSecOps** | Approval requests, drifted projects, risk acceptances that end soon, your projects, Quality Gate results | Security approvers and DevOps managers |
| **Posture** | The security score and its drivers, pillars, risk direction, the application risk queue and findings | Everyone with WarSOC access |

Until you choose, Home is the SOC desk (or Posture if you can't use the SOC desk). Administrators see a role's layout only when they hold that role.

## What every layout has

- **Daily briefing**: one line from today's briefing that fits your layout. **Full briefing** opens the whole briefing.
- **Area tiles**: the Detections Queue, Detection rules, Data Studio, Security Approvals and Quality Gates, each with one number and what needs attention. You see the tiles you have access to; your layout's own tile is highlighted.
- **Waiting on you**: the decisions that wait for you, most urgent first: approval requests, failed pipelines, degraded rules you enabled, cases past their SLA, Marschall actions to approve, pull requests of your projects that a Quality Gate blocked, and more. Each item opens the page where you decide. Nothing happens on Home itself.
- **Ask Waryn**: asks the assistant to help you prioritize, using the figures on screen.
- **Quick actions** at the bottom to start common work.

## If a section is unavailable

Each section loads on its own. Sections that read your data warehouse load after the rest of the page. A section that can't be loaded says so and why ("took too long to load", "needs a role you don't have"); it never shows zeros in place of data it could not read. See [Troubleshooting](10-Troubleshooting.md) if Home does not load as expected.

## Use the Posture layout

1. Check coverage and freshness before interpreting metrics, and scope the page with the provider, account and region filters.
2. Review each pillar's status and the largest categories in the finding breakdowns.
3. Open the application risk queue to see which applications need attention first.
4. Select **View driver breakdown** on the security score to trace points to the underlying findings, or **Explain with Waryn** on the risk direction panel.
