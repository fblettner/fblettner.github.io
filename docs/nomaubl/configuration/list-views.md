---
title: List Views
description: "Edit the per-view column spec (labels, format, alignment, width, filter allow-list) for every NomaUBL list page — Invoices, Integration Errors, Processing Log, E-Reporting — and add new columns from the view's column catalog without writing code."
keywords: [NomaUBL, list views, spec, column catalog, DataTableV2, invoices, integration errors, processing log, e-reporting, listviewspec, advanced filters]
---

# List Views

The **List views** setting is the configuration page of the grids built on the shared data table — invoices, e-documents, e-reporting, the views of [Diagnostics](../application/diagnostics/overview.md), the scheduled jobs and their runs, the views of the [Developer reference](../references/developer.md) and the import preview of [Promotion](../management/promotion.md); the full list is under [Views](#view-selector). One JSON spec per view drives the column shape on each grid — labels, type, format, alignment, width, default sort and the filter-row allow-list — and is editable here without touching code.

A second concept lives next to the spec: the **column catalog**. Each view ships a catalog of every column the underlying tables can produce — the catalog is the source of truth for what is addressable, the spec picks a subset and presents it. Adding a column picks among the catalog's columns the list does not show yet.

:::info[Standard and saved views]
The spec of a view is the **Standard** layout of the list's view picker. On top of it, each user saves their own [views](../application/saved-views.md) — order, visibility and width of the columns, sort, filters, period — within the columns the spec offers. The **Width** set here is the column's default width.
:::

---

## At a glance

<svg viewBox="0 0 1200 470" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nllv-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nllv-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nllv-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nllv-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="18" width="760" height="422" rx="14" fill="url(#nllv-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Settings</text>
  <rect x="240" y="62" width="78" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="279.0" y="76.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">← Settings</text>
  <text x="330" y="77" fill="#94a3b8" fontSize="10.5" fontFamily="system-ui, sans-serif">Views &amp; UI</text>
  <text x="394.8" y="77" fill="#64748b" fontSize="10.5" fontFamily="system-ui, sans-serif">›</text>
  <text x="406.8" y="77" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">List views</text>
  <rect x="905" y="62" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="932.5" y="76.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Remove</text>
  <rect x="853" y="62" width="44" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="875.0" y="76.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Copy</text>
  <rect x="240" y="100" width="190" height="330" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="120" fill="#94a3b8" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">E-INVOICING</text>
  <rect x="248" y="128" width="174" height="34" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="256" y="142" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">E-documents</text>
  <text x="256" y="155" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">19 columns · doc</text>
  <rect x="248" y="168" width="174" height="34" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="256" y="182" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">E-reporting</text>
  <text x="256" y="195" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">11 columns · rgukid</text>
  <rect x="248" y="208" width="174" height="34" rx="6" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="256" y="222" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Invoices</text>
  <text x="256" y="235" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">22 columns · fedoc</text>
  <rect x="357" y="212" width="57" height="14" rx="7.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="385.5" y="222.2" fill="#fb923c" fontSize="7" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Own layout</text>
  <text x="252" y="258" fill="#94a3b8" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">DIAGNOSTICS</text>
  <rect x="248" y="266" width="174" height="34" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="256" y="280" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Failures</text>
  <text x="256" y="293" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">11 columns</text>
  <rect x="248" y="306" width="174" height="34" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="256" y="320" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Processing log</text>
  <text x="256" y="333" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">6 columns · eventDate</text>
  <text x="252" y="356" fill="#94a3b8" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">JOBS</text>
  <rect x="248" y="364" width="174" height="34" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="256" y="378" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Scheduled jobs</text>
  <text x="256" y="391" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">9 columns · kind</text>
  <text x="442" y="116" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">Invoices</text>
  <rect x="826" y="102" width="134" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="893.0" y="116.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Use NomaUBL's layout</text>
  <rect x="442" y="126" width="165" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="493.0" y="141.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Sort and sizes</text>
  <rect x="545" y="127" width="61" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="575.5" y="141.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Columns</text>
  <rect x="442" y="162" width="518" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="452" y="179.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">COLUMN</text>
  <text x="552" y="179.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ENGLISH</text>
  <text x="628" y="179.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FRENCH</text>
  <text x="700" y="179.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TYPE</text>
  <text x="752" y="179.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">WIDTH</text>
  <text x="810" y="179.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">HIDDEN</text>
  <text x="872" y="179.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FILTER</text>
  <rect x="442" y="194" width="518" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="452" y="210.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">statusCode</text>
  <text x="552" y="210.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Status</text>
  <text x="628" y="210.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Statut</text>
  <text x="700" y="210.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">badge</text>
  <text x="752" y="210.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">90</text>
  <rect x="810" y="199.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="821.0" y="210.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <rect x="872" y="199.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="883.0" y="210.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="442" y="224" width="518" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="452" y="240.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">customerName</text>
  <text x="552" y="240.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Customer</text>
  <text x="628" y="240.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Client</text>
  <text x="700" y="240.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">string</text>
  <text x="752" y="240.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">180</text>
  <rect x="810" y="229.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="821.0" y="240.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <rect x="872" y="229.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="883.0" y="240.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="442" y="254" width="518" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="452" y="270.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">grossAmount</text>
  <text x="552" y="270.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Total</text>
  <text x="628" y="270.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Total TTC</text>
  <text x="700" y="270.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">amount</text>
  <text x="752" y="270.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">120</text>
  <rect x="810" y="259.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="821.0" y="270.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <rect x="872" y="259.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="883.0" y="270.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <rect x="442" y="284" width="518" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="452" y="300.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">logPaUuid</text>
  <text x="552" y="300.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">PA UUID</text>
  <text x="628" y="300.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">UUID PA</text>
  <text x="700" y="300.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">string</text>
  <text x="752" y="300.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">200</text>
  <rect x="810" y="289.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="821.0" y="300.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="872" y="289.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="883.0" y="300.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="442" y="320" width="72" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="478.0" y="334.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Add row</text>
  <rect x="522" y="320" width="72" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="558.0" y="334.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Bulk edit</text>
  <rect x="602" y="320" width="72" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="638.0" y="334.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Up / Down</text>
  <rect x="20" y="110" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="125" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Lists grouped as in NomaUBL</text>
  <text x="30" y="138" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">columns · default sort</text>
  <line x1="200" y1="127.0" x2="248" y2="130" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nllv-arrow)"/>
  <rect x="20" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Own layout</text>
  <text x="30" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">this installation's columns</text>
  <line x1="200" y1="267.0" x2="300" y2="250" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nllv-arrow)"/>
  <rect x="1000" y="90" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="105" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Back to the standard</text>
  <text x="1010" y="118" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">NomaUBL's own layout</text>
  <line x1="1000" y1="107.0" x2="950" y2="113" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nllv-arrow)"/>
  <rect x="1000" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Two stages</text>
  <text x="1010" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">sort and sizes · columns</text>
  <line x1="1000" y1="177.0" x2="607" y2="138" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nllv-arrow)"/>
  <rect x="1000" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">One row per column</text>
  <text x="1010" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">labels, type, width, filter…</text>
  <line x1="1000" y1="267.0" x2="950" y2="240" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nllv-arrow)"/>
  <rect x="1000" y="350" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="365" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Add, move, remove</text>
  <text x="1010" y="378" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">from NomaUBL's columns</text>
  <line x1="1000" y1="367.0" x2="674" y2="331" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nllv-arrow)"/>
