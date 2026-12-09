---
title: Columns
description: "The columns of a Liberty Next screen, in the Screen Designer (Grid → Columns) — set each column's label, format, dictionary item, kind of field, default and filtering once; a list read from a table made in one step; several codes, tags and colours; what sits above the list — the period, choices at the top, counted groups, a list beside the rows; both the grid and the dialog use them."
keywords: [Liberty Framework, columns, dictionary item, kind of field, format, lookup, list from a table, filter, filter operators, period at the top, choices at the top, counted groups, several codes, help, hidden, key, default, in the form only, parameters of a call, Insert a value]
---

# Columns

**Grid → Columns**, in the [Screen Designer](./overview.md#designer), is where you set each column's settings: how the column renders in the grid, how it appears in the dialog form, whether it filters, whether it's required, whether it's part of the row's primary key. Set each column once — both surfaces (grid and dialog) use the same configuration.

---

## The columns at a glance

<svg viewBox="0 0 1320 610" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="svcol-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="svcol-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="svcol-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="svcol-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="572" rx="14" fill="url(#svcol-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">Screen Designer · Customers</text>
  <text x="443.44000000000005" y="46" fill="#64748b" fontSize="9.5" fontFamily="ui-monospace, monospace">crm · customers</text>
  <rect x="1010" y="31" width="70" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1045.0" y="45.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">✕ Cancel</text>
  <rect x="240.0" y="62" width="133.3" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250.0" y="78" fill="#4a9eff" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">WHAT IT IS</text>
  <text x="250.0" y="93" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Customers</text>
  <rect x="381.3" y="62" width="133.3" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="391.3" y="78" fill="#4a9eff" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DATA</text>
  <text x="391.3" y="93" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">customers_get</text>
  <text x="391.3" y="105" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">3 save query(ies)</text>
  <rect x="522.7" y="62" width="133.3" height="50" rx="8" fill="rgba(50,215,75,0.08)" stroke="#4ade80" strokeWidth="1.2"/>
  <text x="532.7" y="78" fill="#4ade80" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">GRID</text>
  <text x="532.7" y="93" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">6 column(s)</text>
  <text x="532.7" y="105" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">3 filter(s)</text>
  <rect x="664.0" y="62" width="133.3" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="674.0" y="78" fill="#4ade80" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RECORD FORM</text>
  <text x="674.0" y="93" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">2 tab(s)</text>
  <text x="674.0" y="105" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">8 field(s)</text>
  <rect x="805.3" y="62" width="133.3" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="815.3" y="78" fill="#c084fc" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ACTIONS</text>
  <text x="815.3" y="93" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">1 toolbar action(s)</text>
  <rect x="946.7" y="62" width="133.3" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="956.7" y="78" fill="#fb923c" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">OUTPUT</text>
  <text x="956.7" y="93" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">the grid's own export</text>
  <rect x="240" y="124" width="167" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="241" y="125" width="57" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="269.5" y="138.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Columns</text>
  <line x1="299" y1="129" x2="299" y2="141" stroke="#334155" strokeWidth="1"/>
  <text x="323.5" y="138.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Views</text>
  <line x1="348" y1="129" x2="348" y2="141" stroke="#334155" strokeWidth="1"/>
  <text x="377.5" y="138.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Summary</text>
  <rect x="240" y="158" width="260" height="36" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="173" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">⠿</text>
  <text x="264" y="173" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">CUSTOMER_ID</text>
  <text x="264" y="186" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Customer</text>
  <rect x="426" y="168" width="40" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="446.0" y="179.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">filter</text>
  <rect x="395" y="168" width="27" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="408.5" y="179.2" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">key</text>
  <text x="484" y="180" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">✕</text>
  <rect x="240" y="200" width="260" height="36" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="215" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">⠿</text>
  <text x="264" y="215" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">NAME</text>
  <text x="264" y="228" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Name</text>
  <rect x="426" y="210" width="40" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="446.0" y="221.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">filter</text>
  <text x="484" y="222" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">✕</text>
  <rect x="240" y="242" width="260" height="36" rx="8" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="250" y="257" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">⠿</text>
  <text x="264" y="257" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">STATUS</text>
  <text x="264" y="270" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Status</text>
  <rect x="426" y="252" width="40" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="446.0" y="263.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">filter</text>
  <rect x="382" y="252" width="40" height="16" rx="8.0" fill="rgba(168,85,247,0.18)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="402.0" y="263.2" fill="#c084fc" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">LOOKUP</text>
  <text x="484" y="264" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">✕</text>
  <rect x="240" y="284" width="260" height="36" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="299" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">⠿</text>
  <text x="264" y="299" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">COUNTRY</text>
  <text x="264" y="312" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Country</text>
  <rect x="426" y="294" width="40" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="446.0" y="305.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">filter</text>
  <text x="484" y="306" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">✕</text>
  <rect x="240" y="326" width="260" height="36" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="341" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">⠿</text>
  <text x="264" y="341" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">CREDIT_LIMIT</text>
  <text x="264" y="354" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Credit limit</text>
  <text x="484" y="348" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">✕</text>
  <rect x="240" y="368" width="260" height="36" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="383" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">⠿</text>
  <text x="264" y="383" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">UPDATED_AT</text>
  <text x="264" y="396" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Updated at</text>
  <rect x="412" y="378" width="54" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="439.0" y="389.2" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">read only</text>
  <text x="484" y="390" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">✕</text>
  <rect x="240" y="412" width="140" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="310.0" y="426.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Add a column</text>
  <rect x="516" y="158" width="564" height="376" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="530" y="178" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">≋  STATUS</text>
  <rect x="530" y="188" width="53" height="20" rx="5" fill="rgba(255,255,255,0.04)" stroke="#334155" strokeWidth="1"/>
  <text x="556.5" y="201.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">General</text>
  <rect x="587" y="188" width="53" height="20" rx="5" fill="rgba(255,255,255,0.04)" stroke="#334155" strokeWidth="1"/>
  <text x="613.5" y="201.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Display</text>
  <rect x="644" y="188" width="48" height="20" rx="5" fill="rgba(255,255,255,0.04)" stroke="#334155" strokeWidth="1"/>
  <text x="668.0" y="201.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Filter</text>
  <rect x="696" y="188" width="43" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="717.5" y="201.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Rules</text>
  <rect x="743" y="188" width="38" height="20" rx="5" fill="rgba(255,255,255,0.04)" stroke="#334155" strokeWidth="1"/>
  <text x="762.0" y="201.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Edit</text>
  <rect x="785" y="188" width="58" height="20" rx="5" fill="rgba(255,255,255,0.04)" stroke="#334155" strokeWidth="1"/>
  <text x="814.0" y="201.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Defaults</text>
  <text x="530" y="226" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">KIND OF FIELD</text>
  <rect x="530" y="232" width="536" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="540" y="247" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">LOOKUP</text>
  <text x="587.312" y="247" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">A list read from a table</text>
  <text x="1054" y="247" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">▾</text>
  <text x="530" y="268" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">What the field is: free text, a list, a yes / no box… Blank uses the dictionary's.</text>
  <text x="887.288" y="268" fill="#4a9eff" fontSize="8.5" fontFamily="system-ui, sans-serif">more</text>
  <text x="530" y="290" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LIST FROM A TABLE</text>
  <rect x="530" y="296" width="536" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="540" y="311" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">customer_status</text>
  <text x="1054" y="311" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">▾</text>
  <rect x="530" y="324" width="146" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="603.0" y="337.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">☰ New list from a table…</text>
  <text x="530" y="356" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">What the kind of field uses: the list, the numbering rule, the value that means yes.</text>
  <text x="895.856" y="356" fill="#4a9eff" fontSize="8.5" fontFamily="system-ui, sans-serif">more</text>
  <text x="530" y="378" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ANOTHER KIND WHEN</text>
  <rect x="530" y="384" width="50" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="555.0" y="396.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">+ add</text>
  <text x="530" y="420" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CODE ONLY</text>
  <rect x="530" y="431" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="547" y="440" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">disabled</text>
  <text x="530" y="464" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">VALUES GIVEN TO THE LIST</text>
  <rect x="530" y="470" width="50" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="555.0" y="482.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">+ add</text>
  <line x1="240" y1="548" x2="1080" y2="548" stroke="#1f2937" strokeWidth="1"/>
  <rect x="1018" y="558" width="62" height="22" rx="5" fill="url(#svcol-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1049.0" y="572.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">💾 Save</text>
  <rect x="943" y="558" width="67" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="976.5" y="572.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">✕ Cancel</text>
  <rect x="20" y="30" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="45" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Named by its label</text>
  <text x="30" y="58" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">then application · id</text>
  <line x1="200" y1="47.0" x2="240" y2="42" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svcol-arrow)"/>
  <rect x="20" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Marks worth seeing</text>
  <text x="30" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">key, filter, kind, read only…</text>
  <line x1="200" y1="157.0" x2="440" y2="260" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svcol-arrow)"/>
  <rect x="20" y="380" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="395" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Add a column</text>
  <text x="30" y="408" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">drag ⠿ to reorder, ✕ to remove</text>
  <line x1="200" y1="397.0" x2="310" y2="422" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svcol-arrow)"/>
  <rect x="1125" y="120" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1135" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Six tabs</text>
  <text x="1135" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Rules holds the kind of field</text>
  <line x1="1125" y1="137.0" x2="717.5" y2="188" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svcol-arrow)"/>
  <rect x="1125" y="210" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1135" y="225" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Kind of field</text>
  <text x="1135" y="238" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">one choice in plain words</text>
  <line x1="1125" y1="227.0" x2="1050" y2="243" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svcol-arrow)"/>
  <rect x="1125" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1135" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Field of that kind only</text>
  <text x="1135" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">named after the kind</text>
  <line x1="1125" y1="307.0" x2="1050" y2="305" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svcol-arrow)"/>
  <rect x="1125" y="360" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1135" y="375" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">New list from a table…</text>
  <text x="1135" y="388" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">query + list in one step</text>
  <line x1="1125" y1="377.0" x2="746" y2="332" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svcol-arrow)"/>
  <rect x="1125" y="440" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1135" y="455" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Short help · more</text>
  <text x="1135" y="468" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the long text behind more</text>
  <line x1="1125" y1="457.0" x2="903.856" y2="357" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svcol-arrow)"/>
