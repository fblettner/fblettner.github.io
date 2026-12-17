---
title: IT dashboard
description: "The NomaUBL IT dashboard: health cards (application, database, disk, memory, scheduler), the four recovery cards (send failed, waiting for review, to reprocess, to reprocess in full) with their bulk actions followed in a window, the error and retry rates, the configuration check, processing over 14 days, what runs right now (processes with Stop, live events, scheduler with pause the pollers, sessions), recent errors, system, folders and database tables — read again every 30 seconds."
keywords: [NomaUBL, IT dashboard, tech dashboard, health, memory, garbage collector, database ping, disk, scheduler, pause the pollers, recompute, send failed, resend all, reprocess all, error rate, retry rate, configuration check, documents processed per day, processing time, running processes, live processing events, active sessions, recent errors, JD Edwards, SAP, NetSuite, custom ERP]
---

# IT dashboard

The **IT dashboard** is the IT team's view of NomaUBL. It reads top-down like a checklist: **is everything up?** (five health cards), **what is there to do?** (four recovery cards with their bulk action), **how is processing going?** (error and retry rates, the configuration check, 14 days of processing), **what is running right now?** and the **recent errors**, then the system, the folders and the database tables. It complements [Operations](./dashboard.md), which follows the invoices rather than the server, and applies whatever the source system — JD Edwards, SAP, NetSuite or a custom ERP.

Access: **IT → IT dashboard**. The dashboard has no period: it reads itself again **every 30 seconds** while *Live (every 30 s)* is ticked.

---

## At a glance

