---
title: Operations
description: "The NomaUBL Operations dashboard: what the team has to handle on the period, as three work queues (in progress, to correct and send again for IT, a new invoice to issue for customer service), the invoice volume, the invoices stuck the longest, the recent activity, the top failing rules, the platform round-trip time and the e-reporting coverage — for sales or purchases, each line opening its invoices."
keywords: [NomaUBL, operations dashboard, work queues, in progress, to correct, rejected, disputed, refused, invoice volume, stuck invoices, recent activity, top failing rules, round-trip, e-reporting coverage, sales, purchases, JD Edwards, SAP, NetSuite, custom ERP]
---

# Operations

The **Operations** dashboard shows **what the team has to handle** on the period. Its core is three work queues, each with the team it belongs to: what is in progress and needs nothing, what IT must correct and send again, and what customer service must settle by issuing a new invoice. Below them come the invoice volume, the invoices stuck the longest, the recent activity, the rules that fail most, the platform's delays and the e-reporting coverage. NomaUBL counts every figure from its own database, whatever the source system (JD Edwards, SAP, NetSuite or a custom ERP).

Access: **Daily → Operations**, after the [Billing overview](./billing-overview.md). The technical health of the server is on the [IT dashboard](./tech-dashboard.md).

---

## At a glance

<svg viewBox="0 0 1200 446" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nops-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nops-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nops-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nops-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="412" rx="14" fill="url(#nops-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Operations</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">What the team has to handle on the period: the work queues, the volume, what is stuck, the failing rules.</text>
  <text x="240" y="84" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PERIOD</text>
  <rect x="240" y="90" width="196" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="104.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Nov 18 – Dec 17 · Update date ▾</text>
  <text x="452" y="84" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DIRECTION</text>
  <rect x="452" y="90" width="121" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="453" y="91" width="48" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="477.0" y="104.5" fill="#4a9eff" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Sales</text>
  <line x1="502" y1="95" x2="502" y2="107" stroke="#334155" strokeWidth="1"/>
  <text x="537.5" y="104.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Purchases</text>
  <text x="600" y="84" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">REVIEWED ERRORS</text>
  <rect x="600" y="90" width="127" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="601" y="91" width="64" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="633.0" y="104.5" fill="#4a9eff" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Left out</text>
  <line x1="666" y1="95" x2="666" y2="107" stroke="#334155" strokeWidth="1"/>
  <text x="696.5" y="104.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Counted</text>
  <text x="752" y="84" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FAILING RULES</text>
  <rect x="752" y="90" width="160" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="753" y="91" width="37" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="771.5" y="104.5" fill="#4a9eff" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">All</text>
  <line x1="791" y1="95" x2="791" y2="107" stroke="#334155" strokeWidth="1"/>
  <text x="810.5" y="104.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">UBL</text>
  <line x1="830" y1="95" x2="830" y2="107" stroke="#334155" strokeWidth="1"/>
  <text x="871.0" y="104.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Integration</text>
  <rect x="640" y="122" width="47" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="663.5" y="136.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Excel</text>
  <rect x="693" y="122" width="37" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="711.5" y="136.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">PDF</text>
  <rect x="736" y="122" width="27" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="749.5" y="136.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">↻</text>
  <text x="960" y="137" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">Updated at 09:30</text>
  <rect x="240" y="156" width="232" height="128" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="174" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">In progress</text>
  <text x="250" y="187" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Followed automatically, nothing to do</text>
  <text x="462" y="182" fill="#4a9eff" fontSize="17" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">25</text>
  <text x="250" y="212" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">Created, waiting to be sent</text>
  <text x="462" y="212" fill="#e2e8f0" fontSize="8.8" textAnchor="end" fontFamily="system-ui, sans-serif">11</text>
  <line x1="250" y1="220" x2="462" y2="220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="234" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">Sent to the platform</text>
  <text x="462" y="234" fill="#e2e8f0" fontSize="8.8" textAnchor="end" fontFamily="system-ui, sans-serif">0</text>
  <line x1="250" y1="242" x2="462" y2="242" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="256" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">Being transmitted to the customer</text>
  <text x="462" y="256" fill="#e2e8f0" fontSize="8.8" textAnchor="end" fontFamily="system-ui, sans-serif">14</text>
  <line x1="250" y1="264" x2="462" y2="264" stroke="#1f2937" strokeWidth="1"/>
  <rect x="480" y="156" width="232" height="128" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="490" y="174" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">To correct and send again</text>
  <text x="490" y="187" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">To be handled by IT</text>
  <text x="702" y="182" fill="#f87171" fontSize="17" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">17</text>
  <text x="490" y="212" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">Rejected</text>
  <rect x="537.424" y="201" width="31" height="14" rx="7.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="552.924" y="211.2" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">213</text>
  <text x="702" y="212" fill="#e2e8f0" fontSize="8.8" textAnchor="end" fontFamily="system-ui, sans-serif">3</text>
  <line x1="490" y1="220" x2="702" y2="220" stroke="#1f2937" strokeWidth="1"/>
  <text x="490" y="234" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">Validation failed</text>
  <rect x="581.7760000000001" y="223" width="35" height="14" rx="7.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="599.2760000000001" y="233.2" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">9905</text>
  <text x="702" y="234" fill="#e2e8f0" fontSize="8.8" textAnchor="end" fontFamily="system-ui, sans-serif">11</text>
  <line x1="490" y1="242" x2="702" y2="242" stroke="#1f2937" strokeWidth="1"/>
  <text x="490" y="256" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">Send failed</text>
  <rect x="552.208" y="245" width="35" height="14" rx="7.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="569.708" y="255.2" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">9904</text>
  <text x="702" y="256" fill="#e2e8f0" fontSize="8.8" textAnchor="end" fontFamily="system-ui, sans-serif">1</text>
  <line x1="490" y1="264" x2="702" y2="264" stroke="#1f2937" strokeWidth="1"/>
  <rect x="720" y="156" width="232" height="128" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="730" y="174" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A new invoice must be issued</text>
  <text x="730" y="187" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">To be handled by customer service</text>
  <text x="942" y="182" fill="#fb923c" fontSize="17" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">2</text>
  <text x="730" y="212" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">Disputed</text>
  <rect x="777.424" y="201" width="31" height="14" rx="7.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="792.924" y="211.2" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">207</text>
  <text x="942" y="212" fill="#e2e8f0" fontSize="8.8" textAnchor="end" fontFamily="system-ui, sans-serif">1</text>
  <line x1="730" y1="220" x2="942" y2="220" stroke="#1f2937" strokeWidth="1"/>
  <text x="730" y="234" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">Suspended</text>
  <rect x="782.352" y="223" width="31" height="14" rx="7.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="797.852" y="233.2" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">208</text>
  <text x="942" y="234" fill="#e2e8f0" fontSize="8.8" textAnchor="end" fontFamily="system-ui, sans-serif">0</text>
  <line x1="730" y1="242" x2="942" y2="242" stroke="#1f2937" strokeWidth="1"/>
  <text x="730" y="256" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">Refused</text>
  <rect x="772.496" y="245" width="31" height="14" rx="7.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="787.996" y="255.2" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">210</text>
  <text x="942" y="256" fill="#e2e8f0" fontSize="8.8" textAnchor="end" fontFamily="system-ui, sans-serif">1</text>
  <line x1="730" y1="264" x2="942" y2="264" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="296" width="352" height="100" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="314" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Stuck the longest</text>
  <text x="250" y="327" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Oldest first — a line opens the invoice</text>
  <text x="250" y="348" fill="#cbd5e1" fontSize="9.2" fontWeight="700" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="250" y="359" fill="#94a3b8" fontSize="8.3" fontFamily="system-ui, sans-serif">invoice 1007 RI · Validation failed</text>
  <text x="582" y="352" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">12 days ago</text>
  <text x="250" y="372" fill="#cbd5e1" fontSize="9.2" fontWeight="700" fontFamily="system-ui, sans-serif">Beta SARL</text>
  <text x="250" y="383" fill="#94a3b8" fontSize="8.3" fontFamily="system-ui, sans-serif">invoice 5005 RI · Rejected</text>
  <text x="582" y="376" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">9 days ago</text>
  <rect x="608" y="296" width="352" height="100" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="618" y="314" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Top failing rules</text>
  <text x="618" y="327" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">On the period — a line opens its diagnostics</text>
  <text x="618" y="352" fill="#cbd5e1" fontSize="9.2" fontFamily="ui-monospace, monospace">BR-FR-10_BT-30</text>
  <text x="950" y="352" fill="#e2e8f0" fontSize="9.5" textAnchor="end" fontFamily="system-ui, sans-serif">8</text>
  <line x1="618" y1="360" x2="950" y2="360" stroke="#1f2937" strokeWidth="1"/>
  <text x="618" y="374" fill="#cbd5e1" fontSize="9.2" fontFamily="ui-monospace, monospace">BR-CO-09</text>
  <text x="950" y="374" fill="#e2e8f0" fontSize="9.5" textAnchor="end" fontFamily="system-ui, sans-serif">6</text>
  <line x1="618" y1="382" x2="950" y2="382" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="418" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Then: Invoice volume · Recent activity · Platform round-trip time · E-reporting coverage</text>
  <rect x="20" y="84" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="99" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Period and its date</text>
  <text x="30" y="112" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">update, issue or archive</text>
  <line x1="200" y1="101.0" x2="240" y2="101" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nops-arrow)"/>
  <rect x="20" y="196" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Three work queues</text>
  <text x="30" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a line opens its invoices</text>
  <line x1="200" y1="213.0" x2="250" y2="216" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nops-arrow)"/>
  <rect x="20" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A line opens</text>
  <text x="30" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the invoice itself</text>
  <line x1="200" y1="347.0" x2="250" y2="348" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nops-arrow)"/>
  <rect x="1000" y="84" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="99" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Failing rules</text>
  <text x="1010" y="112" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">UBL or integration rules</text>
  <line x1="1000" y1="101.0" x2="912" y2="101" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nops-arrow)"/>
  <rect x="1000" y="130" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="145" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Exports</text>
  <text x="1010" y="158" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Excel, PDF, read again</text>
  <line x1="1000" y1="147.0" x2="763" y2="133" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nops-arrow)"/>
  <rect x="1000" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A rule opens</text>
  <text x="1010" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">its integration events</text>
  <line x1="1000" y1="347.0" x2="960" y2="338" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nops-arrow)"/>
