# Splunk ESCU Rules

The Splunk ESCU Rules pack brings detections from Splunk's [ES Content Update](https://github.com/splunk/security_content) repository into Detection Engineering. WarSOC converted each one to its own rule language, so it runs on your endpoint, network and web data like any other rule.

## What you get

- Detections that search the Splunk CIM data models for processes and files on endpoints, network traffic, DNS and web requests.
- Every rule starts **disabled**. Open it, run its backtest to see what it would have found in your data, and enable the ones you want.
- Each rule keeps its author, its ESCU version and a link to the original detection. Its ATT&CK techniques count toward your MITRE ATT&CK coverage once you enable it.
- Severity follows the detection's risk score: 80 and above is critical, 50 high, 25 medium, lower scores low.

## How the rules were converted

ESCU detections are Splunk searches. WarSOC converts the ones that search a data model (`| tstats … FROM datamodel=…`), with the macros they use, and maps the data model's fields (for example `Processes.process_name` and `Processes.process`) onto its tables and columns. A count threshold (`| where count > 5`) becomes a rule that counts events, and `BY _time span=1h` its window.

A detection is included only if all of it could be converted. These are left out, and the import report names each one with the reason:

- Searches over raw events of one product (Sysmon, Windows Security events, PowerShell script blocks, CloudTrail, Okta and others) rather than a data model.
- Searches that compute new fields (`eval`, `rex`), look values up (`lookup`, `inputlookup`), join searches, or run statistics after the data model search.
- The Windows registry data model, which WarSOC has no table for yet.

Each ESCU detection ends with an empty filter macro where Splunk customers add their exclusions. WarSOC leaves it out and notes it on the rule page: add your exclusions to the rule itself.

When a detection also checks a field your data doesn't contain (for example the original file name a binary was compiled with), that check reads as it would on data without the field: it doesn't match, and "not" of it does. The rule page notes when that happened.

## Licence

The detections are released by Splunk under the Apache License 2.0. WarSOC shows the licence and the author on every rule. If you change a rule, your copy keeps the attribution.

## Updates

New versions of the pack follow the upstream repository. A rule you edited keeps your version; **Revert to built-in** brings back the pack's.