</svg>

---

## Views \{#view-selector\}

Access: **Setup → Administration → Settings → Views & UI → List views** — also the *List Views* stage of the [NomaUBL database](./database-connectors/nomaubl.md). The lists are shown on the left, grouped by the part of the application that shows the grid, each with its number of columns and default sort; those with a layout of their own are marked **Own layout**. The list picked opens beside, in two stages: **Sort and sizes** and **Columns**.

| Group | List | Grid driven | Property |
|---|---|---|---|
| **E-invoicing** | **E-Documents** | [E-Documents](../application/edocuments.md) list | `view.documents` |
| | **E-Reporting** | [E-Reporting](../application/ereporting.md) | `view.ereporting` |
| | **Invoices** | [E-Invoicing](../application/invoices.md) list | `view.invoices` |
| **Diagnostics** | **Failures** | [Failures](../application/diagnostics/failures.md) view of Diagnostics | `view.errors` |
| | **Integration Errors** | [Integration errors](../application/diagnostics/integration-errors.md) view of Diagnostics | `view.integrationErrors` |
| | **Processing Log** | [Processing log](../application/diagnostics/processing-log.md) view of Diagnostics | `view.processingLog` |
| | **Server Log** | [Server log](../application/diagnostics/server-log.md) view of Diagnostics | `view.serverLog` |
| **Jobs** | **Job Runs** | Run history of a scheduled job | `view.jobRuns` |
| | **Scheduled Jobs** | [Scheduled jobs](../sync/scheduled-jobs/overview.md) grid | `view.scheduledJobs` |
| **Documentation & administration** | **API Operations** | [Developer](../references/developer.md#api) *API* view | `view.apiOperations` |
| | **Configuration Keys** | [Developer](../references/developer.md#configuration) *Configuration* view | `view.configKeys` |
| | **Data Dictionary** | Columns grid of the [Developer](../references/developer.md#tables) *Tables* view | `view.dataDictionary` |
| | **Promotion Plan** | Import preview of [Promotion](../management/promotion.md) | `view.promotionPlan` |
| | **Schematron Rules** | Rules grid of the [Schematrons](../references/schematrons.md) page | `view.schematronRules` |

### Value lists by default \{#value-lists\}

Out of the box, the **Invoices**, **E-Documents**, **Integration Errors** and **E-Reporting** views show labels for their coded columns — document types, companies, activity codes, processing categories, review, invoice types, countries, reason codes — picked from [reference](./reference-lists.md) or [custom lists](./custom-lists.md#ready-made-lists) in their filters, with the same column names across pages (*Party Number*, *Party Name*). E-Documents also has the status, document type, reason, due date, UBL number and template columns, with their filters. An instance that has saved its list views keeps them.

The **Excel / CSV exports** of these grids write such a column as `code — label`, as shown on screen.

The list chosen for a coded column of the **Invoices**, **E-Documents** and **Integration Errors** views also gives its labels to that field in the [Explorer](../application/explorer.md).

**Own layout** marks a list whose layout is stored on `db-nomaubl` (`view.<name>`); the others use NomaUBL's bundled layout. **Use NomaUBL's layout** drops the list's own layout: the grid falls back to the standard one.

---

## Columns \{#column-rows\}

The **Columns** stage shows the columns of the list in a grid, one line per column, in their order on screen:

| Column | Description |
|---|---|
| **Column** | One of the columns NomaUBL offers for this list. Set when the column is added, then locked. |
| **English label** · **French label** | The labels of the grid header, the French one when the interface is in French. Blank: NomaUBL's own labels. |
| **Type** · **Format** | Type (`string`, `number`, `date`, `datetime`) and optional renderer (`date`, `datetime`, `amount`, `percent`, `badge`). Blank: NomaUBL's own type. |
| **Align** | Blank: as the type says. |
| **Width** | In pixels; blank fits the content. It is the column's default width, the one **Reset widths** returns to. |
| **Hidden** | The column is in the list but hidden (still queryable). |
| **Filter** | Offered in the list's [Advanced Filters](#advanced-filters-panel), read again from the server. |
| **Wrap** | Long values wrap on several lines. |
| **Value list** | A [reference](./reference-lists.md) or [custom list](./custom-lists.md): each code is shown with its label and its codes are offered in the filter. |

Lines are changed one by one through their form or all at once with **Bulk edit**; a line's menu moves it up or down, or removes it. **+ Add row** adds one of the columns NomaUBL offers for the list and does not already show — its labels and type are NomaUBL's when left blank. A change starts from the column as it stands: the fields not changed keep their value.

The columns NomaUBL offers for a list come from the server and are not edited here. Adding a truly new column (one the server does not know how to read) requires a change of NomaUBL itself.

---

## Sort and sizes \{#defaults-row\}

The **Sort and sizes** stage holds the settings of the list outside its columns:

| Field | Description |
|---|---|
| **Sorted by** · **Order** | The column the list is sorted on when it opens, ascending or descending. |
| **Rows per page** | Initial page size of the grid. Persists as `defaultPageSize`. |
| **Rows read at most** | What the server sends at most per reading; the grid filters, sorts and pages within it. Persists as `maxRows`. |

When the cap is reached during a run, the page toolbar shows an `X / Y rows` notice next to the Run button — a hint to narrow the date range or the *Advanced Filters*. The notice is informational; the page keeps working.

---

## Advanced Filters panel \{#advanced-filters-panel\}

The spec's `filter: true` allow-list seeds a second UI on the destination page: the **Advanced Filters** panel — a collapsible panel keyed by spec column name with per-column operator pickers (`contains`, `equals`, `≠`, `<`, `≤`, `>`, `≥`, `between`, `empty`, `not empty`). The panel emits a draft state; an explicit **Run** button commits it as `appliedFilters` so typing does not spam the back-end.

The list of operators offered per column depends on the catalog entry's filter behaviour:

| Catalog `filterKind` | Operators offered |
|---|---|
| `exact` | `equals`, `≠`, `empty`, `not empty`. |
| `LIKE` | `contains`, `equals`, `≠`, `empty`, `not empty`. |
| `inList` | *include* (`=`), *exclude* (`≠`), *is empty* (`∅`), *is not empty* (`≠∅`) — multi-pick for include and exclude. |
| `between` | `<`, `≤`, `>`, `≥`, `between`. Applies to numeric and date columns. |

Marking a column **Filter** = off in the spec keeps it visible in the grid but removes its chip from the panel; useful for read-only fields the operator does not need to query.

### refList columns — multi-select picker

A column can be bound to a reference list — either a regulated one from [Reference Lists](./reference-lists.md) (statuses, currencies, country codes, …) or an operator-defined one from [Custom Lists](./custom-lists.md). Setting `refList: <list-name>` on the column spec is all that is needed: cell renderer, per-column filter dropdown and *Advanced Filters* multi-select picker switch on automatically.

When the catalog or the spec declares a column as a reference list (`refList: …`) — the *statuses* picker on Invoices, the *eReporting statuses* on E-Reporting, any custom list — the Advanced Filters panel and the per-column filter row both render a **multi-select picker** instead of a single dropdown. Each row in the picker is a toggle (`code — label`), the trigger shows `N selected` past the inline cap, and a `✕` button on the right resets the selection in one click without opening the popover.

The multi-select selection is encoded as comma-joined in `OpFilter.a` (e.g. `200,210,9907`); on the server side, the catalog's `filterInList` flag splits it into an `IN (?,?,?,?,?)` clause, so picking three statuses really does return the union — not a `LIKE` over the joined string.

An **operator button** precedes the picker, in the panel and in the column filter row: *include* (`=`, the default) gives the `IN` clause above; *exclude* (`≠`) gives `NOT IN` and keeps the rows with no value (`col IS NULL OR col NOT IN (…)`); *is empty* (`∅`) and *is not empty* (`≠∅`) hide the picker. *include* with nothing picked is no filter. A saved view stores the operator with the values; one saved with the values alone reads as *include*.

The `between` operator on a date / number / text column widens the column to fit both operand inputs (`BETWEEN_COL_WIDTH = 340px`) so the two fields render side by side rather than truncating. Switching back to a single-operand operator snaps the column to its spec width on the next render.

---

## Schema reference

The spec file looks like this (excerpt):

```json
{
  "name": "view.invoices",
  "defaultSort": [{"column": "creationDate", "direction": "desc"}],
  "columns": [
    {
      "name": "statusCode",
      "label": "Status",
      "labelFr": "Statut",
      "type": "string",
      "format": "badge",
      "align": "left",
      "width": 90,
      "visible": true,
      "filter": true
    },
    {
      "name": "customerName",
      "label": "Customer",
      "labelFr": "Client",
      "type": "string",
      "width": 180,
      "visible": true,
      "filter": true
    }
  ]
}
```

The `name` joins with the catalog entry that has a matching key; everything else on the row is presentation. A save writes the same shape under `db-nomaubl.view.<name>`; **Use NomaUBL's layout** removes it.

---

## Tips & best practices

- **Start with the bundled default.** Each view ships a curated default; modify only when an operator-specific need surfaces. *Own layout* tells which lists drifted from the shipped configuration.
- **Use the catalog before requesting code changes.** When a column the operator wants is already in the catalog (e.g. `logBusinessUnit`, `logDueDate`), **+ Add row** on the Columns stage solves it in a few clicks. Reach for a code change only when the column is not in the catalog.
- **Keep the filter allow-list small.** Marking every column `filter: true` clutters the Advanced Filters panel — limit the allow-list to the columns operators actually query.
- **Set widths on the columns that benefit from them.** Status badges, dates, codes have natural widths; long strings should be left without a width so they take whatever room is left. `width` is also the column's CSS `min-width` — a too-large value cramps the rest of the grid.
- **Hidden ≠ removed.** *Hidden* keeps the column queryable by the Advanced Filters panel. Use it for technical fields the operator filters on but does not need to read.
