---
title: Interfaces
description: "Liberty Next → Build → Interfaces, the framework's small ETL: read a source — a table with its joins and the columns ticked, a query of one's own, or an API endpoint —, every row or only the rows changed, transform each column by a rule or copy it as it is, and write it to a table of another database, added, replacing its rows, merged on keys (the rows gone from the source kept, deleted or flagged) or created anew; preview without writing, run now, or schedule it in a Nomaflow job."
keywords: [Liberty Next, interfaces, ETL, data integration, source, target, mapping, rules, joins, columns read, schema tokens, "#SCHEMA#", database link, API endpoint, delta, watermark, full load, deleted rows, JD Edwards, JD Edwards date, implied decimals, merge, append, replace, recreate, preview, Nomaflow, interface step, merge keeps unwritten columns, only the rows where, flag as a Julian date]
---

# Interfaces

An **interface** brings data into a table of a database, from another database or from an API. It reads a **source** — a table with its joins, a query of one's own, or an API endpoint —, every row or only the rows changed since its last run, **transforms** each column by a rule or takes it as it is, and writes the rows to a **target** table, on the same pool or on another one. It is built on one page, drawn as its flow, previewed without writing anything, run from the page, and scheduled in a Nomaflow job.

Access: **Liberty Next → Build → Interfaces**, for superusers and developers (`liberty:develop` — see [Developers](build/secure/developers.md)).

---

## At a glance

