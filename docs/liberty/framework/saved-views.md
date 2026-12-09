---
title: Saved grid views
description: "Save a data grid's columns, sort, filters and grouping as a named view — your own views follow you across devices, and an admin can publish shared views with one set as the default, views that change how the list is read (offered as a switch above the grid), and the default view a screen takes from its application. Also covers the screen's Summary view — parent rows counted by the database, detail rows loaded on demand — and day-grain filtering on timestamp columns."
keywords: [Liberty Framework, grid views, saved views, views switch, views_switch, view parameters, view_from, application view, table view, summary view, columns, filters, sort, grouping, default view, shared views, day-grain filter, timestamp filter, lazy load, column widths, resize a column, Auto widths]
---

# Saved grid views

Any data grid — a screen's table or an ad-hoc Table View — can remember how you set it up. A **view** captures the grid's full presentation and lets you switch back to it in one click:

- which **columns** are visible, their **order** and the **widths** set by hand;
- the **sort**;
- the per-column **filters**;
- the **grouping**;
- the **page size**;
- on a screen, the choices made above the list: the [period at the top](build/screens/columns.md#period-at-the-top) and the date it is on, the [choices at the top](build/screens/columns.md#choices-at-the-top) and the [counted groups](build/screens/columns.md#counted-groups) ticked.

---

## At a glance

<svg viewBox="0 0 1320 354" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="svw-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="svw-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="svw-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="svw-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="314" rx="14" fill="url(#svw-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#4a9eff" fontSize="12" fontFamily="system-ui, sans-serif">▦</text>
  <text x="260" y="46" fill="#e2e8f0" fontSize="12.5" fontWeight="700" fontFamily="system-ui, sans-serif">Customers</text>
  <rect x="332.15" y="35" width="40" height="15" rx="4" fill="rgba(74,158,255,0.15)" stroke="rgba(74,158,255,0.45)" strokeWidth="1"/>
  <text x="352.15" y="45.8" fill="#4a9eff" fontSize="7.6" fontWeight="700" textAnchor="middle" fontFamily="ui-monospace, monospace">SELECT</text>
  <text x="260" y="60" fill="#94a3b8" fontSize="8" fontFamily="ui-monospace, monospace">crm.customers_get</text>
  <line x1="220" y1="70" x2="1100" y2="70" stroke="#1f2937" strokeWidth="1"/>
  <rect x="882" y="78" width="178" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="883" y="79" width="54" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="910.0" y="92.5" fill="#4a9eff" fontSize="8.4" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">▦ Table</text>
  <line x1="938" y1="83" x2="938" y2="95" stroke="#334155" strokeWidth="1"/>
  <text x="966.0" y="92.5" fill="#94a3b8" fontSize="8.4" textAnchor="middle" fontFamily="system-ui, sans-serif">▥ Chart</text>
  <line x1="994" y1="83" x2="994" y2="95" stroke="#334155" strokeWidth="1"/>
  <text x="1027.0" y="92.5" fill="#94a3b8" fontSize="8.4" textAnchor="middle" fontFamily="system-ui, sans-serif">≡ Summary</text>
  <rect x="238" y="110" width="61" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="268.5" y="124.5" fill="#4a9eff" fontSize="8.6" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Add row</text>
  <rect x="304" y="110" width="70" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="339.0" y="124.5" fill="#94a3b8" fontSize="8.6" textAnchor="middle" fontFamily="system-ui, sans-serif">✎ Bulk edit</text>
  <rect x="383" y="110" width="170" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="392" y="124.3" fill="#475569" fontSize="8.6" fontFamily="system-ui, sans-serif">⌕ Search…</text>
  <rect x="561" y="110" width="62" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="592.0" y="124.5" fill="#4a9eff" fontSize="8.6" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">▷ Run</text>
  <rect x="722" y="110" width="51" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="747.5" y="124.5" fill="#4a9eff" fontSize="8.6" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">▦ Views</text>
  <rect x="778" y="110" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="808.5" y="124.5" fill="#94a3b8" fontSize="8.6" textAnchor="middle" fontFamily="system-ui, sans-serif">⏷ Filters</text>
  <rect x="844" y="110" width="51" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="869.5" y="124.5" fill="#94a3b8" fontSize="8.6" textAnchor="middle" fontFamily="system-ui, sans-serif">⊞ Group</text>
  <rect x="900" y="110" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="930.5" y="124.5" fill="#94a3b8" fontSize="8.6" textAnchor="middle" fontFamily="system-ui, sans-serif">▥ Columns</text>
  <rect x="966" y="110" width="66" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="999.0" y="124.5" fill="#94a3b8" fontSize="8.6" textAnchor="middle" fontFamily="system-ui, sans-serif">⤓ Export ▾</text>
  <rect x="238" y="142" width="844" height="26" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="159" fill="#cbd5e1" fontSize="8" fontWeight="700" fontFamily="ui-monospace, monospace">CUSTOMER</text>
  <text x="360" y="159" fill="#cbd5e1" fontSize="8" fontWeight="700" fontFamily="ui-monospace, monospace">CUSTOMER NAME</text>
  <text x="620" y="159" fill="#cbd5e1" fontSize="8" fontWeight="700" fontFamily="ui-monospace, monospace">COUNTRY</text>
  <text x="740" y="159" fill="#cbd5e1" fontSize="8" fontWeight="700" fontFamily="ui-monospace, monospace">STATUS</text>
  <text x="890" y="159" fill="#cbd5e1" fontSize="8" fontWeight="700" fontFamily="ui-monospace, monospace">UPDATED</text>
  <rect x="238" y="172" width="844" height="26" rx="4" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="189" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">00001</text>
  <text x="360" y="189" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">ACME</text>
  <text x="620" y="189" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">FR</text>
  <text x="740" y="189" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">Active</text>
  <text x="890" y="189" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">27/10/2026</text>
  <rect x="238" y="202" width="844" height="26" rx="4" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="219" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">00002</text>
  <text x="360" y="219" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">Beta SARL</text>
  <text x="620" y="219" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">FR</text>
  <text x="740" y="219" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">Active</text>
  <text x="890" y="219" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">25/10/2026</text>
  <rect x="238" y="232" width="844" height="26" rx="4" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="249" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">00003</text>
  <text x="360" y="249" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">Gamma SA</text>
  <text x="620" y="249" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">BE</text>
  <text x="740" y="249" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">Prospect</text>
  <text x="890" y="249" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">12/10/2026</text>
  <rect x="238" y="262" width="844" height="26" rx="4" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="279" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">00004</text>
  <text x="360" y="279" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">Delta GmbH</text>
  <text x="620" y="279" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">DE</text>
  <text x="740" y="279" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">Active</text>
  <text x="890" y="279" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">02/10/2026</text>
  <rect x="553" y="138" width="280" height="176" rx="8" fill="#111827" stroke="#475569" strokeWidth="1"/>
  <text x="565" y="156" fill="#cbd5e1" fontSize="8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">VIEWS</text>
  <text x="748.73952" y="156" fill="#4a9eff" fontSize="7.4" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RESET TO SHIPPED</text>
  <text x="701.6092799999999" y="156" fill="#4a9eff" fontSize="7.4" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SAVE AS…</text>
  <text x="673.0441599999999" y="156" fill="#4a9eff" fontSize="7.4" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SAVE</text>
  <line x1="561" y1="166" x2="825" y2="166" stroke="#1f2937" strokeWidth="1"/>
  <text x="565" y="184" fill="#64748b" fontSize="7.6" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">SHARED</text>
  <rect x="567" y="195" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M569.5,200.5 L571.8,202.8 L575.8,198" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="584" y="204" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">Standard · default</text>
  <rect x="567" y="217" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="584" y="226" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">Month-end</text>
  <text x="565" y="250" fill="#64748b" fontSize="7.6" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">MY VIEWS</text>
  <rect x="567" y="261" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="584" y="270" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">My French customers</text>
  <text x="817" y="270" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">🗑</text>
  <rect x="567" y="283" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="584" y="292" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">Month-end check</text>
  <text x="817" y="292" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">🗑</text>
  <rect x="20" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Views menu</text>
  <text x="30" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">shared and personal views</text>
  <line x1="200" y1="117.0" x2="732" y2="121" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svw-arrow)"/>
  <rect x="20" y="178" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="193" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Shared</text>
  <text x="30" y="206" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">published in the Screen Designer</text>
  <line x1="200" y1="195.0" x2="567" y2="200" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svw-arrow)"/>
  <rect x="20" y="258" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="273" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">My views</text>
  <text x="30" y="286" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">stored per user, on every device</text>
  <line x1="200" y1="275.0" x2="567" y2="266" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svw-arrow)"/>
  <rect x="1120" y="34" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="49" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Table · Chart · Summary</text>
  <text x="1130" y="62" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Summary when the screen has one</text>
  <line x1="1120" y1="51.0" x2="1072" y2="90" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svw-arrow)"/>
  <rect x="1120" y="128" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="143" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Save as… · Reset to shipped</text>
  <text x="1130" y="156" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Save shows on one of your views</text>
  <line x1="1120" y1="145.0" x2="823" y2="154" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svw-arrow)"/>
  <rect x="1120" y="258" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="273" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Delete view</text>
  <text x="1130" y="286" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">only your own views</text>
  <line x1="1120" y1="275.0" x2="817" y2="268" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svw-arrow)"/>