</svg>

The list shows one line per column with its marks — key, filter, its kind of field, read only…; a click on a line opens its settings beside the list, in six tabs. Each field carries one short sentence of help; **more** opens the longer explanation.

| Tab | Holds |
|---|---|
| **General** | **Column**, **Dictionary item**, **Key**, **Sensitive data**, **Related table** (the related one-to-one table the column is written to). |
| **Display** | **Label**, **Hidden**, **In the form only**, **Format**, **Alignment**, **Width**, **Wrap long text**, **Parameters of the service in**, **On a phone**, **Width in the form**, **Link that runs**. |
| **Filter** | **Filter**, **Period shown at first**, **Narrowed by**, **Shown only when**. |
| **Rules** | **Kind of field**, the field that kind needs, **Another kind when** — and, for a list read from a table, **Code only**, **Values given to the list**, **Fills other fields**. |
| **Edit** | **Required**, **Required only when**, **Read only**, **Read only when**, **Read only when adding**, **Read only when changing**, **Align when saving**, **Align as the item in**. |
| **Defaults** | **Default value**, **Forced value when**, **Saved only when**. |

A list setting (a condition, a cascading filter) opens in the same panel; the breadcrumb at the top leads back to the column.

---

## Field by field

Every column carries the same settings. They are described below by purpose.

