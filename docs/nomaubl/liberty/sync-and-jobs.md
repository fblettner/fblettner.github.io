---
title: Sync and jobs in Liberty
description: "NomaUBL in Liberty — the Sync folder: the Scheduled jobs screen (live list, run, pause, runs and their lines, each job's editor), the platform import, the status retrieval and NomaUBL's own jobs run as Nomaflow jobs, the Status integrity and Lifecycle order screens, and Documents to process with the watched folders."
keywords: [NomaUBL, Liberty, scheduled jobs, Nomaflow, platform import, status retrieval, run one of NomaUBL's jobs, users sync, demo corpus, status integrity, lifecycle order, documents to process, watched folders, BI Publisher, JD Edwards, SAP, NetSuite, custom ERP]
---

# Sync and jobs in Liberty

The **Sync** folder of the NomaUBL application in Liberty gathers what NomaUBL does on its own schedule and what an administrator starts by hand: the scheduled jobs, the platform import, the status retrieval, the two status checks and the documents waiting to be processed. NomaUBL keeps the logic — what a job does, how an invoice is imported, how a status is checked — and its own pages document it; this page describes what Liberty adds or does differently.

Access: **Sync → Scheduled jobs**, **Platform import**, **Status retrieval**, **Status integrity**, **Lifecycle order**, **Documents to process**.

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
  <text x="890" y="189" fill="#94a3b8" fontSize="11" fontFamily="system-ui, sans-serif">▶  ⏸  ⚙</text>
  <line x1="240" y1="202" x2="960" y2="202" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="217" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Status retrieval</text>
  <text x="254" y="229" fill="#64748b" fontSize="8.5" fontFamily="ui-monospace, monospace">status</text>
  <text x="480" y="223" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="600" y="211" width="46" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="623.0" y="222.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Paused</text>
  <text x="690" y="223" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">every 15 min</text>
  <text x="820" y="223" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="890" y="223" fill="#94a3b8" fontSize="11" fontFamily="system-ui, sans-serif">▶  ⏵  ⚙</text>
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
  <text x="890" y="291" fill="#94a3b8" fontSize="11" fontFamily="system-ui, sans-serif">▶  ⏸  ⚙</text>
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
  <text x="890" y="359" fill="#94a3b8" fontSize="11" fontFamily="system-ui, sans-serif">▶  ⏸  ⚙</text>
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
  <line x1="1000" y1="99.0" x2="870" y2="96" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nljobs-arrow)"/>
  <rect x="1000" y="164" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="179" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">State</text>
  <text x="1010" y="192" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">On · Paused · Running · Off</text>
  <line x1="1000" y1="181.0" x2="620" y2="185" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nljobs-arrow)"/>
  <rect x="1000" y="254" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="269" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Row buttons</text>
  <text x="1010" y="282" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">run now · pause / resume · settings</text>
  <line x1="1000" y1="271.0" x2="920" y2="185" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nljobs-arrow)"/>
</svg>

---

## Scheduled jobs \{#scheduled-jobs\}

**Sync → Scheduled jobs** lists NomaUBL's scheduler, one line per job, read again every ten seconds (*Live (every 10 s)*, ticked on arrival). It is the same list as NomaUBL's [Scheduled jobs](../sync/scheduled-jobs/overview.md) page, drawn as a Liberty screen that opens on NomaUBL's own list view (`scheduledJobs`, as for the [invoices](./invoices.md#list)):

- the jobs are **grouped by kind** — *Poll*, *Batch*, *Digest*, *Retry*, *Check*, *System* — and sorted by name, each line showing its name above its id;
- the same rows are offered as a **List**, a **Table** (sorted, filtered, exported like any grid) or a **Chart**;
- when NomaUBL's scheduler does not run, the screen says so above the list: no job starts.

| Column | What it shows |
|---|---|
| **Job** | NomaUBL's own jobs by their name (*Platform import*, *Status retrieval*, *E-reporting*, *Received invoices*, *Retention*, *Usage report*), the others by the name given in NomaUBL |
| **Last error** | The error of the last run, empty when it ended well |
| **State** | *On*, *Paused*, *Running* or *Off*, in colour |
| **When** | *every 5 min*, *daily at 02:00*, or *once a day* for retention and the usage report |
| **Next run** | Date and time of the next start |
| **Last run**, **Duration (s)**, **Source** | In the Table view and in the job's form |

### Row buttons \{#row-buttons\}