</svg>

---

## Your views vs shared views

The **Views** menu on the grid toolbar lists two groups:

- **Shared** — published, read-only views available to everyone on that screen, each named in the reader's language. An admin authors them in the [Screen Designer](build/screens/overview.md) (*Grid* stage, *Views* section), and may mark one as the **default** — the layout the grid opens with.
- **My views** — the views you save yourself. They are stored per user on the server, so they **follow you across devices and sessions**. You can have as many as you like per grid.

A regular user reads shared views and manages their own; publishing a view for everyone is an admin action in the Designer. The menu's header carries **Save** (on one of your views), **Save as…** and **Reset to shipped**; the default shared view reads *Standard · default*, a tick marks the view in use, and the button takes the name of the active view.

---

## Working with views

| Action | What it does |
|---|---|
| **Save as…** | Names the current columns, sort, filters and grouping — and the screen's choices above the list — as a new personal view. Reusing a name overwrites that view. |
| **Save** | Overwrites the active personal view in place (shown only when the active view is one of yours). |
| Select a view | Applies a shared or personal view: its layout and its choices, then reads the list again. |
| **Delete view** | Removes one of your own views (the trash icon). |
| **Reset to shipped** | In the Views menu: back to the layout the screen ships with — its default shared view, else its base layout. |
| **Reset** | Reverts to the screen's default shared view, or to its base column layout if there is none. Handy when an older saved state conflicts with a column that is now conditionally hidden. *Reset* lives in the Columns menu. |

