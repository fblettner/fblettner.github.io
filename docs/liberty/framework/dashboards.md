---
title: Dashboards
description: "Liberty Next dashboards: KPIs, figure cards, decision lists, proportion bars, charts, tables and pivots over connector queries or API endpoints on a 12-column grid, cards that open the rows behind them and act on them, buttons of its own in its bar, live dashboards, Excel and PDF export, a period with presets and comparison with the previous period, dictionary filters and fixed choices, a cache with Refresh — built in Liberty Next → Insight → Dashboards and opened from the menu."
keywords: [Liberty Next, dashboard, KPI, figure, list, bars, pivot, synthesis, export, Excel, PDF, chart, table, widget, period, previous period, compare_previous, PERIOD_FROM, filters, choices, live, refresh_seconds, actions, row_actions, bar buttons, Recompute, ask_assistant, follow, integrity, dashboards.toml, cache]
---

# Dashboards

A dashboard puts several **widgets** — figures, decision lists, proportion bars, charts, tables, pivots — side by side, each fed by a query of a connector or an endpoint of an API connector. A card can open the rows behind its figure and carry the buttons that act on them. It opens from the menu like a screen, and it is built in **Liberty Next → Insight → Dashboards**.

---

## At a glance

<svg viewBox="0 0 1200 470" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="dbv-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="dbv-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="dbv-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="dbv-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="436" rx="14" fill="url(#dbv-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#4a9eff" fontSize="14" fontFamily="system-ui, sans-serif">▦</text>
  <text x="260" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Sales overview</text>
  <text x="260" y="62" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Revenue and orders by company, over the period</text>
  <line x1="221" y1="76" x2="979" y2="76" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="88" width="720" height="56" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="106" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PERIOD</text>
  <rect x="254" y="113" width="200" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="264" y="128.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">▤  Oct 1, 2026 – Oct 31, 2026  ▾</text>
  <text x="468" y="106" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">COMPANY</text>
  <rect x="468" y="113" width="150" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="478" y="128.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">All                       ▾</text>
  <text x="946" y="129" fill="#64748b" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">Updated at 14:05</text>
  <rect x="829.36" y="115" width="26" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="842.36" y="129.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">↻</text>
  <rect x="775.36" y="115" width="46" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="798.36" y="129.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">▯ PDF</text>
  <rect x="715.36" y="115" width="54" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="742.36" y="129.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">▯ Excel</text>
  <rect x="240.0" y="156" width="232.0" height="88" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252.0" y="174" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Revenue</text>
  <text x="252.0" y="200" fill="#e2e8f0" fontSize="18" fontWeight="700" fontFamily="system-ui, sans-serif">1,284,500</text>
  <text x="252.0" y="216" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Sum · Revenue</text>
  <text x="252.0" y="233" fill="#4ade80" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">↗ +12.4%</text>
  <text x="302.32" y="233" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">previous: 1,142,700</text>
  <rect x="484.0" y="156" width="232.0" height="88" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="496.0" y="174" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Orders</text>
  <text x="496.0" y="200" fill="#e2e8f0" fontSize="18" fontWeight="700" fontFamily="system-ui, sans-serif">3,412</text>
  <text x="496.0" y="216" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Count · Order</text>
  <text x="496.0" y="233" fill="#f87171" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">↘ -3.1%</text>
  <text x="541.28" y="233" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">previous: 3,521</text>
  <rect x="728.0" y="156" width="232.0" height="88" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="740.0" y="174" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Margin rate</text>
  <text x="740.0" y="200" fill="#e2e8f0" fontSize="18" fontWeight="700" fontFamily="system-ui, sans-serif">31.2 %</text>
  <text x="740.0" y="216" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Average · Margin rate</text>
  <text x="740.0" y="233" fill="#4ade80" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">↗ +1.4 pts</text>
  <text x="800.4" y="233" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">previous: 29.8 %</text>
  <rect x="240" y="256" width="470" height="180" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="276" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Revenue by month</text>
  <text x="254" y="290" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Invoiced, per month of the year</text>
  <rect x="278.0" y="349.3" width="42.0" height="60.7" rx="2" fill="#4a9eff" fillOpacity="0.85"/>
  <text x="299.0" y="421" fill="#64748b" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">05</text>
  <rect x="348.0" y="341.5" width="42.0" height="68.5" rx="2" fill="#4a9eff" fillOpacity="0.85"/>
  <text x="369.0" y="421" fill="#64748b" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">06</text>
  <rect x="418.0" y="345.4" width="42.0" height="64.6" rx="2" fill="#4a9eff" fillOpacity="0.85"/>
  <text x="439.0" y="421" fill="#64748b" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">07</text>
  <rect x="488.0" y="327.8" width="42.0" height="82.2" rx="2" fill="#4a9eff" fillOpacity="0.85"/>
  <text x="509.0" y="421" fill="#64748b" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">08</text>
  <rect x="558.0" y="316.0" width="42.0" height="94.0" rx="2" fill="#4a9eff" fillOpacity="0.85"/>
  <text x="579.0" y="421" fill="#64748b" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">09</text>
  <rect x="628.0" y="321.9" width="42.0" height="88.1" rx="2" fill="#4a9eff" fillOpacity="0.85"/>
  <text x="649.0" y="421" fill="#64748b" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">10</text>
  <rect x="722" y="256" width="238" height="180" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="736" y="276" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Top customers</text>
  <text x="736" y="298" fill="#64748b" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CUSTOMER</text>
  <text x="946" y="298" fill="#64748b" fontSize="8" fontWeight="700" letterSpacing="0.04em" textAnchor="end" fontFamily="system-ui, sans-serif">REVENUE</text>
  <line x1="732" y1="305" x2="950" y2="305" stroke="#1f2937" strokeWidth="1"/>
  <text x="736" y="320" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="946" y="320" fill="#cbd5e1" fontSize="9.5" textAnchor="end" fontFamily="ui-monospace, monospace">212 400</text>
  <line x1="732" y1="331" x2="950" y2="331" stroke="#1f2937" strokeWidth="1"/>
  <text x="736" y="346" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Beta SARL</text>
  <text x="946" y="346" fill="#cbd5e1" fontSize="9.5" textAnchor="end" fontFamily="ui-monospace, monospace">184 900</text>
  <line x1="732" y1="357" x2="950" y2="357" stroke="#1f2937" strokeWidth="1"/>
  <text x="736" y="372" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Gamma SA</text>
  <text x="946" y="372" fill="#cbd5e1" fontSize="9.5" textAnchor="end" fontFamily="ui-monospace, monospace">97 300</text>
  <line x1="732" y1="383" x2="950" y2="383" stroke="#1f2937" strokeWidth="1"/>
  <text x="736" y="398" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Delta</text>
  <text x="946" y="398" fill="#cbd5e1" fontSize="9.5" textAnchor="end" fontFamily="ui-monospace, monospace">65 100</text>
  <rect x="20" y="96" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Period</text>
  <text x="30" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">presets, calendar, date basis</text>
  <line x1="200" y1="113.0" x2="254" y2="125" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dbv-arrow)"/>
  <rect x="20" y="196" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Compare</text>
  <text x="30" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">change vs the previous period</text>
  <line x1="200" y1="213.0" x2="254" y2="230" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dbv-arrow)"/>
  <rect x="20" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Chart widget</text>
  <text x="30" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a saved chart or its own</text>
  <line x1="200" y1="347.0" x2="264" y2="350" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dbv-arrow)"/>
  <rect x="1000" y="50" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="65" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Filters</text>
  <text x="1010" y="78" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">one dropdown per dictionary item</text>
  <line x1="1000" y1="67.0" x2="550" y2="113" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dbv-arrow)"/>
  <rect x="1000" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Export, refresh</text>
  <text x="1010" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Excel / PDF · ↻ bypasses the cache</text>
  <line x1="1000" y1="177.0" x2="742.36" y2="138" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dbv-arrow)"/>
  <rect x="1000" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Table widget</text>
  <text x="1010" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">chosen columns, row limit</text>
  <line x1="1000" y1="347.0" x2="950" y2="340" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dbv-arrow)"/>
</svg>

---

## Widgets \{#widgets\}

Widgets sit on a 12-column grid, in the order they are declared. Each one takes a width of 1 to 12 columns and a height of 1 to 8 rows, and carries a title and an optional **subtitle** — one line under the title that says what the widget covers.

