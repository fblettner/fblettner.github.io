---
title: Interfaces
description: "Liberty Next → Build → Interfaces, the framework's small ETL: read a source from one database — a table with its joins, or a query of one's own —, transform each column by a rule or copy it as it is, and write it to a table of another database, added, replacing its rows, merged on keys or created anew; preview without writing, run now, or schedule it in a Nomaflow job."
keywords: [Liberty Next, interfaces, ETL, data integration, source, target, mapping, rules, joins, schema tokens, "#SCHEMA#", JD Edwards, JD Edwards date, implied decimals, merge, append, replace, recreate, preview, Nomaflow, interface step]
---

# Interfaces

An **interface** brings data from one database to another. It reads a **source** — a table with its joins, or a query of one's own — from one pool, **transforms** each column by a rule or takes it as it is, and writes the rows to a **target** table, on the same pool or on another one. It is built on one page, drawn as its flow, previewed without writing anything, run from the page, and scheduled in a Nomaflow job.

Access: **Liberty Next → Build → Interfaces**, for superusers.

---

## At a glance

<svg viewBox="0 0 1320 562" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="ifc-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="ifc-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="ifc-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="ifc-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="522" rx="14" fill="url(#ifc-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Interfaces</text>
  <text x="832" y="48" fill="#64748b" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">unsaved changes</text>
  <rect x="842" y="33" width="106" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="895.0" y="47.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ New interface</text>
  <rect x="956" y="33" width="72" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="992.0" y="47.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">↶ Discard</text>
  <rect x="1036" y="33" width="44" height="22" rx="5" fill="url(#ifc-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1058.0" y="47.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save</text>
  <rect x="240" y="68" width="200" height="460" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="90" fill="#64748b" fontSize="7.5" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">CRM</text>
  <rect x="248" y="96" width="184" height="38" rx="6" fill="#0a0e1a" stroke="#1f2937" strokeWidth="1"/>
  <text x="258" y="112" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">CRM contacts</text>
  <text x="258" y="126" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">crm.CONTACTS → dwh.conta…</text>
  <text x="252" y="152" fill="#64748b" fontSize="7.5" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">SALES</text>
  <rect x="248" y="158" width="184" height="38" rx="6" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="258" y="174" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Customers to the warehouse</text>
  <text x="258" y="188" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">jde_prod.#SCHEMA.DTA#.F01…</text>
  <rect x="248" y="202" width="184" height="38" rx="6" fill="#0a0e1a" stroke="#1f2937" strokeWidth="1"/>
  <text x="258" y="218" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Items to the warehouse</text>
  <text x="258" y="232" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">jde_prod.#SCHEMA.DTA#.F41…</text>
  <rect x="248" y="246" width="184" height="38" rx="6" fill="#0a0e1a" stroke="#1f2937" strokeWidth="1"/>
  <text x="258" y="262" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Open orders</text>
  <text x="258" y="276" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">jde_prod.query → dwh.op…</text>
  <rect x="456" y="68" width="624" height="460" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="470" y="88" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NAME</text>
  <rect x="470" y="94" width="140" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="480" y="108.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Customers to the wareh…</text>
  <text x="620" y="88" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DESCRIPTION</text>
  <rect x="620" y="94" width="120" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="630" y="108.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Address book custo…</text>
  <text x="750" y="88" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">APPLICATION</text>
  <rect x="750" y="94" width="90" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="760" y="108.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">sales ▾</text>
  <rect x="848" y="94" width="72" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="884.0" y="108.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">◉ Preview</text>
  <rect x="928" y="94" width="69" height="22" rx="5" fill="url(#ifc-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="962.5" y="108.5" fill="#e2e8f0" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">▶ Run now</text>
  <rect x="1005" y="94" width="24" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1017.0" y="108.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">🗑</text>
  <rect x="470" y="130" width="596" height="140" rx="10" fill="#0b1120" stroke="#1f2937" strokeWidth="1"/>
  <defs><pattern id="ifc-dots" width="16" height="16" patternUnits="userSpaceOnUse"><circle cx="8" cy="8" r="0.8" fill="#1f2937"/></pattern></defs>
  <rect x="470" y="130" width="596" height="140" rx="10" fill="url(#ifc-dots)"/>
  <rect x="486" y="144" width="170" height="52" rx="9" fill="#0a0e1a" stroke="#4a9eff" strokeWidth="1.1"/>
  <text x="496" y="159" fill="#4a9eff" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">SOURCE</text>
  <text x="496" y="174" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">#SCHEMA.DTA#.F0101</text>
  <text x="496" y="187" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">jde_prod · t.ABAT1 IN ('C','V')</text>
  <rect x="486" y="204" width="170" height="52" rx="9" fill="#0a0e1a" stroke="#4a9eff" strokeWidth="1.1"/>
  <text x="496" y="219" fill="#4a9eff" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">ROWS FOUND ON BOTH SIDES</text>
  <text x="496" y="234" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">#SCHEMA.DTA#.F0116  j1</text>
  <text x="496" y="247" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">j1.ALAN8 = t.ABAN8</text>
  <line x1="662" y1="200" x2="690" y2="200" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#ifc-flow)"/>
  <rect x="696" y="174" width="150" height="52" rx="9" fill="rgba(168,85,247,0.10)" stroke="rgba(168,85,247,0.60)" strokeWidth="1.6"/>
  <text x="706" y="189" fill="#c084fc" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">TRANSFORM</text>
  <text x="706" y="204" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">6 column(s)</text>
  <text x="706" y="217" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">5 with a rule</text>
  <line x1="852" y1="200" x2="880" y2="200" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#ifc-flow)"/>
  <rect x="886" y="174" width="160" height="52" rx="9" fill="#0a0e1a" stroke="rgba(50,215,75,0.55)" strokeWidth="1.1"/>
  <text x="896" y="189" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">TARGET</text>
  <text x="896" y="204" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">customers</text>
  <text x="896" y="217" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">dwh · Merge on keys</text>
  <text x="470" y="292" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Each target column, the source column it takes and what is done to it.</text>
  <rect x="470" y="302" width="596" height="24" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="480" y="317.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TARGET COLUMN</text>
  <text x="572" y="317.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SOURCE COLUMN</text>
  <text x="672" y="317.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RULE</text>
  <text x="784" y="317.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ITS SETTINGS</text>
  <text x="910" y="317.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TYPE (WHEN CREATED)</text>
  <rect x="470" y="330" width="596" height="22" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="480" y="344.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">CUSTOMER_ID</text>
  <text x="572" y="344.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">ABAN8</text>
  <text x="672" y="344.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">As it is</text>
  <text x="784" y="344.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="910" y="344.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Whole number</text>
  <rect x="470" y="356" width="596" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="480" y="370.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">NAME</text>
  <text x="572" y="370.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">ABALPH</text>
  <text x="672" y="370.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Trim the spaces</text>
  <text x="784" y="370.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="910" y="370.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Text</text>
  <rect x="470" y="382" width="596" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="480" y="396.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">KIND</text>
  <text x="572" y="396.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">ABAT1</text>
  <text x="672" y="396.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Values mapped</text>
  <text x="784" y="396.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">C=customer; V=supplier</text>
  <text x="910" y="396.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Text</text>
  <rect x="470" y="408" width="596" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="480" y="422.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">CITY</text>
  <text x="572" y="422.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">ALCTY1</text>
  <text x="672" y="422.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Upper case</text>
  <text x="784" y="422.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="910" y="422.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Text</text>
  <rect x="470" y="434" width="596" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="480" y="448.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">UPDATED</text>
  <text x="572" y="448.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">ABUPMJ</text>
  <text x="672" y="448.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">JD Edwards date</text>
  <text x="784" y="448.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="910" y="448.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Date</text>
  <rect x="470" y="460" width="596" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="480" y="474.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">ORIGIN</text>
  <text x="572" y="474.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="672" y="474.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">A fixed value</text>
  <text x="784" y="474.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">JDE</text>
  <text x="910" y="474.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Text</text>
  <rect x="1008" y="359" width="50" height="16" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="1014" y="370.5" fill="#475569" fontSize="8" fontFamily="system-ui, sans-serif">4000</text>
  <rect x="1008" y="385" width="50" height="16" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="1014" y="396.5" fill="#475569" fontSize="8" fontFamily="system-ui, sans-serif">4000</text>
  <rect x="1008" y="411" width="50" height="16" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="1014" y="422.5" fill="#475569" fontSize="8" fontFamily="system-ui, sans-serif">4000</text>
  <rect x="1008" y="463" width="50" height="16" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="1014" y="474.5" fill="#475569" fontSize="8" fontFamily="system-ui, sans-serif">4000</text>
  <rect x="470" y="492" width="78" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="509.0" y="506.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">✦ Auto map</text>
  <rect x="556" y="492" width="100" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="606.0" y="506.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Add a column</text>
  <rect x="664" y="492" width="145" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="736.5" y="506.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">↶ Back to a plain copy</text>
  <rect x="20" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Grouped by application</text>
  <text x="30" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">source → target of each</text>
  <line x1="200" y1="97.0" x2="250" y2="148" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifc-arrow)"/>
  <rect x="20" y="182" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="197" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Source and its joins</text>
  <text x="30" y="210" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a table, or a query of one's own</text>
  <line x1="200" y1="199.0" x2="486" y2="193" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifc-arrow)"/>
  <rect x="20" y="389" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="404" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A rule per column</text>
  <text x="30" y="417" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">trim, values mapped, JDE date…</text>
  <line x1="200" y1="406.0" x2="662" y2="406" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifc-arrow)"/>
  <rect x="20" y="488" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="503" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Auto map</text>
  <text x="30" y="516" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">pairs the columns of the same name</text>
  <line x1="200" y1="505.0" x2="470" y2="503" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifc-arrow)"/>
  <rect x="1120" y="30" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="45" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Save</text>
  <text x="1130" y="58" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">every interface checked first</text>
  <line x1="1120" y1="47.0" x2="1080" y2="44" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifc-arrow)"/>
  <rect x="1120" y="96" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Preview · Run now</text>
  <text x="1130" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">nothing written · all rows or none</text>
  <line x1="1120" y1="113.0" x2="988" y2="94" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifc-arrow)"/>
  <rect x="1120" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Target and mode</text>
  <text x="1130" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">four ways of writing</text>
  <line x1="1120" y1="217.0" x2="1046" y2="200" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifc-arrow)"/>
  <rect x="1120" y="320" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="335" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Type and size</text>
  <text x="1130" y="348" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">when the table is created</text>
  <line x1="1120" y1="337.0" x2="1066" y2="314" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifc-arrow)"/>