The grid also remembers, **per device**, the last view you opened on each table — so you land back where you left off — while the views themselves live on the server.

### Column widths \{#widths\}

The columns fit their content at first. To widen or narrow one, drag the **right border** of its header: a dashed line shows where the border will land, and the width applies when the mouse is released (60 pixels at the narrowest).

<svg viewBox="0 0 1200 330" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="grz-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="grz-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="grz-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="grz-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="290" rx="14" fill="url(#grz-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="12.5" fontWeight="700" fontFamily="system-ui, sans-serif">Customers</text>
  <line x1="220" y1="60" x2="980" y2="60" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="70" width="180" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="84.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">⌕ Search…</text>
  <rect x="428" y="70" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="458.5" y="84.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">▦ Views</text>
  <rect x="495" y="70" width="72" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="531.0" y="84.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⏷ Filters</text>
  <rect x="573" y="70" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="603.5" y="84.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⊞ Group</text>
  <rect x="640" y="70" width="72" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="676.0" y="84.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">▥ Columns</text>
  <rect x="718" y="70" width="78" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="757.0" y="84.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⤓ Export ▾</text>
  <rect x="240" y="104" width="490" height="26" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="121" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CUSTOMER</text>
  <line x1="330" y1="109" x2="330" y2="125" stroke="#334155" strokeWidth="1"/>
  <text x="340" y="121" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CUSTOMER NAME</text>
  <line x1="540" y1="109" x2="540" y2="125" stroke="#334155" strokeWidth="1"/>
  <text x="550" y="121" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">COUNTRY</text>
  <line x1="630" y1="109" x2="630" y2="125" stroke="#334155" strokeWidth="1"/>
  <text x="640" y="121" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">STATUS</text>
  <line x1="730" y1="109" x2="730" y2="125" stroke="#334155" strokeWidth="1"/>
  <line x1="540" y1="107" x2="540" y2="127" stroke="#4a9eff" strokeWidth="2.4"/>
  <line x1="610" y1="100" x2="610" y2="256" stroke="#4a9eff" strokeWidth="1.2" strokeDasharray="4 3"/>
  <text x="575" y="97" fill="#4a9eff" fontSize="12" textAnchor="middle" fontFamily="system-ui, sans-serif">⟷</text>
  <rect x="240" y="134" width="490" height="26" rx="4" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="151" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">00001</text>
  <text x="340" y="151" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">ACME</text>
  <text x="550" y="151" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">FR</text>
  <text x="640" y="151" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">Active</text>
  <rect x="240" y="164" width="490" height="26" rx="4" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="181" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">00002</text>
  <text x="340" y="181" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">Beta SARL</text>
  <text x="550" y="181" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">FR</text>
  <text x="640" y="181" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">Active</text>
  <rect x="240" y="194" width="490" height="26" rx="4" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="211" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">00003</text>
  <text x="340" y="211" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">Gamma SAS</text>
  <text x="550" y="211" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">BE</text>
  <text x="640" y="211" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">Prospect</text>
  <rect x="240" y="224" width="490" height="26" rx="4" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="241" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">00004</text>
  <text x="340" y="241" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">Delta GmbH</text>
  <text x="550" y="241" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">DE</text>
  <text x="640" y="241" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">Active</text>
  <rect x="750" y="100" width="210" height="176" rx="8" fill="#111827" stroke="#475569" strokeWidth="1"/>
  <text x="762" y="118" fill="#cbd5e1" fontSize="8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">COLUMNS</text>
  <line x1="758" y1="128" x2="952" y2="128" stroke="#1f2937" strokeWidth="1"/>
  <rect x="764" y="137" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M766.5,142.5 L768.8,144.8 L772.8,140" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="781" y="146" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Customer</text>
  <rect x="764" y="157" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M766.5,162.5 L768.8,164.8 L772.8,160" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="781" y="166" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Customer name</text>
  <rect x="764" y="177" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M766.5,182.5 L768.8,184.8 L772.8,180" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="781" y="186" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Country</text>
  <rect x="764" y="197" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M766.5,202.5 L768.8,204.8 L772.8,200" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="781" y="206" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Status</text>
  <rect x="764" y="217" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="781" y="226" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">E-mail</text>
  <line x1="758" y1="240" x2="952" y2="240" stroke="#1f2937" strokeWidth="1"/>
  <text x="762" y="256" fill="#4a9eff" fontSize="8.2" fontFamily="system-ui, sans-serif">Select all</text>
  <text x="817.92" y="256" fill="#4a9eff" fontSize="8.2" fontFamily="system-ui, sans-serif">Reset</text>
  <text x="762" y="272" fill="#4a9eff" fontSize="8.6" fontWeight="700" fontFamily="system-ui, sans-serif">Auto widths</text>
  <rect x="20" y="82" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="97" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Drag the right border</text>
  <text x="30" y="110" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">of a header to resize</text>
  <line x1="200" y1="99.0" x2="538" y2="108" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#grz-arrow)"/>
  <rect x="20" y="210" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="225" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Dashed line</text>
  <text x="30" y="238" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">where the border will land</text>
  <line x1="200" y1="227.0" x2="610" y2="214" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#grz-arrow)"/>
  <rect x="1000" y="40" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="55" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Columns menu</text>
  <text x="1010" y="68" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">shown and hidden columns</text>
  <line x1="1000" y1="57.0" x2="680" y2="69" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#grz-arrow)"/>
  <rect x="1000" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Auto widths</text>
  <text x="1010" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">back to fit the content</text>
  <line x1="1000" y1="267.0" x2="830" y2="268" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#grz-arrow)"/>
