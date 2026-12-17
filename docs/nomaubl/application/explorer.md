---
title: Data Explorer
description: "The NomaUBL Data Explorer — analyse the invoices without SQL in the model E-invoicing (NomaUBL and JD Edwards): NomaUBL's invoices with their documents, lifecycle, validation findings, lines, VAT and notifications, beside JD Edwards' address book, receivables and payables; eight delivered analyses and the E-invoicing overview dashboard; pivot, charts, exports, saved and shared analyses; the copy jobs when the databases are apart; another source application added through a connector."
keywords: [NomaUBL, Data Explorer, explorer, analysis, self-service, pivot, dashboard, chart, receivables, payables, address book, F0101, F03B11, F0411, deposited but unpaid, VAT by rate, rejections by reason, saved analysis, Excel export, PDF export, JD Edwards, SAP, NetSuite, custom ERP]
---

# Data Explorer

The **Data Explorer** analyses the invoices without writing SQL. Its model, **E-invoicing (NomaUBL and JD Edwards)**, reads NomaUBL's tables **in place** — read only — and puts the source application's own data beside them: the invoices deposited on the platform but still open in the receivables, the rejections by customer category, the days from issue to deposit, the VAT by rate and month. Fields go onto **Rows**, **Measures** and **Filters**; the result shows as a table, a pivot, a chart or detail rows; analyses are saved, shared and gathered into dashboards.

Access: **Daily → Data Explorer**. The Explorer itself — the shelves, the views, calculated fields, saving and dashboards — is described in Liberty Next's [Data Explorer](../../liberty/framework/explorer/overview.md) pages; this page describes the NomaUBL model and what comes with it.

---

## At a glance

<svg viewBox="0 0 1200 376" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nexp-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nexp-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nexp-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nexp-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="342" rx="14" fill="url(#nexp-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Data Explorer</text>
  <rect x="620" y="32" width="340" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="630" y="46.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">E-invoicing (NomaUBL and JD Edwards) ▾</text>
  <rect x="240" y="66" width="178" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="241" y="67" width="82" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="282.0" y="80.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Analyses (8)</text>
  <line x1="324" y1="71" x2="324" y2="83" stroke="#334155" strokeWidth="1"/>
  <text x="371.0" y="80.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Dashboards (1)</text>
  <rect x="426" y="66" width="42" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="447.0" y="80.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Find</text>
  <rect x="476" y="66" width="190" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="486" y="80.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Deposited but unpaid ▾</text>
  <rect x="880" y="66" width="80" height="22" rx="5" fill="url(#nexp-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="920.0" y="80.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Definition</text>
  <rect x="240" y="100" width="210" height="250" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <rect x="248" y="108" width="194" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="121.5" fill="#475569" fontSize="8.5" fontFamily="system-ui, sans-serif">Search fields…</text>
  <text x="250" y="146" fill="#4a9eff" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">▾ Invoices</text>
  <text x="250" y="166" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">▸ Documents (archive)</text>
  <text x="250" y="186" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">▸ Lifecycle events</text>
  <text x="250" y="206" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">▸ Validation findings</text>
  <text x="250" y="226" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">▸ Invoice lines</text>
  <text x="250" y="246" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">▸ VAT breakdown</text>
  <text x="250" y="266" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">▸ Notifications</text>
  <text x="250" y="286" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">▸ Party (JD Edwards)</text>
  <text x="250" y="306" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">▸ Receivables (JD Edwards)</text>
  <text x="250" y="326" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">▸ Payables (JD Edwards)</text>
  <rect x="460" y="100" width="500" height="28" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="470" y="118" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ROWS</text>
  <rect x="550" y="105" width="75" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="587.5" y="117.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Party · name</text>
  <rect x="460" y="134" width="500" height="28" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="470" y="152" fill="#4ade80" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MEASURES</text>
  <rect x="550" y="139" width="70" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="585.0" y="151.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Open amount</text>
  <rect x="626" y="139" width="56" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="654.0" y="151.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Invoices</text>
  <rect x="460" y="168" width="500" height="28" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="470" y="186" fill="#fb923c" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FILTERS</text>
  <rect x="550" y="173" width="75" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="587.5" y="185.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Status = 200</text>
  <rect x="631" y="173" width="103" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="682.5" y="185.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Open in JD Edwards</text>
  <rect x="460" y="210" width="500" height="24" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="470" y="225.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PARTY</text>
  <text x="670" y="225.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">OPEN AMOUNT</text>
  <text x="820" y="225.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">INVOICES</text>
  <rect x="460" y="238" width="500" height="24" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="470" y="253.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="670" y="253.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">€ 48 210</text>
  <text x="820" y="253.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">12</text>
  <rect x="460" y="266" width="500" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="470" y="281.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Beta SARL</text>
  <text x="670" y="281.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">€ 17 940</text>
  <text x="820" y="281.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">5</text>
  <rect x="460" y="294" width="500" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="470" y="309.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Gamma SAS</text>
  <text x="670" y="309.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">€ 6 120</text>
  <text x="820" y="309.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">2</text>
  <rect x="896" y="328" width="64" height="20" rx="5" fill="url(#nexp-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="928.0" y="341.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Run</text>
  <rect x="20" y="34" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="49" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The NomaUBL model</text>
  <text x="30" y="62" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">8 analyses, 1 dashboard</text>
  <line x1="200" y1="51.0" x2="620" y2="43" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nexp-arrow)"/>
  <rect x="20" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The entities</text>
  <text x="30" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the invoice is the hub</text>
  <line x1="200" y1="157.0" x2="250" y2="146" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nexp-arrow)"/>
  <rect x="20" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">JD Edwards' data</text>
  <text x="30" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">address book, AR, AP</text>
  <line x1="200" y1="307.0" x2="250" y2="300" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nexp-arrow)"/>
  <rect x="1000" y="60" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="75" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Definition</text>
  <text x="1010" y="88" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">shows or hides the shelves</text>
  <line x1="1000" y1="77.0" x2="960" y2="77" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nexp-arrow)"/>
  <rect x="1000" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Shelves</text>
  <text x="1010" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">rows, measures, filters</text>
  <line x1="1000" y1="167.0" x2="960" y2="150" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nexp-arrow)"/>
  <rect x="1000" y="270" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="285" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The result</text>
  <text x="1010" y="298" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">table, pivot, chart, Excel</text>
  <line x1="1000" y1="287.0" x2="960" y2="260" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nexp-arrow)"/>
