---
title: Platform synthesis
description: "Platform synthesis in Nomajde: the JD Edwards EnterpriseOne platform at a glance — six figures, one list of what the server, performance and database analyses flag, the most serious first, the architecture diagram, one tab per analysis, the platform's capacity and how its figures move, what could be improved in the architecture, and the Platform synthesis report — the causes of slowness ranked by impact with an action plan and owners, written by fixed rules. Read-only."
keywords: [Nomajde, JD Edwards, JDE E1, platform synthesis, monitoring, Server Manager, architecture, performance, database audit, points to review, instances running, users online, business functions, database size, capacity, batch jobs, platform snapshot, improvements, sizing, PDF report, causes of slowness, action plan, other environments, OCM]
---

# Platform synthesis

**Platform synthesis**, right under **Overview** in the Nomajde menu, puts the JD Edwards EnterpriseOne platform on one page: six figures, then **what needs attention** across the three analyses of the Monitoring folder — [Platform analysis](./monitoring/platform-analysis.md), [Performance](./monitoring/performance.md) and [Database audit](./monitoring/database-audit.md) — in one list, the most serious first, and the [architecture](./monitoring/architecture.md) as it is found. It is the page to open first when the question is "how is the platform doing?"; each tab leads to the full page behind it. Two more tabs look further: **Capacity** — the size of the platform and how its figures move — and **Improvements** — what could be improved in the architecture. **Get the report (PDF)** writes the synthesis as a report: what slows the platform down, the causes ranked by impact, and an action plan with owners — see [Get the report](#report).

The page only reads. It opens at once on the readings the server keeps — the last ones, made by the [platform reading job](./jobs.md#platform-reading) or by anyone's last refresh — and the header says when the oldest of them was made (*Updated 14:02*, with the day when it is older than today): an old figure is never taken for the present. The refresh button (**↻**) reads everything live, however long it takes, says *Reading…* meanwhile, and replaces the kept readings for everybody; a reading goes on when the page is left, and the page shows its answer when it lands. With no reading kept yet, the first opening reads live. The Monitoring pages — Platform synthesis, Architecture, Platform analysis, Performance and Database audit — share their readings: what one page has read, the others draw at once, and what one page reads again is fresh in the others. The history of the figures is what the *Platform snapshot* job keeps.

---

## At a glance

<svg viewBox="0 0 1200 400" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nsyn-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nsyn-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nsyn-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nsyn-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="18" width="760" height="374" rx="14" fill="url(#nsyn-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Platform synthesis</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">The JD Edwards platform at a glance: what needs attention, its architecture, and what each analysis says.</text>
  <rect x="936" y="34" width="24" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="948" y="48.5" fill="#94a3b8" fontSize="11" textAnchor="middle" fontFamily="system-ui, sans-serif">↻</text>
  <text x="739" y="48.5" fill="#64748b" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">Updated 14:02</text>
  <rect x="749" y="34" width="128" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="813.0" y="48.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Get the report (PDF)</text>
  <rect x="240.0" y="78" width="113.33333333333333" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250.0" y="98" fill="#4ade80" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">5 / 5</text>
  <text x="250.0" y="116" fill="#64748b" fontSize="7.2" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">INSTANCES RUNNING</text>
  <rect x="361.3333333333333" y="78" width="113.33333333333333" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="371.3333333333333" y="98" fill="#c084fc" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">38</text>
  <text x="371.3333333333333" y="116" fill="#64748b" fontSize="7.2" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">USERS ONLINE</text>
  <rect x="482.66666666666663" y="78" width="113.33333333333333" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="492.66666666666663" y="98" fill="#4a9eff" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">12,480</text>
  <text x="492.66666666666663" y="107" fill="#64748b" fontSize="7.2" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">BUSINESS FUNCTION</text>
  <text x="492.66666666666663" y="117" fill="#64748b" fontSize="7.2" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">CALLS</text>
  <rect x="604.0" y="78" width="113.33333333333333" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="614.0" y="98" fill="#4a9eff" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">214 GB</text>
  <text x="614.0" y="116" fill="#64748b" fontSize="7.2" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">DATABASE SIZE</text>
  <rect x="725.3333333333333" y="78" width="113.33333333333333" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="735.3333333333333" y="98" fill="#fb923c" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">1</text>
  <text x="735.3333333333333" y="116" fill="#64748b" fontSize="7.2" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">NOT DECLARED IN SM</text>
  <rect x="846.6666666666666" y="78" width="113.33333333333333" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="856.6666666666666" y="98" fill="#f87171" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">6</text>
  <text x="856.6666666666666" y="116" fill="#64748b" fontSize="7.2" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">POINTS TO REVIEW</text>
  <rect x="240.0" y="132" width="174.0" height="36" rx="8" fill="rgba(255,159,10,0.08)" stroke="#fb923c" strokeWidth="1"/>
  <rect x="248.0" y="140" width="18" height="18" rx="5" fill="#fb923c" fillOpacity="0.2"/>
  <text x="272.0" y="148" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Attention</text>
  <text x="272.0" y="160" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">What the analyses flag…</text>
  <rect x="422.0" y="132" width="174.0" height="36" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <rect x="430.0" y="140" width="18" height="18" rx="5" fill="#4a9eff" fillOpacity="0.2"/>
  <text x="454.0" y="148" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Architecture</text>
  <text x="454.0" y="160" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">What Server Manager declares…</text>
  <rect x="604.0" y="132" width="174.0" height="36" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <rect x="612.0" y="140" width="18" height="18" rx="5" fill="#4ade80" fillOpacity="0.2"/>
  <text x="636.0" y="148" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Servers</text>
  <text x="636.0" y="160" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Instances, processes… · 2 to review</text>
  <rect x="786.0" y="132" width="174.0" height="36" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <rect x="794.0" y="140" width="18" height="18" rx="5" fill="#c084fc" fillOpacity="0.2"/>
  <text x="818.0" y="148" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Performance</text>
  <text x="818.0" y="160" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Where the time goes · 3 to review</text>
  <rect x="240.0" y="174" width="174.0" height="36" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <rect x="248.0" y="182" width="18" height="18" rx="5" fill="#4a9eff" fillOpacity="0.2"/>
  <text x="272.0" y="190" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Database</text>
  <text x="272.0" y="202" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Size, space, activity · 1 to review</text>
  <rect x="422.0" y="174" width="174.0" height="36" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <rect x="430.0" y="182" width="18" height="18" rx="5" fill="#4ade80" fillOpacity="0.2"/>
  <text x="454.0" y="190" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Capacity</text>
  <text x="454.0" y="202" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">The size of the platform…</text>
  <rect x="604.0" y="174" width="174.0" height="36" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <rect x="612.0" y="182" width="18" height="18" rx="5" fill="#fb923c" fillOpacity="0.2"/>
  <text x="636.0" y="190" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Improvements</text>
  <text x="636.0" y="202" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">… · 3 to plan</text>
  <rect x="240" y="222" width="720" height="160" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="240" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">WHAT NEEDS ATTENTION</text>
  <line x1="240" y1="248" x2="960" y2="248" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="266" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">TO ACT ON FIRST</text>
  <circle cx="256" cy="283" r="3.5" fill="#f87171"/>
  <text x="266" y="286" fill="#94a3b8" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PERFORMANCE</text>
  <text x="356" y="286" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Business functions</text>
  <text x="476" y="286" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">B4200310 takes 41% of all the time measured — 38 s over 920 call(s)</text>
  <text x="252" y="306" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">TO REVIEW</text>
  <circle cx="256" cy="323" r="3.5" fill="#fb923c"/>
  <text x="266" y="326" fill="#94a3b8" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SERVERS</text>
  <text x="356" y="326" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Instances</text>
  <text x="476" y="326" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Instance AIS_PD (restserver) is not running: STOPPED.</text>
  <circle cx="256" cy="343" r="3.5" fill="#fb923c"/>
  <text x="266" y="346" fill="#94a3b8" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SERVERS</text>
  <text x="356" y="346" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Enterprise server</text>
  <text x="476" y="346" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">2 zombie process(es) on ENT_PD</text>
  <circle cx="256" cy="363" r="3.5" fill="#fb923c"/>
  <text x="266" y="366" fill="#94a3b8" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DATABASE</text>
  <text x="356" y="366" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">The instance</text>
  <text x="476" y="366" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">The database is in NOARCHIVELOG mode: no recovery to a point in time.</text>
  <rect x="20" y="78" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="93" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Six figures</text>
  <text x="30" y="106" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">amber or red when to look at</text>
  <line x1="200" y1="95.0" x2="240" y2="100" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nsyn-arrow)"/>
  <rect x="20" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Seven tabs</text>
  <text x="30" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the count to review on each</text>
  <line x1="200" y1="157.0" x2="240" y2="150" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nsyn-arrow)"/>
  <rect x="20" y="262" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="277" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Most serious first</text>
  <text x="30" y="290" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">act on first, then review</text>
  <line x1="200" y1="279.0" x2="252" y2="262" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nsyn-arrow)"/>
  <rect x="20" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Where it comes from</text>
  <text x="30" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the analysis and its area</text>
  <line x1="200" y1="347.0" x2="266" y2="326" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nsyn-arrow)"/>
  <rect x="1000" y="60" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="75" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Get the report</text>
  <text x="1010" y="88" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the synthesis as a PDF</text>
  <line x1="1000" y1="77.0" x2="922.5" y2="57" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nsyn-arrow)"/>
  <rect x="1000" y="176" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="191" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Capacity · Improvements</text>
  <text x="1010" y="204" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">size, trends, proposals</text>
  <line x1="1000" y1="193.0" x2="778.0" y2="192" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nsyn-arrow)"/>
  <rect x="1000" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Each fact once</text>
  <text x="1010" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">worded as its own page</text>
  <line x1="1000" y1="317.0" x2="860" y2="303" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nsyn-arrow)"/>