</svg>

- The first resize keeps every other column at the width it had on screen: widening one column does not squeeze the others. When the columns are wider than the page, the grid scrolls sideways.
- A click on the header still sorts and a drag of the header still moves the column; the border does neither.
- A view saved after a resize keeps the widths, and opening it brings them back.
- **Columns → Auto widths**, offered once a column has been resized, gives the columns back to their content. **Reset** brings back the screen's default view with its own widths, or the base layout fitted to the content.

### What a screen remembers \{#screen-choices\}

Without any view saved, a screen keeps what its reader last chose above the list — the period at the top, the date it is on, the choices beside it — for each user and each screen, on the server: the choices follow the user to another browser, and the screen opens on them the next time. A period picked as *Last 30 days* stays the last 30 days, whatever the day. A screen opened from a link shows what the link says instead.

---

## Views that change how the list is read \{#views-params\}

A shared view may do more than show the rows another way: it may set **parameters of the screen's read** — **Parameters it sets**, in the view's form (*Grid → Views*, a view picked in **Saved layouts**). A list of events read one line per event, or every event of the invoices found gathered under their invoice; a processing log read as its runs, or flat, one line per event.

- Picking the view reads the list again with those values — only when one of them changes, so the view the grid opens on does not read the list twice.
- A parameter a view sets is not offered as an input above the list: the view says it. A blank value clears it.
- A view that sets no parameter only changes how the rows are shown, as before.