</svg>

---

## The model \{#model\}

The model **E-invoicing (NomaUBL and JD Edwards)** has the invoice at its centre: every other entity joins it.

| Entity | What it holds |
|---|---|
| **Invoices** | One row per invoice (F564231): status, direction, dates, party, amounts (excl. VAT, incl. VAT, VAT). The hub the others join. |
| **Documents (archive)** | The archived source of each invoice (F564230): file, activity, routing, send flag, platform transaction. |
| **Lifecycle events** | Every status an invoice went through (F564235), with the reason and the expected action. |
| **Validation findings** | The validation and integration findings per invoice (F564236): level, source, rule, message. |
| **Invoice lines** | The lines of each invoice (F564233), when NomaUBL keeps them: quantity, unit price, line amount, allowance. |
| **VAT breakdown** | The VAT subtotals of each invoice (F564234): category, rate, taxable and VAT amounts. |
| **Notifications** | What NomaUBL's [notification rules](../management/notification-rules.md) recorded per invoice and recipient (F564253). |
| **Party (JD Edwards)** | The invoice's customer or supplier in JD Edwards' address book (F0101): name, search type, category codes. |
| **Receivables (JD Edwards)** | The issued invoice in JD Edwards' customer ledger (F03B11), its pay items summed: gross, open, due, paid or not. |
| **Payables (JD Edwards)** | The received invoice's voucher in JD Edwards' supplier ledger (F0411), its pay items summed: gross, open, due, paid or not. |

Each column is named by its label in the reader's language; a coded field shows its code, its label or both.

---

## Analyses and dashboard delivered \{#delivered\}

| Analysis | What it shows |
|---|---|
| **Invoices this month** | How many invoices were issued or received this month, and their amounts. |
| **Invoices by status and month** | Invoices per month of issue, by their current status. |
| **Deposited but unpaid** | Issued invoices deposited on the platform whose JD Edwards receivable is still open, by customer. |
| **E-invoicing status and payment** | Issued invoices by their platform status, across how JD Edwards says they are paid. |
| **Rejections by reason and customer category** | Refusals and rejections (statuses 210 and 213) by reason, across the party's JD Edwards category code 01. |
| **VAT by rate and month** | Taxable and VAT amounts of the issued invoices, per month and VAT rate. |
| **Days from issue to deposit** | The average and longest number of days between an invoice's date and its deposit on the platform (status 200), per month. |
| **Findings by rule** | Validation and integration findings of the last 30 days, by rule and severity. |

