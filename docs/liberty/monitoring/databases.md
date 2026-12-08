---
title: Databases
description: "Liberty Next → Operate → Databases: every PostgreSQL database the pools point at, read from PostgreSQL's own statistics — size and growth, the largest tables, dead rows, last vacuum and analyse, connections, reads served from memory — with the findings first and the jobs of the last 30 days; a pg_dump backup and a guarded drop per database; the daily snapshot job that keeps the growth."
keywords: [Liberty Next, PostgreSQL, databases, database size, growth, autovacuum, vacuum, analyse, dead rows, connections, max_connections, cache hit, snapshot, backup, pg_dump, drop database, monitoring]
---

# Databases

**Liberty Next → Operate → Databases** shows the PostgreSQL databases the installation's pools point at, as PostgreSQL sees them at the moment of the read: the framework's `liberty` database, which holds the job history, the applications' databases such as `nomasx1` and `nomajde`, and any other PostgreSQL database a pool reaches (`crm`, `dwh`…). What the figures point at comes first — autovacuum off or behind, a table never analysed, a transaction left open, connections close to the limit, a database growing fast — then the size and growth of each database, its largest tables and the jobs of the last 30 days.

The figures are only read. PostgreSQL vacuums and analyses each table itself (autovacuum), so nothing is scheduled to do it: the page shows whether it keeps up. Two buttons on each database's row act on it: **Back up** downloads a copy of it, **Drop** removes it from its server.

---

## At a glance