<svg viewBox="0 0 1320 572" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="ifc-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="ifc-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="ifc-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="ifc-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="16" width="880" height="536" rx="14" fill="url(#ifc-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Interfaces</text>
  <text x="946" y="45" fill="#64748b" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">unsaved changes</text>
  <rect x="956" y="30" width="72" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="992.0" y="44.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">↶ Discard</text>
  <rect x="1036" y="30" width="44" height="22" rx="5" fill="url(#ifc-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1058.0" y="44.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save</text>
  <rect x="236" y="66" width="236" height="470" rx="10" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="248" y="86" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">APPLICATION</text>
  <rect x="248" y="92" width="212" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="106.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">crm ▾</text>
  <rect x="248" y="122" width="212" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="136.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">⌕ Find an interface…</text>
  <text x="250" y="166" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">3 INTERFACES</text>
  <rect x="248" y="176" width="212" height="40" rx="7" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="258" y="192" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Address book to the warehouse</text>
  <text x="258" y="207" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">jde_prod.#SCHEMA.DTA#.F0101 → dwh…</text>
  <rect x="248" y="222" width="212" height="40" rx="7" fill="#0a0e1a" stroke="#1f2937" strokeWidth="1"/>
  <text x="258" y="238" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Contacts to the warehouse</text>
  <text x="258" y="253" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">crm.CONTACTS → dwh.contacts · Add…</text>
  <rect x="248" y="268" width="212" height="40" rx="7" fill="#0a0e1a" stroke="#1f2937" strokeWidth="1"/>
  <text x="258" y="284" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Invoices read from the API</text>
  <text x="258" y="299" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">erp_api.invoices → dwh.invoices…</text>
  <rect x="248" y="502" width="106" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="301.0" y="516.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ New interface</text>
  <rect x="486" y="66" width="598" height="470" rx="10" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="500" y="86" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NAME</text>
  <text x="700" y="86" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DESCRIPTION</text>
  <text x="930" y="86" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">APPLICATION</text>
  <rect x="500" y="92" width="190" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="510" y="106.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Address book to the warehouse</text>
  <rect x="700" y="92" width="220" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="710" y="106.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Names, search types, categories…</text>
  <rect x="930" y="92" width="140" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="940" y="106.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">crm ▾</text>
  <rect x="502" y="131" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="519" y="140" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Kept at upgrades</text>
  <rect x="676" y="126" width="72" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="712.0" y="140.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">◉ Preview</text>
  <rect x="754" y="126" width="72" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="790.0" y="140.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">▶ Run now</text>
  <rect x="832" y="126" width="26" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="845.0" y="140.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">🗑</text>
  <rect x="500" y="160" width="570" height="78" rx="10" fill="#0d1220" stroke="#1f2937" strokeWidth="1" strokeDasharray="2 4"/>
  <rect x="512" y="172" width="128" height="54" rx="9" fill="#0a0e1a" stroke="#4a9eff" strokeWidth="1"/>
  <text x="522" y="188" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">SOURCE</text>
  <text x="522" y="203" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">#SCHEMA.DTA#.F0101</text>
  <text x="522" y="217" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">jde_prod · delta</text>
  <line x1="643" y1="199" x2="651" y2="199" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#ifc-flow)"/>
  <rect x="654" y="172" width="128" height="54" rx="9" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="664" y="188" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">COLUMNS</text>
  <text x="664" y="203" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">4 columns read</text>
  <text x="664" y="217" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">+ 1 expression</text>
  <line x1="785" y1="199" x2="793" y2="199" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#ifc-flow)"/>
  <rect x="796" y="172" width="128" height="54" rx="9" fill="#0a0e1a" stroke="rgba(168,85,247,0.55)" strokeWidth="1"/>
  <text x="806" y="188" fill="#c084fc" fontSize="8.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">TRANSFORM</text>
  <text x="806" y="203" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">6 column(s)</text>
  <text x="806" y="217" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">3 with a rule</text>
  <line x1="927" y1="199" x2="935" y2="199" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#ifc-flow)"/>
  <rect x="938" y="172" width="128" height="54" rx="9" fill="#0a0e1a" stroke="rgba(50,215,75,0.55)" strokeWidth="1"/>
  <text x="948" y="188" fill="#4ade80" fontSize="8.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">TARGET</text>
  <text x="948" y="203" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">address_book</text>
  <text x="948" y="217" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">dwh · Merge on keys</text>
  <text x="500" y="262" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">COLUMNS READ · 5 / 95</text>
  <rect x="726" y="248" width="170" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="736" y="262.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">⌕ Find a column…</text>
  <rect x="902" y="248" width="106" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="955.0" y="262.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ An expression</text>
  <rect x="500" y="280" width="279" height="244" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="510" y="300" fill="#cbd5e1" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">In the table, not read · 91</text>
  <rect x="709" y="287" width="60" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="739.0" y="301.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">All →</text>
  <line x1="500" y1="316" x2="779" y2="316" stroke="#1f2937" strokeWidth="1"/>
  <text x="510" y="334" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">ABALKY</text>
  <text x="576" y="334" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Long Address Number</text>
  <text x="765" y="334" fill="#4a9eff" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">→</text>
  <line x1="500" y1="344" x2="779" y2="344" stroke="#1f2937" strokeWidth="1"/>
  <text x="510" y="362" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">ABTAX</text>
  <text x="576" y="362" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Tax ID</text>
  <text x="765" y="362" fill="#4a9eff" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">→</text>
  <line x1="500" y1="372" x2="779" y2="372" stroke="#1f2937" strokeWidth="1"/>
  <text x="510" y="390" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">ABMCU</text>
  <text x="576" y="390" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Business Unit</text>
  <text x="765" y="390" fill="#4a9eff" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">→</text>
  <line x1="500" y1="400" x2="779" y2="400" stroke="#1f2937" strokeWidth="1"/>
  <text x="510" y="418" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">ABAC01</text>
  <text x="576" y="418" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Category Code 01</text>
  <text x="765" y="418" fill="#4a9eff" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">→</text>
  <rect x="791" y="280" width="279" height="244" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="801" y="300" fill="#cbd5e1" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Read · 5</text>
  <rect x="1000" y="287" width="60" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1030.0" y="301.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">← None</text>
  <line x1="791" y1="316" x2="1070" y2="316" stroke="#1f2937" strokeWidth="1"/>
  <text x="801" y="334" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">ABAN8</text>
  <text x="867" y="334" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Address Number</text>
  <text x="1056" y="334" fill="#64748b" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">×</text>
  <line x1="791" y1="344" x2="1070" y2="344" stroke="#1f2937" strokeWidth="1"/>
  <text x="801" y="362" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">ABALPH</text>
  <text x="867" y="362" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Alpha Name</text>
  <text x="1056" y="362" fill="#64748b" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">×</text>
  <line x1="791" y1="372" x2="1070" y2="372" stroke="#1f2937" strokeWidth="1"/>
  <text x="801" y="390" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">ABAT1</text>
  <text x="867" y="390" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Search Type</text>
  <text x="1056" y="390" fill="#64748b" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">×</text>
  <line x1="791" y1="400" x2="1070" y2="400" stroke="#1f2937" strokeWidth="1"/>
  <text x="801" y="418" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">ABUPMJ</text>
  <text x="867" y="418" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Date Updated</text>
  <text x="1056" y="418" fill="#64748b" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">×</text>
  <line x1="791" y1="428" x2="1070" y2="428" stroke="#1f2937" strokeWidth="1"/>
  <text x="801" y="446" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">t.ABAN8 AS PARTY</text>
  <text x="909" y="446" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Written by hand</text>
  <text x="1056" y="446" fill="#64748b" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">×</text>
  <rect x="20" y="92" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="107" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The application first</text>
  <text x="30" y="120" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">its interfaces only, as the Studio</text>
  <line x1="200" y1="109.0" x2="248" y2="103" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifc-arrow)"/>
  <rect x="20" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Find an interface</text>
  <text x="30" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">name, source, target</text>
  <line x1="200" y1="177.0" x2="248" y2="133" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifc-arrow)"/>
  <rect x="20" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Source → target · mode</text>
  <text x="30" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">what each interface does</text>
  <line x1="200" y1="247.0" x2="258" y2="207" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifc-arrow)"/>
  <rect x="20" y="495" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="510" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">New interface</text>
  <text x="30" y="523" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">made in the application listed</text>
  <line x1="200" y1="512.0" x2="248" y2="513" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifc-arrow)"/>
  <rect x="1120" y="24" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="39" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Discard · Save</text>
  <text x="1130" y="52" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">every interface checked first</text>
  <line x1="1120" y1="41.0" x2="1084" y2="41" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifc-arrow)"/>
  <rect x="1120" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Kept at upgrades</text>
  <text x="1130" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">your own version stays</text>
  <line x1="1120" y1="167.0" x2="606" y2="145" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifc-arrow)"/>
  <rect x="1120" y="96" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Preview · Run now</text>
  <text x="1130" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">nothing written · all rows or none</text>
  <line x1="1120" y1="113.0" x2="786" y2="128" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifc-arrow)"/>
  <rect x="1120" y="240" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="255" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Four steps</text>
  <text x="1130" y="268" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">source → columns → transform → target</text>
  <line x1="1120" y1="257.0" x2="1048" y2="199" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifc-arrow)"/>
  <rect x="1120" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Columns ticked</text>
  <text x="1130" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a click moves one across</text>
  <line x1="1120" y1="347.0" x2="1054" y2="344" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifc-arrow)"/>
  <rect x="1120" y="420" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="435" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Labels from the dictionary</text>
  <text x="1130" y="448" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">JD Edwards: the item minus its prefix</text>
  <line x1="1120" y1="437.0" x2="924" y2="390" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifc-arrow)"/>
