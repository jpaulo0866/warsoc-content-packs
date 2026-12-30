# Getting Started with WarSOC

WarSOC brings your organization's security data into one portal. Use Home to review risk and business impact, Integrations to connect sources, Waryn to ask questions, and My Dashboards to save personal investigations.

## Sign in

Open your organization's WarSOC URL and select **Login**. You will be redirected to your organization's sign-in provider. After successful authentication, WarSOC returns you to the page you originally requested or opens **Home**.

If access is denied, ask your administrator to confirm that your account has a WarSOC role.

## Find your way around

The header contains:

- the **WarSOC Platform** logo, which returns to Home
- **Search pages** (or Ctrl K) to jump to any page by name
- the notification bell, which opens your notifications
- **Ask me anything**, which opens Waryn
- **?** for **Resource Center** (these guides)
- the **Admin** menu (gear) for authorized administrators: **Integrations**, **User Management**, **Data Platforms**, **Waryn Activity** and **Organization Admin** (which opens the **Admin Page**)
- the current application version
- your user menu

If you have access to more than one account of your organization, the header shows the one you are working in. Select it to switch: WarSOC opens the other account's Home, with its own data, menus and your roles there. You work in one account at a time. When you switch in one browser tab, your other tabs ask whether to go back or to open the new account, so you never mix the two.

Open the user menu to see your profile, account, roles, version highlights, settings, API tokens, the Legal, Privacy and Terms of Use pages, and **Sign Out**. **Version Highlights** lists what is new in your WarSOC release, with links to open each feature, and earlier releases below it. It opens once by itself after an upgrade; until you have seen it, the menu marks it *new*. Highlights for features your organization has turned off are not shown. If appearance options are enabled for your organization, **Settings** also lets you select a light, dark, or high-contrast theme.

Below the header, the main menu runs across the top of the page. Select a folder to open it:

- **Home** for unified risk, coverage, and application impact across your security pillars
- **Data Studio** for the pipelines that bring your own sources into WarSOC tables on your data platform, the **Tables** they write, and the **Streams** that collect syslog, webhooks and API feeds through your Cribl or Logstash collectors. See [Data Studio](22-Data%20Studio.md) and [Streaming Layer](31-Streaming%20Layer.md)
- **Inventory** for **Projects** and **Components** (the applications you run and the parts they are built from), the **Inventory Map**, and, for security approvers, **Security Approvals**. See [Projects and Components](24-Projects%20and%20Components.md)
- **DevSecOps** for **Quality Gates**, **CI Integrations** and the **Evaluations** of your pull requests. See [Quality Gates and CI](25-Quality%20Gates%20and%20CI.md)
- **My Dashboards** for your AI Visualization boards
- **Domains** for the domain dashboards: **Assets**, **Cloud Security**, **Cloud Security Posture** ([CSPM](15-CSPM.md)), **Exposure Management**, **Application Security** ([guide](16-Application%20Security.md)), **Data Security** ([guide](17-Data%20Security.md)), **Data & Identity Security**, **Compliance & Remediation**, **Network Security**, **Endpoint Security** ([guide](14-Endpoint%20Security.md)), **Vulnerability Management**, and **IAM**. Domains with several dashboards open a submenu. See [WarSOC Dashboards](03-WarSOC%20Dashboards.md)
- **SAP** for the cross-module SAP views (Overview, SOC, Systems, Identities, Correlations, Attack Paths, Detection Library, MITRE ATT&CK, Reports, Data Health), 18 specialized SAP modules, and SAP threat content packs. See [SAP Security](20-SAP%20Security.md)
- **Detect & Respond** for the **Alert Center** (tabs: Alert Rules, Detections Queue, Findings, Cases, Notifications; see [Alerts](06-Alerts.md)), **Detection Rules** (write, import, test and enable detection rules; see [Detection Rules](26-Detection%20Rules.md)), **Security Goals** (tabs: **Library**, what you may want to detect and whether you can today, and **In progress**, the goals you work out with Waryn; see [Security Goals](41-Security%20Goals.md)), the **Detection & Response** dashboards, **Marschall** (tabs: **Plans**, the step-by-step plans Waryn builds for the attack chains it finds, and **Actions**, the controlled response actions), and the **Query Composer** ([guide](19-Attack%20Simulation%20and%20Query%20Composer.md))
- **Investigate** for **Search** (tabs: Search, Investigation Notebooks), **Threat Intelligence** (tabs: Feeds, Threat Hunts, MITRE ATT&CK; see [Threat Intelligence and MITRE ATT&CK](18-Threat%20Intelligence%20and%20MITRE%20ATTACK.md)), and **Attack Simulation** ([guide](19-Attack%20Simulation%20and%20Query%20Composer.md))
- **Govern** for **Reports**, such as Board posture, on screen or as a PDF. See [Governance and Compliance](21-Governance%20and%20Compliance.md)

The available items depend on your role and the services enabled for your organization. A missing item, tab or folder usually means you do not have access or that the related feature is not enabled. Links and bookmarks to the old page addresses (for example `/cases` or `/soar`) still open the right tab.

## Use the menu on a small screen

On a narrow window the folders fold into the menu button in the top-left corner. Select it to open the menu, then expand a folder.

Home identifies unsupported or stale data explicitly. Each pillar on Home shows whether that domain is connected, and the application risk queue rolls up open findings by the application they affect.

## Open Waryn

If the assistant is enabled, select **Ask me anything** in the top bar to open it. The panel opens along the right edge of the screen; drag its left edge to resize it. Select the button again to close the panel — your conversation is kept and picks up where you left off the next time you open it.

See [Waryn](07-WarSOC%20Assistant.md) for examples and privacy controls.

## Recommended first steps

1. Open **Home** for a quick risk and coverage scan across your pillars.
2. Select a provider, account, or region scope when investigating.
3. Review the application risk queue to see which applications carry the most risk.
4. Ask Waryn to summarize the current view.
5. Open **My Dashboards** and create a personal board.
6. Open **Search**, run a query, and save it; optionally turn it into an **Alert**.

## Where to go next

- [Home](02-Home%20Page.md) and [WarSOC Dashboards](03-WarSOC%20Dashboards.md)
- [My Dashboards](04-My%20Dashboards.md) and [Waryn](07-WarSOC%20Assistant.md)
- [Search](05-Search.md), [Alerts](06-Alerts.md), and [Attack Simulation and Query Composer](19-Attack%20Simulation%20and%20Query%20Composer.md)
- [Threat Intelligence and MITRE ATT&CK](18-Threat%20Intelligence%20and%20MITRE%20ATTACK.md)
- [Cloud Security Posture](15-CSPM.md), [Endpoint Security](14-Endpoint%20Security.md), [Application Security](16-Application%20Security.md), [Data Security](17-Data%20Security.md), and [SAP Security](20-SAP%20Security.md)
- [Detection Rules](26-Detection%20Rules.md), [Projects and Components](24-Projects%20and%20Components.md) and [Quality Gates and CI](25-Quality%20Gates%20and%20CI.md)
- [Governance and Compliance](21-Governance%20and%20Compliance.md), [Integrations](08-Cloud%20Accounts.md), [Data Studio](22-Data%20Studio.md), [Streaming Layer](31-Streaming%20Layer.md), [Admin Guide](09-Admin%20Guide.md), and [Troubleshooting](10-Troubleshooting.md)