| Widget | Shows | Settings |
|---|---|---|
| **KPI** | One figure computed over every row of a query. | Connector, query, column, aggregation (`count`, `sum`, `avg`, `min`, `max`, or `none` for the first row's value), format, **compare with the previous period**, **Colour** and **A click opens**. |
| **Figure** | A figure card read from the query's **first row**, with a line of detail under it. | **Value column**, **Format**, **Unit**, **Sub line**, **Colour** or **Colour from a column**, **A click opens**, **Small card (a strip of them)**, **Compare with the previous period** with **A rise is bad** and **Change in points (a rate)**. |
| **List** | A decision or ranked list: one line per row, with a coloured dot, a title, a subtitle, a figure and a tag. | **Title column** (required), **Subtitle column**, **Value column**, format, unit, **Count column** and **Count wording**, **Tone column**, **Tag column**, **Rows shown**, **Show the total in the heading (a queue)** and its colour, **A click opens** or **Or each line opens the route in column**. |
| **Bars** | A ranked list with a proportion bar under each row. | **Label column** and **Value column** (required), **Sub label column**, format, unit, **Bar as a share of**, **Note under the bars**, **Rows shown**, **Tone column** (each bar's colour), **A click opens**. |
| **Chart** | A bar, line, area or pie chart. | A chart saved in **Liberty Next → Insight → Charts**, or a connector, a query and a chart definition written in the widget — see [Charts](./charts.md); **A click opens**. |
| **Pivot** | The rows as the Data Explorer's pivot: a foldable hierarchy with subtotals, one dimension spread as columns, each value's share, a total row and Excel. | **Grouped by (in order)**, **Spread across**, **Figures**, **Each value's share** — see [Pivot](#pivot). |
| **Table** | The rows of a query. | Connector, query, the columns to show (all when empty), a row limit. |
| **Text** | A block of Markdown: what the page is for, how to read it. Headings, lists and links are allowed. | **Text (Markdown)**. |
| **Jobs** | The Nomaflow jobs with their next run, their schedule in words and their last state, and **Run now** / **Pause** / **Resume**. Superusers only. | **Jobs (ids, in order)** — empty = every scheduled job —, **Only these tags**, **Max rows** (12 when blank). |
| **Links** | A card of entry points: menu items of the dashboard's application, pages of Liberty, web addresses, and the links a function gives the reader. | **Links per row** (1 to 4), **Links from a function**; per link a **Menu item**, a **Page of Liberty** or a **URL**, an **Icon**, a **Label** (blank: the menu item's) and a **Description** — see [Text and Links](#text-links). |

A widget whose query the user may not run is hidden; the rest of the dashboard still shows. Every card carries its title and subtitle inside it, and the page grows with its widgets: it scrolls to the last one.

Every widget but Text and Links also takes **Read again every (seconds)** — its own rhythm on a [live dashboard](#live).

### A widget on an API endpoint \{#api-endpoint\}

A widget reads a query of a SQL connector or an endpoint of an API connector that answers rows — its **Rows** setting says where the list is in the answer, as for a screen. The endpoint's columns that the connector's [dictionary](./dictionary.md) names take their entry: the label in the reader's language, the format, the list of values. A chart's legend and a list's columns then read as they do on a screen. A dashboard filter reaches an endpoint parameter that bears the name of its dictionary item — see [Filters](#filters).

<svg viewBox="0 0 1200 470" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="dsy-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="dsy-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="dsy-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="dsy-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="14" width="760" height="440" rx="14" fill="url(#dsy-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="44" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Sales synthesis</text>
  <text x="240" y="60" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">The loaded periods, the quantities and the revenue at a glance</text>
  <line x1="240" y1="72" x2="960" y2="72" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="92" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PERIOD</text>
  <rect x="240" y="98" width="150" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="112.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Last 12 months ▾</text>
  <text x="406" y="92" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">BUSINESS UNIT</text>
  <rect x="406" y="98" width="130" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="416" y="112.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">All ▾</text>
  <rect x="730" y="98" width="48" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="754.0" y="112.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Excel</text>
  <rect x="784" y="98" width="37" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="802.5" y="112.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">PDF</text>
  <rect x="827" y="98" width="27" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="840.5" y="112.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">↻</text>
  <text x="862" y="113" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Updated at 08:02</text>
  <rect x="240" y="134" width="233.33333333333334" height="96" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="152" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Revenue</text>
  <text x="252" y="165" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Invoiced over the period</text>
  <text x="252" y="194" fill="#e2e8f0" fontSize="22" fontWeight="700" fontFamily="system-ui, sans-serif">€1,284,350</text>
  <text x="252" y="220" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">12 companies · 4 business units</text>
  <rect x="483.33333333333337" y="134" width="233.33333333333334" height="96" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="495.33333333333337" y="152" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Invoice lines</text>
  <text x="495.33333333333337" y="165" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Loaded lines</text>
  <text x="495.33333333333337" y="194" fill="#e2e8f0" fontSize="22" fontWeight="700" fontFamily="system-ui, sans-serif">48,920</text>
  <text x="495.33333333333337" y="220" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">5 periods · 2 closed</text>
  <rect x="726.6666666666667" y="134" width="233.33333333333334" height="96" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="738.6666666666667" y="152" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Customers</text>
  <text x="738.6666666666667" y="165" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">With at least one sale</text>
  <text x="738.6666666666667" y="194" fill="#e2e8f0" fontSize="22" fontWeight="700" fontFamily="system-ui, sans-serif">1,135</text>
  <text x="738.6666666666667" y="220" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">38 new this month</text>
  <rect x="240" y="244" width="355.0" height="196" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="262" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Periods to look at</text>
  <text x="252" y="275" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Status of each loaded period</text>
  <circle cx="256" cy="297" r="3.5" fill="#4ade80"/>
  <text x="268" y="299" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">2026-02</text>
  <text x="268" y="311" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">validated</text>
  <text x="583.0" y="299" fill="#cbd5e1" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">9,812</text>
  <circle cx="256" cy="331" r="3.5" fill="#fb923c"/>
  <text x="268" y="333" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">2026-03</text>
  <text x="268" y="345" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">open — lines still arriving</text>
  <text x="583.0" y="333" fill="#cbd5e1" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">4,206</text>
  <circle cx="256" cy="365" r="3.5" fill="#f87171"/>
  <text x="268" y="367" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">2026-01</text>
  <text x="268" y="379" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">closed — a reload was refused</text>
  <rect x="309.28" y="358" width="43" height="14" rx="7.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="330.78" y="368.2" fill="#f87171" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">closed</text>
  <text x="583.0" y="367" fill="#cbd5e1" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">10,440</text>
  <circle cx="256" cy="399" r="3.5" fill="#4a9eff"/>
  <text x="268" y="401" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">2025-12</text>
  <text x="268" y="413" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">validated</text>
  <text x="583.0" y="401" fill="#cbd5e1" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">8,965</text>
  <rect x="605.0" y="244" width="355.0" height="196" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="617.0" y="262" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Quantity by family</text>
  <text x="617.0" y="275" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Share of the largest family</text>
  <text x="617.0" y="298" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Beverages</text>
  <text x="948.0" y="298" fill="#cbd5e1" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">18,400</text>
  <rect x="617.0" y="303" width="331.0" height="5" rx="2.5" fill="#1e293b"/>
  <rect x="617.0" y="303" width="331" height="5" rx="2.5" fill="#4a9eff"/>
  <text x="617.0" y="328" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Groceries</text>
  <text x="948.0" y="328" fill="#cbd5e1" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">12,950</text>
  <rect x="617.0" y="333" width="331.0" height="5" rx="2.5" fill="#1e293b"/>
  <rect x="617.0" y="333" width="232" height="5" rx="2.5" fill="#4a9eff"/>
  <text x="617.0" y="358" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Fresh produce</text>
  <text x="948.0" y="358" fill="#cbd5e1" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">9,310</text>
  <rect x="617.0" y="363" width="331.0" height="5" rx="2.5" fill="#1e293b"/>
  <rect x="617.0" y="363" width="169" height="5" rx="2.5" fill="#4a9eff"/>
  <text x="617.0" y="388" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Household</text>
  <text x="948.0" y="388" fill="#cbd5e1" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">4,120</text>
  <rect x="617.0" y="393" width="331.0" height="5" rx="2.5" fill="#1e293b"/>
  <rect x="617.0" y="393" width="73" height="5" rx="2.5" fill="#4a9eff"/>
  <rect x="10" y="150" width="200" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="20" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Figure</text>
  <text x="20" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a value, a templated sub line</text>
  <line x1="210" y1="167.0" x2="240" y2="180" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dsy-arrow)"/>
  <rect x="10" y="300" width="200" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="20" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">List</text>
  <text x="20" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">tone dot, subtitle, figure, tag</text>
  <line x1="210" y1="317.0" x2="254" y2="300" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dsy-arrow)"/>
  <rect x="1000" y="56" width="190" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="71" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Export</text>
  <text x="1010" y="84" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">what the bar holds, to Excel or PDF</text>
  <line x1="1000" y1="73.0" x2="755" y2="98" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dsy-arrow)"/>
  <rect x="1000" y="160" width="190" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Subtitle</text>
  <text x="1010" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">on every widget</text>
  <line x1="1000" y1="177.0" x2="860" y2="165" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dsy-arrow)"/>
  <rect x="1000" y="310" width="190" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="325" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Bars</text>
  <text x="1010" y="338" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">share of the total or the largest</text>
  <line x1="1000" y1="327.0" x2="950" y2="316" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dsy-arrow)"/>
</svg>

### Figure, List and Bars \{#synthesis\}

These three widgets turn a dashboard into a **synthesis page**: the figures that matter, what needs a decision, and the proportions, each read from a query written for it.

