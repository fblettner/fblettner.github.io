---
title: E-Invoicing
description: "The day-to-day NomaUBL invoice list — one period on the update, issue or archive date, the direction, the stages, advanced filters, paged by NomaUBL; resend, reprocess or mark reviewed a selection; the rules every resend and reprocess follows."
keywords: [NomaUBL, e-invoicing, invoices, list, filter, period, direction, stages, status, resend, reprocess, mark reviewed, selection actions, RFE, Réforme de la Facturation Électronique, JD Edwards, SAP, NetSuite, custom ERP]
---

# E-Invoicing

**Daily → E-Invoicing** lists the invoices NomaUBL holds, issued and received, with their status. It is the central operational page of NomaUBL for the *Réforme de la Facturation Électronique* (RFE): filter by period, direction and stage, open an invoice, act on one or on a selection — resend it to the Plateforme Agréée, reprocess it, mark it reviewed.

The page applies regardless of source system — JD Edwards, SAP, NetSuite or a custom ERP. Every invoice listed here was recorded in NomaUBL's database after going through the processing pipeline. NomaUBL filters, sorts and counts; a row opens the [invoice window](./invoice-detail.md).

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

## Toolbar

Above the list: the **period**, the **direction** and **Exclude reviewed errors**; then the **stages** with their counts, and the **Advanced filters** panel. The grid's own bar follows: **New invoice** (to the roles allowed to create invoices, `invoice.create` — see [Create / Edit an invoice](./invoice-actions.md#create-invoice)), the search box, **Run**, the view picker, **Filters**, **Group**, **Columns** and **Export**.

### Period

