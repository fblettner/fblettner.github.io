---
title: Database audit
description: "Monitoring → Database audit in Nomajde: the JD Edwards EnterpriseOne database read live from its own dictionary — Oracle, SQL Server, Db2 for Linux / UNIX / Windows or Db2 for i (IBM i) — the way an audit reads it: the instance and its memory, what the figures say, storage and the interface tables to purge, where the time goes, backups and exports, the distribution of reads, the most expensive statements with their plans, statistics and maintenance windows, the database over time from snapshots and sampled sessions, and the audit as a PDF report and an Excel workbook — without any Diagnostics or Tuning Pack view."
keywords: [Nomajde, JD Edwards, JDE E1, database audit, Oracle, database snapshot, active session sampling, Data Pump, RMAN, interface tables, EDSP, purge, maintenance window, statistics gathering, execution plan, physical reads, PDF report, Excel workbook, tablespace, NOARCHIVELOG, redo logs, buffer cache, hard parse, sessions, invalid objects, unusable indexes, statistics, control_management_pack_access, AWR, ASH, SQL Server, transaction log, data files, Db2, Db2 for i, IBM i, AS/400, disk pools, ASP, journals]
---

# Database audit

**Monitoring → Database audit** reads the JD Edwards database live from its own dictionary, the way an audit reads it: what the instance is, what the figures say, then the details by subject in five tabs. It is read-only. Four databases are read — **Oracle**, **SQL Server**, **Db2 for Linux / UNIX / Windows** and **Db2 for i** (IBM i, AS/400) — with the same sections and the same rules, each in its own words: see [Per database](#databases). On another database, the page says the database the JD Edwards pool is on and reads nothing.

On Oracle, no AWR, ASH, ADDM or advisor view is read: they belong to packs licensed separately, and reading them would itself count as a use. The page reads the database's own views only: the activity figures count since the instance started, and the [Over time](#over-time) tab keeps its own history.

**Report (PDF)** and **Workbook (Excel)**, beside the refresh button, write the audit as a document to read and as a workbook to work from — see [Report and workbook](#report).

---

## At a glance

<svg viewBox="0 0 1200 386" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="ndbg-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="ndbg-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="ndbg-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="ndbg-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="348" rx="14" fill="url(#ndbg-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Database audit</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">The JD Edwards database read live from its own dictionary: size, activity, what costs the most, what is broken.</text>
  <text x="960" y="43" fill="#94a3b8" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">Updated 14:02</text>
  <rect x="863" y="28" width="24" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="875.0" y="42.5" fill="#94a3b8" fontSize="11" textAnchor="middle" fontFamily="system-ui, sans-serif">↻</text>
  <rect x="750" y="28" width="105" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="802.5" y="42.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Workbook (Excel)</text>
  <rect x="659" y="28" width="83" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="700.5" y="42.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Report (PDF)</text>
  <rect x="240" y="84" width="137" height="36" rx="8" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="252" y="99" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Overview</text>
  <text x="252" y="112" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">The instance and what the…</text>
  <rect x="385" y="84" width="137" height="36" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1.2"/>
  <text x="397" y="99" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Storage</text>
  <text x="397" y="112" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Size, tablespaces, the la…</text>
  <rect x="530" y="84" width="137" height="36" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1.2"/>
  <text x="542" y="99" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Activity</text>
  <text x="542" y="112" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Cache and waits, statemen…</text>
  <rect x="675" y="84" width="137" height="36" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1.2"/>
  <text x="687" y="99" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Objects</text>
  <text x="687" y="112" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Invalid objects, indexes,…</text>
  <rect x="820" y="84" width="137" height="36" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1.2"/>
  <text x="832" y="99" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Over time</text>
  <text x="832" y="112" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Figures per interval, the…</text>
  <rect x="240" y="132" width="720" height="108" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="150" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">INSTANCE</text>
  <text x="252" y="170" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Oracle 19.0 · instance ORCL @ JDEDB01 · database ORCL · PDB JDEPD · mode ARCHIVELOG</text>
  <text x="252" y="186" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">control_management_pack_access NONE · cursor_sharing EXACT · pga_aggregate_limit 4 GB · sga_target 0 · streams_pool_size 0</text>
  <text x="252" y="204" fill="#4a9eff" fontSize="9" fontFamily="system-ui, sans-serif">buffer cache 6,144 MB · shared pool 2,048 MB · large pool 128 MB · streams pool 64 MB · SGA at most 12,288 MB</text>
  <text x="252" y="222" fill="#64748b" fontSize="8.5" fontStyle="italic" fontFamily="system-ui, sans-serif">A pluggable database: a memory parameter at 0 may only mean it is set at the container level.</text>
  <text x="240" y="260" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">WHAT THE FIGURES SAY</text>
  <circle cx="250" cy="285.5" r="3.5" fill="#fb923c"/>
  <text x="262" y="289" fill="#64748b" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ACTIVITY</text>
  <text x="410" y="289" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Since startup: 6.2 active sessions on average for 8 processor(s), 22 % of their time on processor…</text>
  <circle cx="250" cy="304.5" r="3.5" fill="#fb923c"/>
  <text x="262" y="308" fill="#64748b" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DISTRIBUTION OF READS</text>
  <text x="410" y="308" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Objects accounting for a large share of the physical reads: F47012 (31.2 %), F4211 (12.8 %).</text>
  <circle cx="250" cy="323.5" r="3.5" fill="#fb923c"/>
  <text x="262" y="327" fill="#64748b" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">BACKUPS AND EXPORTS</text>
  <text x="410" y="327" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">2 of the 9 known Data Pump jobs started during business hours (Monday–Friday, 08:00–19:00).</text>
  <circle cx="250" cy="342.5" r="3.5" fill="#4a9eff"/>
  <text x="262" y="346" fill="#64748b" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">OBJECTS AND STATISTICS</text>
  <text x="410" y="346" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Statistics are gathered automatically in 7 maintenance window(s), 52 h per week in total.</text>
  <rect x="20" y="90" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="105" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Five tabs</text>
  <text x="30" y="118" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">each counts its points to review</text>
  <line x1="200" y1="107.0" x2="240" y2="100" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ndbg-arrow)"/>
  <rect x="20" y="188" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="203" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The memory as it is</text>
  <text x="30" y="216" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the pools' real sizes, PDB included</text>
  <line x1="200" y1="205.0" x2="252" y2="200" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ndbg-arrow)"/>
  <rect x="20" y="306" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="321" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">What the figures say</text>
  <text x="30" y="334" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">amber to review, blue to know</text>
  <line x1="200" y1="323.0" x2="250" y2="286" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ndbg-arrow)"/>
  <rect x="1000" y="14" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="29" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Report · Workbook</text>
  <text x="1010" y="42" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">PDF to read, every row in Excel</text>
  <line x1="1000" y1="31.0" x2="845" y2="50" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ndbg-arrow)"/>
  <rect x="1000" y="58" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="73" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Refresh</text>
  <text x="1010" y="86" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">every section live, for everybody</text>
  <line x1="1000" y1="75.0" x2="875" y2="50" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ndbg-arrow)"/>
  <rect x="1000" y="112" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="127" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Over time</text>
  <text x="1010" y="140" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">snapshots and sampling runs</text>
  <line x1="1000" y1="129.0" x2="920" y2="112" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ndbg-arrow)"/>