<svg viewBox="0 0 1200 404" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nitd-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nitd-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nitd-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nitd-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="370" rx="14" fill="url(#nitd-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">IT dashboard</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Operational health, what IT has to do, processing and what runs right now.</text>
  <rect x="460" y="80" width="67" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="493.5" y="94.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Recompute</text>
  <rect x="533" y="80" width="47" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="556.5" y="94.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Excel</text>
  <rect x="586" y="80" width="37" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="604.5" y="94.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">PDF</text>
  <rect x="633" y="86" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M635.5,91.5 L637.8,93.8 L641.8,89" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="650" y="95" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Live (every 30 s)</text>
  <rect x="240" y="114" width="140" height="62" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="114" width="3" height="62" rx="1.5" fill="#4ade80"/>
  <text x="252" y="130" fill="#64748b" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">APPLICATION</text>
  <text x="252" y="150" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">2026.12.16.1</text>
  <text x="252" y="166" fill="#94a3b8" fontSize="7.8" fontFamily="system-ui, sans-serif">up for 3 h 45 min</text>
  <rect x="385" y="114" width="140" height="62" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="385" y="114" width="3" height="62" rx="1.5" fill="#4ade80"/>
  <text x="397" y="130" fill="#64748b" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DATABASE</text>
  <text x="397" y="150" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">9 ms</text>
  <text x="397" y="166" fill="#94a3b8" fontSize="7.8" fontFamily="system-ui, sans-serif">PostgreSQL</text>
  <rect x="530" y="114" width="140" height="62" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="530" y="114" width="3" height="62" rx="1.5" fill="#4ade80"/>
  <text x="542" y="130" fill="#64748b" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DISK</text>
  <text x="542" y="150" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">77 % free</text>
  <text x="542" y="166" fill="#94a3b8" fontSize="7.8" fontFamily="system-ui, sans-serif">App home</text>
  <rect x="675" y="114" width="140" height="62" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="675" y="114" width="3" height="62" rx="1.5" fill="#4ade80"/>
  <text x="687" y="130" fill="#64748b" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MEMORY</text>
  <text x="687" y="150" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">2 %</text>
  <text x="687" y="166" fill="#94a3b8" fontSize="7.8" fontFamily="system-ui, sans-serif">GC: 56 runs, 0.1 s paused</text>
  <rect x="820" y="114" width="140" height="62" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="820" y="114" width="3" height="62" rx="1.5" fill="#4ade80"/>
  <text x="832" y="130" fill="#64748b" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SCHEDULER</text>
  <text x="832" y="150" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Running</text>
  <text x="832" y="166" fill="#94a3b8" fontSize="7.8" fontFamily="system-ui, sans-serif">5 active of 7</text>
  <rect x="240" y="188" width="175" height="74" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="188" width="3" height="74" rx="1.5" fill="#f87171"/>
  <text x="252" y="204" fill="#64748b" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SEND FAILED (9904)</text>
  <text x="252" y="226" fill="#e2e8f0" fontSize="15" fontWeight="700" fontFamily="system-ui, sans-serif">3</text>
  <rect x="252" y="236" width="77" height="18" rx="5" fill="url(#nitd-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="290.5" y="248.5" fill="#e2e8f0" fontSize="8.2" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Resend all 3</text>
  <rect x="421" y="188" width="175" height="74" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="421" y="188" width="3" height="74" rx="1.5" fill="#94a3b8"/>
  <text x="433" y="204" fill="#64748b" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">WAITING FOR REVIEW</text>
  <text x="433" y="226" fill="#e2e8f0" fontSize="15" fontWeight="700" fontFamily="system-ui, sans-serif">0</text>
  <rect x="602" y="188" width="175" height="74" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="602" y="188" width="3" height="74" rx="1.5" fill="#fb923c"/>
  <text x="614" y="204" fill="#64748b" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TO REPROCESS</text>
  <text x="614" y="226" fill="#e2e8f0" fontSize="15" fontWeight="700" fontFamily="system-ui, sans-serif">4</text>
  <rect x="614" y="236" width="90" height="18" rx="5" fill="url(#nitd-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="659.0" y="248.5" fill="#e2e8f0" fontSize="8.2" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Reprocess all 4</text>
  <rect x="783" y="188" width="175" height="74" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="783" y="188" width="3" height="74" rx="1.5" fill="#94a3b8"/>
  <text x="795" y="204" fill="#64748b" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TO REPROCESS IN FULL</text>
  <text x="795" y="226" fill="#e2e8f0" fontSize="15" fontWeight="700" fontFamily="system-ui, sans-serif">0</text>
  <rect x="795" y="236" width="100" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="845.0" y="248.5" fill="#94a3b8" fontSize="8.2" textAnchor="middle" fontFamily="system-ui, sans-serif">Open the invoices</text>
  <rect x="240" y="274" width="234" height="62" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="274" width="3" height="62" rx="1.5" fill="#4ade80"/>
  <text x="252" y="290" fill="#64748b" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ERROR RATE · 14 DAYS</text>
  <text x="252" y="310" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">2</text>
  <text x="252" y="326" fill="#94a3b8" fontSize="7.8" fontFamily="system-ui, sans-serif">today · 64 in 14 days · 4.6 a day</text>
  <rect x="480" y="274" width="234" height="62" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="480" y="274" width="3" height="62" rx="1.5" fill="#fb923c"/>
  <text x="492" y="290" fill="#64748b" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RETRY RATE · 14 DAYS</text>
  <text x="492" y="310" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">4 %</text>
  <text x="492" y="326" fill="#94a3b8" fontSize="7.8" fontFamily="system-ui, sans-serif">orange from 3 %, red from 10 %</text>
  <rect x="720" y="274" width="234" height="62" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="720" y="274" width="3" height="62" rx="1.5" fill="#4ade80"/>
  <text x="732" y="290" fill="#64748b" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CONFIGURATION</text>
  <text x="732" y="310" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">No issue</text>
  <text x="732" y="326" fill="#94a3b8" fontSize="7.8" fontFamily="system-ui, sans-serif">0 error · 0 warning</text>
  <text x="240" y="360" fill="#94a3b8" fontSize="8.6" fontFamily="system-ui, sans-serif">Then: documents processed per day · processing time per template · processing in progress (Stop) · live processing events</text>
  <text x="240" y="376" fill="#94a3b8" fontSize="8.6" fontFamily="system-ui, sans-serif">scheduler · active sessions · recent errors · system · configuration check · folders · database tables</text>
  <rect x="20" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Recompute</text>
  <text x="30" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">NomaUBL counts its figures again</text>
  <line x1="200" y1="97.0" x2="460" y2="91" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nitd-arrow)"/>
  <rect x="20" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Health tiles</text>
  <text x="30" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">coloured by their state</text>
  <line x1="200" y1="157.0" x2="240" y2="150" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nitd-arrow)"/>
  <rect x="20" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A recovery</text>
  <text x="30" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">confirmed, then followed</text>
  <line x1="200" y1="247.0" x2="260" y2="245" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nitd-arrow)"/>
  <rect x="20" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Error rate</text>
  <text x="30" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">today against 13 days</text>
  <line x1="200" y1="317.0" x2="250" y2="310" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nitd-arrow)"/>
  <rect x="1000" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Live</text>
  <text x="1010" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">read again every 30 s</text>
  <line x1="1000" y1="97.0" x2="904" y2="91" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nitd-arrow)"/>
  <rect x="1000" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Scheduler</text>
  <text x="1010" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">pause the pollers, jobs</text>
  <line x1="1000" y1="157.0" x2="940" y2="150" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nitd-arrow)"/>
  <rect x="1000" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Open the invoices</text>
  <text x="1010" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the list on their status</text>
  <line x1="1000" y1="247.0" x2="955" y2="245" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nitd-arrow)"/>
