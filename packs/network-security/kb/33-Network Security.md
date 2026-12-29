# Network Security

The **Network Security** domain shows what moves across your networks: DNS queries, web proxy connections, flow logs, web application firewall and load-balancer traffic, and, for AWS, a full suite of network security views. Open it from **Domains → Network Security**; it lands on **Network Overview**. **Domains → Network Security → AWS** opens the AWS dashboards.

## The network dashboards

| Dashboard | Use it to |
|---|---|
| **Network Overview** | Start here: DNS requests, proxy connections, inbound flows and WAF requests together, the blocked activity trend, top threats and the geographic distribution. |
| **DNS** | Review query volume, distinct domains and clients, top talkers and record types, with the DNS event log. |
| **Proxy** | Follow allowed and denied web connections, traffic volume, top talkers and destinations by country. |
| **VNet Flow Logs** | Compare inbound and outbound, allowed and denied flows, top talkers and bandwidth by country. |
| **Azure WAF** | See allowed, blocked and matched requests and which rule groups match. |
| **Azure ALB** | Follow load-balancer requests by status (2xx, 4xx, 5xx) and top clients. |

## The AWS network security dashboards

The AWS subdomain has 13 dashboards over normalized AWS network telemetry: VPC Flow Logs, Network Firewall, Route 53 Resolver and DNS Firewall, AWS WAF, GuardDuty and Security Hub network findings, network inventory and configuration rules, and telemetry health. Use the switcher in the page header to move between them:

**AWS Network Security Overview**, **AWS Account Security Posture**, **AWS Network Inventory & Topology**, **AWS Internet Exposure**, **AWS Network Configuration Security**, **AWS Network Traffic Analytics**, **AWS Cross-Account & East-West Connectivity**, **AWS Network Firewall**, **AWS WAF & Web Security**, **AWS DNS Security**, **AWS Network Threats & Findings**, **AWS Telemetry & Coverage** and **AWS Attack Paths & Correlation**.

What each one is for, and how to read matrices, attack paths and missing telemetry, is described in [WarSOC Dashboards](03-WarSOC%20Dashboards.md#aws-network-security).

## What to look at first

1. **AWS Telemetry & Coverage**: which accounts and sources send no telemetry. Zero findings for an account without flow logs doesn't mean the account is safe.
2. **AWS Network Security Overview**: the threat funnel, the account risk ranking and the top critical findings.
3. **AWS Internet Exposure**: exposed assets that are being attacked, and security group rules open to the internet.
4. **AWS Attack Paths & Correlation**: internet-exposed entry points that send traffic to high or critical assets, and the choke points.

Treat a threat-intelligence match, an NXDOMAIN answer or an unusual DNS query as a lead to check, not as proof of compromise. Attack paths are observed traffic, not every path your configuration would allow.

## Where the data comes from

The integration catalog (**Integrations** in the **Admin** menu) lists the network sources and their status: **AWS VPC Flow Logs**, **AWS Network Firewall**, **Amazon Route 53 Resolver query logs**, **Amazon Route 53 Resolver DNS Firewall**, **AWS WAF**, **Elastic Load Balancing access logs**, **Amazon GuardDuty**, **AWS Security Hub (network findings)**, and **AWS network inventory and configuration**. **Azure network telemetry** is listed as planned. See [Integrations](08-Cloud%20Accounts.md#read-an-integrations-status).

When your organization loads its own data through [Data Studio](22-Data%20Studio.md), start from a ready-made template: **AWS VPC Flow Logs to network flows**, **Azure VNet flow logs to network flows** or **Azure NSG flow logs to network flows**. **Known format** in the pipeline editor also recognizes VPC Flow Logs, Route 53 Resolver query logs, AWS WAF and ALB logs, GuardDuty and Security Hub findings, and Google Cloud VPC flow, DNS and HTTPS load balancer logs.

## Detections and investigation

- **Detections Queue.** GuardDuty, Security Hub, Network Firewall and WAF findings appear in **Alert Center → Detections Queue** as **AWS network findings**. See [Work the Detections Queue](06-Alerts.md#work-the-detections-queue).
- **Starter detection rules.** The pack ships rules in **Detection Rules**, disabled until you enable them, for scans, tunnels, exposed services, firewall, DNS and web attacks. [Security Goals](41-Security%20Goals.md) lists them by what they detect. Among them:
  - threat rules: **Rejected connections to admin ports**, **Admin connections to many hosts**, **One address probing many ports**, **Large outbound transfer to the internet**, **Firewall threat signature with high severity**, **DNS query blocked by DNS Firewall** and **Repeated web attacks from one address**,
  - posture rules (results on **Alert Center → Findings**): **RDP open to the whole internet** and **Internet-reachable rule marked non-compliant**.

  Backtest each one before you enable it. See [Detection Rules](26-Detection%20Rules.md).
- **Connections.** Select a row in a network table and a host or IP address in its **Connections** strip to see its detections, cases, notebooks and dashboards. See [Follow the connections](06-Alerts.md#follow-the-connections).
- **Inventory.** IP addresses, hosts and AWS resources bound to your components are checked for logging and findings, and flow logs show which connections between components were really observed. See [Projects and Components](24-Projects%20and%20Components.md).
- **Search.** Every widget's **Open in Search** opens its table with the dashboard filters and time range. For example, rejected SSH connections by source:

```
network_security_ns_flows
| where action == "REJECT" and dst_port == 22
| summarize count() by src_ip
```

Other useful sources are `dns_logs`, `proxy_logs`, `network_flow_logs`, `waf_logs`, `load_balancer_access_logs` and `network_security_ns_findings`.

## Ask Waryn

- "Explain the threat funnel on this dashboard."
- On **AWS Telemetry & Coverage**: "Which AWS accounts are missing flow logs or DNS logs?"
- "Write a search for the top 10 sources of denied proxy connections today."
- "Which detection rules cover network scanning (T1046)?"

See [WarSOC Assistant](07-WarSOC%20Assistant.md).