</svg>

---

## The figures \{#figures\}

| Figure | What it counts |
|---|---|
| **Instances running** | The Server Manager instances running, out of all those it declares — amber when one is not running. |
| **Users online** | The users signed in to the web and AIS servers. |
| **Business function calls** | The calls the web servers have made to the enterprise servers since they started. |
| **Database size** | The size of the JD Edwards database, in GB. |
| **Not declared in Server Manager** | What the database side shows and Server Manager does not declare — a database server, a machine running kernels, another client of the database (see [Architecture](./monitoring/architecture.md#undeclared)). Amber when there is one. |
| **Points to review** | The lines of the **Attention** tab — red when one is to act on first, amber when there are only points to review, green when there is nothing. |

---

## The tabs \{#tabs\}

The page opens on the last tab chosen. Each tab names, in its description, how many points it has to review.

| Tab | Content |
|---|---|
| **Attention** | What the three analyses flag, in one list: **To act on first**, then **To review**. Each line names the analysis it comes from (*Servers*, *Performance*, *Database*), its area and the fact, worded as its own page words it. A fact flagged by two analyses on the same instance — zombie processes, for example — is given once. |
| **Architecture** | The [architecture diagram](./monitoring/architecture.md), as tall as the window: the tiers, the hosts, the instances, the database and the lines drawn on evidence, with the same **Hosts** / **Instances** and **All lines** / **Lines of the picked card** switches as the Architecture page (see [A large platform](./monitoring/architecture.md#hosts)). A click on a card opens the full Architecture page; with **Lines of the picked card**, a first click shows the card's lines, a second opens the page. |
| **Servers** | What the [Platform analysis](./monitoring/platform-analysis.md) says: instances, processes, business functions, web and AIS nodes. |
| **Performance** | What the [Performance](./monitoring/performance.md) advice says: where the time goes. |
| **Database** | What the [Database audit](./monitoring/database-audit.md) says: size, space, activity. |
| **Capacity** | The size of the platform, and how its figures move — see [Capacity](#capacity). |
| **Improvements** | What could be improved in the architecture, each proposal with what it rests on and what to do — see [Improvements](#improvements). The tab's description counts the proposals *to plan*. |

The **Servers**, **Performance** and **Database** tabs list every line of their analysis — those to review and those that are fine — and **Open the full page** leads to the page with the figures, the details and the grids.

Every analysis is read on its own: one that fails or is slow does not hide the others. An analysis that did not answer is said in a warning (*Not read — Performance: …*) and the rest of the page is shown.

---

## Capacity \{#capacity\}

The **Capacity** tab says how large the platform is, how loaded it is, and how its figures moved. It reads in four blocks.

### The size of the platform

Read now: the **processors** of the database server with its cores, its **memory** and its load, the **database size**, and the batch volume — **batch jobs a day** on average over the days with jobs, **the busiest day**, **batch jobs in error** and **batch jobs waiting now**. The database server's figures are read from an Oracle, SQL Server or Db2 database (Db2 for i included), each from its own dictionary.

**Batch jobs per day** draws the jobs of the last 30 days, one bar per day, with the queues they went through. The batch figures come from JD Edwards' own job table (F986110, in the server map), which keeps its history: nothing has to be collected first. On SQL Server, the table is looked for in the databases the pool names. When the JD Edwards database is reached through a database link, the table is read through the link the pool names under the key `SVM` in its **Database links** (see [Connectors → Schema and DB-link tokens](../framework/connectors.md#schema-and-db-link-tokens)); when the pool names no `SVM` library, the table is looked for in the remote database's dictionary.

### The servers and their size

Every machine of the platform with what it carries (database, enterprise server, web server, AIS server…) and its processors, physical cores, memory and disk, as held by [Server sizes](./monitoring/server-sizes.md). Each figure is marked *stated*, *measured by the database* or *standard configuration*, and the heading counts how many machines rest on each. **State the sizes** opens Server sizes.

### The JD Edwards servers, in use now

As Server Manager measures them: the enterprise server's **processor** and **memory** in use, its **kernels running**, and the **Java heap** of the web and AIS instances against the maximum it may reach. Server Manager says what a server uses, not how large the machine is. **Open the full page** leads to [Platform analysis](./monitoring/platform-analysis.md).

### How the figures move

One small chart per figure kept by the snapshots — users online, sessions, business function response, timeouts, requests waiting, enterprise server processor and memory, kernels, Java heap, cache hits; the database's sessions, load, cache hits, blocked sessions and size; batch jobs of the day, in error and waiting, zombie processes, instances running — with its **lowest** and **highest** value. The heading says how many snapshots are kept and over which period.

The snapshots are written by the **Platform snapshot** job (hourly as shipped, off until it is turned on): one row per figure in the Nomajde database, kept 400 days by default, for the JD Edwards environment the job runs for — the charts show those of the [environment picked](./overview.md#environment). Without a snapshot the block says so; a trend needs at least two. **Open the job** opens it (see [Jobs](./jobs.md)).

---

## Improvements \{#improvements\}

The analyses flag what is wrong now. The **Improvements** tab reads the same material one level up — how the platform is built and how it is loaded — and words what a consultant would propose, drawn from the architecture, the figures read now and those the snapshots kept.

<svg viewBox="0 0 1200 452" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nsynimp-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nsynimp-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nsynimp-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nsynimp-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="18" width="760" height="424" rx="14" fill="url(#nsynimp-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <rect x="240" y="34" width="720" height="262" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="52" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">WHAT COULD BE IMPROVED</text>
  <text x="410.144" y="52" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">drawn from the architecture, the figures read now and those the snapshots kept</text>
  <line x1="240" y1="60" x2="960" y2="60" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="78" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">TO PLAN · 2</text>
  <rect x="252" y="86" width="696" height="50" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="252" y="86" width="3" height="50" fill="#fb923c"/>
  <text x="264" y="100" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">The database shares its machine with other components</text>
  <text x="264" y="113" fill="#64748b" fontSize="6.8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">WHAT IT RESTS ON</text>
  <text x="264" y="126" fill="#cbd5e1" fontSize="7.8" fontFamily="system-ui, sans-serif">JDEDB01 hosts the enterprise server and the database.</text>
  <text x="600" y="113" fill="#64748b" fontSize="6.8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">WHAT TO DO</text>
  <text x="600" y="124" fill="#cbd5e1" fontSize="7.8" fontFamily="system-ui, sans-serif">Move the database to a dedicated server: it no longer shares</text>
  <text x="600" y="133" fill="#cbd5e1" fontSize="7.8" fontFamily="system-ui, sans-serif">CPU and memory with the JD Edwards kernels and the Java servers.</text>
  <rect x="252" y="142" width="696" height="50" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="252" y="142" width="3" height="50" fill="#fb923c"/>
  <text x="264" y="156" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">A single web instance serves all users</text>
  <text x="264" y="169" fill="#64748b" fontSize="6.8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">WHAT IT RESTS ON</text>
  <text x="264" y="182" fill="#cbd5e1" fontSize="7.8" fontFamily="system-ui, sans-serif">HTML_PD is the only web instance — 38 user(s) online.</text>
  <text x="600" y="169" fill="#64748b" fontSize="6.8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">WHAT TO DO</text>
  <text x="600" y="180" fill="#cbd5e1" fontSize="7.8" fontFamily="system-ui, sans-serif">Add a second web instance behind a load balancer: users</text>
  <text x="600" y="189" fill="#cbd5e1" fontSize="7.8" fontFamily="system-ui, sans-serif">keep working if one instance stops.</text>
  <text x="252" y="208" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">TO KNOW BEFORE A SIZING · 1</text>
  <rect x="252" y="216" width="696" height="50" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="252" y="216" width="3" height="50" fill="#4a9eff"/>
  <text x="264" y="230" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">1 server(s) without a recorded size</text>
  <text x="264" y="243" fill="#64748b" fontSize="6.8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">WHAT IT RESTS ON</text>
  <text x="264" y="256" fill="#cbd5e1" fontSize="7.8" fontFamily="system-ui, sans-serif">JDEWEB01: processors and memory taken from the standard configuration.</text>
  <text x="600" y="243" fill="#64748b" fontSize="6.8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">WHAT TO DO</text>
  <text x="600" y="254" fill="#cbd5e1" fontSize="7.8" fontFamily="system-ui, sans-serif">Record them in Monitoring → Server sizes: a target platform</text>
  <text x="600" y="263" fill="#cbd5e1" fontSize="7.8" fontFamily="system-ui, sans-serif">is sized from each server's actual configuration.</text>
  <rect x="240" y="306" width="720" height="122" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="324" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">WHAT WAS CHECKED</text>
  <line x1="240" y1="332" x2="960" y2="332" stroke="#1f2937" strokeWidth="1"/>
  <circle cx="255.0" cy="347" r="3" fill="#4ade80"/>
  <text x="263.0" y="350" fill="#cbd5e1" fontSize="6.9" fontFamily="system-ui, sans-serif">Java heap of the web and AIS instances — nothing to propose</text>
  <circle cx="487.0" cy="347" r="3" fill="#4ade80"/>
  <text x="495.0" y="350" fill="#cbd5e1" fontSize="6.9" fontFamily="system-ui, sans-serif">Enterprise server CPU — nothing to propose</text>
  <circle cx="719.0" cy="347" r="3" fill="#4ade80"/>
  <text x="727.0" y="350" fill="#cbd5e1" fontSize="6.9" fontFamily="system-ui, sans-serif">Database server load — nothing to propose</text>
  <circle cx="255.0" cy="364" r="3" fill="#4ade80"/>
  <text x="263.0" y="367" fill="#cbd5e1" fontSize="6.9" fontFamily="system-ui, sans-serif">Batch jobs waiting — nothing to propose</text>
  <circle cx="487.0" cy="364" r="3" fill="#4ade80"/>
  <text x="495.0" y="367" fill="#cbd5e1" fontSize="6.9" fontFamily="system-ui, sans-serif">Machines below Oracle's minimum — nothing to propose</text>
  <circle cx="719.0" cy="364" r="3" fill="#4ade80"/>
  <text x="727.0" y="367" fill="#cbd5e1" fontSize="6.9" fontFamily="system-ui, sans-serif">Platform on a single machine — nothing to propose</text>
  <circle cx="255.0" cy="381" r="3" fill="#fb923c"/>
  <text x="263.0" y="384" fill="#cbd5e1" fontSize="6.9" fontFamily="system-ui, sans-serif">Database on a dedicated machine — a proposal</text>
  <circle cx="487.0" cy="381" r="3" fill="#4ade80"/>
  <text x="495.0" y="384" fill="#cbd5e1" fontSize="6.9" fontFamily="system-ui, sans-serif">Separation of web and enterprise servers — nothing to propose</text>
  <circle cx="719.0" cy="381" r="3" fill="#4ade80"/>
  <text x="727.0" y="384" fill="#cbd5e1" fontSize="6.9" fontFamily="system-ui, sans-serif">Enterprise server redundancy — nothing to propose</text>
  <circle cx="255.0" cy="398" r="3" fill="#fb923c"/>
  <text x="263.0" y="401" fill="#cbd5e1" fontSize="6.9" fontFamily="system-ui, sans-serif">Web instance redundancy — a proposal</text>
  <circle cx="487.0" cy="398" r="3" fill="#4ade80"/>
  <text x="495.0" y="401" fill="#cbd5e1" fontSize="6.9" fontFamily="system-ui, sans-serif">AIS instance redundancy — nothing to propose</text>
  <circle cx="719.0" cy="398" r="3" fill="#4ade80"/>
  <text x="727.0" y="401" fill="#cbd5e1" fontSize="6.9" fontFamily="system-ui, sans-serif">Servers missing from Server Manager — nothing to propose</text>
  <circle cx="255.0" cy="415" r="3" fill="#475569"/>
  <text x="263.0" y="418" fill="#cbd5e1" fontSize="6.9" fontFamily="system-ui, sans-serif">Database growth — not checked</text>
  <circle cx="487.0" cy="415" r="3" fill="#4ade80"/>
  <text x="495.0" y="418" fill="#cbd5e1" fontSize="6.9" fontFamily="system-ui, sans-serif">Indicator history — nothing to propose</text>
  <circle cx="719.0" cy="415" r="3" fill="#fb923c"/>
  <text x="727.0" y="418" fill="#cbd5e1" fontSize="6.9" fontFamily="system-ui, sans-serif">Server sizes — a proposal</text>
  <rect x="20" y="70" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="85" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Three ranks</text>
  <text x="30" y="98" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">at its limit · to plan · to know</text>
  <line x1="200" y1="87.0" x2="252" y2="74" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nsynimp-arrow)"/>
  <rect x="20" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">What it rests on</text>
  <text x="30" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the figures, to check</text>
  <line x1="200" y1="157.0" x2="264" y2="120" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nsynimp-arrow)"/>
  <rect x="20" y="326" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="341" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Fifteen checks</text>
  <text x="30" y="354" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">each with its outcome</text>
  <line x1="200" y1="343.0" x2="250" y2="347" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nsynimp-arrow)"/>
  <rect x="1000" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">What to do</text>
  <text x="1010" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">worded as a consultant would</text>
  <line x1="1000" y1="117.0" x2="600" y2="106" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nsynimp-arrow)"/>
  <rect x="20" y="398" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="413" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Not checked</text>
  <text x="30" y="426" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">too little was read: said</text>
  <line x1="200" y1="415.0" x2="250" y2="415" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nsynimp-arrow)"/>
</svg>

Each proposal gives **What it rests on** — the figures, to check — and **What to do**. They come in three groups, the most pressing first:

| Group | What it holds |
|---|---|
| **Measured at its limit** | A Java heap near its maximum; an enterprise server's processor above 80 % now or in three snapshots or more — said of its server once the snapshots keep each server's figure; a database server whose load exceeds its processors while its sessions work on them. |
| **To plan** | A processor peak seen once or twice — to understand before adding processors —; a database server's load that comes from waiting for reads (the reads are to reduce: more processors would not shorten the waits); everything on one machine, the database or the web tier sharing a machine, a single enterprise server for the users and the batch jobs, a single web or AIS instance; batch jobs that queue; a machine below Oracle's published minimum for its roles; machines that act as enterprise servers and that Server Manager does not know. |
| **To know before a sizing** | No history of the figures yet (the peaks are not known), servers whose size is neither stated nor measured, a database that grows (with the yearly figure at the rate observed). |

### What was checked \{#checked\}

The block lists the fifteen checks with their outcome — **a proposal**, **nothing to propose**, or **not checked — not enough was read**: an absent proposal is never a silent one.

| Checks |
|---|
| Java heap of the web and AIS instances · Enterprise server CPU · Database server load · Batch jobs waiting · Machines below Oracle's minimum |
| Platform on a single machine · Database on a dedicated machine · Separation of web and enterprise servers · Enterprise server redundancy · Web instance redundancy |
| AIS instance redundancy · Servers missing from Server Manager · Database growth · Indicator history · Server sizes |

---

## Get the report \{#report\}

**Get the report (PDF)**, at the top of the page — and **Platform synthesis (PDF)** on the [Performance](./monitoring/performance.md) page — writes the JD Edwards platform synthesis, in the page's language: what slows the platform down and what to do, for an IT team and a board. It takes a minute on a large database. No AI writes it: written rules read the [Database audit](./monitoring/database-audit.md), the [Platform analysis](./monitoring/platform-analysis.md) — batch jobs included — and the [Performance](./monitoring/performance.md) page's advice, and give every platform the same reading. The two analyses keep their own detailed reports.

<svg viewBox="0 0 1200 514" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nsynr-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nsynr-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nsynr-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nsynr-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="476" rx="14" fill="url(#nsynr-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">JD Edwards platform synthesis</text>
  <text x="240" y="62" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Causes of slowness, action plan and platform overview · JDEPD</text>
  <text x="240" y="86" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">SUMMARY</text>
  <rect x="240.0" y="94" width="139.2" height="42" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250.0" y="114" fill="#f87171" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">3</text>
  <text x="250.0" y="128" fill="#64748b" fontSize="6.8" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">PRIORITY ITEMS</text>
  <rect x="385.2" y="94" width="139.2" height="42" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="395.2" y="114" fill="#4ade80" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">4 / 4</text>
  <text x="395.2" y="128" fill="#64748b" fontSize="6.8" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">INSTANCES RUNNING</text>
  <rect x="530.4" y="94" width="139.2" height="42" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="540.4" y="114" fill="#4a9eff" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">620 GB</text>
  <text x="540.4" y="128" fill="#64748b" fontSize="6.8" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">DATABASE SIZE</text>
  <rect x="675.5999999999999" y="94" width="139.2" height="42" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="685.5999999999999" y="114" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">7.8 / 8</text>
  <text x="685.5999999999999" y="128" fill="#64748b" fontSize="6.8" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">ACTIVE SESSIONS / PROCESSORS</text>
  <rect x="820.8" y="94" width="139.2" height="42" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="830.8" y="114" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">173</text>
  <text x="830.8" y="128" fill="#64748b" fontSize="6.8" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">BATCH JOBS PER DAY</text>
  <rect x="240" y="146" width="720" height="22" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="160.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">AREA</text>
  <text x="440" y="160.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">IMPACT</text>
  <rect x="240" y="172" width="720" height="22" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <rect x="250" y="175.0" width="79" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="289.5" y="186.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Unpurged data</text>
  <text x="440" y="186.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">Searches on these tables read ever more rows; backups, exports and disk space grow.</text>
  <rect x="240" y="198" width="720" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="250" y="201.0" width="132" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="316.0" y="212.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Expensive SQL statements</text>
  <text x="440" y="212.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">They generate most of the database's reads and lengthen the screens and batch jobs.</text>
  <text x="240" y="236" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">First actions: no. 1 Purge the processed rows of F47012, F47011 (JD Edwards functional team) · no. 2 Analyse the statements…</text>
  <line x1="240" y1="246" x2="960" y2="246" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="262" fill="#e2e8f0" fontSize="11.5" fontWeight="700" fontFamily="system-ui, sans-serif">Unpurged data</text>
  <text x="240" y="280" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Finding:</text>
  <text x="320" y="280" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Interface, EDI, log and report tables take 148 GB of the 620 GB database (24 %); 6 of them (92 GB) are never purged.</text>
  <text x="240" y="296" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Cause:</text>
  <text x="320" y="296" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">No purge is scheduled for these tables: processed rows accumulate.</text>
  <text x="240" y="312" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Impact:</text>
  <text x="320" y="312" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Searches on these tables read ever more rows; backups, exports and disk space grow accordingly.</text>
  <text x="240" y="328" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Actions:</text>
  <text x="320" y="328" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">No. 1, 4 in the action plan</text>
  <line x1="240" y1="344" x2="960" y2="344" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="360" fill="#e2e8f0" fontSize="11.5" fontWeight="700" fontFamily="system-ui, sans-serif">Action plan</text>
  <rect x="240" y="368" width="720" height="22" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="382.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NO.</text>
  <text x="286" y="382.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PRIORITY</text>
  <text x="362" y="382.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ACTION</text>
  <text x="792" y="382.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">OWNER</text>
  <rect x="240" y="394" width="720" height="22" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="408.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">1</text>
  <rect x="286" y="397.0" width="37" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="304.5" y="408.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">High</text>
  <text x="362" y="408.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">Purge the processed rows of the interface and EDI tables (F47012, F47011)</text>
  <text x="792" y="408.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">JD Edwards functional team</text>
  <rect x="240" y="420" width="720" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="434.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">2</text>
  <rect x="286" y="423.0" width="37" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="304.5" y="434.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">High</text>
  <text x="362" y="434.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">Analyse the statements with the highest reads: plans, indexes, statistics</text>
  <text x="792" y="434.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">DBA</text>
  <rect x="240" y="446" width="720" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="460.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">3</text>
  <rect x="286" y="449.0" width="46" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="309.0" y="460.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Medium</text>
  <text x="362" y="460.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">Schedule Data Pump and RMAN outside 08:00–19:00</text>
  <text x="792" y="460.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">DBA</text>
  <text x="240" y="484" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Then: Other environments · Architecture · Capacity · Improvement areas · Target on OCI (when asked) · Scope and limitations</text>
  <rect x="20" y="96" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Key figures</text>
  <text x="30" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the analysis date beside them</text>
  <line x1="200" y1="113.0" x2="240" y2="114" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nsynr-arrow)"/>
  <rect x="20" y="164" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="179" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Summary</text>
  <text x="30" y="192" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">each area's impact, then first actions</text>
  <line x1="200" y1="181.0" x2="240" y2="184" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nsynr-arrow)"/>
  <rect x="20" y="294" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="309" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">One chapter per cause</text>
  <text x="30" y="322" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Finding · Cause · Impact · Actions</text>
  <line x1="200" y1="311.0" x2="240" y2="298" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nsynr-arrow)"/>
  <rect x="1000" y="270" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="285" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Plan numbers</text>
  <text x="1010" y="298" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">each chapter points to its actions</text>
  <line x1="1000" y1="287.0" x2="450" y2="329" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nsynr-arrow)"/>
  <rect x="1000" y="390" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="405" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Action plan</text>
  <text x="1010" y="418" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">priority and owner per action</text>
  <line x1="1000" y1="407.0" x2="920" y2="378" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nsynr-arrow)"/>
  <rect x="1000" y="466" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="481" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The platform as it is</text>
  <text x="1010" y="494" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">then what the reading could not see</text>
  <line x1="1000" y1="483.0" x2="920" y2="480" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nsynr-arrow)"/>