- **Format**: *Number*, *Integer*, *Currency* (euros, no decimals for a whole amount) or *Percent* — a ratio between 0 and 1, shown as a percentage. The **Unit** follows the figure (`users`, `lines`); a currency carries its own symbol.
- **Sub line** (Figure): a sentence with placeholders filled from the first row, `{COLUMN}` or `{COLUMN:format}` — `{ENABLED:integer} enabled · {DISABLED:integer} disabled` gives *380 enabled · 32 disabled*. A placeholder naming an unknown column stays as written.
- **Tone column** (List): a column holding `ok`, `warn`, `error` or `info` colours the dot green, orange, red or blue; any other value gives a grey dot. The query decides the tone — a period that is closed, an amount above a threshold.
- **Count wording** (List): the text around the count column, `{n} conflict lines`. The **Tag column** shows its value as a pill next to the title, in the line's tone.
- **Bar as a share of** (Bars): **The total of the rows** — the bars add up to 100 % — or **The largest row**, which gets the full bar. The bars' **Tone column** gives each bar its colour, a theme colour by name (`blue`, `green`, `red`, `orange`, `purple`, `yellow`, `muted`).
- **Show the total in the heading (a queue)** (List): the sum of the figures shown — of the counts when there is no value column, else the number of lines — in large type at the right of the card's heading: the size of a work queue. The list beside it gives the total's colour when it is not zero (red for errors to correct).

The editor shows a live preview of the widget as soon as the connector, the query and the required columns are chosen.

### The figure card \{#figure-card\}

A KPI and a Figure are drawn as one card, the one an application's own pages draw too: a coloured left edge, a small uppercase label, the figure, its change, then the sub line (or the subtitle when there is none).

<svg viewBox="0 0 1200 470" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="dlv-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="dlv-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="dlv-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="dlv-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="18" width="760" height="440" rx="14" fill="url(#dlv-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">IT overview</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Health, the queues to handle, what runs now</text>
  <rect x="240" y="76" width="720" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="92" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DIRECTION</text>
  <rect x="252" y="96" width="151" height="18" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="271.0" y="108.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">All</text>
  <rect x="291" y="97" width="45" height="16" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="313.5" y="108.5" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Sales</text>
  <line x1="337" y1="101" x2="337" y2="109" stroke="#334155" strokeWidth="1"/>
  <text x="370.0" y="108.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Purchases</text>
  <text x="948" y="109" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="system-ui, sans-serif">Updated at 14:05</text>
  <rect x="842.3199999999999" y="96" width="24" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="854.3199999999999" y="108.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">↻</text>
  <rect x="731.6399999999999" y="100" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M734.1399999999999,105.5 L736.4399999999998,107.8 L740.4399999999998,103" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="748.6399999999999" y="109" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Live (every 30 s)</text>
  <rect x="240" y="126" width="166" height="58" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="127" width="3" height="56" rx="1.5" fill="#4ade80"/>
  <text x="252" y="142" fill="#64748b" fontSize="7.5" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">DATABASE</text>
  <text x="252" y="160" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">10 ms</text>
  <text x="252" y="173" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">PostgreSQL</text>
  <rect x="415" y="126" width="166" height="58" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="415" y="127" width="3" height="56" rx="1.5" fill="#4ade80"/>
  <text x="427" y="142" fill="#64748b" fontSize="7.5" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">DISK</text>
  <text x="427" y="160" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">79 % free</text>
  <text x="427" y="173" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">728 GB</text>
  <rect x="590" y="126" width="166" height="58" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="590" y="127" width="3" height="56" rx="1.5" fill="#4ade80"/>
  <text x="602" y="142" fill="#64748b" fontSize="7.5" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">SCHEDULER</text>
  <text x="602" y="160" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Running</text>
  <text x="602" y="173" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">4 jobs</text>
  <rect x="765" y="126" width="166" height="58" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="765" y="127" width="3" height="56" rx="1.5" fill="#f87171"/>
  <text x="777" y="142" fill="#64748b" fontSize="7.5" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">CONFIGURATION</text>
  <text x="777" y="160" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">3 issues</text>
  <text x="777" y="173" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">3 errors</text>
  <rect x="240" y="196" width="250" height="160" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="197" width="3" height="158" rx="1.5" fill="#f87171"/>
  <text x="252" y="212" fill="#64748b" fontSize="7.5" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">SEND FAILED</text>
  <text x="252" y="238" fill="#e2e8f0" fontSize="19" fontWeight="700" fontFamily="system-ui, sans-serif">12</text>
  <text x="252" y="254" fill="#f87171" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">▲ 50 %</text>
  <text x="288.56" y="254" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">previous: 8</text>
  <text x="252" y="267" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Invoices waiting to be sent again</text>
  <rect x="252" y="288" width="87" height="22" rx="5" fill="url(#dlv-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="295.5" y="302.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Resend all 12</text>
  <rect x="252" y="320" width="150" height="20" rx="10" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <circle cx="263" cy="330" r="3.5" fill="#4a9eff"/>
  <text x="272" y="333.5" fill="#4a9eff" fontSize="8.5" fontFamily="system-ui, sans-serif">Resend · 40 %</text>
  <rect x="500" y="196" width="460" height="160" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="514" y="218" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">To correct and send again</text>
  <text x="514" y="232" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">To be handled by IT</text>
  <text x="946" y="230" fill="#f87171" fontSize="22" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">3</text>
  <line x1="514" y1="242" x2="946" y2="242" stroke="#1f2937" strokeWidth="1"/>
  <text x="514" y="260" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Rejected</text>
  <text x="946" y="260" fill="#cbd5e1" fontSize="9.5" textAnchor="end" fontFamily="system-ui, sans-serif">0</text>
  <line x1="514" y1="274" x2="946" y2="274" stroke="#1f2937" strokeWidth="1"/>
  <text x="514" y="292" fill="#4a9eff" fontSize="9.5" fontFamily="system-ui, sans-serif">Validation failed</text>
  <text x="946" y="292" fill="#cbd5e1" fontSize="9.5" textAnchor="end" fontFamily="system-ui, sans-serif">1</text>
  <line x1="514" y1="306" x2="946" y2="306" stroke="#1f2937" strokeWidth="1"/>
  <text x="514" y="324" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Process running</text>
  <rect x="864" y="312" width="56" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="892.0" y="325.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Stop</text>
  <text x="946" y="324" fill="#cbd5e1" fontSize="9.5" textAnchor="end" fontFamily="system-ui, sans-serif">1</text>
  <rect x="240" y="372" width="720" height="72" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="392" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Invoices by status</text>
  <text x="254" y="408" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">Group by</text>
  <rect x="297.84000000000003" y="398" width="49" height="15" rx="7.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="322.34000000000003" y="408.7" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Company</text>
  <rect x="355.20000000000005" y="398" width="44" height="15" rx="7.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="377.20000000000005" y="408.7" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Status</text>
  <text x="254" y="430" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">▾ 00001   ·   Deposited 412 (78 %)   ·   Refused 31 (6 %)   ·   Total 528</text>
  <rect x="20" y="90" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="105" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Fixed choices</text>
  <text x="30" y="118" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">up to four as segments</text>
  <line x1="200" y1="107.0" x2="270" y2="115" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dlv-arrow)"/>
  <rect x="20" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Small cards</text>
  <text x="30" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a strip; colour from a column</text>
  <line x1="200" y1="177.0" x2="242" y2="160" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dlv-arrow)"/>
  <rect x="20" y="236" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="251" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Compared, a rise is bad</text>
  <text x="30" y="264" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">change and previous value</text>
  <line x1="200" y1="253.0" x2="246" y2="250" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dlv-arrow)"/>
  <rect x="20" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Card buttons</text>
  <text x="30" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">run on the card's row; a job followed</text>
  <line x1="200" y1="317.0" x2="252" y2="300" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dlv-arrow)"/>
  <rect x="20" y="396" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="411" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Pivot</text>
  <text x="30" y="424" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">grouping and measure picked</text>
  <line x1="200" y1="413.0" x2="242" y2="408" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dlv-arrow)"/>
  <rect x="1000" y="60" width="190" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="75" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Live</text>
  <text x="1010" y="88" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">read again every N seconds</text>
  <line x1="1000" y1="77.0" x2="728.6399999999999" y2="104" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dlv-arrow)"/>
  <rect x="1000" y="196" width="190" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Total in the heading</text>
  <text x="1010" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the queue's size, coloured</text>
  <line x1="1000" y1="213.0" x2="940" y2="222" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dlv-arrow)"/>
  <rect x="1000" y="262" width="190" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="277" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Each line opens</text>
  <text x="1010" y="290" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the rows behind it</text>
  <line x1="1000" y1="279.0" x2="630" y2="284" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dlv-arrow)"/>
  <rect x="1000" y="322" width="190" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="337" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Line buttons</text>
  <text x="1010" y="350" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">only where visible_when holds</text>
  <line x1="1000" y1="339.0" x2="920" y2="324" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dlv-arrow)"/>
</svg>