</svg>

---

## The list of interfaces \{#list\}

The left column starts with the **Application** whose interfaces it lists — picked as in the Studio; *No application* gathers those that name none — and a **Find an interface…** box, which searches the name, the identifier, the description, the source and the target. Under its count (*3 interfaces*), each line gives the interface's name, then what it reads, where it writes and how: `jde_prod.#SCHEMA.DTA#.F0101 → dwh.address_book · Merge on keys`. A source written as a query shows `query` in place of its table, an API source its connector and its endpoint (`erp_api.invoices`). A click opens the interface on the right.

| Button | What it does |
|---|---|
| **New interface** (under the list) | Asks for its name — *what it copies, and where to* — and adds, in the application listed, an interface reading and writing the `default` pool, to fill in. Its identifier is made from the name: lower case, letters, digits and `_`. |
| **Discard** (page header) | Goes back to the interfaces as last saved. |
| **Save** (page header) | Saves every interface. An incomplete one is not saved: it is selected and the page says *… is not complete: see what it lacks below*. |
| 🗑 (beside **Run now**) | Deletes the interface, after a confirmation; the deletion is written at **Save**. An interface a job runs is not deleted: the page names the jobs — *… is run by the job … : remove that step first, then delete the interface* —, and **Save** refuses its removal as long as a job step runs it. |

*unsaved changes* shows beside the buttons as long as something is not saved; leaving the page then asks first.