</svg>

### What the report holds \{#report-contents\}

| Part | What it says |
|---|---|
| **Opening** | A short introduction, one legend line (*Action required*, *For information*, *No issue*), the key figures with the analysis date, the database, this database's environments and the other environments, and every source that could not be read, said in words (*Source not read: Server Manager (user sessions), no answer within the time allowed.*). |
| **Summary** | Each area found, with its impact, the heaviest first; then the first actions, with who does them and their number in the plan. The areas checked with nothing to say are listed as such. |
| **One chapter per area** | **Finding** (its figures), **Cause**, **Impact**, **Actions** (their numbers in the action plan), then the analyses' findings behind it and its tables — the first rows, the columns headed, a short caption (*Since instance startup.*). |
| **Action plan** | **No.**, **Priority** (*High*, *Medium*, *Low*), **Action**, **Owner** (*DBA*, *JD Edwards CNC*, *JD Edwards functional team*, *JD Edwards development*, *Infrastructure*). |
| **Other environments** | The actions on instances of other environments, in a table of their own, outside the scope of the audit — to be taken up in those environments' own audit. |
| **Architecture** | The diagram on a landscape page — by host on a large platform — and **Servers and sizing**: each server's roles, processors, cores, memory and disk, marked by origin (recorded, measured by the database, derived), *—* when neither recorded nor measured, and an **Oracle minimum** column comparing what is known with the configuration Oracle publishes for JD Edwards on OCI. |
| **Capacity** · **Improvement areas** | The platform's dimensions, the batch jobs per day, the indicator trends; what could be improved, a proposal about another environment's instance said apart. |
| **Target on Oracle Cloud Infrastructure** | When asked: the [OCI target](./monitoring/oci-target.md) and its estimate. |
| **Scope and limitations** | What the reading could not see: sizes not known, a database history too short, no sampling run, instances placed by their name alone. |