- **Colour**: the edge's colour — Blue, Green, Red, Orange, Purple, Yellow or Grey —, what the figure is about at a glance.
- **Colour from a column (green, orange, red…)** (Figure): a column of the row that holds one of these colour names, `blue` to `muted`, and wins over **Colour**. The query colours the card by what it says: red when issues are found, green when every run succeeded.
- **Small card (a strip of them)** (Figure): a smaller card with a smaller figure. Consecutive small cards make a strip of their own, each at its natural height — a row of health tiles above the rest of the page.
- **Compare with the previous period** (Figure): with a period on the dashboard, the query also runs on the [previous period](#period); the card shows the change — ▲ or ▼ and a percentage — and the previous value. A rise is green, a fall red; **A rise is bad** reverses them (a queue to correct, rejections); **Change in points (a rate)** says the change of a percentage in points (80 % → 90 % is *▲ 10 pts*). Nothing is compared on *All dates*.

### A click opens the rows behind \{#open\}

**A click opens** turns a KPI or a Figure card, a List's lines, a Bars row and a Chart's bars, points and slices into links: the field takes a route of the application — a screen (`/screen/<app>/<screen>?STATUS={STATUS}`) or one of its pages. Each `{COLUMN}` is filled from the row behind what was clicked: the query's first row for a card, the line or the bar's row for a list or bars, the first row of the clicked X value for a chart — so a week's bar can give its first and its last day. The dashboard's filters that hold a value are added to the route as the screen's own, unless it names them already: one click from a figure to the rows that make it.

A List's lines may each lead to their own place: **Or each line opens the route in column** names a column of the row that holds the route of its line — an error naming its invoice opens that invoice, another its list. A line whose column is empty opens nothing.

A route may give a whole month to a screen's date column: `?DOC_DATE_month=2026-04` opens the screen on April 2026 — the route of a chart that draws one bar per month.

The page opened shows **Back** above its content: one click returns to the dashboard and closes the tab the page took — see [Back to where it came from](./build/screens/views.md#back).

### Buttons on a card \{#card-actions\}

A Figure card and a List's lines can carry buttons that act on what they count: the same [actions](./build/screens/actions-and-lifecycle.md) as a screen's — a confirmation, a query, a function of the application, a notification, a question to the [assistant](./build/screens/actions-and-lifecycle.md#ask-assistant) —, run with the card's row as their context.

- On a **Figure**, the buttons sit under the figure, the first one highlighted. Their label may name a column of the row — *Resend all \{COUNT\}* reads *Resend all 12* —, and their parameters read the row's columns (`source = "COUNT"`). On a small card (**Small card (a strip of them)**), the buttons are small too: a strip of small cards keeps its height.
- On a **List**, each line has its own buttons beside its figure (*Stop* on a running process), run with that line's row; they never open the line.
- An action's **visible_when** conditions are checked on the row: a button shows only where they hold (*Resend* only when there is something to resend).
- A card offers only the buttons its reader may run, each in the reader's language; the others are not drawn. A button that asks the assistant shows only to a user who may chat, while the assistant is on.
- What the action says appears under the buttons, and the card is read again once it has run.

A long job started by a button is followed with a **`follow`** step after the step that starts it. It reads the job's state from a function of the application every few seconds (1.5 s by default) and shows it in a window: a bar, what is processed, succeeded and failed, and the line the function gives. **Cancel**, offered when the step names a function that stops the job, asks first, then lets the job finish what it is doing. **Run in background** closes the window: the job goes on, its card shows it as a chip with its progress — a click opens the window again —, a notice says when it ends and the card is read again. The step works from a screen's toolbar or row menu as well.

The buttons of a card are set in the widget dialog: **Actions on what it counts** for a Figure (the buttons under the figure, run with the card's row), **Each line's actions** for a List (the menu of a line, run with that line). Each is the list of actions of the screen designer — **Add action**, a click on an action opens the same editor of one action —, with the card's connector as the actions' own and the columns of its query as what a step may bind. Without any: *No action.* They can also be written in the dashboard's file — see [In TOML](#toml).

### Buttons in the dashboard's bar \{#bar-actions\}

A dashboard may carry buttons of its own, in its bar before **Excel** and **PDF**: actions on the whole dashboard, such as a **Recompute** that has the source count its figures again. They are the screens' actions — a confirmation, a function of the application, a message, a job followed in its window — run with no row; once one has run, every card is read again.

<svg viewBox="0 0 1200 266" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="dbb-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="dbb-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="dbb-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="dbb-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="216" rx="14" fill="url(#dbb-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">IT dashboard</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Operational health, what IT has to do and what runs right now.</text>
  <rect x="240" y="80" width="720" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="948" y="104" fill="#64748b" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">Updated at 18:02</text>
  <rect x="831.36" y="89" width="26" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="844.36" y="103.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">↻</text>
  <rect x="711.16" y="95" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M713.66,100.5 L715.9599999999999,102.8 L719.9599999999999,98" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="728.16" y="104" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Live (every 30 s)</text>
  <rect x="661.16" y="89" width="38" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="680.16" y="103.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">PDF</text>
  <rect x="603.16" y="89" width="50" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="628.16" y="103.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Excel</text>
  <rect x="523.16" y="89" width="72" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="559.16" y="103.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Recompute</text>
  <rect x="240" y="134" width="232.0" height="86" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="134" width="3" height="86" rx="1.5" fill="#f87171"/>
  <text x="254" y="152" fill="#64748b" fontSize="8.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SEND FAILED (9904)</text>
  <text x="254" y="176" fill="#e2e8f0" fontSize="16" fontWeight="700" fontFamily="system-ui, sans-serif">1</text>
  <rect x="254" y="188" width="79" height="18" rx="5" fill="url(#dbb-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="293.5" y="200.5" fill="#e2e8f0" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Resend all 1</text>
  <rect x="339" y="188" width="102" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="390.0" y="200.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Open the invoices</text>
  <rect x="484.0" y="134" width="232.0" height="86" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="484.0" y="134" width="3" height="86" rx="1.5" fill="#94a3b8"/>
  <text x="498.0" y="152" fill="#64748b" fontSize="8.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">WAITING FOR REVIEW</text>
  <text x="498.0" y="176" fill="#e2e8f0" fontSize="16" fontWeight="700" fontFamily="system-ui, sans-serif">0</text>
  <rect x="728.0" y="134" width="232.0" height="86" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="728.0" y="134" width="3" height="86" rx="1.5" fill="#4ade80"/>
  <text x="742.0" y="152" fill="#64748b" fontSize="8.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TO REPROCESS</text>
  <text x="742.0" y="176" fill="#e2e8f0" fontSize="16" fontWeight="700" fontFamily="system-ui, sans-serif">0</text>
  <rect x="742.0" y="188" width="102" height="18" rx="5" fill="url(#dbb-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="793.0" y="200.5" fill="#e2e8f0" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Open the invoices</text>
  <rect x="20" y="86" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="101" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Buttons in its bar</text>
  <text x="30" y="114" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">run with no row</text>
  <line x1="200" y1="103.0" x2="529.16" y2="100" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dbb-arrow)"/>
  <rect x="1000" y="40" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="55" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Every card read again</text>
  <text x="1010" y="68" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">once the button has run</text>
  <line x1="1000" y1="57.0" x2="920" y2="89" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dbb-arrow)"/>
  <rect x="20" y="190" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="205" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Small cards</text>
  <text x="30" y="218" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">small buttons, same height</text>
  <line x1="200" y1="207.0" x2="254" y2="197" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dbb-arrow)"/>
  <rect x="1000" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A card's own buttons</text>
  <text x="1010" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">run with the card's row</text>
  <line x1="1000" y1="177.0" x2="860" y2="197" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dbb-arrow)"/>
</svg>

- They are set in the editor, under the title: **Buttons in its bar** (*Act on the whole dashboard ("Recompute"): run with no row, then every card is read again.*), with the same list and editor of actions as a card's.
- Only the buttons the reader may run are drawn, in his language.
- A job a button starts and leaves in the background shows in the bar as a chip with its progress; a click opens its window again. What the last button said shows beside them.

### Pivot \{#pivot\}

