---
title: Diagnostics
description: "NomaUBL's diagnostics under IT → Diagnostics — failing rules, integration events by event or by invoice with their error detail, failures, the processing log by run or flat, the integration log of the ERP sends — and the server log: each row's menu to follow the error or ask the assistant, NomaUBL's paging with no ceiling."
keywords: [NomaUBL, diagnostics, failing rules, integration events, error detail, failures, processing log, integration log, server log, errors, logs, troubleshooting, ask the assistant, JD Edwards, SAP, NetSuite, custom ERP]
---

# Diagnostics

**Diagnostics** gathers everything that went wrong and everything the server wrote down. Access: **IT → Diagnostics**, then one screen per question; the server log sits next to it, under **IT → Server log**.

| Screen | What it answers | Page |
|---|---|---|
| **Failing rules** | Which validation rules fail in the period, most frequent first, as NomaUBL describes them — each with its events. | [Integration errors](./integration-errors.md) |
| **Integration events** | Every validation and integration finding, newest first — one line per event, or gathered **by invoice**; an event opens its invoice, or its error detail. | [Integration errors](./integration-errors.md#events) |
| **Failures** | Every failure in one list — validation, rejection, sending, processing, job — unresolved only by default. | [Failures](./failures.md) |
| **Processing log** | What each run did, file by file, step by step — or each event on its own line. | [Processing log](./processing-log.md) |
| **Integration log** | Each invoice sent to an ERP and its answer — integrated, refused with why, a test. | [ERP integrations → Integration log](../../management/erp-integrations.md#log) |
| **Server log** *(IT → Server log)* | The end of NomaUBL's server log, by severity and module, read again every 15 seconds. | [Server log](./server-log.md) |

What the assistant, the mapping auto-map and Claude connected through MCP were used for is described under [AI usage](./ai-usage.md).

---

## At a glance

<svg viewBox="0 0 1200 462" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nlg-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nlg-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nlg-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nlg-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="416" rx="14" fill="url(#nlg-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Integration events</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Validation and integration findings of the period; an event opens its invoice, or its detail.</text>
  <rect x="240" y="80" width="92" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="94.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Last 30 days ▾</text>
  <rect x="340" y="79" width="157" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="341" y="80" width="37" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="359.5" y="94.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">All</text>
  <line x1="379" y1="84" x2="379" y2="98" stroke="#334155" strokeWidth="1"/>
  <text x="398.5" y="94.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">UBL</text>
  <line x1="418" y1="84" x2="418" y2="98" stroke="#334155" strokeWidth="1"/>
  <text x="457.5" y="94.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Integration</text>
  <rect x="513" y="86" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="530" y="95" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Unmatched only</text>
  <rect x="240" y="111" width="128" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="241" y="112" width="52" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="267.0" y="126.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Events</text>
  <line x1="294" y1="116" x2="294" y2="130" stroke="#334155" strokeWidth="1"/>
  <text x="331.0" y="126.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">By invoice</text>
  <rect x="376" y="112" width="130" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="386" y="126.5" fill="#475569" fontSize="9" fontFamily="system-ui, sans-serif">Search…</text>
  <rect x="514" y="112" width="57" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="542.5" y="126.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Filters</text>
  <rect x="577" y="112" width="47" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="600.5" y="126.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Group</text>
  <rect x="630" y="112" width="62" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="661.0" y="126.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Export ▾</text>
  <rect x="240" y="146" width="720" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="163.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LEVEL</text>
  <text x="330" y="163.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ON</text>
  <text x="440" y="163.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DOC</text>
  <text x="500" y="163.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">COMPANY</text>
  <text x="570" y="163.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RULE</text>
  <text x="680" y="163.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MESSAGE</text>
  <rect x="240" y="178" width="720" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <rect x="250" y="183.0" width="41" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="270.5" y="194.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Error</text>
  <text x="330" y="194.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">02/12 09:12</text>
  <text x="440" y="194.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1042</text>
  <text x="500" y="194.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="570" y="194.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">BR-FR-12</text>
  <text x="680" y="194.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Buyer electronic address missing</text>
  <rect x="240" y="208" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="250" y="213.0" width="51" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="275.5" y="224.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Warning</text>
  <text x="330" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">02/12 08:47</text>
  <text x="440" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1041</text>
  <text x="500" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="570" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">BR-CO-15</text>
  <text x="680" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">VAT total differs from the breakdown</text>
  <rect x="240" y="238" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="250" y="243.0" width="41" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="270.5" y="254.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Error</text>
  <text x="330" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">01/12 18:03</text>
  <text x="440" y="254.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="500" y="254.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="570" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">JDE-LOOKUP</text>
  <text x="680" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Party not found in the address book</text>
  <rect x="520" y="196" width="250" height="126" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="534" y="218" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Open the invoice</text>
  <text x="534" y="240" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Open the error detail</text>
  <text x="534" y="262" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">This file's processing log</text>
  <text x="534" y="284" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Only this rule</text>
  <line x1="528" y1="291" x2="762" y2="291" stroke="#1f2937" strokeWidth="1"/>
  <text x="534" y="306" fill="#a78bfa" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Ask the assistant</text>
  <rect x="600" y="332" width="340" height="66" rx="8" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="612" y="350" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">ERROR DETAIL</text>
  <text x="612" y="368" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Level · rule and what it checks · where and when</text>
  <text x="612" y="384" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">What failed · values checked</text>
  <text x="240" y="422" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Rows per page 50 · 1–50 of 12 480 — read page by page and sorted by NomaUBL</text>
  <rect x="20" y="130" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="145" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Two views</text>
  <text x="30" y="158" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">each event, or by invoice</text>
  <line x1="200" y1="147.0" x2="238" y2="123" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlg-arrow)"/>
  <rect x="20" y="240" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="255" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Row menu</text>
  <text x="30" y="268" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">follow the error</text>
  <line x1="200" y1="257.0" x2="520" y2="236" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlg-arrow)"/>
  <rect x="20" y="402" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="417" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Paging</text>
  <text x="30" y="430" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">NomaUBL's own, no ceiling</text>
  <line x1="200" y1="419.0" x2="236" y2="418" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlg-arrow)"/>
  <rect x="1000" y="20" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="35" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Category</text>
  <text x="1010" y="48" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">all, UBL or integration</text>
  <line x1="1000" y1="37.0" x2="497" y2="84" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlg-arrow)"/>
  <rect x="1000" y="66" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="81" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Unmatched only</text>
  <text x="1010" y="94" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">events of no invoice</text>
  <line x1="1000" y1="83.0" x2="609" y2="95" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlg-arrow)"/>
  <rect x="1000" y="112" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="127" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Grid tools</text>
  <text x="1010" y="140" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">filter, group, export</text>
  <line x1="1000" y1="129.0" x2="694" y2="124" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlg-arrow)"/>
  <rect x="1000" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ask the assistant</text>
  <text x="1010" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the question names the row</text>
  <line x1="1000" y1="267.0" x2="770" y2="302" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlg-arrow)"/>
  <rect x="1000" y="342" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="357" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Error detail</text>
  <text x="1010" y="370" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">what failed, values checked</text>
  <line x1="1000" y1="359.0" x2="940" y2="362" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlg-arrow)"/>