The areas are **Database load**, **Storage**, **Expensive SQL statements**, **Exports and backups**, **Unpurged data**, **Optimizer statistics**, **Row lock contention**, **Database configuration**, **JD Edwards servers**, **Business functions (BSFN)**, **JDBj caches**, **Batch jobs**, **Access outside JD Edwards**, **Database maintenance** and **Other environments**. A rule says only what the figures show: a database waiting for its reads is not a reason to add processors, a CPU peak seen once is to plan, a block of a few seconds or a test instance's slow function comes later; timeouts weigh by how often they happen. Figures read as a reader reads them: *522 h waited*, *39.4 s*, *3 h 50*, *pga_aggregate_limit = 32 GB*.

### This database and the other environments \{#environments\}

One Server Manager often holds every environment. The report tells this database's instances from the others' with JD Edwards' own environment setup (OCM): which environments keep their business data in the audited database, which server runs each environment's business functions. An enterprise server follows the environments it runs, a web or AIS instance its users' environments or the enterprise server it calls; an instance the setup cannot reach takes the side of its machine's other instances. Where the setup cannot say, the **Environments** column of [Server sizes](./monitoring/server-sizes.md#grid) wins; only then is an instance placed by its name (PY, DV, TEST…), and the limits list those. Another environment's findings stay in the chapters, for information; their actions come later, in their own table.

### Where the reads went \{#reads\}

With the [Database snapshot](./jobs.md#db-snapshot) job scheduled, the report says where the physical reads went over the snapshots kept: each table's share of the database's reads over the same intervals, a table whose counter started again (emptied or rebuilt) marked as a minimum. Without such snapshots, it gives Oracle's counters as they count now, and says why an interface table may show less than it read.

### On the Reports page and by mail \{#report-elsewhere\}

The same document is on the **Reports** page (*JD Edwards platform synthesis*), with the language, the customer name written on the cover, the days of batch jobs read and **With the OCI estimate**: the [OCI target](./monitoring/oci-target.md) and its estimate are then added as a chapter, with their own choices (currency, licence, edition, high availability, recovery site, non-production platforms). The *Platform synthesis report* job sends it by mail every month (see [Jobs](./jobs.md#report-platform)).

---

## Access \{#access\}

The page shows to the roles that hold its menu entry. It reads with the functions of the four Monitoring pages — Architecture, Platform analysis, Performance, Database audit — and, for Capacity and Improvements, those of Capacity, Server sizes and the improvements; the menu entries give them: a role that lacks one of these pages sees that tab not read. The PDF needs the right to run the application's reports. The predefined roles **Platform operator** and **Administrator** hold them all; the **Reader** reads the page and runs the report (see [Predefined roles](./overview.md#roles)).

It reads Server Manager through the `jde_server_manager` pool (see [Server Manager](./monitoring/server-manager.md#connection)) and the JD Edwards database.

---

## Tips & best practices \{#tips\}

- Start with **Attention**: a red line is where users wait now; the amber ones are tuning.
- After a restart of the servers the counters start from zero: read the page again once the platform has worked for a while.
- To prepare a meeting or an audit, **Get the report** gives the causes, the action plan and the platform as a PDF; the detailed [database audit](./monitoring/database-audit.md#report) and [platform analysis](./monitoring/platform-analysis.md#report) reports back it up.
- Schedule the *Database snapshot* job a week before the report, and state each server's **Environments** in Server sizes when the JD Edwards setup cannot place them: the report then says where the reads went and keeps the other environments apart.
- Turn on the *Platform snapshot* job early: **Capacity** and **Improvements** read peaks only once a week or more of snapshots is kept.
- State the server sizes before reading **Improvements**: a machine on the standard configuration is a proposal *to know before a sizing*, not a fact.
- The assistant knows what the page shows — the figures and the points to act on first: ask it *JD Edwards is slow: where should I look first?* (see [AI assistant](./ai-assistant.md)).

---

## Related

- [Architecture](./monitoring/architecture.md) · [Platform analysis](./monitoring/platform-analysis.md) · [Performance](./monitoring/performance.md) · [Database audit](./monitoring/database-audit.md).
- [Server sizes](./monitoring/server-sizes.md) and [OCI target](./monitoring/oci-target.md) — the sizes Capacity reads, and the platform proposed on Oracle Cloud Infrastructure.
- [Prepare for upgrade](./upgrade/analysis.md) — the other page under Platform synthesis.
- [Overview](./home.md) — the way in.
