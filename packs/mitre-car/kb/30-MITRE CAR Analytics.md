# MITRE CAR Analytics

The MITRE CAR Analytics pack brings analytics from the [MITRE Cyber Analytics Repository](https://car.mitre.org) into Detection Engineering. WarSOC converted each one from the repository's pseudocode to its own rule language, so it runs on your endpoint data like any other rule.

## What you get

- Analytics for process launches, file creation and network flows on endpoints: scheduled tasks, suspicious run locations, LOLBins such as Squiblydoo and Rundll32, credential dumping with Procdump and more.
- Every rule starts **disabled**. Open it, run its backtest to see what it would have found in your data, and enable the ones you want.
- Each rule keeps its contributors and a link to the original analytic. Its ATT&CK techniques count toward your MITRE ATT&CK coverage once you enable it.
- CAR analytics have no severity, so they start at medium. Change it on the rule if you need to.

## How the analytics were converted

CAR describes each analytic in pseudocode over its own data model: a search for an event type (`search Process:Create`), filters (`filter … where (exe == "at.exe")`) and an output. WarSOC maps the event type to one of its tables and the CAR fields (`exe`, `image_path`, `command_line`, `parent_exe`, …) to its columns. Comparisons are case-insensitive and `*` matches any text, as in the analytics' Windows setting. `%windir%` and `%systemroot%` become `C:\Windows`.

An analytic is included only if all of it could be converted. These are left out, and the import report names each one with the reason:

- Analytics that join or group several searches, run other analytics, or rank values (for example the least common parents).
- Analytics over the registry, threads, user sessions or SMB details, which WarSOC has no table for yet.
- Analytics with no pseudocode.

## Licence

The analytics are released by MITRE under the Apache License 2.0. WarSOC shows the licence and the contributors on every rule. If you change a rule, your copy keeps the attribution.

## Updates

New versions of the pack follow the upstream repository. A rule you edited keeps your version; **Revert to built-in** brings back the pack's.
