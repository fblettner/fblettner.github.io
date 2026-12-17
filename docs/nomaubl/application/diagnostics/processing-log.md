---
title: Processing log
description: "Browse the NomaUBL processing log — every START / END / intermediate event recorded during XML, UBL, BIP and FTP processing and by the scheduled jobs. The Steps view pairs them into runs with status and duration; the Flat view lists each event on its own line."
keywords: [NomaUBL, processing log, runtime log, F564237, START, END, runs, steps, scheduled jobs, AUTO, SINGLE, BURST, UBL, processing trace, JD Edwards, SAP, NetSuite, custom ERP]
---

# Processing log

The **Processing log** reads NomaUBL's **runtime log table** (`F564237`). Every run that goes through the platform — XML transformation, UBL generation, validation, BIP extraction, FTP download — writes a stream of events: a `START`, intermediate steps (transformation, conversion, render…), and an `END` with a final outcome. Each run of a [scheduled job](../../sync/scheduled-jobs/overview.md) also writes a start row and an end or error row, with its duration and outcome.

Access: **IT → Diagnostics → Processing log**. The screen opens on the last 7 days. It applies regardless of source system — JD Edwards, SAP, NetSuite or a custom ERP.

---

## At a glance

<svg viewBox="0 0 1200 348" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="dgp-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="dgp-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="dgp-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="dgp-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="292" rx="14" fill="url(#dgp-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Processing log</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Every run with its file, status and steps, or each event on its own line.</text>
  <rect x="240" y="80" width="94" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="94.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Last 7 days ▾</text>
  <rect x="342" y="79" width="222" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="343" y="80" width="78" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="382.0" y="94.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Processing</text>
  <line x1="422" y1="84" x2="422" y2="98" stroke="#334155" strokeWidth="1"/>
  <text x="473.0" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Scheduled jobs</text>
  <line x1="524" y1="84" x2="524" y2="98" stroke="#334155" strokeWidth="1"/>
  <text x="544.0" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">All</text>
  <rect x="576" y="79" width="98" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="577" y="80" width="50" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="602.0" y="94.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Steps</text>
  <line x1="628" y1="84" x2="628" y2="98" stroke="#334155" strokeWidth="1"/>
  <text x="651.0" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Flat</text>
  <text x="240" y="126" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">9 002 runs · OK 8 944 · Error 57 · Partial 1</text>
  <rect x="240" y="138" width="720" height="24" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="153.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">AT</text>
  <text x="342" y="153.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FILE</text>
  <text x="492" y="153.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MODE</text>
  <text x="554" y="153.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TEMPLATE</text>
  <text x="634" y="153.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FLOW</text>
  <text x="722" y="153.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DURATION (S)</text>
  <text x="784" y="153.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">STATUS</text>
  <text x="864" y="153.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">STEPS</text>
  <rect x="240" y="166" width="720" height="24" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="181.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">02/12 09:12</text>
  <text x="342" y="181.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">R42565_8812.xml</text>
  <text x="492" y="181.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">PROCESS</text>
  <text x="554" y="181.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">invoices</text>
  <text x="634" y="181.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">START → END</text>
  <text x="722" y="181.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">3.2</text>
  <rect x="784" y="170.0" width="27" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="797.5" y="181.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">OK</text>
  <text x="864" y="181.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">6</text>
  <rect x="240" y="194" width="720" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="209.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">02/12 09:10</text>
  <text x="342" y="209.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">R42565_8811.xml</text>
  <text x="492" y="209.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">PROCESS</text>
  <text x="554" y="209.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">invoices</text>
  <text x="634" y="209.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">START → UBL</text>
  <text x="722" y="209.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">1.4</text>
  <rect x="784" y="198.0" width="41" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="804.5" y="209.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Error</text>
  <text x="864" y="209.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">3</text>
  <rect x="240" y="222" width="720" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="237.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">02/12 08:58</text>
  <text x="342" y="237.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">credit_0012.pdf</text>
  <text x="492" y="237.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">PROCESS</text>
  <text x="554" y="237.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">credit_notes</text>
  <text x="634" y="237.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">START → END</text>
  <text x="722" y="237.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">4.0</text>
  <rect x="784" y="226.0" width="27" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="797.5" y="237.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">OK</text>
  <text x="864" y="237.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">6</text>
  <rect x="240" y="250" width="720" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="265.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">02/12 08:40</text>
  <text x="342" y="265.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">R42565_8810.xml</text>
  <text x="492" y="265.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">PROCESS</text>
  <text x="554" y="265.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">invoices</text>
  <text x="634" y="265.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">START → SEND</text>
  <text x="722" y="265.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">2.7</text>
  <rect x="784" y="254.0" width="51" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="809.5" y="265.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Partial</text>
  <text x="864" y="265.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">5</text>
  <text x="240" y="296" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">Rows per page 50 · 1–50 of 9 002 — each run opens with its steps</text>
  <rect x="20" y="74" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="89" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Period and runs</text>
  <text x="30" y="102" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">processing, jobs or all</text>
  <line x1="200" y1="91.0" x2="240" y2="91" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgp-arrow)"/>
  <rect x="20" y="190" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="205" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">One row per run</text>
  <text x="30" y="218" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">file, mode, template, flow</text>
  <line x1="200" y1="207.0" x2="240" y2="182" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgp-arrow)"/>
  <rect x="1000" y="74" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="89" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Two views</text>
  <text x="1010" y="102" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">steps, or each event</text>
  <line x1="1000" y1="91.0" x2="676" y2="91" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgp-arrow)"/>
  <rect x="1000" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Status of the run</text>
  <text x="1010" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">OK · Error · Partial</text>
  <line x1="1000" y1="177.0" x2="960" y2="176" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgp-arrow)"/>
  <rect x="1000" y="260" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="275" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Paged by NomaUBL</text>
  <text x="1010" y="288" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">every run can be reached</text>
  <line x1="1000" y1="277.0" x2="620" y2="292" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgp-arrow)"/>
