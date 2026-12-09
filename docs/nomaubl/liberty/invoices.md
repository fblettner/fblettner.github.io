---
title: Invoices and documents in Liberty
description: "NomaUBL's E-Invoicing and E-Documents in Liberty: the list opening on NomaUBL's list view, paged by NomaUBL with its period, direction and stages, actions on ticked invoices followed in a window, the invoice window (rows stepped, PDF beside, actions grouped, history and findings as lists) and the invoice editor."
keywords: [NomaUBL, Liberty, e-invoicing, invoices, E-Documents, stages, selection actions, resend, reprocess, mark reviewed, invoice window, invoice editor, set status, fix buyer, PDF, JD Edwards, SAP, NetSuite, custom ERP]
---

# Invoices and documents in Liberty

**Daily → E-Invoicing** lists the invoices NomaUBL holds, issued and received; **Daily → E-Documents** lists every document NomaUBL archived, turned into an invoice or not. Both are Liberty screens on NomaUBL's own lists: NomaUBL filters, sorts and counts, Liberty draws the list and opens an invoice in its own window.

What the columns, statuses and actions mean is documented in NomaUBL: [E-Invoicing](../application/invoices.md), [Invoice detail](../application/invoice-detail.md), [Invoice actions](../application/invoice-actions.md) and [E-Documents](../application/edocuments.md). This page says what differs in Liberty.

---

## At a glance

