---
title: Bundled jobs
description: "The Nomaflow job catalogue shipped with the liberty-apps wheel — install / preload / refresh / copy / collection / report / audit jobs that drive Nomasx-1 and Nomajde without the operator writing a single line of TOML. Run from Nomaflow → Operations → Jobs → Run now, schedule via the standard scheduler, or trigger from CI."
keywords: [Nomaflow, bundled jobs, shipped jobs, job names, job categories, shipped schedules, jobs.toml, Nomasx-1, Nomajde, liberty-apps, preload, install, refresh, sync, SOD, audit trail, object usage tracking, OUT, LDAP, deploy-databases, security, license]
---

# Bundled jobs

The **`liberty-apps`** wheel ships a curated catalogue of Nomaflow jobs in `plugins/nomaflow/jobs.toml`. They land in Nomaflow's catalogue automatically after the wheel install + a framework reload — no `[[jobs]]` block to author, no scheduling to wire by hand.

Each job is a thin wrapper over a Python callable shipped in the **`nomasx1`** plugin package (`plugins/nomasx1/`). The bundle keeps the orchestration **declarative** (the `[[jobs]]` block in `jobs.toml`) and the work **imperative** (the callable in Python) — same pattern Liberty uses everywhere.

| Family | Purpose | Read |
|---|---|---|
| **Install** | One-time provisioning of databases + schema. | [Install jobs](#install) |
| **Preload** | Curated reference data export / import — for fresh customer installs or cross-env promotion. | [Preload jobs](#preload) |
| **Copy and re-merge** | A sample job that copies a JD Edwards table into a Liberty database; the re-merge of the JD Edwards security. | [Copy and re-merge jobs](#sync) |
| **Collection** | One job collects everything Nomasx-1 needs for one or several applications: JD Edwards security, segregation of duties, licences, Object Usage Tracking, and optionally the directory, the activity log, the Oracle database properties and the cross reference; a second one collects the Object Usage Tracking alone, every day. | [Collection jobs](#collect) |
| **Reports** | The two audit reports, rendered every month and mailed to the auditors. | [Report jobs](#reports) |
| **Audit trail** | LogMiner-driven change capture from the audit-source DB. | [Audit-trail jobs](#audit-trail) |
| **Maintenance** | Materialised-view refresh, cross reference, data dictionary, configuration versions purge. | [Maintenance jobs](#maintenance) |

Each shipped job has a **name** and a **category**, under which the Jobs page lists it — see [The shipped jobs](#shipped). Their shipped schedules are **switched off**, but for one housekeeping job, the purge of old configuration versions: the operator switches a schedule on in **Schedule a job** — or runs the job on demand — once the install is wired.

---

## At a glance

<svg viewBox="0 0 1320 452" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nfbj-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nfbj-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nfbj-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nfbj-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="408" rx="14" fill="url(#nfbj-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#4a9eff" fontSize="13" fontFamily="system-ui, sans-serif">⛓</text>
  <text x="262" y="44" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Jobs</text>
  <text x="262" y="60" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">nomaflow — scheduled ETL + task jobs</text>
  <line x1="220" y1="74" x2="1100" y2="74" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="88" width="72" height="22" rx="5" fill="url(#nfbj-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="276.0" y="102.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">+ New job</text>
  <rect x="320" y="88" width="78" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="359.0" y="102.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">▦ Schedule</text>
  <rect x="406" y="88" width="66" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="439.0" y="102.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">↻ Reload</text>
  <rect x="240" y="120" width="290" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="134.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">Search jobs (name, id, description, tag)…</text>
  <rect x="538" y="120" width="160" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="548" y="134.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">All applications ▾</text>
  <rect x="706" y="120" width="110" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="716" y="134.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Any status ▾</text>
  <rect x="824" y="120" width="120" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="834" y="134.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Any tag ▾</text>
  <text x="1080" y="135" fill="#64748b" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">24 of 24 jobs</text>
  <rect x="240" y="156" width="840" height="26" rx="6" fill="rgba(255,255,255,0.04)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="173" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">⌄</text>
  <text x="268" y="173" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">☆</text>
  <text x="284" y="173" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Main jobs</text>
  <text x="344.4" y="173" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">3</text>
  <rect x="240" y="182" width="840" height="20" fill="rgba(255,255,255,0.015)" stroke="#1f2937" strokeWidth="0.6"/>
  <text x="260" y="196" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">⌄</text>
  <text x="274" y="196" fill="#cbd5e1" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Daily work</text>
  <text x="338.44800000000004" y="196" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">1</text>
  <rect x="240" y="202" width="840" height="34" fill="#0d1220" stroke="#1f2937" strokeWidth="0.6"/>
  <text x="260" y="217" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Collect everything</text>
  <text x="260" y="229" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">nomasx1-collect-all</text>
  <text x="450" y="223" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Collect everything nomasx1 needs for one…</text>
  <rect x="698" y="211" width="58" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="727.0" y="222.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Succeeded</text>
  <text x="780" y="223" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">⏱ Run by hand only</text>
  <text x="950" y="223" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">▶</text>
  <text x="974" y="223" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">▦</text>
  <text x="998" y="223" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">✎</text>
  <text x="1022" y="223" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⧉</text>
  <text x="1046" y="223" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⇩</text>
  <text x="1070" y="223" fill="#f87171" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">✕</text>
  <rect x="240" y="236" width="840" height="20" fill="rgba(255,255,255,0.015)" stroke="#1f2937" strokeWidth="0.6"/>
  <text x="260" y="250" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">⌄</text>
  <text x="274" y="250" fill="#cbd5e1" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Reports</text>
  <text x="321.5136" y="250" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">2</text>
  <rect x="240" y="256" width="840" height="34" fill="#0d1220" stroke="#1f2937" strokeWidth="0.6"/>
  <text x="260" y="271" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Licence audit report</text>
  <text x="260" y="283" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">nomasx1-report-licences</text>
  <text x="450" y="277" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Monthly licence audit report (PDF…</text>
  <text x="710" y="277" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">—</text>
  <text x="780" y="277" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">⏱ on day 1 of each month at 06:00</text>
  <line x1="792" y1="274" x2="937.08" y2="274" stroke="#64748b" strokeWidth="0.8"/>
  <text x="950" y="277" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">▶</text>
  <text x="974" y="277" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">▦</text>
  <text x="998" y="277" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">✎</text>
  <text x="1022" y="277" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⧉</text>
  <text x="1046" y="277" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⇩</text>
  <text x="1070" y="277" fill="#f87171" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">✕</text>
  <rect x="240" y="290" width="840" height="34" fill="#0d1220" stroke="#1f2937" strokeWidth="0.6"/>
  <text x="260" y="305" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Security &amp; SoD report</text>
  <text x="260" y="317" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">nomasx1-report-security-sox</text>
  <text x="450" y="311" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Monthly security &amp; segregation-of-duties…</text>
  <text x="710" y="311" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">—</text>
  <text x="780" y="311" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">⏱ on day 1 of each month at 06:00</text>
  <line x1="792" y1="308" x2="937.08" y2="308" stroke="#64748b" strokeWidth="0.8"/>
  <text x="950" y="311" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">▶</text>
  <text x="974" y="311" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">▦</text>
  <text x="998" y="311" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">✎</text>
  <text x="1022" y="311" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⧉</text>
  <text x="1046" y="311" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⇩</text>
  <text x="1070" y="311" fill="#f87171" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">✕</text>
  <rect x="240" y="332" width="840" height="26" rx="6" fill="rgba(255,255,255,0.04)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="349" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">›</text>
  <text x="268" y="349" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">nomajde</text>
  <text x="317.2" y="349" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">15</text>
  <rect x="240" y="366" width="840" height="26" rx="6" fill="rgba(255,255,255,0.04)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="383" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">⌄</text>
  <text x="268" y="383" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Framework</text>
  <text x="328.4" y="383" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">3</text>
  <rect x="240" y="392" width="840" height="20" fill="rgba(255,255,255,0.015)" stroke="#1f2937" strokeWidth="0.6"/>
  <text x="260" y="406" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">›</text>
  <text x="274" y="406" fill="#cbd5e1" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Installation and maintenance</text>
  <text x="440.0544" y="406" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">3</text>
  <rect x="20" y="156" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="171" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Shipped jobs</text>
  <text x="30" y="184" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">named, in their category</text>
  <line x1="200" y1="173.0" x2="260" y2="219" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfbj-arrow)"/>
  <rect x="20" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">One group per application</text>
  <text x="30" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Nomasx-1, Nomajde, demo…</text>
  <line x1="200" y1="307.0" x2="240" y2="344" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfbj-arrow)"/>
  <rect x="20" y="385" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="400" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Installation and maintenance</text>
  <text x="30" y="413" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">closed until opened</text>
  <line x1="200" y1="402.0" x2="274" y2="402" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfbj-arrow)"/>
  <rect x="1120" y="347" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="362" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Shipped schedule, off</text>
  <text x="1130" y="375" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">switch it on once wired</text>
  <line x1="1120" y1="364.0" x2="880" y2="311" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfbj-arrow)"/>
  <rect x="1120" y="180" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="195" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Run now</text>
  <text x="1130" y="208" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">opens Run with parameters</text>
  <line x1="1120" y1="197.0" x2="950" y2="223" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfbj-arrow)"/>
</svg>

---

## The shipped jobs \{#shipped\}

The jobs as the Jobs page lists them, by category. A shipped schedule carries the job's name; *off* means switched off as shipped — tick **Active** in [Schedule a job](./jobs/schedules.md#schedule-a-job) to start it.

### Daily work, loads and analyses \{#shipped-daily\}

| Category | Name | Id | Application | Shipped schedule |
|---|---|---|---|---|
| Daily work | Collect everything | [`nomasx1-collect-all`](#nomasx1-collect-all) | Nomasx-1 | — |
| Daily work | Collect object usage (OUT) | [`nomasx1-collect-usage`](#nomasx1-collect-usage) | Nomasx-1 | every day at 01:30, off |
| Daily work | Audit trail capture | [`nomasx1-audit-trail-1`](#nomasx1-audit-trail-1) | Nomasx-1 | every 15 minutes, off |
| Daily work | Build the cross reference | [`nomasx1-xref`](#nomasx1-xref) | Nomasx-1, Nomajde | — |
| Daily work | Re-merge security (change package) | [`nomajde-remerge-security`](#nomajde-remerge-security) | Nomajde | — |
| Data loads | Load the items file, Load the companies file, Load a month of sales, Refresh the periods | [`nomademo-*`](#nomademo) | Sales demo | — |
| Analyses | Upgrade 1 — load Oracle's object list, Upgrade 2 — analyse a path code | [`nomajde-upgrade-load-release`, `nomajde-upgrade-collect`](#nomajde-upgrade) | Nomajde | — |
| Analyses | Compare with the standard | `nomajde-standard-compare` | Nomajde | — |

### Reports and monitoring \{#shipped-reports\}

| Category | Name | Id | Application | Shipped schedule |
|---|---|---|---|---|
| Reports | Licence audit report, Security & SoD report | [`nomasx1-report-licences`, `nomasx1-report-security-sox`](#nomasx1-reports) | Nomasx-1 | the 1st of each month at 06:00, off |
| Reports | Platform synthesis report | `nomajde-report-platform` | Nomajde | the 1st of each month at 07:00, off |
| Reports | Weekly upgrade report | `nomajde-report-upgrade` | Nomajde | every Monday at 07:00, off |
| Reports | Monthly digest | [`nomademo-monthly-digest`](#nomademo) | Sales demo | — |
| Monitoring | Check the JDE servers | [`nomajde-jde-health`](#nomajde-jde-health) | Nomajde | every 5 minutes, off |
| Monitoring | Watch the instances | `nomajde-instances-watch` | Nomajde | every 15 minutes, off |
| Monitoring | Platform snapshot | `nomajde-platform-snapshot` | Nomajde | every hour, off |
| Monitoring | Platform reading (kept answers) | [`nomajde-platform-reading`](#nomajde-platform-reading) | Nomajde | every day at 06:00, off |

### Tools, installation and demonstration \{#shipped-tools\}

| Category | Name | Id | Application | Shipped schedule |
|---|---|---|---|---|
| Tools | Refresh one object's cross reference | [`nomasx1-xref-object`](#nomasx1-xref) | Nomasx-1, Nomajde | — |
| Tools | Re-merge security (all roles) | [`nomajde-remerge-security-all`](#nomajde-remerge-security-all) | Nomajde | — |
| Tools | Run a JDE report, Export a JDE table | [`nomajde-ais-report`](#nomajde-ais-report), [`nomajde-ais-export`](#nomajde-ais-export) | Nomajde | — |
| Tools | Run the tests | [`nomajde-jde-tests`](#nomajde-jde-tests) | Nomajde | — |
| Tools | Copy a JDE table | [`nomajde-copy-table`](#nomajde-copy-table) | Nomajde | — |
| Installation and maintenance | Create the applications' databases | [`deploy-databases`](#deploy-databases) | Nomasx-1, Nomajde | — |
| Installation and maintenance | Audit trail — check the prerequisites, reset the starting point, purge the values, rebuild the values | [`nomasx1-audit-trail-*`](#audit-trail) | Nomasx-1 | — |
| Installation and maintenance | Refresh the materialized views | [`nomasx1-refresh-views`](#nomasx1-refresh-views) | Nomasx-1 | — |
| Installation and maintenance | Export the reference data, Import the reference data | [`nomasx1-export-reference`, `nomasx1-import-reference`](#preload) | Nomasx-1 | — |
| Installation and maintenance | Refresh the data dictionary | [`nomajde-dictionary-refresh`](#nomajde-dictionary-refresh) | Nomajde | — |
| Installation and maintenance | Create the demo tables | [`nomademo-init-db`](#nomademo) | Sales demo | — |
| Installation and maintenance | Purge old configuration versions | [`config-versions-purge`](#config-versions-purge) | Framework | every day at 03:00, **on** |
| Demonstration | Load the sample files, Create the demo accounts | [`nomademo-*`](#nomademo) | Sales demo | — |
| Demonstration | Demo licence contract | `nomasx1-demo-licences` | Nomasx-1 | — see [Nomasx-1 jobs](../nomasx1/jobs.md#demo) |
| Demonstration | [Sample cutover plans](../nomajde/reviews/cutover-plans.md#samples) | `nomajde-cutover-samples` | Nomajde | — |

The names are given in English and French; the Jobs page shows them in the reader's language. The menu entries that start a job carry the job's name.

Four jobs are the framework's own, not part of the applications' `jobs.toml`: the framework adds them itself, under **Framework**.

- *Databases snapshot* (`liberty-databases-snapshot`, category *Monitoring*, every night at 02:40, **on**), on every installation: once a day, it keeps the size, tables, rows, dead rows and connections of each PostgreSQL database of the pools — the growth shown on [Databases](../monitoring/databases.md). Reading only; 400 days kept.
- *Licence usage report* (`liberty-usage-report`, every night at 04:17, **on**), on a licensed installation — see [Usage report](../framework/build/secure/license-key.md#usage-report).
- *Add an application* (`liberty-app-add`) and *Remove an application* (`liberty-app-remove`), category *Installation and maintenance*, without a schedule: an application of the last delivery added to the installation, its install jobs run; an application taken out of the configuration, its data kept. A superuser's only — no role gives them —, started from **Liberty Next → Overview** — see [Add or remove an application](../installation/deploy-prebuilt-apps.md#add-remove).

### Withdrawn jobs \{#withdrawn\}

An upgrade of the applications removes a shipped job they do not carry, unless the installation changed it — it is then kept and listed in the upgrade's report. Withdrawn jobs and what replaces them:

| Job | In its place |
|---|---|
| `nomasx1-init-db`, `nomasx1-init-schema-1`, `nomasx1-upgrade-schema-1` | [`deploy-databases`](#deploy-databases) creates the Nomasx-1 schema; the server's upgrade (`./liberty upgrade` — see the [CLI](../references/cli.md)) brings it up to date. |
| `nomasx1-roles` | The predefined roles, added under **Liberty Next → Administer → Access → Roles → Add a predefined role…** — see [Predefined roles](../framework/build/secure/roles-and-permissions.md#predefined). |
| `nomasx1-xref-dump-object-1` | [`nomasx1-xref-object`](#nomasx1-xref) reads one object again. |
| `nomaflow-databases-snapshot` (*Liberty databases snapshot*) | The framework's own [`liberty-databases-snapshot`](#shipped), which keeps the daily line in the same table. |
| `nomajde-daily-sync` (*Copy JDE tables to nomajde*) | Nothing: the Nomajde pages read JD Edwards directly. For a table a report or a screen needs in a Liberty database, clone [`nomajde-copy-table`](#nomajde-copy-table). |

---

## How the bundle is delivered

The path of a bundled job from the wheel to the catalogue:

| Step | What |
|---|---|
| **1. Wheel install** | `pip install liberty_apps-*.whl` puts the carried payload inside the framework's site-packages. |
| **2. `liberty-apps install`** | Copies `plugins/nomaflow/jobs.toml` to `${LIBERTY_APPS_DIR}/../plugins/nomaflow/jobs.toml` and `plugins/nomasx1/` to `${LIBERTY_APPS_DIR}/../plugins/nomasx1/`. |
| **3. Reload** | Nomaflow re-reads `jobs.toml`; the framework re-imports the `nomasx1` package; the new jobs appear in the catalogue. |

Full procedure: [Installation → Deploy prebuilt apps](../installation/deploy-prebuilt-apps.md).

### Editing or extending the bundle

The bundled `jobs.toml` lives in your install's plugins directory after `liberty-apps install`, and is changed from the Jobs pages like any job. An upgrade of the applications merges it: the shipped jobs are refreshed with their schedules, presets, alerts and the other installation settings kept, the installation's own jobs stay after them, and a job marked **Keep this job as it is on upgrade** is left as saved — see [Deploy prebuilt apps](../installation/deploy-prebuilt-apps.md#merge).

The Python callables (`plugins/nomasx1/`) are vendor-owned and refreshed on every wheel upgrade — don't edit them in place.

---

## Common parameters

Most jobs in the bundle share the same parameter shape under `[jobs.params]`:

| Parameter | Default | What |
|---|---|---|
| `apps_id` | `all` or blank | The Nomasx-1 applications the job runs for, offered as a list in **Run with parameters**. The jobs that run once per application — *Collect everything*, *Collect object usage (OUT)*, the two reports — take every application (`all`); the others are given the application when they are run, and a schedule of one of them names it under its **Parameters**. For the jobs that run for one application — the audit trail ones, the two cross-reference jobs, *Demo licence contract* — it is required: such a job does not start without it, and a schedule switched on without it is refused ([Schedules](./jobs/schedules.md#required)). |
| `source_connector` | varies | The connector to **read from** — `jdedwards`, `unused` (for jobs that don't read upstream), `oracle-target` (for DB-introspection jobs). |
| `target_connector` | `nomasx1` | The connector to **write to**. Override for a parallel install (`nomasx1-clone`). |
| `target_schema` | `public` | The schema name inside the target connector. |

Overrides at run time: **Run now** on the job's line opens *Run with parameters*. For a schedule: its own values under **Parameters** in [Schedule a job](./jobs/schedules.md#schedule-a-job).

---

## Install jobs \{#install\}

One-time provisioning. Run **once** at customer-stand-up; safe to re-run (idempotent) but pointless.

### `deploy-databases` \{#deploy-databases\}

**First-deploy DB provisioning.** Creates the application login roles and the per-target Postgres databases on the framework's `default` pool, then runs the Nomasx-1 schema bootstrap on the freshly-created database. The companion-step for the Nomajde mirror is created (empty schema — the sync jobs populate it).

| Step | Callable |
|---|---|
| `create-roles-and-databases` | `nomasx1.db:create_databases` — creates the `nomasx1` + `nomajde` roles and databases. `create_roles = true` provisions the login roles too. |
| `init-schema-nomasx1` | `nomasx1.db:init_schema` — runs the Nomasx-1 schema bootstrap on the `nomasx1` DB. |

**Parameters**

| Key | Default | What |
|---|---|---|
| `admin_connector` | `default` | The pool to issue the `CREATE DATABASE` / `CREATE ROLE` statements through. Must have those rights on the Postgres server. |
| `targets` | `["nomasx1", "nomajde"]` | Per-target databases / roles to provision. |
| `create_roles` | `true` | Set `false` if your DBA created the login roles by hand. |
| `target_connector` *(init-schema step)* | `nomasx1` | The freshly-created DB to bootstrap. |

**When to run** — once on a fresh install, right after `liberty-apps install` + reload. The deploy-databases run typically takes 5-30 seconds.

---

### `nomasx1-audit-trail-precheck-1` \{#nomasx1-audit-trail-precheck-1\}

**Read-only verification that the audit-source DB has every AUDIT_TRAIL prerequisite.** Checks LogMiner availability, archive-log mode, supplemental-logging settings, and the schema rights the audit-trail collector needs. Reports remediation SQL for any failing check.

| Step | Callable |
|---|---|
| `AUDIT_TRAIL_PRECHECK` | `nomasx1.audit_trail:j_audit_trail_precheck` |

**Parameters**

| Key | Default | What |
|---|---|---|
| `apps_id` | blank | The Nomasx-1 application, picked when the job is run. |
| `source_connector` | `unused` | Not used by the precheck — it reads via the audit-source connector configured in the application's settings. |
| `target_connector` | `nomasx1` | Where the precheck report is written. |

**When to run** — once before enabling `nomasx1-audit-trail-1`; the report's remediation SQL goes to your DBA.

---

## Preload jobs \{#preload\}

The curated **reference bundle** ships in `${LIBERTY_APPS_DIR}/../data/nomasx1-reference.tar.gz`, next to the applications' configuration. The export job builds the bundle from a source install; the import job loads it into a target install.

### `nomasx1-export-reference` \{#nomasx1-export-reference\}

**Dump the curated Nomasx-1 reference tables to a `.tar.gz` bundle.** The bundle contains `settings_*` + `sod_*` baseline rows (~2k rows, ~35 KB) — the curated reference data Nomasx-1 ships with, suitable for seeding fresh customer installs. Override `output_path` / `source_connector` via *Run with parameters*.

| Step | Callable |
|---|---|
| `export` | `nomasx1.preload:j_export_reference` |

**Parameters**

| Key | Default | What |
|---|---|---|
| `source_connector` | `nomasx1` | The DB to read the reference rows from. |
| `schema` | `public` | The schema name inside the source connector. |
| `output_path` | `${LIBERTY_APPS_DIR}/../data/nomasx1-reference.tar.gz` | Where to write the bundle. The framework's service user needs write access. |

**When to run** — when curating a vendor release (NOMANA-IT-internal); not part of typical customer ops.

---

### `nomasx1-import-reference` \{#nomasx1-import-reference\}

**Load a curated Nomasx-1 reference bundle into `target_connector`.** Operator must create the target application in *Nomasx-1 → Settings → Global → Applications* first — the import precheck refuses to start otherwise. Set `replace = true` for a destructive TRUNCATE-then-INSERT cycle.

| Step | Callable |
|---|---|
| `import` | `nomasx1.preload:j_import_reference` |

**Parameters**

| Key | Default | What |
|---|---|---|
| `target_connector` | `nomasx1` | The DB to import into. |
| `schema` | `public` | The schema name inside the target connector. |
| `bundle_path` | `${LIBERTY_APPS_DIR}/../data/nomasx1-reference.tar.gz` | The bundle to load — the one `liberty-apps install` puts in place, wherever the applications are installed. |
| `replace` | `false` | When `true`, TRUNCATE each target table before INSERT. Use only for a clean re-seed. |
| `target_apps_ids` | `1` | Comma-separated app ids to restrict the import to (e.g. `"10,20"`). Empty = all apps in the bundle. |
| `only_if_empty` | `true` | Does nothing on a database that already has applications: it keeps its own applications and reference data — the bundle is for a new database. Set `false` to import into an existing one. |

**When to run** — once after `deploy-databases`, to seed the SoD baseline + reference settings. The job is safe to re-run with `replace = false` (only adds missing rows).

---

## Copy and re-merge jobs \{#sync\}

A sample that copies a JD Edwards table into a Liberty database, and the two jobs that re-merge the JD Edwards security.

### `nomajde-copy-table` \{#nomajde-copy-table\}

**Copy a JD Edwards table into a Liberty database** — a sample, under **Tools**, for a table a report or a screen needs on the Liberty side (a custom `F55…` table, say). Clone it, then in its `copy` step set the source table and the target connector, schema and table. One `sql_copy` step with `mode = "overwrite"`: each run replaces the target with a full copy, written first into a new table swapped in at the end, so a failed run leaves the previous copy in place.

| Side | Shipped as | What to set |
|---|---|---|
| Source | `jdedwards`, schema `#SCHEMA.DTA#`, table `F0006` | The table to copy, its schema as the pool names it (`#SCHEMA.DTA#`, `#SCHEMA.CTL#`…). |
| Target | `nomajde`, schema `nomajde`, table `f0006` | The connector, schema and table it is written to. |

**Environment** — the source is read in the environment the job runs in: the schedule's or the job's **Environment**, else the pool picked on the page it was started from; `#SCHEMA.DTA#` is then that environment's own business data schema — see [Steps → SQL copy](./steps.md#sql-copy).

**Type coercion** — `type_coercion = "jde"` + `decimal_mode = "truncate"`: JD Edwards dates, scaled decimals and padded codes are converted on the way in, decimals truncated rather than rounded.

**Retry** — 2 attempts. Shipped without a schedule.

---

### `nomajde-remerge-security` \{#nomajde-remerge-security\}

**Re-merge the JDE security (F00950 / F00950W / F9006) of every parent role affected by a change captured in the active draft package.** Driven by the `nomajde.security:j_remerge_security` plugin with `scope = "package"`.

This job — and its `-all` sibling — solves the JDE-specific problem that role security is **derived** from a tree of parent → child role assignments. Changing a child role's permissions only affects production once every parent that includes it has been re-merged. Doing that by hand on a wide change is tedious and error-prone; the job walks the change package, derives the impacted parents from the captured writes, and re-runs the merge for each.

| Step | Callable |
|---|---|
| `REMERGE_SECURITY` | `nomajde.security:j_remerge_security` — reads the active draft package, derives the impacted parent set via the anchored `F00926` role queries, re-merges F00950 / F00950W / F9006 per parent. |

**Parameters**

| Key | Default | What |
|---|---|---|
| `apps_id` | `10` | Nomajde application id. |
| `source_connector` | `nomajde` | Where the merged security tables live (the Nomajde mirror that holds the F564* tables). |
| `target_connector` | `jdedwards` | The live JDE database the re-merged rows write back to. |
| `scope` | `package` | `package` → only the parents impacted by the active draft. `all` → every parent (use `nomajde-remerge-security-all` instead). |

**When to run** — as a **post-apply step** on a change package that touches roles or role-to-role assignments. Register the job's id (`nomajde-remerge-security`) on the contributing screen's `Screen.post_apply`; the framework then runs it once on the target after the bundle's rows land. Manual ▶ Run now works too, in which case the active draft on the configured application is used.

The job's diagnostics land in the run log under the `nomajde.*` logger namespace (registered by the plugin) — useful when the merge skipped a parent because its `F00926` row was missing.

**Idempotent** — re-running on the same draft package re-merges the same parents and produces the same rows. Safe to retry after a partial failure.

---

### `nomajde-remerge-security-all` \{#nomajde-remerge-security-all\}

**Re-merge the JDE security of every parent role in the system, regardless of recent changes.** Same plugin as above (`nomajde.security:j_remerge_security`) but with `scope = "all"`.

| Step | Callable |
|---|---|
| `REMERGE_SECURITY_ALL` | `nomajde.security:j_remerge_security` with `scope = "all"`. |

**When to run** — once after a clean import of the JDE security tables (`F00950` / `F00926` from a fresh extract), or as a recovery step after a known-bad merge. Not scheduled by default; not idempotent in the trivial sense (re-running on a stable system is a no-op data-wise but writes the same rows again, which can take minutes on a large JDE install).

For a partial re-merge — only the parents affected by *this* change — use `nomajde-remerge-security` (`scope = "package"`).

---

## JD Edwards monitoring and AIS jobs \{#nomajde-jde\}

Jobs that reach the JD Edwards servers themselves: Server Manager for the health of the instances, the AIS server for reports and data.

### `nomajde-jde-health` \{#nomajde-jde-health\}

**Health check of the JD Edwards servers through Server Manager.** The `nomajde.monitoring:health_check` step asks the `jde_server_manager` API connector for the instances (`instancesinfo`), runs Server Manager's health check (`health`) on every running enterprise, web and REST server, and writes one row per instance to the `jde_health` table of the Nomajde database. The rows feed [Monitoring → JDE Health Check](../nomajde/monitoring/jde-servers.md) and the overview tiles.

| Parameter | Default | What |
|---|---|---|
| `checks` | `UBE, BSFN, Port Test, Login, Interactive App, OVR` | The Server Manager checks that count; blank = all of them. |
| `groups` | blank | JSON `{"<host>-<enterprise server>": ["<host>-<instance>", …]}` — an enterprise server down or unhealthy fails its instances without checking them; when set, only the instances listed are monitored. |
| `auto_stop` | `false` | Stops a running instance that failed (`stopinstance`), and the running instances of a failed enterprise server. |
| `keep_days` | `30` | Rows older than this are removed at each run. |

**Schedule** — *Check the JDE servers*, every 5 minutes (Europe/Paris), shipped switched off: set the Server Manager address with its account (`jde_admin`) and its password on the `jde_server_manager` pool in **Liberty Next → Administer → Pools**, then make the schedule **Active**. *Nomajde → Jobs → Check the JDE servers* runs it on demand.

**Alerts** — the run fails when an instance did not pass (`failed`, `down` or `error`), after writing the rows; `on_failure` alerts are on.

---

### `nomajde-platform-reading` \{#nomajde-platform-reading\}

**Read the platform ahead of time.** Each step runs one reading of [Platform synthesis](../nomajde/synthesis.md) and its pages and keeps the answer, so those pages open at once with the moment of the reading; their *Read again* still reads live. Steps: `ARCHITECTURE`, `SERVERS`, `PERFORMANCE`, `DATABASE_INSTANCE`, `DATABASE_TABLESPACES`, `DATABASE_REDO`, `DATABASE_ACTIVITY`, `DATABASE_SESSIONS`, `DATABASE_OBJECTS`, `DATABASE_SIZE`, `CAPACITY` (30 days), `HISTORY` (90 days), `SIZES`, `PROPOSALS`. A step that fails does not stop the others. Read-only on JD Edwards.

**Schedule** — *Platform reading (kept answers)*, 06:00 every day (Europe/Paris), shipped switched off: make it **Active** so that the first person to open the pages in the morning does not wait. Each step keeps an answer for every JD Edwards environment of the `jdedwards` connector (`every_pool_of`, see [Steps → Prepare a kept answer](./steps.md#kept)), so the pages open at once whichever environment is picked; an environment that cannot be read is said in the run and the others are kept.

---

### `nomajde-ais-report` \{#nomajde-ais-report\}

**Run a JD Edwards report (UBE) through AIS and wait until it is done.** Step `nomajde.ais_steps:j_ais_report` over the `ais_connection` connector.

| Parameter | Default | What |
|---|---|---|
| `report` | — | The report to run, e.g. `R0010P`. Asked at launch, required. |
| `version` | `XJDE0001` | The version. |
| `queue` | blank | The job queue; blank = the default queue. |
| `po_values` | blank | Processing options by id, JSON: `{"1": "20261029"}` (dates `yyyyMMdd`). |
| `wait` | `true` | Waits for the end of the report. |
| `timeout_seconds` | `3600` | The run fails when the report is still running after this delay. |

The run fails when the report ends in error. The log gives the job number, the server and the final status. Run it by hand with **Run with parameters**, or give it a schedule with its own values for the parameters — one schedule per report.

---

### `nomajde-ais-export` \{#nomajde-ais-export\}

**Export a JD Edwards table or business view to an xlsx file.** Step `nomajde.ais_steps:j_ais_export`: browses the table or view through AIS and writes `<run>-<name>.xlsx` among the files of the run, the headers being AIS's column titles. The file is downloaded from the run detail, and a `send` step sends it to whoever started the run — in the portal, and by e-mail when the account has an address. A scheduled run has no such person: add recipients to the `send` step for it.

| Parameter | Default | What |
|---|---|---|
| `table` / `view` | — | The table (`F0101`) or the business view to export — one of the two. |
| `columns` | blank | Data items separated by commas (`AN8, ALPH`; `F4102.LITM` for a view's column); blank = every column. |
| `conditions` | blank | JSON: `{"AT1": "C"}` (equals) or `[["AN8", ">=", 500]]`. |
| `max_rows` | `5000` | The row limit; `0` = no limit. The log warns when JD Edwards holds more rows. |
| `filename` | blank | The file name; blank = the table or view name. |

---

### The AIS steps \{#ais-steps\}

The `nomajde.ais_steps` entry points appear in the job editor's callable picker for a `python` step and in the list of the `call_plugin` screen action. All use the `ais_connection` connector.

| Entry point | Does |
|---|---|
| `j_ais_report` | Runs a report / version, on a queue, with processing options; waits for its end. |
| `j_ais_export` | Exports a table or a view to an xlsx file of the run. |
| `j_ais_count` | Counts the rows of a table or a view matching conditions. |
| `j_ais_bsfn` | Calls a business function with its parameters; returns its output values. |
| `j_ais_orchestration` | Runs an orchestration with its inputs; returns its response. |
| `j_ais_scheduler` | Starts or stops the JD Edwards scheduler of an environment (`action = start` / `stop`). |
| `j_ais_form_flow` | Plays a sequence of steps on JD Edwards forms in one session: the first opens a form, the next act on that form or the one on top; `{{name}}` in a step is replaced from `values`. Returns the last form's fields and rows, and the state after each step. |
| `j_ais_grid_row` | Adds, changes or deletes **one** row of a form's grid (`operation = add` / `change` / `delete`). The row is looked for first (`find`, on the filter line): nothing is done unless exactly one row is found — none, for an add. `cells` gives the grid values; the buttons are the form's control ids. |
| `j_ais_record` | Adds, changes or deletes **one** record of an application whose list opens another form to edit it: found in the list form, opened with its button, `edit_form` filled (`fields`) and saved. Nothing is done unless exactly one record is found; `on_warning = refuse` saves nothing on a warning. |
| `j_ais_tests` | Plays a non-regression test suite — the step of the [`nomajde-jde-tests`](#nomajde-jde-tests) job. |

Conditions, processing options, parameters, inputs, steps and field values are given as TOML tables in the job, or as JSON text when typed in **Run with parameters** or an action's parameters. An empty text means *not set*. On an AIS error, the step fails with AIS's own message.

---

### `nomajde-jde-tests` \{#nomajde-jde-tests\}

**Plays a test suite on JD Edwards** and fails when a case fails or differs from the reference. Step `tests` — `nomajde.ais_steps:j_ais_tests`, through the suite's own connector: `ais_connection` for the AIS suites, `jde_security` for the security suite.

| Parameter | Default | What |
|---|---|---|
| `suite` | `smoke` | The suite to play — a list of the suites in **Run with parameters**. |
| `mode` | `compare` | `compare` with the reference, or `record` it. |
| `only` | blank | Only these cases (ids separated by commas); blank = all. |
| `allow_writes` | `no` | `yes` plays the cases that write on JD Edwards; otherwise they are skipped. |
| `fail_on_change` | `true` | A case that differs from the reference fails the run. |

Shipped without a schedule. See [Nomajde → Tests](../nomajde/tests.md#job).

---

### `nomajde-upgrade-load-release` and `nomajde-upgrade-collect` \{#nomajde-upgrade\}

The two steps of the [upgrade analysis](../nomajde/upgrade/analysis.md#steps); JD Edwards is only read.

| Job | Steps | What |
|---|---|---|
| `nomajde-upgrade-load-release` | `tables` (creates the tables when missing), `load` (`file_load`), `dates` | Loads Oracle's object list of a release or an update — the Excel file Oracle publishes — under a name (`release`, e.g. `UN9`). A list loaded again under the same name replaces it. The file is given when the job is run. |
| `nomajde-upgrade-collect` | `collect` | Reads the customer's objects of a path code, compares them with an object list and says what is to retrofit, how hard and for how many days. What was decided on an object is kept from one run to the next. |

Parameters of `nomajde-upgrade-collect`:

| Parameter | Default | In **Run with parameters** | What |
|---|---|---|---|
| `path_code` | `PD920` | *Path code the upgrade starts from* | The path code read. |
| `release` | blank | *Object list to compare with (its name; blank = none)* | The object list loaded by `nomajde-upgrade-load-release`. |
| `current_release` | blank | *Object list the customer already runs (optional: only what changed after it counts)* | An object then counts as updated only when Oracle changed it after that list. |
| `central_objects` | blank | *Central objects schema, when not the pool's (PD920)* | The schema of the path code's central objects. |
| `nomasx1_apps_id` | blank | *JDE of nomasx1 to read: usage kept, cross reference, UDOs (blank: the only one)* | The Nomasx-1 application that holds the same JD Edwards — needed only when Nomasx-1 holds several. |
| `nomasx1_connector` | `nomasx1` | — | The Nomasx-1 database; blank = Nomasx-1 is not read. |
| `usage` | `true` | — | An object's last use is the latest known by Object Usage Tracking, the submitted jobs and the usage Nomasx-1 kept. |
| `cross_reference` | `true` | — | The links between the customer's objects come from JD Edwards' cross reference **and** from the one Nomasx-1 builds ([`nomasx1-xref`](#nomasx1-xref)). |
| `udos` | `true` | — | The user defined objects that sit on or use an object the upgrade touches are listed and counted on each object — the inventory written by the `JDE_UDO` step of Nomasx-1. |

---

## Collection jobs \{#collect\}

### `nomasx1-collect-all` \{#nomasx1-collect-all\}

**Collect everything Nomasx-1 needs for an application, in order**, then refresh the materialised views once at the end.

| Family | Steps | On by default |
|---|---|---|
| JD Edwards security | `JDE_OBJECTS`, `JDE_OBJECTS_VERSIONS`, `JDE_SEC_OBJECTS`, `JDE_SEC_MENUS`, `SECURITY_USERS`, `SECURITY_USERS_DATA`, `SECURITY_ROLES`, `SECURITY_ASSIGNMENTS`, `JDE_TASKS`, `JDE_MENUS`, `SECURITY_MENUS`, `SECURITY_RIGHTS_*` (menus, applications, actions, per user, audit) | Yes |
| Segregation of duties | `SOD_CONFLICT_DETAILS`, `SOD_CONFLICT_SUMMARY` — the matrix of *Settings → Segregation of duties* against the security just collected | Yes |
| Licences | `LICENSE_JDE_EMPLOYEES`, `LICENSE_JDE_USERS` | Yes |
| Object Usage Tracking | `LICENSE_JDE_OUT`, `LICENSE_JDE_OUT_OBJECTS`, `LICENSE_JDE_OUT_USERS`, `LICENSE_JDE_OUT_PURGE` | Yes |
| Directory | `SECURITY_LDAP` — the LDAP / Active Directory set in *Settings → LDAP* | No |
| Activity log | `SECURITY_ACTIVITY_LOG` | No |
| Oracle database | `DB_ORA_PROPERTIES`, `DB_ORA_OPTIONS`, `DB_ORA_FEATURES`, `DB_ORA_PARTITIONS`, `DB_ORA_LICENSES` | No |
| Cross reference | `JDE_XREF_APPS`, `JDE_XREF_REPORTS`, `JDE_XREF_SPECS` — applications, reports, business views | No |
| User defined objects | `JDE_UDO` — the inventory of the user defined objects (F9860W, F9861W) and what each one names — composite pages, E1 pages, orchestrations and their steps, service requests, notifications, CafeOne layouts, One View reports, searches, processes, form extensions, watchlists; needs **JDE_UDO_OL** in *Settings → Global → JD Edwards* | No |
| Views | `REFRESH_VIEWS` | Yes |
| Kept answers | `KEEP_SOD_REVIEW`, `KEEP_WHAT_TO_FIX`, `KEEP_LICENSING_REVIEW` — prepare the answers of the [Segregation of duties review](../nomasx1/sod-review.md), [What to fix](../nomasx1/security-analysis.md) and the [Licensing review](../nomasx1/licensing-review.md), so they open at once; a failure there never fails the collection | Yes |

#### Presets \{#collect-presets\}

| Preset | Runs |
|---|---|
| **Security and SoD** | The security and the segregation of duties — the licence and OUT steps off. |
| **Licences** | The licences and OUT — the security and SoD steps off. |
| **Everything** | Every step, the directory, the activity log, the database and the applications' cross reference (`JDE_XREF_APPS`) included; the other cross-reference steps and `JDE_UDO` stay off — the [`nomasx1-xref`](#nomasx1-xref) job runs them. |

**Composite pages and E1 pages** — `SECURITY_MENUS` reads, for the applications flagged *E1 Composite* / *E1 Pages*, everything a composite page or an E1 page lets a user run: the application or report a tile opens, the forms shown in its panes, the tasks under a landing page's menu, the applications and reports an E1 page's code names. These access paths count in the rights, the segregation of duties and the licence figures of the collection.

**Applications** — the job offers the applications of *Nomasx-1 → Settings → Global → Applications* as checkboxes, with **All**. It runs once per application ticked, one after the other. The job takes every application by default (`apps_id = "all"`), on a schedule too; a schedule or a preset that names some applications collects those only.

**Params** — `source_connector = jdedwards`, `target_connector = nomasx1`. Two attempts on failure; an alert after 90 minutes.

**Menu** — *Nomasx-1 → Jobs → Collect security and SoD* and *Collect licences* run the two presets. See [Nomasx-1 jobs](../nomasx1/jobs.md).

**When to run** — daily on an active install, with two schedules: one that runs with the preset *Security and SoD* every night, one with *Licences* every week. Shipped without a schedule.

---

### `nomasx1-collect-usage` \{#nomasx1-collect-usage\}

**Collect object usage (OUT)** — JD Edwards' Object Usage Tracking alone, for one or several applications: who ran which application or report and when (F98911), the objects and the users it names, then the purge of what is too old. JD Edwards keeps this table for a limited time: run every day, the job loses no use between two full collections.

| Steps | Callable |
|---|---|
| `LICENSE_JDE_OUT`, `LICENSE_JDE_OUT_OBJECTS`, `LICENSE_JDE_OUT_USERS`, `LICENSE_JDE_OUT_PURGE` | `nomasx1.license:j_license_jde_out*` — the same four steps as in `nomasx1-collect-all`. |

**Applications** — offered as checkboxes, with **All**; one run per application ticked. A step that fails does not stop the others. Two attempts on failure.

**Schedule** — *Collect object usage (OUT)*, 01:30 every day, shipped switched off.

**Menu** — *Nomasx-1 → Jobs → Collect object usage (OUT)*, for the licence manager and the administrator. See [Nomasx-1 jobs](../nomasx1/jobs.md#entries).

---

## Report jobs \{#reports\}

### `nomasx1-report-licences` and `nomasx1-report-security-sox` \{#nomasx1-reports\}

**Render an audit report and mail it.** A [`report` step](./steps.md#report) renders the PDF — the [licence audit](../nomasx1/reports/audit-licences.md) or the [Security & SoD assessment](../nomasx1/reports/security-sox.md) — for one application; a [`notify` step](./steps.md#notify) sends it to the `nomasx1_auditor` role with the file attached.

| Parameter | Use |
|---|---|
| **Applications** | One or several applications, or **All** — one report per application. |
| **Language** | `fr` or `en`. |

**Schedule** — one per job, named after it: the 1st of each month at 06:00 (Europe/Paris), shipped switched off. Make it **Active** once the e-mail account is set in [Notifications](./notifications.md#smtp).

---

## Audit-trail jobs \{#audit-trail\}

LogMiner-driven change-data capture from the audit-source database — Oracle archive logs. Operate independently of the security / license / SoD jobs.

### `nomasx1-audit-trail-1` \{#nomasx1-audit-trail-1\}

**Capture LogMiner-driven change-data — Audit Trail using Oracle archive logs.**

| Step | Callable |
|---|---|
| `AUDIT_TRAIL` | `nomasx1.audit_trail:j_audit_trail` |

**Source connector** — `unused` here (the audit-source connector is read from the application's settings, not the job's params).

**Long-run alert** — 30 minutes.

**When to run** — typically scheduled hourly or every 15 minutes; the shipped schedule (every 15 minutes, off) is given the application under its **Parameters** before it is made **Active** — switched on without one, it is refused. Before enabling, run [`nomasx1-audit-trail-precheck-1`](#nomasx1-audit-trail-precheck-1) and fix any reported gaps.

---

### `nomasx1-audit-trail-reset-scn-1` \{#nomasx1-audit-trail-reset-scn-1\}

**Reset the last SCN used by Audit Trail for an application.** Use after a long pause (audit-trail catching up on too much history would be slow) or after switching audit sources. Default `scn = 0` makes the next run pick up the current SCN — i.e. start fresh from "now". Override `scn` via *Run with parameters* to set a specific SCN.

| Step | Callable |
|---|---|
| `AUDIT_TRAIL_RESET_SCN` | `nomasx1.audit_trail:j_audit_trail_reset_scn` |

**Params** — standard shape + `scn = 0` (the default).

**When to run** — on demand. Not scheduled.

---

### `nomasx1-audit-trail-purge-values-1` \{#nomasx1-audit-trail-purge-values-1\}

**Purge the audit-trail values to reclaim space.** Deletes rows of `AUDIT_TRAIL_VALUES` — the field-level before / after values the Audit Lookup screen filters on. The captured statements (`AUDIT_TRAIL_QUERY`) are kept, so any period can be rebuilt later with [`nomasx1-audit-trail-rebuild-values-1`](#nomasx1-audit-trail-rebuild-values-1).

| Step | Callable |
|---|---|
| `AUDIT_TRAIL_PURGE_VALUES` | `nomasx1.audit_trail:j_audit_trail_purge_values` |

**Params** — standard shape, plus:

| Param | Default | Meaning |
|---|---|---|
| `older_than_days` | `0` | `0` or less: delete every value of the application. More than `0`: delete only the values whose statement is older than that number of days. |
| `table` | `""` | Limit the purge to one table. Empty: every table. |

Records the number of value rows deleted.

**When to run** — on demand, when the values table grows too large. Not scheduled.

---

### `nomasx1-audit-trail-rebuild-values-1` \{#nomasx1-audit-trail-rebuild-values-1\}

**Rebuild the audit-trail values of a table and a period** by parsing again the statements kept in `AUDIT_TRAIL_QUERY` — after a purge, when value-level analysis is needed again. The audited columns set per table are applied, so the rebuilt values match what live capture would have written.

| Step | Callable |
|---|---|
| `AUDIT_TRAIL_REBUILD_VALUES` | `nomasx1.audit_trail:j_audit_trail_rebuild_values` |

**Params** — standard shape, plus:

| Param | Default | Meaning |
|---|---|---|
| `table` | `""` | The table to rebuild. Empty: every table. |
| `date_from`, `date_to` | `""` | The period, `YYYY-MM-DD`, end date included. Empty: no bound. |
| `replace` | `true` | Clear the values of the window first, so that running the job twice gives the same result. |

Records the number of value rows written.

**When to run** — on demand, after a purge. Not scheduled.

---

## Maintenance jobs \{#maintenance\}

### `nomasx1-refresh-views` \{#nomasx1-refresh-views\}

**Refresh materialised views** — speeds up Nomasx-1 queries. All major collection jobs run this at their end, so a dedicated invocation is rarely needed. Useful after a manual SQL data fix or a bulk import.

| Step | Callable |
|---|---|
| `refresh-views` | `nomasx1.db:refresh_views` |

**Params** — `target_connector = nomasx1`.

**When to run** — after a manual data fix; not scheduled.

---

### `nomasx1-xref` and `nomasx1-xref-object` \{#nomasx1-xref\}

**The cross reference of the JD Edwards objects** — applications, reports, views, tables, structures, functions, event rules — written to the Nomasx-1 database.

| Job | Steps | What |
|---|---|---|
| `nomasx1-xref` | `JDE_XREF_APPS`, `JDE_XREF_REPORTS`, `JDE_XREF_SPECS`, `JDE_UDO` | Builds the cross reference: what JD Edwards changed since the last run (`object_id = changed`, the default) or everything (`all`). |
| `nomasx1-xref-object` | `JDE_XREF_OBJECT` | Reads one object again (`object_id`, required: `P01012`, `R0006P`, `F0101`…) — a few seconds. |

Both ask for the JD Edwards source (`apps_id`, a list of the Nomasx-1 applications, required) in **Run with parameters**. Shipped without a schedule.

---

### `nomajde-dictionary-refresh` \{#nomajde-dictionary-refresh\}

**Creates the dictionary entries the Explorer models of Nomajde lack**, from the JD Edwards data dictionary (description, type, decimals, UDC lookup), one scan per table; the connectors are rebuilt at the end so the labels show at once. `models` (a list of the models; blank = every model) limits it. Step `refresh` — `liberty.jobs.dictionary:refresh_model_dictionary`.

---

### The sales demo jobs \{#nomademo\}

The `nomademo-*` jobs (create the tables, load the items, companies and sales files, refresh the periods, load the sample files, create the demo accounts, the monthly digest) serve the demo application — see [The sales demo](../framework/demo-app.md#loads). The demo is optional: a new installation does not get it, and its jobs come with it once it is added from **Liberty Next → Overview** — see [Add or remove an application](../installation/deploy-prebuilt-apps.md#add-remove).

---

### `config-versions-purge` \{#config-versions-purge\}

**Purge the old configuration versions** kept by the [configuration history](../framework/configuration/config-history.md) — file snapshots and screen bundles. For each file, a version is removed when it is beyond the 20 most recent or older than 90 days; the newest version of each file is always kept, so the history never empties.

| Step | Callable |
|---|---|
| `purge` | `liberty.jobs.maintenance:purge_config_versions` |

**Step arguments** — `max_versions = 20`, `max_age_days = 90`; `0` or less turns that rule off.

Records the number of versions removed. Two attempts in all on failure.

**Schedule** — *Purge old configuration versions*, every day at 03:00 (Europe/Paris), shipped **active**.

The size of the stored versions, a dry-run preview of what the job would remove and a run on the spot are on [Monitoring → Retention](../monitoring/retention.md#stores), with the other stores the server keeps.

---

## Scheduling tips

A typical cadence on an active install:

| Time | Job |
|---|---|
| 01:30 | *Collect object usage (OUT)* (the shipped schedule), every application. |
| 03:00 | *Collect everything*, a schedule that runs with the preset *Security and SoD*, `all` applications. |
| Sunday 04:00 | *Collect everything*, a second schedule with the preset *Licences*. |
| 1st of the month 06:00 | The two report jobs (their shipped schedules). |

Audit-trail (`nomasx1-audit-trail-1`) typically runs every 15-60 minutes — a separate cadence from the collection.

The shipped schedules are switched off. Make one **Active**, or add one, in [Schedule a job](./jobs/schedules.md#schedule-a-job) — from the job's line on the Jobs page, from the Schedule page or from the job editor. The main jobs — the collection and the two reports — head the list under **Main jobs**.

---

## Common pitfalls

| Mistake | Symptom | Fix |
|---|---|---|
| A delivered job whose steps were changed is not updated by a wheel upgrade. | The upgrade lists it as kept. | Schedules, presets, alerts and parameter values survive an upgrade on their own; keep the steps as delivered, or mark the job `override = true` — see [Deploy prebuilt apps](../installation/deploy-prebuilt-apps.md#merge). |
| Collection job fails with `No module named 'nomasx1'`. | Plugin code isn't in the framework's plugins path. | Run `liberty-apps install --target $LIBERTY_APPS_DIR` to materialise the payload; reload the framework. |
| `nomasx1-import-reference` fails with *"target application not found"*. | Application not created in *Nomasx-1 → Settings → Global → Applications*. | Create the app in the UI first; the precheck refuses to start otherwise. |
| `deploy-databases` errors with permission denied. | `default` pool can't create DBs / roles. | Temporarily point `default` at a Postgres superuser; revert after the run. |
| Schedule set but job doesn't fire. | The schedule is switched off (as shipped): its line is struck through on the Jobs page. | Tick **Active** in [Schedule a job](./jobs/schedules.md#schedule-a-job). |
| A copy of a JD Edwards table fails with *no schema mapping*. | The source schema is written as the pool names it (`#SCHEMA.DTA#`) and the pool of that environment does not set that name. | Set the schema name on the pool, or write the schema itself in the step. |
| Audit trail starts producing thousands of rows per minute. | The job started from SCN 0 — replaying the whole archive log. | Run `nomasx1-audit-trail-reset-scn-1` (default `scn = 0` → next run picks current SCN) to start fresh. |
| Materialised views show stale data after a custom SQL fix. | The collection job's end-of-run REFRESH_VIEWS step didn't run (you bypassed it). | Run `nomasx1-refresh-views` manually. |

---

## What's next

- [Deploy prebuilt apps](../installation/deploy-prebuilt-apps.md) — how the bundle reaches the install in the first place.
- [Nomaflow → Jobs → Catalog](./jobs/catalog.md) — the Jobs page: categories, schedules, running on demand, *Run with parameters*.
- [Nomaflow → Schedules](./jobs/schedules.md) — a job's schedules and the Schedule a job dialog.
- [Nomaflow → Runs → History](./runs/history.md) — the per-run detail page where the bundled jobs' output lands.
- [Nomaflow → Custom Python](./custom-python.md) — how to write your own callables alongside the bundled `nomasx1.*` ones.