</svg>

- **Each screen opens on its own period** — the last 30 days, the last 7 days for the processing log — changed from the period picker of its bar.
- **The category at the top.** On *Failing rules* and *Integration events*: **All**, **UBL** (the validation rules) or **Integration** (the processing errors).
- **The grid's tools** — search, advanced filters, views, group, columns and export — and, on *Failing rules* and *Failures*, the **Reader** view: the rows as cards grouped by source or by day, chips with counts at the top, the row picked read on the right.
- **From the dashboard.** A line of the *Top failing rules* card of the [operations dashboard](../dashboard.md) opens the integration events of that rule over the dashboard's period.

---

## Following an error \{#diagnostics-menu\}

A row's menu offers what follows from it, each entry only when the row names what it needs:

| Entry | On | Opens |
|---|---|---|
| **Open the invoice** | Integration events, Failures | The [invoice window](../invoice-detail.md). |
| **Open the error detail** | Integration events | The event's own form — the level, the rule and what it checks, where and when, the document as far as it is known, what failed and the values checked —, whether it names an invoice or not. |
| **This file's processing log** | Integration events, Failures | The processing log narrowed to the file. |
| **Its run in Scheduled jobs** | Failures | For a job's failure, the lines its run wrote, as in [Scheduled jobs](../../sync/scheduled-jobs/overview.md). |
| **Only this rule** / **This rule's events** | Integration events / Failures | The integration events of the rule over the same period. |
| **Ask the assistant** | Failing rules, Integration events, Failures, Processing log | The [assistant](../ai-capabilities.md), with a question naming the row's values — level, source, rule, message, invoice, file —, in the user's language. |

---

## Paged by NomaUBL \{#diagnostics-paging\}

The lists have no ceiling: they are read a page at a time with NomaUBL's own paging (*1–50 of 12 480*), and a sort on a column is made by NomaUBL on the whole period — the integration events and the flat log. The failures stay newest first, the only order NomaUBL gives them; the runs of the processing log are paired over the whole period, then sorted and paged.

---

## Access

The e-invoicing reader, operator and administrator roles, and the developer role, see the diagnostics. The server log belongs to the administrator. *Ask the assistant* is offered to the users whose role allows the assistant. See [Roles](../../configuration/security/roles.md).

---

## Tips & best practices

- **Start from Failures** when the question is "what needs fixing": it gathers every kind of failure and leaves out those already resolved.
- **Start from the failing rules** when one validation rule dominates: the most frequent rule first, then *Its events*, then the invoice.
- **Ask the assistant from the row.** The question already names the rule, the message and the invoice: the answer starts from the error itself.
- **Look at an unmatched event's error detail** before searching the logs: it says what failed and the values checked.
- **Use the Processing log for a file**, the **Server log for the server** — a failed run shows in the first, an exception or a connection problem in the second.
