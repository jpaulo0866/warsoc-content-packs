# Streaming Layer

The Streaming Layer brings in data that doesn't already sit in a cloud bucket: syslog from firewalls and switches, webhooks and Splunk HEC from applications, Beats and OpenTelemetry agents, REST APIs, files on hosts, other buckets and Kafka topics. Your own **Cribl Stream** or **Logstash** receives or fetches the events. WarSOC writes the collector's configuration for each stream, and the collector lands the events in one of your buckets. A Data Studio pipeline then reads them like any other source.

WarSOC never receives your events. It only manages the collector objects it creates (all named `warsoc_…`), and leaves the rest of your collector's configuration alone.

## Before you start

- **A collector.** Either a Cribl Stream Leader (Cribl.Cloud or self-hosted) or a Logstash 8 that WarSOC can configure.
- **A bucket to land in.** It must be an S3 bucket that WarSOC discovered in one of your cloud accounts (the connection's **Data sources** tab). Data Studio reads the landed events with that account's role.
- **Permission to write there.** The collector writes with its own AWS identity, or with a role it assumes. Each stream shows the policy statement it needs.
- **Roles.** Organization and platform administrators connect collectors and issue fetcher tokens. Data engineers create, apply, stop and delete streams. Everyone with Data Studio access sees streams and their health.

## Connect a collector

Open **Data Studio → Streams**, switch to **Collectors** and select **Connect a collector**.

- **Cribl Stream.**
  - For a self-hosted Leader, enter its URL and the username and password of a local user with the admin role.
  - For Cribl.Cloud, enter the workspace URL and an API credential's client ID and secret.
  - Name the worker group; leave it empty for a single-instance Cribl.
  - On Cribl.Cloud, mark the group as hybrid if it runs on your own workers. File streams need that, because cloud workers can't read your hosts.
  - The credentials are stored encrypted and never shown again. **Test** signs in and checks the worker group.
- **Logstash.**
  - In **Auto** mode, a small config fetcher runs next to Logstash and pulls WarSOC's files every 30 seconds.
  - **Issue a token** for it on the collector page. The token is shown once.
  - The collector page shows the compose snippet, the one `pipelines.yml` entry to add, and the secrets Logstash needs.
- **Manual mode.** WarSOC writes nothing to the collector. After each apply, download the configuration from **Versions** and load it yourself.

## Create a stream

Select **New stream**, then choose the collector and what it receives or fetches:

| Kind | What it does |
|---|---|
| Syslog | Listens for syslog over UDP, TCP or TCP with TLS (RFC 5424, RFC 3164 or either). |
| Splunk HEC | Listens as a Splunk HTTP Event Collector (Cribl only). |
| Webhook | Listens for HTTP requests on a path. |
| Beats | Listens for Elastic Beats agents. |
| OpenTelemetry | Listens for OTLP logs (Cribl only). |
| REST API | Polls a URL on a schedule; a records path splits a JSON array into one event per element. |
| Files | Reads files on the collector's hosts. |
| Another bucket | Reads objects from another S3 bucket. |
| Kafka | Consumes a topic. |

- **Secrets are names.** Tokens, API keys and Kafka passwords are referenced by the name of a Data Studio secret, never typed into the stream. Cribl gets a copy of the value; Logstash reads `WARSOC_SECRET_<NAME>` from its keystore or environment. On Logstash, webhook senders use HTTP Basic auth with the user `warsoc` and the token as the password.
- **TLS.** Listeners serve TLS from certificate and key files on the collector host. Plaintext syslog and webhooks are allowed but not recommended.
- **Landing bucket.** Pick a bucket from your cloud accounts. Events land under `warsoc-landing/<stream>/`, by day and hour, as gzipped JSON lines. Each line keeps the original event in `_raw` and adds when it was received, the stream, the sending host and your tags.
- **Tags** (`key=value`) travel with every event, for example `vendor=palo-alto`.

A new stream is **Not applied** until you apply it.

## Apply, stop and roll back

- **Apply** sends every stream of the collector as one new version. Cribl gets WarSOC's sources, destinations and routes, then commits and deploys them to the worker group. Logstash gets the files at the fetcher's next pull.
- **States:**
  - **Applying** means Logstash hasn't loaded the new files yet.
  - **Waiting for data** means a manual collector hasn't landed anything since the apply.
  - **Running** means the collector runs the stream.
  - **Degraded** means its destination fails, nothing has landed for a while on a stream that used to land, or Logstash hasn't loaded the version within 10 minutes.
  - **Changed on the collector** means someone edited WarSOC's objects in Cribl.
  - **Apply failed** shows the collector's answer. The previous version keeps running.
  - **Stopped** means the stream is off its collector.
  - Counts WarSOC can't read show as *unknown*, never as zero.
- **Stop** takes the stream off its collector; **Start** puts it back. Events that already landed stay in the bucket.
- **Versions** on the collector page lists every apply. **View** shows the files of a version, and the download button gives them as an archive. **Roll back** runs an earlier version's streams again as a new version.
- **Delete** takes the stream off its collector. Its landed events stay, and Data Studio marks its source as gone.

WarSOC checks every collector and landing bucket every five minutes (Admin Page → Settings → Background jobs). Every stream also appears in the integration catalog (**Integrations**, domain *Streaming Layer*) with the same state and its last landed time; select it to open the stream. When a stream becomes degraded, changed or loses its landing bucket, whoever last applied its collector gets one notification, which opens the stream.

## Turn a stream into a table

On the stream, select **Build a pipeline**. Data Studio opens a pipeline built from the matching template and reading the stream:

- **Syslog streams** go to `warsoc_streaming.syslog_events`. The RFC 5424 header is split into its fields, and lines in another format go to the pipeline's dead letters.
- **Every other kind** goes to `warsoc_streaming.raw_events`, one row per event with the original event text.

Change the parse step to another known format (RFC 3164 syslog, CEF or LEEF) or add your own steps, then deploy it like any other pipeline (see [Data Studio](22-Data%20Studio.md)). In the source picker, streams appear under **Streaming Layer** with their cloud account.

## Ask Waryn

Waryn can list your streams and explain one, including its state, counts, where it lands, the policy it needs and the pipelines that read it. Waryn never changes or applies a stream.

## Troubleshooting

- **Apply failed with a sign-in error.** Edit the collector and enter the credentials again, then select **Test**.
- **A Logstash stream stays Applying.** Check that the fetcher runs and has a valid token (the token list shows when it was last used). Also check the Logstash logs: Logstash keeps running the previous files when it can't load new ones, for example while an S3 output can't deliver.
- **Nothing lands.** Check that the collector's identity has the stream's write policy on the bucket, and that senders reach the collector's port.
- **The stream's source is missing in Data Studio.** A stopped stream's source is shown as not found, and a deleted stream's source as gone. Start or recreate the stream.