A shared view is named per language: the **In the other languages** block of its form gives its **Name** in each other language, shown in the Views menu and in the switch below. The name as written stays the one the view is known by (a user's last view, the default).

### The views as a switch \{#views-switch\}

With **Layouts as a switch** ticked (*Grid → Views*), the screen offers its shared views as buttons at the left of the grid's toolbar, one click each — *Events / By invoice*, *Steps / Flat* — for a screen whose views are ways of reading the list. The **Views** menu stays beside the other tools, with the user's own views; its button names the view in use.

<svg viewBox="0 0 1320 392" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="svs-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="svs-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="svs-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="svs-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="346" rx="14" fill="url(#svs-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Integration events</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">The findings of the period, newest first.</text>
  <rect x="240" y="84" width="100" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="98.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Last 30 days ▾</text>
  <rect x="350" y="83" width="165" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="351" y="84" width="38" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="370.0" y="98.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">All</text>
  <line x1="390" y1="88" x2="390" y2="102" stroke="#334155" strokeWidth="1"/>
  <text x="410.0" y="98.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">UBL</text>
  <line x1="430" y1="88" x2="430" y2="102" stroke="#334155" strokeWidth="1"/>
  <text x="472.5" y="98.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Integration</text>
  <text x="240" y="128" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">10 rows · 66 ms</text>
  <rect x="930" y="114" width="98" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="931" y="115" width="47" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="954.5" y="128.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Table</text>
  <line x1="979" y1="119" x2="979" y2="131" stroke="#334155" strokeWidth="1"/>
  <text x="1003.5" y="128.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Chart</text>
  <rect x="240" y="142" width="137" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="268.5" y="157.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Events</text>
  <rect x="298" y="143" width="78" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="337.0" y="157.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">By invoice</text>
  <rect x="387" y="143" width="170" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="397" y="157.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">Search…</text>
  <rect x="567" y="143" width="50" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="592.0" y="157.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">▶ Run</text>
  <rect x="1014" y="143" width="66" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1047.0" y="157.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Export ▾</text>
  <rect x="945" y="143" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="975.5" y="157.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Columns</text>
  <rect x="876" y="143" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="906.5" y="157.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Filters</text>
  <rect x="779" y="143" width="89" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="823.5" y="157.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">▦ By invoice</text>
  <rect x="240" y="180" width="840" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="197.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LEVEL</text>
  <text x="360" y="197.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ON</text>
  <text x="510" y="197.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RULE</text>
  <text x="680" y="197.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MESSAGE</text>
  <rect x="240" y="212" width="840" height="24" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="227.5" fill="#4a9eff" fontSize="9.5" fontFamily="system-ui, sans-serif">▾ Invoice 00001 · ACME (2)</text>
  <text x="360" y="227.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif"></text>
  <text x="510" y="227.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif"></text>
  <text x="680" y="227.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif"></text>
  <rect x="240" y="240" width="840" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="250" y="244.0" width="41" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="270.5" y="255.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Fatal</text>
  <text x="360" y="255.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">2026-11-24 08:07</text>
  <text x="510" y="255.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">BR-FR-10_BT-30</text>
  <text x="680" y="255.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">The seller's SIREN is missing.</text>
  <rect x="240" y="268" width="840" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="250" y="272.0" width="51" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="275.5" y="283.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Warning</text>
  <text x="360" y="283.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">2026-11-24 08:09</text>
  <text x="510" y="283.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">DUPLICATE_DOC</text>
  <text x="680" y="283.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Document already processed.</text>
  <rect x="240" y="296" width="840" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="311.5" fill="#4a9eff" fontSize="9.5" fontFamily="system-ui, sans-serif">▾ Invoice 00002 · Beta SARL (1)</text>
  <text x="360" y="311.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif"></text>
  <text x="510" y="311.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif"></text>
  <text x="680" y="311.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif"></text>
  <rect x="240" y="324" width="840" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="250" y="328.0" width="41" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="270.5" y="339.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Fatal</text>
  <text x="360" y="339.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">2026-11-30 09:20</text>
  <text x="510" y="339.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">BR-FR-09_BT-29</text>
  <text x="680" y="339.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">The SIRET must have 14 digits.</text>
  <rect x="20" y="128" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="143" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Layouts as a switch</text>
  <text x="30" y="156" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">one click per shared view</text>
  <line x1="200" y1="145.0" x2="240" y2="154" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svs-arrow)"/>
  <rect x="20" y="214" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="229" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Read again</text>
  <text x="30" y="242" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">with the view's parameters</text>
  <line x1="200" y1="231.0" x2="250" y2="250" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svs-arrow)"/>
  <rect x="1120" y="110" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="125" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Views menu</text>
  <text x="1130" y="138" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the user's own views too</text>
  <line x1="1120" y1="127.0" x2="823.5" y2="143" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svs-arrow)"/>
  <rect x="1120" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Group per invoice</text>
  <text x="1130" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the view's own grouping</text>
  <line x1="1120" y1="247.0" x2="1070" y2="222" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svs-arrow)"/>
