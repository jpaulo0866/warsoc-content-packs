# Harbor

Harbor is where your organization registers every place its data comes from or goes to: buckets, Streaming Layer streams, Kinesis, SQS, Event Hubs, Pub/Sub and Kafka streams, HTTP APIs WarSOC polls, and Splunk. Register a place once, link it to the applications that use it, and build Data Studio pipelines from it.

## Open Harbor

Open **Data Studio** and select **Harbor**. The list shows your registered locations; **Suggested** shows the places WarSOC found for you and **Retired** the ones no longer in use. Select a location to see its address, the components linked to it, their projects, and the pipelines that use it.

## Register a location

Data engineers and administrators register locations.

1. Select **Register a location**.
2. Choose the kind. Buckets, Streaming Layer streams and cloud streams are picked from the sources WarSOC discovered in your cloud accounts; Kafka topics, HTTP APIs and Splunk are entered by hand. Passwords, tokens and keys are never typed here: choose one of your stored Data Studio secrets.
3. Optionally choose a **Known format**. It suggests templates and fills the parse step when a pipeline is built from the location.
4. Select **Register**, then **Test** to read a sample from it.

## Suggestions

WarSOC suggests locations from the sources a discovery run finds, the streams you apply on **Data Studio → Streams**, and the addresses your pipelines already have typed in. Open **Suggested**, check a suggestion and select **Accept**, or **Dismiss** it. To handle many at once, tick the suggestions (or the box above the list for the whole page) and select **Accept** or **Dismiss**; with none ticked, **Accept all** and **Dismiss all** act on every suggestion your search and kind match, after you confirm. A dismissed suggestion moves to **Retired** and is never suggested again; **Restore** brings it back. When pipelines have the accepted address typed in, **Use in N pipelines** points their drafts at the location; deployed pipelines change at their next deploy.

## Link locations to components

The owners of a component, and administrators, link it to the locations it **writes to** or **reads from**: on the component's page under **Data locations**, or from the location in Harbor with **Link a component**. Links show up on the component's projects, and on the **Inventory Map** when its **Data locations** switch is on.

## Build pipelines from a project

A project's **Data** tab lists the locations of its components. On a source, **Build pipeline** creates a pipeline in the project that already reads the location, starting from a fitting template or from the location's known format. The tab also lists the project's pipelines and offers **Add to this project** for pipelines that read its locations from outside it.

## Change, retire or delete a location

- **Edit** changes the address. Pipelines that use the location pick up the change at their next deploy; until then Harbor marks them **Redeploy needed**.
- **Retire** keeps pipelines that use the location running, with a warning, and stops offering it for new ones. The owners of linked components are notified. **Restore** brings it back.
- **Delete** is only possible when no pipeline uses the location.

## In the pipeline editor

Input steps and Splunk outputs can use a location instead of typed-in details: pick one from the step's **Location** list, where your project's locations come first. A step with typed-in details offers **Register as location**; **Detach** copies a location's details back into the step. The **Project** chip in the editor's header puts the pipeline in a project.

## Ask Waryn

Waryn can list your locations and explain one, including the components linked to it and the pipelines that use it.