A **Pivot** widget shows the rows of its query as the [Data Explorer's pivot](./explorer/analysis.md#views). The query returns one row per combination of the dimensions, with its figures.

| Field | Effect |
|---|---|
| **Grouped by (in order)** | The columns that may group the rows, as a foldable hierarchy with subtotals. All of them group the rows at first. |
| **Spread across** | A column whose values become the pivot's columns, one per value. Blank: none. |
| **Figures** | The figures summed; the first one is shown at first. |
| **Each value's share** | Beside each value, its share **of the level above** (the default), **of the total**, or none. |

Above the pivot, the reader picks the dimensions that group the rows (**Group by**) and the figure shown (**Measure**). A blank value ends a line at its parent: a status without a reason stays one line. The pivot carries a total row and its own Excel export. The columns are named by their labels in the reader's language.

### Jobs \{#jobs\}

A **Jobs** card puts the scheduler on a dashboard. Each line shows the job by its name — a click opens it in Nomaflow —, its next run or *Paused*, when it runs (*every day at 03:00*, or the number of its schedules), the state of its last run, and three buttons: **Run now** with the job's saved values, **Pause its schedules**, **Resume its schedules** — applied at once to every schedule of the job. Without ids, the card lists the scheduled jobs, the next to run first, optionally narrowed to some tags (`main`, `nomasx1`). The card refreshes itself while a run is going.

The card is for superusers only: for anyone else, it does not show on the dashboard.

### Text and Links \{#text-links\}

These two widgets turn a dashboard into the **home page of an application**: a few lines on what it does, the figures, then where to go.

- A **Text** or **Links** widget the full width of the grid (12 columns) takes the height of its content, with no scroll bar; a narrower one scrolls within its tile.
- A **Links** widget only shows the menu items the user may open: an entry their roles do not grant disappears from the card. A URL opens in a new browser tab. A URL link needs a label.
- A **Page of Liberty** opens a page inside Liberty in a tab, as a menu entry does, on what its address says — `/app/nomafile/files?space=3&path=invoices` opens a file space on a folder, `/screen/<app>/<screen>?STATUS=OPEN` a screen filtered. Only a path from Liberty's root is accepted — never `//host`, a scheme or a backslash — and it needs a label.
- **Links from a function** names an application's function: when the dashboard is opened, the function is asked for the reader and answers the links — the folders this user may open, the places of their own —, added after the card's own links, which are then optional. The links are read by who may open the dashboard (what its menu entry gives) or run the function; anyone else sees the card's own links only. A link the function gives in a wrong shape is left out; a function that fails says so on its card (*These links could not be read: …*) and the rest of the dashboard loads; a card the function gives no link — and that holds none of its own — is left out.
- In an export, a text keeps its Markdown and a links card becomes a table (*Link*, *Description*).

---

## The period \{#period\}

A dashboard can carry a **period**: a date range control in its bar that applies to every widget.

- **Presets**: Today, Yesterday, Last 7 days, Last 30 days, This month, Last month, This quarter, This year, Last year, Last 12 months, All dates. The *Yesterday* preset covers yesterday and today.
- **A free range**: pick a start date, then an end date, in the two-month calendar, then **Apply**.
- **Date basis**: when the dashboard offers several dates (*Document date*, *Paid on*), a **Date** choice at the bottom of the panel picks the one the range applies to.

The dashboard opens on its own default preset, otherwise on the application's default (**Liberty Next → Administer → App → Default period (dashboards)**, *This month* by default). A choice lasts as long as the dashboard tab stays open.

### What the queries receive

| Bind | Value |
|---|---|
| `:PERIOD_FROM`, `:PERIOD_TO` | The chosen range, as dates. *All dates* binds `0001-01-01` to `9999-12-31`. |
| `:PREV_FROM`, `:PREV_TO` | The period before (see below). |
| `:PERIOD_BASIS` | The chosen date basis, when the dashboard offers several. |

A query that does not mention them is not affected. When the period names its date column — directly or through a dictionary item found in the widget's screen — the widget is also filtered on the server on that column, **without any change to its SQL**.

### The previous period

| Range | Compared with |
|---|---|
| Starting on 1 January (*This year*, *Last year*) | The same dates one year earlier. |
| Starting on the 1st of a month | The same number of months just before — *Last month* with the month before, a whole quarter with the quarter before; *This month* on the 27th with the 1st–27th of the previous month. |
| Anything else | The same number of days just before. |

### Comparing a KPI

With **Compare with the previous period** ticked, a KPI runs its query a second time on the previous period and shows, under the figure, the change — in percent, in points for a percent KPI — in green or red, and the previous value. Nothing is compared on *All dates*.

---

## Filters \{#filters\}

A dashboard can also carry **filters**, shown as dropdowns in its bar. Each filter has a label, a dictionary item and a query that provides its choices (value column and label column), and an optional value at opening — the value the dashboard opens on. Choosing a value reloads every widget whose query returns a column carrying that dictionary item — through the widget's screen, or directly from the query's result columns: a column with the item's name, or with the connector's column prefix in front of it. The other widgets are left as they are. A period whose date column is given as a dictionary item finds its column the same way.

In the editor, each filter says which widgets it reaches — *Reaches: …*, with *not: …* for the others — or *Reaches no widget* when no column carries the dictionary item.

With **All**, nothing is filtered: a query that returns one total row first, then one row per value, shows the totals in its Figure and List widgets.

### Fixed choices \{#fixed-choices\}

A filter takes its choices from a query, or from a few **fixed choices** written in the editor: sales or purchases, with or without the reviewed errors. Up to four fixed choices are drawn as segments in the bar — *All · Sales · Purchases*, one click each —, more as a dropdown. With **Offer "All"** unticked, a choice is always picked: give the filter a value at opening.

### A filter on an API endpoint

A widget that reads an endpoint receives the filter's value in the endpoint parameter that bears the name of the filter's dictionary item, when the endpoint has one: the server filters its own rows. A value the widget gives that parameter by name wins over the filter's.

---

## Refresh and cache \{#cache\}

When a dashboard is opened again, each widget reuses its last result for **Liberty Next → Administer → App → Dashboard cache (seconds, 0 = none)** — 60 seconds by default. The **↻** button in the bar reloads everything, and *Updated at 14:05* says when the data was fetched. The cache is kept in the browser, per user, until the page is reloaded.

### Live dashboards \{#live\}

A dashboard with **Read again every (seconds)** — 5 to 3,600, set in the editor next to its title — reads every widget again at that rhythm while it is on screen: a queue, a scheduler, a monitor. The bar then shows a **Live (every 30 s)** box, ticked: unticking it stops the reading until it is ticked again. A browser tab that is hidden does not read.

A widget may have a rhythm of its own on top of the dashboard's — **Read again every (seconds)** in its dialog, 2 to 3,600: a live feed read every 5 seconds on a dashboard read every 30. Blank, the widget follows the dashboard.

---

## Export to Excel and PDF \{#export\}

The **Excel** and **PDF** buttons, next to **↻**, export what the bar holds: the filter picks, the period and its date basis, under the user's data scope. The server runs every widget again; nothing is taken from the screen.

| | Excel | PDF |
|---|---|---|
| Layout | One sheet per widget; the KPIs together on a *Key figures* sheet. | A cover with the dashboard, the period and the filters, then the widgets one after the other. |
| KPI, Figure | A row of values. | A card, with the sub line in small type under the figure. |
| List, Bars, Table | Its rows. | A table. |
| Text, Links | The text; the links as rows. | The text; a table of the links. |
| Chart | Its data table. | The chart drawn, with a legend and the values on the bars. |

A widget whose query fails becomes an error section; the rest of the export still renders. Numbers follow the reader's language (`1 234,5` / `1,234.5`). PDF branding is set in [Liberty Next → Administer → App](./build/settings-app.md#branding).

---

## Building a dashboard \{#builder\}

**Liberty Next → Insight → Dashboards** lists the dashboards of one application: the **Connector** chips at the top pick it, **Add scope** adds another, and **Filter…** narrows the list. Each line gives the id, the title, the number of widgets and filters, and the description. **Add dashboard** and **Reload config** are in the page header, and each line has:

| Button | Effect |
|---|---|
| **Find dependencies** | Lists what the dashboard relies on (queries, charts, connector…) and downloads it with the ticked items as a package. |
| **Rename** | Changes the dashboard's id. |
| **Clone** | Copies the dashboard under a new id. |
| **Delete** | Removes the dashboard. |

### Opening the editor \{#open-editor\}

**Add dashboard** first asks for the new dashboard's name (*Its name:*, e.g. *Sales overview*) and makes its id from it (`sales_overview`), shown while it is typed. A click on a line, or the name given, opens the editor over the whole window. Its title bar names the dashboard by its title, followed by its application and its id (*Sales overview* `sales · overview`). A refused save keeps the editor open and lists what to correct — see [A refused save](./configuration/settings-ui.md#refused).

<svg viewBox="0 0 1200 674" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="dbe-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="dbe-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="dbe-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="dbe-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="638" rx="14" fill="url(#dbe-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#4a9eff" fontSize="14" fontFamily="system-ui, sans-serif">▦</text>
  <text x="260" y="46" fill="#e2e8f0" fontSize="11.5" fontWeight="700" fontFamily="system-ui, sans-serif">Sales overview</text>
  <text x="360" y="46" fill="#64748b" fontSize="9.5" fontFamily="ui-monospace, monospace">sales · overview</text>
  <rect x="916" y="32" width="22" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="927.0" y="45.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⤢</text>
  <rect x="942" y="32" width="22" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="953.0" y="45.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">✕</text>
  <line x1="221" y1="62" x2="979" y2="62" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="80" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TITLE</text>
  <rect x="240" y="86" width="230" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="100.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Sales overview</text>
  <text x="482" y="80" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DESCRIPTION</text>
  <rect x="482" y="86" width="318" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="492" y="100.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Revenue and orders by company, over the period</text>
  <text x="812" y="80" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">READ AGAIN EVERY (S)</text>
  <rect x="812" y="86" width="148" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="822" y="100.5" fill="#475569" fontSize="9.5" fontFamily="system-ui, sans-serif">Blank: on demand</text>
  <text x="240" y="134" fill="#94a3b8" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Add widget:</text>
  <rect x="320.52" y="120" width="47" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="344.02" y="134.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Chart</text>
  <rect x="373.52" y="120" width="37" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="392.02" y="134.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">KPI</text>
  <rect x="416.52" y="120" width="47" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="440.02" y="134.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Table</text>
  <rect x="469.52" y="120" width="52" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="495.52" y="134.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Figure</text>
  <rect x="527.52" y="120" width="42" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="548.52" y="134.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">List</text>
  <rect x="575.52" y="120" width="42" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="596.52" y="134.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Bars</text>
  <rect x="623.520" y="120" width="43" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="645.020" y="134.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Pivot</text>
  <rect x="672.520" y="120" width="42" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="693.520" y="134.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Text</text>
  <rect x="720.520" y="120" width="47" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="744.020" y="134.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Links</text>
  <rect x="773.520" y="120" width="42" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="794.520" y="134.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Jobs</text>
  <text x="244.0" y="165" fill="#64748b" fontSize="8" fontWeight="700" fontFamily="system-ui, sans-serif">Revenue</text>
  <rect x="240.0" y="170" width="233.33333333333334" height="78" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252.0" y="188" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Revenue</text>
  <text x="252.0" y="214" fill="#e2e8f0" fontSize="16" fontWeight="700" fontFamily="system-ui, sans-serif">€1,284,350</text>
  <text x="252.0" y="234" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">12 companies · 4 units</text>
  <text x="487.33333333333337" y="165" fill="#64748b" fontSize="8" fontWeight="700" fontFamily="system-ui, sans-serif">Orders</text>
  <rect x="483.33333333333337" y="170" width="233.33333333333334" height="78" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="495.33333333333337" y="188" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Orders</text>
  <text x="495.33333333333337" y="214" fill="#e2e8f0" fontSize="16" fontWeight="700" fontFamily="system-ui, sans-serif">3,412</text>
  <text x="495.33333333333337" y="234" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">98 open · 3,314 closed</text>
  <text x="730.6666666666667" y="165" fill="#64748b" fontSize="8" fontWeight="700" fontFamily="system-ui, sans-serif">Customers</text>
  <rect x="726.6666666666667" y="170" width="233.33333333333334" height="78" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="738.6666666666667" y="188" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Customers</text>
  <text x="738.6666666666667" y="214" fill="#e2e8f0" fontSize="16" fontWeight="700" fontFamily="system-ui, sans-serif">1,135</text>
  <text x="738.6666666666667" y="234" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">38 new this month</text>
  <rect x="723.6666666666667" y="153" width="239.33333333333334" height="98" rx="8" fill="none" stroke="#4a9eff" strokeWidth="1.2" strokeDasharray="4 3"/>
  <rect x="842.0000000000001" y="174" width="112" height="20" rx="5" fill="#0d1220" stroke="#334155" strokeWidth="1"/>
  <text x="853.0000000000001" y="188" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⠿</text>
  <text x="882.0000000000001" y="188" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="ui-monospace, monospace">4 × 1</text>
  <line x1="908.0000000000001" y1="178" x2="908.0000000000001" y2="190" stroke="#334155" strokeWidth="1.2"/>
  <text x="922.0000000000001" y="188" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">✎</text>
  <text x="942.0000000000001" y="188" fill="#f87171" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">🗑</text>
  <path d="M946.0000000000001,249 L961.0000000000001,249 L961.0000000000001,234" fill="none" stroke="#4a9eff" strokeWidth="3"/>
  <text x="244.0" y="265" fill="#64748b" fontSize="8" fontWeight="700" fontFamily="system-ui, sans-serif">Revenue by month</text>
  <rect x="240.0" y="270" width="476.6666666666667" height="136" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252.0" y="288" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Revenue by month</text>
  <rect x="274.9" y="336.8" width="44.7" height="45.2" rx="2" fill="#4a9eff" fillOpacity="0.85"/>
  <text x="297.22222222222223" y="393" fill="#64748b" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">05</text>
  <rect x="349.3" y="331.0" width="44.7" height="51.0" rx="2" fill="#4a9eff" fillOpacity="0.85"/>
  <text x="371.6666666666667" y="393" fill="#64748b" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">06</text>
  <rect x="423.8" y="333.9" width="44.7" height="48.1" rx="2" fill="#4a9eff" fillOpacity="0.85"/>
  <text x="446.11111111111114" y="393" fill="#64748b" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">07</text>
  <rect x="498.2" y="320.8" width="44.7" height="61.2" rx="2" fill="#4a9eff" fillOpacity="0.85"/>
  <text x="520.5555555555555" y="393" fill="#64748b" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">08</text>
  <rect x="572.7" y="312.0" width="44.7" height="70.0" rx="2" fill="#4a9eff" fillOpacity="0.85"/>
  <text x="595.0" y="393" fill="#64748b" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">09</text>
  <rect x="647.1" y="316.4" width="44.7" height="65.6" rx="2" fill="#4a9eff" fillOpacity="0.85"/>
  <text x="669.4444444444443" y="393" fill="#64748b" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">10</text>
  <text x="730.6666666666667" y="265" fill="#64748b" fontSize="8" fontWeight="700" fontFamily="system-ui, sans-serif">Periods to look at</text>
  <rect x="726.6666666666667" y="270" width="233.33333333333334" height="136" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="738.6666666666667" y="288" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Periods to look at</text>
  <circle cx="742.6666666666667" cy="309" r="3.5" fill="#fb923c"/>
  <text x="752.6666666666667" y="312" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">2026-10</text>
  <text x="948.0000000000001" y="312" fill="#cbd5e1" fontSize="9.5" textAnchor="end" fontFamily="system-ui, sans-serif">4,206</text>
  <circle cx="742.6666666666667" cy="333" r="3.5" fill="#4ade80"/>
  <text x="752.6666666666667" y="336" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">2026-09</text>
  <text x="948.0000000000001" y="336" fill="#cbd5e1" fontSize="9.5" textAnchor="end" fontFamily="system-ui, sans-serif">9,812</text>
  <circle cx="742.6666666666667" cy="357" r="3.5" fill="#4ade80"/>
  <text x="752.6666666666667" y="360" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">2026-08</text>
  <text x="948.0000000000001" y="360" fill="#cbd5e1" fontSize="9.5" textAnchor="end" fontFamily="system-ui, sans-serif">8,965</text>
  <rect x="240" y="416" width="720" height="82" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="436" fill="#94a3b8" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Period</text>
  <rect x="293.92" y="423" width="117" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="352.42" y="437.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">🗑 Remove the period</text>
  <text x="252" y="458" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">OPENS ON</text>
  <rect x="252" y="464" width="130" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="262" y="478.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">This month            ▾</text>
  <text x="392" y="458" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DATE COLUMN</text>
  <rect x="392" y="464" width="130" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="402" y="478.5" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">DOC_DATE</text>
  <text x="532" y="458" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">OR DICTIONARY ITEM</text>
  <rect x="532" y="464" width="140" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="542" y="478.5" fill="#475569" fontSize="9.5" fontFamily="system-ui, sans-serif"></text>
  <text x="686" y="477" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Date bases (optional) ·</text>
  <rect x="801.48" y="464" width="87" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="844.98" y="478.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Add a basis</text>
  <rect x="240" y="508" width="720" height="94" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="528" fill="#94a3b8" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Filters</text>
  <rect x="299.24" y="515" width="82" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="340.24" y="529.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Add filter</text>
  <text x="252" y="550" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ID</text>
  <rect x="252" y="556" width="68" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="262" y="570.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">company</text>
  <text x="326" y="550" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LABEL</text>
  <rect x="326" y="556" width="74" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="336" y="570.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Company</text>
  <text x="406" y="550" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DICTIONARY KEY</text>
  <rect x="406" y="556" width="112" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="416" y="570.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">COMPANY_ID</text>
  <text x="524" y="550" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CONNECTOR</text>
  <rect x="524" y="556" width="76" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="534" y="570.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">sales ▾</text>
  <text x="606" y="550" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">QUERY</text>
  <rect x="606" y="556" width="112" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="616" y="570.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">companies_get ▾</text>
  <text x="724" y="550" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">VALUE COLUMN</text>
  <rect x="724" y="556" width="88" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="734" y="570.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">ID</text>
  <text x="818" y="550" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LABEL COLUMN</text>
  <rect x="818" y="556" width="88" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="828" y="570.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">NAME</text>
  <rect x="912" y="556" width="22" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="923.0" y="570.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">🗑</text>
  <text x="252" y="592" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Reaches: Revenue, Orders, Revenue by month · </text>
  <text x="466.20000000000005" y="592" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">not: Customers, Periods to look at</text>
  <line x1="221" y1="614" x2="979" y2="614" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="638" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">5 widget(s)</text>
  <rect x="896" y="624" width="64" height="22" rx="5" fill="url(#dbe-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="928.0" y="638.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save</text>
  <rect x="826" y="624" width="62" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="857.0" y="638.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Cancel</text>
  <rect x="20" y="76" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="91" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Title, description</text>
  <text x="30" y="104" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">shown in the dashboard's bar</text>
  <line x1="200" y1="93.0" x2="240" y2="92" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dbe-arrow)"/>
  <rect x="20" y="136" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="151" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Add widget</text>
  <text x="30" y="164" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ten kinds; opens its dialog</text>
  <line x1="200" y1="153.0" x2="320.52" y2="131" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dbe-arrow)"/>
  <rect x="1000" y="110" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="125" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Grip: drag to move</text>
  <text x="1010" y="138" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">arrows move, Shift + arrows size</text>
  <line x1="1000" y1="127.0" x2="853.0000000000001" y2="178" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dbe-arrow)"/>
  <rect x="20" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Live widgets</text>
  <text x="30" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the same cards as the dashboard</text>
  <line x1="200" y1="317.0" x2="358.33333333333337" y2="340" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dbe-arrow)"/>
  <rect x="20" y="446" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="461" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Period</text>
  <text x="30" y="474" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">default preset, date column</text>
  <line x1="200" y1="463.0" x2="252" y2="474" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dbe-arrow)"/>
  <rect x="1000" y="176" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="191" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Size and edit</text>
  <text x="1010" y="204" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">4 columns × 1 row · ✎ · 🗑</text>
  <line x1="1000" y1="193.0" x2="932.0000000000001" y2="184" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dbe-arrow)"/>
  <rect x="1000" y="246" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="261" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Corner: drag to size</text>
  <text x="1010" y="274" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">whole columns and rows</text>
  <line x1="1000" y1="263.0" x2="962.0000000000001" y2="250" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dbe-arrow)"/>
  <rect x="1000" y="568" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="583" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">What the filter reaches</text>
  <text x="1010" y="596" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">widgets with the dictionary key</text>
  <line x1="1000" y1="585.0" x2="780" y2="589" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dbe-arrow)"/>
  <rect x="1000" y="610" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="625" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Cancel / Save</text>
  <text x="1010" y="638" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">unsaved changes are confirmed</text>
  <line x1="1000" y1="627.0" x2="896" y2="635" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dbe-arrow)"/>