One period, read on one date — see [Date basis](#date-basis). The list opens on the invoices **updated in the last 30 days**. A list opened from a dashboard, a figure or a VAT drill-down takes what that figure counts — its period and date, its direction, its statuses, its company — so the count on E-Invoicing matches the count you came from; a link that names no period shows every date.

### Date basis \{#date-basis\}

The period picker says **which date the period is read against**.

| Value | Date | When to use |
|---|---|---|
| **Updated** *(default)* | The last time the invoice was modified in NomaUBL. | Day-to-day operations. |
| **Issued** | The date printed on the invoice itself (BT-2 from the UBL). | Reconciling against the [VAT Declaration](./vat-declaration.md) page or any external system that keys off the issue date. |
| **Archived** | The date the document was processed into the archive. | Reconciling against the [IT dashboard](./tech-dashboard.md) and the processing reports. |

NomaUBL filters on one date at a time: two periods set at once (an update period and an issue period, say) are refused with *keep one period*.

### Direction \{#direction-chip\}

A selector next to the period: **Issued (sales)** *(default)*, **Received (purchases)** or **Issued and received**.

| Value | Effect |
|---|---|
| **Issued (sales)** | Only the invoices sent to customers (`UHDRIN = '2'`). |
| **Received (purchases)** | Only the supplier invoices — pulled from the PA (see [Sync → Fetch Input → PA inbound](../sync/fetch-input.md) and the bundled `received-ubl` document) or entered by hand (see [Supplier invoices entered by hand](./invoicing.md#supplier-invoices)). |
| **Issued and received** | No direction filter — both are listed. |

The selector resolves against the `UHDRIN` flag stored on each row — a template's *Direction* change does not re-classify historical rows, so the result is stable over time. On a received row, the party columns read the supplier (`AccountingSupplierParty`), not the customer. The status workflow and the columns are otherwise identical; the invoice window knows the direction of each invoice and offers only what goes with it — the seller's actions on an issued invoice, the buyer's statuses on a received one (see [Set a status](./invoice-actions.md#set-status)).

### Exclude reviewed errors \{#exclude-reviewed\}

The **Exclude reviewed errors** checkbox, next to the direction, hides the rows already marked *Reviewed* that still sit in an error status (`errorTech` / `errorBusiness` groups of the [statuses template](../configuration/system/statuses.md)), so the list keeps only the errors nobody has looked at yet. Reviewed rows in any other status stay listed. It is ticked by default; a list opened from a dashboard ([Billing overview](./billing-overview.md), [Statistics](./statistics.md), [Operations](./dashboard.md#exclude-reviewed)) takes the dashboard's choice. The `GET /api/invoices` endpoint takes the same filter as `excludeReviewedErrors=true`.

### Status by stage \{#status-by-stage\}

The stages row groups the statuses of the period into the five stages of the [Statistics](./statistics.md#stages) dashboard — **To correct**, **Decision needed**, **Processing**, **At the platform**, **Completed** — plus **Other** when a status outside these groups has invoices. Each stage is a pill with its colour and its count for the period, the direction and the *Exclude reviewed errors* choice.

| Gesture | Effect |
|---|---|
| Click on the stage name | Filters the list on every status of the stage. |
| Click on the arrow **▾** | Picks some of the stage's statuses, each with its count. |

A dashboard click (a queue, a stage, a status) lands on the list with the matching statuses already picked.

### Advanced filters \{#advanced-filters\}

The collapsible **Advanced filters** panel offers each filterable column — the document number, type and company, the party, the transaction type, the review mark, the status, the invoice type, the activity, the reason code, the send-to-PA flag… — with its operator: included or excluded values, empty or not empty, contains or equals. **Run** applies them; NomaUBL filters and counts on its side, so the total stays the one NomaUBL holds.

#### Filters on a list \{#list-filters\}

A column backed by a value list (status, transaction type, send-to-PA flag…) takes **several values at once**, with an operator:

| Operator | Rows kept |
|---|---|
| **include** *(default)* | The value is one of the selected values. |
| **exclude** | The value is none of the selected values. |
| **is empty** | The field has no value. No value to pick. |
| **is not empty** | The field has any value. No value to pick. |

*include* with three statuses returns the union of the three; *exclude* returns every other row. A [saved view](./saved-views.md) keeps the operator with the values.

---

## Invoice list \{#list\}

The table shows one row per invoice, the most recent document number first; a click on a column header sorts on it.

The screen opens on the **`invoices` list view** of [List Views](../configuration/list-views.md): its columns in their order, their titles and widths, its sort, its value lists shown as `code · label`. The view is read from NomaUBL when the screen opens (kept five minutes); a [saved view](./saved-views.md) of the user's own still wins, and when NomaUBL cannot be reached the screen opens on its default columns.

The status is drawn as a coloured tag from NomaUBL's status groups — red an error or a refusal, orange what waits for a correction, blue in flight, green approved or ended.

### Default columns

| Column | Description |
|---|---|
| **DOC** / **DCT** / **Company** | The invoice's keys: document number, document type and company, each type and company with its label. |
| **UBL number** | The invoice number as it appears in the generated UBL document. |
| **Issued** | BT-2 from the UBL. |
| **Updated** | The last change in NomaUBL, with the time of day. |
| **Party number** / **Party name** | The counterparty: the customer on a sale, the supplier on a purchase. |
| **Bar code** | The transaction type (B2B, B2C, B2G…) with its label. |
| **Total HT** / **Total TTC** | Totals excluding and including VAT. |
| **Review** | The review mark — *Waiting* (awaiting customer service) or *Reviewed*. Lit up when the row needs operator attention — a status the dispatcher could not auto-resolve, a manual edit flagged on save, or a downstream system marking the row for re-check. It also lights up for an invoice **Deposited (200) with reason `NON_TRANSMISE`**: not an error, but the recipient has no active reception address, so the operator must forward it manually. An invoice **corrected by hand** — saved from the invoice editor or repaired with *Fix the buyer* — is flagged *Reviewed* as soon as the validation that follows raises no error, whatever its status. |
| **Status** | Status tag — code and label, coloured by group. |
| **Invoice type** | The UBL type code (380 commercial invoice, 381 credit note…). |
| **Country** | ISO 3166 two-letter code of the counterparty (`FR`, `DE`, `BE`, `US`…), captured at insert from the UBL — buyer country on sales, supplier country on purchases. Drives the country-group classification used by the [VAT Declaration](./vat-declaration.md) page. |
| **Activity code** | The activity recorded at ingestion (Stores, Central…). |
| **Due date** | The due date recorded at ingestion. |
| **Reason code** / **Reason** / **Action code** / **Action** | The platform's rejection reason and expected action, when it returned them. |
| **Send to PA** | Destination of the invoice: *For the platform*, *Not for the platform* or *Held for review before sending*. |

Columns are added, removed or renamed in the `invoices` list view ([List Views](../configuration/list-views.md)); the **Columns** button of the grid shows or hides them for the user.

### Paged by NomaUBL \{#paging\}

The list reads **500 invoices a page** and asks NomaUBL for the next ones: every invoice can be reached, the total is the one NomaUBL counts, and a sort applies to everything NomaUBL holds — not only to the rows on screen. The grid's own tools — search, group, columns, export, a chart of the rows — work on the page read.

### Opening an invoice

A click on a row opens the [invoice window](./invoice-detail.md) over the list, with previous / next to step through the rows in the list's order. **Back** returns to the list as it was left.

---

## Actions on ticked invoices \{#selection-actions\}

Ticking invoices shows a button per action above the list, each counting the ticked invoices NomaUBL would take:

| Button | Offered for | What happens |
|---|---|---|
| **Resend** | Invoices NomaUBL may send again | Confirmed, then a window follows NomaUBL's job: processed, succeeded, failed. **Cancel** stops before the next invoice (those already sent stay sent); **Run in background** lets it go on and tells the user when it ends. |
| **Mark reviewed** | Invoices in a technical or business error | They leave the errors to handle. The notice says how many were marked and how many were left as they were (no longer in error). |
| **Reprocess** | Deposited invoices (200) or invoices whose validation failed (9905), on a template that allows it | Confirmed, then NomaUBL's run is followed in a window; **Run in background** lets it go on. |

The list is read again when the action ends. Each button needs its key in the user's NomaUBL role — *Resend* and *Reprocess* `invoice.resend`, *Mark reviewed* `invoice.review` — see [Access](#access).

### Mark reviewed \{#mark-reviewed\}

Customer service marks the invoices in error it has handled as **reviewed**, so they leave the error counts and lists while *Exclude reviewed errors* is ticked. The invoice keeps its status.

- **From the list** — tick the invoices, then **Mark reviewed**. A confirmation says they *leave the errors to handle*; only invoices still in error are marked.
- **From the invoice window** — **Correct → Mark reviewed** sets the mark, **Correct → Clear the review mark** clears it and brings the invoice back among the errors to handle; each after a confirmation. A *Reviewed* tag shows next to the invoice number while the mark is set.

Both require the *Mark reviewed* action (`invoice.review`) on the [Roles](../configuration/security/roles.md) page. The mark is the **Review** column (`UHALRTPSD`).

### Bulk resend \{#bulk-resend\}

**Resend** sends the whole selection to the [Plateforme Agréée](../configuration/system/einvoicing.md) in one action, one invoice after the other, through the progress window (live counters, *Cancel*, *Run in background*). The button counts and sends only the ticked invoices that can be resent under the [resend rules](#resend-reprocess-rules) — not a *Do not send* document type, not a *Validation failed* (`9905`), not a status the platform already processed. Such a row can still be ticked for a reprocess or a review. The server applies the same rules to each invoice of the batch.

### Reprocess \{#reprocess\}

**Reprocess** appears when the ticked rows include invoices eligible for reprocessing. Reprocessing is a **reprint**: for an invoice the platform **deposited but did not transmit** (status 200, reason `NON_TRANSMISE`), it regenerates the readable PDF / XML and the UBL file from the source archived at first processing (the source XML of an XML-source document, the XML produced by the conversion of a PDF-source document), into the output and burst folders. Nothing changes in the database and the UBL is not validated again — the stored e-invoice, including a later *Fix the buyer* correction, stays the reference, and its validation results are kept. The invoice keeps its current status, a *Retraitement* entry is added to its history, nothing is re-sent to the platform, and each invoice is reprocessed only once. Only invoices on a document with **Allow reprocess** enabled (an XML- or PDF-source document — see [Documents](../management/documents.md)) are eligible; the others are ignored in the selection. The same run is available from the [IT dashboard](tech-dashboard.md#to-reprocess) and the command line.

The selection also covers **validation failures**: an invoice in *Validation failed* (`9905`) on a template with **Allow full reprocess** enabled is **reprocessed in full** — enrichment queried again, UBL regenerated, validated and sent to the PA when the template and document type say so; the history is kept and a new cycle starts. The invoice window offers the same full reprocess through **Correct → Reprocess in full** on a `9905`.

Several invoices are reprocessed as **one batch per template**, in the background with its live log: their sources are staged in a working folder, the *Max threads* global setting bounds the parallelism and an invoice is never processed twice. A single invoice still runs on its own.

---

## Resend and reprocess rules \{#resend-reprocess-rules\}

The server checks these rules on every resend and every reprocess, whatever starts it: the invoice window, the list selection, the [IT dashboard](tech-dashboard.md#send-failed) cards, an [Auto-retry](../sync/scheduled-jobs/auto-retry.md) job, the command line or the [API](/nomaubl/api-reference).

### Resend — the stored UBL sent to the PA again

| Condition | Rule |
|---|---|
| **Status** | Accepted for any internal `99xx` status except `9905`, `9911` and `9913`: `9900`, `9901`, `9902`, `9903`, `9904`, `9906`, `9907`, `9912`… Refused for `9905` (*Validation failed*): a UBL that failed validation is never sent — correct the invoice (edit, Fix the buyer) or run a full reprocess first. Refused for every standard platform status — any numeric code that does not start with `99` (`1`, `8`, `10`, `43`, `45`, `48`, `200`, `213`…) — and for `9911` / `9913`, stages the platform has already accepted. |
| **Reason code** | Not checked. |
| **Document type** | Refused when the send flag of the [document type](../configuration/system/document-types.md) is *Do not send* (`FEEV10` = `2`). |
| **Stored UBL** | Refused when the invoice has no UBL stored in its header. |
| **User** | The *Resend to PA* action (`invoice.resend`) on the [Roles](../configuration/security/roles.md) page, and the invoice must be visible to the user. |
| **Endpoint** | The connector's send endpoint — for a self-billed invoice, its `import-selfbilled` endpoint when the connector defines one, as on the first send (invoice window and bulk resend alike). |

The invoice window offers **Platform → Resend to the platform** only when the server would accept it: user without the permission, *Do not send* document type, `9905`, status already processed by the platform all leave it out. A call made anyway (API, command line) ends with *Validation failed (status 9905) — correct the invoice before resending* or *Already processed by the PA (status …) — resend refused*.

A bulk resend — **Resend** on a selection, **Resend all** on the dashboard, an Auto-retry job — selects the invoices (by status for the dashboard and Auto-retry: `9904` by default, or a list such as `9904,9907`), then applies the same rules to each invoice.

The only opening in the protection is the [Fix the buyer](./invoice-detail.md#fix-buyer) repair of a *Rejected* (`213`) invoice for an addressing reason (`ADR_ERR`, `REJ_ADR`, `DEST_INC`), through its *Resend to the platform if the validation passes* option.

### Reprocess — two kinds, chosen from the status

| Kind | Status | Reason code | Document setting | Repeatable |
|---|---|---|---|---|
| **Reprint** — PDF and XML regenerated, nothing written to the database, no send | `200` | `NON_TRANSMISE` (exactly) | *Allow reprocess* = `Y` | No — once only: the `9912` marker left by the first reprint blocks a second one. |
| **Full reprocess** — regenerated with the enrichment queried again, validated, then sent when the settings say so | `9905` | Not checked | *Allow full reprocess* = `Y` | Yes |

Both kinds also require:

- the document recorded on the invoice (`UHTMPL`) still exists;
- that document has an **XML** or **PDF** source — a document with a UBL source cannot be reprocessed.

The send flag of the document type plays no part in the eligibility: a reprocess never sends by itself.

:::info[Any other status]
An invoice outside these rules — a `9904` for a reprint, a standard platform status for a resend — can only be moved on with **Set a status**. A `9905` is corrected, then validated again by the save or the full reprocess.
:::

### A new run of the source \{#source-rerun\}

A source often delivers the same invoice again: a JD Edwards job run a second time, a file dropped twice in a watched folder, a fetch that picks up the same document. Before processing it, the server looks at the invoice already recorded under the same keys (DOC, DCT, company):

| Invoice already recorded | What the new run does |
|---|---|
| Processed by the platform — any standard platform status, `9911`, `9913` | Skipped. **Replace** = *Y – Replace existing* is refused too: nothing overwrites an invoice the platform has processed. |
| Sent and awaiting the platform — `9903` *Sent to PA*, `9906` *Pending PA processing* | Skipped, not sent again: the platform would receive it twice. |
| Never reached the platform — any other internal `99xx` status: created or validated (`9900`–`9902`), `9904` *Send failed*, `9905` *Validation failed*, `9907` *PA import failed*… | Processed again and sent according to the settings, whatever **Replace** says. |
| Document type set to *Do not send* | **Replace** decides: *N – Skip duplicates* leaves it, *Y – Replace existing* replaces it. |

A skipped invoice is reported in two places: the run log (`document already sent, awaiting the platform — skipped, not sent again`, with the keys) and a warning on the invoice itself (*Document already sent, awaiting the platform — skipped (to send it again: Resend to the PA)*, shown in the interface language). A real resend stays available from the invoice window (**Platform → Resend to the platform**), within the [resend rules](#resend-reprocess-rules) above.

:::info[Platforms that take an invoice in two calls]
Some platforms take an invoice in two calls — the file is uploaded, then submitted (an endpoint chained with **Then endpoint**, see [Endpoint chaining](../configuration/api-connectors.md#endpoint-chaining)). When the second call fails, or the first answer lacks the id to chain on, the send fails: the invoice goes to `9904` *Send failed* with the cause, and can be resent.
:::

---

## Detail and actions

- [Invoice detail](./invoice-detail.md) — the window that opens on a row: key figures, actions grouped by purpose, Summary, Lines, VAT, Notes, History, Findings and the PDF beside.
- [Invoice actions](./invoice-actions.md) — *Set a status* (on the platform as CDAR, or in NomaUBL's database), *Payment received*, *Email the PDF*, the invoice editor (create / edit / copy) and the resend confirmation.
- [Invoicing](./invoicing.md) — new invoices started from a template, items, the address book, supplier invoices entered by hand, the sending to the ERP.

---

## Access \{#access\}

| Role | What it gives on E-Invoicing |
|---|---|
| **E-invoicing reader** | The list, the invoice window, the PDF, and what only reads: *Download the UBL*, *Validate the UBL*. |
| **E-invoicing operator** | + the actions on an invoice and on a selection, the invoice editor. |
| **E-invoicing administrator** | + *Delete*, and deleting a history event. |

**Reader, every application** reads the list and the invoice window as the e-invoicing reader does. Each action is offered only when the user's NomaUBL role grants its key too (`invoice.resend`, `invoice.review`, `invoice.create`, `invoice.status.pa` / `invoice.status.db`, `invoice.download`, `invoice.validate`…), and NomaUBL checks it again on its side — see [Roles](../configuration/security/roles.md). A user sees only the companies and directions his NomaUBL role allows.

---

## Tips & best practices

- **Start with the period.** The last 30 days on the update date is the morning view; switch the date to *Issued* for month-end reconciliation. Filters apply on top of the period.
- **The stages are the fastest filter.** *To correct* and *Decision needed* with a non-zero count are usually the right place to start when chasing exceptions; the arrow narrows the stage to one status. Then tick: *Resend* or *Mark reviewed* takes the whole selection.
- **The lifecycle (History tab) is the source of truth.** It records every status the invoice has been in, with messages, rejection reasons and expected actions — the place to investigate disputes or PA-side decisions.
- **Use the Platform menu.** The seller actions offered for `205` / `206` / `207` / `208` / `210` / `213` / `9904` / `9907` are the platform's recommended next step, one click when the connector is configured.
- **Set a status in the database only when needed.** A status written in NomaUBL's database alone desynchronises the local record from the PA. Reserve it for clean-up after restoring backups or for statuses the lifecycle sweep cannot catch.
- **Edit, then save** is the standard correction path — it rewrites the stored UBL, validates it again and re-submits it to the PA as the settings say.
- **Use Copy for recurring billing**, or an [invoice template](./invoicing.md#templates): every party, line and VAT field is filled; only the number, the dates and what changes need to be edited.