<svg viewBox="0 0 1200 398" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nli-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nli-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nli-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nli-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="344" rx="14" fill="url(#nli-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Invoices</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">The invoices NomaUBL holds, issued and received, with their status.</text>
  <rect x="240" y="80" width="148" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="94.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Nov 3 – Dec 2 · Updated ▾</text>
  <rect x="396" y="80" width="130" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="406" y="94.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Issued (sales) ▾</text>
  <rect x="540" y="86" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M542.5,91.5 L544.8,93.8 L548.8,89" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="557" y="95" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Exclude reviewed errors</text>
  <rect x="240" y="112" width="98" height="20" rx="10.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="289.0" y="125.2" fill="#f87171" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">To correct  3  ▾</text>
  <rect x="346" y="112" width="123" height="20" rx="10.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="407.5" y="125.2" fill="#fb923c" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Decision needed  1  ▾</text>
  <rect x="477" y="112" width="98" height="20" rx="10.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="526.0" y="125.2" fill="#94a3b8" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Processing  2  ▾</text>
  <rect x="583" y="112" width="128" height="20" rx="10.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="647.0" y="125.2" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">At the platform  14  ▾</text>
  <rect x="719" y="112" width="98" height="20" rx="10.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="768.0" y="125.2" fill="#4ade80" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Completed  96  ▾</text>
  <rect x="240" y="142" width="77" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="278.5" y="156.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">New invoice</text>
  <rect x="325" y="142" width="140" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="335" y="156.5" fill="#475569" fontSize="9" fontFamily="system-ui, sans-serif">Search…</text>
  <rect x="473" y="142" width="47" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="496.5" y="156.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">▶ Run</text>
  <text x="600" y="157" fill="#4a9eff" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">2 selected</text>
  <rect x="690" y="142" width="52" height="22" rx="5" fill="url(#nli-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="716.0" y="156.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Resend</text>
  <rect x="748" y="142" width="87" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="791.5" y="156.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Mark reviewed</text>
  <rect x="841" y="142" width="67" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="874.5" y="156.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Reprocess</text>
  <rect x="240" y="176" width="720" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="193.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif"></text>
  <text x="274" y="193.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DOC</text>
  <text x="334" y="193.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DCT</text>
  <text x="414" y="193.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">COMPANY</text>
  <text x="478" y="193.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">UBL NUMBER</text>
  <text x="588" y="193.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PARTY</text>
  <text x="698" y="193.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TOTAL TTC</text>
  <text x="778" y="193.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">STATUS</text>
  <rect x="240" y="208" width="720" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">☑</text>
  <text x="274" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1042</text>
  <text x="334" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">RI · Invoice</text>
  <text x="414" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="478" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">1042RI00001</text>
  <text x="588" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="698" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1 254,00</text>
  <rect x="778" y="213.0" width="103" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="829.5" y="224.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">9904 · Send failed</text>
  <rect x="240" y="238" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">☑</text>
  <text x="274" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1041</text>
  <text x="334" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">RI · Invoice</text>
  <text x="414" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="478" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">1041RI00001</text>
  <text x="588" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Beta SARL</text>
  <text x="698" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">980,40</text>
  <rect x="778" y="243.0" width="132" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="844.0" y="254.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">9905 · Validation failed</text>
  <rect x="240" y="268" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="284.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">☐</text>
  <text x="274" y="284.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1040</text>
  <text x="334" y="284.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">RM · Credit note</text>
  <text x="414" y="284.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="478" y="284.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">1040RM00001</text>
  <text x="588" y="284.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="698" y="284.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">120,00</text>
  <rect x="778" y="273.0" width="79" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="817.5" y="284.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">210 · Refused</text>
  <rect x="240" y="298" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="314.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">☐</text>
  <text x="274" y="314.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1039</text>
  <text x="334" y="314.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">RI · Invoice</text>
  <text x="414" y="314.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="478" y="314.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">1039RI00001</text>
  <text x="588" y="314.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Beta SARL</text>
  <text x="698" y="314.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">3 600,00</text>
  <rect x="778" y="303.0" width="89" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="822.5" y="314.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">200 · Deposited</text>
  <text x="240" y="344" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">Rows per page 50 · first 500 of 1 284 — the pager asks NomaUBL for the next ones</text>
  <rect x="20" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Period and its date</text>
  <text x="30" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">updated, issued or archived</text>
  <line x1="200" y1="97.0" x2="240" y2="91" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nli-arrow)"/>
  <rect x="20" y="128" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="143" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Stages</text>
  <text x="30" y="156" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a click filters · ▾ some statuses</text>
  <line x1="200" y1="145.0" x2="240" y2="122" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nli-arrow)"/>
  <rect x="20" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Tick invoices</text>
  <text x="30" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">for the buttons above</text>
  <line x1="200" y1="247.0" x2="250" y2="230" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nli-arrow)"/>
  <rect x="20" y="320" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="335" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A row opens</text>
  <text x="30" y="348" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the invoice window</text>
  <line x1="200" y1="337.0" x2="310" y2="296" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nli-arrow)"/>
  <rect x="1000" y="30" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="45" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Direction</text>
  <text x="1010" y="58" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">issued, received or both</text>
  <line x1="1000" y1="47.0" x2="510" y2="80" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nli-arrow)"/>
  <rect x="1000" y="142" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="157" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Selection actions</text>
  <text x="1010" y="170" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">offered when NomaUBL would take them</text>
  <line x1="1000" y1="159.0" x2="956" y2="153" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nli-arrow)"/>
  <rect x="1000" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Status in colour</text>
  <text x="1010" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">from NomaUBL's groups</text>
  <line x1="1000" y1="267.0" x2="860" y2="238" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nli-arrow)"/>
</svg>

---

## The invoice list \{#list\}

The screen opens on **NomaUBL's own list view** — the `invoices` view set under NomaUBL's *Settings › List views*: its columns in their order, their titles and widths, its sort, its value lists shown as `code · label` — and on the invoices **updated in the last 30 days**. The view is read from NomaUBL as the screen opens (kept five minutes); a [saved view](../../liberty/framework/saved-views.md) of the user's own still wins, and when NomaUBL cannot be reached the screen opens on its own view. See [List Views](../configuration/list-views.md).