Above the flow, **Name** and **Description** say what the interface copies, and where to. **Application** ties it to an application — picked among the connectors and the applications other interfaces name, or typed —; the list then follows it. **Kept at upgrades** marks the interface as your own version: an upgrade of the application that ships it leaves it as it is (see [Interfaces an application ships](#shipped)). Once a name is given, **In the other languages** holds its name in each language of the installation; left blank, the name above is shown.

**Preview** and **Run now** are greyed while the interface lacks something: a yellow band under the flow says what — *Pick the source database*, *Name the source table, or give the query*, *Pick the API connector and its endpoint*, *A join needs its table, its short name and its condition*, *Pick the target database and table*, *A merge names its keys*, *A mapping line names its target column*, *A target column is mapped twice*, *A delta names the column that says when a row changed (or uses the SINCE token in its condition)*. With *Drop and create anew*, a target table that Liberty or an application owns is refused at **Preview** and at **Save** as well as at the run — see [The ways of writing](#modes).

---

## The flow \{#flow\}

The interface is drawn from left to right: **Source**, with one box per joined table under it → **Columns** (a table source) → **Transform** → **Target**. Each box sums up its part — the source's table, its pool, *The rows changed (delta)* when it reads in delta, and its condition; a join's type, table, short name and condition; the number of columns read (*Every column* when none is ticked) and of expressions; the number of columns and of rules (or *A plain copy*); the target's table, pool, way of writing and what becomes of the rows no longer in the source. An API source reads **Source · API**, with its connector and its endpoint, and a *For each row of* box before it when it makes one call per row. A click on a box opens its settings under the flow.

---

## The source \{#source\}

The source's settings come in two parts: **What is read**, then **Which rows**.

| Field | What it holds |
|---|---|
| **Read** | *A table and its joins*, *A query written here*, or *An API endpoint* — see [An API endpoint as the source](#source-api). |
| **Database (pool)** | The pool read (a table or a query). The list holds the database pools — not the HTTP servers nor the directories —, each with its kind of database. |

### A table and its joins \{#source-table\}

| Field | What it holds |
|---|---|
| **Schema**, **Table** | The table read — see [Picking a table](#table-picker). Its short name is `t`. |
| **Through a database link** | Shown when the source pool has database links (**Pools → Database links**), or when the table already names one: the table is read in another database, through one of the pool's links — *None — read in the database itself* by default. The link is written after the table's name (`F0101#DBLINK.DTA#`) and follows the pool at each run, as a schema token does. |
| **Only the rows where** | A `WHERE` condition: `t.ABAT1 IN ('C','V')`. The **{ }** button beside it inserts a date of the run — see [Dates of the run](#tokens). |

The columns read are picked in their own step, [Columns](#columns). **Join a table** adds a join and opens it. A join holds:

| Field | What it holds |
|---|---|
| **Schema**, **Table** | The table joined — and, on a pool with database links, **Through a database link**. |
| **Short name** | Its name in the columns, the condition and the other joins — `j1`, `j2`… by default. |
| **Join** | *Rows found on both sides* (inner join) or *Every row of the first* (left join). |
| **Join condition** | The condition: `j1.ALAN8 = t.ABAN8`; several conditions are written with `AND`. |

**Remove the join** takes it away.

### A query written here \{#source-query\}

**The query (a SELECT)** gives the rows: any `SELECT` the database accepts, for a source a table and its joins do not describe — a union, an aggregate, a sub-query. Its column names are the ones the rows carry. The **{ }** button beside it inserts a date of the run.

### Dates of the run \{#tokens\}

The **{ }** button of a condition or a query offers four values the run fills in:

| Token | Value |
|---|---|
| `{{TODAY}}` | *The day of the run.* |
| `{{TODAY-7}}` | *Seven days before it* — any number of days: `{{TODAY-30}}`. |
| `{{TODAY+1}}` | *The day after it.* |
| `{{SINCE}}` | *When the last successful run started* — the watermark of a delta, see [Every row, or the rows changed](#load). |

They are sent to the database as bound parameters, never written into the SQL text: the same condition reads the same way on Oracle, SQL Server, Db2 and PostgreSQL. **Preview** shows their values under the `SELECT` (*Passed as parameters: …*).

### Picking a table \{#table-picker\}

A table is picked in two lists, the same for the source, a join and the target:

- **Schema** offers first the pool's own schemas — each `#SCHEMA.<KEY>#` the pool defines, with the schema it stands for beside it —, then the other schemas of the database. A pool that defines none starts on *The account's own*: the schema of the connection. A pool that defines some asks for the schema first.
- **Table** lists the tables and views of that schema, in order, with what a connector on the pool says of each one — its label and its description, under *Described by a connector*. A name can still be typed.

Picked as `#SCHEMA.DTA#`, the schema is the one the pool names at each run: an interface on JD Edwards reads the schema of the environment its pool points at, as a query does, and the same interface serves production and test. The tokens work in the table names, in the condition and in the query. A token the pool does not define stops the run and names it — see [Schema and DB-link tokens](./connectors.md#schema-and-db-link-tokens).

As soon as the source is complete — its database and table, its query, or its connector and endpoint —, its columns are read, without a row, and offered in the mapping.

### An API endpoint as the source \{#source-api\}

With *An API endpoint*, the interface reads an endpoint that gives rows — one that says where its list is in its answer (**Rows**, see [API endpoints](./build/api-endpoints.md#answer)) —, with its **Columns** applied, as a screen reads it.

| Field | What it holds |
|---|---|
| **API connector** | The API connectors that have such an endpoint, each with its address. |
| **Endpoint (its rows)** | The endpoints of that connector that give rows, by label; its description shows under it. |
| **Its parameters** | One field per parameter the endpoint declares, with its label and its help. A value may hold `{{TODAY}}` (the day of the run, `YYYY-MM-DD`) or `{{TODAY-7}}`. The endpoint's page parameter is not shown: the run asks for every page itself. On its row limit parameter: the rows per page when the server pages, else the most rows asked for — *blank: all of them, up to 100,000 a run*. A value kept for a name the endpoint does not declare stays shown, *Not a parameter of the endpoint: not sent*. |
| **One call for each row of a query** | Ticked: a **database (pool)** and a `SELECT` (**the query**) give the rows; each row makes one call, a column named as a parameter of the endpoint (whatever its case) giving it its value, and the row's columns are added to the rows the call returns — an invoice's lines, its VAT and its history carry the invoice's keys. |

When its server pages, every page is read. A run reads at most 100,000 rows: beyond, it stops and says so — *Stopped at 100,000 rows: the rest was not read — narrow the parameters or the rows of "For each row of"*. The rest is any interface's: the mapping, the ways of writing, one transaction on the target, the preview — the first calls' first rows — and the job step; the outcome counts the calls: *12,480 row(s) read through 250 call(s), 12,480 written in 41 s.* Data a system only gives through its API is copied into tables without code.

---

## Columns \{#columns\}

For a table source, the columns read are a step of their own, between the source and the transform. The box says *4 columns read*, *+ 1 expression*, or *Every column* when nothing is ticked.

The step shows two lists side by side, under **Columns read · 5 / 95** and a **Find a column…** box that searches both:

- **In the table, not read** — the columns of the source table, read from the database, each with its label from the dictionary; a click on one moves it to the other list. **All** takes every column of the table.
- **Read** — the columns read; a click on one sends it back. **None** empties the list.

A joined table's columns sit under their own heading (the table and its short name), with **All** / **None** of their own. A column's label is the dictionary's, in the reader's language — the interface's application first, then the connectors that read the pool; on a JD Edwards connector, the column is known by its data item, without its table prefix (`ABALPH` → *Alpha Name*). A column read that the table no longer has stays in **Read**, marked *not in the table*.

**An expression** adds a column written by hand — `t.ABAN8 AS PARTY`, `UPPER(t.ABALPH) AS NAME` —, listed in **Read** as *Written by hand*. With nothing ticked, *every column of every table is read*. The columns of a table read through a database link are not listed: write them as expressions. The order does not matter: the transform takes the columns by name.

---

## Every row, or the rows changed \{#load\}

Under **Which rows**, **At each run** chooses what a run reads:

| Choice | What a run reads |
|---|---|
| *Every row (full)* | The whole source, each time. |
| *The rows changed (delta)* | Only the rows changed since the last successful run of this interface started — its **watermark**. |

A delta names the column that says when a row changed:

| Field | What it holds |
|---|---|
| **Changed on (column)** | The source column that dates the change — picked among the source's columns, or typed. |
| **Its kind** | *A date*, *A date and time*, or *JD Edwards date (CYYDDD)*. |
| **Changed at (time column)** | For a date or a JD Edwards date: the column of the time (`HHMMSS` on JD Edwards — `ABUPMJ` with `ABUPMT`). *None — the whole day read again*. |
| **Overlap (minutes)** | Read this many minutes before the last run started — for a clock or a time zone that differs from the server's (JD Edwards: the hour of its servers). `0` by default. |

The condition on that column is written by Liberty, with bound parameters only. A condition or a query of one's own may use `{{SINCE}}` instead of a column; an API source reads in delta through `{{SINCE}}` in one of its parameters — the day the last successful run started (`YYYY-MM-DD`), `1900-01-01` on the first run, which reads everything.

Under the fields, a line gives the watermark — *Last successful run started 2026-12-02 02:00:04 (The rows changed (delta)), 1,204 rows read.*, or *Never run yet: the first run reads every row.* — and **Run full now**: every row is read this time, then the watermark is set anew; the next runs read the rows changed from there. A job step can do the same on its own rhythm — a weekly full run beside the nightly delta: see [Steps → Interface](../nomaflow/steps.md#interface).

A delta merges or adds — it never replaces nor recreates: picking *The rows changed (delta)* turns *Replace its rows* or *Drop and create anew* into *Merge on keys*. Its first run reads everything. The watermark is the moment the run **started**, in the server's time, so a row changed during a run is read again by the next one. It is kept on the framework's database and written once the target's transaction is committed: a run that fails leaves the previous one, and the next run reads a little more — a merge takes the same rows twice without harm —, never less.

---

## The transform \{#transform\}

**No mapping, a plain copy.** Without a mapping line, the columns the source and the target share are copied as they are; the box says *A plain copy*.

**A mapping.** Each line names a target column, the source column it takes and what is done to it:

| Column | What it holds |
|---|---|
| **Target column** | A column of the target table, picked in the list or typed — a table created at the first run takes the names given here. |
| **Source column** | A column of the source, as the rows carry it. Empty for a rule that needs none: *A fixed value*, *Columns joined*. |
| **Rule** | What is done to the value — see [below](#rules). |
| **Its settings** | The fields the rule asks for. |
| **Type (when created)** | The column's type when the interface creates the target table: *Text* (default), *Whole number*, *Large whole number*, *Decimal number*, *Date*, *Date and time*, *Yes / no*. A text column has a second box beside it, *Its size when the table is created (text)*: 4000 characters when left blank. A table already there keeps its own types. |

Under the lines: **Auto map**, **Add a column** and **Back to a plain copy**, which removes every line.

### Auto map \{#auto-map\}

**Auto map** writes one line per column of the target table, in the table's order, and gives each one the source column of the same name, case aside. A line already there is kept as it is — its source filled when it had none —, and the lines naming another column stay after them. While the target table does not exist yet, it adds one line per source column instead. The button is offered once the source's or the target's columns are known.

### The rules \{#rules\}

| Rule | Its settings | What it gives |
|---|---|---|
| *As it is* | — | The value read, unchanged. |
| *Trim the spaces* | — | The text without the spaces at its start and end. |
| *Upper case*, *Lower case* | — | The text in upper or lower case. |
| *A fixed value* | value | The same value on every row, whatever the source. |
| *A value when empty* | value | The value read, or this one when it is empty or blank. |
| *Columns joined* | columns, separated by commas; separator; skip a blank part (yes) | The values of these source columns, each trimmed, joined by the separator: `ABALPH, ALCTY1` with ` - `. With `yes` in the third box, a blank value is left out with its separator — `GMMCU, GMOBJ, GMSUB` joined by `.` give `61100.5200` when the subsidiary is blank, not `61100.5200.`, as JD Edwards writes an account. |
| *Part of the text* | from character (1…); length | The text from that character — `1` is the first —, over that length (empty: to the end). |
| *Replace a text* | text replaced; replaced by | Every occurrence replaced. |
| *Values mapped* | `C=customer; V=supplier`; otherwise | The value read, trimmed, looked up in the list; not found: the *otherwise* value, or the value as it is when *otherwise* is empty. |
| *JD Edwards date* | — | A Julian JD Edwards date (`CYYDDD`: `126032` → 2026-02-01) as a date; `0` or empty gives an empty date. |
| *Implied decimals / divided* | decimals (JD Edwards); or divided by | An amount stored without its decimal point: `12345` with `2` decimals → `123.45`. Without decimals, the value divided by the number given. |
| *A number from text* | decimal mark (`.`, `,` or `auto`) | A number written as text. `.` or `,` names the decimal mark, the other character being a thousands separator; `auto` (default) takes the last of the two when both are there. |
| *A date from text* | format (`%d/%m/%Y`) | A date written as text, in that format — `%Y-%m-%d` by default; a format with hours, minutes or seconds gives a date and time. |

### How the values are written \{#values\}

Each value is written as its column takes it. A text going into a text column is kept exactly as read — leading spaces included, as in the right-aligned codes of JD Edwards; any other value is turned into the column's type: a number into a text column is written as its text, a text into a number column as a number. A value that cannot be turned into its column's type stops the run, naming the source row and the column — *nothing was written*.

---

## The target \{#target\}

| Field | What it holds |
|---|---|
| **Database (pool)** | The pool written. |
| **Schema**, **Table** | The table written — see [Picking a table](#table-picker). **New…** names a table not in the database yet (letters, digits and `_`, starting with a letter; the source table's name is proposed, or the endpoint's for an API source): it is created at the first run. |
| **Write mode** | How the rows are written — see [below](#modes). |
| **Keys (merge)** | The columns that identify a row, for *Merge on keys*: picked among the mapping's target columns or, for a plain copy, the columns the source and the target share. |
| **Rows per batch** | The rows read and written at a time: 10 to 50,000; 1,000 when left blank. |
| **Create the table from the mapping when it is missing** | Ticked: a missing target table is created at the first run. Ticked by itself when a table is picked. |
| **Rows no longer in the source** | With *Merge on keys* — see [Rows no longer in the source](#missing). |

Under the fields, a line gives the columns of the table — or says *This table is not in the target database yet*.

### The ways of writing \{#modes\}

| Write mode | What a run does |
|---|---|
| *Add to the table* | Adds the rows read to those already there. |
| *Replace its rows* | Empties the table, then fills it. |
| *Merge on keys* | Rewrites the rows that have the same keys as a row read — the columns the interface writes are replaced, the others keep their values — and adds the others. |
| *Drop and create anew* | Drops the table, creates it from the mapping — or from the types of the rows read —, then fills it. |

An interface read in delta offers *Merge on keys* and *Add to the table* only.

A merge writes only the columns of its mapping (or, for a plain copy, the columns the source and the target share). A value set by hand on a synced row — a customer's category next to the columns the source gives — stays through every run. A new row gets the table's own defaults for the columns the interface does not write.

The writing is **one transaction**: every row is written, or none. *Drop and create anew* is the exception: the drop comes first, so a run that fails after it leaves the table empty — a yellow band says so in place of the creation box. It is meant for a table the interface owns: one of Liberty's own tables, or a table an application declares in its models — Nomasx-1, Nomajde —, is never dropped: the mode is refused, naming the owner, at **Save**, at **Preview** and at the run.

### Rows no longer in the source \{#missing\}

A merge brings in the rows read; what it does with the target's rows that the source no longer holds is set by **Rows no longer in the source**:

<svg viewBox="0 0 1200 385" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="ifm-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="ifm-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="ifm-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="ifm-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="350" rx="14" fill="url(#ifm-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="44" fill="#4ade80" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">TARGET</text>
  <text x="240" y="60" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="ui-monospace, monospace">dwh.accounts</text>
  <text x="240" y="74" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">dwh · Merge on keys · flagged when gone</text>
  <line x1="220" y1="86" x2="980" y2="86" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="108" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">WRITE MODE</text>
  <rect x="240" y="116" width="230" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="131.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Merge on keys  ▾</text>
  <text x="490" y="108" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">KEYS (MERGE)</text>
  <rect x="490" y="116" width="230" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="500" y="131.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif"></text>
  <rect x="496" y="119" width="68" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="530.0" y="131.2" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">account_id</text>
  <text x="740" y="108" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ROWS PER BATCH</text>
  <rect x="740" y="116" width="220" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="750" y="131.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">1000</text>
  <rect x="240" y="157" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="257" y="166" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Create the table from the mapping when it is missing</text>
  <text x="240" y="190" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ROWS NO LONGER IN THE SOURCE</text>
  <rect x="240" y="198" width="230" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="213.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Flag them as deleted  ▾</text>
  <text x="490" y="190" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">THE COLUMN FLAGGED</text>
  <rect x="490" y="198" width="230" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="500" y="213.5" fill="#94a3b8" fontSize="10" fontFamily="ui-monospace, monospace">gone_on  ▾</text>
  <text x="740" y="190" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">WHAT THE FLAG HOLDS</text>
  <rect x="740" y="198" width="220" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="750" y="213.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">The day, as a JD Edwards Julian date</text>
  <text x="240" y="244" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ONLY THE ROWS WHERE</text>
  <rect x="240" y="252" width="710" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="267.5" fill="#94a3b8" fontSize="10" fontFamily="ui-monospace, monospace">origin = 'jde'</text>
  <text x="240" y="298" fill="#94a3b8" fontSize="8.8" fontFamily="system-ui, sans-serif">After the merge, the target's rows whose keys were not read get the moment they went in this column.</text>
  <text x="240" y="312" fill="#94a3b8" fontSize="8.8" fontFamily="system-ui, sans-serif">Every row of the table is compared, unless “Only the rows where” names the interface's own.</text>
  <text x="240" y="332" fill="#94a3b8" fontSize="8.8" fontFamily="system-ui, sans-serif">Its columns: account_id, bu, object, subsidiary, description, origin, gone_on, note.</text>
  <rect x="20" y="112" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="127" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Merge on keys</text>
  <text x="30" y="140" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">columns not written are kept</text>
  <line x1="200" y1="129.0" x2="240" y2="128" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifm-arrow)"/>
  <rect x="20" y="196" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Rows no longer in source</text>
  <text x="30" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">kept, deleted or flagged</text>
  <line x1="200" y1="213.0" x2="240" y2="212" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifm-arrow)"/>
  <rect x="20" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Only the rows where</text>
  <text x="30" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the interface's own rows</text>
  <line x1="200" y1="267.0" x2="240" y2="266" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifm-arrow)"/>
  <rect x="1000" y="92" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="107" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The column flagged</text>
  <text x="1010" y="120" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">deleted_at when blank</text>
  <line x1="1000" y1="109.0" x2="680" y2="192" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifm-arrow)"/>
  <rect x="1000" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">What the flag holds</text>
  <text x="1010" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a date-time, or a Julian date</text>
  <line x1="1000" y1="247.0" x2="940" y2="212" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifm-arrow)"/>
  <rect x="1000" y="320" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="335" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">note: typed by hand</text>
  <text x="1010" y="348" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">not in the mapping, kept</text>
  <line x1="1000" y1="337.0" x2="710" y2="336" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifm-arrow)"/>
</svg>

| Choice | Effect |
|---|---|
| *Keep them* (default) | A row purged at the source stays in the target as it was; the others are merged. For a source that purges its history while the target keeps it. |
| *Delete them* | After the merge, the target's rows whose keys were not read are deleted — in the same transaction. |
| *Flag them as deleted* | After the merge, the target's rows whose keys were not read get a mark in **The column flagged**. A row that comes back is merged with that column emptied. |

Deleting or flagging adds two fields, and flagging a third:

| Field | What it holds |
|---|---|
| **The column flagged** | The column that receives the mark — `deleted_at` when left blank. It is added to the target table when the table lacks it and the interface may create it (the creation box ticked). |
| **What the flag holds** | *The moment they went (a date-time)* (default), or *The day, as a JD Edwards Julian date* — `126342` for 08/12/2026 —, for a table that follows JD Edwards' rules and has no date-time column. A column added by the interface takes the matching type: a date-time, or a number. |
| **Only the rows where** | A condition on the target's columns naming the rows this interface brings in — `origin = 'jde'`. Blank: every row of the table. |

The flow's target box says *deleted when gone* or *flagged when gone*.

The keys read are compared with **every row** of the target table, unless **Only the rows where** narrows them: a table that also holds rows typed by hand, another source's or another environment's keeps them, whatever this interface reads. The condition is one condition on the target's columns, its values written in it: a `;`, a comment, a parameter (`:name`) or a statement (`SELECT`, `DELETE`…) is refused — a yellow band says so under the flow, and **Save** refuses it. Nothing is removed when the source gives no row. A delta does not read the rows that did not change: it checks the missing ones on its full runs only — the first, **Run full now**, a job step marked full. The outcome counts them: *12 rows deleted at the source removed.*, *3 rows no longer in the source flagged.*

### A table created by the interface \{#created\}

A missing target table is created at the first run when the creation box is ticked — and always with *Drop and create anew*. Its columns are the mapping's target columns with their **Type (when created)** and, for a text, their size; for a plain copy, the source's columns. A column given no type takes the one the rows read suggest — a number, a date, a date and time, a yes / no —, text otherwise. With *Merge on keys*, the keys become the table's key. Without the box, a missing table stops the run.

---

## Preview and run \{#preview-run\}

**Preview** transforms the first 20 rows of the source — the interface as it is on screen, saved or not — and writes nothing. It shows the `SELECT` sent to the source database, its schema tokens replaced, and the values passed as parameters, then the rows as they would be written, under *The first 20 row(s), transformed — nothing written*; for an API source, the number of calls made. A saved delta interface is previewed as its next run: *As the next run: the rows changed since …* (or *every row (no watermark yet)*). When the target table does not exist yet, a line says it will be created at the first run.

**Run now** runs the saved interface: an interface with unsaved changes asks to be saved first. A confirmation recalls what is about to happen — *Replace every row of dwh.customers with the source's? All of them or none.* —, then the page gives the outcome: *12,480 row(s) read, 12,480 written in 3.4 s.*, the figures written in the reader's language, followed for a delta by *Delta: the rows changed since …* or *Every row read; the watermark set anew.*, and by the rows deleted or flagged. The rows are read and written in batches of **Rows per batch**, in the same transaction. **Run full now**, beside the watermark of a delta, runs it reading every row.

---

## On a schedule \{#schedule\}

A Nomaflow job runs interfaces with the step **Run an interface**: one step per interface, in the order of the steps, on the job's schedules. The step reads the interface at each run, so an interface changed and saved here is the one the next run uses. For a delta, the step may read every row that time (*Read every row this time (full)*) — see [Steps → Interface](../nomaflow/steps.md#interface).

Under the hood, the interfaces are saved in `interfaces.toml`, in the configuration; each **Save** rewrites it and keeps the previous version in the [configuration history](./configuration/config-history.md).

### One interface for every environment \{#environment\}

An application may keep rows of its own for each environment of another connector — the `:LIBERTY_POOL` of its queries, see [Parameter binding](./build/queries/parameter-binding.md#liberty-pool). One interface then syncs every environment. `#ENVIRONMENT.<connector>#`, written anywhere in the interface — a rule's fixed value, a condition, the query, an endpoint's parameter, **Only the rows where** of the rows no longer in the source —, stands at each run for the environment the run is on, when it is one of that connector's; otherwise for the connector's own pool. The run is on:

- the step's **Environment**, else the job's;
- a schedule's **Environment**, for a scheduled run;
- the one picked in **Run with parameters**;
- for a job started from an application's page, with no environment of its own, the environment picked under the application list.

For example, a target column `ENV` filled with *A fixed value* `#ENVIRONMENT.erp_api#`, and **Only the rows where** `env = '#ENVIRONMENT.erp_api#'`: each run writes and checks only its environment's rows. One job is enough, with a schedule per environment — *Production nightly*, *Test nightly*, each with its **Environment** ([Schedules](../nomaflow/jobs/schedules.md#schedule-a-job)).

A delta keeps a watermark per environment: each one reads the rows changed since its own last successful run. The outcome and the step's log line name the environment: *…, 1,204 written to dwh.invoices (environment erp_test)*. A connector named in the token that does not exist, or that has no pool of its own, stops the run and names it.

### Interfaces an application ships \{#shipped\}

An application may ship interfaces with their jobs — NomaUBL's copies of the JD Edwards address book, receivables and payables for its Data Explorer, for example. At an upgrade of the application, its interfaces are merged one by one, like its screens: a new one is added, one it changed is updated, and an interface marked **Kept at upgrades** is left as the installation made it.

---

## Access \{#access\}

The page, its preview and its run are for superusers and developers (`liberty:develop`). Liberty's own pools — the databases holding the accounts and roles, the job runs, the change packages, the inbox… — are a superuser's: a developer does not see them among the pools of the source and the target, and an interface that reads or writes one is refused to him (403) — its preview, its run, and its save unless he left it unchanged. Putting an interface in a job is open to whoever edits jobs (*Create and edit jobs*, `nomaflow:edit`): the step's list of interfaces comes from the jobs' own routes. On a schedule, the interface runs as a step of that job — see [Administration](../nomaflow/administration.md#permissions); a step whose interface reaches one of Liberty's own pools waits for a superuser's [approval](../nomaflow/jobs/create.md#approval).

---

## Tips & best practices \{#tips\}

- Preview before the first run: the SQL sent and the rows transformed show a wrong join or a wrong rule before anything is written.
- On JD Edwards, pick the schema as a `#SCHEMA.<KEY>#` token: the same interface then reads production or test, following its pool.
- A table shared between an interface and hand-typed rows: tick *Merge on keys*, give the rows the interface brings in a mark of their own (an `origin` column filled by the rule *A fixed value*) and name them in **Only the rows where**.
- Prefer *Merge on keys* for a table others also write to, *Replace its rows* for a copy the interface alone fills, and keep *Drop and create anew* for a work table whose columns change with the mapping.
- For a large table read every night, use a delta on its change date (`UPMJ` + `UPMT` on JD Edwards) with a few minutes of overlap, and a weekly full run in the same job to catch the deletions.
- Tick only the columns the target needs: the source reads less, and the mapping stays short.
- An interface is the platform's own way to bring data in, out and across its databases — not an ETL product: no parallel runs, no lookups in another database from within a rule. For a whole table copied as it is with the JD Edwards conversions, the [Copy a table](../nomaflow/steps.md#sql-copy) step is the simpler tool.

---

## Related

- [Steps → Interface](../nomaflow/steps.md#interface) · [Create a job](../nomaflow/jobs/create.md)
- [Connectors → Schema and DB-link tokens](./connectors.md#schema-and-db-link-tokens) · [API endpoints](./build/api-endpoints.md) · [Overview and Studio](./studio.md)
