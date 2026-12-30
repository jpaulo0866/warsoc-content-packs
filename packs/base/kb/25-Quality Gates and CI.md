# Quality Gates and CI

Quality Gates check every pull request against what WarSOC knows about the code it changes. When someone opens a pull request in GitHub, GitLab or Azure DevOps, a step in the pipeline asks WarSOC how the components that repository builds stand: their open findings, how long those have been open, and whether their logs are arriving. WarSOC answers with one comment on the pull request and passes or fails the check. Everything is under **DevSecOps** in the top menu.

## How a pull request is matched to your inventory

A pull request is checked when its repository is bound to a component. On the component's page, add a **Source repository** binding, for example `https://github.com/acme/payments`, `git@gitlab.com:acme/platform/checkout.git` or simply `acme/payments`. See [Projects and Components](24-Projects%20and%20Components.md).

Every project that component belongs to is checked against its own gate, and the pull request passes only if all of them pass. A component that is in no project is checked against the company default. If no component is bound to the repository, the comment says so; your organization decides whether that passes with a warning or fails the check.

## Quality Gates

Open **DevSecOps → Quality Gates** to see the company's gates. Each card shows what a gate asks for, which projects it applies to and who changed it last; the default comes first. A gate can ask for:

- **At most N open findings** of a severity (Critical or High), for example no open Critical findings and at most five High.
- **At most N overdue findings**: findings of a severity open longer than a number of days, for example no High finding older than 30 days.
- **Logs arriving** from every component. Choose whether a component whose logging can't be checked counts as passing or failing.

Findings accepted as risks on a project's Approval tab don't count for that project. Findings come from the same checks as the project's Security tab, which read Critical and High findings.

One gate is the **company default**: every project without an assigned gate uses it. A gate marked **Enforcement required** fails the pipeline when it fails, even if the pipeline was set to report only.

Select **Preview** on a gate and pick a project to see the comment a pull request would get right now. Nothing is stored.

Gates marked **Built-in** come with your content packs, for example **No open Critical findings**. Assign them or make one the default like your own. In the gate's **⋮** menu, **Customize** changes a built-in gate for your company everywhere it is used, and **Revert to built-in** brings back the shipped version. Platform administrators can copy one of your own gates into a content pack with **Add to content pack**.

DevOps Managers and organization administrators create gates, and change, delete or make one the default from its **⋮** menu. Everyone else sees them read-only. The default gate and gates assigned to projects can't be deleted.

## A project's gate

The **Quality Gate** tab on a project shows the gate its pull requests are checked against, its conditions, and the project's recent evaluations. DevOps Managers pick another gate there, or go back to the company default.

## Setting up a pipeline

Open **DevSecOps → CI Integrations → Setup**, pick GitHub Actions, GitLab CI or Azure Pipelines, and follow the steps: bind the repository, create a CI token, store it in your CI system, add the check to the pipeline, and block merging if you want to. The page ticks the token step once you have an active token, and the last step once WarSOC has evaluated a pull request. The code to copy already contains your WarSOC address; choose **Fail the job** or **Report only** and replace the values in angle brackets. You need:

1. A **CI token** from the **Tokens** tab, stored as a secret in your CI system (`WARSOC_CI_TOKEN`). Tokens belong to the organization, can only ask for evaluations, and are shown once. Limit a token to some repositories with patterns such as `github.com/acme/*` or `github.com/acme/payments-*` (`*` matches any characters within one part of the address, never a `/`), and revoke it when it's no longer used.
2. The `warsoc-gate` image your organization makes available to its pipelines.
3. To **block merging**, branch protection: require the quality gate job (GitHub required status check, GitLab *Pipelines must succeed*, Azure DevOps build validation policy). WarSOC can't block a merge on its own.

The step's options:

- **enforce**: fail the job when a gate fails. Off, the comment reports the result and the job passes (unless a gate requires enforcement).
- **timeout**: how long to wait for WarSOC, retries included.
- **on-error**: what the job does when WarSOC can't be reached in time or can't evaluate: fail when enforcing, pass otherwise, unless you choose.

## The comment

The pipeline posts one comment and updates it on every push. It shows the result, whether it was enforced, each project's gate with every condition (threshold and actual value), the top open findings with their age, which components have no fresh logs, and a **View in WarSOC** link. It names projects, components and findings, but never host names, addresses or other identifiers, because people who can read the repository may not be WarSOC users.

## Letting WarSOC post the comment

On the **Connections** tab, a DevOps Manager can add a connection to GitHub, GitLab or Azure DevOps with a token (a GitHub fine-grained token with pull request and commit status access, a GitLab access token with the `api` scope, or an Azure DevOps personal access token). WarSOC then posts the comment and a `warsoc/quality-gate` status on the pull request itself, and branch protection can require that status. The token is stored encrypted and never shown again. Use **Test** to check it; Azure DevOps asks for a repository to read.

## Evaluations

**DevSecOps → Evaluations** lists every check, newest first: repository, pull request and branch, the projects and gates, the result, and whether it was enforced and who posted the comment. Filter by part of the repository name or by result. Open one to see the conditions as they were at that moment and the comment exactly as the pull request shows it. Evaluations are kept for 90 days.

A gate counts the same findings as the components' findings gate in [Projects and Components](24-Projects%20and%20Components.md#logging-and-findings-gates), including open critical and high posture findings and alerts from WarSOC detection rules on the components.

## When a gate fails

- The owners of the projects whose gate failed and the DevOps Managers get a notification that opens the evaluation. Running the pipeline again with the same result doesn't notify again; the first passing run afterwards tells them it passes again.
- When a failing gate requires enforcement and the change has to go in anyway, a DevOps Manager or a Security Approver opens the evaluation and selects **Override**, with a reason. The check then passes for that commit, the comment says who overrode it and why, and if WarSOC posts the comment it also updates the pull request's status. A new commit is checked again. The person who opened the pull request can't override its gate.
- The Board posture report shows how many pull requests were checked, passed, failed and overridden in its period, and the **Projects and delivery** report lists every override with who made it and why, for the company or one project (see [Governance and Compliance](21-Governance%20and%20Compliance.md#reports)).

## Settings

The **Settings** tab chooses what a pull request gets when no component is bound to its repository: **Pass with a warning** (the default) or **Fail the check**.

## Roles

- **DevOps Manager** creates and changes gates, assigns them to projects, and manages CI tokens, connections and settings. Organization and platform administrators can do the same.
- Everyone who can read WarSOC sees gates, project gates and evaluations.
- **DevOps Managers** and **Security Approvers** can override a blocking evaluation.

Organization administrators grant the DevOps Manager role in **User Management**.
