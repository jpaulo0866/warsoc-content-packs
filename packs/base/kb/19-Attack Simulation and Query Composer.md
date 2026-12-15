# Attack Simulation and Query Composer

WarSOC pairs graph-based blast-radius modeling (**Investigate → Attack Simulation**) with visual, no-syntax detection authoring (**Detect & Respond → Query Composer**) so analysts can test exposure paths and deploy new detections in minutes.

## Attack Simulation

Open **Investigate → Attack Simulation** from the main menu (or launch **Simulate blast radius** directly from an alert or entity page) to model how an adversary could pivot from an exposed workload, identity, or SAP interface toward crown-jewel systems.

### Run a blast-radius simulation

1. **Choose a starting node** — select an internet-facing cloud instance, identity, endpoint, or SAP gateway system, or pick a curated multi-domain attack scenario.
2. **Inspect reachable paths** — the interactive graph maps multi-hop reachability across cloud networks, IAM trust bindings, endpoint trust, data stores, and SAP RFC destinations, highlighting security-boundary crossings and critical business targets.
3. **Separate simulated reach from active compromise** — Attack Simulation models what configuration, network reachability, and permissions *allow* if the starting node is compromised; corroborate active traversal in [Alert Center](06-Alerts.md) and [Search](05-Search.md).

### Test What-If remediations

Before executing disruptive changes in production, toggle **What-If controls** on edges or nodes in the graph — such as revoking an over-privileged IAM role, isolating a host, blocking a security-group rule, or severing a trusted SAP RFC destination:

- WarSOC recalculates the reachable graph immediately and displays how many downstream assets, crown-jewel targets, and boundary crossings each control eliminates.
- Use the highest-impact control to prioritize remediation tickets or select the matching [Marschall containment action](06-Alerts.md#respond-with-marschall-actions) during an active incident.

## Query Composer

Open **Detect & Respond → Query Composer** when you want to build Search queries or scheduled alert rules visually without writing query syntax by hand.

### Build a query step by step

1. **Select a data source** — browse or filter searchable security sources by domain (Cloud, Network, Endpoint, Identity, Application, Data, or SAP) and inspect each field's data type.
2. **Add filter blocks** — pick fields, comparison operators (`equals`, `not equals`, `contains`, `greater than`, `in list`), and values using guided inputs. Combine conditions with `AND` or `OR`.
3. **Aggregate and group** — optionally add a summary block (`count`, `sum`, `avg`, `min`, `max`, or `distinct count`) grouped by category fields or time buckets such as `1h` or `1d`.
4. **Choose a visualization and preview** — pick Table, Bar, Column, Donut, Bar timeline, Line, Area, Heatmap, Scatter, or KPI, choose a time window, and select **Preview** to validate and inspect live results.

### Save, open in Search, or promote to an Alert

As you assemble blocks, Query Composer updates the live Search DSL preview automatically. From the toolbar you can:

- **Open in Search** to continue refining the query or embed it in an [Investigation Notebook](05-Search.md#investigation-notebooks),
- **Save search** so teammates can reuse it,
- **Create alert** to schedule continuous threshold monitoring in [Alert Center → Alert Rules](06-Alerts.md#create-an-alert).

## Related guides

- [Search](05-Search.md) for Search DSL reference and Investigation Notebooks
- [Alerts](06-Alerts.md) for scheduled alert rules, 30-day backtesting, and Marschall containment
- [Cloud Security Posture](15-CSPM.md) and [SAP Security](20-SAP%20Security.md) for domain-specific attack-path dashboards

