# Projects and Components

Projects and Components, under **Inventory** in the top menu, record which applications and initiatives your organization runs and which architecture components each one uses: services, databases, queues, storage, gateways, functions, hosts and SaaS products. A component can belong to several projects, so a shared database is described once and shows up everywhere it is used.

## Projects

Open **Inventory → Projects** to see every project, with its business criticality, owners, number of components, status and last change. Search by name, description, owner or environment, and filter by criticality or by the projects you can edit.

To create one, select **New project**, give it a name (unique in your organization), and optionally a description, business criticality and environments. You become its owner.

A project page has four tabs:

- **Overview** shows the project's details. Owners can change them, add co-owners and add tags (key and value).
- **Components** lists what the project uses and the role each component plays in it. Owners select **Add component** to add an existing component or create a new one. Removing a component from a project removes the project's connections to and from it; the component itself stays in the catalog.
- **Diagram** draws the components and their connections. See *Draw the architecture* below.
- **Activity** lists every change to the project and to the components it uses, newest first.

Deleting a project removes its connections, diagram and activity. Its components stay, and other projects keep using them.

## Components

Open **Inventory → Components** to see the component catalog. Filter by kind or by whether components are shared or unused, and search by name, host, language, tool or identifier.

A component page describes the component:

- **Description**: name, kind, environment, data classification, whether it is exposed to the internet, and its owners.
- **Technology**: the hosts it runs on, programming languages, frameworks, the tool or product, vendor, version, runtime, repository and tags.
- **Bindings**: the identifiers WarSOC sees in your data for this component, such as host names, IP addresses, domains, AWS ARNs, Azure resource IDs, Google Cloud resources, cloud accounts, Kubernetes workloads, cloud identities, databases, data stores, endpoint agent IDs, repositories, container images, application names and SAP system IDs. Each value is checked against its type as you type and again when you save. An IP address binding can also be a range such as `10.20.0.0/16`: WarSOC uses it to recognize the component in detections and searches, but gates and observed traffic need single addresses, so a range alone leaves them **Unknown**.

**Used by** lists the projects that use the component.

A component that a project still uses cannot be deleted: remove it from those projects first.

## Logging and findings gates

WarSOC checks every component against two gates, through its bindings:

