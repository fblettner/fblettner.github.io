---
title: Liberty databases
description: "Nomaflow → Liberty databases: every PostgreSQL database the Liberty installation uses (liberty, nomasx1, nomajde…) read from Postgres's own statistics — size and growth, the largest tables, dead rows, last vacuum and analyse, connections, reads served from memory — with the findings first and the jobs of the last 30 days; the daily snapshot job that keeps the growth."
keywords: [Nomaflow, Liberty Next, PostgreSQL, databases, database size, growth, autovacuum, vacuum, analyse, dead rows, connections, max_connections, cache hit, snapshot, monitoring]
---

# Liberty databases

**Nomaflow → Liberty databases** shows the platform's own databases as PostgreSQL sees them at the moment of the read: every database the installation uses — the framework's `liberty` database, which holds the job history, and the applications' databases such as `nomasx1` and `nomajde`. What the figures point at comes first — autovacuum off or behind, a table never analysed, a transaction left open, connections close to the limit, a database growing fast — then the size and growth of each database, its largest tables and the jobs of the last 30 days.

The page only reads. Postgres vacuums and analyses each table itself (autovacuum), so nothing is scheduled to do it: the page shows whether it keeps up.

---

## At a glance

<svg viewBox="0 0 1320 532" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nfldb-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nfldb-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nfldb-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nfldb-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="468" rx="14" fill="url(#nfldb-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#4a9eff" fontSize="14" fontFamily="system-ui, sans-serif">⛁</text>
  <text x="260" y="44" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Liberty databases</text>
  <text x="260" y="60" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">The platform's own databases as PostgreSQL sees them now, and what the figures point at.</text>
  <rect x="1002" y="34" width="78" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1041.0" y="48.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Read again</text>
  <line x1="220" y1="74" x2="1100" y2="74" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240.0" y="86" width="274.6666666666667" height="40" rx="8" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <rect x="250.0" y="96" width="20" height="20" rx="5" fill="rgba(255,255,255,0.05)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="278.0" y="102" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Overview</text>
  <text x="278.0" y="117" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">The databases, their size and growth</text>
  <rect x="522.6666666666667" y="86" width="274.6666666666667" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="532.6666666666667" y="96" width="20" height="20" rx="5" fill="rgba(255,255,255,0.05)" stroke="#4ade80" strokeWidth="1"/>
  <text x="560.6666666666667" y="102" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Tables</text>
  <text x="560.6666666666667" y="117" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">The largest tables, vacuum and analyse</text>
  <rect x="805.3333333333334" y="86" width="274.6666666666667" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="815.3333333333334" y="96" width="20" height="20" rx="5" fill="rgba(255,255,255,0.05)" stroke="#c084fc" strokeWidth="1"/>
  <text x="843.3333333333334" y="102" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Jobs</text>
  <text x="843.3333333333334" y="117" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">The runs of the last 30 days · 1 to review</text>
  <rect x="240.0" y="136" width="161.6" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250.0" y="159" fill="#4ade80" fontSize="15" fontWeight="700" fontFamily="system-ui, sans-serif">3 / 3</text>
  <text x="250.0" y="174" fill="#64748b" fontSize="7.5" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">DATABASES</text>
  <rect x="409.6" y="136" width="161.6" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="419.6" y="159" fill="#4a9eff" fontSize="15" fontWeight="700" fontFamily="system-ui, sans-serif">1.4 GB</text>
  <text x="419.6" y="174" fill="#64748b" fontSize="7.5" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">IN ALL</text>
  <rect x="579.2" y="136" width="161.6" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="589.2" y="159" fill="#4a9eff" fontSize="15" fontWeight="700" fontFamily="system-ui, sans-serif">212</text>
  <text x="589.2" y="174" fill="#64748b" fontSize="7.5" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">TABLES</text>
  <rect x="748.8" y="136" width="161.6" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="758.8" y="159" fill="#c084fc" fontSize="15" fontWeight="700" fontFamily="system-ui, sans-serif">31 / 100</text>
  <text x="758.8" y="174" fill="#64748b" fontSize="7.5" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">CONNECTIONS (SERVER)</text>
  <rect x="918.4" y="136" width="161.6" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="928.4" y="159" fill="#4ade80" fontSize="15" fontWeight="700" fontFamily="system-ui, sans-serif">64</text>
  <text x="928.4" y="174" fill="#64748b" fontSize="7.5" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">DAYS OF HISTORY</text>
  <rect x="240" y="192" width="840" height="104" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="208" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">WHAT THE FIGURES SAY</text>
  <line x1="240" y1="216" x2="1080" y2="216" stroke="#1f2937" strokeWidth="1"/>
  <circle cx="256" cy="233" r="4" fill="#fb923c"/>
  <text x="268" y="236" fill="#64748b" fontSize="7.5" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">MAINTENANCE</text>
  <text x="360" y="236" fill="#e2e8f0" fontSize="8.8" fontFamily="system-ui, sans-serif">nomasx1: audit_rows has 48,210 dead rows for 120,400 live — autovacuum is behind (last vacuum 2026-10-02 03:10).</text>
  <circle cx="256" cy="253" r="4" fill="#4a9eff"/>
  <text x="268" y="256" fill="#64748b" fontSize="7.5" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">SIZE</text>
  <text x="360" y="256" fill="#e2e8f0" fontSize="8.8" fontFamily="system-ui, sans-serif">nomasx1 grew by 62 % in 30 days (632 MB → 1.0 GB).</text>
  <circle cx="256" cy="273" r="4" fill="#4ade80"/>
  <text x="268" y="276" fill="#64748b" fontSize="7.5" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">DATABASES</text>
  <text x="360" y="276" fill="#e2e8f0" fontSize="8.8" fontFamily="system-ui, sans-serif">liberty: nothing to flag.</text>
  <rect x="240" y="306" width="840" height="176" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="322" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">DATABASES</text>
  <text x="326.7" y="322" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Postgres vacuums and analyses each table itself (autovacuum): nothing is scheduled here to do it.</text>
  <rect x="252" y="332" width="816" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="262" y="349.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DATABASE</text>
  <text x="342" y="349.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">POOLS</text>
  <text x="414" y="349.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SIZE</text>
  <text x="474" y="349.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">GROWTH (UP TO 30 DAYS)</text>
  <text x="616" y="349.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SIZE, LAST 90 DAYS</text>
  <text x="732" y="349.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DEAD ROWS</text>
  <text x="812" y="349.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CONNECTIONS</text>
  <text x="902" y="349.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">READ FROM MEMORY</text>
  <text x="1028" y="349.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">VERSION</text>
  <rect x="252" y="364" width="816" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="262" y="380.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">liberty</text>
  <text x="342" y="380.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">default</text>
  <text x="414" y="380.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">64 MB</text>
  <text x="474" y="380.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">+4 %</text>
  <text x="616" y="380.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif"></text>
  <text x="732" y="380.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">1,240</text>
  <text x="812" y="380.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">9</text>
  <text x="902" y="380.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">99.9 %</text>
  <text x="1028" y="380.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">16.4</text>
  <rect x="252" y="394" width="816" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="262" y="410.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">nomajde</text>
  <text x="342" y="410.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">nomajde</text>
  <text x="414" y="410.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">292 MB</text>
  <text x="474" y="410.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">+3 %</text>
  <text x="616" y="410.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif"></text>
  <text x="732" y="410.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">3,870</text>
  <text x="812" y="410.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">4</text>
  <text x="902" y="410.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">99.6 %</text>
  <text x="1028" y="410.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">16.4</text>
  <rect x="252" y="424" width="816" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="262" y="440.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">nomasx1</text>
  <text x="342" y="440.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">nomasx1</text>
  <text x="414" y="440.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1.0 GB</text>
  <rect x="474" y="429.0" width="41" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="494.5" y="440.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">+62 %</text>
  <text x="616" y="440.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif"></text>
  <text x="732" y="440.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">48,900</text>
  <text x="812" y="440.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">18</text>
  <text x="902" y="440.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">98.7 %</text>
  <text x="1028" y="440.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">16.4</text>
  <polyline points="616,384 633,380 649,380 666,377 683,374 699,374 716,370" fill="none" stroke="#4a9eff" strokeWidth="1.5"/>
  <polyline points="616,414 633,414 649,407 666,407 683,407 699,400 716,400" fill="none" stroke="#4a9eff" strokeWidth="1.5"/>
  <polyline points="616,444 633,443 649,440 666,438 683,436 699,433 716,430" fill="none" stroke="#4a9eff" strokeWidth="1.5"/>
  <text x="252" y="472" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Tables: the 15 largest of each database, dead rows, changed since analyse, last vacuum and analyse. Jobs: runs by state, jobs that failed.</text>
  <rect x="20" y="86" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="101" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Three tabs</text>
  <text x="30" y="114" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">warnings counted on each</text>
  <line x1="200" y1="103.0" x2="240" y2="106" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfldb-arrow)"/>
  <rect x="20" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Headline figures</text>
  <text x="30" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">orange near the limit</text>
  <line x1="200" y1="167.0" x2="240" y2="160" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfldb-arrow)"/>
  <rect x="20" y="238" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="253" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Findings first</text>
  <text x="30" y="266" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">orange warn · blue info · green ok</text>
  <line x1="200" y1="255.0" x2="254" y2="233" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfldb-arrow)"/>
  <rect x="20" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">One row per database</text>
  <text x="30" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">pools that share it, together</text>
  <line x1="200" y1="347.0" x2="280" y2="388" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfldb-arrow)"/>
  <rect x="1120" y="34" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="49" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Read again</text>
  <text x="1130" y="62" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Postgres's figures, now</text>
  <line x1="1120" y1="51.0" x2="1078" y2="45" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfldb-arrow)"/>
  <rect x="20" y="494" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="509" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Growth, up to 30 days</text>
  <text x="30" y="522" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">from the daily snapshot</text>
  <line x1="200" y1="511.0" x2="492" y2="448" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfldb-arrow)"/>
  <rect x="1120" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Read from memory</text>
  <text x="1130" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">share of reads cached</text>
  <line x1="1120" y1="317.0" x2="926" y2="352" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfldb-arrow)"/>