| At the top | What it does |
|---|---|
| **Period** | One period, read on the *Updated*, *Issued* or *Archived* date. |
| **Direction** | *Issued (sales)*, *Received (purchases)* or *Issued and received*. |
| **Exclude reviewed errors** | Leaves out the errors already marked reviewed, as NomaUBL's list does. |
| **Stages** | *To correct*, *Decision needed*, *Processing*, *At the platform*, *Completed* (and *Other* when it holds something), each with its count for the period and the direction. A click filters on the stage; its arrow picks some of its statuses. |
| **Advanced filters** | Each filterable column with its operator: included or excluded values, empty or not empty, contains or equals. |

The status is drawn as a coloured tag from NomaUBL's status groups — red an error or a refusal, orange what waits for a correction, blue in flight, green approved or ended.

### Paged by NomaUBL \{#paging\}

The list reads **500 invoices a page** and asks NomaUBL for the next ones: every invoice can be reached, the total is the one NomaUBL counts, and a sort applies to everything NomaUBL holds — not only to the rows on screen. The grid's own tools (search, group, columns, export, a chart of the rows) work on the page read.

### Actions on ticked invoices \{#selection-actions\}

Ticking invoices shows a button per action above the list, each counting the ticked invoices NomaUBL would take:

| Button | Offered for | What happens |
|---|---|---|
| **Resend** | Invoices NomaUBL may send again | Confirmed, then a window follows NomaUBL's job: processed, succeeded, failed. **Cancel** stops before the next invoice (those already sent stay sent); **Run in background** lets it go on and tells the user when it ends. |
| **Mark reviewed** | Invoices in a technical or business error | They leave the errors to handle. The notice says how many were marked and how many were left as they were (no longer in error). |
| **Reprocess** | Deposited invoices (200) or invoices whose validation failed (9905), on a template that allows it | NomaUBL regenerates each from its archived source, validated and sent as its settings say; the window follows it. |