### Identity

| Field | Notes |
|---|---|
| **Column** | The result column these settings apply to. Case-insensitive match against the read query's columns. Normalised to UPPERCASE on save. |
| **Dictionary item** | The dictionary entry that gives the column its label, format and list. *(default)* uses the column's name as the key. |
| **Sensitive data** | Whether the column holds sensitive data, for the AI assistant: left out of what the assistant is given when the installation hides sensitive data. Three choices: *(default)* follows the column's dictionary entry, *yes* flags the column, *no* exempts it even when its entry is flagged. See [Sensitive data](../../ai-data-sent.md#sensitive). |

The dictionary is Liberty's shared vocabulary — one entry defines a field's label, format, kind of field and list once; every screen that has a column with that name inherits it. See [Concepts → Dictionary](../../dictionary.md).

### Display in the grid

| Field | Notes |
|---|---|
| **Label** | The title of the grid header and the label of the form field. Falls back to the dictionary's label, then to the column name. |
| **Hidden** | The column is hidden at first, in the grid and in the record form. The operator can show it from the grid's *Columns* menu. |
| **In the form only** | The column stays out of the grid at first but is shown, and edited, in its tab of the record form — for a detail that would crowd the list (an address line, the parameters of a call). The grid's *Columns* menu still offers it. |
| **Wrap long text** | Long text wraps over several lines in the grid instead of being cut. |
| **Width** | Fixed column width in pixels. Blank fits the content. The user may still resize the column by hand — see [Column widths](../../saved-views.md#widths). |
| **Alignment** | Left, right or centred. Blank follows the kind of value (numbers right, text left). |
| **Format** | How to render the value — date, number, yes / no, currency… Overrides the dictionary format. Drives both the grid cell and the form field. |
| **Long Text**, **Name = value list** | Two formats worth knowing. *Long Text* is typed in a multi-line box, in the record form and in the grid's edit mode, and keeps its line breaks. *Name = value list* shows a text of `name = value` lines as rows of fields in the record form (add, remove, **As text** / **As fields**); with **Parameters of the service in**, it becomes the form of the call another column names — see [The parameters of a call](#params-of). |
| **XML text**, **Code or log text** | The formats `xml` and `code`, for a long text read as code — a UBL document, a log. The record form shows it in the code editor, with line numbers and, for XML, its colours; read only, an XML is laid out one element per line. **Copy** and **Download** sit above it — the file is named after the record's key and the column (`8001_RM_00001_ubl.xml`); what is copied, downloaded and saved is the stored text, not the laid-out one. The field stays editable when the screen saves it. |
| **Help** | A short line said under the field in the record form — what to type, what it changes. It takes one line, cut short: the whole text shows on hover and unfolds on a click. Blank uses the dictionary item's help; the **In the other languages** block under the tab's fields gives the line in the other languages. |
| **Said under it** | Another column of the row, said under the value in the grid in smaller, muted text — a label with its help under it, a name with its code. |
| **Colour from** | A column of the row that gives the value its colour (`neutral`, `blue`, `green`, `red`, `orange`, `purple`, `yellow`): the value is shown as a tag of that colour — a state the query has already judged. Blank: plain text, or the colours of the column's list. |
| **Several values as tags** | The value holds several, separated by commas (`global, crm`): each is shown as a tag. |
| **On a phone** | Where the column goes on a card, when the grid is a list of cards: `title` puts it in the card's heading, `show` always gives it a line, `hide` never shows it. Blank: the grid decides. See [Phone and tablet](../../mobile.md#card-setting). |

### Kind of field \{#kind\}

**Kind of field** (Rules tab) says what the field is, in plain words, with its code beside it. *(default)* uses the dictionary's — the line under the field says which (*What the dictionary says for this item: ENUM (PERIOD_STATUS)*).

| Kind of field | Code | In the form | The field it needs |
|---|---|---|---|
| *A yes / no box* | `BOOLEAN` | A check box, with **Yes** or **No** beside it in the record form. | **Value that means yes** (`Y`, `1`, `true`…), and **Value for no**. |
| *A fixed list of values* | `ENUM` | A dropdown of the list's values. | **List of values** — an enum of the dictionary. |
| *A list read from a table* | `LOOKUP` | A searchable list of the table's rows. | **List from a table** — a lookup of the dictionary, or a new one made from here: see [below](#list-from-table). |
| *A number given automatically* | `SEQUENCE` | Filled by the server on insert. | **Numbering rule** — a sequence of the dictionary. |
| *The signed-in user* | `LOGIN` | Filled with the user's name. | — |
| *Today's date* | `SYSDATE` | Filled with today's date. | — |
| *A password (hidden, stored encrypted)* | `PASSWORD` | Encrypted on write. | — |
| *A database of this installation* | `POOL` | A dropdown of the pools. | **Only the databases of** — blank offers every pool. |
| *Free text; left empty, it takes its default value* | `DEFAULT` | Free text. | — (the **Default value** of the Defaults tab). |
| *Free text, whatever the dictionary says* | `DISABLED` | Free text: cancels the kind the dictionary gives, for this screen. | — |

Only the field the chosen kind needs is shown, under the name of what it is for that kind. The effect of each kind on writes is described in [Dictionary → Kinds of field](../../dictionary.md#rules).

A list — fixed or read from a table — adds these settings:

| Field | Notes |
|---|---|
| **Code only** | Shows the code alone in the grid, without its description. |
| **Shown as** | The list as **one** grid column instead of two (the code column and the label column), as the Data Explorer shows a coded field: *both* — the code and its label together (`RI · Invoice`) —, *label* or *code*. Blank keeps the two columns. Filtering, sorting and the export use the text shown; editing still picks a code. |
| **Values given to the list** | Values of the record that narrow the list's query — for instance the application of the row, to offer only that application's roles. A value may come from a column the form does not show (the record's hidden key): it is read from the record, the form's values over it. See [Parameter binding](../queries/parameter-binding.md). |
| **Fills other fields** | When a line is picked, copies columns of that line into other fields of the record. |

A value of the list may carry a colour, set in the dictionary (**Colour** on an enum's value, **Colour column** on a list read from a table): the grid's label column and the read-only form then show it as a coloured tag — see [Dictionary → Enums](../../dictionary.md#enums).

**Another kind when** gives the field another kind — another list, another enum, a yes / no box — while another column has a given value. See [Form conditions](../../form-conditions.md).

### A list read from a table, in one step \{#list-from-table\}

When the list does not exist yet, **New list from a table…**, under **List from a table**, makes it without leaving the column. The *New lookup* window asks for:

| Field | Notes |
|---|---|
| **Table** | A table of the screen's database. |
| **Value column** | The code stored on the row. |
| **Label column** | The description shown to the user. |
| **Optional WHERE clause** | Written without the keyword. |
| **Query name**, **Id**, **Description** | Filled from the table; they can be changed. |
| **Generated SQL — editable** | The query, as it will be saved. |

**Save** adds the query to the application's list queries and the list to its dictionary — two new objects, nothing existing is changed —, reloads the configuration and picks the new list in the column.

### A column holding several codes \{#multiple\}

A list column may hold several codes in one value (`errorTech,terminal`) — the statuses a rule applies to, the pages a role opens. Set on the Rules tab:

| Field | Notes |
|---|---|
| **Several codes** | The grid shows one tag per code, with its label and colour; the record form offers a list to tick several. The value is written back with the codes in the order they were ticked. |
| **Separator** | What separates the codes in the value — a comma by default. |
| **As cards to tick** | In the record form, the choices as cards instead of a list: one card per choice, with its box, "n of m ticked" and **All** / **None** per group — the way an access editor grants pages. |
| **Cards grouped by** | A column of the list's rows whose values head the groups of cards (a page's menu, an action's view). |
| **Card hint** | A column of the list's rows shown under each card's label — what the choice gives. |

**Separator** and **As cards to tick** are offered once **Several codes** is ticked; **Cards grouped by** and **Card hint** once **As cards to tick** is.

### The parameters of a call \{#params-of\}

A column of format *Name = value list* may hold the values of a call that another column of the record names. **Parameters of the service in** (Display tab) names that other column; its value decides the fields the record form shows:

<svg viewBox="0 0 1200 330" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="pof-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="pof-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="pof-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="pof-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="280" rx="14" fill="url(#pof-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="44" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">Integration</text>
  <line x1="220" y1="56" x2="980" y2="56" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="78" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SERVICE</text>
  <rect x="240" y="86" width="260" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="101.5" fill="#94a3b8" fontSize="10" fontFamily="ui-monospace, monospace">invoice_entry  ▾</text>
  <text x="520" y="78" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">VALUES SENT</text>
  <rect x="520" y="86" width="440" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="530" y="101.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">Insert a value into « Customer »…  ▾</text>
  <rect x="510" y="114" width="450" height="150" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="520" y="134" fill="#94a3b8" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Customer ∗</text>
  <rect x="520" y="140" width="200" height="24" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="620.0" y="155.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="ui-monospace, monospace">&#123;customer&#125;</text>
  <text x="740" y="134" fill="#94a3b8" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Company ∗</text>
  <rect x="740" y="140" width="200" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="750" y="155.5" fill="#94a3b8" fontSize="10" fontFamily="ui-monospace, monospace">&#123;company&#125;</text>
  <text x="520" y="196" fill="#94a3b8" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Remark</text>
  <rect x="520" y="202" width="200" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="530" y="217.5" fill="#94a3b8" fontSize="10" fontFamily="ui-monospace, monospace">Invoice &#123;number&#125;</text>
  <text x="740" y="196" fill="#94a3b8" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Lines · AG</text>
  <rect x="740" y="202" width="200" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="750" y="217.5" fill="#94a3b8" fontSize="10" fontFamily="ui-monospace, monospace">&#123;line_amount&#125;</text>
  <text x="520" y="256" fill="#94a3b8" fontSize="8.6" fontFamily="system-ui, sans-serif">Purpose of the input under each field · As text</text>
  <rect x="20" y="82" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="97" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Parameters of the service in</text>
  <text x="30" y="110" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the column naming the call</text>
  <line x1="200" y1="99.0" x2="240" y2="98" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pof-arrow)"/>
  <rect x="20" y="170" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">One field per input</text>
  <text x="30" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">required ones marked</text>
  <line x1="200" y1="187.0" x2="520" y2="140" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pof-arrow)"/>
  <rect x="1000" y="120" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Insert a value</text>
  <text x="1010" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">into the field last typed in</text>
  <line x1="1000" y1="137.0" x2="960" y2="98" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pof-arrow)"/>
  <rect x="1000" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A list input</text>
  <text x="1010" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">one field per row field</text>
  <line x1="1000" y1="217.0" x2="920" y2="196" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pof-arrow)"/>
</svg>

| The other column holds | The record form shows |
|---|---|
| An endpoint of the screen's connector (`invoice_entry`) | One labelled field per parameter of that endpoint — its help, a list for its choices. |
| An endpoint of another API connector, written `connector.endpoint` (`ais_connection.jde_invoice_entry`) | The same, for that connector's endpoint: an application's record naming the call another connector makes. |
| A [Service](../services.md) (its identifier) | One field per input of the Service, its purpose under it, the required ones marked `*`. A list input gives one field per field of its rows, written `NAME.FIELD`. |

While the other column is empty, the field says *Pick the endpoint first: its parameters are listed here.*; a name that is neither an endpoint nor a Service gives free `name = value` lines. **As text** shows the lines themselves.

### Names inserted in a text \{#insert-names\}

**Names to insert** (Rules tab) suits a text written now and filled in later — a message with `{doc}` and `{status}` in it. It names a list of the dictionary:

- **an enum** — its values offered in words, in the user's language, the name beside each one;
- **a lookup** — the rows of its query.

A chooser *Insert a name…* sits under the field, and the name picked is put in braces where the cursor is.

On a *Name = value list* column showing the parameters of a call, one chooser serves every field: *Click a field, then insert a value…*, then *Insert a value into « Customer »…* once a field has been typed in — the name picked goes in braces at that field's cursor. An application fills such fields with the values of its own records, each said in words instead of a placeholder to remember.

### Edit

| Field | Notes |
|---|---|
| **Required** | The field is marked with an asterisk and **Save** stays blocked while it is empty. |
| **Read only** | The operator sees the value but cannot change it. |
| **Read only when adding** / **Read only when changing** | Read only only when a record is added, or only once it exists — the second one for keys that must not change. |
| **Required only when** / **Read only when** | Required or read only only while conditions on other fields hold. A required field blocks **Save** only while it is visible. |
| **Align when saving** | How the written value is padded, for codes stored right-aligned. Blank does as the dictionary says. |
| **Align as the item in** | The column naming the dictionary item whose alignment and width this value follows. |

### Defaults

| Field | Notes |
|---|---|
| **Default value** | The value a new record starts with. |
| **Forced value when** | A value set (and locked, unless **Locked** is unticked) while another column has a given value. |
| **Saved only when** | The column is saved only while the condition holds; otherwise it is saved empty. |

### Key

| Field | Notes |
|---|---|
| **Key** | This column identifies the record, alone or with the other key columns. Drives:<br/>– Excel-import update-vs-insert matching.<br/>– In add mode, a key column shows a plain input instead of its list (a new key is typed, not picked).<br/>– The `_put` query's `:NAME_ORIGINAL` binding (the CRUD Wizard's convention). |

