---
title: Jobs
description: "The Jobs folder of the Nomajde menu: re-merge the JD Edwards security, refresh the data dictionary of the Explorer models, check the JD Edwards servers, keep the platform's figures, watch the instances and restart them when told, mail the platform synthesis and the weekly upgrade report, compare a path code with the standard — run on demand with a live log; the AIS jobs that run a report or export a table from Nomaflow, and the sample that copies a JD Edwards table into a Liberty database."
keywords: [Nomajde, jobs, re-merge security, change package, roles, data dictionary, Explorer, refresh, JD Edwards, Server Manager, health check, instances, restart, platform snapshot, capacity, platform synthesis, weekly upgrade report, PDF, back to standard, AIS, report, UBE, export, xlsx]
---

# Jobs

The **Jobs** folder, at the bottom of the Nomajde menu, runs the JD Edwards maintenance jobs on demand without opening Nomaflow. Each entry opens the job's page: its parameters, **Run**, the log followed live, the previous runs with who ran them. See [Run a job from an application's menu](../nomaflow/jobs/run-from-menu.md).

---

## On the Jobs page \{#names\}

In **Nomaflow → Jobs**, the Nomajde jobs are listed inside the *nomajde* application by category, each under its name with its id beneath — see [The Jobs page](../nomaflow/jobs/catalog.md). Each menu entry carries the name of its job.

| Category | Name | Id |
|---|---|---|
| Daily work | Re-merge security (change package) | `nomajde-remerge-security` |
| Analyses | Upgrade 1 — load Oracle's object list | `nomajde-upgrade-load-release` |
| Analyses | Upgrade 2 — analyse a path code | `nomajde-upgrade-collect` |
| Analyses | Compare with the standard | `nomajde-standard-compare` |
| Reports | Platform synthesis report | `nomajde-report-platform` |
| Reports | Weekly upgrade report | `nomajde-report-upgrade` |
| Monitoring | Check the JDE servers | `nomajde-jde-health` |
| Monitoring | Platform snapshot | `nomajde-platform-snapshot` |
| Monitoring | Platform reading (kept answers) | `nomajde-platform-reading` |
| Monitoring | Database snapshot | `nomajde-db-snapshot` |
| Monitoring | Database active sessions sampling | `nomajde-db-sampling` |
| Monitoring | Watch the instances | `nomajde-instances-watch` |
| Tools | Re-merge security (all roles) | `nomajde-remerge-security-all` |
| Tools | Run a JDE report | `nomajde-ais-report` |
| Tools | Export a JDE table | `nomajde-ais-export` |
| Tools | Run the tests | `nomajde-jde-tests` |
| Tools | Copy a JDE table | `nomajde-copy-table` |
| Installation and maintenance | Refresh the data dictionary | `nomajde-dictionary-refresh` |
| Demonstration | Sample cutover plans | `nomajde-cutover-samples` |

The scheduled jobs come with one schedule each, named after the job and switched off: switch it on in **Nomaflow → Jobs** once the job's prerequisites are in place — see [Schedules](../nomaflow/jobs/schedules.md).

## Several JD Edwards \{#environments\}