- **Logging**: every binding that WarSOC can check for logging has a source that saw it recently, for example an endpoint agent that checked in, network flow logs, the AWS account's telemetry or data-access events. Most sources must have seen it within 72 hours, so a source that delivers in daily batches still counts as logging; asset inventory within 7 days.
- **Findings**: no open critical or high finding on any binding, for example vulnerabilities, endpoint detections, cloud posture findings, data security findings or SAP security detections. Open critical and high posture findings from your [detection rules](26-Detection%20Rules.md#posture-findings) and open alerts from WarSOC detection rules count too, when they name one of the component's hosts, addresses or other bindings. A posture finding accepted in **Alert Center → Findings** shows as accepted here.

Each gate shows one of:

| Mark | State | Meaning |
|---|---|---|
| ✓ | Pass | The gate is met. |
| ✗ | Fail | A finding is open, or no logging source saw the identifier recently. |
| ? | Unknown | WarSOC can't tell: the component has no bindings, its binding types have no data source, or a check could not run. |
| ⚑ | Risk accepted | A security approver accepted the failure for a limited time. |

Some binding types have no data source yet and always report **Unknown** for a gate: repositories, Kubernetes workloads and cloud identities for both gates, and Azure, Google Cloud, domain, container image and application bindings for logging. Add another binding WarSOC can check (a host, IP address, cloud account or resource) to cover the gate. The logging check of an AWS ARN or cloud resource uses its account's telemetry, not the resource's own logging settings.

Where to see them:

- **Projects** shows a **Gates** column; hover a mark for the reasons. **Components** shows the same marks in its **Logs & findings** column, which opens the component's logs and findings.
- A component's **Logs & findings** page (also a button on the component page) lists, for each binding, the data sources that report it, when they last did and how many open critical and high findings name it, then every logging source and finding. A finding opens its search; owners and security approvers can **Re-evaluate**.
- A project's **Overview** tab lists every component's gates. Expand a component to see the findings and logging sources behind them; a finding opens its search, and a host, domain, IP address or SAP system opens its connections. Project owners and security approvers can **Re-evaluate** to check again at once; otherwise results are at most five minutes old.
- A component page shows its own gates, the **Diagram** tab shows them on each component, and the Inventory Map's **Gate status** filter dims the components that don't match.

## Documents and AI discovery

A project's **Documents** tab keeps its design documents and architecture diagrams. Owners drop a file there or choose one: PDF, Word (.docx), PNG, JPEG, draw.io (.drawio) or Mermaid (.mmd, or a Markdown file with a `mermaid` block), up to 5 MB. Visio files are not supported; export the diagram as draw.io, PNG or PDF. Everyone can download a document; owners can delete one unless an approval was made on it.

**Discover components** (owners) reads a document with AI and proposes the project's components and connections:

1. Before it starts, WarSOC says what the model will see. Text is masked first (IP addresses and email addresses are replaced, and put back in the answer). Images and PDFs are sent as they are: they can't be masked. If a document must not leave WarSOC unmasked, don't run discovery on it.
2. The run takes a minute or two. Diagrams (draw.io, Mermaid) are read exactly: AI only adds details, it can't add components the diagram doesn't have. Warnings say what was skipped, for example pages that could not be read or a PDF's vector drawings.
3. **Review.** Each proposed component shows how sure the model is, where the document shows it, and whether it matches an existing component (**Link**) or is new (**Create**). A match by name only says so: check it. Suggested bindings say whether WarSOC's data has **seen** the identifier, has **not seen** it, or can't tell (**unknown**). Accept or skip each row, rename it, change its kind, pick what to link to, set its role in the project and choose its bindings. A connection is only added when both of its ends are.
4. **Apply** shows how many components, bindings and connections will be added, then adds them. You become an owner of the components you create; bindings are added to an existing component only if you own it (otherwise ask its owners). If some rows fail, the run is **Partially applied**: fix what you can and **Retry the remaining rows**; nothing is added twice.

Nothing is added to the inventory until you apply. Adding components to an approved project marks it **Drifted**, like any change.

A component page also shows **Suggested bindings** from its hosts, repository and name, with the same seen badges; owners add one with **Add**.

## Security approvals

A project's **Approval** tab signs its architecture off against live evidence: every component must pass both gates, or have the failure accepted as a risk.

1. **Request** (project owners): **Request approval**, and pick the design document it is made on (from the Documents tab, optional). The request is created even when gates fail; it is then marked **Blocked** with the items that fail. Once an approval names a document, the document can't be deleted, and the evidence records its name and fingerprint.
2. **Review** (users with the security approver role, never the person who requested it):
   - **Accept risk** on one failing item: a finding, or missing logging on a component. Write a justification of at least 20 characters and pick an expiry date, at most 90 days away (30 by default). The item counts as accepted in this project only, until it expires; then it fails again.
   - **Reject** with a comment. The owners can change the project and request again.
   - **Approve**. WarSOC evaluates every gate again at that moment; approval is only possible when everything passes or is accepted.
3. **Evidence**: an approval freezes the gates, bindings and accepted risks into a snapshot with a SHA-256 fingerprint. **Export JSON** downloads it, **Print** prints the tab.
4. **Afterwards**: adding or removing a component, or changing a component's bindings, marks the project **Drifted**. Every hour WarSOC checks approved projects again; a new finding, logging that stopped, or an expired acceptance also marks it **Drifted**. The approval stays until an approver **revokes** it; a new approval returns the project to **Approved**. Owners can **Withdraw** an open request.

Ask **Waryn** about it: "why does Payments fail its gates?", "explain the Order DB component", "is the API → database connection observed?", or, as an approver, "what approvals are waiting for me?". Approvers can also ask Waryn to approve, reject, revoke or accept a risk ("approve Payments"): Waryn checks it and shows a card in the chat with what will happen. Nothing changes until you press **Confirm** on the card, within 10 minutes; the history then shows the decision as made through Waryn.

Approvers find their work under **Inventory → Security Approvals**: open requests, acceptances that expire within 14 days, and drifted projects. WarSOC notifies approvers of new requests, owners of decisions, and both of drift and soon-expiring acceptances. Notifications reach approvers whose role WarSOC's user directory lists; if your organization grants the role through identity-provider rules, check the Security Approvals page.

## Draw the architecture

On a project's **Diagram** tab:

- Drag components to arrange them. The layout is saved for everyone who opens the project.
- To declare a connection, drag from the right edge of one component to the left edge of another, then enter the protocol, port, data classification and a description.
- Select a connection to change or delete it.
- A component used by more than one project shows **Shared** with the number of projects.

Components added after the layout was saved appear beside the arranged ones.

### Observed traffic

**Show observed traffic** (on by default) compares each declared connection with the network flows WarSOC has from the last 7 days:

- **Solid**: traffic was observed. Hover the label for the protocol and port.
- **Dashed**: not observed, although flow logs cover both components.
- **Red**: only blocked traffic was seen.
- **Grey**: unknown. A component has no network address WarSOC can find (bind an IP address, a host or an endpoint agent), or no flow log covers it.
- **Dotted**: traffic between two components of the project that no connection declares. Project owners click it to declare the connection, with protocol and port filled in.

Observed traffic is information for reviewers; it doesn't block an approval. The Inventory Map has the same **Show observed traffic** switch.

## The Inventory Map

**Inventory → Inventory Map** shows every project with the components it uses (dashed lines) and how those components connect (solid lines, labelled with protocol and port).

- Filter by project, business criticality, environment or a tag (`key=value`).
- **Highlight blast radius**: choose a component to highlight every project that uses it and everything in those projects; the rest of the map is dimmed.
- Drag to arrange the map. Your layout is saved for you only; **Reset layout** returns to the automatic layout.
- **Data locations** (with Harbor on): shows the buckets, streams, APIs and Splunk destinations the components on the map write to or read from, as anchor nodes in a column of their own, with dotted arrows labelled *writes* or *reads*. A blast radius highlight includes them. Turn the switch off to hide them.
- Double-click a project or component to open it; double-click a location to open it in Harbor.

## Your projects across WarSOC

WarSOC recognizes your components wherever their bindings show up, and shows which component and project an item belongs to:

- **Report** on the project's page: its approval history, accepted risks, failed checks and Quality Gate overrides in one report, on screen or as a PDF (see [Governance and Compliance](21-Governance%20and%20Compliance.md#projects-and-delivery)).
- **Detections Queue** and each detection: a chip with the component under the entity, and a **Components & projects** panel with owners, business criticality and security approval status.
- **Connections**: the drawer lists the components of the value you opened.
- **Cases**, **Threat Intel** matches and **Marschall** runs show the components they concern.
- **Search** results show a chip next to host, IP, resource, account and other identifier cells.

Hover a chip to see why: the binding it matched (for example *bound Host web-01*), or who linked it. An IP range binding matches every address inside it; an AWS account, Azure subscription or Google Cloud project binding matches every resource in it.

When WarSOC can't see the connection, link the item yourself: on a detection or case, choose **Link to project or component**. Anyone can add a link; the person who added it, the owners of the component or project and organization administrators can remove it.

A project's **Security** tab, and the **Security** section of a component, list everything attributed to it: open and closed detections by severity, posture findings (open and accepted, by severity, with a link to **Alert Center → Findings**), cases, Threat Intel matches, Marschall runs and the items linked by hand.

## Stay informed about your components

Every few minutes WarSOC checks what is new on each component: critical and high detections, critical and high posture findings, Threat Intel matches and open cases. When something new lands on a component, its owners and the owners of its projects get one notification that lists what arrived; open it to go to the component. security approvers are told too when a critical item lands on an approved project, and WarSOC checks that project's gates at once (it only becomes *Drifted* if a gate now fails).

- Binding a component to a host that already has detections tells you about them once.
- Cases get a timeline entry when WarSOC sees that they concern a component.
- To stop these notifications for a component or project, choose **Mute notifications** on its page. Muting doesn't hide anything on the Security tab.

## Ask Waryn about a project

Open Waryn on a project or component page and ask about it without naming it: *What is open on this project?*, *Which detections touch this component?* Waryn reads the same summary as the **Security** tab. Anywhere else, name the project or ask which component an address or host belongs to: *Which project does 10.20.3.4 belong to?* With **Mask data** on, hosts and addresses in the answer are masked; component and project names are not.

When Waryn triages an alert, it checks which components the alert's results touch. An alert on a project marked **critical** is never closed automatically, and the case Waryn opens is linked to the components it found (shown as *Linked by Waryn triage*).

Desktop and coding assistants connected with a personal API token can ask the same: the `get_project_security` and `attribute_value` tools.

## Who can change what

- Everyone with WarSOC access sees all projects, components and the map.
- Any user can create projects and components and becomes their owner.
- A project's owners change the project, its components list, its connections and its diagram. They can add someone else's component to their project, but not change that component.
- A component's owners change its description, technology and bindings.
- Organization administrators can change everything.
- **Security Approver** users will approve project architectures; the role does not let them edit projects or components.

If someone else saves the same project, component or layout while you are editing, WarSOC shows *Changed by someone else, reloaded* and loads the latest version. Make your change again.
