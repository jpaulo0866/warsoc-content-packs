# Entity Pages & Baselines

Entity Pages bring identity, assets, network activity, SAP telemetry, and security detections into a single, unified view. Instead of querying four different consoles to understand an alert, analysts can view the complete profile of any user, host, SAP system (SID), or IP address.

Open **Investigate → Threat Intelligence** from the main menu and select the **Entities & Baselines** tab.

## Supported Entity Types

1. **User (`user`)**: Correlates identity attributes (department, manager, email) with authentication logs, SAP authorization checks, sensitive transaction executions, and cloud API calls.
2. **Host (`host`)**: Shows endpoint posture, OS details, internal IP mappings, agent status, and endpoint alerts.
3. **SAP System (`sid`)**: Focuses on SAP system health, system role (Production/Quality/Development), database engine, patch level, and cross-module FRUN detections.
4. **IP Address (`ip`)**: Aggregates network flows, VPC ingress/egress, geographic mapping, reverse DNS, and threat intelligence reputations.

## Behavioral Baselines & Anomalies

To separate routine administrative work from genuine attacks, Entity Pages compute rolling 30-day baselines:

- **Logon Hours**: Identifies normal working hours (e.g., 08:00–18:00 UTC). Sign-ins outside this window trigger an **Off-hours activity** deviation.
- **Source IP & Location**: Tracks established IP addresses and flags new or geographically anomalous access points.
- **Volume Statistics**: Computes mean and standard deviation for daily events. Spikes exceeding 3 standard deviations trigger **Unusual activity volume** warnings.
- **SAP RFC & Systems**: Tracks authorized RFC destinations and client systems. First-time execution of critical administrative function modules (e.g., `RFC_EXECUTE_COMMAND`) is highlighted.

## Unified Timeline

The timeline weaves together all actions taken by or against the entity in chronological order:
- Security detections across all SAP FRUN modules and cloud providers
- Authentication and logon attempts (successful and failed)
- Configuration changes and privilege elevations
- Network connection anomalies

Each event displays timestamp, category, status, and whether it represents an anomaly compared to the baseline.

## Alerts on this entity

The top of the Overview tab lists every alert in the Detections Queue that names this entity, across all domains, with its severity, status and MITRE technique. From there you can:

- **Simulate blast radius** from the entity's host or SAP system, or from the asset of its newest alert.
- **Respond to the top alert**, which opens its alert page with the recommended Marschall Actions.
- **Open in Alert Center** to see the same alerts in the queue.

If you arrived from an alert, the **Investigation** bar keeps the alert, entity, attack path, Marschall action and case together.

## Where to go next

- [Threat Intelligence and MITRE ATT&CK](18-Threat%20Intelligence%20and%20MITRE%20ATTACK.md) for threat feeds, indicator hunts, and ATT&CK coverage
- [Attack Simulation and Query Composer](19-Attack%20Simulation%20and%20Query%20Composer.md) for blast-radius modeling from an entity
- [Alerts](06-Alerts.md) for Marschall containment actions and case management