</svg>

---

## The list of interfaces \{#list\}

The left column lists the interfaces by name, each with where it reads and where it writes — `crm.CONTACTS → dwh.contacts`; a source written as a query shows `query` in place of its table. As soon as one interface names an **Application**, the list is grouped by application, those without one under *No application*. A click opens the interface on the right.

| Button | What it does |
|---|---|
| **New interface** | Asks for its name — *what it copies, and where to* — and adds an interface reading and writing the `default` pool, to fill in. Its identifier is made from the name: lower case, letters, digits and `_`. |
| **Discard** | Goes back to the interfaces as last saved. |
| **Save** | Saves every interface. An incomplete one is not saved: it is selected and the page says *… is not complete: see what it lacks below*. |
| 🗑 (beside **Run now**) | Deletes the interface, after a confirmation; the deletion is written at **Save**. An interface a job runs is not deleted: the page names the jobs — *… is run by the job … : remove that step first, then delete the interface* —, and **Save** refuses its removal as long as a job step runs it. |

*unsaved changes* shows beside the buttons as long as something is not saved; leaving the page then asks first.

Above the flow, **Name** and **Description** say what the interface copies, and where to. **Application** ties it to an application — picked among the connectors and the applications other interfaces name, or typed; *No application* leaves it out. Once a name is given, **In the other languages** holds its name in each language of the installation; left blank, the name above is shown. **Preview** and **Run now** are greyed while the interface lacks something: a yellow band under the flow says what — *Pick the source database*, *Name the source table, or give the query*, *A join needs its table, its short name and its condition*, *Pick the target database and table*, *A merge names its keys*, *A mapping line names its target column*, *A target column is mapped twice*. With *Drop and create anew*, a target table that Liberty or an application owns is refused at **Preview** and at **Save** as well as at the run — see [The ways of writing](#modes).

---

## The flow \{#flow\}

The interface is drawn from left to right: **Source**, with one box per joined table under it → **Transform** → **Target**. Each box sums up its part — the source's table, pool and filter; a join's type, table, short name and condition; the number of columns and of rules (or *A plain copy*); the target's table, pool and the way it is written. A click on a box opens its settings under the flow.

---

## The source \{#source\}

| Field | What it holds |
|---|---|
| **Database (pool)** | The pool read. The list holds the database pools — not the HTTP servers nor the directories —, each with its kind of database. |
| **Read** | *A table and its joins*, or *A query written here*. |

### A table and its joins \{#source-table\}

| Field | What it holds |
|---|---|
| **Schema**, **Table** | The table read — see [Picking a table](#table-picker). Its short name is `t`. |
| **Columns read** | Empty: every column. Otherwise the columns, separated by commas, prefixed by the short name of their table and renamed with `AS` when needed: `t.ABAN8, t.ABALPH, j1.ALCTY1 AS CITY`. |
| **Rows read (a condition)** | A `WHERE` condition: `t.ABAT1 IN ('C','V')`. |

**Join a table** adds a join and opens it. A join holds:

| Field | What it holds |
|---|---|
| **Schema**, **Table** | The table joined. |
| **Short name** | Its name in the columns, the condition and the other joins — `j1`, `j2`… by default. |
| **Join** | *Rows found on both sides* (inner join) or *Every row of the first* (left join). |
| **Join condition** | The condition: `j1.ALAN8 = t.ABAN8`; several conditions are written with `AND`. |

**Remove the join** takes it away.

### A query written here \{#source-query\}

**The query (a SELECT)** gives the rows: any `SELECT` the database accepts, for a source a table and its joins do not describe — a union, an aggregate, a sub-query. Its column names are the ones the rows carry.

### Picking a table \{#table-picker\}

A table is picked in two lists, the same for the source, a join and the target:

- **Schema** offers first the pool's own schemas — each `#SCHEMA.<KEY>#` the pool defines, with the schema it stands for beside it —, then the other schemas of the database. A pool that defines none starts on *The account's own*: the schema of the connection. A pool that defines some asks for the schema first.
- **Table** lists the tables and views of that schema, in order, with what a connector on the pool says of each one — its label and its description, under *Described by a connector*. A name can still be typed.

Picked as `#SCHEMA.DTA#`, the schema is the one the pool names at each run: an interface on JD Edwards reads the schema of the environment its pool points at, as a query does, and the same interface serves production and test. The tokens work in the table names, in **Rows read** and in the query. A token the pool does not define stops the run and names it — see [Schema and DB-link tokens](./connectors.md#schema-and-db-link-tokens).

As soon as the source is complete — its database and table, or its query —, its columns are read, without a row, and offered in the mapping.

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
| *Columns joined* | columns, separated by commas; separator | The values of these source columns, each trimmed, joined by the separator: `ABALPH, ALCTY1` with ` - `. |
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
| **Schema**, **Table** | The table written — see [Picking a table](#table-picker). **New…** names a table not in the database yet (letters, digits and `_`, starting with a letter; the source table's name is proposed): it is created at the first run. |
| **Write mode** | How the rows are written — see [below](#modes). |
| **Keys (merge)** | The columns that identify a row, for *Merge on keys*: picked among the mapping's target columns or, for a plain copy, the columns the source and the target share. |
| **Create the table from the mapping when it is missing** | Ticked: a missing target table is created at the first run. Ticked by itself when a table is picked. |
| **Rows per batch** | The rows read and written at a time: 10 to 50,000; 1,000 when left blank. |

Under the fields, a line gives the columns of the table — or says *This table is not in the target database yet*.

### The ways of writing \{#modes\}

| Write mode | What a run does |
|---|---|
| *Add to the table* | Adds the rows read to those already there. |
| *Replace its rows* | Empties the table, then fills it. |
| *Merge on keys* | Replaces the rows that have the same keys as a row read, and adds the others. |
| *Drop and create anew* | Drops the table, creates it from the mapping — or from the types of the rows read —, then fills it. |

The writing is **one transaction**: every row is written, or none. *Drop and create anew* is the exception: the drop comes first, so a run that fails after it leaves the table empty — a yellow band says so in place of the creation box. It is meant for a table the interface owns: one of Liberty's own tables, or a table an application declares in its models — Nomasx-1, Nomajde —, is never dropped: the mode is refused, naming the owner, at **Save**, at **Preview** and at the run.

### A table created by the interface \{#created\}

A missing target table is created at the first run when the creation box is ticked — and always with *Drop and create anew*. Its columns are the mapping's target columns with their **Type (when created)** and, for a text, their size; for a plain copy, the source's columns. A column given no type takes the one the rows read suggest — a number, a date, a date and time, a yes / no —, text otherwise. With *Merge on keys*, the keys become the table's key. Without the box, a missing table stops the run.

---

## Preview and run \{#preview-run\}

**Preview** transforms the first 20 rows of the source — the interface as it is on screen, saved or not — and writes nothing. It shows the `SELECT` sent to the source database, its schema tokens replaced, then the rows as they would be written, under *The first 20 row(s), transformed — nothing written*; when the target table does not exist yet, a line says it will be created at the first run.

**Run now** runs the saved interface: an interface with unsaved changes asks to be saved first. A confirmation recalls what is about to happen — *Replace every row of dwh.customers with the source's? All of them or none.* —, then the page gives the count: *12,480 row(s) read, 12,480 written in 3.4 s.*, the figures written in the reader's language. The rows are read and written in batches of **Rows per batch**, in the same transaction.

---

## On a schedule \{#schedule\}

A Nomaflow job runs interfaces with the step **Run an interface**: one step per interface, in the order of the steps, on the job's schedules. The step reads the interface at each run, so an interface changed and saved here is the one the next run uses — see [Steps → Interface](../nomaflow/steps.md#interface).

Under the hood, the interfaces are saved in `interfaces.toml`, in the configuration; each **Save** rewrites it and keeps the previous version in the [configuration history](./configuration/config-history.md).

---

## Access \{#access\}

The page, its preview and its run are for superusers. Putting an interface in a job is open to whoever edits jobs (*Create and edit jobs*, `nomaflow:edit`): the step's list of interfaces comes from the jobs' own routes. On a schedule, the interface runs as a step of that job — see [Administration](../nomaflow/administration.md#permissions).

---

## Tips & best practices \{#tips\}

- Preview before the first run: the SQL sent and the rows transformed show a wrong join or a wrong rule before anything is written.
- On JD Edwards, pick the schema as a `#SCHEMA.<KEY>#` token: the same interface then reads production or test, following its pool.
- Prefer *Merge on keys* for a table others also write to, *Replace its rows* for a copy the interface alone fills, and keep *Drop and create anew* for a work table whose columns change with the mapping.
- An interface is the platform's own way to bring data in, out and across its databases — not an ETL product: no parallel runs, no lookups in another database from within a rule, no change capture. For a whole table copied as it is with the JD Edwards conversions, the [Copy a table](../nomaflow/steps.md#sql-copy) step is the simpler tool.

---

## Related

- [Steps → Interface](../nomaflow/steps.md#interface) · [Create a job](../nomaflow/jobs/create.md)
- [Connectors → Schema and DB-link tokens](./connectors.md#schema-and-db-link-tokens) · [Overview and Studio](./studio.md)