<svg viewBox="0 0 1320 518" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="ldb-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="ldb-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="ldb-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="ldb-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="484" rx="14" fill="url(#ldb-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#4a9eff" fontSize="14" fontFamily="system-ui, sans-serif">⛁</text>
  <text x="260" y="44" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Databases</text>
  <text x="260" y="60" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">The PostgreSQL databases of the pools as PostgreSQL sees them now, and what the figures point at.</text>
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
  <text x="360" y="236" fill="#e2e8f0" fontSize="8.8" fontFamily="system-ui, sans-serif">crm: customer_events has 48,210 dead rows for 120,400 live — autovacuum is behind (last vacuum 2026-10-02 03:10).</text>
  <circle cx="256" cy="253" r="4" fill="#4a9eff"/>
  <text x="268" y="256" fill="#64748b" fontSize="7.5" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">SIZE</text>
  <text x="360" y="256" fill="#e2e8f0" fontSize="8.8" fontFamily="system-ui, sans-serif">dwh grew by 62 % in 30 days (632 MB → 1.0 GB).</text>
  <circle cx="256" cy="273" r="4" fill="#4ade80"/>
  <text x="268" y="276" fill="#64748b" fontSize="7.5" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">DATABASES</text>
  <text x="360" y="276" fill="#e2e8f0" fontSize="8.8" fontFamily="system-ui, sans-serif">liberty: nothing to flag.</text>
  <rect x="240" y="306" width="840" height="190" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="322" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">DATABASES</text>
  <text x="324.7" y="322" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">PostgreSQL vacuums and analyses each table itself (autovacuum): nothing is scheduled here to do it.</text>
  <rect x="252" y="332" width="816" height="30" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="260" y="350" fill="#cbd5e1" fontSize="7" fontWeight="700" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">DATABASE</text>
  <text x="318" y="350" fill="#cbd5e1" fontSize="7" fontWeight="700" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">POOLS</text>
  <text x="390" y="350" fill="#cbd5e1" fontSize="7" fontWeight="700" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">SIZE</text>
  <text x="440" y="344" fill="#cbd5e1" fontSize="7" fontWeight="700" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">GROWTH (UP TO 30</text>
  <text x="440" y="355" fill="#cbd5e1" fontSize="7" fontWeight="700" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">DAYS)</text>
  <text x="538" y="350" fill="#cbd5e1" fontSize="7" fontWeight="700" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">SIZE, LAST 90 DAYS</text>
  <text x="638" y="350" fill="#cbd5e1" fontSize="7" fontWeight="700" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">DEAD ROWS</text>
  <text x="698" y="350" fill="#cbd5e1" fontSize="7" fontWeight="700" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">CONNECTIONS</text>
  <text x="770" y="344" fill="#cbd5e1" fontSize="7" fontWeight="700" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">READ FROM</text>
  <text x="770" y="355" fill="#cbd5e1" fontSize="7" fontWeight="700" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">MEMORY</text>
  <text x="836" y="350" fill="#cbd5e1" fontSize="7" fontWeight="700" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">VERSION</text>
  <text x="882" y="350" fill="#cbd5e1" fontSize="7" fontWeight="700" letterSpacing="0.03em" fontFamily="system-ui, sans-serif"></text>
  <rect x="252" y="366" width="816" height="30" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="260" y="385" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">liberty</text>
  <text x="318" y="385" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">default</text>
  <text x="390" y="385" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">64 MB</text>
  <text x="440" y="385" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">+4 %</text>
  <text x="538" y="385" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif"></text>
  <text x="638" y="385" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">1,240</text>
  <text x="698" y="385" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">9</text>
  <text x="770" y="385" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">99.9 %</text>
  <text x="836" y="385" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">16.4</text>
  <polyline points="538,388.0 553,384.0 568,384.0 583,381.0 598,378.0 613,378.0 628,374.0" fill="none" stroke="#4a9eff" strokeWidth="1.5"/>
  <rect x="880" y="371" width="67" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="913.5" y="384.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">⤓ Back up</text>
  <rect x="252" y="400" width="816" height="30" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="260" y="419" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">crm</text>
  <text x="318" y="419" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">crm, bi</text>
  <text x="390" y="419" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">292 MB</text>
  <text x="440" y="419" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">+3 %</text>
  <text x="538" y="419" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif"></text>
  <text x="638" y="419" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">49,870</text>
  <text x="698" y="419" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">4</text>
  <text x="770" y="419" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">99.6 %</text>
  <text x="836" y="419" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">16.4</text>
  <polyline points="538,422.0 553,422.0 568,415.0 583,415.0 598,415.0 613,408.0 628,408.0" fill="none" stroke="#4a9eff" strokeWidth="1.5"/>
  <rect x="880" y="405" width="67" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="913.5" y="418.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">⤓ Back up</text>
  <rect x="953" y="405" width="52" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="979.0" y="418.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">🗑 Drop</text>
  <rect x="252" y="434" width="816" height="30" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="260" y="453" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">dwh</text>
  <text x="318" y="453" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">dwh</text>
  <text x="390" y="453" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1.0 GB</text>
  <rect x="440" y="441" width="41" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="460.5" y="452.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">+62 %</text>
  <text x="538" y="453" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif"></text>
  <text x="638" y="453" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">3,900</text>
  <text x="698" y="453" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">18</text>
  <text x="770" y="453" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">98.7 %</text>
  <text x="836" y="453" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">16.4</text>
  <polyline points="538,456.0 553,455.0 568,452.0 583,450.0 598,448.0 613,445.0 628,442.0" fill="none" stroke="#4a9eff" strokeWidth="1.5"/>
  <rect x="880" y="439" width="67" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="913.5" y="452.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">⤓ Back up</text>
  <rect x="953" y="439" width="52" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="979.0" y="452.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">🗑 Drop</text>
  <text x="252" y="482" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Tables: the 15 largest of each database, dead rows, changed since analyse, last vacuum and analyse. Jobs: runs by state, jobs that failed.</text>
  <rect x="20" y="86" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="101" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Three tabs</text>
  <text x="30" y="114" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">warnings counted on each</text>
  <line x1="200" y1="103.0" x2="240" y2="106" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldb-arrow)"/>
  <rect x="20" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Headline figures</text>
  <text x="30" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">orange near the limit</text>
  <line x1="200" y1="167.0" x2="240" y2="160" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldb-arrow)"/>
  <rect x="20" y="238" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="253" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Findings first</text>
  <text x="30" y="266" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">orange warn · blue info · green ok</text>
  <line x1="200" y1="255.0" x2="254" y2="233" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldb-arrow)"/>
  <rect x="20" y="350" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="365" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">One row per database</text>
  <text x="30" y="378" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">pools that share it, together</text>
  <line x1="200" y1="367.0" x2="252" y2="385" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldb-arrow)"/>
  <rect x="20" y="440" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="455" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Growth, up to 30 days</text>
  <text x="30" y="468" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">from the daily snapshot</text>
  <line x1="200" y1="457.0" x2="444" y2="460" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldb-arrow)"/>
  <rect x="1120" y="34" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="49" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Read again</text>
  <text x="1130" y="62" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">PostgreSQL's figures, now</text>
  <line x1="1120" y1="51.0" x2="1080" y2="45" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldb-arrow)"/>
  <rect x="1120" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Back up</text>
  <text x="1130" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">pg_dump file, downloaded</text>
  <line x1="1120" y1="317.0" x2="910" y2="373" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldb-arrow)"/>
  <rect x="1120" y="440" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="455" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Drop</text>
  <text x="1130" y="468" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">name typed · never Liberty's own</text>
  <line x1="1120" y1="457.0" x2="995" y2="441" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldb-arrow)"/>
  <rect x="1120" y="236" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="251" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">liberty: no Drop</text>
  <text x="1130" y="264" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Liberty's own database</text>
  <line x1="1120" y1="253.0" x2="987" y2="373" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldb-arrow)"/>
