---
title: A screen on an API endpoint
description: "In Liberty Next a screen can read the rows of an API endpoint instead of an SQL query, and save through endpoints: the same grid and record form, filters from the endpoint's parameters and from the columns, the server's own sort and pages, what it says about its list, saves that go through the application that owns the data with its own rules and messages kept on screen — and Saves through, for a screen read by SQL and saved by an API."
keywords: [Liberty Next, screen, API endpoint, REST, grid, record form, save through API, Saves through, filters, row limit, server paging, page_param, total_field, sort_param, message_field, warning_fields, data scope, low-code, JD Edwards form]
---

# A screen on an API endpoint

A screen does not need a database behind it. It can **read the rows an API returns** and **save through the API's own calls**: the grid, the filters, the record form, the actions, the permissions and the AI assistant work as on any screen, and every save goes through the application that owns the data — with its rules, its defaults and its messages.

Two set-ups:

| Set-up | Read | Save |
|---|---|---|
| **A screen on an API** | An endpoint | Endpoints |
| **Saves through** | An SQL query — fast, every column, paging | Endpoints of another connector |

---

## At a glance

<svg viewBox="0 0 1200 380" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="aps-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="aps-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="aps-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="aps-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="340" rx="14" fill="url(#aps-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Two set-ups</text>
  <rect x="240" y="70" width="720" height="130" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="90" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">A SCREEN ON AN API</text>
  <rect x="254" y="114" width="170" height="52" rx="8" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="339.0" y="137.0" fill="#4a9eff" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Read endpoint</text>
  <text x="339.0" y="152.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">its rows, its parameters</text>
  <line x1="424" y1="140" x2="490" y2="140" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#aps-flow)"/>
  <text x="457" y="132" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">reads</text>
  <rect x="492" y="104" width="190" height="80" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="502" y="120" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SCREEN — GRID + RECORD FORM</text>
  <rect x="502" y="128" width="170" height="12" rx="3" fill="rgba(255,255,255,0.04)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="502" y="144" width="170" height="12" rx="3" fill="rgba(255,255,255,0.04)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="502" y="160" width="170" height="12" rx="3" fill="rgba(255,255,255,0.04)" stroke="#1f2937" strokeWidth="1"/>
  <line x1="682" y1="140" x2="748" y2="140" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#aps-flow)"/>
  <text x="715" y="132" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">saves</text>
  <rect x="750" y="100" width="190" height="38" rx="8" fill="rgba(255,159,10,0.10)" stroke="rgba(255,159,10,0.50)" strokeWidth="1.2"/>
  <text x="845.0" y="116.0" fill="#fb923c" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Endpoints</text>
  <text x="845.0" y="131.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">insert · update · delete</text>
  <line x1="845" y1="138" x2="845" y2="154" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#aps-flow)"/>
  <rect x="750" y="156" width="190" height="30" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="845.0" y="175.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">The application's own rules</text>
  <rect x="240" y="220" width="720" height="130" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="240" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">SAVES THROUGH</text>
  <rect x="254" y="264" width="170" height="52" rx="8" fill="rgba(50,215,75,0.10)" stroke="rgba(50,215,75,0.50)" strokeWidth="1.2"/>
  <text x="339.0" y="287.0" fill="#4ade80" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">SQL query</text>
  <text x="339.0" y="302.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">fast, every column, paging</text>
  <line x1="424" y1="290" x2="490" y2="290" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#aps-flow)"/>
  <text x="457" y="282" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">reads</text>
  <rect x="492" y="254" width="190" height="80" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="502" y="270" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SCREEN — GRID + RECORD FORM</text>
  <rect x="502" y="278" width="170" height="12" rx="3" fill="rgba(255,255,255,0.04)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="502" y="294" width="170" height="12" rx="3" fill="rgba(255,255,255,0.04)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="502" y="310" width="170" height="12" rx="3" fill="rgba(255,255,255,0.04)" stroke="#1f2937" strokeWidth="1"/>
  <line x1="682" y1="290" x2="748" y2="290" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#aps-flow)"/>
  <text x="715" y="282" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">saves</text>
  <rect x="750" y="250" width="190" height="38" rx="8" fill="rgba(255,159,10,0.10)" stroke="rgba(255,159,10,0.50)" strokeWidth="1.2"/>
  <text x="845.0" y="266.0" fill="#fb923c" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Endpoints</text>
  <text x="845.0" y="281.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">insert · update · delete</text>
  <line x1="845" y1="288" x2="845" y2="304" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#aps-flow)"/>
  <rect x="750" y="306" width="190" height="30" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="845.0" y="325.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">The application's own rules</text>
  <rect x="20" y="90" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="105" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Rows from an API</text>
  <text x="30" y="118" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">filters = its parameters</text>
  <line x1="200" y1="107.0" x2="254" y2="140" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#aps-arrow)"/>
  <rect x="20" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Read stays in SQL</text>
  <text x="30" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">only the save changes</text>
  <line x1="200" y1="267.0" x2="254" y2="290" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#aps-arrow)"/>
  <rect x="1000" y="90" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="105" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Marked "Changes data"</text>
  <text x="1010" y="118" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">each with its permission</text>
  <line x1="1000" y1="107.0" x2="940" y2="112" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#aps-arrow)"/>
  <rect x="1000" y="170" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The server's refusal</text>
  <text x="1010" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">is the save's error</text>
  <line x1="1000" y1="187.0" x2="940" y2="178" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#aps-arrow)"/>
  <rect x="1000" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">No mapping to write</text>
  <text x="1010" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">by name or dictionary item</text>
  <line x1="1000" y1="317.0" x2="940" y2="262" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#aps-arrow)"/>