A key is not locked automatically when a record is edited: tick **Read only when changing** (Edit tab) on the key columns that must not change once the record exists. Mark every column that uniquely identifies a record. Multi-column keys are supported — tick **Key** on each. When the screen's **Key columns** is empty (the usual case), the columns marked **Key** are used.

### Filtering

| Field | Notes |
|---|---|
| **Filter** | Whether the reader filters on this column, and where — three choices side by side: *No filter*; *In the filters*, a field of the **Advanced filters** panel, opened on demand; *At the top*, on the line above the list where it is always in sight — for the few choices a reader makes first (see [Choices at the top](#choices-at-the-top)). Each field has its [operator](#operators). A date column (`date`, `datetime`, `timestamp` format, or a date type in the database) filters by a [period](#period); placed at the top, it joins the screen's [period at the top](#period-at-the-top). |
| **Period shown at first** | On a date column with **Filter**, the period the screen opens on: today, yesterday, last 7 or 30 days, this or last month, this quarter, this or last year, last 12 months. Blank or *all*: no period, every row. The screen's first automatic run already applies it. |
| **Narrowed by** | Cascading filter — narrows this column's choices with another filter's value: **Filter** (the other filter) and **Matched on** (the column of this list compared with that filter's value). |
| **Shown only when** | In the grid, hides the column when a filter is set to a value outside the condition; in the form, shows the field only while the form's values match. |

The conditions are described on [Form conditions](../../form-conditions.md), with examples on [Conditional fields](./conditional-fields.md).

### A typical column

For a `STATUS` column on a customers screen, the settings usually are:

| Field | Value |
|---|---|
| **Column** | `STATUS` |
| **Dictionary item** | *(default)* — uses `STATUS` as the key |
| **Label**, **Format** | blank — inherited from the dictionary |
| **Kind of field** | *A fixed list of values* |
| **List of values** | `STATUS_CODES` (an enum of the dictionary) |
| **Default value** | `OPEN` |
| **Required** | ✓ |
| **Filter** | *In the filters* |

That renders a dropdown in the form (sourced from the `STATUS_CODES` enum), pre-fills new records with `OPEN`, requires a value, and adds a filter to the grid.

---

## Inheriting from the dictionary

The default behaviour — when most fields are blank — is to **inherit from the dictionary**. The chain:

| Column setting | Blank → taken from |
|---|---|
| **Label** | the entry's label, then the column name |
| **Format** | the entry's format, then the type of the value |
| **Kind of field** and its list | the entry's kind of field and its list |

This means a column named `USR_ID` on a screen automatically reads its label, format, kind of field and list from the dictionary entry `USR_ID` (or the one picked in **Dictionary item**). The screen overrides only when **this** screen needs different behaviour from the rest.

The column list is therefore mostly **empty** for well-dictionary'd installs — entries only appear when there's something to override.

---

## Filtering and cascading filters

A column whose **Filter** is *In the filters* gets a field in the grid's **Advanced filters** panel; *At the top* puts it on the line above the list (see [Above the list](#above-the-list)). The user picks a value and an operator, and the run sends both: the server applies them to the rows of the read query, which needs no placeholder for them.

### Operators \{#operators\}

Each filter field starts with its operator — a small button before the value, opening the list of operators:

| The field | Operators |
|---|---|
| A text | *contains*, *equals*, *not equals*, *starts with*, *ends with*, *is empty*, *is not empty*. |
| A list of values (fixed or read from a table) | *include*, *exclude*, *is empty*, *is not empty*. |

*Is empty* and *is not empty* take no value: they ask whether the column holds one. A text of blanks counts as empty, and so does a JD Edwards date of 0. *Not equals* and *exclude* keep the rows that hold no value at all.

On a screen that reads an endpoint, an *equals* may carry several values separated by commas (`a,b`): a row is kept when it holds one of them — what a [counted group](#counted-groups) sends. On a column holding several values (**Several values as tags**, **Several codes**), each of its values is compared.

### A period on a date column \{#period\}

On a date column, the filter panel shows a period instead of a single date: the same picker as the dashboards, with its presets (*Today*, *Yesterday*, *Last 7 days*, *Last 30 days*, *This month*, *Last month*, *This quarter*, *This year*, *Last year*, *Last 12 months*, *All dates*) and a two-month calendar for a custom range. The run sends the two bounds as `<COL>_from` and `<COL>_to`, and the server bounds the column itself — the read query needs no placeholder for them. A period ending on a day keeps all of that day's rows, times included.

A drill or a link that passes a date to a date column opens the screen on that one day; a link may also give a whole period — see [Links that open the screen](#links).

### Cascading filters

**Cascading filters** narrow one filter's options based on another. The classic case: a *Role* dropdown that shows only roles for the currently-picked *Application*:

| Field | Value on `ROLE_ID` |
|---|---|
| **Kind of field** | *A list read from a table* |
| **List from a table** | `get_roles` |
| **Filter** | *In the filters* |
| **Narrowed by → Filter** | `APPS_ID` (the parent filter) |
| **Narrowed by → Matched on** | `APP_ID` (the column of the list's query that matches the parent filter's value) |

When the user picks an application, the role lookup re-runs with the application id bound — the user only sees that application's roles.

---

## Above the list \{#above-the-list\}

A screen can put above its list what a reader picks first, apart from the **Advanced filters**: one period, a few choices, chips that count the rows by group, and a list of values beside the rows. Everything here is set on the Screen Designer's **Grid → Views** tab, except a column's own *At the top*.

<svg viewBox="0 0 1320 434" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="cabv-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="cabv-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="cabv-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="cabv-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="394" rx="14" fill="url(#cabv-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Invoices</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">The invoices of the company, issued and received, with their status.</text>
  <rect x="240" y="80" width="236" height="26" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="252" y="97" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">▦</text>
  <text x="268" y="97" fill="#e2e8f0" fontSize="10" fontFamily="system-ui, sans-serif">Nov 3 – Dec 2, 2026</text>
  <text x="388" y="97" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Updated ▾</text>
  <rect x="490" y="81" width="160" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="509.5" y="96.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">All</text>
  <rect x="530" y="82" width="53" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="556.5" y="96.5" fill="#4a9eff" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Issued</text>
  <line x1="584" y1="86" x2="584" y2="100" stroke="#334155" strokeWidth="1"/>
  <text x="617.0" y="96.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Received</text>
  <rect x="662" y="82" width="130" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="672" y="96.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Company ▾</text>
  <rect x="806" y="88" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M808.5,93.5 L810.8,95.8 L814.8,91" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="823" y="97" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Open items only</text>
  <rect x="240" y="118" width="119" height="24" rx="6" fill="rgba(255,69,58,0.14)" stroke="#f87171" strokeWidth="1"/>
  <circle cx="251" cy="130" r="3.5" fill="#f87171"/>
  <text x="260" y="133.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">To correct</text>
  <text x="331" y="133.5" fill="#e2e8f0" fontSize="9.5" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">26</text>
  <line x1="337" y1="122" x2="337" y2="138" stroke="#334155" strokeWidth="1"/>
  <path d="M344.5,128 L348,132 L351.5,128" fill="none" stroke="#94a3b8" strokeWidth="1.3"/>
  <rect x="367" y="118" width="141" height="24" rx="6" fill="transparent" stroke="#334155" strokeWidth="1"/>
  <circle cx="378" cy="130" r="3.5" fill="#fb923c"/>
  <text x="387" y="133.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Decision needed</text>
  <text x="480" y="133.5" fill="#e2e8f0" fontSize="9.5" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">4</text>
  <line x1="486" y1="122" x2="486" y2="138" stroke="#334155" strokeWidth="1"/>
  <path d="M493.5,128 L497,132 L500.5,128" fill="none" stroke="#94a3b8" strokeWidth="1.3"/>
  <rect x="516" y="118" width="119" height="24" rx="6" fill="transparent" stroke="#334155" strokeWidth="1"/>
  <circle cx="527" cy="130" r="3.5" fill="#4a9eff"/>
  <text x="536" y="133.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Processing</text>
  <text x="607" y="133.5" fill="#e2e8f0" fontSize="9.5" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">46</text>
  <line x1="613" y1="122" x2="613" y2="138" stroke="#334155" strokeWidth="1"/>
  <path d="M620.5,128 L624,132 L627.5,128" fill="none" stroke="#94a3b8" strokeWidth="1.3"/>
  <rect x="643" y="118" width="114" height="24" rx="6" fill="transparent" stroke="#334155" strokeWidth="1"/>
  <circle cx="654" cy="130" r="3.5" fill="#4ade80"/>
  <text x="663" y="133.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Completed</text>
  <text x="729" y="133.5" fill="#e2e8f0" fontSize="9.5" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">96</text>
  <line x1="735" y1="122" x2="735" y2="138" stroke="#334155" strokeWidth="1"/>
  <path d="M742.5,128 L746,132 L749.5,128" fill="none" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="771" y="133.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Show all</text>
  <rect x="240" y="152" width="840" height="26" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="169" fill="#cbd5e1" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">›  Advanced filters (1)</text>
  <rect x="240" y="192" width="190" height="204" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <rect x="248" y="200" width="174" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="258" y="215" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">All</text>
  <text x="414" y="215" fill="#94a3b8" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">168</text>
  <text x="254" y="240" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SALES</text>
  <text x="254" y="258" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Stores</text>
  <text x="414" y="258" fill="#94a3b8" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">74 · 3 gaps</text>
  <text x="254" y="280" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Central</text>
  <text x="414" y="280" fill="#94a3b8" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">52</text>
  <text x="254" y="302" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Export</text>
  <text x="414" y="302" fill="#94a3b8" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">18</text>
  <text x="254" y="330" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PURCHASES</text>
  <text x="254" y="348" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Suppliers</text>
  <text x="414" y="348" fill="#94a3b8" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">20</text>
  <text x="254" y="370" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Services</text>
  <text x="414" y="370" fill="#94a3b8" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">4</text>
  <rect x="442" y="192" width="638" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="452" y="209.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DOC</text>
  <text x="522" y="209.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TYPE</text>
  <text x="652" y="209.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CUSTOMER</text>
  <text x="822" y="209.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">STATUS</text>
  <text x="942" y="209.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">UPDATED</text>
  <rect x="442" y="224" width="638" height="30" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="452" y="242.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">8001</text>
  <text x="522" y="242.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">RI · Invoice</text>
  <text x="652" y="242.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">ACME</text>
  <rect x="822" y="231.0" width="65" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="854.5" y="242.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">To correct</text>
  <text x="942" y="242.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Today</text>
  <rect x="442" y="258" width="638" height="30" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="452" y="276.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">8002</text>
  <text x="522" y="276.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">RM · Credit note</text>
  <text x="652" y="276.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Beta SARL</text>
  <rect x="822" y="265.0" width="65" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="854.5" y="276.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">To correct</text>
  <text x="942" y="276.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Yesterday</text>
  <rect x="442" y="292" width="638" height="30" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="452" y="310.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">8005</text>
  <text x="522" y="310.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">RI · Invoice</text>
  <text x="652" y="310.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">ACME</text>
  <rect x="822" y="299.0" width="65" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="854.5" y="310.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">To correct</text>
  <text x="942" y="310.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">28/11/2026</text>
  <rect x="442" y="326" width="638" height="30" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="452" y="344.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">8011</text>
  <text x="522" y="344.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">RI · Invoice</text>
  <text x="652" y="344.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Beta SARL</text>
  <rect x="822" y="333.0" width="65" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="854.5" y="344.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">To correct</text>
  <text x="942" y="344.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">27/11/2026</text>
  <text x="652" y="250" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">00001</text>
  <text x="652" y="284" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">00001</text>
  <text x="452" y="374" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">4 rows · 38 ms</text>
  <rect x="20" y="70" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="85" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Period at the top</text>
  <text x="30" y="98" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">one picker, its date chosen</text>
  <line x1="200" y1="87.0" x2="240" y2="93" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cabv-arrow)"/>
  <rect x="20" y="122" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="137" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Counted groups</text>
  <text x="30" y="150" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a click filters, the arrow ticks</text>
  <line x1="200" y1="139.0" x2="240" y2="130" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cabv-arrow)"/>
  <rect x="20" y="180" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="195" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Advanced filters</text>
  <text x="30" y="208" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the columns In the filters</text>
  <line x1="200" y1="197.0" x2="240" y2="165" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cabv-arrow)"/>
  <rect x="20" y="280" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="295" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">List beside the rows</text>
  <text x="30" y="308" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a value per line, its count</text>
  <line x1="200" y1="297.0" x2="240" y2="300" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cabv-arrow)"/>
  <rect x="1120" y="40" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="55" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Fixed list at the top</text>
  <text x="1130" y="68" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">seven values or fewer: segments</text>
  <line x1="1120" y1="57.0" x2="600" y2="82" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cabv-arrow)"/>
  <rect x="1120" y="96" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Choices at the top</text>
  <text x="1130" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a list, a yes / no box</text>
  <line x1="1120" y1="113.0" x2="870" y2="104" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cabv-arrow)"/>
  <rect x="1120" y="240" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="255" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Shown as: both</text>
  <text x="1130" y="268" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the code and its label, one column</text>
  <line x1="1120" y1="257.0" x2="562" y2="240" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cabv-arrow)"/>
  <rect x="1120" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Said under it</text>
  <text x="1130" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">another column, smaller</text>
  <line x1="1120" y1="317.0" x2="692" y2="258" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cabv-arrow)"/>
  <rect x="1120" y="360" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="375" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Colour of the value</text>
  <text x="1130" y="388" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">from the list or a column</text>
  <line x1="1120" y1="377.0" x2="882" y2="276" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cabv-arrow)"/>