</svg>

| Part | Content |
|---|---|
| **Title**, **Description** | Shown at the top of the dashboard; the *In the other languages* block under them gives both in the other languages — see [Texts in other languages](#languages). |
| **Read again every (seconds)** | Beside them: makes the dashboard [live](#live), 5 to 3,600 seconds. Blank: on demand. |
| **Keep this one as it is on upgrade (an upgrade of the application then leaves it as saved here)** | Ticked, an upgrade of the application that ships the dashboard leaves it as saved here. |
| **Buttons in its bar** | The dashboard's own buttons, drawn in its bar — see [Buttons in the dashboard's bar](#bar-actions). |
| **Add widget** | Chart, KPI, Table, **Figure**, **List**, **Bars**, **Pivot**, **Text**, **Links** or **Jobs**: the widget's dialog opens on that kind, and **Cancel** leaves nothing behind. |
| The grid | The real widgets, drawn with live data as the dashboard shows them, each under its label. Hovering a card shows its tools: the **grip**, its size (`4 × 1`, columns × rows), **✎** to edit it and the bin to remove it. A card is moved by **drag and drop** — its grip dragged onto another card, a bar showing on which side it will land — and sized by its **bottom-right corner**, in whole columns (1 to 12) and rows (1 to 8). The grip takes the keyboard too: arrows move the card, Shift + arrows size it. |
| **Period** | **Add a period** / **Remove the period**: **Opens on** (a preset, or *App default (Liberty Next → Administer → App)*), **Date column** or **or dictionary item**, and optional **Date bases** (key, label, date column or dictionary item). |
| **Filters** | **Add filter**: **Id**, **Label**, **Dictionary key**, **Choices from** — **A query** (the **Connector**, the **Query**, the **Value column** and the **Label column** that fill the dropdown) or **Fixed choices** (**Choices**, one per line, `value = label`, and **Offer "All"**) —, and **Value at opening** — the value the dashboard opens on (blank: *none: every value*). Under each filter, *Reaches: …* names the widgets it filters — see [Filters](#filters) —, and an *In the other languages* block gives its label in the other languages. A filter left without an id or a label stops the save: *A filter has no id or no label yet: complete it or remove it.* |

The footer counts the widgets and holds **Cancel** and **Save**. Closing the editor with unsaved changes asks whether to save them, discard them or keep editing.

### The widget dialog \{#widget-dialog\}

The **✎** of a card opens the **Widget** dialog: the ten kinds as tabs at the top — a widget can change kind —, then **Label**, **Width (1–12)**, **Height (rows)**, **Read again every (seconds)** (not for Text and Links), **Subtitle**, the connector and the query, and the fields of the kind (see [Widgets](#widgets)). The connector list holds the SQL connectors and the API connectors, each tagged *SQL* or *API*: for an API connector, the list below offers its endpoints — see [A widget on an API endpoint](#api-endpoint). A Figure takes **Actions on what it counts** and a List **Each line's actions** — see [Buttons on a card](#card-actions). Below the fields, a preview draws the widget with live data as soon as the required fields are set. The footer shows the widget's kind (`stat`, `list`…) on the left, **Cancel** and **Save** on the right.

### Texts in other languages \{#languages\}

A dashboard reads in the user's language. Every text it shows is given in the other languages in the editor itself, in an **In the other languages** block under the field: one line per language, one box per text. A box left blank shows the text as written (*Left blank, the text above is shown.*).

<svg viewBox="0 0 1200 422" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="dbl-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="dbl-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="dbl-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="dbl-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="380" rx="14" fill="url(#dbl-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="11.5" fontWeight="700" fontFamily="system-ui, sans-serif">Sales overview</text>
  <text x="340" y="46" fill="#64748b" fontSize="9.5" fontFamily="ui-monospace, monospace">sales · overview</text>
  <line x1="220" y1="62" x2="980" y2="62" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="84" fill="#94a3b8" fontSize="7.8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">TITLE</text>
  <rect x="240" y="89" width="354" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="103.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Sales overview</text>
  <text x="606.0" y="84" fill="#94a3b8" fontSize="7.8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">DESCRIPTION</text>
  <rect x="606.0" y="89" width="354" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="616.0" y="103.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Orders, revenue and margin of the month</text>
  <rect x="240" y="124" width="720" height="58" rx="8" fill="none" stroke="#334155" strokeWidth="1" strokeDasharray="4 3"/>
  <text x="250" y="139" fill="#94a3b8" fontSize="7.6" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">IN THE OTHER LANGUAGES</text>
  <text x="383.7216" y="139" fill="#64748b" fontSize="7.6" fontFamily="system-ui, sans-serif">Left blank, the text above is shown.</text>
  <text x="250" y="169" fill="#cbd5e1" fontSize="8.6" fontFamily="system-ui, sans-serif">French</text>
  <text x="326.0" y="152" fill="#94a3b8" fontSize="7.4" fontFamily="system-ui, sans-serif">Title</text>
  <rect x="326.0" y="156" width="308" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="336.0" y="169.5" fill="#94a3b8" fontSize="8.6" fontFamily="system-ui, sans-serif">Vue d'ensemble des ventes</text>
  <text x="642.0" y="152" fill="#94a3b8" fontSize="7.4" fontFamily="system-ui, sans-serif">Description</text>
  <rect x="642.0" y="156" width="308" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="652.0" y="169.5" fill="#94a3b8" fontSize="8.6" fontFamily="system-ui, sans-serif">Commandes, chiffre d'affaires et marge du mois</text>
  <rect x="240" y="195" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="257" y="204" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Keep this one as it is on upgrade (an upgrade of the application then leaves it as saved here)</text>
  <text x="240" y="237" fill="#94a3b8" fontSize="8.6" fontWeight="700" fontFamily="system-ui, sans-serif">Add widget:</text>
  <rect x="302.976" y="222" width="45" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="325.476" y="236.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Chart</text>
  <rect x="353.976" y="222" width="36" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="371.976" y="236.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">KPI</text>
  <rect x="395.976" y="222" width="45" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="418.476" y="236.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Table</text>
  <rect x="446.976" y="222" width="50" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="471.976" y="236.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Figure</text>
  <rect x="502.976" y="222" width="41" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="523.476" y="236.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">List</text>
  <rect x="549.976" y="222" width="41" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="570.476" y="236.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Bars</text>
  <rect x="596.976" y="222" width="41" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="617.476" y="236.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Pivot</text>
  <rect x="643.976" y="222" width="41" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="664.476" y="236.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Text</text>
  <rect x="690.976" y="222" width="45" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="713.476" y="236.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Links</text>
  <rect x="741.976" y="222" width="41" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="762.476" y="236.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Jobs</text>
  <line x1="220" y1="252" x2="980" y2="252" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="266" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Widget — Figure</text>
  <text x="240" y="284" fill="#94a3b8" fontSize="7.8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">LABEL</text>
  <rect x="240" y="289" width="232" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="303.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Orders</text>
  <text x="484.0" y="284" fill="#94a3b8" fontSize="7.8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">SUBTITLE</text>
  <rect x="484.0" y="289" width="232" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="494.0" y="303.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">This month</text>
  <text x="728.0" y="284" fill="#94a3b8" fontSize="7.8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">SUB LINE</text>
  <rect x="728.0" y="289" width="232" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="738.0" y="303.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">&#123;AMOUNT:integer&#125; €</text>
  <rect x="240" y="324" width="720" height="58" rx="8" fill="none" stroke="#334155" strokeWidth="1" strokeDasharray="4 3"/>
  <text x="250" y="339" fill="#94a3b8" fontSize="7.6" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">IN THE OTHER LANGUAGES</text>
  <text x="383.7216" y="339" fill="#64748b" fontSize="7.6" fontFamily="system-ui, sans-serif">Left blank, the text above is shown.</text>
  <text x="250" y="369" fill="#cbd5e1" fontSize="8.6" fontFamily="system-ui, sans-serif">French</text>
  <text x="326.0" y="352" fill="#94a3b8" fontSize="7.4" fontFamily="system-ui, sans-serif">Label</text>
  <rect x="326.0" y="356" width="150" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="336.0" y="369.5" fill="#94a3b8" fontSize="8.6" fontFamily="system-ui, sans-serif">Commandes</text>
  <text x="484.0" y="352" fill="#94a3b8" fontSize="7.4" fontFamily="system-ui, sans-serif">Subtitle</text>
  <rect x="484.0" y="356" width="150" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="494.0" y="369.5" fill="#94a3b8" fontSize="8.6" fontFamily="system-ui, sans-serif">Ce mois-ci</text>
  <text x="642.0" y="352" fill="#94a3b8" fontSize="7.4" fontFamily="system-ui, sans-serif">Sub line</text>
  <rect x="642.0" y="356" width="150" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="652.0" y="369.5" fill="#94a3b8" fontSize="8.6" fontFamily="system-ui, sans-serif"></text>
  <text x="800.0" y="352" fill="#94a3b8" fontSize="7.4" fontFamily="system-ui, sans-serif">Unit</text>
  <rect x="800.0" y="356" width="150" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="810.0" y="369.5" fill="#94a3b8" fontSize="8.6" fontFamily="system-ui, sans-serif"></text>
  <rect x="20" y="84" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="99" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Title and description</text>
  <text x="30" y="112" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">as written</text>
  <line x1="200" y1="101.0" x2="240" y2="106" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dbl-arrow)"/>
  <rect x="20" y="142" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="157" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">In the other languages</text>
  <text x="30" y="170" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">one line per language</text>
  <line x1="200" y1="159.0" x2="240" y2="154" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dbl-arrow)"/>
  <rect x="1000" y="142" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="157" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Blank = the text above</text>
  <text x="1010" y="170" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">nothing to fill twice</text>
  <line x1="1000" y1="159.0" x2="920" y2="172" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dbl-arrow)"/>
  <rect x="20" y="182" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="197" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Keep on upgrade</text>
  <text x="30" y="210" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the application leaves it</text>
  <line x1="200" y1="199.0" x2="240" y2="200" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dbl-arrow)"/>
  <rect x="20" y="336" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="351" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Each card too</text>
  <text x="30" y="364" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">its own texts, by kind</text>
  <line x1="200" y1="353.0" x2="240" y2="352" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dbl-arrow)"/>
  <rect x="1000" y="336" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="351" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Fields of the card's kind</text>
  <text x="1010" y="364" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">sub line, unit, note…</text>
  <line x1="1000" y1="353.0" x2="900" y2="374" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dbl-arrow)"/>
