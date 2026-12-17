---
title: Billing overview
description: "The NomaUBL Billing overview dashboard: the invoices of the period in amounts (net amount and VAT net of credit notes, invoices and credit notes, transmission or acceptance rate) compared with the previous period, twelve months of amounts by what became of the invoices, what needs a decision, the split per transaction type and per company, and each company's e-reporting position — for sales or purchases, every figure opening the invoices it counts."
keywords: [NomaUBL, billing overview, synthèse, dashboard, net amount, VAT, credit notes, transmission rate, acceptance rate, previous period, e-reporting, sales, purchases, reviewed errors, Excel export, PDF export, JD Edwards, SAP, NetSuite, custom ERP]
---

# Billing overview

The **Billing overview** is the dashboard of finance and customer service: the invoices of the period **in amounts**, what became of them, what still **needs a decision**, and where each company stands in e-reporting. Every figure is compared with the previous period and opens the invoices it counts. NomaUBL computes the figures from its own database, so the dashboard reads the same whatever the source system (JD Edwards, SAP, NetSuite or a custom ERP).

Access: **Daily → Billing overview**, the first entry of the menu. The day-to-day work queues are on [Operations](./dashboard.md), the stage-by-stage analysis on [Statistics](./statistics.md), the server's health on the [IT dashboard](./tech-dashboard.md).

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
  <text x="799.5" y="146" fill="#64748b" fontSize="7.4" fontFamily="system-ui, sans-serif">TRANSMISSION / ACCEPTANCE RATE</text>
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
  <text x="710" y="334" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Suspended</text>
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

## The filter bar \{#header\}

The Billing overview, [Operations](./dashboard.md) and [Statistics](./statistics.md) share the same bar; every card follows it.

| Control | Default | Description |
|---|---|---|
| **Period** | This month | Presets and a calendar, with the date the period is read on: *Issue date*, *Update date* or *Archive date*. |
| **Direction** | Sales | *Sales* (invoices issued) or *Purchases* (invoices received). |
| **Reviewed errors** | Left out | *Left out* hides the invoices customer service already reviewed that still sit in an error status; *Counted* keeps them. Reviewed invoices in any other status always count. |
| **Excel**, **PDF** | — | Export the dashboard as it is shown. |
| **↻** | — | Reads the dashboard again; the time of the reading shows beside it (*Updated at 09:30*). |

- **Each dashboard opens on its own period**: the current month here, the last 30 days on Operations, the current year on Statistics.
- **A figure, a bar or a line opens what it counts**: the [E-Invoicing](./invoices.md) list on the same period, date and statuses — or the invoice itself when the line names one. The list then follows the dashboard's choices.
- **The dashboard reads the NomaUBL environment picked** for the application, as the signed-in user: the companies and the row filters of the user's NomaUBL [role](../configuration/security/roles.md) apply to every figure.

### Previous period \{#previous-period\}

The change shown under each figure compares the period with the one before it, chosen as follows:

| Period | Compared with |
|---|---|
| Starts on 1 January (e.g. *This year*) | The same dates one year earlier. |
| Starts on the 1st of a month (*This month*, *Last month*, *This quarter*…) | The same dates moved back by the length of the period in months: *This month* to date compares with the same days of last month, a whole month with the previous month, a quarter with the previous quarter. |
| Any other period (*Last 7 days*, a custom range…) | The period of the same length just before. |

With every date (no period), nothing is compared. [Statistics](./statistics.md) uses the same rule.

---

## Key figures

| Card | Value | Line under it | Change |
|---|---|---|---|
| **Net amount excl. VAT** | Invoices minus credit notes. | `Invoices … · credit notes −…` | in % |
| **VAT** | VAT of the invoices minus that of the credit notes. | — | in % |
| **Invoices and credit notes** | Number of documents. | `… invoices · … credit notes` | in % |
| **Transmission / acceptance rate** | Sales: the share transmitted to the customer. Purchases: the share accepted. Counted over the invoices meant for the platform — sent, or held for review; document types not sent to the platform do not lower it. | Sales: `… issued · … not issued`. Purchases: the amount accepted. | in points |

A change is green when it goes up and red when it goes down, with the previous value under it (`previous: …`). The net amount and the count open the invoices of the period.

---

## Amount excl. VAT per month

A stacked bar chart of the **last twelve months**, ending with the month of the period end, by what became of the invoices: *Transmitted / accepted*, *In progress*, *To correct*, *Refused or disputed*. Credit notes are left out. A bar opens the invoices of its month.

---

## What needs a decision

The invoices waiting for someone, **all dates together**, in amounts including VAT — one line per decision, with its amount and its number of invoices:

| Line | Content | Next step shown |
|---|---|---|
| One line per business-error status (*Refused*, *Disputed*, *Suspended*…) | Biggest amount first. | *Decision to take with the customer* |
| **Rejected by the platform** | Status 213. | *Correct, then send again* |
| **To correct before sending** | The other technical-error statuses together. | *A check or the platform import failed* |

A line opens [E-Invoicing](./invoices.md) on its statuses, over all dates.

---

## Per transaction type, per company, e-reporting

| Card | Content |
|---|---|
| **Per transaction type** | The amount excl. VAT per type: *B2B national*, *B2B international*, *B2C*, *Other*. National B2B goes through the platform; international B2B and B2C are declared in [e-reporting](./ereporting.md). |
| **Per company** | One bar per company with its amount excl. VAT, the biggest first; a bar opens that company's invoices of the period. |
| **E-reporting** *(sales)* | Per company: the end of the last declared period (or *No declaration yet*), the next period to declare and the status of the last report. |

---

## Access \{#access\}

The dashboard is given to the predefined roles *E-invoicing reader*, *E-invoicing operator* and *E-invoicing administrator*, and to *Reader, every application* — see [Roles](../configuration/security/roles.md). Every figure is read as the signed-in user: the companies and row filters of the user's NomaUBL role apply.

---

## Tips & best practices

- **Leave *Reviewed errors* on *Left out* for the monthly review.** The amounts then show only the errors nobody has handled yet.
- **Read the period on the *Issue date* to reconcile with accounting.** It is the date printed on the invoice, the one the VAT declaration also relies on; *Archive date* matches the processing reports.
- **Start from *What needs a decision*.** A click lands on the invoices concerned, all dates, ready to be handled.
- **Send it by email.** A [daily digest](../sync/scheduled-jobs/daily-digest.md) can send NomaUBL's overview as PDF or Excel — for example on the 1st, last month's overview, as a given role sees it.