</svg>

---

## Read an endpoint \{#read\}

In the [Screen Designer](./overview.md), stage **Data**: choose the API connector as **Connector**, then the endpoint as **Read query**. The list offers the endpoints that say where their rows are (**Rows**, in the [endpoint editor](../api-endpoints.md#answer)).

The edit button beside **Read query** (and beside each save query) opens the endpoint in its connector's editor; a new endpoint is made there, in the [API connector](../api-endpoints.md).

The grid is the same. Its columns are named by the endpoint; their labels come from the screen, then the dictionary, then the server's own titles. The page is titled by the screen's label, in the reader's language, as a screen on a query is; the screen's description goes under the title when it says more than the label.

### What the endpoint says about its list \{#note\}

An endpoint may answer a sentence with its rows — its **Message field**, set in the [endpoint editor](../api-endpoints.md#answer): the screen shows it in a banner above the list. A scheduler that is off, an inbox shared with a team, an account the server does not know: the reader learns why the list looks as it does.

### What the screen fills by itself \{#own-params\}

Some parameters of the endpoint are not offered as inputs, because the screen gives them itself: the row limit, the page, the sort and its direction, each filter's operator ([below](#limit)), and `LIBERTY_LANG` — the reader's language (`en`, `fr`), given by the server, never by the browser. On a screen read by a query, `LIBERTY_POOL` (the environment picked) and `LIBERTY_LANG` are not offered either: the server sets them.

### Filters \{#filters\}

- **The endpoint's parameters** are shown above the grid — their example as a placeholder, their help as a tooltip, a dropdown for a closed list of values. A parameter that has a filter column of the same name goes to the filter panel instead.
- **Every column flagged as a filter** is in the advanced filters, with the operators of a query — contains, equals, not equals, starts with, ends with, is empty, is not empty, a range — and a pick-list when the column has an enum or a lookup. These filters apply to the rows the endpoint returned. An *equals* may take several values (`a,b`: one of them), and on a column holding several values, each is compared.
- **A server that filters with an operator.** When the endpoint names a **Filter operator suffix**, the operator picked on the screen (contains, equals, starts with, empty…) is sent beside the value, in the parameter of that name (`NAME__op`), and the server applies it on everything it holds; **Operators in the server's words** translate them when its words differ.
- A screen's own **parameters** — the header of a detail form — can be required, so that the endpoint is never called on a blank header.

### Row limit, total, sort and pages \{#limit\}

What a screen can do with a long list depends on what the server can do; the endpoint says it in the **Rows** group of its [editor](../api-endpoints.md#answer), and the screen follows.

<svg viewBox="0 0 1200 416" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="apsl-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="apsl-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="apsl-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="apsl-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="372" rx="14" fill="url(#apsl-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Orders</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Customer orders kept by the order server.</text>
  <rect x="240" y="80" width="720" height="26" rx="6" fill="rgba(74,158,255,0.08)" stroke="rgba(74,158,255,0.35)" strokeWidth="1"/>
  <text x="252" y="97" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">ⓘ  Archived orders are not listed: the server keeps them apart.</text>
  <rect x="240" y="116" width="720" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="133.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ORDER</text>
  <text x="370" y="133.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CUSTOMER</text>
  <text x="540" y="133.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DATE ▼</text>
  <text x="670" y="133.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">STATUS</text>
  <text x="820" y="133.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">AMOUNT</text>
  <rect x="240" y="148" width="720" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="164.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">SO-20481</text>
  <text x="370" y="164.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="540" y="164.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">24/10/2026</text>
  <rect x="670" y="153.0" width="37" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="688.5" y="164.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Open</text>
  <text x="820" y="164.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1,250.00</text>
  <rect x="240" y="178" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="194.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">SO-20480</text>
  <text x="370" y="194.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Beta SARL</text>
  <text x="540" y="194.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">24/10/2026</text>
  <rect x="670" y="183.0" width="51" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="695.5" y="194.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Shipped</text>
  <text x="820" y="194.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">830.50</text>
  <rect x="240" y="208" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">SO-20479</text>
  <text x="370" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="540" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">23/10/2026</text>
  <rect x="670" y="213.0" width="37" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="688.5" y="224.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Open</text>
  <text x="820" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">2,410.00</text>
  <rect x="240" y="238" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">SO-20478</text>
  <text x="370" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Beta SARL</text>
  <text x="540" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">23/10/2026</text>
  <rect x="670" y="243.0" width="51" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="695.5" y="254.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">On hold</text>
  <text x="820" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">96.00</text>
  <text x="240" y="291" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Showing 26–50 of 48 000</text>
  <rect x="810" y="276" width="26" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="823" y="291" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">‹</text>
  <rect x="840" y="276" width="26" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="853" y="291" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">1</text>
  <rect x="870" y="276" width="26" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="883" y="291" fill="#4a9eff" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">2</text>
  <rect x="900" y="276" width="26" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="913" y="291" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">3</text>
  <rect x="930" y="276" width="26" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="943" y="291" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">›</text>
  <rect x="640" y="312" width="320" height="64" rx="8" fill="#111827" stroke="rgba(255,159,10,0.55)" strokeWidth="1.2"/>
  <rect x="640" y="312" width="4" height="64" rx="2" fill="#fb923c"/>
  <text x="654" y="329" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Orders · SO-20478</text>
  <text x="948" y="329" fill="#94a3b8" fontSize="9.5" textAnchor="end" fontFamily="system-ui, sans-serif">✕</text>
  <text x="654" y="346" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Order updated: delivery date moved to 30/10/2026.</text>
  <text x="654" y="362" fill="#fb923c" fontSize="9" fontFamily="system-ui, sans-serif">• Credit limit reached for Beta SARL</text>
  <rect x="20" y="76" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="91" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Message field</text>
  <text x="30" y="104" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">what the server says of its list</text>
  <line x1="200" y1="93.0" x2="240" y2="93" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#apsl-arrow)"/>
  <rect x="20" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Sort parameter</text>
  <text x="30" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">sorted by the server, on all rows</text>
  <line x1="200" y1="177.0" x2="550" y2="132" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#apsl-arrow)"/>
  <rect x="20" y="272" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="287" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Total of the rows</text>
  <text x="30" y="300" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">what the server holds</text>
  <line x1="200" y1="289.0" x2="240" y2="287" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#apsl-arrow)"/>
  <rect x="1000" y="246" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="261" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Page parameter</text>
  <text x="1010" y="274" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">each page asked of the server</text>
  <line x1="1000" y1="263.0" x2="885" y2="280" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#apsl-arrow)"/>
  <rect x="1000" y="326" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="341" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">After a save</text>
  <text x="1010" y="354" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">message + warnings, kept</text>
  <line x1="1000" y1="343.0" x2="960" y2="344" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#apsl-arrow)"/>
</svg>

| The endpoint names | What the screen does |
|---|---|
| **Row limit parameter** | Fills it from the screen's own *Max rows*. Without it, the number of rows is the endpoint's, capped again by the screen. |
| **"More rows" flag** | Says the result is truncated when the server says there is more. |
| **Total of the rows** | Says how many rows the server holds: *first 300 of 12,480* instead of only *truncated*. |
| **Page parameter** (with the row limit and the total) | The pager shows the server's pages — *Showing 26–50 of 48,000* — and asks the server for each one: every row can be reached. |
| **Sort parameter**, **Sort direction parameter** | A click on a column heading sorts on the server, on everything it holds, not on the rows returned. **Ascending / descending** and **Columns as the server sorts them** give the server's own words when they differ. |

With server pages, the sort and the filters stay the server's, on all its rows; the grid's own search and grouping act on the page in view. The server's total is said only when the rows shown are its own — not after a filter applied to what came back.

### A server that has nothing to list \{#empty\}

Some servers answer an error when a list is empty. The endpoint can name the refusals that mean *no rows*: the screen then shows an empty list instead of an error.

---

## Save through endpoints \{#save\}

**Update query**, **Insert query** and **Delete query** name endpoints marked **Changes data**. The grid and the record form save as they always do:

- the values of the row go to the endpoint's parameters **by name**; the value a row held when it was loaded is available as `<COLUMN>_ORIGINAL`;
- the screen's own parameters go with every save;
- **what the server refuses is the save's error**, in the server's words; its warnings come back with the save;
- a value the endpoint returns — a number the server assigned — comes back to the form;
- a column the screen does not send is left alone by the server; a column the user cleared is sent blank;
- a date goes to a variable marked **Date** in the connector's date format — the one written on the connector or detected on its server (see [Dates sent to the server](../../connectors.md#api-dates)); a server that reads its own format, a JD Edwards form, refuses a date sent as given;
- on a change, only what the user changed is sent to an endpoint served by a function: a field the user cleared reaches the function blank (`""`), a field not sent was left as it was — the function keeps the record's own value there.

The notification rules fire, and the assistant's write tools go through the same save.

### What the save said \{#notice\}

After a save through an endpoint, the form closes and a notice appears at the bottom right of the window, titled by the screen and the record's key. It gives the server's own words on what it did (the endpoint's **Message field**) and each of its warnings (**Warning fields**) on a line of its own. A plain message goes by itself; a notice with warnings stays until it is closed. The messages of the form's on-save steps are shown the same way.

When the save is refused, the server's message sits between the form's body and its buttons, always in sight — the form stays open on what was typed.

---

## Saves through — read by SQL, save by API \{#saves-through\}

When the data can be read from a database but must be written through the application — a JD Edwards form, an ERP's API — keep the screen on its query and choose the API connector in **Saves through**. The update, insert and delete then name endpoints of that connector.

No mapping is written: a parameter of the endpoint takes the value of the column of its name, else of the column that carries the same dictionary item (`ALPH` from `ABALPH`).

The read stays fast and complete; the save applies the application's own rules. Integrity, *Find usages*, renaming and packages follow the save connector.

---

## What differs from a screen on a query \{#limits\}

| On a query | On an endpoint |
|---|---|
| Paging by the server | The server's pages when the endpoint names its page parameter; otherwise its row limit, without paging |
| Filters translated to SQL | The endpoint's parameters (with the filter's operator when the server takes it), then filters on the rows returned |
| Sort by the server | By the server when the endpoint names its sort parameter; otherwise on the rows returned |
| Import of rows | Not available |
| Configured workbook export | Not available — the grid's own export works |
| Server-side summary | Not available |
| Audit mirror, change packages on its saves | Not available |
| Dictionary write rules (sequence, login, date) | The server decides |
| Source of a Data Explorer model | Not available |

---

## Access \{#access\}

The permission is the endpoint's — `api:<connector>:<endpoint>` — for the read and for each save; a screen whose read endpoint the user may not call is not in their menu. The screen's *editable when* rule is enforced, and the caller's **data scope** applies to the rows returned.

---

## In packages \{#packages\}

A screen travels whole: the endpoints it reads or saves through are listed under **API endpoints** in a [package](../packages.md), ticked by default like its queries; an endpoint served by a service brings that service with it. The screen's history records them too.

---

## Tips & best practices \{#tips\}

- Read by SQL and save by API whenever both are possible: the best of each.
- Declare the endpoint's **error fields**: a refused save must look like one.
- Flag as filters the columns people search on; name the row limit parameter so that *Max rows* drives the server.
- For a long list, name the **Total of the rows**, the **Page parameter** and the **Sort parameter** when the server has them: every row is then in reach, in the server's order.
- Name the **Message field**: what the server says after a save — and about its list — then reaches the user.
- Let a generator build the screen when one exists — **Create from…** creates the endpoints and the screen together.

---

## Related

- [API endpoints](../api-endpoints.md) · [Screens — overview](./overview.md) · [Columns](./columns.md)
- [Nomajde — a screen from a JDE form](../../../nomajde/ais/create-from.md)