</svg>

---

## The five tabs \{#tabs\}

Each tab says, beside its description, how many of its points are to review.

| Tab | Sections |
|---|---|
| **Overview** | **Instance** and **What the figures say**. |
| **Storage** | **Size**, **Tablespaces**, **Largest tables**, **Interface and log tables**. |
| **Activity** | **Activity**, **Where time was waited**, **Sessions**, **Redo logs**, **Backups and exports**, **Distribution of reads**, **Most expensive SQL statements**. |
| **Objects** | **Objects and statistics**. |
| **Over time** | The figures per interval kept by the snapshots, how fast the tablespaces fill, the active sessions sampled — see [Over time](#over-time). |

### Overview \{#overview\}

**Instance** gives the version, the instance and its server, the database (with its pluggable database when there is one), the archive mode, the platform and the parameters that matter (`control_management_pack_access`, `cursor_sharing`, `db_block_size`, `open_cursors`, `pga_aggregate_limit`, `db_cache_size`, `shared_pool_size`, `streams_pool_size`, `processes`, `sga_target`, `undo_retention`…). Under them, the memory as it is: **buffer cache**, **shared pool**, **large pool**, **streams pool** and **SGA at most**, in MB. In a pluggable database a memory parameter at 0 may only mean that it is set at the container level: the sizes shown are the real ones, and the page says so.

**What the figures say** lists every section's findings, those to review first — see [What the figures say](#findings).

### Storage \{#storage\}

**Size** by what each owner holds — business data, control tables, central objects, system, object librarian, data dictionary, Oracle, other —; **Tablespaces** with what they use and may grow to; **Largest tables**, their indexes and LOBs counted in, with their description from the Object Librarian — read through the pool's database link when the Object Librarian is in another database. When the account may not read it, the sizes are shown without the descriptions, and *What the figures say* names the table to grant.

**Interface and log tables** (Oracle) lists the EDI tables (F47…), the interfaces' Z files and the job and usage logs (F986110, F986110R, F98911), the largest first: the table, its description, its kind (**EDI**, **Interface (Z file)**, **Log**), its size, its rows, and the rows **Inserted** and **Deleted** since the table's statistics. **Count** reads one table in full — it may take a while on a large one — and gives its rows **processed** and **not processed** by its processing flag (`EDSP`; a job's status for F986110), with the **Oldest** and **Newest** date. A table with rows inserted and none deleted is never purged: *What the figures say* names it.

### Activity \{#activity\}

**Activity** puts five figures on one strip — cache hit ratio, hard parses, executions, commits, sorts on disk — and, on Oracle, where the database's time went since it started: the **sessions at work on average** against the processors, the share **of their time on a processor**, the **processors used by the database** and the **server processors busy**, with the share waiting on disks. **Where time was waited** gives each wait its total, its count and its duration (**ms each**): a slow read and too many fast reads do not call for the same action.

**Sessions** groups the sessions by program — JDE kernels, JDE batches, web / AIS servers, JDE development clients, tools, and this reading's own sessions (*Liberty (this reading)*), which are never counted as a tool. **Redo logs** shows the groups and their switches hour by hour.

**Backups and exports** (Oracle) lists the **Data Pump jobs** — their start (the creation of their master table), state, sessions and master table size, then the sessions of those running —, the **RMAN backups of the last 30 days** and the **scheduler jobs that run an export or a backup**. An export started by cron on the server is not seen. The times are the database server's.

**Distribution of reads** (Oracle) gives, under **Physical reads**, **Logical reads** and **Row lock waits**, the tables and indexes of the JDE owners that take the most since the instance started — an index or a LOB under its table, described from the Object Librarian, with its share of the whole database's (**% of all**). A table's counter starts again when the table is emptied (truncate) or rebuilt: an interface table emptied by its batch may show less than it read. With the [Database snapshot](../jobs.md#db-snapshot) job scheduled, the [platform synthesis](../synthesis.md#report) says where the reads went over the snapshots kept, interval by interval.

**Most expensive SQL statements** gives each statement its cost per run (**ms per run**, **Gets per run**, **Reads per run**, **Rows per run**), how many **Plans** it ran with, its **Last run** and the JDE tables it names. A click opens it: its text in full, each plan with its cost per run (pick one to see it), the plan's lines — each index with its table, each object's size and description, its **Conditions**, a full scan of a large object marked — and the tables it reads as the optimizer knows them, stale or missing statistics marked. A plan no longer in the shared pool is said.

### Objects \{#objects\}

**Objects and statistics** gives the invalid objects, the unusable indexes, the tables whose statistics are **Locked**, the **Automatic statistics job** with its **Last gatherings**, and the largest JDE tables with stale or missing statistics, described from the Object Librarian. On Oracle, it also says when the statistics are gathered:

- the gathering's preferences on one line — the share of rows changed that makes a table stale, what it gathers, whether it runs in parallel;
- **the maintenance windows**: **Window**, **Days**, **Opens at**, **For**, **Next** and whether each **Gathers statistics** — the times are the database's: a window keeps the scheduler's time zone, and on the server's clock it may open in the morning;
- **the automatic gatherings of the last 30 days**, each in its window: how long it took (**Minutes**), what share **Of the window** it used, a run stopped by the window's end marked;
- **the JDE tables the last automatic gathering did not complete**.

---

## What the figures say \{#findings\}

| Flagged | Meaning |
|---|---|
| A tablespace above 85 % | Of what it may grow to. |
| NOARCHIVELOG | No recovery to a point in time. |
| Redo logs with one member, or switching too often | A lost file is a lost log; the logs are small for the activity. |
| A short cache, hard parses | The buffer cache is short for what is read; statements are not shared. |
| Tools connected to the database | Sessions of programs other than JD Edwards (JD Edwards' development clients and this reading's own sessions are not tools). |
| Invalid objects, unusable indexes, statistics never taken, stale or locked | On the JD Edwards owners. |
| `control_management_pack_access` | Whether the Diagnostics / Tuning packs' features may be used — a licence exposure if they are not held. |
| Tables without description | The account may not read the Object Librarian's table: the largest tables are listed without their description, and the line gives the `GRANT SELECT` to run. |

On Oracle, the activity and the statistics add their own:

| Flagged | Meaning |
|---|---|
| Where the time went | The sessions at work on average against the processors, and the share on a processor. |
| Single-block reads slow, or fast but many | Slow storage; or too many reads — the statements, their indexes and statistics to review. |
| Commits slow to write their redo | Slow redo disks, or commits too frequent. |
| Data Pump waiting on the streams pool | The pool's real size, to set at the container level in a pluggable database. |
| Sessions held back by the PGA limit, the PGA over its target, the Resource Manager | With `pga_aggregate_limit` and the PGA's peak, the target, the resource plan in force. |
| Backups or exports among the main waits | Their schedule against business hours. |
| An object with a large share of the reads, row lock waits | The tables to act on — F0002 Next Numbers is the classic one for locks. |
| A statement that ran with more than one plan | A plan change may explain a slowdown. |
| Data Pump jobs running, left behind, or started during business hours | Monday to Friday, 08:00 to 19:00, on the database server's clock; a job left behind keeps its master table. |
| No RMAN backup visible, backups during business hours | In a pluggable database, the container records them: to confirm with the DBA. |
| Interface or log tables never purged | Rows inserted, none deleted since their statistics. |
| The statistics job disabled, nothing gathered for a week, a gathering not completed | Statistics are then not kept up. |
| Gatherings stopped by their window, one close to it, tables the last run left | The window is too short for the volume. |
| A window that does not gather, windows open during business hours, the hours a week | When the gathering competes with the users. |
| Gathering set to Oracle's own objects, a STALE_PERCENT other than 10 | The JDE tables never gathered; a table stale later or sooner than Oracle's default. |
| JDE tables stale though the last run finished | They change faster than the windows come: a gathering after their batch. |

These are Oracle's rules; the other databases follow the same ones in their own words, with a few of their own — see [Per database](#databases).

---

## Over time \{#over-time\}

The **Over time** tab (Oracle only) draws what two jobs kept in the Nomajde database — the [Database snapshot](../jobs.md#db-snapshot), every 15 minutes, and the [Database active sessions sampling](../jobs.md#db-sampling) — without any Diagnostics Pack view.

<svg viewBox="0 0 1200 496" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="ndbh-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="ndbh-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="ndbh-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="ndbh-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="460" rx="14" fill="url(#ndbh-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">THE DATABASE OVER TIME</text>
  <text x="960" y="46" fill="#64748b" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">672 snapshots</text>
  <rect x="240" y="58" width="229" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="266.0" y="73.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">1 day</text>
  <line x1="292" y1="63" x2="292" y2="77" stroke="#334155" strokeWidth="1"/>
  <text x="320.5" y="73.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">3 days</text>
  <rect x="350" y="59" width="55" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="377.5" y="73.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">7 days</text>
  <line x1="406" y1="63" x2="406" y2="77" stroke="#334155" strokeWidth="1"/>
  <text x="437.5" y="73.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">14 days</text>
  <circle cx="250" cy="102.5" r="3.5" fill="#fb923c"/>
  <text x="262" y="106" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Busiest interval, starting 15/12 10:15: 7.8 active sessions on average for 8 processor(s), 24 % on processor (CPU)…</text>
  <circle cx="250" cy="121.5" r="3.5" fill="#fb923c"/>
  <text x="262" y="125" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Tablespace PRODDTAT grows by 1,850 MB per day: full in approximately 41 days at this rate.</text>
  <rect x="240" y="138" width="720" height="86" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <rect x="241.5" y="215.7" width="9.9" height="4.3" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="241.5" y="205.7" width="9.9" height="10.0" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="254.4" y="216.6" width="9.9" height="3.4" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="254.4" y="208.7" width="9.9" height="7.9" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="267.2" y="216.1" width="9.9" height="3.9" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="267.2" y="206.8" width="9.9" height="9.2" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="280.1" y="215.2" width="9.9" height="4.8" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="280.1" y="203.9" width="9.9" height="11.3" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="292.9" y="214.0" width="9.9" height="6.0" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="292.9" y="200.0" width="9.9" height="14.0" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="305.8" y="211.5" width="9.9" height="8.5" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="305.8" y="191.8" width="9.9" height="19.8" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="318.6" y="211.0" width="9.9" height="9.0" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="318.6" y="190.2" width="9.9" height="20.9" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="331.5" y="209.4" width="9.9" height="10.6" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="331.5" y="184.7" width="9.9" height="24.7" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="344.4" y="207.8" width="9.9" height="12.2" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="344.4" y="179.2" width="9.9" height="28.6" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="357.2" y="206.2" width="9.9" height="13.8" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="357.2" y="174.0" width="9.9" height="32.2" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="370.1" y="203.7" width="9.9" height="16.3" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="370.1" y="165.8" width="9.9" height="38.0" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="382.9" y="203.6" width="9.9" height="16.4" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="382.9" y="165.5" width="9.9" height="38.2" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="395.8" y="202.8" width="9.9" height="17.2" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="395.8" y="162.5" width="9.9" height="40.2" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="408.6" y="202.2" width="9.9" height="17.8" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="408.6" y="160.7" width="9.9" height="41.5" fill="#fb923c" fillOpacity="0.95"/>
  <rect x="421.5" y="202.0" width="9.9" height="18.0" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="421.5" y="160.1" width="9.9" height="41.9" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="434.4" y="201.1" width="9.9" height="18.9" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="434.4" y="157.1" width="9.9" height="44.0" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="447.2" y="202.8" width="9.9" height="17.2" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="447.2" y="162.5" width="9.9" height="40.2" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="460.1" y="203.6" width="9.9" height="16.4" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="460.1" y="165.5" width="9.9" height="38.2" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="472.9" y="204.8" width="9.9" height="15.2" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="472.9" y="169.4" width="9.9" height="35.5" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="485.8" y="206.2" width="9.9" height="13.8" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="485.8" y="174.0" width="9.9" height="32.2" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="498.6" y="206.7" width="9.9" height="13.3" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="498.6" y="175.6" width="9.9" height="31.1" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="511.5" y="209.4" width="9.9" height="10.6" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="511.5" y="184.7" width="9.9" height="24.7" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="524.4" y="211.0" width="9.9" height="9.0" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="524.4" y="190.2" width="9.9" height="20.9" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="537.2" y="212.6" width="9.9" height="7.4" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="537.2" y="195.4" width="9.9" height="17.3" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="550.1" y="214.0" width="9.9" height="6.0" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="550.1" y="200.0" width="9.9" height="14.0" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="562.9" y="214.1" width="9.9" height="5.9" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="562.9" y="200.3" width="9.9" height="13.8" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="575.8" y="216.1" width="9.9" height="3.9" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="575.8" y="206.8" width="9.9" height="9.2" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="588.6" y="216.6" width="9.9" height="3.4" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="588.6" y="208.7" width="9.9" height="7.9" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="601.5" y="216.8" width="9.9" height="3.2" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="601.5" y="209.3" width="9.9" height="7.5" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="614.4" y="216.6" width="9.9" height="3.4" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="614.4" y="208.7" width="9.9" height="7.9" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="627.2" y="215.0" width="9.9" height="5.0" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="627.2" y="203.3" width="9.9" height="11.7" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="640.1" y="215.2" width="9.9" height="4.8" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="640.1" y="203.9" width="9.9" height="11.3" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="652.9" y="214.0" width="9.9" height="6.0" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="652.9" y="200.0" width="9.9" height="14.0" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="665.8" y="212.6" width="9.9" height="7.4" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="665.8" y="195.4" width="9.9" height="17.3" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="678.6" y="211.0" width="9.9" height="9.0" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="678.6" y="190.2" width="9.9" height="20.9" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="691.5" y="208.3" width="9.9" height="11.7" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="691.5" y="181.1" width="9.9" height="27.2" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="704.4" y="207.8" width="9.9" height="12.2" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="704.4" y="179.2" width="9.9" height="28.6" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="717.2" y="206.2" width="9.9" height="13.8" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="717.2" y="174.0" width="9.9" height="32.2" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="730.1" y="204.8" width="9.9" height="15.2" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="730.1" y="169.4" width="9.9" height="35.5" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="742.9" y="203.6" width="9.9" height="16.4" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="742.9" y="165.5" width="9.9" height="38.2" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="755.8" y="201.7" width="9.9" height="18.3" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="755.8" y="159.0" width="9.9" height="42.7" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="768.6" y="202.2" width="9.9" height="17.8" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="768.6" y="160.7" width="9.9" height="41.5" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="781.5" y="202.0" width="9.9" height="18.0" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="781.5" y="160.1" width="9.9" height="41.9" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="794.4" y="202.2" width="9.9" height="17.8" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="794.4" y="160.7" width="9.9" height="41.5" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="807.2" y="202.8" width="9.9" height="17.2" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="807.2" y="162.5" width="9.9" height="40.2" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="820.1" y="202.6" width="9.9" height="17.4" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="820.1" y="161.9" width="9.9" height="40.7" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="832.9" y="204.8" width="9.9" height="15.2" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="832.9" y="169.4" width="9.9" height="35.5" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="845.8" y="206.2" width="9.9" height="13.8" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="845.8" y="174.0" width="9.9" height="32.2" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="858.6" y="207.8" width="9.9" height="12.2" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="858.6" y="179.2" width="9.9" height="28.6" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="871.5" y="209.4" width="9.9" height="10.6" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="871.5" y="184.7" width="9.9" height="24.7" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="884.4" y="210.0" width="9.9" height="10.0" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="884.4" y="186.6" width="9.9" height="23.4" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="897.2" y="212.6" width="9.9" height="7.4" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="897.2" y="195.4" width="9.9" height="17.3" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="910.1" y="214.0" width="9.9" height="6.0" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="910.1" y="200.0" width="9.9" height="14.0" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="922.9" y="215.2" width="9.9" height="4.8" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="922.9" y="203.9" width="9.9" height="11.3" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="935.8" y="216.1" width="9.9" height="3.9" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="935.8" y="206.8" width="9.9" height="9.2" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="948.6" y="215.5" width="9.9" height="4.5" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="948.6" y="205.1" width="9.9" height="10.4" fill="#fb923c" fillOpacity="0.7"/>
  <line x1="240" y1="148.5" x2="960" y2="148.5" stroke="#94a3b8" strokeWidth="1" strokeDasharray="4 3"/>
  <text x="954" y="144.47058823529412" fill="#94a3b8" fontSize="8" textAnchor="end" fontFamily="system-ui, sans-serif">8 processors</text>
  <text x="240" y="238" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">sessions at work per interval: on a processor (blue), waiting (orange); dashed: the processors — pick an interval</text>
  <text x="240" y="260" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">The busiest intervals</text>
  <rect x="240" y="266" width="720" height="24" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="281.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">WHEN</text>
  <text x="370" y="281.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SESSIONS AT WORK</text>
  <text x="490" y="281.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ON A PROCESSOR</text>
  <text x="600" y="281.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MAIN WAIT (MS EACH)</text>
  <text x="830" y="281.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PHYSICAL READS / S</text>
  <rect x="240" y="294" width="720" height="22" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="308.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">15/12 10:15 → 10:30</text>
  <text x="370" y="308.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">7.8</text>
  <text x="490" y="308.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">24 %</text>
  <text x="600" y="308.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">db file sequential read (0.4 ms)</text>
  <text x="830" y="308.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">18,420</text>
  <rect x="240" y="320" width="720" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="334.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">15/12 10:30 → 10:45</text>
  <text x="370" y="334.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">7.1</text>
  <text x="490" y="334.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">27 %</text>
  <text x="600" y="334.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">db file sequential read (0.4 ms)</text>
  <text x="830" y="334.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">16,980</text>
  <line x1="240" y1="354" x2="960" y2="354" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="370" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">WHO WAS AT WORK: THE ACTIVE SESSIONS SAMPLED</text>
  <text x="240" y="392" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Sample now for</text>
  <rect x="320.56" y="379" width="52" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="346.56" y="393.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">15 min</text>
  <rect x="378.56" y="379" width="52" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="404.56" y="393.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">30 min</text>
  <rect x="436.56" y="379" width="37" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="455.06" y="393.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">1 h</text>
  <rect x="479.56" y="379" width="37" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="498.06" y="393.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">2 h</text>
  <rect x="240" y="408" width="158" height="22" rx="5" fill="url(#ndbh-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="319.0" y="422.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">● 16/12 09:30 · 412 samples</text>
  <rect x="440" y="408" width="148" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="514.0" y="422.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">15/12 09:30 · 720 samples</text>
  <text x="240" y="448" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Sampling in progress until 10:30 — read again every 15 seconds.</text>
  <rect x="900" y="436" width="60" height="22" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="930.0" y="450.5" fill="#f87171" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Stop</text>
  <text x="240" y="468" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">What the active sessions did · The statements at work · Who sent the work · The objects waited on · The sessions that blocked others</text>
  <rect x="20" y="50" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="65" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The period</text>
  <text x="30" y="78" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">1 to 14 days of snapshots</text>
  <line x1="200" y1="67.0" x2="240" y2="70" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ndbh-arrow)"/>
  <rect x="20" y="168" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="183" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Pick an interval</text>
  <text x="30" y="196" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">opens its waits and statements</text>
  <line x1="200" y1="185.0" x2="407.1428571428571" y2="178" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ndbh-arrow)"/>
  <rect x="20" y="376" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="391" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Sample now</text>
  <text x="30" y="404" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the sampling job, 15 min to 2 h</text>
  <line x1="200" y1="393.0" x2="320.56" y2="390" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ndbh-arrow)"/>
  <rect x="1000" y="50" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="65" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Findings of the period</text>
  <text x="1010" y="78" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">busiest interval, tablespace pace</text>
  <line x1="1000" y1="67.0" x2="860" y2="112" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ndbh-arrow)"/>
  <rect x="1000" y="280" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="295" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The busiest intervals</text>
  <text x="1010" y="308" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a click opens the interval</text>
  <line x1="1000" y1="297.0" x2="860" y2="300" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ndbh-arrow)"/>
  <rect x="1000" y="430" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="445" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Stop</text>
  <text x="1010" y="458" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ends at the next sample</text>
  <line x1="1000" y1="447.0" x2="960" y2="447" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ndbh-arrow)"/>