</svg>

| Where | The block gives |
|---|---|
| The dashboard | Its **Title** and its **Description**. |
| A widget (its dialog) | Its **Label** and **Subtitle**, and by kind: the **Sub line** and **Unit** of a Figure; the **Count wording**, **Unit**, and the **Title column**, **Subtitle column** and **Tag column (a pill)** of a List; the **Note under the bars**, **Unit**, **Label column** and **Sub label column** of Bars; the **Text (Markdown)** of a Text. |
| A link of a Links widget | Its **Label** and its **Description**. |
| A filter | Its **Label**. |

A column given in another language names the column to read for the users of that language — for a query that returns one column per language (`TITLE`, `TITLE_FR`).

To make the dashboard reachable, add a **dashboard** entry to a menu ([Menus](./build/menus/item-types.md)); its permission is `dashboard:<app>.<id>`.

### In TOML \{#toml\}

```toml title="dashboards.toml"
[dashboards.sales.overview]
label = "Sales overview"
period = { column = "DOC_DATE", default = "thisMonth" }

  [[dashboards.sales.overview.widgets]]
  type = "kpi"
  label = "Revenue"
  connector = "sales"
  query = "revenue_by_company_get"
  column = "REVENUE"
  aggregation = "sum"
  compare_previous = true
  col_span = 4

  [[dashboards.sales.overview.widgets]]
  type = "chart"
  chart = "revenue_by_month"
  col_span = 8
  row_span = 2
```