With several JD Edwards behind the connector, a job works on one environment: the job's **Environment**, else the one picked on the page it was started from — a scheduled run with neither reads the main database. What it keeps is kept for that environment: the health checks, the platform's figures, the instances restarted, the server sizes, the upgrade analysis, the comparison with the standard (see [What Nomajde keeps per environment](./overview.md#environment-kept)). To follow two JD Edwards, give the job a schedule per environment rather than a copy of it.

*Platform reading (kept answers)* needs nothing of the sort: one run keeps a reading for every database of the JD Edwards connector — an environment that cannot be read is named in the run, and the others are kept.

---

## Re-merge security (change package) \{#remerge\}

Re-merges the JD Edwards security — Security Workbench, UDO security, menu filtering — of the parent roles touched by the active change package, each parent once. Run it after applying a package that changed roles or role relationships. Details: [`nomajde-remerge-security`](../nomaflow/bundled-jobs.md#nomajde-remerge-security).

## Re-merge security (all roles) \{#remerge-all\}

Re-merges the security of every active parent role, whatever the change package — after a bulk import, or to recover from a missed re-merge. On a large instance it takes several minutes. Details: [`nomajde-remerge-security-all`](../nomaflow/bundled-jobs.md#nomajde-remerge-security-all).

## Refresh the data dictionary \{#dictionary\}

Creates the dictionary entries the [Data Explorer](./data-explorer.md) models lack, from the JD Edwards data dictionary (F9200 / F9202 / F9210: description, type, decimals, UDC lookup), one scan per table. The labels show at once: no restart.

| Parameter | Meaning |
|---|---|
| **Explorer model (blank = every model)** | One of the Nomajde models, or blank for all. |

The log lists, per model, the tables scanned and the entries created.

## Check the JDE servers \{#jde-health\}

Runs the health check of the JD Edwards servers through Server Manager at once, without waiting for the five-minute schedule, and records the result shown in [Monitoring → JDE Health Check](./monitoring/jde-servers.md). The run fails when an instance did not pass. Details: [`nomajde-jde-health`](../nomaflow/bundled-jobs.md#nomajde-jde-health).

## Platform snapshot \{#platform-snapshot\}

Keeps the platform's figures of the moment, so that their trend can be read in the **Capacity** tab of the [Platform synthesis](./synthesis.md): users online, sessions, instances running, response time and timeouts of the business functions, requests waiting, the enterprise servers' processor (the busiest one's, and each server's under its name) and memory in use and their kernels, the Java heap of the web and AIS instances (used and its maximum), cache, the database's sessions, blocked sessions, load and size, and the day's batch jobs — in error and waiting included. One row per figure in the Nomajde database, kept **400 days**.

Hourly as shipped, **off** until it is turned on. A source that does not answer leaves its figures out of that snapshot and is named in the run; the run fails only when nothing could be read. Read-only on JD Edwards.

## Platform reading (`nomajde-platform-reading`) \{#platform-reading\}

Reads the platform ahead of time — the architecture (in English and in French), the servers, the performance, the main sections of the database audit (instance, size, tablespaces, activity, sessions, redo logs, objects), the capacity and its history, the server sizes and the proposed improvements — and keeps the answers. [Platform synthesis](./synthesis.md) and its pages then open at once on that reading, with the moment it was made; their refresh button still reads live and replaces it for everybody.

Daily at 06:00 as shipped, **off** until its schedule is switched on. A part that fails does not stop the others. With several JD Edwards, one run keeps a reading for each database of the JD Edwards connector. Read-only on JD Edwards. It is in the Jobs folder of the Nomajde menu as **Platform reading (kept answers)**, held by the predefined role **Platform operator**; its schedule is switched on from **Nomaflow → Jobs**. Details: [`nomajde-platform-reading`](../nomaflow/bundled-jobs.md#nomajde-platform-reading).

## Database snapshot \{#db-snapshot\}

Keeps the JD Edwards database's counters of the moment — where its time went, every wait that is not idle, its reads and commits, its processors, each tablespace's room, the statements at work, and each JD Edwards table's physical reads (its indexes and LOBs counted with it, with a fingerprint of its storage that tells a counter that started again). The **Over time** tab of the [Database audit](./monitoring/database-audit.md#over-time) then tells a busy quarter of an hour from the night and says how fast each tablespace fills; the [platform synthesis](./synthesis.md#reads) says where the reads went. Oracle only, from the database's own views: no Diagnostics Pack. Kept **35 days** in the Nomajde database.

Every 15 minutes as shipped, **off** until its schedule is switched on. Read-only on JD Edwards. It is in the Jobs folder of the Nomajde menu as **Database snapshot**.

## Database active sessions sampling \{#db-sampling\}

Looks at the JD Edwards database's active sessions every few seconds for a while — the busy hour —: who (program, module, machine, user), on a processor or waiting on what, which statement, blocked by which session, on which object. It does what Oracle's Active Session History does, by reading the sessions themselves: no Diagnostics Pack. A run is summed up in the [Over time](./monitoring/database-audit.md#over-time) tab of the Database audit, where a run can also be started for 15 minutes to 2 hours and stopped — it then ends at its next sample, keeping what it sampled. Kept **30 days** in the Nomajde database.

| Parameter | Default | Meaning |
|---|---|---|
| **For how long (minutes)** | `60` | 15, 30, 60, 120 or 240. |
| **A sample every (seconds)** | `5` | 5, 10 or 30. |

Weekdays at 09:30 as shipped (*Weekdays at the busy hour*), **off** until its schedule is switched on: set it to the platform's busy hour. Oracle only; read-only on JD Edwards. It is in the Jobs folder of the Nomajde menu as **Database active sessions sampling**.

## Watch the instances \{#instances-watch\}

Watches the JD Edwards instances through Server Manager — every enterprise server, HTML server and AIS server — every **15 minutes** as shipped, **off** until it is turned on. Everything goes through Server Manager's REST API: nothing is installed on the JD Edwards servers.

### What it checks \{#instances-watch-checks\}

For each instance: its state, and for a running instance the console's own health checks (the port, the login, an application, a report…). An instance is **ok**, **unhealthy** (a check failed, with the console's message), **stopped**, or **not checked** (its health could not be read). What is wrong is kept in the Nomajde database for 90 days, and **the run fails** when something is still wrong at its end — the message names each instance and why — so the job's alert goes out.

The console's check of an enterprise server runs a report each time: keep the schedule reasonable.

### Restart and start: two questions \{#instances-watch-cure\}

The job can also cure. Two questions at launch, both **no** as shipped:

| Question | When **yes** |
|---|---|
| **Restart an instance whose health checks fail** | An unhealthy instance is stopped, Server Manager is asked until it says it is stopped, then it is started and asked until it runs. An instance that does not stop is not started again. |
| **Start an instance found stopped** | A stopped instance is started — leave it on **no** when instances are stopped on purpose. |

Each wait lasts up to five minutes. The same restart is the row action **Restart this instance** of the *JDE instances* screen — see [Server Manager](./monitoring/server-manager.md).

### Guard rails \{#instances-watch-guards\}

A restart is never repeated in a loop:

- **at most one instance per run**, enterprise servers first; the others are left for the next run, and the run says so;
- an instance restarted or started — or whose restart failed — **less than an hour ago** is not restarted a second time: the restart did not cure it, the run fails and says that a person must look.

### Health checks that count \{#instances-watch-checks-that-count\}

**Health checks that count (blank: all — e.g. Login, Port Test, BSFN)** names the checks to follow, separated by commas. Leave out a check that fails for a reason a restart does not cure — a certificate, a report server that is not installed: it would otherwise mark the instance unhealthy at every run.

---

## Documents by mail \{#reports\}

Two jobs make a PDF document — in French or in English — and send it by mail with the file attached. Both are **off** as shipped: turn them on once the mail settings are in place, or run them by hand. The same documents come from a button on their page and from the **Reports** page.

### Platform synthesis report \{#report-platform\}

The platform synthesis as a document: what slows the platform down and what to do — the causes found by written rules, the heaviest first, and the action plan with owners — then the architecture on a landscape page with each server's size, the capacity, what could be improved and, when asked, the target on Oracle Cloud Infrastructure with its estimate (see [OCI target](./monitoring/oci-target.md)); last, what the reading could not see. A source that did not answer is said in the document. Monthly as shipped (the 1st at 07:00), mailed with the file attached to the users of the **Platform operator** role. The same document is **Get the report (PDF)** on the [Platform synthesis](./synthesis.md#report) page.

| Parameter | Default | Meaning |
|---|---|---|
| **Language** | `fr` | `fr` or `en`. |
| **Customer name on the cover** | blank | Written on the cover. |
| **With the OCI estimate** | `no` | `yes` adds the OCI target and its estimate. |

### Weekly upgrade report \{#report-upgrade\}

Not the list of the objects: **what moved this week, and what comes next** — see [Weekly upgrade report](./upgrade/analysis.md#weekly-report). The job first keeps the week's figures, so that each report says what moved since the last one, then makes the document and mails it to the users of the **Developer** role. Every Monday at 07:00 as shipped. The same document is **Weekly report (PDF)** on [Prepare for upgrade](./upgrade/analysis.md).

| Parameter | Default | Meaning |
|---|---|---|
| **Language** | `fr` | `fr` or `en`. |
| **Path code (blank: the one analysed last)** | blank | The upgrade analysis the report reads. |
| **Customer name on the cover** | blank | Written on the cover. |

---

## Upgrade and tests \{#upgrade-tests\}

The two jobs of the upgrade analysis are started from the **Prepare for upgrade** page, with **Load Oracle's list** and **Run the analysis** — see [Prepare for upgrade](./upgrade/analysis.md#steps). The analysis finds by itself where the path code's central objects are — JD Edwards says it — and, when Nomasx-1 collects several JD Edwards, the one it collects from the same database; the two parameters remain for an installation where these answers are wrong. **Tests → Run the tests** sits in the Tests folder of the menu — see [Non-regression tests](./tests.md#job).

## Compare with the standard \{#standard-compare\}

Compares every standard object a path code holds as changed, and every copy of a standard object, with Oracle's own in another path code — `PS920`, Oracle's objects as delivered, or any other —, record by record, and keeps the verdict of each: which are identical and can go back to standard, which differ and by how much. The result is read on [Back to standard](reviews/back-to-standard.md), whose **Compare again** button opens this job with its values filled in.

| Parameter | Default | Meaning |
|---|---|---|
| **Path code to examine** | `PD920` | The path code whose changed objects and copies are compared. |
| **Path code to compare with (PS920: Oracle's objects as delivered — or another)** | `PS920` | The reference. |
| **Connector of that path code, when it is not installed in the database examined** | blank | A SQL connector of the installation, when the reference path code sits in another database — see [A pristine in another database](reviews/back-to-standard.md#pristine-elsewhere). Blank: the database examined. |

No schedule: run it when needed, before an upgrade for instance. Read-only on JD Edwards; comparing a path code again replaces what was kept for it in that environment.

---

## JD Edwards AIS jobs \{#ais\}

Two jobs reach JD Edwards through its AIS server (connector `ais_connection`). They are not in the Nomajde menu: they are run from **Nomaflow → Jobs** with **Run with parameters**, or copied into a job of their own with fixed parameters and a schedule.

| Job | What it does | Parameters asked at launch |
|---|---|---|
| [`nomajde-ais-report`](../nomaflow/bundled-jobs.md#nomajde-ais-report) | Runs a JD Edwards report (UBE) and waits until it is done; the run fails when the report ends in error or is still running after the time limit. | **Report**, **Version** (`XJDE0001` by default), **Queue**, **Processing options (JSON)**. |
| [`nomajde-ais-export`](../nomaflow/bundled-jobs.md#nomajde-ais-export) | Exports a table or a business view to an xlsx file of the run, with AIS's column titles as headers; the file is sent to whoever started the run and stays downloadable from the run detail. | **Table** or **Business view**, **Columns**, **Conditions (JSON)**, **Max rows** (`5000` by default). |

The same AIS calls — and a few more: count rows, call a business function, run an orchestration, start or stop the scheduler — are available as Python steps of a job and as screen actions: see [the AIS steps](../nomaflow/bundled-jobs.md#ais-steps). Two of them keep several forms open in one JD Edwards session — a flow over several forms, one row of a grid: see [Several forms in one session](./ais/services.md#flow).

---

## Copy a JDE table \{#copy-table\}

*Copy a JDE table* (`nomajde-copy-table`, under **Tools**) is a sample, not in the Nomajde menu: it copies one JD Edwards table into a Liberty database, for a table a report or a screen needs on the Liberty side — a custom `F55…` table, say. The Nomajde pages and screens read JD Edwards directly and need no copy.

To use it, **Clone** it in **Nomaflow → Jobs**, then in the clone's `copy` step:

- set the **source** table, with its schema as the JD Edwards pool names it — `#SCHEMA.DTA#` for the business data, `#SCHEMA.CTL#` for the control tables…;
- set the **target** connector, schema and table.

Each run replaces the target with a full copy; a failed run leaves the previous copy in place. The source is read in the environment the job runs in — its **Environment**, else the one picked on the page it was started from —, so `#SCHEMA.DTA#` is that environment's own library. Shipped without a schedule. Details: [`nomajde-copy-table`](../nomaflow/bundled-jobs.md#nomajde-copy-table).

---

## Who may run them \{#access\}

An entry shows to whoever may run the job: a role that sets the entry — or its folder — to **Read and change**, or that holds the `job:<id>` permission (rule type **Job** in its [**Other access**](../framework/build/secure/roles-and-permissions.md#other) tab). **Read** alone never shows it: reading never starts anything. Each person who may run the job sees every run of it, not only their own. As shipped, the **Platform operator** role runs *Platform snapshot*, *Platform reading*, *Database snapshot*, *Database active sessions sampling* — and may stop a sampling run from the Database audit — and *Platform synthesis report*; the **Reader** runs the two reports only; *Watch the instances*, which may restart or start an instance, is the **Administrator**'s; the **Developer** role runs *Weekly upgrade report* and *Compare with the standard*; the **Administrator** runs them all — see [Predefined roles](./overview.md#roles).