</svg>

---

## Where the events come from

Every NomaUBL processing path writes its trace into `F564237` through the same logger: the **file** being processed, the **mode** (`AUTO`, `SINGLE`, `BURST`, `UBL`, `PROCESS`), the source **template**, the current **step** (`START`, `END`, or a method name such as `TRANSFORM_XSL`, `CONVERT_RTF`, `RUN_TASKS`), the **message** and the **timestamp**.

<svg viewBox="0 0 1000 160" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="plog-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#4a9eff"/></marker>
    <linearGradient id="plog-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.18"/><stop offset="100%" stopColor="#4a9eff" stopOpacity="0.04"/></linearGradient>
    <linearGradient id="plog-g-blue-strong" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.28"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.08"/></linearGradient>
    <linearGradient id="plog-g-slate" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#94a3b8" stopOpacity="0.14"/><stop offset="100%" stopColor="#64748b" stopOpacity="0.04"/></linearGradient>
  </defs>
  <rect x="20" y="40" width="220" height="80" rx="12" fill="url(#plog-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="130" y="70" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">📥 Processing entry</text>
  <text x="130" y="92" fill="currentColor" fontSize="11" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">XML · UBL · BIP · FTP</text>
  <rect x="275" y="40" width="240" height="80" rx="12" fill="url(#plog-g-blue)" stroke="#4a9eff" strokeWidth="1.5"/>
  <text x="395" y="70" fill="#4a9eff" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">⚙️ NomaUBL pipeline</text>
  <text x="395" y="92" fill="currentColor" fontSize="11" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">transform · render · validate · send</text>
  <rect x="555" y="40" width="200" height="80" rx="12" fill="url(#plog-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="655" y="70" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="ui-monospace, monospace">📜 F564237</text>
  <text x="655" y="92" fill="currentColor" fontSize="11" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">runtime event stream</text>
  <rect x="795" y="40" width="185" height="80" rx="12" fill="url(#plog-g-blue-strong)" stroke="#4a9eff" strokeWidth="2"/>
  <text x="887" y="70" fill="#4a9eff" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">📊 Processing log</text>
  <text x="887" y="92" fill="currentColor" fontSize="11" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.85">steps &amp; flat views</text>
  <line x1="240" y1="80" x2="275" y2="80" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#plog-arrow)"/>
  <line x1="515" y1="80" x2="555" y2="80" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#plog-arrow)"/>
  <text x="535" y="73" fontSize="9" fill="#4a9eff" textAnchor="middle" fontFamily="ui-monospace, monospace" fontWeight="700">events</text>
  <line x1="755" y1="80" x2="795" y2="80" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#plog-arrow)"/>
