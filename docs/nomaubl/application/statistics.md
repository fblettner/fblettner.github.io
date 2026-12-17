---
title: Statistics
description: "The NomaUBL Statistics dashboard: where the invoices of the period stand in five stages, how they flowed over the period, how long the open ones have waited, the statuses and most frequent reasons, the splits per transaction type and activity code, and a detail table by activity, status and reason — compared with the previous period, with Excel and PDF exports."
keywords: [NomaUBL, statistics, status statistics, stages, trend, waiting time, reasons, pivot, activity code, transaction type, previous period, Excel export, PDF export, sales, purchases, JD Edwards, SAP, NetSuite, custom ERP]
---

# Statistics

The **Statistics** dashboard answers three questions about the invoices of the period: **where do they stand**, **how did they flow**, and **how long have the open ones been waiting**. Each key figure is compared with the previous period, and the stages, statuses and bars open the invoices behind them. It ends with a detail table by activity code, status and reason. NomaUBL counts the figures from its own database, whatever the source system (JD Edwards, SAP, NetSuite or a custom ERP).

Access: **Daily → Statistics**, after [Operations](./dashboard.md).

---

## At a glance

<svg viewBox="0 0 1200 452" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nsta-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nsta-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nsta-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nsta-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="418" rx="14" fill="url(#nsta-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Statistics</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Where the invoices of the period stand, how they flowed and how long the open ones have waited.</text>
  <text x="240" y="84" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PERIOD</text>
  <rect x="240" y="90" width="200" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="104.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Jan 1 – Dec 17 · Document date ▾</text>
  <text x="456" y="84" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DIRECTION</text>
  <rect x="456" y="90" width="121" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="457" y="91" width="48" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="481.0" y="104.5" fill="#4a9eff" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Sales</text>
  <line x1="506" y1="95" x2="506" y2="107" stroke="#334155" strokeWidth="1"/>
  <text x="541.5" y="104.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Purchases</text>
  <text x="604" y="84" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">REVIEWED ERRORS</text>
  <rect x="604" y="90" width="127" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="605" y="91" width="64" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="637.0" y="104.5" fill="#4a9eff" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Left out</text>
  <line x1="670" y1="95" x2="670" y2="107" stroke="#334155" strokeWidth="1"/>
  <text x="700.5" y="104.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Counted</text>
  <rect x="780" y="90" width="47" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="803.5" y="104.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Excel</text>
  <rect x="833" y="90" width="37" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="851.5" y="104.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">PDF</text>
  <rect x="876" y="90" width="27" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="889.5" y="104.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">↻</text>
  <rect x="240" y="126" width="174" height="70" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="144" fill="#64748b" fontSize="8.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">INVOICES</text>
  <text x="252" y="170" fill="#e2e8f0" fontSize="17" fontWeight="700" fontFamily="system-ui, sans-serif">236</text>
  <text x="402" y="170" fill="#4ade80" fontSize="9.5" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">▲ 4 %</text>
  <text x="252" y="186" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">€ 1 894 601 excl. VAT</text>
  <rect x="422" y="126" width="174" height="70" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="434" y="144" fill="#64748b" fontSize="8.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">REACHED THE PLATFORM</text>
  <text x="434" y="170" fill="#e2e8f0" fontSize="17" fontWeight="700" fontFamily="system-ui, sans-serif">71 %</text>
  <text x="584" y="170" fill="#4ade80" fontSize="9.5" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">+2.1 pts</text>
  <text x="434" y="186" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">88 completed · 49 at the platform</text>
  <rect x="604" y="126" width="174" height="70" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="616" y="144" fill="#64748b" fontSize="8.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TO HANDLE</text>
  <text x="616" y="170" fill="#e2e8f0" fontSize="17" fontWeight="700" fontFamily="system-ui, sans-serif">54</text>
  <text x="766" y="170" fill="#4ade80" fontSize="9.5" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">▼ 8 %</text>
  <text x="616" y="186" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">34 to correct · 20 decision needed</text>
  <rect x="786" y="126" width="174" height="70" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="798" y="144" fill="#64748b" fontSize="8.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">OPEN FOR MORE THAN 7 DAYS</text>
  <text x="798" y="170" fill="#e2e8f0" fontSize="17" fontWeight="700" fontFamily="system-ui, sans-serif">38</text>
  <text x="798" y="186" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">of 148 invoices still open</text>
  <rect x="240" y="210" width="720" height="74" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="228" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Where the invoices stand</text>
  <text x="250" y="241" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">By stage of their life — a stage opens its invoices</text>
  <rect x="250.0" y="252" width="98.8" height="8" rx="2" fill="#f87171" fillOpacity="0.85"/>
  <rect x="250" y="267" width="8" height="8" rx="2" fill="#f87171"/>
  <text x="262" y="275" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">To correct · 34</text>
  <rect x="350.8" y="252" width="57.3" height="8" rx="2" fill="#fb923c" fillOpacity="0.85"/>
  <rect x="390" y="267" width="8" height="8" rx="2" fill="#fb923c"/>
  <text x="402" y="275" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Decision needed · 20</text>
  <rect x="410.2" y="252" width="131.5" height="8" rx="2" fill="#94a3b8" fillOpacity="0.85"/>
  <rect x="530" y="267" width="8" height="8" rx="2" fill="#94a3b8"/>
  <text x="542" y="275" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Processing · 45</text>
  <rect x="543.6" y="252" width="143.3" height="8" rx="2" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="670" y="267" width="8" height="8" rx="2" fill="#4a9eff"/>
  <text x="682" y="275" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">At the platform · 49</text>
  <rect x="689.0" y="252" width="259.0" height="8" rx="2" fill="#4ade80" fillOpacity="0.85"/>
  <rect x="810" y="267" width="8" height="8" rx="2" fill="#4ade80"/>
  <text x="822" y="275" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Completed · 88</text>
  <rect x="240" y="296" width="720" height="112" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="314" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Detail by activity, status and reason</text>
  <text x="250" y="334" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">GROUP BY</text>
  <rect x="250" y="340" width="83" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="291.5" y="352.2" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Activity code</text>
  <rect x="339" y="340" width="48" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="363.0" y="352.2" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Status</text>
  <rect x="393" y="340" width="73" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="429.5" y="352.2" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Reason code</text>
  <text x="490" y="334" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MEASURE</text>
  <rect x="490" y="340" width="58" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="519.0" y="352.2" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Invoices</text>
  <rect x="554" y="340" width="98" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="603.0" y="352.2" fill="#94a3b8" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Amount excl. VAT</text>
  <text x="250" y="376" fill="#64748b" fontSize="8.3" fontFamily="system-ui, sans-serif">ACTIVITY CODE › STATUS › REASON</text>
  <text x="690" y="376" fill="#64748b" fontSize="8.3" textAnchor="end" fontFamily="system-ui, sans-serif">B2B</text>
  <text x="756" y="376" fill="#64748b" fontSize="8.3" textAnchor="end" fontFamily="system-ui, sans-serif">B2BINT</text>
  <text x="822" y="376" fill="#64748b" fontSize="8.3" textAnchor="end" fontFamily="system-ui, sans-serif">B2C</text>
  <text x="888" y="376" fill="#64748b" fontSize="8.3" textAnchor="end" fontFamily="system-ui, sans-serif">TOTAL</text>
  <text x="250" y="394" fill="#cbd5e1" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Stores</text>
  <text x="690" y="394" fill="#cbd5e1" fontSize="8.6" textAnchor="end" fontFamily="system-ui, sans-serif">187 · 99 %</text>
  <text x="756" y="394" fill="#cbd5e1" fontSize="8.6" textAnchor="end" fontFamily="system-ui, sans-serif">27 · 100 %</text>
  <text x="822" y="394" fill="#cbd5e1" fontSize="8.6" textAnchor="end" fontFamily="system-ui, sans-serif">12 · 100 %</text>
  <text x="888" y="394" fill="#cbd5e1" fontSize="8.6" textAnchor="end" fontFamily="system-ui, sans-serif">235</text>
  <text x="240" y="424" fill="#94a3b8" fontSize="8.6" fontFamily="system-ui, sans-serif">Also: stages over the period · open invoices by waiting time · statuses · most frequent reasons · per transaction type · per activity code</text>
  <rect x="20" y="84" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="99" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Period and its date</text>
  <text x="30" y="112" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">document, activity or archive</text>
  <line x1="200" y1="101.0" x2="240" y2="101" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nsta-arrow)"/>
  <rect x="20" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Compared</text>
  <text x="30" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">previous period; a rate in points</text>
  <line x1="200" y1="167.0" x2="240" y2="160" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nsta-arrow)"/>
  <rect x="20" y="236" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="251" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Five stages</text>
  <text x="30" y="264" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a stage opens its invoices</text>
  <line x1="200" y1="253.0" x2="260" y2="256" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nsta-arrow)"/>
  <rect x="1000" y="84" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="99" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Exports</text>
  <text x="1010" y="112" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Excel, PDF, read again</text>
  <line x1="1000" y1="101.0" x2="903" y2="101" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nsta-arrow)"/>
  <rect x="1000" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Waiting over 7 days</text>
  <text x="1010" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">out of the open invoices</text>
  <line x1="1000" y1="167.0" x2="960" y2="160" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nsta-arrow)"/>
  <rect x="1000" y="320" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="335" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Group by · measure</text>
  <text x="1010" y="348" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">count or amount excl. VAT</text>
  <line x1="1000" y1="337.0" x2="820" y2="350" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nsta-arrow)"/>