Each line starts with its buttons. *Run now*, *Pause* and *Resume* need `integration.run` in the user's NomaUBL role (see [Actions follow the user's NomaUBL role](./setup.md#nomaubl-rights)):

| Button | Effect |
|---|---|
| **Run now** | Asks *Run … now, outside its schedule?*, then has NomaUBL start the job. Hidden while the job runs. |
| **Pause until NomaUBL restarts** | Holds the job; its settings are unchanged. Offered on an active job. |
| **Resume** | Lifts the pause. |
| **Change its settings** | Opens the job's editor (below). |

### Runs and their lines \{#runs\}

A click on a line opens the job's form: the **Job** tab (kind, when, state, last and next run, duration, last error) and the **Runs** tab — the **last fifty runs**, each with its time, its event (*Start*, *End*, *Error*) its duration and its message. A run opens on the **Lines** it wrote on this server (level, module, message, filtered and exported), with its outcome on the **Run** tab — the same lines as NomaUBL's run window.

### A job's editor \{#job-editor\}

**Change its settings** opens the job in an editor that reads like a sentence:

- on the left, **what the job does** — description, statuses, report, run options, depending on its kind;
- on the right, **Active**, **When** (one time field, `03:00`, or an interval in minutes) and **How fast** (pause between two, how many at the same time);
- under them, one sentence saying it, e.g. *Every day at 03:00, the invoices in 9904 (any date) are sent again, 4 at a time.*

| Kind | What the editor holds |
|---|---|
| NomaUBL's own jobs (polls, retention, usage report) | Intervals, quiet window, retention days — *Count what would be deleted* counts what the purge would remove with the days as saved; the usage report says what it sends and *Show the data sent* |
| **Batch** | Label, every / daily at, **Source** (*BI Publisher (JD Edwards)*, *The template's folder*, *The watched folders*), document template, mode and options; **Run on every server** when several servers share one database |
| **Digest** | Report (integration errors, every archived invoice, a saved analysis or dashboard of the Explorer, the billing overview, the statistics), period, recipients, severities, column filters, subject and text; **Try (nothing sent)** and **Send now** use the digest as saved |
| **Automatic resend** | **Statuses resent** — technical errors only, never 9905 —, days looked back, pause between two, how many at the same time |
| **Lifecycle check** | Integrity with the platform, order of the lifecycle, *Record / clean what is found*, *Send the notifications* |

**Save and apply** writes the job where NomaUBL's own page writes it and reloads NomaUBL's schedules; **Delete** removes a batch, a digest, a resend or a check. Each kind's fields mean what NomaUBL's pages say: [batch jobs](../sync/scheduled-jobs/overview.md), [daily digests](../sync/scheduled-jobs/daily-digest.md), [auto-retries](../sync/scheduled-jobs/auto-retry.md), [lifecycle checks](../sync/scheduled-jobs/lifecycle-checks.md).

**New job** asks the kind — *Batch*, *Digest*, *Automatic resend*, *Lifecycle check* — and a name, then opens the editor on NomaUBL's defaults. A job left off can be saved unfinished (a digest without recipients, a batch without trigger nor template) and completed later.

---

## Jobs run by Nomaflow \{#nomaflow-jobs\}

The NomaUBL application ships Nomaflow jobs that drive NomaUBL from Liberty. They are run by hand, scheduled and read like any job: see [Run a job from an application's menu](../../liberty/nomaflow/jobs/run-from-menu.md), [Schedules](../../liberty/nomaflow/jobs/schedules.md) and [Run history](../../liberty/nomaflow/runs/history.md). Each runs on the NomaUBL environment picked for the job (see [Setup](./setup.md)).

| Job | What it does |
|---|---|
| **Platform import** (`nomaubl-platform-import`) | Starts NomaUBL's [import](../sync/import.md) — what became of the invoices sent and waiting (9906) — and follows it until it ends |
| **Status retrieval** (`nomaubl-status-retrieval`) | Starts NomaUBL's [status retrieval](../sync/retrieve-statuses.md) — the platform's events since the last retrieval — and follows it until it ends |
| **Run one of NomaUBL's jobs** (`nomaubl-run-job`) | Has NomaUBL run one of its own scheduled jobs now and waits until it has finished |
| **Copy JD Edwards' tables for the Explorer** (`nomaubl-jde-copy`, `nomaubl-jde-copy-full`) | Feeds the Data Explorer when NomaUBL's database cannot reach JD Edwards' — see [The Data Explorer's database](./setup.md#explorer-database) |
| **Liberty users to NomaUBL** (`nomaubl-users-sync`) | Gives Liberty's users their NomaUBL accounts, with the role their Liberty roles map to — see [NomaUBL accounts for Liberty's users](./setup.md#users-sync) |
| **Items and address book from JD Edwards** (`nomaubl-reference-sync`) | Fills the reference data of invoicing from JD Edwards — items, address book, business units, accounts, tax codes —; its *Every night* schedule (02:30) is off as delivered — see [Synced from JD Edwards](./reference-data.md#sync) |
| **Create nomaubl's tables** (`nomaubl-init-db`) | Creates or completes the tables of invoicing and adds what is delivered — run once after each upgrade — see [The invoicing tables](./setup.md#invoicing-tables) |
| **NomaUBL demo corpus** (`nomaubl-demo-data`) | Fills a demonstration instance with fictitious invoices, or resets it — see [Demo corpus](#demo-corpus) |

The menu entries **Sync → Platform import**, **Sync → Status retrieval**, **Setup → Users & security → Liberty users to NomaUBL** and **Setup → Administration → Demo corpus** open the job's page: *Run*, its schedules and its last runs. A run started by hand acts in NomaUBL as the user who started it — an administrator or a superuser as Liberty's account (see [Calls made as Liberty's account](./setup.md#as-liberty)); a scheduled run as Liberty's account.

### What a run keeps \{#run-outcome\}

The run is started in NomaUBL and followed until NomaUBL ends it; a run NomaUBL is already doing is waited for, never started twice. The run's history keeps what it came to: the number of log lines, errors and warnings, and NomaUBL's last messages (its errors when there are some). **The run fails when NomaUBL ends it with errors**, so the job's [alert](../../liberty/nomaflow/notifications.md#job-alerts) goes out. When NomaUBL is still working after the step's wait (60 minutes for the import and the retrieval, 120 for one of NomaUBL's jobs), the step stops waiting and fails; NomaUBL goes on.

### Run one of NomaUBL's jobs \{#run-nomaubl-job\}

Its parameter **NomaUBL's job** is a list read from NomaUBL — each job by its kind, then its name: polls, batches, digests, resends, checks, retention. The run follows the run NomaUBL names and keeps its one-line summary (`Processed 3/3 document(s)`) beside the log counts; it fails with the run's own error. NomaUBL takes the run outside its schedule: its pause and its quiet window do not apply.

To plan NomaUBL's jobs from Liberty, add **one schedule per NomaUBL job**, each naming its job. What a job does stays defined in NomaUBL (**Change its settings** above).

:::warning[One trigger per job]
A NomaUBL job planned from Nomaflow should have no trigger of its own in NomaUBL (no interval, no daily time, or *Active* off): otherwise it runs twice.
:::

### Demo corpus \{#demo-corpus\}

**Setup → Administration → Demo corpus** runs the job **NomaUBL demo corpus** on a NomaUBL **demonstration** instance, as NomaUBL's *Settings › Global* does — see [Demo corpus](../installation/demo-corpus.md). **Run** asks:

| Parameter | As delivered | What it does |
|---|---|---|
| **Fill the demo corpus, or reset it (removes what the demo made)** | `fill` | `fill` makes fictitious invoices through NomaUBL's real processing; `reset` removes every invoice, envelope, notification, file and document the demo made on the instance — it cannot be undone. |
| **Invoices (fill)** | 300 | How many invoices. |
| **Months, ending this month (fill)** | 6 | Over how many months. |
| **Seed: the same seed, the same corpus (fill)** | 2026 | The same seed gives the same invoices. |
| **Sources: any of ubl, jde, pdf, recv (fill)** | `ubl,jde,pdf,recv` | The kinds of source the invoices come from. |
| **Environment (blank: the main one)** | — | The NomaUBL environment filled or reset. |

The run refuses, nothing started, when the instance is not a demonstration instance or does not write to its database (*Update DB*). Otherwise it follows NomaUBL's background job to its end, writes its progress and result in the run log, and fails when NomaUBL's job fails. It always acts as Liberty's account, and is reserved to the *E-invoicing administrator* role.

---

## Status integrity \{#status-integrity\}

**Sync → Status integrity** compares the platform's status events with NomaUBL's over a period, as the [integrity check](../sync/retrieve-statuses.md#integrity-checks) of NomaUBL does, then records the missing ones.

1. **Check…** asks **From** (a week back by default), **To** (today) and a **Company** (blank: every company), waits for NomaUBL and says its figures in a notice.
2. The events are listed: invoice number, DOC, DCT, company, platform code, status, date and **State** in colour.
3. Tick the missing events, then **Record** (*Record the missing events*) with or without **Send the notifications**, after a confirmation.

Recording needs no period: the days the ticked events carry are covered. Each event is recorded through its own company — a company with its own status connector is read through it; events of several companies are recorded one company after the other. A line opens its invoice.

| State | Meaning |
|---|---|
| **Missing** | At the platform, not in NomaUBL: can be recorded |
| **Recorded** | Recorded by the last run |
| **Superseded** | A later event already covers it |
| **Invoice not found** | No invoice in NomaUBL for the event |
| **Unknown code** | The platform's code is not in the status catalogue |

---

## Lifecycle order \{#lifecycle-order\}

**Sync → Lifecycle order** looks for status events out of order or in contradiction with the invoice. **Check** runs NomaUBL's check and says its figures; each finding shows DOC, DCT, company, **Step**, **Found**, **Expected** and its **State** (*Out of place*, *Out of order*, *Invalid*, *Header drifted*; after cleaning *Removed*, *Reordered*, *Realigned*). Tick the findings, then **Clean** (*Clean … event(s) of their invoices' lifecycle?*). A line opens its invoice. What the check looks at: [Lifecycle ordering](../sync/retrieve-statuses.md#integrity-checks).

---

## Documents to process \{#documents-to-process\}

**Sync → Documents to process** processes what waits in NomaUBL — NomaUBL's [Fetch input](../sync/fetch-input.md) page — drawn as stages: **From**, **Template**, **Documents**, **Options**, **Result**, with **Process … selected** at the end of the strip. The first stage offers four sources as cards:

| Source | What is listed |
|---|---|
| **The template's folder** | The files waiting in the input folder of the template picked |
| **BI Publisher jobs** | The JD Edwards BI Publisher jobs not taken yet (*Days back*, *List*); *each job's own template* routes each job by its report, as NomaUBL's scheduler does |
| **Watched folders** | The folders NomaUBL watches: what is new in them, listed or processed now (below) |
| **Received from the platform** | **Fetch the received invoices** downloads the invoices the platform received and processes them |

The **Options** stage holds **Mode** (*Auto*, *Single*, *Burst*, *UBL*), **Send to the platform** (*as set*, *no*, *yes*), for BI Publisher the **Language** and **Extract** (*input*, *output*, *both*), and the boxes **Replace existing**, **Timings** and, on a UBL template, **Validate only**. **Process … selected** asks first; NomaUBL answers when every document is done. The **Result** stage gives *n processed, n failed of n* and one line per document (OK / KO, status); a line unfolds to its log or its validation findings.

:::info[JDE-specific]
The BI Publisher source reads JD Edwards' BI Publisher tables; after processing, NomaUBL marks each job as taken in JD Edwards, as its settings say.
:::

### Watched folders \{#watched-folders\}

With **Watched folders** as source, the **Scan** stage scans the folders as saved — NomaUBL's [watched folders](../management/watched-folders.md):

- **Folder**: *Every folder* or one of them (`#1 – /data/in/invoices → invoices`);
- **Since (optional)**: a date (`yyyy-MM-dd`) that widens every folder's window for this run; blank keeps each folder's own window;
- **Until (optional)**: a date (`yyyy-MM-dd`): only the files up to that day — a catch-up run; the folder's last-scan date is left as it was;
- **One file (optional)**: a file name or a pattern (`INV_2026*.pdf`) within the folder's own: only that file — taken again when replace applies;
- **Replace**: *As each folder is set*, *Replace* or *No replace* — the invoices already processed are replaced, or not, over each folder's setting, for this run only: it is never saved;
- **Dry run** lists what would be taken and processes nothing; **Scan and process** asks first, then processes what is new.

*Until*, *One file* and *Replace* need NomaUBL 2026.12.09.1; an older NomaUBL ignores them. The result gives one line per folder — **Found**, **New**, **Already taken**, **Processed**, **Failed**, **Error** — and NomaUBL's log of the run. **Set up the folders** opens [Settings → Watched folders](./settings-and-security.md#watched-folders).

---

## Access

The **Sync** folder belongs to the *E-invoicing administrator* role. Each call is made as the signed-in user, so NomaUBL applies his own rights on top — the actions of *Scheduled jobs* need `integration.run` in his NomaUBL role; an administrator's calls go as Liberty's account. Every run and every change is written to Liberty's log with who made it; NomaUBL's log names the user and Liberty's account he came through.

---

## Tips & best practices

- **Plan in one place.** Either NomaUBL's scheduler or Nomaflow triggers a job, never both.
- **Use the Nomaflow jobs for alerts.** A Nomaflow run fails when NomaUBL ends with errors, so its alert reaches the team without anyone watching the Scheduled jobs screen.
- **Dry run first.** On the watched folders, a dry run shows what a scan would take before anything is processed.
- **Catch up without moving the mark.** *Until* and *One file* take back a period or a file without changing the folders' last-scan date or their settings.
- **Record after a check.** On Status integrity, record only the *Missing* events once the period checked looks right; tick *Send the notifications* when the notification rules must fire for them.