The list is read again when the action ends. These buttons are given to the operator and administrator roles, and each needs its key in the user's NomaUBL role — *Resend* and *Reprocess* `invoice.resend`, *Mark reviewed* `invoice.review` (see [Actions follow the user's NomaUBL role](./setup.md#nomaubl-rights)). **New invoice**, offered only with `invoice.create`, opens the [invoice editor](#editor).

---

## The invoice window \{#invoice\}

A row opens the invoice in its own window, over the list. Documented in NomaUBL: [Invoice detail](../application/invoice-detail.md).

<svg viewBox="0 0 1200 400" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nlw-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nlw-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nlw-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nlw-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="360" rx="14" fill="url(#nlw-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <rect x="240" y="36" width="52" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="266.0" y="50.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">← Back</text>
  <text x="304" y="51" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Invoices  ›  Invoice 1042RI00001</text>
  <rect x="580" y="36" width="92" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="626.0" y="50.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">‹   3 / 50   ›</text>
  <text x="240" y="86" fill="#e2e8f0" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">1042RI00001</text>
  <rect x="348" y="74" width="103" height="18" rx="9.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="399.5" y="86.2" fill="#f87171" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">9904  Send failed</text>
  <text x="461" y="87" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="501" y="87" fill="#64748b" fontSize="9.5" fontFamily="ui-monospace, monospace">JDE 1042 / RI</text>
  <rect x="240" y="98" width="450" height="24" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="114" fill="#fb923c" fontSize="9" fontFamily="system-ui, sans-serif">Why: … · Expected action: …</text>
  <rect x="240" y="130" width="84" height="40" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="248" y="145" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">CUSTOMER</text>
  <text x="248" y="162" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">ACME</text>
  <rect x="330" y="130" width="84" height="40" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="338" y="145" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">ISSUED ON</text>
  <text x="338" y="162" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">15/11/2026</text>
  <rect x="420" y="130" width="84" height="40" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="428" y="145" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">EXCL. VAT</text>
  <text x="428" y="162" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">€ 1 045</text>
  <rect x="510" y="130" width="84" height="40" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="518" y="145" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">INCL. VAT</text>
  <text x="518" y="162" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">€ 1 254</text>
  <rect x="600" y="130" width="84" height="40" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="608" y="145" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">TO PAY</text>
  <text x="608" y="162" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">€ 1 254</text>
  <rect x="240" y="182" width="42" height="22" rx="5" fill="url(#nlw-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="261.0" y="196.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Edit</text>
  <rect x="288" y="182" width="42" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="309.0" y="196.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Copy</text>
  <rect x="336" y="182" width="82" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="377.0" y="196.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Platform 2 ▾</text>
  <rect x="424" y="182" width="77" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="462.5" y="196.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Correct 4 ▾</text>
  <rect x="507" y="182" width="67" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="540.5" y="196.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Files 2 ▾</text>
  <rect x="580" y="182" width="27" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="593.5" y="196.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">⋯</text>
  <text x="240" y="234" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Summary</text>
  <line x1="240" y1="242" x2="277.24" y2="242" stroke="#4a9eff" strokeWidth="2"/>
  <text x="299.24" y="234" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Lines 3</text>
  <text x="358.48" y="234" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">VAT 1</text>
  <text x="407.08000000000004" y="234" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Notes 2</text>
  <text x="466.32000000000005" y="234" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">History 6</text>
  <text x="536.2" y="234" fill="#f87171" fontSize="9.5" fontFamily="system-ui, sans-serif">Findings 2</text>
  <text x="611.4000000000001" y="234" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">PDF</text>
  <line x1="240" y1="243" x2="690" y2="243" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="256" width="222" height="74" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="274" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">SELLER</text>
  <text x="250" y="294" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Beta SARL</text>
  <text x="250" y="310" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">SIREN 123456789</text>
  <rect x="468" y="256" width="222" height="74" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="478" y="274" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">BUYER</text>
  <text x="478" y="294" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="478" y="310" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">SIREN 987654321</text>
  <rect x="710" y="74" width="250" height="290" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <rect x="720" y="82" width="98" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="769.0" y="96.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Download the PDF</text>
  <rect x="873" y="82" width="79" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="912.5" y="96.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Hide the PDF</text>
  <rect x="725" y="114" width="220" height="238" rx="4" fill="#f8fafc" fillOpacity="0.9"/>
  <rect x="740" y="132" width="150" height="6" rx="2" fill="#94a3b8"/>
  <rect x="740" y="158" width="120" height="6" rx="2" fill="#94a3b8"/>
  <rect x="740" y="184" width="90" height="6" rx="2" fill="#94a3b8"/>
  <rect x="740" y="210" width="150" height="6" rx="2" fill="#94a3b8"/>
  <rect x="740" y="236" width="120" height="6" rx="2" fill="#94a3b8"/>
  <rect x="740" y="262" width="90" height="6" rx="2" fill="#94a3b8"/>
  <rect x="740" y="288" width="150" height="6" rx="2" fill="#94a3b8"/>
  <rect x="1000" y="30" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="45" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Steps through the rows</text>
  <text x="1010" y="58" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">previous / next, arrow keys</text>
  <line x1="1000" y1="47.0" x2="698" y2="47" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlw-arrow)"/>
  <rect x="20" y="124" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="139" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Key figures</text>
  <text x="30" y="152" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">read from the UBL</text>
  <line x1="200" y1="141.0" x2="240" y2="150" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlw-arrow)"/>
  <rect x="20" y="176" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="191" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Edit · Copy · actions</text>
  <text x="30" y="204" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Platform · Correct · Files</text>
  <line x1="200" y1="193.0" x2="240" y2="193" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlw-arrow)"/>
  <rect x="20" y="228" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="243" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Tabs with their counts</text>
  <text x="30" y="256" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">history, findings: one line each</text>
  <line x1="200" y1="245.0" x2="240" y2="236" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlw-arrow)"/>
  <rect x="1000" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The PDF beside</text>
  <text x="1010" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">kept as you left it</text>
  <line x1="1000" y1="217.0" x2="960" y2="220" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlw-arrow)"/>