</svg>

---

## Filter bar

The bar is the one of the [Billing overview](./billing-overview.md#header) — *Period*, *Direction*, *Reviewed errors*, **Excel**, **PDF**, **↻** — with two differences:

| Control | Default | Description |
|---|---|---|
| **Period** | Last 30 days | Read on the *Update date* (the last change of the invoice) by default; *Issue date* or *Archive date* on request. |
| **Failing rules** | All | Narrows the *Top failing rules* card to the *UBL* rules (Schematron and XSD) or the *Integration* rules (lifecycle and runtime errors). |

### Reviewed errors \{#exclude-reviewed\}

**Reviewed errors** on *Left out* hides the invoices that customer service has already reviewed (*Reviewed* in [E-Invoicing](./invoices.md)) but that still sit in an error status — the technical and business error groups of the [statuses template](../configuration/system/statuses.md). The queues then show only what is left to handle.

- Reviewed invoices in any other status stay counted, so the totals remain the real number of invoices.
- A line opened from a queue carries the choice to the [E-Invoicing](./invoices.md) list, so the count on both agrees.

---

## Work queues

| Queue | For whom | Lines | Click |
|---|---|---|---|
| **In progress** | *Followed automatically, nothing to do* | *Created, waiting to be sent* · *Sent to the platform* · *Waiting for the platform* · *Being transmitted to the customer* | The invoices of the line's statuses. |
| **To correct and send again** | *To be handled by IT* | `213` Rejected, `9905` Validation failed, `9907` PA import failed, `9904` Send failed, then any other technical-error status that has invoices. | The invoices in that status. |
| **A new invoice must be issued** | *To be handled by customer service* | `207` Disputed, `208` Suspended, `210` Refused, then any other business-error status that has invoices. | The invoices in that status. |

Each queue gives its total in its corner; the lines split it. A line opens [E-Invoicing](./invoices.md) on the period and the statuses it counts.

---

## Invoice volume

The invoices of the period **per day** — **per week** beyond two months, **per month** beyond some thirteen months — stacked by what became of them: *Approved*, *In progress*, *To correct*, *New invoice to issue*, *Other*. A quiet day shows as an empty bar; a spike of errors shows at once. A bar opens the invoices of its day, week or month.

---

## Stuck invoices and recent activity

| Card | Content |
|---|---|
| **Stuck the longest** *(oldest first)* | The invoices whose status has not moved for the longest time: the customer, the invoice and its status, the age (*12 days ago*). |
| **Recent activity** | The last lifecycle events: the status, the customer and the invoice, how long ago (*5 min*, *2 h*, *1 d*). |

A line opens the invoice itself.

---

## Rules, round-trip and e-reporting

| Card | Content |
|---|---|
| **Top failing rules** | The validation rules with the most failures on the period, each with its description and count. A line opens the [integration events](./diagnostics/integration-errors.md) of that rule on the period. |
| **Platform round-trip time** | For the invoices sent to the platform, the average number of days from the sending to each status the platform sets (*200 · Deposited*, *204 · Under processing*…), the five most frequent. A rise reveals a slowdown on the platform side. A bar opens the invoices of its status. |
| **E-reporting coverage** | The latest report per company and flow: its status, its period, the number of reports and of invoices. When the e-reports cannot be read, the card says so. |

---

## Access

The dashboard is given to the predefined roles *E-invoicing reader*, *E-invoicing operator* and *E-invoicing administrator*, and to *Reader, every application* — see [Roles](../configuration/security/roles.md). Figures follow the companies and the row filters of the user's NomaUBL role.

---

## Tips & best practices

- **Read the queues by team.** *In progress* needs nobody; the red queue goes to IT, the orange one to customer service — each team starts from its own.
- **Keep *Reviewed errors* on *Left out* during the day.** The queues then shrink as customer service marks invoices as reviewed.
- **Top failing rules drives the corrections.** A single rule with hundreds of hits usually points to one upstream change (a renamed field, an outdated tax code); its [Schematron rule](../references/schematrons.md) says exactly what is expected.
- **Investigate elsewhere.** The dashboard spots the problem; the invoice window of [E-Invoicing](./invoices.md) and the [Diagnostics](./diagnostics/overview.md) explain it.