</svg>

**The database over time** reads 1, 3, 7 or 14 days of snapshots. Its findings name the busiest interval, an instance restart (its interval is left out), a tablespace full within 90 days at its pace, and the main event, statement and blocker sampled. The chart draws each interval's sessions at work — on a processor in blue, waiting in orange — against the processors (dashed). **The busiest intervals** lists the ten heaviest with their main wait (ms each), their physical reads and commits per second; a click on an interval, in the chart or the table, opens its waits and the statements that cost the most in it, each opened on its text, plans and tables while the shared pool still holds them. **How fast the tablespaces fill** gives each tablespace's MB a day and its **Days until full**. With fewer than two snapshots in the period, the tab says to schedule the job and offers **Open the job**.

**Who was at work: the active sessions sampled** sums up a sampling run: per minute, what the active sessions did; **The statements at work**, each with the start of its text, the JDE tables it names and the module that sent it; **Who sent the work** (program, module, machine, user); **The objects waited on**; **The sessions that blocked others**, a blocking session not at work itself marked as a transaction left open. The runs kept are listed as buttons; a run in progress says until when and is read again every 15 seconds.

**Sample now for** 15 min, 30 min, 1 h or 2 h starts the sampling job at once, as a run of the job with its history in Nomaflow. **Stop** ends a run in progress at its next sample, keeping what it sampled. Starting a run needs the right to run the job; stopping it needs the page's entry in **Read and change** — see [Access](#access).

