---
title: Platform analysis
description: "Monitoring → Platform analysis in Nomajde: the JD Edwards EnterpriseOne servers as Server Manager measures them now — six figures, what the figures say, the instances, the web and AIS nodes, the enterprise server processes, the business functions —, the batch jobs (UBE) from JD Edwards' own job tables, the capacity, an instance's INI settings, and the analysis as a PDF report and an Excel workbook."
keywords: [Nomajde, JD Edwards, JDE E1, platform analysis, Server Manager, instances, enterprise server, kernel, zombie, Java heap, web server, AIS server, business functions, INI, jde.ini, compare INI, batch jobs, UBE, F986110, F986114, job queue, queue wait, capacity, PDF report, Excel workbook]
---

# Platform analysis

**Monitoring → Platform analysis** reads what Server Manager measures now and reads it as an analysis: the figures, then **what the figures say** — the points to review first —, then the details by subject in six tabs: the servers and business functions as the console sees them at the moment the page is read, the **batch jobs** from JD Edwards' own job tables, and the **capacity** of the platform. **Report (PDF)** and **Workbook (Excel)** write the analysis as a document to read and as a workbook to work from — see [Report and workbook](#report).

The page opens at once on the reading the server keeps — the last one, made by the [platform reading job](../jobs.md#platform-reading) or by anyone's last refresh — and the header says when it was made (*Updated 14:02*, with the day when it is older than today): an old figure is never taken for the present. The refresh button (**↻**) reads live, however long it takes, says *Reading…* meanwhile, and replaces the kept reading for everybody. With no reading kept yet, the first opening reads live. A reading goes on when the page is left: coming back, the page says it is reading, then shows the answer when it lands. The Monitoring pages — Platform synthesis, Architecture, Platform analysis, Performance and Database audit — share their readings: what one page has read, the others draw at once, and what one page reads again is fresh in the others.

---

## At a glance

<svg viewBox="0 0 1200 467" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="npfg-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="npfg-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="npfg-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="npfg-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="429" rx="14" fill="url(#npfg-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Platform analysis</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">The JD Edwards servers as Server Manager measures them now, and what the figures point at.</text>
  <text x="960" y="43" fill="#94a3b8" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">Updated 14:02</text>
  <rect x="863" y="28" width="24" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="875.0" y="42.5" fill="#94a3b8" fontSize="11" textAnchor="middle" fontFamily="system-ui, sans-serif">↻</text>
  <rect x="750" y="28" width="105" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="802.5" y="42.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Workbook (Excel)</text>
  <rect x="659" y="28" width="83" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="700.5" y="42.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Report (PDF)</text>
  <rect x="240" y="84" width="234" height="36" rx="8" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="252" y="99" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Overview</text>
  <text x="252" y="112" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">The figures, what they say, the instances · 1 …</text>
  <rect x="482" y="84" width="234" height="36" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1.2"/>
  <text x="494" y="99" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Servers</text>
  <text x="494" y="112" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Web and AIS nodes, the enterprise server's pro…</text>
  <rect x="724" y="84" width="234" height="36" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1.2"/>
  <text x="736" y="99" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Business functions</text>
  <text x="736" y="112" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Calls, times, timeouts and errors · 1 to review</text>
  <rect x="240" y="128" width="234" height="36" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1.2"/>
  <text x="252" y="143" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Batch jobs (UBE)</text>
  <text x="252" y="156" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Jobs, run times, waits in queue, per UBE</text>
  <rect x="482" y="128" width="234" height="36" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1.2"/>
  <text x="494" y="143" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Capacity</text>
  <text x="494" y="156" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Servers' size, database, batch volume, trend</text>
  <rect x="724" y="128" width="234" height="36" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1.2"/>
  <text x="736" y="143" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">INI settings</text>
  <text x="736" y="156" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">An instance's INI, read or compared</text>
  <rect x="240.0" y="178" width="115.0" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250.0" y="198" fill="#e2e8f0" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">4 / 4</text>
  <text x="250.0" y="213" fill="#64748b" fontSize="7" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">INSTANCES RUNNING</text>
  <rect x="361.0" y="178" width="115.0" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="371.0" y="198" fill="#e2e8f0" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">36</text>
  <text x="371.0" y="213" fill="#64748b" fontSize="7" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">SERVER PROCESSES</text>
  <rect x="482.0" y="178" width="115.0" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="492.0" y="198" fill="#fb923c" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">2</text>
  <text x="492.0" y="213" fill="#64748b" fontSize="7" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">ZOMBIE PROCESSES</text>
  <rect x="603.0" y="178" width="115.0" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="613.0" y="198" fill="#e2e8f0" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">18</text>
  <text x="613.0" y="213" fill="#64748b" fontSize="7" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">SESSIONS</text>
  <rect x="724.0" y="178" width="115.0" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="734.0" y="198" fill="#e2e8f0" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">12,480</text>
  <text x="734.0" y="213" fill="#64748b" fontSize="7" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">BUSINESS FUNCTION CALLS</text>
  <rect x="845.0" y="178" width="115.0" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="855.0" y="198" fill="#e2e8f0" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">0</text>
  <text x="855.0" y="213" fill="#64748b" fontSize="7" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">OF THEM IN ERROR</text>
  <text x="240" y="248" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">WHAT THE FIGURES SAY</text>
  <circle cx="250" cy="273.5" r="3.5" fill="#fb923c"/>
  <text x="262" y="277" fill="#64748b" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ENTERPRISE SERVER</text>
  <text x="410" y="277" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">2 zombie process(es) on ENT_PD: to review with the enterprise server's logs.</text>
  <circle cx="250" cy="292.5" r="3.5" fill="#4a9eff"/>
  <text x="262" y="296" fill="#64748b" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">BUSINESS FUNCTIONS (BSFN)</text>
  <text x="410" y="296" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">B4200310: 41 ms on average over 920 calls, against a median of 3 ms for the others.</text>
  <circle cx="250" cy="311.5" r="3.5" fill="#4ade80"/>
  <text x="262" y="315" fill="#64748b" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">INSTANCES</text>
  <text x="410" y="315" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">All instances are running (4).</text>
  <rect x="240" y="333" width="720" height="24" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="348.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">INSTANCE</text>
  <text x="470" y="348.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TYPE</text>
  <text x="670" y="348.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">STATE</text>
  <text x="820" y="348.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">VERSION</text>
  <rect x="240" y="361" width="720" height="22" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="375.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">ENT_PD</text>
  <text x="470" y="375.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">entserver</text>
  <rect x="670" y="364.0" width="51" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="695.5" y="375.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">RUNNING</text>
  <text x="820" y="375.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">9.2.x</text>
  <rect x="240" y="387" width="720" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="401.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">HTML_PD</text>
  <text x="470" y="401.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">webserver</text>
  <rect x="670" y="390.0" width="51" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="695.5" y="401.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">RUNNING</text>
  <text x="820" y="401.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">9.2.x</text>
  <rect x="240" y="413" width="720" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="427.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">AIS_PD</text>
  <text x="470" y="427.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">restserver</text>
  <rect x="670" y="416.0" width="51" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="695.5" y="427.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">RUNNING</text>
  <text x="820" y="427.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">9.2.x</text>
  <rect x="20" y="90" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="105" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Six tabs</text>
  <text x="30" y="118" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a tab says what is to review</text>
  <line x1="200" y1="107.0" x2="240" y2="100" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#npfg-arrow)"/>
  <rect x="20" y="182" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="197" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Six figures</text>
  <text x="30" y="210" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">live from Server Manager</text>
  <line x1="200" y1="199.0" x2="240" y2="200" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#npfg-arrow)"/>
  <rect x="20" y="285" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="300" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">What the figures say</text>
  <text x="30" y="313" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">amber to review, green nothing</text>
  <line x1="200" y1="302.0" x2="250" y2="274" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#npfg-arrow)"/>
  <rect x="1000" y="14" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="29" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Report · Workbook</text>
  <text x="1010" y="42" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">PDF to read, every row in Excel</text>
  <line x1="1000" y1="31.0" x2="845" y2="50" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#npfg-arrow)"/>
  <rect x="1000" y="120" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Batch jobs · Capacity</text>
  <text x="1010" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">read when the tab is opened</text>
  <line x1="1000" y1="137.0" x2="740" y2="150" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#npfg-arrow)"/>
  <rect x="1000" y="379" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="394" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Instances</text>
  <text x="1010" y="407" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">one not running shows amber</text>
  <line x1="1000" y1="396.0" x2="740" y2="399" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#npfg-arrow)"/>
</svg>

---

## The six tabs \{#tabs\}

Each tab says, beside its description, how many of its points are to review. The **Batch jobs (UBE)** and **Capacity** tabs read when they are first opened, and keep their reading while the page stays open.

| Tab | Content |
|---|---|
| **Overview** | Six figures — **instances running**, **server processes**, **zombie processes**, **sessions**, **business function calls**, **of them in error** —, **What the figures say** and the list of **Instances** (instance, type, state, version). |
| **Servers** | The **Web and AIS** nodes — up for, users online, Java heap used against its maximum, with a bar — and the enterprise server **Processes**: waiting requests, open transactions, database connections, threads, memory, users; the busiest first. |
| **Business functions** | Calls, average and longest time, timeouts, system and application errors; the ones in error or the slowest first. |
| **Batch jobs (UBE)** | The jobs JD Edwards ran over 1, 7, 30 or 90 days, how long they ran and waited, per UBE and version — see [Batch jobs (UBE)](#batch). |
| **Capacity** | The size of the servers, the database server, the batch volume and how the figures moved — see [Capacity](#capacity). |
| **INI settings** | An instance's INI, read or compared with another's — for the Administrator only (see [Access](#access)). |

---

## Batch jobs (UBE) \{#batch\}

The tab reads JD Edwards' own job tables in the server map — the job control (F986110) with the execution audit (F986114), which keeps each run's real start and end — on Oracle, SQL Server and Db2, over **1 day**, **7 days**, **30 days** or **90 days** (the period picked is remembered). Nothing has to be collected first: the tables keep their history. The header says where they were read from; without the execution audit, the jobs are counted but their run time and their wait are not known.

<svg viewBox="0 0 1200 482" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="npfb-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="npfb-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="npfb-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="npfb-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="444" rx="14" fill="url(#npfb-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">BATCH JOBS (UBE)</text>
  <text x="960" y="46" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">Read from SVM920: the job control (F986110) and the execution audit (F986114)</text>
  <rect x="240" y="58" width="235" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="266.0" y="73.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">1 day</text>
  <rect x="293" y="59" width="55" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="320.5" y="73.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">7 days</text>
  <line x1="349" y1="63" x2="349" y2="77" stroke="#334155" strokeWidth="1"/>
  <text x="380.5" y="73.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">30 days</text>
  <line x1="412" y1="63" x2="412" y2="77" stroke="#334155" strokeWidth="1"/>
  <text x="443.5" y="73.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">90 days</text>
  <rect x="240.0" y="92" width="115.0" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250.0" y="112" fill="#4a9eff" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">1,214</text>
  <text x="250.0" y="127" fill="#64748b" fontSize="6.8" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">JOBS · 173 A DAY</text>
  <rect x="361.0" y="92" width="115.0" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="371.0" y="112" fill="#f87171" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">3</text>
  <text x="371.0" y="127" fill="#64748b" fontSize="6.8" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">IN ERROR</text>
  <rect x="482.0" y="92" width="115.0" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="492.0" y="112" fill="#c084fc" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">41 h 20</text>
  <text x="492.0" y="127" fill="#64748b" fontSize="6.8" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">RUN TIME IN ALL · 2 MIN AVG</text>
  <rect x="603.0" y="92" width="115.0" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="613.0" y="112" fill="#fb923c" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">3 h 50</text>
  <text x="613.0" y="127" fill="#64748b" fontSize="6.8" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">LONGEST RUN · R42565</text>
  <rect x="724.0" y="92" width="115.0" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="734.0" y="112" fill="#fb923c" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">12 min</text>
  <text x="734.0" y="127" fill="#64748b" fontSize="6.8" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">LONGEST WAIT IN QUEUE</text>
  <rect x="845.0" y="92" width="115.0" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="855.0" y="112" fill="#4ade80" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">1 / 0</text>
  <text x="855.0" y="127" fill="#64748b" fontSize="6.8" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">RUNNING / WAITING NOW</text>
  <circle cx="250" cy="152.5" r="3.5" fill="#fb923c"/>
  <text x="262" y="156" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Queue QBATCH: jobs waited up to 12 min before starting (3 min on average), with at most 1 running concurrently.</text>
  <circle cx="250" cy="170.5" r="3.5" fill="#4a9eff"/>
  <text x="262" y="174" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">38 % of batch run time (15.7 h in total) falls within business hours (Monday–Friday, 08:00–19:00).</text>
  <rect x="240" y="182" width="356.0" height="96" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="198" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">JOBS PER DAY</text>
  <text x="586.0" y="198" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="system-ui, sans-serif">in red: in error</text>
  <rect x="258.6" y="229.2" width="30.7" height="40.8" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="258.6" y="229.2" width="30.7" height="0.0" fill="#f87171" fillOpacity="0.85"/>
  <rect x="306.6" y="225.9" width="30.7" height="44.1" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="306.6" y="225.4" width="30.7" height="0.5" fill="#f87171" fillOpacity="0.85"/>
  <rect x="354.6" y="223.4" width="30.7" height="46.6" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="354.6" y="223.4" width="30.7" height="0.0" fill="#f87171" fillOpacity="0.85"/>
  <rect x="402.6" y="227.0" width="30.7" height="43.0" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="402.6" y="227.0" width="30.7" height="0.0" fill="#f87171" fillOpacity="0.85"/>
  <rect x="450.6" y="218.3" width="30.7" height="51.7" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="450.6" y="218.0" width="30.7" height="0.3" fill="#f87171" fillOpacity="0.85"/>
  <rect x="498.6" y="221.0" width="30.7" height="49.0" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="498.6" y="221.0" width="30.7" height="0.0" fill="#f87171" fillOpacity="0.85"/>
  <rect x="546.6" y="253.7" width="30.7" height="16.3" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="546.6" y="253.7" width="30.7" height="0.0" fill="#f87171" fillOpacity="0.85"/>
  <rect x="604.0" y="182" width="356.0" height="96" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="614.0" y="198" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">WHEN THEY START (HOUR OF THE DAY)</text>
  <rect x="616.5" y="255.1" width="9.0" height="14.9" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="630.5" y="258.9" width="9.0" height="11.1" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="644.5" y="258.9" width="9.0" height="11.1" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="658.5" y="262.6" width="9.0" height="7.4" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="672.5" y="262.6" width="9.0" height="7.4" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="686.5" y="258.9" width="9.0" height="11.1" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="700.5" y="251.4" width="9.0" height="18.6" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="714.5" y="240.3" width="9.0" height="29.7" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="728.5" y="236.6" width="9.0" height="33.4" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="742.5" y="244.0" width="9.0" height="26.0" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="756.5" y="247.7" width="9.0" height="22.3" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="770.5" y="247.7" width="9.0" height="22.3" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="784.5" y="244.0" width="9.0" height="26.0" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="798.5" y="240.3" width="9.0" height="29.7" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="812.5" y="244.0" width="9.0" height="26.0" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="826.5" y="247.7" width="9.0" height="22.3" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="840.5" y="247.7" width="9.0" height="22.3" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="854.5" y="251.4" width="9.0" height="18.6" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="868.5" y="236.6" width="9.0" height="33.4" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="882.5" y="225.4" width="9.0" height="44.6" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="896.5" y="218.0" width="9.0" height="52.0" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="910.5" y="232.9" width="9.0" height="37.1" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="924.5" y="240.3" width="9.0" height="29.7" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="938.5" y="247.7" width="9.0" height="22.3" fill="#4a9eff" fillOpacity="0.85"/>
  <text x="240" y="294" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">PER UBE AND VERSION</text>
  <text x="960" y="294" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">42 UBE/version: the most run time first</text>
  <rect x="240" y="302" width="720" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="316.5" fill="#475569" fontSize="9" fontFamily="system-ui, sans-serif">Find a UBE, a version, a user…</text>
  <rect x="240" y="332" width="720" height="24" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="347.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">UBE</text>
  <text x="330" y="347.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">VERSION</text>
  <text x="420" y="347.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">JOBS</text>
  <text x="496" y="347.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">IN ERROR</text>
  <text x="560" y="347.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">AVERAGE</text>
  <text x="630" y="347.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LONGEST</text>
  <text x="700" y="347.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RUN TIME</text>
  <text x="784" y="347.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LONGEST WAIT</text>
  <text x="894" y="347.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">QUEUE</text>
  <rect x="240" y="360" width="720" height="22" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="374.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">R42565</text>
  <text x="330" y="374.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">XJDE0001</text>
  <text x="420" y="374.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">28</text>
  <text x="496" y="374.5" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">0</text>
  <text x="560" y="374.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">1 h 52</text>
  <text x="630" y="374.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">3 h 50</text>
  <text x="700" y="374.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">52 h</text>
  <text x="784" y="374.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">4 min</text>
  <text x="894" y="374.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">QBATCH</text>
  <rect x="240" y="386" width="720" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="400.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">R09801</text>
  <text x="330" y="400.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">ZJDE0001</text>
  <text x="420" y="400.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">310</text>
  <rect x="496" y="389.0" width="22" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="507.0" y="400.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">2</text>
  <text x="560" y="400.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">1 min</text>
  <text x="630" y="400.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">6 min</text>
  <text x="700" y="400.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">5 h 10</text>
  <text x="784" y="400.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">12 min</text>
  <text x="894" y="400.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">QBATCH</text>
  <rect x="240" y="412" width="720" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="426.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">R03B505</text>
  <text x="330" y="426.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">XJDE0002</text>
  <text x="420" y="426.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">7</text>
  <text x="496" y="426.5" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">0</text>
  <text x="560" y="426.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">38 min</text>
  <text x="630" y="426.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">51 min</text>
  <text x="700" y="426.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">4 h 26</text>
  <text x="784" y="426.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">1 min</text>
  <text x="894" y="426.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">QNIGHT</text>
  <text x="240" y="452" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Below: the longest runs and the longest waits in queue — a job opens on its processing options, data selection, sequencing, SQL —, the queues, the jobs not finished.</text>
  <rect x="20" y="50" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="65" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The period</text>
  <text x="30" y="78" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">1, 7, 30 or 90 days, remembered</text>
  <line x1="200" y1="67.0" x2="240" y2="70" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#npfb-arrow)"/>
  <rect x="20" y="98" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="113" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Six figures</text>
  <text x="30" y="126" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">from JD Edwards' job tables</text>
  <line x1="200" y1="115.0" x2="240" y2="114" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#npfb-arrow)"/>
  <rect x="20" y="212" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="227" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Per day, per hour</text>
  <text x="30" y="240" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">errors in red</text>
  <line x1="200" y1="229.0" x2="240" y2="232" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#npfb-arrow)"/>
  <rect x="1000" y="88" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="103" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Findings</text>
  <text x="1010" y="116" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">errors, queues, slow runs, daytime</text>
  <line x1="1000" y1="105.0" x2="900" y2="152" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#npfb-arrow)"/>
  <rect x="1000" y="288" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="303" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Find</text>
  <text x="1010" y="316" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a UBE, a version, a user</text>
  <line x1="1000" y1="305.0" x2="960" y2="313" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#npfb-arrow)"/>
  <rect x="1000" y="398" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="413" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Per UBE and version</text>
  <text x="1010" y="426" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">errors marked, waits ≥ 5 min</text>
  <line x1="1000" y1="415.0" x2="830" y2="388" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#npfb-arrow)"/>
</svg>

| Block | What it shows |
|---|---|
| **Figures** | The jobs and how many a day, those **in error**, the **run time in all** and on average, the **longest run** and its UBE, the **longest wait in queue** and the average, what is **running / waiting now** and the most jobs that ran at once. |
| **Jobs per day** | One bar per day, the jobs in error in red. |
| **When they start (hour of the day)** | The jobs started in each hour, over the period. |
| **Per UBE and version** | **Jobs**, **In error**, **Average**, **Longest**, **Run time**, **Average wait**, **Longest wait**, **Last run**, **User**, **Queue** — the most run time first; **Find a UBE, a version, a user…** narrows the list. |
| **The longest runs** · **The longest waits in queue** | One line per job: UBE, version, job number, user, queue, **Submitted**, **Started**, **Ran**, **Waited**, **Status**. A wait runs from submitted to started: a queue full, or a server not taking jobs. |
| **Queues** | Per queue: jobs, errors, run time, average and longest wait, and **At once** — the most jobs of the queue that ran at the same moment. |
| **Not finished now** | The jobs waiting, in queue, held or running, and for how long, on the database's clock. |

A click on a job, among the longest runs or waits, opens what it was asked, as JD Edwards keeps it for the recent jobs (F986114A): its **Processing options**, **Data selection**, **Data sequencing**, **Report interconnect** and **Main SELECT**.

JD Edwards writes a job's submission on the server's clock (F986110) and its run in UTC (F986114). The gap is read from the jobs themselves, day by day — a change of summer time moves it —, and the starts and ends are put back on the job table's clock, so that the waits and the hours of the day are right; the tab, the report and the workbook say the shift when there is one.

Its findings: jobs in error (with the most frequent UBE), a queue that makes jobs wait, a run far slower than its UBE's usual, the longest run, the share of the run time on weekdays 08:00–19:00, jobs without an execution audit, and a period holding more jobs than were read.

---

## Capacity \{#capacity\}

The **Capacity** tab draws the platform's capacity as [Platform synthesis](../synthesis.md#capacity) does, with the same blocks: the database server's processors, memory and load, the database size and the batch volume; the servers and their size from [Server sizes](./server-sizes.md); what the JD Edwards servers use now; the batch jobs per day over 30 days; how the figures kept by the *Platform snapshot* job moved.

---

## What the figures say \{#findings\}

Each line names its area and is marked amber (to review), blue (to know) or green (nothing to flag):

- an instance that is not running — a deployment service stopped in Server Manager while the deployment server runs is for information only: the service is needed only to build and deploy JD Edwards packages through orchestrations or to apply ESUs from the web;
- zombie processes on an enterprise server — to review with its logs;
- a kernel with requests waiting, or many transactions open;
- a business function that times out, fails, or is far slower than the others' median;
- a Java heap above 80 % of its maximum, a web server restarted a moment ago;
- the batch jobs' findings of their tab.

An area with nothing to flag says so: *All instances are running (4).*

---

## Report and workbook \{#report\}

**Report (PDF)** has the shape of the [database audit's report](./database-audit.md#report): *About this report*, a summary — what was read, the key figures, the **Priority items** and the **Items to plan and for information** —, then a chapter per subject: **Instances**, **Servers** (web and AIS nodes, enterprise servers and their processes), **Business functions**, **Batch jobs (UBE)** (per UBE and version, the longest runs and waits, the queues, what is not finished) and **Capacity** (the server sizes, the database server, the batch volume, the trends). Each gives its findings, its key figures and the first rows of its tables, the rows a finding names in bold. To fit the page, a UBE and its version share one column, and the columns the reader needs least — the average wait, the last run's date, the start, the application errors — are in the workbook only. The same document is on the **Reports** page as *JD Edwards platform analysis*, with the language, the customer name on the cover and the days of batch jobs read (90 at most).

**Workbook (Excel)** has the same chapters with every row: a summary sheet, then a sheet per chapter, headed and formatted, the rows a finding names marked.

Both cover the batch jobs over the period picked in their tab, in the page's language.

---

## INI settings \{#ini\}

Pick **An instance**, optionally another under **Compared with**, then **Read its INI**. Alone, the INI is listed by section and setting; compared, only the settings that differ are listed, with the value of each instance. **Find a section or a setting…** narrows the list as you type. Server Manager takes a few seconds to answer an INI; the result stays in place when you switch tabs.

---

## Access \{#access\}

The page shows to the roles that hold its menu entry, which gives the functions it reads with. The **INI settings** tab is the **Administrator**'s: reading an instance's INI needs the entry in **Read and change**, and the tab is not shown to anyone else — the **Platform operator** included. It reads Server Manager through the `jde_server_manager` connector for the user: the permissions of the [Server Manager services](./server-manager.md#catalogue) do not apply here. The **Batch jobs (UBE)** tab reads the job tables of the server map (F986110, F986114, F986114A) through the JD Edwards database connection: the account needs to read them. The PDF needs the right to run the application's reports. The **Reader** reads the page and its reports, without the **INI settings** tab (see [Predefined roles](../overview.md#roles)).

---

## Tips & best practices \{#tips\}

- Read the **Overview** tab after a deployment or a restart: an amber line is where to start.
- Compare the INI of two enterprise servers that should be identical: a difference is often the cause of a behaviour seen on one server only.
- The server log files are not read — the console only lists the signed-in user's own logs.
- Read **Batch jobs (UBE)** over 30 days before planning the night: the queues' **At once** and the longest waits say whether a queue limits the jobs or the server does.
- A job far slower than usual: open it among the longest runs — its data selection and processing options often say why.

---

## Related

- [Performance](./performance.md) — the advice drawn from the same figures and the database.
- [Server Manager](./server-manager.md) — the same figures as grids, with filters and exports.
- [JDE Health Check](./jde-servers.md) — the checks kept over time.
- [Database audit](./database-audit.md) — the database, with its own report and workbook.
- [Platform synthesis](../synthesis.md) — the causes of slowness drawn from this analysis and the database audit.