</svg>

### The period at the top \{#period-at-the-top\}

**Period at the top** names the date columns the screen's period applies to. One period picker — presets and calendar — is then shown above the filters instead of one period per column in the panel; with several columns, the picker also offers the date the period is on (the document date, the date of the last change…), the first column named being the default. Each column named must be a date column with a filter; it leaves the filter panel, and the period the screen opens on is its own **Period shown at first**. A date column whose **Filter** is *At the top* joins the same picker.

On a screen that loads by itself (**Load on opening**), picking a period or the date it is on reads the list again at once — no click on **Run**.

### Choices at the top \{#choices-at-the-top\}

**Choices at the top** names what sits on the period's line, in this order: parameters of the read query or endpoint (a direction, a yes / no choice) and filter columns. The filter columns whose **Filter** is *At the top* follow them.

| What is shown | Drawn as |
|---|---|
| A parameter named like a dictionary item | What the item says, in the reader's language: its label, and a yes / no box for *A yes / no box*, a dropdown of its values for *A fixed list of values*, a searchable list of its values with their labels for *A list read from a table*. |
| Another parameter | Its ordinary input field. |
| A filter column whose list is fixed, with seven values or fewer | A row of segments — *All*, then each value by its label: one click filters on it. |
| Any other filter column | Its filter field, with its operator. |

