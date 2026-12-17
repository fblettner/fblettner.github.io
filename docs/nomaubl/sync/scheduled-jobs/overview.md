---
title: Scheduled jobs
description: "NomaUBL's Scheduled jobs screen — every job the server runs on a schedule (platform import and status retrieval, e-reporting cycle and acknowledgements, payments received sent as 212, status acknowledgements, received invoices, batches, digests, automatic resends, lifecycle checks, retention, usage report) live, grouped by kind, with Run now, Run history, Pause / Resume and each job's editor — plus the Nomaflow jobs that drive NomaUBL."
keywords: [NomaUBL, scheduled jobs, scheduler, batch jobs, polling, platform import, status retrieval, e-reporting acknowledgements, payments received, 212 Encaissée, status acknowledgements, CDAR, daily digest, automatic resend, lifecycle check, retention purge, run now, run history, pause, Nomaflow, BI Publisher, watched folders, JD Edwards, SAP, NetSuite, custom ERP]
---

# Scheduled jobs

**Sync → Scheduled jobs** lists **every job NomaUBL's server runs on a schedule**, one line each, read again every ten seconds: the platform polls (import, status retrieval, received invoices), the e-reporting cycle and its acknowledgements, the payments sent as statuses and their acknowledgements, the batch document jobs, the digests, the automatic resends, the lifecycle checks, the retention purge and the usage report. Each line says when the job runs, how it stands and when it runs next; from the same line a job is run now, its runs read, paused, or opened in its editor.

The *Scheduler* card of the [IT dashboard](../../application/tech-dashboard.md) counts the same jobs. NomaUBL's jobs can also be started and planned as [Nomaflow jobs](#nomaflow-jobs).

---

## At a glance

