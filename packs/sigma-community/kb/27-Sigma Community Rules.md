# Sigma Community Rules

The Sigma Community Rules pack brings over a thousand detection rules from the [SigmaHQ](https://github.com/SigmaHQ/sigma) community repository into Detection Engineering. WarSOC converted each one to its own rule language, so it runs on your endpoint, network and proxy data like any other rule.

## What you get

- Rules for process creation on Windows, Linux and macOS, Windows network connections and file creation, DNS, web server, firewall and proxy logs.
- Every rule starts **disabled**. Open it, run its backtest to see what it would have found in your data, and enable the ones you want.
- Each rule keeps its author, the upstream status and a link to the original rule. Its ATT&CK techniques count toward your MITRE ATT&CK coverage once you enable it.

## How the rules were converted

Sigma describes logs by their source (for example Windows process creation) and fields such as `CommandLine` and `Image`. WarSOC maps those onto its tables and columns. A rule is included only if all of its conditions could be mapped. When a rule also checks a field your data doesn't contain (for example the original file name a binary was compiled with), that check reads as it would on data without the field: it doesn't match, and "not" of it does. The rule page notes when that happened.

Rules for log sources WarSOC has no table for yet (such as Windows registry, PowerShell script blocks, Windows Security events or AWS CloudTrail) are not included.

## Licence

The rules are released by the SigmaHQ project under the Detection Rule License (DRL) 1.1, which requires naming the rule's author and the licence. WarSOC shows both on every rule. If you change a rule, your copy keeps the attribution.

## Updates

New versions of the pack follow the upstream repository. A rule you edited keeps your version; **Revert to built-in** brings back the pack's.