On a screen that loads by itself, a choice made there reads the list again at once.

### Counted groups \{#counted-groups\}

**Counted groups** shows the values of one filter column gathered in a few groups, each a chip with its count — statuses as *To correct 26 · Processing 46 · Completed 96*. A click on a chip filters the list on the group's values; its arrow opens them, each with its count and a box to tick, and **Show all** clears the choice. The values ticked are sent together to the filter column, separated by commas.

| Field | Notes |
|---|---|
| **Column filtered** | The filter column the ticked values go to. It leaves the filter panel. |
| **Groups and counts** | A read query — or an endpoint that answers rows — giving one row per value, in the order of the chips: `GROUP` (the group's id), `GROUP_LABEL`, `TONE` (the chip's colour: `neutral`, `blue`, `green`, `red`, `orange`, `purple`, `yellow`), `VALUE`, `LABEL`, `COUNT`. |
| **Application of the query** | The application holding that query; blank for the screen's own. |

The counts are read with the screen's own period, choices and filters — except the column filtered — so a count says how many rows a tick would list. On a screen that reads an endpoint, a period the endpoint takes as parameters is left to its server.

### A list beside the rows \{#side\}

**List beside the rows** shows the values of one filter column in groups to the left of the list, each value a line with its label, its count and a short note (*74 · 3 gaps*): a click lists the rows holding that value, **All** lists them all — a reference read by subject. Its fields are those of the counted groups; its query answers the same columns, without `TONE`, plus `NOTE` said beside the count. On a column holding several values (**Several values as tags**), a row is counted under each of them.