In the file, the buttons of a card sit under the widget — `actions` for a Figure, `row_actions` for a List — and the dashboard's own buttons under the dashboard (`[[dashboards.<app>.<id>.actions]]`): the actions of a screen, with their steps.

```toml title="dashboards.toml — a figure card that resends what it counts"
[[dashboards.billing.it.widgets]]
type = "stat"
label = "Send failed"
connector = "billing"
query = "send_failed_count_get"      # one row: COUNT, ANY = 'Y' when COUNT > 0
value_column = "COUNT"
tone = "red"
open = "/screen/billing/invoices?STATUS=9904"

  [[dashboards.billing.it.widgets.actions]]
  id = "resend_all"
  type = "chain"
  label = "Resend all {COUNT}"
  l = { fr = "Tout renvoyer ({COUNT})" }
  visible_when = [{ field = "ANY", value = "Y" }]

    [[dashboards.billing.it.widgets.actions.steps]]
    id = "start"
    type = "call_plugin"
    callable = "billing.bulk:resend_all"     # starts the job, answers its id
    bind_result = true

    [[dashboards.billing.it.widgets.actions.steps]]
    id = "watch"
    type = "follow"
    title = "Resend in progress"
    callable = "billing.bulk:job_state"      # state, total, processed, succeeded, failed, summary
    cancel_callable = "billing.bulk:job_cancel"
    cancel_message = "Stop this resend? What is sent stays sent."
    param_binds = [{ param = "id", source = "start.first_row.job_id" }]
```

```toml title="dashboards.toml — a button in the dashboard's bar"
[[dashboards.billing.it.actions]]
id = "recompute"
type = "chain"
label = "Recompute"
l = { fr = "Recalculer" }

  [[dashboards.billing.it.actions.steps]]
  id = "count"
  type = "call_plugin"
  callable = "billing.stats:recompute"     # has the source count its figures again
  bind_result = true

  [[dashboards.billing.it.actions.steps]]
  id = "said"
  type = "notify"
  tone = "ok"
  message = "Figures counted again at {count.first_row.at}."
```

The function named by a `follow` step answers the job's state: `state` (`queued`, `running`, `succeeded`, `failed` or `cancelled`) and, as far as it knows them, `total`, `processed`, `succeeded`, `failed`, a `summary` line and an `error`. Its last answer is kept under the step's id for the steps after it.

A links card fed by an application's function, beside a page of Liberty written in the card:

```toml title="dashboards.toml — a links card"
[[dashboards.files.home.widgets]]
type = "links"
label = "My folders"
callable = "files.home:j_folder_links"   # answers {links: [...]} for the reader
col_span = 6

  [[dashboards.files.home.widgets.links]]
  route = "/app/nomafile/files?space=3&path=invoices"
  label = "Invoices"
  icon = "folder"
```

The function answers `{links: [...]}`, each link in the card's own shape: `menu`, `route` or `url`, with `label`, `description`, `icon` and the labels in other languages (`l`).

---

## Integrity \{#integrity\}

**Deploy → Integrity** checks every widget and every saved chart: its source must be a query of its SQL connector, or an endpoint of its API connector that answers rows (one whose **Rows** setting says where the list is). An endpoint that answers no rows, and a query or an endpoint that does not exist, are reported as errors (*Missing query*), with a link to the dashboard or the chart.

---

## Tips \{#tips\}

- Give the dashboard a period rather than date filters in each query: one control, and the comparison comes for free.
- For a synthesis page, write one small query per Figure or List and let the query compute the tone: the dashboard only shows it.
- A KPI with `none` shows the first row's value: let the query compute the figure when the aggregation is complex.
- Keep the cache on for dashboards opened often; **↻** always gives fresh figures.
- Give each figure card the route of the rows it counts (**A click opens**): the reader goes from the figure to the list in one click, with the dashboard's filters applied.
- For a work queue, let the query return a `TONE` column and use **Colour from a column**: the card turns red only when there is something to do.
- Keep **Read again every** for dashboards watched on screen (a queue, a monitor); a long rhythm (30 to 60 seconds) is enough, and a widget that must move faster takes its own.