</svg>

---

## Which databases \{#databases\}

The page lists every PostgreSQL database the installation's pools point at — the pools of **Liberty Next → Administer → Pools** (see [Pools](../framework/connectors.md#pools)). A database is listed once: the pools that reach it are shown together in the **Pools** column, and the first of them that answers reads it — and is the one **Back up** and **Drop** go through. Pools on another database engine, HTTP servers and LDAP directories are left out.

A database that cannot be read is said in the findings, with its pools and the error; the others are still read.

Every figure is PostgreSQL's at the moment of the read. **Read again**, at the top right, reads them anew.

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
| **Connections (server)** | The connections open on the PostgreSQL server, out of its `max_connections` — orange from 80 %. |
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
| **Read from memory** | The share of the blocks read that were found in PostgreSQL's memory. |
| **Version** | The PostgreSQL version of the server. |
| **Back up**, **Drop** | [Back up the database](#backup) and [drop it](#drop). **Drop** is not offered on Liberty's own databases nor on PostgreSQL's (`postgres`, `template0`, `template1`). |

### Tables \{#tables\}

One block per database, headed with its size and its number of tables, listing its 15 largest tables (indexes included): **Table** (with its schema when it is not `public`), **Size**, **Rows**, **Dead rows** (orange when autovacuum is behind on it), **Changed since** — the rows changed since the last analyse —, **Last vacuum** and **Last analyse**, whichever of the manual or automatic one is the latest.

### Jobs \{#jobs\}

The runs of the Nomaflow jobs over the last 30 days: one figure per state (succeeded, failed, missed…), then the jobs that failed, by their names, the most failures first, with their failed runs out of their runs. The detail of each run is in **Operations → Job Runs** — see [Run history](../nomaflow/runs/history.md).

---

## Back up a database \{#backup\}

**Back up**, on a database's row, downloads a dump of the database made by `pg_dump` in its custom format — the format `pg_restore` reads —, in a file named `<database>-<date>-<time>.dump`. The dump is taken through the pool that read the database, with that pool's account: the account must be allowed to read every table of it. While the dump runs, the button reads *backing up…* and the other rows' **Back up** wait for it.

`pg_dump` must be installed beside the server, of the PostgreSQL server's major version or newer. Where it is missing, a banner says so and gives the way:

| Installation | Backup |
|---|---|
| **Docker** | The image does not carry `pg_dump`: `./liberty backup` saves every database of the stack — see [Backup and restore](../installation/operations.md#backup). |
| **Python install** | Install the PostgreSQL client tools (`postgresql16` or newer) on the server, then click **Back up** again. |

The file is restored with `pg_restore` on the PostgreSQL server, into an empty database — for example one made with [New database…](../framework/connectors.md#new-database).

---

## Drop a database \{#drop\}

**Drop** removes a database from its PostgreSQL server: every table and row of it is gone, for good. **Back up** first if it may be needed.

<svg viewBox="0 0 1200 230" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="ldd-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="ldd-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="ldd-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="ldd-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="300" y="20" width="600" height="196" rx="14" fill="url(#ldd-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="320" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Drop the database dwh?</text>
  <line x1="300" y1="60" x2="900" y2="60" stroke="#1f2937" strokeWidth="1"/>
  <text x="320" y="82" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Every table and row of dwh is gone, for good: back it up first if it may be needed.</text>
  <text x="320" y="97" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">The sessions on it are ended; its accounts are kept. The pool dwh stays in the</text>
  <text x="320" y="112" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">configuration. Type its name to drop it.</text>
  <rect x="320" y="132" width="560" height="26" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="330" y="148.5" fill="#94a3b8" fontSize="10" fontFamily="ui-monospace, monospace">dwh</text>
  <rect x="836" y="176" width="44" height="22" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="858.0" y="190.5" fill="#f87171" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Drop</text>
  <rect x="773" y="176" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="800.5" y="190.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Cancel</text>
  <rect x="20" y="80" width="200" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">What is lost, what stays</text>
  <text x="30" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">tables gone · accounts and pools kept</text>
  <line x1="220" y1="97.0" x2="320" y2="94" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldd-arrow)"/>
  <rect x="20" y="140" width="200" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The name, typed</text>
  <text x="30" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">anything else: Drop refused</text>
  <line x1="220" y1="157.0" x2="320" y2="145" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldd-arrow)"/>
  <rect x="980" y="170" width="200" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="990" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Drop</text>
  <text x="990" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">sessions ended, then dropped</text>
  <line x1="980" y1="187.0" x2="876" y2="187" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldd-arrow)"/>