### Links that open the screen \{#links\}

A link that opens a screen (`/screen/<app>/<screen>?…`) may give it values:

| In the link | Effect |
|---|---|
| A filter column, `STATUS=ERROR` | The filter, set to that value. A date on a date column opens that one day. |
| `<COLUMN>_from` / `<COLUMN>_to` | A period on that date column (either bound alone is a period too). |
| `<COLUMN>_month=2026-04` | That whole month — what a chart's bar per month hands over. |
| A parameter of the read | That parameter, filled. |

On a screen with a period at the top, the link's period replaces the reader's own, and a link without a period shows every date. A link that gives values runs the screen at once, even when it waits for **Run** (no **Load on opening**); opened without values, such a screen still waits.

---

## Order of columns

The order of the column list = the display order in the grid. Columns the read query returns but that aren't listed here keep their discovery order and follow the hinted ones.

To reorder:

| Goal | Action |
|---|---|
| Move a column up / down. | Drag its row in the list (the drag handle is the left edge of the row). |
| Hide a column entirely. | Tick **Hidden**. The operator can still un-hide it from the grid's *Columns* menu. |
| Keep a column out of the grid, edited in the form. | Tick **In the form only**. |
| Drop a column from both grid and dialog. | Remove it from the list (✕) AND make sure it's not on any dialog tab's fields. (Or alter the read query to not return it.) |

