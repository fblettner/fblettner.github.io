---
title: Dashboards and Data Explorer in Liberty
description: "NomaUBL's dashboards in Liberty — Billing overview, Operations, Statistics and the IT dashboard with its recoveries — and the Data Explorer that analyses NomaUBL's invoices beside JD Edwards' address book, receivables and payables. What differs from NomaUBL's own pages."
keywords: [NomaUBL, Liberty, dashboards, billing overview, operations, statistics, IT dashboard, recoveries, scheduler, pause the pollers, recompute, error rate, retry rate, resend all, reprocess all, Data Explorer, JD Edwards, receivables, payables, SAP, NetSuite, custom ERP]
---

# Dashboards and Data Explorer in Liberty

The four dashboards of NomaUBL are under **Daily** (*Billing overview*, *Operations*, *Statistics*) and **IT** (*IT dashboard*). They show NomaUBL's own figures — the same formulas and wording as NomaUBL's pages — drawn as Liberty dashboards. The **Data Explorer**, also under *Daily*, is Liberty's own: it analyses NomaUBL's tables beside JD Edwards' data.

What each figure means is documented on the NomaUBL pages linked below; this page says what Liberty does differently.

---

## At a glance

<svg viewBox="0 0 1200 410" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nld-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nld-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nld-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nld-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="376" rx="14" fill="url(#nld-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Billing overview</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Invoices of the period in amounts — every figure opens its invoices.</text>
  <text x="240" y="90" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PERIOD</text>
  <rect x="240" y="96" width="170" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="110.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Dec 1 – 31 · Issue date ▾</text>
  <text x="422" y="90" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DIRECTION</text>
  <rect x="422" y="95" width="118" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="423" y="96" width="47" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="446.5" y="110.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Sales</text>
  <line x1="471" y1="100" x2="471" y2="114" stroke="#334155" strokeWidth="1"/>
  <text x="505.5" y="110.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Purchases</text>
  <text x="572" y="90" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">REVIEWED ERRORS</text>
  <rect x="572" y="95" width="123" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="573" y="96" width="62" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="604.0" y="110.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Left out</text>
  <line x1="636" y1="100" x2="636" y2="114" stroke="#334155" strokeWidth="1"/>
  <text x="665.5" y="110.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Counted</text>
  <rect x="740" y="96" width="47" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="763.5" y="110.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Excel</text>
  <rect x="793" y="96" width="37" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="811.5" y="110.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">PDF</text>
  <rect x="836" y="96" width="27" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="849.5" y="110.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">↻</text>
  <text x="960" y="111" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">Updated at 09:30</text>
  <rect x="240.0" y="128" width="172.5" height="74" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252.0" y="146" fill="#64748b" fontSize="8.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NET AMOUNT EXCL. VAT</text>
  <text x="252.0" y="172" fill="#e2e8f0" fontSize="17" fontWeight="700" fontFamily="system-ui, sans-serif">€ 248 310</text>
  <text x="400.5" y="172" fill="#4ade80" fontSize="9.5" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">▲ 6 %</text>
  <text x="252.0" y="192" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">previous: …</text>
  <rect x="422.5" y="128" width="172.5" height="74" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="434.5" y="146" fill="#64748b" fontSize="8.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">VAT</text>
  <text x="434.5" y="172" fill="#e2e8f0" fontSize="17" fontWeight="700" fontFamily="system-ui, sans-serif">€ 49 662</text>
  <text x="583.0" y="172" fill="#4ade80" fontSize="9.5" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">▲ 6 %</text>
  <text x="434.5" y="192" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">previous: …</text>
  <rect x="605.0" y="128" width="172.5" height="74" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="617.0" y="146" fill="#64748b" fontSize="8.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">INVOICES AND CREDIT NOTES</text>
  <text x="617.0" y="172" fill="#e2e8f0" fontSize="17" fontWeight="700" fontFamily="system-ui, sans-serif">412</text>
  <text x="765.5" y="172" fill="#f87171" fontSize="9.5" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">▼ 3 %</text>
  <text x="617.0" y="192" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">previous: …</text>
  <rect x="787.5" y="128" width="172.5" height="74" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="799.5" y="146" fill="#64748b" fontSize="8.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TRANSMISSION RATE</text>
  <text x="799.5" y="172" fill="#e2e8f0" fontSize="17" fontWeight="700" fontFamily="system-ui, sans-serif">97 %</text>
  <text x="948.0" y="172" fill="#4ade80" fontSize="9.5" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">+1 pt</text>
  <text x="799.5" y="192" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">previous: …</text>
  <rect x="240" y="214" width="430" height="166" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="232" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Amount excl. VAT per month</text>
  <rect x="266.0" y="302.6" width="42.7" height="47.4" fill="#4ade80" fillOpacity="0.85"/>
  <rect x="266.0" y="283.6" width="42.7" height="19.0" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="266.0" y="276.0" width="42.7" height="7.6" fill="#fb923c" fillOpacity="0.85"/>
  <rect x="266.0" y="274.1" width="42.7" height="1.9" fill="#f87171" fillOpacity="0.85"/>
  <text x="287.3333333333333" y="361" fill="#64748b" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">07</text>
  <rect x="332.7" y="293.1" width="42.7" height="56.9" fill="#4ade80" fillOpacity="0.85"/>
  <rect x="332.7" y="276.0" width="42.7" height="17.1" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="332.7" y="270.3" width="42.7" height="5.7" fill="#fb923c" fillOpacity="0.85"/>
  <rect x="332.7" y="266.5" width="42.7" height="3.8" fill="#f87171" fillOpacity="0.85"/>
  <text x="354.0" y="361" fill="#64748b" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">08</text>
  <rect x="399.3" y="283.6" width="42.7" height="66.4" fill="#4ade80" fillOpacity="0.85"/>
  <rect x="399.3" y="272.2" width="42.7" height="11.4" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="399.3" y="262.7" width="42.7" height="9.5" fill="#fb923c" fillOpacity="0.85"/>
  <rect x="399.3" y="259.9" width="42.7" height="2.8" fill="#f87171" fillOpacity="0.85"/>
  <text x="420.6666666666667" y="361" fill="#64748b" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">09</text>
  <rect x="466.0" y="297.8" width="42.7" height="52.2" fill="#4ade80" fillOpacity="0.85"/>
  <rect x="466.0" y="269.4" width="42.7" height="28.5" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="466.0" y="264.6" width="42.7" height="4.7" fill="#fb923c" fillOpacity="0.85"/>
  <rect x="466.0" y="262.7" width="42.7" height="1.9" fill="#f87171" fillOpacity="0.85"/>
  <text x="487.3333333333333" y="361" fill="#64748b" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">10</text>
  <rect x="532.7" y="274.1" width="42.7" height="75.9" fill="#4ade80" fillOpacity="0.85"/>
  <rect x="532.7" y="264.6" width="42.7" height="9.5" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="532.7" y="258.9" width="42.7" height="5.7" fill="#fb923c" fillOpacity="0.85"/>
  <rect x="532.7" y="258.0" width="42.7" height="0.9" fill="#f87171" fillOpacity="0.85"/>
  <text x="554.0000000000001" y="361" fill="#64748b" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">11</text>
  <rect x="599.3" y="312.1" width="42.7" height="37.9" fill="#4ade80" fillOpacity="0.85"/>
  <rect x="599.3" y="278.9" width="42.7" height="33.2" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="599.3" y="267.5" width="42.7" height="11.4" fill="#fb923c" fillOpacity="0.85"/>
  <rect x="599.3" y="261.8" width="42.7" height="5.7" fill="#f87171" fillOpacity="0.85"/>
  <text x="620.6666666666667" y="361" fill="#64748b" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">12</text>
  <rect x="682" y="214" width="278" height="166" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="694" y="232" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">What needs a decision</text>
  <circle cx="700" cy="254" r="3.5" fill="#4a9eff"/>
  <text x="710" y="258" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Refused</text>
  <text x="710" y="271" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">Decision to take with the customer</text>
  <text x="948" y="258" fill="#cbd5e1" fontSize="9.5" textAnchor="end" fontFamily="system-ui, sans-serif">€ 12 410</text>
  <circle cx="700" cy="292" r="3.5" fill="#4a9eff"/>
  <text x="710" y="296" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Disputed</text>
  <text x="710" y="309" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">Decision to take with the customer</text>
  <text x="948" y="296" fill="#cbd5e1" fontSize="9.5" textAnchor="end" fontFamily="system-ui, sans-serif">€ 8 205</text>
  <circle cx="700" cy="330" r="3.5" fill="#4a9eff"/>
  <text x="710" y="334" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Rejected</text>
  <text x="710" y="347" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">Decision to take with the customer</text>
  <text x="948" y="334" fill="#cbd5e1" fontSize="9.5" textAnchor="end" fontFamily="system-ui, sans-serif">€ 3 120</text>
  <rect x="20" y="82" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="97" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Period and its date</text>
  <text x="30" y="110" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">issue, update or archive</text>
  <line x1="200" y1="99.0" x2="240" y2="106" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nld-arrow)"/>
  <rect x="20" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Compared</text>
  <text x="30" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">with the previous period</text>
  <line x1="200" y1="167.0" x2="380" y2="186" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nld-arrow)"/>
  <rect x="20" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A bar opens</text>
  <text x="30" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the invoices of its month</text>
  <line x1="200" y1="307.0" x2="340" y2="310" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nld-arrow)"/>
  <rect x="1000" y="110" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="125" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Exports</text>
  <text x="1010" y="138" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Excel, PDF, refresh</text>
  <line x1="1000" y1="127.0" x2="882" y2="118" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nld-arrow)"/>
  <rect x="1000" y="50" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="65" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Direction · reviewed</text>
  <text x="1010" y="78" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">for every card</text>
  <line x1="1000" y1="67.0" x2="720" y2="95" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nld-arrow)"/>
  <rect x="1000" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A line opens</text>
  <text x="1010" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the invoices of its status</text>
  <line x1="1000" y1="307.0" x2="960" y2="300" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nld-arrow)"/>