</svg>

The log is **append-only** — events are written by the pipeline and never modified. The screen only reads.

---

## Two views, one dataset

| View | When to use |
|---|---|
| **Steps** *(default)* | Day-to-day monitoring. Each run is one row with its status (*OK*, *Error*, *Partial*), duration, message and number of steps; it opens with every step. |
| **Flat** | Detailed analysis when pairing would hide useful context — the order of events during a hung run, a stray warning between two unrelated runs. One row per event. |

**Runs**, at the top, keeps **Processing** *(default)* — the file processing —, **Scheduled jobs** — the runs of the scheduled jobs (status and import polls, retention, digests…) — or **All**. A job's run opened from [Failures](./failures.md) lands on *Scheduled jobs*. The grid has its search, advanced filters, views, group, columns and export; the file is searched within its name.

---

## Steps view — one row per run \{#steps\}

Above the grid, the count of runs of the period and their split — *OK*, *Error*, *Partial*.

| Column | Description |
|---|---|
| **At** | `END` time when known, otherwise `START` or the first step. |
| **File** | The file or job key being processed (typically `DOC_DCT_KCO`). |
| **Mode** | `SINGLE`, `BURST`, `UBL`, `PROCESS`… |
| **Template** | The source template that drove the run (e.g. `invoices`, `credit_notes`). |
| **Flow** | The START / END pairing — `START → END` for a complete run, `START → ?` when no END is found, `? → END` when an END has no START. |
| **Duration (s)** | `END − START`. Empty when one of the bounds is missing. |
| **Status** | **OK** — START and END present, no error in the message or any step. **Error** — the END message, or any step, says `ERROR`, `FAIL`, `EXCEPTION` or `FATAL`. **Partial** — the START or the END is missing. |
| **Message** | The end-of-run message, or the last step's message when the END is missing. |
| **Steps** | Number of intermediate steps. |

A row opens the **Run** form: its fields, then **Steps of the run** — every event tied to the run in chronological order, each with its method (`TRANSFORM_XSL`, `CONVERT_RTF`, `RUN_TASKS`, `VALIDATE_UBL_ERROR`…) and message. The headline tells *what* happened, the steps tell *where* in the pipeline.

---

## Flat view — one row per event \{#flat\}

**Flat** lists the underlying events: **At**, **File**, **Mode**, **Template**, **Step** (`START`, `END` or the method) and **Message**. The list is read a page at a time and sorted by NomaUBL on the whole period — see [Paged by NomaUBL](./overview.md#diagnostics-paging). *Export* writes the current view to a file.

---

## How runs are reconstructed

The events of the period are walked in **ascending** time order, using `file | mode | template` as the **run key**:

| Event | Effect |
|---|---|
| `START` on a key with no open run | Opens a new run. |
| `START` on a key that already has an open run | Closes the previous run as **Partial** and opens a fresh one. |
| `END` on a key with an open run | Closes the run, computes the duration, sets the status (OK or Error depending on the END message and the steps). |
| `END` on a key with no open run | Gives a **Partial** run with no START. |
| Any other method | Attaches as a step of the open run — or of a run waiting for its START; an error in the method or message marks the run in error. |

Runs that never see an `END` within the period are **Partial**. The detection is intentionally broad — any method or message containing `ERROR`, `FAIL`, `EXCEPTION` or `FATAL` (case-insensitive) marks the run in error, even if the formal `END` message is benign.

---

## Access

The e-invoicing reader, operator and administrator roles, and the developer role, read the processing log. See [Roles](../../configuration/security/roles.md).

---

## Tips & best practices

- **Stay on Steps for daily monitoring.** A scan of the *Status* column tells, at a glance, what failed and what completed cleanly. Keep *Flat* for detailed queries.
- **Partial at the edge of a period is usually a period artefact.** A run whose START is on day 1 and END on day 2 looks partial on either day alone — widen the period before assuming a real failure.
- **Filter by mode to focus a triage session.** During an incident on the BIP path, keeping `BURST` cuts out the noise of unrelated `SINGLE` runs.
- **Open the run before quoting it.** The headline says *what* failed; the steps say *where* (transform, convert, validate, send). Include the failing step in any incident report.
- **Ask the assistant from the row** when a step's message is unclear: the question names the run's file and message.