<svg viewBox="0 0 1200 422" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nljobs-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nljobs-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nljobs-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nljobs-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="372" rx="14" fill="url(#nljobs-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Scheduled jobs</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">NomaUBL's scheduled jobs: when each runs, how it stands, its last and next run.</text>
  <rect x="240" y="88" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M242.5,93.5 L244.8,95.8 L248.8,91" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="257" y="97" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Live (every 10 s)</text>
  <rect x="240" y="108" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="270.5" y="122.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">New job</text>
  <rect x="309" y="108" width="170" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="319" y="122.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">Search…</text>
  <rect x="770" y="84" width="150" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="771" y="85" width="44" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="793.0" y="99.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">List</text>
  <line x1="816" y1="89" x2="816" y2="103" stroke="#334155" strokeWidth="1"/>
  <text x="842.0" y="99.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Table</text>
  <line x1="868" y1="89" x2="868" y2="103" stroke="#334155" strokeWidth="1"/>
  <text x="894.0" y="99.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Chart</text>
  <rect x="240" y="144" width="720" height="92" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="160" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">▾ Poll</text>
  <text x="299.28" y="160" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">2</text>
  <line x1="240" y1="168" x2="960" y2="168" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="183" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Platform import</text>
  <text x="254" y="195" fill="#64748b" fontSize="8.5" fontFamily="ui-monospace, monospace">import</text>
  <text x="480" y="189" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="600" y="177" width="27" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="613.5" y="188.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">On</text>
  <text x="690" y="189" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">every 5 min</text>
  <text x="820" y="189" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">in 3 min</text>
  <text x="890" y="189" fill="#94a3b8" fontSize="11" fontFamily="system-ui, sans-serif">▶  ↺  ⏸  ⚙</text>
  <line x1="240" y1="202" x2="960" y2="202" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="217" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Status retrieval</text>
  <text x="254" y="229" fill="#64748b" fontSize="8.5" fontFamily="ui-monospace, monospace">status</text>
  <text x="480" y="223" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="600" y="211" width="46" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="623.0" y="222.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Paused</text>
  <text x="690" y="223" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">every 15 min</text>
  <text x="820" y="223" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="890" y="223" fill="#94a3b8" fontSize="11" fontFamily="system-ui, sans-serif">▶  ↺  ⏵  ⚙</text>
  <rect x="240" y="246" width="720" height="58" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="262" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">▾ Batch</text>
  <text x="305.16" y="262" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">1</text>
  <line x1="240" y1="270" x2="960" y2="270" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="285" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Nightly invoices</text>
  <text x="254" y="297" fill="#64748b" fontSize="8.5" fontFamily="ui-monospace, monospace">fetchAll.invoices</text>
  <text x="480" y="291" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="600" y="279" width="27" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="613.5" y="290.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">On</text>
  <text x="690" y="291" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">daily at 02:00</text>
  <text x="820" y="291" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">in 14 h</text>
  <text x="890" y="291" fill="#94a3b8" fontSize="11" fontFamily="system-ui, sans-serif">▶  ↺  ⏸  ⚙</text>
  <rect x="240" y="314" width="720" height="58" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="330" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">▾ System</text>
  <text x="311.04" y="330" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">1</text>
  <line x1="240" y1="338" x2="960" y2="338" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="353" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Retention</text>
  <text x="254" y="365" fill="#64748b" fontSize="8.5" fontFamily="ui-monospace, monospace">retention</text>
  <text x="480" y="359" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="600" y="347" width="27" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="613.5" y="358.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">On</text>
  <text x="690" y="359" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">once a day</text>
  <text x="820" y="359" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">in 20 h</text>
  <text x="890" y="359" fill="#94a3b8" fontSize="11" fontFamily="system-ui, sans-serif">▶  ↺  ⏸  ⚙</text>
  <rect x="20" y="82" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="97" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Live list</text>
  <text x="30" y="110" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">read again every 10 s</text>
  <line x1="200" y1="99.0" x2="240" y2="92" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nljobs-arrow)"/>
  <rect x="20" y="128" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="143" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">New job</text>
  <text x="30" y="156" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">batch, digest, resend, check</text>
  <line x1="200" y1="145.0" x2="250" y2="119" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nljobs-arrow)"/>
  <rect x="20" y="194" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="209" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Grouped by kind</text>
  <text x="30" y="222" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">poll, batch, digest, retry…</text>
  <line x1="200" y1="211.0" x2="254" y2="156" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nljobs-arrow)"/>
  <rect x="20" y="284" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="299" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Name over its id</text>
  <text x="30" y="312" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a click opens its form</text>
  <line x1="200" y1="301.0" x2="254" y2="183" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nljobs-arrow)"/>
  <rect x="1000" y="82" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="97" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">List · Table · Chart</text>
  <text x="1010" y="110" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the same rows, three views</text>
  <line x1="1000" y1="99.0" x2="922" y2="96" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nljobs-arrow)"/>
  <rect x="1000" y="164" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="179" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">State</text>
  <text x="1010" y="192" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">On · Paused · Running · Off</text>
  <line x1="1000" y1="181.0" x2="629" y2="185" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nljobs-arrow)"/>
  <rect x="1000" y="254" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="269" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Row buttons</text>
  <text x="1010" y="282" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">run now · history · pause · settings</text>
  <line x1="1000" y1="271.0" x2="920" y2="185" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nljobs-arrow)"/>
</svg>

---

## The jobs

