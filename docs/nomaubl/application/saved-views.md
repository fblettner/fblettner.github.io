---
title: Saved views
description: "NomaUBL saved views: every list opens on the layout NomaUBL's list views set (columns, order, titles, widths, sort, row cap); the Views menu saves the current display under a name (columns, widths, sort, filters, grouping, the choices above the list), brings back a shared view or one's own, and resets to the delivered layout."
keywords: [NomaUBL, saved views, list views, shared views, the application's view, reset to shipped, column width, invoices, documents, scheduled jobs, e-reporting, diagnostics, JD Edwards, SAP, NetSuite, custom ERP]
---

# Saved views

Every list of NomaUBL — E-Invoicing, E-Documents, e-reporting, the diagnostics, the scheduled jobs and the other grids — has a **Views** menu in its toolbar. It saves the current display of the list under a name and brings it back in one click. Each user's views are kept on the server: they follow the user from one browser or device to another.

The lists of invoices, documents and scheduled jobs open on **the application's view**: the layout set in NomaUBL's [List views](../configuration/list-views.md).

---

## At a glance

<svg viewBox="0 0 1200 300" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nsvw-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nsvw-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nsvw-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nsvw-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="262" rx="14" fill="url(#nsvw-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">E-Invoicing</text>
  <rect x="240" y="62" width="57" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="268.5" y="76.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Views ▾</text>
  <rect x="303" y="62" width="57" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="331.5" y="76.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Filters</text>
  <rect x="366" y="62" width="47" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="389.5" y="76.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Group</text>
  <rect x="419" y="62" width="57" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="447.5" y="76.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Columns</text>
  <rect x="482" y="62" width="52" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="508.0" y="76.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Export</text>
  <text x="960" y="77" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">1 240 rows</text>
  <rect x="240" y="96" width="720" height="24" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="111.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">INVOICE</text>
  <text x="370" y="111.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CUSTOMER</text>
  <text x="500" y="111.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ISSUE DATE</text>
  <text x="620" y="111.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">AMOUNT</text>
  <text x="730" y="111.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">STATUS</text>
  <rect x="240" y="124" width="720" height="24" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="139.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">FA-2026-00123</text>
  <text x="370" y="139.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="500" y="139.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">02/12/2026</text>
  <text x="620" y="139.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">1 250,00</text>
  <rect x="730" y="128.0" width="51" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="755.5" y="139.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Refused</text>
  <rect x="240" y="152" width="720" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="167.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">FA-2026-00124</text>
  <text x="370" y="167.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Beta SARL</text>
  <text x="500" y="167.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">03/12/2026</text>
  <text x="620" y="167.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">890,00</text>
  <rect x="730" y="156.0" width="56" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="758.0" y="167.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Approved</text>
  <rect x="240" y="180" width="720" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="195.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">FA-2026-00125</text>
  <text x="370" y="195.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Gamma SAS</text>
  <text x="500" y="195.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">03/12/2026</text>
  <text x="620" y="195.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">4 300,00</text>
  <rect x="730" y="184.0" width="127" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="793.5" y="195.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Pending at the platform</text>
  <rect x="240" y="88" width="285" height="176" rx="8" fill="#0d1220" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="250" y="96" width="60" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="280.0" y="109.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Save as…</text>
  <rect x="316" y="96" width="98" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="365.0" y="109.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Reset to shipped</text>
  <line x1="240" y1="124" x2="525" y2="124" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="140" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SHARED</text>
  <text x="252" y="158" fill="#4a9eff" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">✓ The application's view</text>
  <rect x="465" y="147" width="49" height="14" rx="7.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="489.5" y="157.2" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">default</text>
  <text x="264" y="171" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">as NomaUBL's list view sets it</text>
  <text x="252" y="190" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Refused, by customer</text>
  <text x="252" y="212" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MY VIEWS</text>
  <text x="252" y="230" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">To fix this week</text>
  <text x="252" y="248" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Stores, last month</text>
  <rect x="20" y="60" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="75" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Views menu</text>
  <text x="30" y="88" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">save as, reset to shipped</text>
  <line x1="200" y1="77.0" x2="240" y2="73" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nsvw-arrow)"/>
  <rect x="20" y="170" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The application's view</text>
  <text x="30" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">NomaUBL's list view</text>
  <line x1="200" y1="187.0" x2="252" y2="154" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nsvw-arrow)"/>
  <rect x="1000" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A view holds</text>
  <text x="1010" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">columns, widths, sort, filters</text>
  <line x1="1000" y1="117.0" x2="780" y2="120" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nsvw-arrow)"/>
  <rect x="1000" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">My views</text>
  <text x="1010" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">saved per user, any device</text>
  <line x1="1000" y1="247.0" x2="440" y2="236" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nsvw-arrow)"/>
</svg>

---

## The application's view \{#app-view\}

**E-Invoicing**, **E-Documents** and **Scheduled jobs** take their default layout from NomaUBL's [List views](../configuration/list-views.md): the columns shown and their order, their titles in the reader's language, their widths, wrap and alignment, the sort and a row cap. A change made there shows the next time the list opens.

- In the **Views** menu, that layout is the default shared view, named *The application's view*; **Reset to shipped** comes back to it.
- A user's own view still wins.
- The columns it does not name are hidden, still offered in the column chooser.
- Its row cap applies when the reader types none in **Max rows**.

The layout is read as the list opens, as the signed-in user and in the environment picked. When NomaUBL does not answer, the list keeps its own layout and says so beside the row count.

---

## What a view holds \{#content\}

| Part | Saved |
|---|---|
| **Columns** | Which are shown, their order and the widths set by hand. |
| **Sort** | The sort column and its direction. |
| **Filters** | The filter of each column. |
| **Grouping** | The columns the list is grouped by. |
| **Rows per page** | The page size. |
| **Choices above the list** | The period and the date it is read on, the choices and counted groups ticked, where the list has them. |

The full rules are on Liberty Next's [Saved grid views](../../liberty/framework/saved-views.md) page.

---

## The Views menu \{#menu\}

| Entry | What it does |
|---|---|
| **Shared** | The views every user reads: *The application's view* (marked *default*) and the shared views an administrator published. |
| **My views** | The views the user saved, one or many per list. |
| **Save** | Overwrites the active personal view. |
| **Save as…** | Names the current display as a new personal view; reusing a name overwrites that view. |
| **Reset to shipped** | Back to the layout the list ships with — *The application's view* on the lists that have one. |

A view picked applies its layout and its choices, then reads the list again; the bin deletes one of the user's own views. The list also remembers, per device, the last view opened.

---

## Column widths \{#column-widths\}

The columns fit their content at first. To widen or narrow one, drag the **right border** of its header: a dashed line shows where the border will land, and the width applies when the mouse is released (60 pixels at the narrowest). **Save** keeps the widths with the view — see [Column widths](../../liberty/framework/saved-views.md#widths).

---

## Access \{#access\}

Every user who opens a list has its **Views** menu and keeps their own views. Shared views are published by an administrator, in the screen's settings; the application's view is set in NomaUBL's [List views](../configuration/list-views.md).

---

## Tips & best practices

- **Set the layout once for everyone in [List views](../configuration/list-views.md)** rather than asking each user to arrange the columns: it becomes *The application's view* of the invoices, documents and scheduled jobs.
- **Save one view per recurring task** — *To fix this week*, *Stores, last month* — instead of rebuilding the filters each time.
- **Reset to shipped** after a change of List views, when an old personal view hides the new columns.