The **E-invoicing overview** dashboard gathers them: the month's invoices, the statuses per month, what is deposited but unpaid, the platform status against payment, the rejections, the VAT, the delays and the findings.

An analysis opens from **Analyses** or *Saved analyses…*, the dashboard from **Dashboards**; **Find** looks for one by its name or a word of its description. A delivered analysis is a starting point: changed and saved with **Save as**, the copy becomes the user's own — see [Saved analyses and dashboards](../../liberty/framework/explorer/saved-and-dashboards.md).

---

## Building an analysis \{#analysis\}

| Step | What to do |
|---|---|
| **Rows** | Click or drop a field to group by it — the customer, the month, the status, the company. |
| **Measures** | Click or drop a measure — an amount, a quantity; **+** counts the rows. |
| **Filters** | The funnel on a field, or a field dropped on the shelf: a status, a company, an open receivable. |
| **Period** | The date the period is read on, and the period. |
| **View** | Table, pivot, bars, lines, pie, KPI or detail rows; **Top** caps the groups shown; **Run** reads the result. |

The result exports to Excel or PDF, and saved analyses can be gathered into dashboards — see [Building an analysis](../../liberty/framework/explorer/analysis.md) and [Calculated fields](../../liberty/framework/explorer/calculated-fields.md).

---

## Its database \{#database\}

The model reads NomaUBL's tables through the `nomaubl_db` pool, pointed at the database where NomaUBL keeps them — usually JD Edwards' own; its schema `JDE` names where JD Edwards' address book, receivables and payables are (left out, the same schema as NomaUBL's). Setting up the pool is part of [installing the NomaUBL application](../installation/overview.md).

:::info[JDE-specific]
When NomaUBL's database cannot reach JD Edwards' at all (no shared database, no database link), the job **Copy JD Edwards' tables for the Explorer** copies the columns the Explorer reads from the `jdedwards` pool into the schema `JDE` of `nomaubl_db`. Before running it:

- map `JDE` on the pool to a schema of its own in NomaUBL's database — never JD Edwards' data schema; the job stops until it is mapped;
- give the pool's account, on that schema only, the rights to create tables, insert, delete and read.

Run the job once, then switch on its *Every night* schedule (02:00, off as delivered). The address book is read whole; the receivables and payables only for the rows changed since the last run. **Copy JD Edwards' tables for the Explorer (whole)** reads them whole on Sundays (03:00, off as delivered).
:::

---

## Another source application \{#other-source\}

The model is delivered for JD Edwards. With another source application — SAP, NetSuite, a custom ERP — its tables are added to the model through a connector, in Liberty Next's [model editor](../../liberty/framework/explorer/model.md), and joined to the invoices the same way: the receivable or the payable of each invoice, the customer or the supplier.

---

## Asked in plain language \{#assistant\}

On the Data Explorer page, the [assistant](./ai-capabilities.md) knows the model and the analysis on the canvas: *Save this as an analysis* or *Make a dashboard of these* need no further explanation. It queries the model with the user's own rights; the same tools answer Claude over [MCP](./claude-mcp.md).

---

## Access

The model is given to the predefined roles *E-invoicing reader*, *E-invoicing operator* and *E-invoicing administrator*, and to *Reader, every application* — see [Roles](../configuration/security/roles.md). Who may save a shared analysis or a dashboard is described in [Who sees what](../../liberty/framework/explorer/overview.md#access).

---

## Tips & best practices

- **Use the Data Explorer for questions across NomaUBL and JD Edwards**, such as invoices accepted but unpaid; keep the [dashboards](./billing-overview.md) for the day-to-day figures.
- **Start from a delivered analysis.** *Deposited but unpaid* or *Rejections by reason and customer category* already join the right entities.
- **Schedule the copy jobs before opening the Explorer to users** when the databases are apart: without them, the JD Edwards entities stay empty.