</svg>

---

## What every dashboard shares \{#common\}

- **A filter bar** at the top: the *Period* with the date it is read on, then the dashboard's own choices — *Direction* (*Sales* / *Purchases*) and *Reviewed errors* (*Left out* / *Counted*). Each card follows them.
- **Each figure is compared with the previous period** of the same length, its change in green or red as it is good or bad.
- **Each figure, bar or line opens what it counts**: the [E-Invoicing](./invoices.md) list on the same period, direction and statuses — or the invoice itself when the line names one.
- **Excel** and **PDF** export the dashboard as it is shown; **↻** reads it again, and the time of the reading is shown beside.
- **The key figures are small cards**, in a strip at their natural height — those of the Billing overview, of Statistics and the IT dashboard's recovery cards.
- **Each dashboard opens on its own period**: the current month for the *Billing overview*, the last 30 days for *Operations*, the current year for *Statistics*.
- **Each dashboard reads the NomaUBL environment the user picked** — see [Several environments](./setup.md#environments).

---

## Billing overview \{#billing-overview\}

The application's home. Documented in NomaUBL: [Billing overview](../application/billing-overview.md).

| Card | In Liberty |
|---|---|
| **Net amount excl. VAT**, **VAT**, **Invoices and credit notes**, **Transmission / acceptance rate** | Compared with the previous period. The net amount and the count open the invoices of the period. |
| **Amount excl. VAT per month** | Twelve months stacked by what became of the invoices; a bar opens the invoices of its month. |
| **What needs a decision** | One line per status with its amount and count; a line opens the invoices in that status. |
| **Per transaction type** | National B2B goes through the platform; international B2B and B2C are declared in e-reporting. |
| **Per company** | One bar per company; a bar opens that company's invoices of the period. |
| **E-reporting** | Where each company stands. |

The period is read on the *Issue date*, the *Update date* or the *Archive date*.

---

## Operations \{#operations\}

What the team has to handle on the period. Documented in NomaUBL: [Operations](../application/dashboard.md).

| Card | In Liberty |
|---|---|
| **In progress**, **To correct and send again**, **A new invoice must be issued** | NomaUBL's three work queues; a line opens the invoices of its statuses. |
| **Invoice volume** | By day, week or month over the period; a bar opens its invoices. |
| **Stuck the longest**, **Recent activity** | A line opens its invoice. |
| **Top failing rules** | A line opens the [integration events](./diagnostics-and-reports.md#diagnostics) of that rule on the period. The filter *Failing rules* picks the *UBL* rules or the *Integration* rules. |
| **Platform round-trip time** | A bar opens the invoices of its status. |
| **E-reporting coverage** | Per company; when NomaUBL's e-reports cannot be read, the card says so. |

---

## Statistics \{#statistics\}

Where the invoices of the period stand, how they flowed and how long the open ones have waited. Documented in NomaUBL: [Statistics](../application/statistics.md).

The key figures (*Invoices*, *Reached the platform*, *To handle*, *Open for more than 7 days*), *Where the invoices stand*, *Invoices by stage over the period*, *Open invoices by waiting time*, *Statuses*, *Most frequent reasons*, *Per transaction type* and *Per activity code* follow NomaUBL's page; the stages, statuses and buckets open their invoices. A rate's change is said in points.

NomaUBL's pivot becomes **Detail by activity, status and reason**, drawn with the pivot table of Liberty's Explorer.

---

## IT dashboard \{#it-dashboard\}

Operational health, what IT has to do, processing and what runs now. Documented in NomaUBL: [IT dashboard](../application/tech-dashboard.md). It has no period and reads itself again every 30 seconds (*Live*); it is given to the administrator role.

**Recompute**, in the dashboard's bar, has NomaUBL count again the figures it keeps a while — the documents processed per day —; a notice says when they were counted. The 30-second reading goes on as before.

### Health and activity

*Application*, *Database*, *Disk*, *Memory* and *Scheduler* each in a card, coloured by its state; *Memory* adds the garbage collector's figures (*GC: 62 runs, 0.3 s paused (5 ms avg)*). Then *Documents processed per day*, *Processing time per template*, *Processing in progress*, *Live processing events*, *Scheduler*, *Active sessions*, *Recent errors*, *System*, *Configuration check*, *Folders* and *Database tables*.

| Card | In Liberty |
|---|---|
| **Scheduler** | How many of NomaUBL's jobs are active (*4 active of 6*: the import, the status retrieval, e-reporting and each batch), the quiet window (*(now)* while it lasts) and the next job with its time. **Pause the pollers** holds the platform import and the status retrieval — those switched on — until NomaUBL restarts, their settings unchanged; **Resume the pollers** lifts it; **Scheduled jobs** opens [the list](./sync-and-jobs.md#scheduled-jobs). |
| **Error rate · 14 days** | Today's validation errors, coloured against the 13 days before, as NomaUBL does: red more than 20 % above their daily average, orange within 20 %, green more than 20 % below; under it, the total over 14 days and the daily average. |
| **Retry rate · 14 days** | The retries (9904 / 9907) for the invoices sent, coloured with NomaUBL's thresholds: orange from 3 %, red from 10 %. |
| **Configuration** | The errors and warnings of NomaUBL's configuration check. |

- **Processing in progress** — each running process with a **Stop** button: confirmed first, the process and its own sub-processes are stopped; the invoices in progress stay in their state and the input files stay in place.
- **Live processing events** — read every 5 seconds.
- **Recent errors** — each line leads to its place: the invoice it names; the [processing log](./diagnostics-and-reports.md#diagnostics) for a runtime error; otherwise the integration events of its document or rule.

### Recoveries \{#recoveries\}

The four "to do" cards carry NomaUBL's bulk recoveries, each offered only when it has something to take, with the count in its button:

| Card | Button | What NomaUBL does |
|---|---|---|
| **Send failed (9904)** | **Resend all (n)** | Sends every invoice in *Send failed* to the platform again, one call every 100 ms. |
| **Waiting for review** | **Send all (n)** | Sends the invoices held for review to the platform. |
| **To reprocess** | **Reprocess all (n)** | Regenerates the deposited invoices (200) not transmitted, on a template that allows it, from their archived source — without sending, the status kept. |
| **To reprocess in full** | **Reprocess all (n)** | Reprocesses in full the invoices whose validation failed (9905): enrichment refreshed, UBL regenerated, validated and sent as the settings say. |

**Open the invoices**, on *Send failed*, *To reprocess* and *To reprocess in full*, opens the [E-Invoicing](./invoices.md) list on their status (9904, 200, 9905).

Each recovery button asks for a confirmation that states the count, then a window **follows NomaUBL's job**: processed, succeeded, failed, as it goes. **Cancel** stops a resend before its next invoice (the invoices already sent stay sent); **Run in background** closes the window while the job goes on, shown on its card, and the user is told when it ends.

---

## Data Explorer \{#data-explorer\}

Liberty's [Explorer](../../liberty/framework/explorer/overview.md) on NomaUBL's data, under **Daily → Data Explorer**, model **E-invoicing (NomaUBL and JD Edwards)**. Unlike NomaUBL's own [Explorer](../application/explorer.md), it reads NomaUBL's tables **in place** — read only, without going through the API — and puts JD Edwards' data beside them: for example the invoices deposited on the platform but still open in JD Edwards, or the rejections by customer category.

| Entity | What it holds |
|---|---|
| **Invoices** | One row per invoice: status, direction, dates, party, amounts. The hub the others join. |
| **Documents (archive)** | The archived source of each invoice: file, activity, routing, send flag, platform transaction. |
| **Lifecycle events**, **Validation findings** | Every status an invoice went through; the validation and integration findings. |
| **Invoice lines**, **VAT breakdown** | The lines when NomaUBL keeps them; the VAT subtotals. |
| **Notifications** | What NomaUBL's notification rules recorded per invoice and recipient. |
| **Party**, **Receivables**, **Payables (JD Edwards)** | The customer or supplier in JD Edwards' address book, the receivable and the payable of the invoice. |

Delivered with the model: eight analyses — *Invoices this month*, *Invoices by status and month*, *Deposited but unpaid*, *E-invoicing status and payment*, *Rejections by reason and customer category*, *VAT by rate and month*, *Days from issue to deposit*, *Findings by rule* — and the **E-invoicing overview** dashboard that gathers them.

The model is given to the reader, operator and administrator roles. Its database is set up once — see [The Data Explorer's database](./setup.md#explorer-database). When NomaUBL's database cannot reach JD Edwards', the nomaflow jobs **Copy JD Edwards' tables for the Explorer** and its *whole* variant copy JD Edwards' address book, receivables and payables beside NomaUBL's tables; their setup is described on the same page.

The model is delivered for JD Edwards. With another source application (SAP, NetSuite, a custom ERP), its tables are added to the model through a connector, in Liberty's [model editor](../../liberty/framework/explorer/model.md), and joined to the invoices the same way.

---

## Tips & best practices

- **Start from the Billing overview, act from the list.** A figure opens exactly the invoices it counts, ready for the [selection actions](./invoices.md#selection-actions).
- **Let a long recovery run in background.** The card says it is running.
- **Use the Data Explorer for questions across NomaUBL and JD Edwards**, such as invoices accepted but unpaid; keep the dashboards for the day-to-day figures.