</svg>

The switch shows once the screen has two shared views or more; a screen shown inside another one (a tab of a record form) does not draw it.

---

## The application's own view \{#app-view\}

A screen may take its default view from its application (**Default view from**, on the *What it is* stage — see [From the application](build/screens/overview.md#from-the-application)). The application says which columns it shows and in what order, their titles in the reader's language, their widths, wrap and alignment, the sort and a row cap — as an administrator set up the same list in the application itself: a change made there shows in Liberty Next the next time the screen opens.

- That view takes the place of the screen's default shared view: in the Views menu, it carries the default's name (else *The application's view*), and **Reset to shipped** comes back to it.
- A user's own view still wins.
- The columns it does not name are hidden, still offered in the column chooser; the dictionary's rules, the lists, the filters and the keys stay the screen's.
- Its row cap applies when the reader types none in **Max rows**.

It is read as the screen opens, as the signed-in user and in the environment picked for the application. When the application does not answer, the screen keeps its own view and says so quietly beside the row count — *the application's view could not be read: the screen's own is shown*, the reason on hover.

---

## Summary view \{#summary\}

The **Summary** view is set on the screen, not saved by the user: when the **Summary** section of the Screen Designer's *Grid* stage lists grouping columns, the grid gains a **Summary** button next to **Table** and **Chart**.

In that mode the grid shows one parent row per combination of the grouping columns, with the number of rows behind it (the count column's header is set in the same tab). The count is computed by the database over the whole result, so it stays exact even when the grid caps the rows it loads. A chevron on each parent row loads its detail rows — the screen's own query, narrowed to that group — only when it is opened.

A date or timestamp grouping column can be bucketed by **day**, **month** or **year**: the parent row then shows the period, and the detail rows are the records that fall into it.

---

## Day-grain filter on timestamp columns

Filtering a timestamp column doesn't force you to type a full `YYYY-MM-DD HH:MM:SS` bound. The column-header filter lets you pick a **day** and matches every row whose timestamp falls on that day (server-side lower / upper bound).

---

## Tips & best practices

- **Save the layouts you reuse.** A "month-end" view with the right columns, filter and sort is one click away every time.
- **Publish the team's standard as a shared default.** Author it once in the Designer (*Grid → Views*) and mark it default, so everyone opens the grid on the agreed layout.
- **Give ways of reading the list as a switch.** Two or three shared views that set the read's parameters (*Events / By invoice*) read best as **Layouts as a switch**: one click, no menu.
- **Reach for *Reset* when a grid looks wrong after an upgrade.** If a column became conditionally hidden, an old saved state can fight the new rule — *Reset* clears it back to the screen's default.