---

## Report and workbook \{#report\}

**Report (PDF)** reads like an audit: *About this report* (what it covers, how to read it), a summary — the database, what could not be read, the key figures, the **Priority items** and the **Items to plan and for information** —, then a chapter per subject: Instance, Storage, Activity, Distribution of reads, Most expensive SQL statements, Backups and exports, Objects and statistics, History. Each chapter says what it is about, gives its **Findings**, its **Key figures** and its tables: the first rows, the columns headed with their unit, a line saying what to look at, the rows a finding names in bold. The same document is on the **Reports** page as *JD Edwards database audit*, with the language, the customer name on the cover and the days of history read (14 at most).

**Workbook (Excel)** has the same chapters with every row: a summary sheet linking to a sheet per chapter, numbers and dates formatted, the rows a finding names on an orange ground.

Both read the database at that moment, with what the snapshots and sampling runs of the last 7 days kept, in the page's language. The platform analysis writes its [report and workbook](./platform-analysis.md#report) the same way; the [platform synthesis](../synthesis.md#report) draws on both.

---

## What the page keeps \{#kept\}

The page opens at once on the readings the server keeps, section by section — the last ones, made by the [platform reading job](../jobs.md#platform-reading) or by anyone's last refresh — and the header says when the oldest of them was made — *Updated 14:02*, with the day when the reading is older than today: an old figure is never taken for the present. The refresh button (**↻**) reads every section live, however long it takes, and replaces the kept readings for everybody; the header says *Reading…* until every section has answered. With no reading kept yet, the first opening reads live.

A reading goes on when the page is left: a page opened, or come back to, while it runs says it is reading, then shows the new answer when it lands — and so does any other page showing the same reading. A refresh asked while a reading is on its way waits for it and asks anew, so the newest answer is the one kept; a reading that fails is said, and what was shown stays.

The Monitoring pages share their readings: once [Platform synthesis](../synthesis.md) is read, this page reads only the sections the synthesis does not show, and what one page reads again is fresh in the others.

---

## Per database \{#databases\}

The database is the one the JD Edwards pool points at; its type decides the reading. The tabs and the rules stay the same; the sections and the columns take the database's own words, in both languages, on the page and in the [platform report](../synthesis.md#report). A section the database has nothing of says so (*SQL Server has nothing of this kind.*); a section that fails shows the database's own message, and the others are still read.

The pool must be of the database's type, and Liberty Next must carry that database's driver — see the pool's [Database stage](../../framework/connectors.md#pool-stages).

### Oracle \{#oracle\}

The sections described above, from the `v$` and `dba_` views — among them `v$segment_statistics`, `v$sql_plan`, `v$sgainfo`, `v$session`, `dba_scheduler_windows` and the `dba_autotask_*` and `dba_optstat_*` views. The account needs to read them; a table it may not read says *not read (not granted)*.

**Interface and log tables**, **Backups and exports**, **Distribution of reads**, where the time went and the **Over time** tab are read on Oracle only: on another database these sections say it has nothing of this kind.

### SQL Server \{#sql-server\}

A JD Edwards on SQL Server is several databases — the business data and the control tables in one, the system tables, the server map, the Object Librarian and the data dictionary in another, each path code's central objects in its own. An owner is therefore a database **and** a schema: the pool's schemas name a table of another database than the pool's own as `DATABASE.SCHEMA` (`JDE_PRODUCTION.PRODDTA`); a plain name is a schema of the pool's database.

| Section | What it shows |
|---|---|
| **The instance** | Version, edition, collation, the settings that matter (`max server memory (MB)`…), and the JD Edwards databases with their **Recovery**, **Compatibility**, **Read committed snapshot**, automatic statistics, **Auto shrink**, **Auto close** and **Page verify**. |
| **Size** | Per **Database.schema**. |
| **Data files** | In place of the tablespaces: how full each file is of what it may grow to — its own limit, or the room left on its volume. |
| **The largest tables** | With their **Statistics** date. |
| **Transaction logs** | One per database: **Recovery**, size, **Used %**, what it **Waits on**, **Last log backup**, **Virtual files**. |
| **Activity** | Cache, **Batches compiled** in place of the hard parses, the page life, the waits. |
| **The most expensive statements** | Those still in the plan cache. |
| **Objects and statistics** | **Disabled indexes**, statistics **Never computed** or **Stale** — SQL Server has no invalid object. |

Its own rules flag `max server memory` not set, a JD Edwards database with auto shrink, auto close, automatic statistics off or a page verify other than `CHECKSUM`, a transaction log 80 % full, a log in full recovery never backed up or not for more than 24 hours, a database in SIMPLE recovery, and a log cut in more than 1 000 virtual files.

The account needs `VIEW SERVER STATE` and to be a user of the JD Edwards databases.

### Db2 for Linux, UNIX and Windows \{#db2\}

The same sections, from the monitor functions and the catalog: the tablespaces, the **Transaction log** and the log files archived per hour, the buffer pools and the package cache (**Not in the package cache** in place of the hard parses, **Sort overflows** for the sorts on disk), the time waited by cause, lock waits, **Indexes to rebuild**, the tables **Used, never analysed**. Its own rules flag circular logging, automatic statistics off, the self-tuning memory off, a log nearly full, and deadlocks or lock timeouts since the database was activated.

The account needs to run the monitor functions (`SQLADM` or `DBADM`) and to read the catalog.

### Db2 for i (IBM i) \{#db2-for-i\}

On an IBM i, the database is the system: there is no instance, tablespace, redo log or buffer cache. The sections keep their place and show what the system has instead:

| Section | What it shows |
|---|---|
| **The system** | Its release and PTF levels, processors, memory, the last IPL, the system values that matter. |
| **Libraries** | The size per library — the pool's schemas name them. |
| **Disk pools (ASP)** | How full each disk pool is. |
| **The largest files** | With their **Deleted rows** and **Last used** date. |
| **Journals** | Their **Receivers**, who manages them, whether they delete their receivers, the files journaled, and the receivers attached per hour. |
| **Activity** | **Processor in use**, **Active jobs**, **Jobs in the system**, temporary storage; **Memory pools** with their faults in place of the waits. |
| **What the jobs run now** | The statements the active jobs run at this moment. The plan cache is read only through a procedure that writes a file, which this reading never runs. |
| **Jobs** | The active jobs, by name, client address and user. |
| **Indexes and deleted rows** | **Indexes not valid**, the files **To reorganise**, the **Indexes the system advises**. |

Its own rules flag a journal that is not active, a journal that keeps its receivers on line, files holding many deleted rows, and the indexes the system advises. A figure counts since the last IPL.

The account needs to read the `QSYS2` services; the statement a job runs and the locks of another job ask for more (`*JOBCTL`, or the function usage `QIBM_DB_SQLADM`).
---

## Access \{#access\}

The page shows to the roles that hold its menu entry, which gives the functions it reads with — **Count**, a statement's details, the **Over time** tab and the workbook included. Stopping a sampling run needs the entry in **Read and change**; starting one needs the right to run the *Database active sessions sampling* job (see [Jobs](../jobs.md#access)). The PDF needs the right to run the application's reports. The predefined roles **Platform operator** and **Administrator** hold them all; the **Reader** reads the page and its reports without starting or stopping a sampling run (see [Predefined roles](../overview.md#roles)).

It reads the database through the JD Edwards database connection; what the account needs is said for each database under [Per database](#databases).

---

## Tips & best practices \{#tips\}

- Read the **Overview** tab first: the amber lines are the points an auditor would raise.
- On Oracle, check `control_management_pack_access` on every database of the platform: `NONE` keeps the packs' features out of reach.
- On SQL Server, write in the pool's schemas the `DATABASE.SCHEMA` of each library that is not in the pool's own database: the largest tables, the disabled indexes and the statistics are read only for the databases the pool names.
- The activity figures count since the database started (since the last IPL on an IBM i): compare two readings a few days apart rather than one reading after a restart.
- On Oracle, schedule the *Database snapshot* job and run a sampling at the busy hour for a week before an audit: the **Over time** tab and the report then say when the load comes, not only what it has been since the start.
- Before planning a purge, **Count** an interface table: the rows already processed and the oldest date say what the purge would free.
- Send the **Report (PDF)** to the DBA and keep the **Workbook (Excel)** to work from: the PDF shows the first rows, the workbook every row.

---

## Related

- [Performance](./performance.md) — the database's blocked sessions, slow statements and waits beside the servers'.
- [Platform analysis](./platform-analysis.md) — the servers.
- [Platform synthesis](../synthesis.md) — the causes of slowness drawn from this audit and the platform analysis, with an action plan.
- [Jobs](../jobs.md#db-snapshot) — the Database snapshot and the active sessions sampling.