| Kind | Jobs | Trigger set in |
|---|---|---|
| **Poll** | *Platform import* (invoices waiting for the platform, status `9906`), *Status retrieval* (lifecycle events), *E-reporting* (generation and submission of the due e-reports), *E-reporting acknowledgements* (what became of the e-reports deposited), *Payments received (212)* (payments read from the ERP and sent as statuses — see [Statuses sent](../statuses-sent.md)), *Status acknowledgements (CDAR)* (what became of the statuses sent), *Received invoices* (supplier invoices received on the platform). | The job's editor: an interval in minutes, plus the quiet window for the import and the status retrieval. |
| **Batch** | Batch document jobs: from JD Edwards' BI Publisher, from the template's folder, or from the [watched folders](../../management/watched-folders.md). | The job's editor: an interval or a daily time, and the run below. |
| **Digest** | [Digests](./daily-digest.md) — an e-mail of errors, invoices or a report. | The digest's editor. |
| **Retry** | [Automatic resends](./auto-retry.md) — the invoices of an error status sent again daily. | The resend's editor. |
| **Check** | [Lifecycle checks](./lifecycle-checks.md) — daily integrity and order of the statuses. | The check's editor. |
| **System** | *Retention* — the daily purge of the stores (see [Retention purge](#retention)) — and *Usage report* (see [Licence usage report](#usage-report)). | The job's editor; days per store. |

Jobs that are off are listed too, as **Off**, so they can be switched on from the screen.

---

## The list \{#list\}

- The jobs are **grouped by kind** — *Poll*, *Batch*, *Digest*, *Retry*, *Check*, *System* — and sorted by name, each line showing its name above its id (`import`, `cdar-payments`, `fetchAll.<label>`…).
- **Live (every 10 s)**, ticked on arrival, reads the list again every ten seconds.
- The same rows are offered as a **List**, a **Table** (sorted, filtered, exported like any grid) or a **Chart**.
- When NomaUBL's scheduler does not run, the screen says so above the list: no job starts.

| Column | What it shows |
|---|---|
| **Job** | The job's name; NomaUBL's own jobs by their name (*Platform import*, *Status retrieval*, *E-reporting*, *E-reporting acknowledgements*, *Payments received (212)*, *Status acknowledgements (CDAR)*, *Received invoices*, *Retention*, *Usage report*), the others by the name they were given. |
| **Last error** | The error of the last run, empty when it ended well. |
| **State** | **On**, **Paused**, **Running** or **Off**, in colour. |
| **When** | *every 5 min*, *daily at 02:00*, or *once a day* for the retention and the usage report. |
| **Next run** | Date and time of the next start. |
| **Last run**, **Duration (s)**, **Source** | In the Table view and in the job's form. |

**New job** creates a batch, a digest, a resend or a check — see [New job](#new-job).

### Row buttons \{#row-buttons\}

Each line ends with its buttons. *Run now*, *Pause* and *Resume* need the **integration-run** action in the user's NomaUBL role:

| Button | Effect |
|---|---|
| **Run now** | Asks *Run … now, outside its schedule?*, then has NomaUBL start the job at once. The pause and the quiet window are ignored for this run; a job already running is not started twice — the button is hidden while it runs. The run is recorded like a scheduled one. |
| **Run history** | Opens the job's runs over the list (below); **Back** returns to the list. |
| **Pause until NomaUBL restarts** | Holds the job: its fires are skipped, its settings are unchanged. Offered on an active job. A pause ends when the server restarts, so it can never be forgotten for good. |
| **Resume** | Lifts the pause. |
| **Change its settings** | Opens the job's [editor](#job-editor). |

### Runs and their lines \{#runs\}

A click on a line opens the job's form: the **Job** tab (kind, when, state, last and next run, duration, source, last error) and the **Runs** tab. **Run history** opens the same runs directly.

The runs are the job's **last fifty**, newest first: each with its time (**At**), its **Event** (*Start*, *End*, *Error*), its duration and its **Message** — the one-line outcome of the run. Every run of a scheduled job — fired by its schedule, by *Run now*, by a Nomaflow job or by the matching [command-line switch](../../management/command-line.md#job-runs) — writes a start row and an end or error row.

A run opens on the **Lines** it wrote on this server (time, severity, module, message — filtered and exported like any grid), a batch's documents included, with its state (running, succeeded, failed) and its outcome on the **Run** tab. The run id also appears in the server log lines of that run, so the two can be joined in the [Server log](../../application/diagnostics/server-log.md). Failed runs show in [Diagnostics → Failures](../../application/diagnostics/failures.md).

---

## Several servers \{#several-servers\}

When several servers share the environment's database and **Run the jobs on one server only** is set ([Global → Several servers](../../configuration/system/global.md#several-servers)), only one server runs the scheduled jobs; the others wait, except the batches set to **Run on every server**. Another server takes over within two minutes when the one running the jobs stops. With the [hub](../../installation/hub.md#one-server), **Run the jobs here** moves them to a chosen server.

---

## The editor \{#job-editor\}

**Change its settings** opens the job in an editor that reads like a sentence:

- on the left, **what the job does** — its description, statuses, report or run, depending on its kind;
- on a side, **Active**, **When** (one time field, `03:00`, or an interval in minutes) and **How fast** (pause between two, how many at the same time);
- under them, one sentence saying it, e.g. *Every day at 03:00, the invoices in 9904 (any date) are sent again, 4 at a time.*

**Save and apply** saves the job and **reloads NomaUBL's schedules at once** — a changed hour or interval does not wait for a server restart; the pauses survive the reload. **Cancel** asks first when something changed. **Delete** removes a batch, a digest, a resend or a check.

### Polls \{#polls\}

| Job | Fields |
|---|---|
| **Platform import** | **Interval (minutes)** — between two reads of what became of the invoices sent (`9906`); `0` = off. **Quiet from (HH:mm)** / **Quiet until (HH:mm)** — see below. |
| **Status retrieval** | **Interval (minutes)** — between two retrievals of the lifecycle statuses from the platform; `0` = off. **Quiet from** / **Quiet until**. |
| **E-reporting** | **Interval (minutes)** — between two e-reporting cycles (the e-reports due generated and sent); `0` = off. |
| **E-reporting acknowledgements** | **Interval (minutes)** — between two polls of the platform for the e-reports sent and not yet acknowledged; `0` = off. See [E-reporting](../../application/ereporting.md). |
| **Payments received (212)** | **Interval (minutes)** — between two reads of the payments: received, sent as 212 *Encaissée*, and, when set, paid to suppliers, sent as 211 *Paiement transmis*; `0` = off. See [Statuses sent](../statuses-sent.md#payments). |
| **Status acknowledgements (CDAR)** | **Interval (minutes)** — between two polls of the platform for the statuses sent and not yet acknowledged; `0` = off. See [Statuses sent](../statuses-sent.md#acknowledgement). |
| **Received invoices** | **Interval (minutes)** — between two fetches of the supplier invoices received on the platform; `0` = off. |

The **quiet window** is a daily time range during which the platform import and the status retrieval skip their runs — set it over a send campaign so per-invoice polls do not pile up while the platform integrates the batch. It may cross midnight; leave both empty for no quiet window. The same fields appear in [Job defaults](../../configuration/system/global.md#quiet-window).

### Batch jobs \{#batch-jobs\}

| Field | Description |
|---|---|
| **Label** | Name shown in the list (e.g. `Nightly invoices`). |
| **Source** | **BI Publisher (JD Edwards)**, **The template's folder** (the files waiting in the template's input folder — a [watched folder](../../management/watched-folders.md#input-folder-mode) pointing at it does the same) or **The watched folders** (the [watched folders](../../management/watched-folders.md) pickup). |
| **Folder** *(watched folders)* | **Every folder** or one of them. |
| **Document template** | The template applied — its own source tells an XML document from a UBL one. |
| **Mode** *(XML template)* | `AUTO` lets NomaUBL decide; `SINGLE` and `BURST` force the output strategy; `UBL` produces UBL only. |
| **Extract** *(BI Publisher)* | **Input XML**, **Output files** or **Both**. |
| **Language** *(BI Publisher)* | A BI Publisher language, e.g. `FR`; empty = all. |
| **Send to the platform** *(UBL template)* | **As set** (the document type decides), **Yes** or **No**. |
| **Replace what exists** | Ticked: documents already in NomaUBL are processed again (overwritten); unticked: skipped. |
| **Not sent to the platform** *(XML template)* | Ticked: the job never sends to the platform — it only produces UBL / PDF. |
| **Validate only** *(UBL template)* | Ticked: the UBL is validated, not sent. |
| **Every … minutes** / **Or every day at** | The trigger: an interval (`0` = off), or a daily time instead. Neither: the batch only runs when started by hand. |
| **Run on every server** | Ticked: with [several servers on one database](#several-servers), this batch runs on each of them (folders local to each server) instead of only on the server running the jobs. |

:::info[JDE-specific]
The BI Publisher source reads JD Edwards' BI Publisher queue; *Extract* and *Language* apply to it only.
:::

### Digests, automatic resends, lifecycle checks

Each kind has its own form: see [Daily digest](./daily-digest.md), [Automatic resend](./auto-retry.md) and [Lifecycle checks](./lifecycle-checks.md).

### Retention purge \{#retention\}

The daily retention purge bounds the stores that nothing else bounds. It runs every 24 hours, the first time five minutes after the server starts.

| Field | Default | Store |
|---|---|---|
| **Processing log (days)** | `0` | Each file's start, end and error rows of the runtime log (`F564237`). Suggested `180`. |
| **Step timings (days)** | `0` | Per-step timing rows written by the debug profile (`F564237`). Suggested `30`. |
| **Job runs (days)** | `0` | Run rows of the scheduled jobs (`F564237`). Suggested `90`. |
| **Validation errors of finished invoices (days)** | `0` | Errors (`F564236`) of invoices in a final status. Suggested `365`. |
| **Notifications (days)** | `90` | Inbox notifications (`F564253`). Empty = 90 days; `0` = kept for ever. |

Empty or `0` keeps a store for ever. The purge is therefore **off by default except for the notifications**, which keep their 90 days: an upgrade deletes nothing by itself. **Count what would be deleted** reports what each store would lose with the days **as saved** — save first, then count. The same values are in [Job defaults → Retention](../../configuration/system/global.md#retention); the command line offers `java -jar nomaubl.jar -purge <configFile> [--dry-run]`.

### Licence usage report \{#usage-report\}

Once a day — the first time ten minutes after the server starts — the server sends the licence tool, with the licence key: the number of invoices per month (issued and received), the number of enabled accounts, the environment name, the version and a fingerprint that tells two installations apart. No invoice content, no user name.

The job has nothing to set: **Show the data sent** displays the exact data of the next send. The run history shows what each send carried and the answer received; a send that fails is the run's error. **Run now** and **Pause** work as for the other jobs. Without a licence key the job is **Off**.

---

## New job \{#new-job\}

**New job** asks the **Kind** and a **Name**:

| Kind | Creates |
|---|---|
| **Batch** | Documents from BI Publisher, a folder or the watched folders. The name is the label shown in the list; the job stays off until it is given a trigger. |
| **Digest** | An e-mail of errors, invoices or a report. |
| **Automatic resend** | The invoices of a status sent again. |
| **Lifecycle check** | Integrity and order of the statuses. |

A digest, resend or check name uses letters, digits, `-` and `_`: it becomes the name of NomaUBL's file. **Create** opens the new job in its editor on NomaUBL's defaults. A job left off can be saved unfinished (a digest without recipients, a batch without trigger nor template) and completed later.

---

## Jobs run by Nomaflow \{#nomaflow-jobs\}

The NomaUBL application ships Nomaflow jobs that drive NomaUBL. They are run by hand, scheduled and read like any job of Liberty Next: see [Run a job from an application's menu](../../../liberty/nomaflow/jobs/run-from-menu.md), [Schedules](../../../liberty/nomaflow/jobs/schedules.md) and [Run history](../../../liberty/nomaflow/runs/history.md). Each runs on the NomaUBL environment picked for the job (see [Several environments](../../installation/application.md#environments)).

| Job | What it does |
|---|---|
| **Platform import** (`nomaubl-platform-import`) | Starts NomaUBL's [platform import](../import.md) — what became of the invoices sent and waiting (`9906`) — and follows it until it ends. |
| **Status retrieval** (`nomaubl-status-retrieval`) | Starts NomaUBL's [status retrieval](../retrieve-statuses.md) — the platform's events since the last retrieval — and follows it until it ends. |
| **Run one of NomaUBL's jobs** (`nomaubl-run-job`) | Has NomaUBL run one of its scheduled jobs now and waits until it has finished — see [below](#run-nomaubl-job). |
| **Copy JD Edwards' tables for the Explorer** (`nomaubl-jde-copy`, `nomaubl-jde-copy-full`) | Feeds the Data Explorer when NomaUBL's database cannot reach JD Edwards' — see [The Data Explorer's database](../../installation/application.md#explorer-database). |
| **Liberty users to NomaUBL** (`nomaubl-users-sync`) | Gives the users their NomaUBL accounts, with the role their roles map to — see [Users](../../configuration/security/users.md). |
| **Items and address book from JD Edwards** (`nomaubl-reference-sync`) | Fills the reference data of invoicing from JD Edwards — see [Reference data](../../application/reference-data.md). |
| **Create nomaubl's tables** (`nomaubl-init-db`) | Creates or completes the tables of invoicing — see [The invoicing tables](../../installation/application.md#invoicing-tables). |
| **NomaUBL demo corpus** (`nomaubl-demo-data`) | Fills a demonstration instance with fictitious invoices, or resets it — see [Demo corpus](../../installation/demo-corpus.md#from-the-menu). |

**Sync → Platform import** and **Sync → Status retrieval** open their job's page: *Run*, its schedules and its last runs. A run started by hand acts in NomaUBL as the user who started it; a scheduled run as the application's account (see [Calls made as the application's account](../../installation/application.md#as-liberty)).

### What a run keeps \{#run-outcome\}

The run is started in NomaUBL and followed until NomaUBL ends it; a run NomaUBL is already doing is waited for, never started twice. The run's history keeps what it came to: the number of log lines, errors and warnings, and NomaUBL's last messages (its errors when there are some). **The run fails when NomaUBL ends it with errors**, so the job's [alert](../../../liberty/nomaflow/notifications.md#job-alerts) goes out. When NomaUBL is still working after the step's wait (60 minutes for the import and the retrieval, 120 for one of NomaUBL's jobs), the step stops waiting and fails; NomaUBL goes on.

### Run one of NomaUBL's jobs \{#run-nomaubl-job\}

Its parameter **NomaUBL's job** is a list read from NomaUBL — each job by its kind, then its name: polls, batches, digests, resends, checks, retention. The run follows the run NomaUBL names and keeps its one-line summary (`Processed 3/3 document(s)`) beside the log counts; it fails with the run's own error. NomaUBL takes the run outside its schedule: its pause and its quiet window do not apply.

To plan NomaUBL's jobs with Nomaflow, add **one schedule per NomaUBL job**, each naming its job. What a job does stays defined in its [editor](#job-editor).

:::warning[One trigger per job]
A NomaUBL job planned from Nomaflow should have no trigger of its own (no interval, no daily time, or *Active* off): otherwise it runs twice.
:::

---

## Access

**Sync → Scheduled jobs** belongs to the *E-invoicing administrator* role. Each call is made as the signed-in user, so NomaUBL applies his own rights on top: *Run now*, *Pause*, *Resume*, *Save and apply* and *Delete* need the **integration-run** action in his NomaUBL [role](../../configuration/security/roles.md). Every run and every change is logged with who made it.

---

## Tips & best practices

- **Plan in one place.** Either NomaUBL's scheduler or a Nomaflow schedule triggers a job, never both.
- **Use the Nomaflow jobs for alerts.** A Nomaflow run fails when NomaUBL ends with errors, so its alert reaches the team without anyone watching the screen.
- **Read the State column before a campaign.** Pause the status retrieval or set a quiet window, send, then resume.
- **Use Run now to test a new batch job** before giving it a trigger.
- **Open the run history of a failing job** before its editor: the message of each run often names the cause.
- **Turn the retention on progressively** — start with the suggested days, *Count what would be deleted*, then save.
