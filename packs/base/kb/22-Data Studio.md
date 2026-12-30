# Data Studio

Data Studio turns the data sources WarSOC discovered in your cloud accounts into WarSOC tables, and can send the same records to other tools such as Splunk. You design a pipeline on a canvas; WarSOC builds it and runs it on your own data platform (Databricks first), so your data stays in your platform.

## Before you start

- **A Data Platform that runs pipelines.** An administrator connects your Databricks workspace or PostgreSQL database on **Admin → Data Platforms** and selects **Run pipelines here**. Pipelines then deploy to it while dashboards keep reading what they read today, so the tables can fill up first: to Databricks itself, or for PostgreSQL to your own Vector or Spark cluster, which reads your sources and writes the database (see the Admin Guide). **Use for dashboards** makes dashboards, search and alerts read the platform; a platform used for dashboards also runs pipelines when no other platform is set to.
- **A discovered source.** WarSOC discovers the sources in your cloud accounts (each connection's **Data sources** tab). Building a pipeline on a source registers it for you.
- **Or a stream.** Syslog, webhooks, APIs and other feeds that don't land in a bucket by themselves come in through your Cribl or Logstash collectors on **Data Studio → Streams**: they land in a bucket of yours, and **Build a pipeline** on the stream starts a pipeline that reads them. See [Streaming Layer](31-Streaming%20Layer.md).
- **Or a Harbor location.** Places your organization registered in **Data Studio → Harbor** (buckets, streams, APIs, Splunk) can be picked on an input or Splunk step instead of entering their details, and a project's **Data** tab builds a pipeline from any of its locations. See [Harbor](40-Harbor.md).
- **The Data Engineer role.** Only data engineers create, change, preview and deploy pipelines. Everyone else with access sees pipelines and their health.

## Create a pipeline

1. Open **Data Studio** in the top menu and select **New pipeline**, or **Build** on a source under **Ready to build**. From a cloud connection's **Data sources** tab, **Build pipeline in Data Studio** does the same for that source.
2. Name it, pick the source (grouped by cloud account; the bucket and folder it delivers to are shown under it), and choose the suggested template (for example *AWS VPC Flow Logs to network flows*) or start blank.
3. The editor opens with the pipeline's steps on the canvas.

Organization administrators can share a pipeline as a template: the package icon on its card (**Add to content pack**) copies it into a content pack without its source, so whoever uses the template picks their own. Organization tables can be added the same way from **Tables**.

## Build it on the canvas

- **Inputs** read files from object storage. Compressed files (gzip, bzip2, zstd, snappy) are read as they are; choose how records are laid out: one per line, a JSON array per file, CSV (quoted values may hold commas, quotes and line breaks; fields are taken in file order and the header can propose their names), Parquet or Avro. Fields can be text, whole or decimal numbers, true/false, timestamps or dates. **Stream** inputs read messages from Amazon Kinesis, Amazon SQS, Azure Event Hubs, Google Pub/Sub or Kafka, and **HTTP API** inputs poll an HTTPS endpoint; each message or response is read like a file. Not every platform reads every source: the step shows an error when yours doesn't. See *What each pipeline runtime runs* in the [Admin Guide](09-Admin%20Guide.md#what-each-pipeline-runtime-runs) for the full list.
- **Transforms** shape the records: **Parse** splits text into typed fields, **Validate** checks fields and quarantines bad records, **Derive** adds computed fields, **Filter** keeps matching records, **Map to table** shapes records into a WarSOC table with one expression per column, **Union** merges several inputs into one stream, **Route** sends each record down the first branch whose condition matches, **Lookup** adds columns from one of your lookup tables, **Dedupe** drops repeated records within a file, and **Explode** turns each element of a JSON array, even several arrays deep, into its own record (for example one record per flow tuple of an Azure NSG flow log). Pipelines that start from a **WarSOC table** (a table your pipelines already publish) can also **Join** two inputs (matching records, every left record, or left records with or without a match), **Aggregate** (count, sum, average, minimum and maximum, whether any or every record matches, and the distinct texts joined into one, by group and with conditions), **Keep top** (the first records of each group in an order) and **Select fields** (keep, rename and compute fields); their results are recomputed on every run. These pipelines run on Databricks and on Spark; on Spark a run replaces the table in one step, so dashboards never see it half written. Vector does not run them.
- **Outputs** decide where records go: a **WarSOC table** the dashboards read (each run either appends new records or replaces the table with the newest batch, the files under the highest `batch=<date>` folder), a **Dead letter** table for rejected records with the reason, or **Splunk HEC**.
- Connect steps from left to right. Each step has one input (a **Union** takes several; a **Join** has a left and a right connection point; a **Route** has one connection point per branch), and a step can feed several outputs: for example, all flows go to the WarSOC table while only rejected flows go to Splunk.
- Select a step to configure it. The inspector lists the fields arriving at the step, which you can use in expressions such as `action == "REJECT" and dst_port in (22, 3389)`. Expressions can also use the current time (`now()`), time arithmetic (`date_add(event_time, -15, "minute")`, `date_diff("hour", start, end)`), text patterns (`like(host, "web-%")`, `matches(path, "^/api/")`), `least`, `greatest`, `nullif`, `md5`, and list membership (`list_contains(allowed, ";", value)` is true when value is one of the `;`-separated items).
- **Known formats.** On a **Parse** step, pick a **Known format**: AWS (VPC Flow Logs, CloudTrail, ALB access logs, WAF, Route 53 Resolver, GuardDuty, Security Hub), Azure (Activity Log, Key Vault audit logs, Entra ID sign-in logs), Google Cloud (Cloud Audit Logs, VPC Flow Logs, Cloud DNS, HTTP(S) Load Balancing with Cloud Armor), and the security products WarSOC integrates with (Checkmarx, Snyk, CrowdStrike, Wiz, BigID and more). Formats that fit your source are listed first. Product formats marked *sample-based* are taken from sample data: check their fields against your own records. The step gets every field with its type and description, and the source is set to read the format's layout.
- **Auto-fill columns.** On a **Map to table** step, **Auto-fill columns** proposes an expression for each empty column: from the known format's mapping, fields with the same or a similar name, the integration's mapping, and your tenant. Columns you filled stay as they are; review the proposals before saving.
- **Schemas.** **Schemas** in the toolbar lets you search every known format and WarSOC table, with field descriptions and an example record. Click into an input of the step panel, then **Insert** a field.
- Problems are shown on the step they belong to. **Save draft** keeps your work even while it still has problems.

## Tables and columns of your own

Pipelines write WarSOC's tables, such as `network_security.ns_flows`. Choose **Tables** on the Data Studio page to see every table, its columns and the pipelines that use it. Search by table or column name, and choose **Yours** to see only what your organization added.

- **Add a field to a WarSOC table.** Open the table and choose **Add columns**. Name each column, pick its type and say what it holds. WarSOC's columns stay as they are; yours follow them. Map to them in a pipeline, and the next **Check setup** adds them to the table on your data platform. Other organizations do not see your columns.
- **Create a table of your own.** Choose **New table**. Under **Schema**, pick **New schema…** and name it, or pick an existing schema. Then name the table and add its columns. A new schema is created on your data platform when a pipeline that writes the table is set up. Choose a time column, a timestamp or date that dates each row, unless the table holds reference data. The table then appears wherever a pipeline picks a table.
- **Change or remove it.** While no pipeline uses a table, you can change any of its columns or delete it. Once a pipeline maps to it, writes it or reads it, you can only add columns, so the pipeline keeps working. Deleting a table or your columns removes only their definition: the data on your platform stays.

## Lookup tables

Lookup tables hold small reference data, such as asset owners or known-bad addresses, for the **Lookup** step. Under **Lookup tables** on the Data Studio page, choose **Upload CSV**: the first line names the columns and the first column is the key, unique per row. Check the type of each column, then upload. A table holds up to 10,000 rows. Replacing a table does not change deployed pipelines: they keep the rows they were deployed with until you deploy them again.

## Load the WarSOC sample datasets

The templates named **Dataset: …** (27 of them, one per dataset package such as *SAP RFC* or *Cloud Security Posture*) load WarSOC's sample datasets from CSV exports in an S3 bucket into your data platform. Choose the bucket that holds the exports as the source and the dataset under **Start from**. They are not suggested for other buckets. Each run replaces every table with the newest export.

The templates named **Dataset views: …** (one per schema, some in numbered parts) then rebuild the datasets' views, such as the SAP modules' detection views and the cross-module SAP views, from those tables. They start from WarSOC tables and need no source. Deploy them after the **Dataset: …** pipelines have run once; a template whose description says "Run it after" reads views another one publishes, so deploy that one first.

## Run a pipeline on a schedule

Choose the **Schedule** button next to the pipeline's name, pick how it runs and deploy. Your
Databricks platform then starts the pipeline on that schedule, through a Databricks job named after
the pipeline, even when WarSOC is not open. All times are UTC.

- **Off**: the pipeline runs when you deploy it, and not again.
- **Daily**: every day at the time you set.
- **Cron**: whenever a cron expression matches, written as *minute hour day-of-month month
  day-of-week*. For example, `0 */6 * * *` runs every six hours, `0 6 * * 1-5` runs on weekdays at
  06:00, and `0 0 1 * *` runs on the first of every month. Day and month names work too
  (`30 3 * * SAT,SUN`), as do the shortcuts `@hourly`, `@daily`, `@weekly` and `@monthly`. Choose
  a preset to start from one.

The popover checks the schedule as you type and lists its next five runs. A pipeline can start at
most every 5 minutes, and a cron expression may limit the day of the month or the day of the week,
but not both. Turn the schedule off and deploy to stop the scheduled runs. Pausing or undeploying
the pipeline suspends its schedule too.

The **Dataset: …** templates run between 02:00 and 02:45 UTC, after the daily export of the sample
datasets, and the **Dataset views: …** templates after them. Other runtimes don't schedule
pipelines yet.

## Preview on real records

1. Select the input step and choose **Capture sample**. WarSOC reads up to 200 records from the newest files of the source. The sample is kept for 24 hours.
2. Select any step and choose **Preview** to see what it passes on, or switch to **Records in** to see what it receives. On **Parse** and **Validate**, tick **show rejected records** to see what they reject and why.

The preview runs on your data platform, with the same rules the deployed pipeline uses. Outputs never send anything during a preview.

WarSOC reads a sample of object storage, Kinesis streams and HTTP APIs itself. For SQS queues, Event Hubs, Pub/Sub subscriptions and Kafka topics, choose **Upload sample** and pick a file of messages instead (one message, or one per line; at most 4 MB): reading those would take the messages from your pipeline.

## Deploy

1. Choose **Check setup**. WarSOC lists what your platform needs to read the source with your cloud account's role (the same role as on the Cloud Accounts page) and to write the tables, with the exact command or policy for anything missing. If your Data Platform is in *Auto* mode, **Set up automatically** creates what WarSOC may create; the trust statement for the role is always added by you.
2. Choose **Deploy**. WarSOC saves this design as a new version and starts it on your platform. If a deploy fails, the previous version keeps running.
3. The status panel shows the latest run and the records each output wrote. After the first successful run, the WarSOC table (for example *network_security.ns_flows*) is readable by the dashboards.

Deploying runs in the background: the status panel shows *Deploying version N…* until your platform has taken it, then the version and its runs. The pipeline list shows each pipeline's last run and the rows each output wrote. If a run fails, the person who deployed it gets a notification with a link to the pipeline. The status panel also lists the versions and which one runs.

**Roll back** returns to the previous version. **Pause** (in the **⋯** menu next to **Deploy**) stops a running pipeline and its schedule but keeps its version: the pipeline shows **Paused vN**, and **Resume version N** runs that same version again, continuing from where it stopped, even if you have edited the draft since. **Undeploy** stops the pipeline; the tables and their data stay. **Delete pipeline** (in the same menu, or the **⋯** on the pipeline's card in the list) removes the pipeline with its versions; a deployed pipeline is stopped first, and the tables it wrote keep their data.

## See the code WarSOC deploys

Choose **Code** in the editor's toolbar to see what WarSOC generates from the pipeline for your
data platform: Lakeflow SQL on Databricks, a Vector configuration or Spark SQL on PostgreSQL
platforms. **Draft** is the next version as it would deploy, **Deployed** is the running version,
and **Changes** shows the lines your next deploy changes. Unsaved edits are saved first. If the
draft has errors, the dialog lists them and still shows the deployed code.

## When the pipeline was changed on your platform

WarSOC compares a deployed Databricks pipeline with the version it deployed every time it checks
the pipeline's status. That covers its settings, its code files and its schedule job. If someone
changed one of them in the Databricks workspace, or deleted it, WarSOC warns you:

- The editor shows **Changed on your data platform** with the number of differences. **Review**
  lists each one with the deployed and the current value, and a line-by-line comparison for code.
- The pipeline's card in the list says so too, and the **Drift** filter lists every such pipeline.
- The person who deployed the pipeline gets one notification when the change is first found.

**Redeploy version N** puts the deployed version back. To keep a change made on the platform, make
it in the pipeline here instead and deploy a new version: your next deploy replaces anything changed
on the platform.

## Work on many pipelines at once

On the Data Studio page, tick the pipelines you want, or use the checkbox at the top to select every
pipeline shown. The filters (**Running**, **Paused**, **Drift**, **Not deployed**) narrow the list
first. Then choose an action: **Deploy**, **Pause**, **Resume**, **Redeploy**, **Undeploy** or
**Delete**. Each button counts the selected pipelines it applies to, and the confirmation lists the
pipelines it skips. Afterwards you see the result of each pipeline: one that fails, such as a draft
with errors, doesn't stop the others.

## Ask Waryn

Select **Ask Waryn** in the editor's toolbar, or the sparkle on a step, to have Waryn explain the pipeline or a step, or help fix its errors. Waryn sees the pipeline and the step you have open.

- Everyone with access can ask Waryn what a pipeline does, which fields each step passes on and why a step shows an error.
- Data engineers can also ask Waryn to change the draft (for example *add a filter that keeps only accepted flows*), start a new pipeline from a source, or preview a step on the sample you captured. The canvas reloads with Waryn's change.
- Waryn only changes the draft of the pipeline you have open. It never deploys: you review the change, preview it, and choose **Deploy** yourself.

## Send records to Splunk

Add a **Splunk HEC** output, enter the collector URL and index, and store the HEC token under a name (for example *splunk-prod*). The token is stored encrypted and only its name is used in the pipeline. Each event carries a `warsoc_event_id` field, so Splunk searches can remove duplicates if a batch is sent twice.

## Troubleshooting

- **The sample says WarSOC's role cannot list or read a bucket.** The cloud connection's role needs read access to the log bucket (`s3:ListBucket` and `s3:GetObject`). Ask your cloud administrator.
- **Setup lists a missing storage location.** Run the command it shows on your data platform, or ask an administrator to switch the Data Platform to *Auto* mode with a storage credential.
- **A run fails with a storage access error on your data platform.** Your platform cannot write the catalog's storage from pipelines. Ask your data platform administrator to check the catalog's storage location and its access from serverless pipelines.
- **A source shows "not found by the last discovery run".** Discovery did not see it last time; the pipeline still runs. If it was deleted, the next runs mark it *gone* and the pipeline asks you to pick another source before you deploy.
- **Setup says a source location changed.** The flow log or trail now writes to another bucket or folder. Deploy again so the pipeline reads the new place.
- **Setup still says Databricks cannot use the role right after you changed it.** IAM changes take up to a minute to reach Databricks. Wait a minute and choose **Check setup** again.
- **The dashboards are empty after a deploy.** The tables are published after the first successful run; open the status panel to see whether it has finished.