</svg>

---

## Which databases \{#databases\}

The page lists every PostgreSQL database the installation's pools point at — the pools of **Liberty Next → Data → Connectors** (see [Pools](../framework/connectors.md#pools)). A database is listed once: the pools that reach it are shown together in the **Pools** column, and the first of them that answers reads it. Pools on another database engine, HTTP servers and LDAP directories are left out.

A database that cannot be read is said in the findings, with its pools and the error; the others are still read.

Every figure is Postgres's at the moment of the read. **Read again**, at the top right, reads them anew.

---

## The three tabs \{#tabs\}

| Tab | Shows |
|---|---|
| **Overview** — the databases, their size and growth | The headline figures, the findings about the databases, and one row per database. |
| **Tables** — the largest tables, vacuum and analyse | The findings about vacuum and analyse, and the largest tables of each database. |
| **Jobs** — the runs of the last 30 days | The findings about the jobs, the runs by state and the jobs that failed, by their names. |

Each tab card counts its warnings (*N to review*). The page remembers the last tab opened, in the browser.

### Overview \{#overview\}

The headline figures:

| Figure | Is |
|---|---|
| **Databases** | The databases read, out of those listed — orange when one could not be read. |
| **In all** | The size of all the databases read. |
| **Tables** | Their tables. |
| **Connections (server)** | The connections open on the Postgres server, out of its `max_connections` — orange from 80 %. |
| **Days of history** | The days kept by the [snapshot job](#snapshot) over the last 90 days. |

Then one row per database:

| Column | Shows |
|---|---|
| **Database**, **Pools** | The database's name and the pools that reach it. |
| **Size** | Its size now. |
| **Growth (up to 30 days)** | Its size now against the first snapshot of the last 30 days — orange from +50 %. While the history is shorter than 30 days, the oldest snapshot is taken and the cell says over how many days (*in 12 days*). A dash without a snapshot from before today. |
| **Size, last 90 days** | A line drawn from the snapshots; *no snapshot yet* before the job has run twice. |
| **Dead rows** | The rows deleted or updated that vacuum has not cleaned yet, all tables together. |
| **Connections** | The connections open on this database. |
| **Read from memory** | The share of the blocks read that were found in Postgres's memory. |
| **Version** | The Postgres version of the server. |

### Tables \{#tables\}

One block per database, headed with its size and its number of tables, listing its 15 largest tables (indexes included): **Table** (with its schema when it is not `public`), **Size**, **Rows**, **Dead rows** (orange when autovacuum is behind on it), **Changed since** — the rows changed since the last analyse —, **Last vacuum** and **Last analyse**, whichever of the manual or automatic one is the latest.

### Jobs \{#jobs\}

The runs of the Nomaflow jobs over the last 30 days: one figure per state (succeeded, failed, missed…), then the jobs that failed, by their names, the most failures first, with their failed runs out of their runs. The detail of each run is in **Operations → Job Runs** — see [Run history](./runs/history.md).

---

## What the figures say \{#findings\}

Each finding has a level — orange to review, blue for information, green when a database or the jobs have nothing to flag — and an area; the warnings come first.

| Area | Finding | When |
|---|---|---|
| Databases | *could not be read* | No pool of the database answers; the error is given. |
| Maintenance | *autovacuum is off* | The server's `autovacuum` setting is off: dead rows are never cleaned and the statistics go stale. |
| Maintenance | *autovacuum is behind* | A table has at least 10,000 dead rows, and more than 20 % of its live rows. |
| Maintenance | *has never been analysed* (information) | A table of at least 10,000 rows has never been analysed: its query plans are guessed. |
| Maintenance | *transactions since the last freeze* | The database's oldest unfrozen transaction is a billion transactions old — half way to the limit where Postgres stops to protect itself. |
| Activity | *a transaction has been open for N minutes* | A transaction has been open for an hour or more: vacuum cannot clean what it may still see. |
| Activity | *queries running for more than 5 minutes* (information) | A query has been running for more than 5 minutes. |
| Activity | *connections of the N their server allows* | The server's connections reach 80 % of `max_connections`. Said once per server, naming the databases it holds (*liberty, nomajde: 85 connections of the 100 their server allows.*). |
| Activity | *session(s) of other accounts that the pool's account cannot see* (information) | Postgres hides from the pool's account what the sessions of other accounts are doing: an open transaction or a long query in them is not checked. Granting `pg_read_all_stats` to that account lets the page see them. |
| Activity | *% of the reads come from memory* (information) | Less than 95 % of the reads are served from memory, over at least 100,000 block reads: the server may lack memory for its data. |
| Size | *grew by N % in N days* (information) | A database grew by 50 % or more over 30 days — or over the days of history kept, when there are fewer —, from the snapshots. |
| Jobs | *failed N time(s)* | A job, named by its name, failed at least once in the last 30 days. |
| Jobs | *scheduled run(s) did not happen* | Scheduled runs were missed in the last 30 days — see [Missed schedules](./jobs/schedules.md#missed). |

---

## The snapshot job \{#snapshot\}

The growth comes from the job **Liberty databases snapshot** (`nomaflow-databases-snapshot`, category *Monitoring*). Once a day it keeps, for each database, its size, tables, rows, dead rows and connections — one line per database and day, next to the job history. Run again the same day, it replaces the day's line. It reads only, and keeps 400 days.

| | |
|---|---|
| Shipped schedule | Every day at 02:30 (Europe/Paris), active. |
| Step | One Python step, `snapshot`, stopped after 5 minutes. |
| Kept | 400 days; older lines are removed by the job itself. |

Its schedule is changed, paused or resumed like any other — see [Schedules](./jobs/schedules.md). Without it, the page still reads every database; only **Growth (up to 30 days)**, **Size, last 90 days** and **Days of history** stay empty.

---

## What the page does not do \{#limits\}

- It changes nothing: no vacuum, no analyse, no setting, no session ended. What a finding calls for is done on the Postgres server.
- It does not schedule any maintenance: Postgres's autovacuum vacuums and analyses each table as it changes, and the page shows whether it keeps up.
- It does not read the JD Edwards database: that is [Database audit](../nomajde/monitoring/database-audit.md) in Nomajde.
- It does not show the connection pools of the server process: that is the **Database pools** panel of [the Monitoring page](../monitoring/dashboard.md#pools).

---

## Access \{#access\}

Superusers see the page. For another role, the **Liberty databases** entry of the Nomaflow menu gives the page (`page:nomaflow:databases`); the figures are read by a function of Nomaflow, which needs a **Pattern (expert)** rule `plugin:nomaflow.databases:*` under *Beyond the menus* — see [Roles and permissions](../framework/build/secure/roles-and-permissions.md#access).

---

## Tips & best practices \{#tips\}

- **Look at the warnings first.** A table where autovacuum is behind, or a transaction left open for hours, slows every screen that reads it long before the disk fills up.
- **A transaction left open** is often a session left idle in a transaction by a tool or a script: end it on the Postgres server, then check that the dead rows go down at the next vacuum.
- **See every session.** Postgres shows another account's transaction start only to that account, a superuser or a member of `pg_read_all_stats`: the page says how many sessions it cannot see, and granting `pg_read_all_stats` to the pools' account lets it check every open transaction.
- **Keep the snapshot job active**: the growth over 30 days needs 30 days of snapshots; until then it is measured over the days kept.

---

## Related

- [Overview dashboard](./dashboard.md) — the state of the scheduler.
- [Shipped jobs](./bundled-jobs.md#shipped-reports) — the monitoring jobs.
- [Monitoring — overview](../monitoring/overview.md) — the server's own monitoring.
- [Retention](../monitoring/retention.md) — what the server keeps and how much it takes.