</svg>

---

## Filter bar

The bar is the one of the [Billing overview](./billing-overview.md#header): *Period*, *Direction*, *Reviewed errors*, **Excel**, **PDF** and **↻**. Here the period opens on the **current year** and is read on the *Document date* by default — or the *Activity date* (last update) or the *Archive date*. The previous period follows the [same rule](./billing-overview.md#previous-period).

---

## Key figures

| Card | Value | Change |
|---|---|---|
| **Invoices** | Number of invoices of the period, with their amount excl. VAT under it. Opens them. | in % |
| **Reached the platform** | Share of the invoices *At the platform* or *Completed*, over the invoices meant for the platform (sent, or held for review), with the two counts under it. | in points |
| **To handle** | *To correct* + *Decision needed*, with the two counts under it. Opens them. | in % — a decrease counts as good |
| **Open for more than 7 days** | Invoices not completed whose last status change is more than 7 days old, out of the open ones. | — |

---

## Stages \{#stages\}

Every status belongs to one of **five stages**, the same as the stage filter of [E-Invoicing](./invoices.md):

| Stage | Statuses |
|---|---|
| **To correct** | Technical errors: 213 Rejected, 9904 Send failed, 9905 Validation failed, 9907 PA import failed, 9909 PA export failed. |
| **Decision needed** | Business errors: 206, 207, 208, 210, 221, 501, 600. |
| **Processing** | Created, sent or pending in NomaUBL: 9900, 9901, 9902, 9903, 9906, 9912. |
| **At the platform** | Being transmitted by the platform: 201, 202, 203, 204, 214, 224, 225, 226, 227, 9911, 9913. |
| **Completed** | Final or approved statuses: 200, 205, 209, 211, 212, 220, 228, 9908, 9914. |

An **Other** stage appears only when a status outside these groups has invoices. The groups come from the [statuses template](../configuration/system/statuses.md).

**Where the invoices stand** shows one bar per stage with its count; a stage opens [E-Invoicing](./invoices.md) on its statuses.

---

## Trend and waiting time

| Card | Content |
|---|---|
| **Invoices by stage over the period** | Stacked bars by stage, **per day** up to 35 days, **per week** up to 120 days, **per month** beyond. A bar opens the invoices of its day, week or month. |
| **Open invoices by waiting time** | The invoices not completed, by days since their last status change: `≤ 1 day`, `2–3 days`, `4–7 days`, `8–30 days`, `> 30 days`, stacked by the four open stages. |

---

## Statuses, reasons and splits

| Card | Content |
|---|---|
| **Statuses** | One line per status: label, code, count, share of the period and change from the previous one (`6 % · +13 vs previous`). A line opens the invoices in that status. |
| **Most frequent reasons** | The eight reasons recorded most often on the invoices of the period, each with its main status. |
| **Per transaction type** / **Per activity code** | The invoices per transaction type, and for the eight main activity codes. |

---

## Detail by activity, status and reason \{#detail-table\}

A ready-made pivot of the invoices: rows by **activity code → status → reason code**, one column per **transaction type** (`B2B`, `B2BINT`, `B2C`, `B2G`, `OUTOFSCOPE`). Every value carries its share of the level above — a reason as a share of its status, a status as a share of its activity, an activity as a share of the whole.

| Control | Effect |
|---|---|
| **Group by** | *Activity code*, *Status*, *Reason code*, in any combination. |
| **Measure** | *Invoices* (the count) or *Amount excl. VAT*. A handful of invoices can carry most of the money. |

Rows expand and collapse, with subtotals at every level and a *Total* row.

---

## Access

The dashboard is given to the predefined roles *E-invoicing reader*, *E-invoicing operator* and *E-invoicing administrator*, and to *Reader, every application* — see [Roles](../configuration/security/roles.md). Figures follow the companies and the row filters of the user's NomaUBL role. The [assistant](./ai-capabilities.md) reads the same figures with its *period figures* tool.

---

## Tips & best practices

- **Watch *Open for more than 7 days*.** It is the backlog nobody moves; the waiting-time card shows at which stage it is stuck.
- **Compare like with like.** *This month* is compared with the same days of the previous month, *This year* with the same dates a year earlier — pick the period accordingly before reading the changes.
- **Switch the detail table to *Amount excl. VAT*** before a meeting with finance: the ranking of activities often changes.
- **Build a recurring analysis in the [Data Explorer](./explorer.md)** when a breakdown is needed that the dashboard does not offer.