</svg>

### Stepping through the rows \{#stepping\}

The bar above the invoice says where it stands in the list (`3 / 50`, in the list's order with its filters and sort) with previous and next; the arrow keys step too. An invoice is read after another without going back to the list. **Back** and the path return to the list as it was left.

### Header and key figures

The UBL number, the status tag (code and label), the customer, the JD Edwards document number and type, and a *Reviewed* tag when customer service marked it. A banner gives **why** it stands there — the reason, the expected action, NomaUBL's message. Below, the key figures read from the stored UBL: *Customer*, *Issued on*, *Due on*, *Excl. VAT*, *VAT*, *Incl. VAT*, *To pay*, *Transaction*, *Company*.

### Actions grouped by purpose \{#actions\}

| Button | Actions |
|---|---|
| **Edit**, **Copy** | The invoice opened in the [invoice editor](#editor) — corrected, or copied to a new invoice. *Edit* is not offered on a status the platform protects. |
| **Platform** | *Resend to the platform*, *Set a status* (on the platform or in NomaUBL's database), and NomaUBL's seller and custom actions (an action not configured in NomaUBL is shown greyed). |
| **Correct** | *Reprocess in full*, *Fix the buyer*, *Validate the UBL*, *Mark reviewed* / *Clear the review mark*. |
| **Files** | *Download the UBL*, *Email the PDF*. |
| **⋯** | *Delete*, with everything NomaUBL keeps of the invoice (administrator). |

Each group lists only what NomaUBL offers on this invoice and what the user's roles allow — his Liberty role and his NomaUBL role, action by action —, each entry with a line saying what it does. An action that changes the invoice is confirmed first; each ends on NomaUBL's own answer, and a change reads the invoice again.

- **Set a status**, **Fix the buyer** and **Email the PDF** wait for NomaUBL's answer in their dialog: a refusal is said there, with everything typed kept. *Set a status* lets the reason and the expected action be reworded before they are sent. *Fix the buyer* searches the company at INSEE and picks the electronic address among those the PPF directory holds for its SIREN; it then says the resulting status, the validation errors left and whether the resend went through.
- **NomaUBL's seller and custom actions** are confirmed before they run, with the list of the calls they make; the result lists each call with its outcome.

### Tabs and the PDF \{#tabs\}

*Summary* (document, seller, buyer, delivery, payee, agent, payment, allowances and charges, totals — each a card), *Lines*, *VAT*, *Notes*, *History* and *Findings*, each tab with its count — the findings' count in red. *History* lists the lifecycle events one per line, each with its status tag, its rejection reason and expected action; an administrator may delete an event (the invoice's status then follows the last remaining event). *Findings* lists the validation findings with their level, rule and source.

**PDF** shows the readable PDF **beside the invoice**, each side scrolling on its own, with *Download the PDF* and *Hide the PDF*; the choice is kept in the browser for the next invoice. On a narrow screen the PDF comes under the tabs.

### The largest PDF \{#largest-pdf\}

The PDF reaches the page inside Liberty's answer, up to the size set on its endpoint: **Largest answer (MB)** of `invoice_pdf` — and of `vat_declaration_pdf` for the VAT declaration's CA3 —, under **Liberty Next → Data → Connectors → nomaubl**: 20 MB as delivered, blank for no limit (see [The call](../../liberty/framework/build/api-endpoints.md#call)). Beyond it, the page gives the PDF's size and says to open it in NomaUBL.

### The assistant knows the invoice \{#assistant\}

While an invoice is open, Liberty's [assistant](./overview.md#assistant) is told what it is looking at: its number and JD Edwards keys (document, type, company), its status and why, the expected action, the customer, the dates, the amounts and the number of findings. A question about "this invoice" needs no number.

---

## The invoice editor \{#editor\}

*New invoice* on the list, *Edit* and *Copy* on an invoice open the invoice editor. It needs a NomaUBL that serves its invoice logic; otherwise it says so.

Liberty draws the window — the sections listed on the left, each saying in a few words what it holds and marked *to fill* when a required value is missing, one section open at a time, the totals under the window. **NomaUBL's own code**, loaded from the environment, does the rest: reading the UBL into the form and writing it back, the line amounts, the VAT breakdown, the totals, and what the chosen *Entry form* shows, hides, defaults or requires. The UBL saved is therefore the one NomaUBL's own editor writes.

The sections are NomaUBL's: the keys (document number, type and company — for a new invoice only), the header, the seller (from the installation's [UBL defaults](../ubl-tools/ubl-defaults/overview.md)), the customer (a company found by name, SIREN or SIRET, and the directory's electronic addresses), delivery, payment, discounts and surcharges, notes, the lines with their details, the VAT summary and the totals. A **discount on the whole document** can be given as a percentage: one discount per VAT rate, computed on the lines of that rate and following them when they change.

**Save the invoice** stores it through NomaUBL, which refuses an invoice the platform already processed. The editor is given to the operator and administrator roles.

What Liberty adds to the editor — a new invoice started blank or from a template, lines started from the items, the customer or supplier from the address book, the *Integration* section, the ERP's tax codes and accounts on the lines, the sending to the ERP when saved, the ERP's number and supplier invoices entered by hand — is described in [Invoicing from Liberty](./invoicing.md).

---

## E-Documents \{#e-documents\}

The archive, documented in NomaUBL: [E-Documents](../application/edocuments.md). The screen opens on NomaUBL's own list view (`documents`, read as for the invoices), with one period at the top on the archive date or the document date. NomaUBL filters, sorts and counts (*first 500 of 12 480*); each filter takes its operator, and *empty* / *not empty*.

A row opens the document's form: **Summary** (NomaUBL's fields, the status as a coloured tag), **Source XML** and **UBL**, each shown as code with *Copy* and *Download*. The row menu offers, to who may run each entry:

| Entry | What it does |
|---|---|
| **Change the transaction type** | The transaction type picked in NomaUBL's list; the status and the platform are untouched. Needs `invoice.edit-ubl` in the user's NomaUBL role. |
| **Edit the UBL** | The UBL as text, saved through NomaUBL, which validates it again: the status and each validation finding stay on screen once the form is closed. Refused on an invoice the platform already processed. Needs `invoice.edit-ubl`, as the *UBL* tab's edit. |
| **Download the converted file** | The file the template converts the UBL to (CII…). |
| **Extract and process again** | Confirmed first: the document is extracted into the input folder of its template and processed again, replacing what NomaUBL holds for it. A warning from NomaUBL — a document already processed is ignored — is said as a warning. |

---

## Access

| Role | E-Invoicing | E-Documents |
|---|---|---|
| E-invoicing reader | The list, the invoice window, the PDF | The list, the form, *Download the converted file* |
| E-invoicing operator | + the actions, the selection actions, the invoice editor | as the reader |
| E-invoicing administrator | + *Delete*, deleting a history event | + every row menu entry |

See [Roles](./setup.md#roles). Each action is offered only when the user's NomaUBL role grants its key too, and NomaUBL checks it again on its side — see [Actions follow the user's NomaUBL role](./setup.md#nomaubl-rights).

---

## Tips & best practices

- **Filter with the stages, then tick.** A stage click narrows the list to what needs the same action; *Resend* or *Mark reviewed* then takes the whole selection.
- **Step through the rows** instead of going back to the list: the arrow keys move from one invoice to the next in the list's order.
- **Leave the PDF beside the invoice** while checking a series: the choice is kept for the next invoice.
