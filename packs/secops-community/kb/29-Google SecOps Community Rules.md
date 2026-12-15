# Google SecOps Community Rules

The Google SecOps Community Rules pack brings YARA-L rules from Google's [community detection repository](https://github.com/chronicle/detection-rules) into Detection Engineering. WarSOC converted each one to its own rule language, so it runs on your endpoint data like any other rule.

## What you get

- Rules for process launches and file creation on endpoints: credential dumping tools, suspicious downloads, reconnaissance commands and persistence through the registry command line.
- Every rule starts **disabled**. Open it, run its backtest to see what it would have found in your data, and enable the ones you want.
- Each rule keeps its author, its licence and a link to the original rule. Its ATT&CK techniques count toward your MITRE ATT&CK coverage once you enable it.

## How the rules were converted

YARA-L rules describe events in Google's Unified Data Model (UDM): an event type such as `PROCESS_LAUNCH` and fields such as `target.process.command_line`. WarSOC maps the event type to one of its tables and the fields to its columns, and keeps YARA-L's meaning: comparisons are case-sensitive unless the rule says `nocase`, and a rule that counts events per host over a time window (`#e > 5` with `match: $host over 10m`) becomes a rule that counts events in that window.

A rule is included only if all of it could be converted. These are left out, and the import report names each one with the reason:

- Rules that join several events, or look values up in Google threat intelligence, VirusTotal or reference lists.
- Rules over cloud audit logs (AWS, Google Cloud, Microsoft 365, Okta, Workspace and others), whose product-specific fields WarSOC has no table for yet.
- Rules that read the event's key-value labels, or compute values with functions such as `re.capture` or `strings.concat`.

When a rule is limited to one product's logs (for example Sysmon), WarSOC drops that limit, because its tables hold every product's events. The rule page notes it.

## Licence

The repository is released by Google under the Apache License 2.0. Many of its rules are adaptations of SigmaHQ rules and keep the Detection Rule License (DRL) 1.1, which requires naming the author. WarSOC shows the licence and the author on every rule. If you change a rule, your copy keeps the attribution.

## Updates

New versions of the pack follow the upstream repository. A rule you edited keeps your version; **Revert to built-in** brings back the pack's.