</svg>

---

## The dashboard's bar \{#bar\}

| Control | What it does |
|---|---|
| **Recompute** | Has NomaUBL count again the figures it keeps a while — the documents processed per day; a notice says when they were counted. The 30-second reading goes on. |
| **Excel**, **PDF** | Export the dashboard as it is shown. |
| **Live (every 30 s)** | Reads every card again every 30 seconds; unticked, the cards stay as read. |

---

## Health \{#health\}

Five cards, each coloured by its state:

| Card | Shows |
|---|---|
| **Application** | The release and `up for …`. |
| **Database** | The ping in ms, the database and its schema. |
| **Disk** | `… % free` on NomaUBL's home and its size. |
| **Memory** | Memory use in %, `used / max MB` and the garbage collector's figures (*GC: 62 runs, 0.3 s paused (5 ms avg)*). |
| **Scheduler** | *Running*, how many of NomaUBL's jobs are active (*5 active of 7*: the platform import, the status retrieval, the e-reporting cycle, the e-reporting acknowledgements, the payments received, the status acknowledgements and each collect), the quiet window (*(now)* while it lasts) and the next job with its time. |

The **Scheduler** card carries three buttons:

- **Pause the pollers** holds the platform import and the status retrieval — those switched on — until NomaUBL restarts, their settings unchanged, so a restart always resumes them; **Resume the pollers** lifts it. During the [daily quiet window](../configuration/system/global.md), both pollers skip their runs by themselves.
- **Scheduled jobs** opens [the list of NomaUBL's jobs](../sync/scheduled-jobs/overview.md), where each one is run, paused and edited.

---

## Recoveries \{#recoveries\}

Four cards count the invoices waiting for an IT action. Each offers its bulk action only when it has something to take, with the count in its button.

### Send failed (9904) \{#send-failed\}

The invoices stuck in *Send failed*, waiting to be sent again to the platform. **Resend all (n)** sends every one of them to the [Plateforme Agréée](../configuration/system/einvoicing.md) again; each invoice goes through the [resend rules](./invoices.md). NomaUBL throttles the sends as its global settings say — *Parallel workers* (4) and *Delay per worker (ms)* (100) — so the platform stays within its rate budget. The scheduled equivalent is the [Auto-Retry](../sync/scheduled-jobs/auto-retry.md) job, through the same resend.

### Waiting for review \{#waiting-for-review\}

The invoices **held before sending** — those whose document type carries the `W` (*Waiting*) send flag on the [Document Types](../configuration/system/document-types.md) page: generated and validated, deliberately not transmitted so that someone checks them first. **Send all (n)** releases every held invoice to the platform. An invoice created or validated but not sent for another reason is left as it is.

### To reprocess \{#to-reprocess\}

The invoices the platform **deposited but did not transmit** (status 200, reason `NON_TRANSMISE`), on a template with **Allow reprocess** on. **Reprocess all (n)** regenerates each one from its archived source — readable PDF / XML and UBL file — without sending: the status is kept, a *Retraitement* line is added to the history — see [Documents → Allow reprocess](../management/documents.md).

### To reprocess in full \{#to-reprocess-full\}

The **validation-failed** invoices (`9905`) on a template with **Allow full reprocess** on. Once the data was corrected at the source, **Reprocess all (n)** reprocesses each one **in full** from its archived source: the enrichment is queried again, the UBL regenerated, validated and sent to the platform when the template and document type say so. The status history is kept and a reprocess marker opens a new cycle.

Both reprocess actions run **one batch per template**, in the background: the **Max threads** global setting bounds the parallelism, and an invoice is never processed twice.

### Confirmed, then followed \{#shared-progress-window\}

Each recovery button first asks for a confirmation that states the count, then a window **follows NomaUBL's job** as it goes: processed, succeeded, failed.

| Button | What it does |
|---|---|
| **Cancel** | Stops a resend before its next invoice; the invoices already sent stay sent. |
| **Run in background** | Closes the window while the job goes on; the card shows it is running, and the user is told when it ends. |

**Open the invoices**, on *Send failed*, *To reprocess* and *To reprocess in full*, opens the [E-Invoicing](./invoices.md) list on their status (9904, 200, 9905).

---

## Rates and configuration

| Card | Shows |
|---|---|
| **Error rate · 14 days** | Today's validation errors, coloured against the 13 days before: red more than 20 % above their daily average, orange within 20 %, green more than 20 % below; under it, the total over 14 days and the daily average. |
| **Retry rate · 14 days** | The retries (9904 / 9907) for the invoices sent: orange from 3 %, red from 10 %. |
| **Configuration** | The number of errors and warnings of NomaUBL's configuration check, detailed further down. |

---

## Processing

| Card | Shows |
|---|---|
| **Documents processed per day** | The last 14 days, as stacked bars: *Processed* and *Technical error*. NomaUBL keeps these counts a while: **Recompute** counts them again. |
| **Processing time per template** | Per template: the runs, the average and the longest time in seconds. |

---

## Right now \{#right-now\}

### Processing in progress \{#running-processes\}

The processing JVMs running on NomaUBL's server, each with its mode, its process id, its last line and how long it has run; a JVM left by a previous instance, a cron or a manual run is marked *detached* (*output not captured*). **Stop**, confirmed first, ends the process and its own sub-processes only: the invoices in progress stay in their state and the input files stay in place. Nothing is stopped when the server restarts, so a batch can run through an upgrade.

### Live processing events

NomaUBL's latest processing events, newest first, **read every 5 seconds**: the mode, the method (`JOB START`, `JOB END`…) and the template, then the message and the time. A line whose message holds an error is shown in red. The full history is on the [Processing log](./diagnostics/processing-log.md).

### Scheduler

Every job NomaUBL runs by itself — *PA import poll*, *PA status retrieve*, *E-reporting cycle*, *E-Reporting acknowledgements*, *Payments received (212)*, *Status acknowledgements (CDAR)*, *Received invoices*, *Retention*, *Usage report* — then each collect and each digest. Each line gives its interval or its daily time, its last run (*never run yet*), its next run, and its state: *ON*, *OFF* or *PAUSED*, in red when its last run failed, with the error.

### Active sessions

The number of users signed in to NomaUBL, with their names — or *Authentication is off in NomaUBL*.

---

## Recent errors

NomaUBL's latest errors: the rule or the source, the invoice when it names one, the message and the time. Each line leads to its place: the invoice it names; the [processing log](./diagnostics/processing-log.md) for a runtime error; otherwise the [integration events](./diagnostics/integration-errors.md) of its document or its rule.

---

## System, configuration check, folders, tables \{#technical-details\}

| Card | Shows |
|---|---|
| **System** | The release and its build date, the AFNOR profile, Java, the operating system, how long NomaUBL has been up, memory, CPU cores, threads, the database, its schema and its ping. |
| **Configuration check** | Each issue found, by key, with its message and its level (error or warning): the platform connector (address, authentication, the `import` endpoint), the e-directory, e-reporting, and the platform status codes received but missing from the [status catalogue](../configuration/system/statuses.md). |
| **Folders** | NomaUBL's folders (home, processing, input, outputs, archive, errors): the path, the free and total space, the number of files. |
| **Database tables** | Each NomaUBL table with its row count — useful to spot unexpected growth. |

---

## Access

The dashboard is given to the *E-invoicing administrator* role and to *Reader, every application* (which reads it without acting) — see [Roles](../configuration/security/roles.md). The recoveries, **Pause the pollers** and **Stop** act through NomaUBL as the signed-in user: the user's NomaUBL role must allow them. A button whose functions the user does not hold is not shown — a reader sees the cards without any of their buttons.

---

## Tips & best practices

- **Watch memory, the database ping and the disk.** The three early-warning signals — memory drift before an out-of-memory error, database latency before a stall, the archive volume before the disk fills.
- **Keep *Live processing events* open during a release window or a batch import.** Jobs starting and ending show in real time, errors in red.
- **The configuration check should read no issue.** A count above zero after a deployment is the fastest path to "what changed".
- **Let a long recovery run in background.** Its card says it is running, and the user is told when it ends.
- **Pause the pollers for a platform maintenance**, rather than switching the jobs off: their settings stay, and a restart resumes them.