</svg>

The dialog asks for the database's name; anything else is refused. Then:

1. Liberty closes its own connections to the database — the pools that reach it — so that none keeps it open.
2. The database is dropped from the server's maintenance database (`postgres`, else `template1`); the other sessions on it are ended first.
3. A banner says that the database is dropped and names the pool or pools that still point at it. They stay in the configuration: remove them in **Liberty Next → Administer → Pools**.

The accounts of the database are kept, since another database may use them. A database already gone from the server is said, not an error. The pool's account must own the database or be a PostgreSQL superuser.

### What is never dropped \{#drop-refused\}

| Database | Why |
|---|---|
| Liberty's own databases | The database of the `default` pool, and those of the pools that hold the accounts, the job history, the notifications and the change packages. **Drop** is not offered on their row, and the server refuses them — including a database that such a pool shares with other pools. |
| PostgreSQL's own databases | `postgres`, `template0` and `template1`: **Drop** is not offered on their row, and the server refuses them. |

---

## What the figures say \{#findings\}

Each finding has a level — orange to review, blue for information, green when a database or the jobs have nothing to flag — and an area; the warnings come first.

| Area | Finding | When |
|---|---|---|
| Databases | *could not be read* | No pool of the database answers; the error is given. |
| Maintenance | *autovacuum is off* | The server's `autovacuum` setting is off: dead rows are never cleaned and the statistics go stale. |
| Maintenance | *autovacuum is behind* | A table has at least 10,000 dead rows, and more than 20 % of its live rows. |
| Maintenance | *has never been analysed* (information) | A table of at least 10,000 rows has never been analysed: its query plans are guessed. |
| Maintenance | *transactions since the last freeze* | The database's oldest unfrozen transaction is a billion transactions old — half way to the limit where PostgreSQL stops to protect itself. |
| Activity | *a transaction has been open for N minutes* | A transaction has been open for an hour or more: vacuum cannot clean what it may still see. |
| Activity | *queries running for more than 5 minutes* (information) | A query has been running for more than 5 minutes. |
| Activity | *connections of the N their server allows* | The server's connections reach 80 % of `max_connections`. Said once per server, naming the databases it holds (*liberty, nomajde: 85 connections of the 100 their server allows.*). |
| Activity | *session(s) of other accounts that the pool's account cannot see* (information) | PostgreSQL hides from the pool's account what the sessions of other accounts are doing: an open transaction or a long query in them is not checked. Granting `pg_read_all_stats` to that account lets the page see them. |
| Activity | *% of the reads come from memory* (information) | Less than 95 % of the reads are served from memory, over at least 100,000 block reads: the server may lack memory for its data. |
| Size | *grew by N % in N days* (information) | A database grew by 50 % or more over 30 days — or over the days of history kept, when there are fewer —, from the snapshots. |
| Jobs | *failed N time(s)* | A job, named by its name, failed at least once in the last 30 days. |
| Jobs | *scheduled run(s) did not happen* | Scheduled runs were missed in the last 30 days — see [Missed schedules](../nomaflow/jobs/schedules.md#missed). |

---

## The snapshot job \{#snapshot\}

The growth comes from the job **Databases snapshot** (`liberty-databases-snapshot`, category *Monitoring*). The framework adds it to every installation: the Jobs page (**Liberty Next → Operate → Jobs**) lists it under **Framework**, and no application ships it. Once a day it keeps, for each database, its size, tables, rows, dead rows and connections — one line per database and day, next to the job history. Run again the same day, it replaces the day's line. It reads only, and keeps 400 days.

| | |
|---|---|
| Shipped schedule | *Every night*, at 02:40 (the server's time zone), active. |
| Step | One Python step, `snapshot`, stopped after 10 minutes. |
| Kept | 400 days; older lines are removed by the job itself. |

Its schedule is changed, paused or resumed like any other — see [Schedules](../nomaflow/jobs/schedules.md). The job can be paused, not removed. Without it, the page still reads every database; only **Growth (up to 30 days)**, **Size, last 90 days** and **Days of history** stay empty.

---

## What the page does not do \{#limits\}

- It runs no maintenance: no vacuum, no analyse, no setting changed, no session ended. What a finding calls for is done on the PostgreSQL server; PostgreSQL's autovacuum vacuums and analyses each table as it changes, and the page shows whether it keeps up.
- It does not restore a backup: `pg_restore` does, on the PostgreSQL server.
- It does not create a database: that is [New database…](../framework/connectors.md#new-database) in **Liberty Next → Administer → Pools**, or [Create its database…](../framework/connectors.md#pool-database) on a pool that exists.
- It does not read the JD Edwards database: that is [Database audit](../nomajde/monitoring/database-audit.md) in Nomajde.
- It does not show the connection pools of the server process: that is the **Database pools** panel of [the Monitoring page](./dashboard.md#pools).

---

## Access \{#access\}

The page belongs to the Liberty Next workspace: a developer (`liberty:develop`) reads the list and the figures, a backup or a drop is a superuser's — see [Developers](../framework/build/secure/developers.md). The server checks it on each call — reading the databases, backing one up, dropping one.

---

## Tips & best practices \{#tips\}

- **Look at the warnings first.** A table where autovacuum is behind, or a transaction left open for hours, slows every screen that reads it long before the disk fills up.
- **A transaction left open** is often a session left idle in a transaction by a tool or a script: end it on the PostgreSQL server, then check that the dead rows go down at the next vacuum.
- **See every session.** PostgreSQL shows another account's transaction start only to that account, a superuser or a member of `pg_read_all_stats`: the page says how many sessions it cannot see, and granting `pg_read_all_stats` to the pools' account lets it check every open transaction.
- **Keep the snapshot job active**: the growth over 30 days needs 30 days of snapshots; until then it is measured over the days kept.
- **Back up before a drop**, and keep the file away from the server: once dropped, a database comes back only from a backup.
- **Remove the pools of a dropped database** in **Administer → Pools**: a screen, a job or a connector that still names them fails on a database that no longer exists.

---

## Related

- [Overview dashboard](../nomaflow/dashboard.md) — the state of the scheduler.
- [Shipped jobs](../nomaflow/bundled-jobs.md) — the jobs the applications ship.
- [Pools](../framework/connectors.md#pools) — the connections the page reads, and a new database.
- [Monitoring — overview](./overview.md) — the server's own monitoring.
- [Retention](./retention.md) — what the server keeps and how much it takes.
- [Backup and restore](../installation/operations.md#backup) — `./liberty backup` on Docker.
