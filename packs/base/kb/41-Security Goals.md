# Security Goals

A security goal says what you want to detect in plain words, such as "alert when someone turns off CloudTrail". **Detect & Respond → Security Goals** shows which goals you can already detect, and helps you write the rule for the ones you can't.

The page has two tabs: **Library**, the goals WarSOC ships, and **In progress**, the goals your team is working on with Waryn. Everyone who can read detection rules sees both. Only people with the **Detection Engineer** role start a goal, answer Waryn's questions and create a rule.

## The library

Every goal shows its severity, domain, platforms, ATT&CK techniques and a status:

| Status | Meaning | What to do |
|---|---|---|
| **Covered** | At least one rule for the goal is enabled | Nothing, or read the goal for what else to watch |
| **Rule ready** | WarSOC has a rule for it, but it is off | Open the rule, backtest it and enable it |
| **No rule yet** | WarSOC has a table for these logs, but no rule | Start the goal with Waryn |
| **Data missing** | No WarSOC table holds these logs | Connect the source first |

Select a status tile to see only those goals. You can also search by text, platform, log, technique or tag, and filter by domain and severity. The address keeps your filters, so you can share a filtered list.

Open a goal to read what to look for, its rules, the logs and tables it needs, the known false positives and the references.

**Covered** means a rule for the goal is on. Some goals are broad and their rule covers only part of them, so compare the rule's description with the goal's. The status doesn't check that your data arrives: the rule's page and the ATT&CK coverage map do.

## Start a goal

Start from a goal in the library with **Start with Waryn**, or describe your own with **New goal**. You can also start from what you are looking at, and Waryn reads it before asking anything:

- **ATT&CK coverage map**: open a technique, then **Start a goal**.
- **An alert, a case or a threat hunt**: **Detect this next time**.
- **Search**: **Start a goal** next to the query's actions.
- **Import rules**: on a rule that couldn't be converted, **Ask Waryn to write it**.

## Write the rule with Waryn

1. Waryn looks for the tables that record the activity and checks that your organization has data in them, reading real values from the columns it needs.
2. It settles what it can itself and marks it on the **Checklist** with where each item came from: **You** (your answer), **Seed** (what the goal started from), **Data** (what the data shows) or **Assumed** (a default it chose; tell it if it is wrong).
3. It asks what only you can answer, one question at a time, on a card with choices taken from your data. Pick a choice or type your own answer.
4. When the checklist is complete it drafts the rule, checks it and previews it over the last 7 days. The **Draft** panel shows the query, where it would run and each revision; **Changes since revision** shows what changed. Ask for changes in your own words ("only count rejected flows"), and Waryn writes a new revision.
5. **Create draft rule** saves the revision as a draft rule and opens it in the rule editor, where you backtest and enable it as usual (see [Detection Rules](26-Detection%20Rules.md#backtest-and-enable-a-rule)). Waryn never creates, changes or enables a rule itself.

A rule you create from a library goal counts for that goal: once you enable it, the goal shows **Covered**.

If none of your data records the activity, the goal is marked **Needs data**, and **What's missing** lists the events and fields it needs and the integrations or Data Studio sources that could supply them. **Where to fix it** links to the integrations that fill the table the rule needs, to the integration catalog filtered to that table, to Data Studio Streams and to a new pipeline. Use **Reopen** once the data arrives.

Values that identify people or machines reach Waryn masked (as in every Waryn conversation when masking is on); the rule you create holds the real values.

## Add your own goals to the library

Organization administrators can add a **Security goal** to a custom content pack (**Admin → Content Packs**): the editor starts from an example. The goals WarSOC ships are in the **Security Goals Library** pack. They are adapted from an openly licensed (Apache-2.0) library of SIEM and SOAR use cases, and each goal names its source.