---

## Common pitfalls

| Mistake | Symptom | Fix |
|---|---|---|
| **Dictionary item** `USR_ID` but no dictionary entry named `USR_ID`. | Label and format fall back to the column name verbatim. | Add the dictionary entry, or set **Label** and **Format** on the column. |
| *A list read from a table* but **List from a table** blank. | The dropdown is empty. | Pick a list, or make one with **New list from a table…**. |
| **Narrowed by** set but **Filter** is *No filter*. | The cascade does nothing — the source filter never fires. | Set **Filter** to *In the filters* or *At the top* AND set **Narrowed by**. |
| **Counted groups** or **List beside the rows** on a column whose **Filter** is *No filter*. | No chips, no list beside the rows. | Give the column a filter: the groups need a filter column to send their values to. |
| **Period at the top** names a column that is not a date column with a filter. | No period picker above the list. | Name date columns whose **Filter** is set. |
| **Required** on a column the read query doesn't return. | The dialog saves with NULL; if the DB has a NOT NULL constraint, the write fails. | Add the column to the read query, or untick **Required**. |
| **Key** on a non-unique column. | Excel import treats duplicate values as updates of the same row. | Verify the key columns genuinely identify a row uniquely. |
| **Format** *currency* but the value is in cents (integer). | The grid renders `1,234.00` for `123456`. | Format expects the value in the unit you want displayed — divide by 100 in the query, or use a Python step before display. |

---

## What's next

- [Dialog builder](./dialog-builder.md) — fields you've configured here become drag-droppable cards on the canvas.
- [Conditional fields](./conditional-fields.md) — make a column appear / be required / be locked only under specific form conditions.
- [Concepts → Dictionary](../../dictionary.md) — the shared vocabulary that columns inherit from.
