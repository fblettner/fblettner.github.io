---
title: NomaUBL in Liberty
description: "The NomaUBL application of Liberty: what it is, what Liberty adds to NomaUBL (invoicing into the ERP, which only Liberty offers — reference data synced from JD Edwards, invoice templates, customer and supplier invoices entered in JD Edwards or another ERP —, setup editors rebuilt — Document editor, XSL editor, PDF to XML, PDF templates —, a Data Explorer crossing the invoices with the source application's data, standard for JD Edwards, dashboards, an invoice window, an assistant that knows e-invoicing, every call made as the signed-in user, Liberty's users given their NomaUBL accounts, nomaflow jobs), the NomaUBL release it needs, and the map from each Liberty menu entry to the NomaUBL page that documents the function."
keywords: [NomaUBL, Liberty, Liberty Next, e-invoicing, invoicing into the ERP, ERP integration, facturation électronique, NomaUBL application, menu map, dashboards, Data Explorer, nomaflow, JD Edwards, SAP, NetSuite, custom ERP]
---

# NomaUBL in Liberty

**NomaUBL** also runs as an application of **Liberty**: the same e-invoicing, opened from the Liberty application switcher (group *E-invoicing*), next to the other applications of the installation. Liberty draws the screens; **NomaUBL keeps its API, its data, its settings and its processing logic**. Every invoice read, every resend, every setting saved goes through NomaUBL's own API, as the signed-in user and with his NomaUBL rights, so what NomaUBL does — validation, platform exchanges, numbering, notifications — is exactly what it does on its own screens, whatever the source system (JD Edwards, SAP, NetSuite or a custom ERP).

This section describes **only what Liberty adds or does differently**. For the functions themselves, each page links to the NomaUBL page that documents them. The biggest gains open the list of [what Liberty brings](#what-liberty-brings): [invoicing into the ERP](#erp-invoicing) — which only Liberty offers —, [setup editors rebuilt](#editors) and [the invoices crossed with the source application's data](#source-data).

---

## At a glance

<svg viewBox="0 0 1200 410" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nlo-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nlo-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nlo-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nlo-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="372" rx="14" fill="url(#nlo-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">NomaUBL in Liberty</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Liberty draws the screens; NomaUBL keeps the data, the settings and the processing.</text>
  <rect x="240" y="84" width="170" height="26" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="325.0" y="101" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Daily</text>
  <rect x="240" y="117" width="170" height="26" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="325.0" y="134" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Reference data</text>
  <rect x="240" y="150" width="170" height="26" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="325.0" y="167" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Sync</text>
  <rect x="240" y="183" width="170" height="26" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="325.0" y="200" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Processing</text>
  <rect x="240" y="216" width="170" height="26" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="325.0" y="233" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">IT</text>
  <rect x="240" y="249" width="170" height="26" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="325.0" y="266" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Reports</text>
  <rect x="240" y="282" width="170" height="26" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="325.0" y="299" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Documentation</text>
  <rect x="240" y="315" width="170" height="26" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="325.0" y="332" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Setup</text>
  <rect x="480" y="140" width="190" height="52" rx="8" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="575.0" y="163.0" fill="#4a9eff" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">nomaubl connector</text>
  <text x="575.0" y="178.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">its account · names the user</text>
  <rect x="480" y="262" width="190" height="52" rx="8" fill="rgba(168,85,247,0.10)" stroke="rgba(168,85,247,0.50)" strokeWidth="1.2"/>
  <text x="575.0" y="285.0" fill="#c084fc" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">pool nomaubl_db</text>
  <text x="575.0" y="300.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Data Explorer · invoicing tables</text>
  <rect x="740" y="104" width="220" height="46" rx="8" fill="rgba(50,215,75,0.10)" stroke="rgba(50,215,75,0.50)" strokeWidth="1.2"/>
  <text x="850.0" y="124.0" fill="#4ade80" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">NomaUBL · prod</text>
  <text x="850.0" y="139.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">API · settings · processing</text>
  <rect x="740" y="164" width="220" height="46" rx="8" fill="rgba(50,215,75,0.10)" stroke="rgba(50,215,75,0.50)" strokeWidth="1.2"/>
  <text x="850.0" y="184.0" fill="#4ade80" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">NomaUBL · test</text>
  <text x="850.0" y="199.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">one server pool each</text>
  <rect x="740" y="262" width="220" height="52" rx="8" fill="rgba(255,159,10,0.10)" stroke="rgba(255,159,10,0.50)" strokeWidth="1.2"/>
  <text x="850.0" y="285.0" fill="#fb923c" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">NomaUBL's tables</text>
  <text x="850.0" y="300.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">+ JD Edwards F0101 · F03B11 · F0411</text>
  <line x1="410" y1="196" x2="478" y2="166" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nlo-flow)"/>
  <line x1="410" y1="97" x2="478" y2="160" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nlo-flow)"/>
  <line x1="410" y1="97" x2="478" y2="284" stroke="#64748b" strokeWidth="1.4" strokeDasharray="4 3" markerEnd="url(#nlo-flow)"/>
  <line x1="670" y1="160" x2="738" y2="128" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nlo-flow)"/>
  <line x1="670" y1="172" x2="738" y2="186" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nlo-flow)"/>
  <line x1="670" y1="288" x2="738" y2="288" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nlo-flow)"/>
  <line x1="240" y1="344" x2="960" y2="344" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="368" fill="#94a3b8" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Liberty adds</text>
  <rect x="320" y="357" width="41" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="340.5" y="369.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">roles</text>
  <rect x="367" y="357" width="127" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="430.5" y="369.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">each user's own account</text>
  <rect x="500" y="357" width="79" height="18" rx="9.0" fill="rgba(168,85,247,0.18)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="539.5" y="369.2" fill="#c084fc" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">nomaflow jobs</text>
  <rect x="585" y="357" width="79" height="18" rx="9.0" fill="rgba(168,85,247,0.18)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="624.5" y="369.2" fill="#c084fc" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Data Explorer</text>
  <rect x="670" y="357" width="60" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="700.0" y="369.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">assistant</text>
  <rect x="736" y="357" width="103" height="18" rx="9.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="787.5" y="369.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">environment picker</text>
  <rect x="845" y="357" width="79" height="18" rx="9.0" fill="rgba(168,85,247,0.18)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="884.5" y="369.2" fill="#c084fc" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">ERP invoicing</text>
  <rect x="20" y="84" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="99" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The application's menu</text>
  <text x="30" y="112" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">NomaUBL's groups, Reference data</text>
  <line x1="200" y1="101.0" x2="240" y2="99" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlo-arrow)"/>
  <rect x="20" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Liberty adds</text>
  <text x="30" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">around NomaUBL</text>
  <line x1="200" y1="317.0" x2="240" y2="362" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlo-arrow)"/>
  <rect x="1000" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Settings in NomaUBL</text>
  <text x="1010" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">edited from Liberty</text>
  <line x1="1000" y1="97.0" x2="962" y2="120" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlo-arrow)"/>
  <rect x="1000" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Every call</text>
  <text x="1010" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">through NomaUBL's API</text>
  <line x1="1000" y1="157.0" x2="672" y2="157" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlo-arrow)"/>
  <rect x="1000" y="196" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">One environment picked</text>
  <text x="1010" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">by each user</text>
  <line x1="1000" y1="213.0" x2="962" y2="192" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlo-arrow)"/>
  <rect x="1000" y="280" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="295" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Data Explorer</text>
  <text x="1010" y="308" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">reads the tables in place</text>
  <line x1="1000" y1="297.0" x2="962" y2="290" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlo-arrow)"/>
</svg>

---

## What Liberty brings \{#what-liberty-brings\}

Three gains stand out: **invoicing into the ERP**, which only Liberty offers, **setup editors rebuilt** for the people who configure NomaUBL, and a **Data Explorer that crosses the invoices with the data of the source application**. The rest follows by what it serves: working on invoices, asking the assistant, being told, running several NomaUBL, automating, adapting and controlling.

### Invoicing into the ERP — Liberty only \{#erp-invoicing\}

With Liberty, invoices are **made and entered in the ERP**, not only sent to the platform: a customer invoice goes into the receivables, a supplier invoice into the payables as a voucher, under the same number in NomaUBL and in the ERP. **This exists only in Liberty**: NomaUBL's own screens do not have it, and NomaUBL keeps the UBL, its validation and the platform, as for any invoice.

<svg viewBox="0 0 1200 268" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="loinv-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="loinv-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="loinv-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="loinv-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="234" rx="14" fill="url(#loinv-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Invoicing into the ERP</text>
  <rect x="852" y="34" width="108" height="18" rx="9.0" fill="rgba(168,85,247,0.18)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="906.0" y="46.2" fill="#c084fc" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Liberty only</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">An invoice made in Liberty, sent to the platform by NomaUBL and entered in the ERP</text>
  <rect x="240" y="88" width="150" height="52" rx="8" fill="rgba(255,159,10,0.10)" stroke="rgba(255,159,10,0.50)" strokeWidth="1.2"/>
  <text x="315.0" y="111.0" fill="#fb923c" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Reference data</text>
  <text x="315.0" y="126.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">items · address book</text>
  <rect x="240" y="158" width="150" height="52" rx="8" fill="rgba(255,159,10,0.10)" stroke="rgba(255,159,10,0.50)" strokeWidth="1.2"/>
  <text x="315.0" y="181.0" fill="#fb923c" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Invoice templates</text>
  <text x="315.0" y="196.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">customer · supplier</text>
  <rect x="450" y="122" width="160" height="56" rx="8" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="530.0" y="147.0" fill="#4a9eff" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Invoice editor</text>
  <text x="530.0" y="162.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">lines, accounts, tax codes</text>
  <rect x="670" y="88" width="150" height="52" rx="8" fill="rgba(50,215,75,0.10)" stroke="rgba(50,215,75,0.50)" strokeWidth="1.2"/>
  <text x="745.0" y="111.0" fill="#4ade80" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">NomaUBL</text>
  <text x="745.0" y="126.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">UBL · platform</text>
  <rect x="670" y="158" width="150" height="52" rx="8" fill="rgba(168,85,247,0.10)" stroke="rgba(168,85,247,0.50)" strokeWidth="1.2"/>
  <text x="745.0" y="181.0" fill="#c084fc" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">ERP integrations</text>
  <text x="745.0" y="196.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Services · checks</text>
  <rect x="860" y="158" width="100" height="52" rx="8" fill="rgba(50,215,75,0.10)" stroke="rgba(50,215,75,0.50)" strokeWidth="1.2"/>
  <text x="910.0" y="181.0" fill="#4ade80" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">The ERP</text>
  <text x="910.0" y="196.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">JD Edwards…</text>
  <rect x="860" y="88" width="100" height="52" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="910.0" y="111.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">The platform</text>
  <text x="910.0" y="126.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">PA</text>
  <line x1="390" y1="114" x2="448" y2="140" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#loinv-flow)"/>
  <line x1="390" y1="184" x2="448" y2="160" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#loinv-flow)"/>
  <line x1="610" y1="140" x2="668" y2="114" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#loinv-flow)"/>
  <line x1="610" y1="160" x2="668" y2="184" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#loinv-flow)"/>
  <line x1="820" y1="114" x2="858" y2="114" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#loinv-flow)"/>
  <line x1="820" y1="184" x2="858" y2="184" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#loinv-flow)"/>
  <text x="240" y="238" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Every send in IT → Diagnostics → Integration log · a refused invoice sent again, never twice</text>
  <rect x="20" y="96" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Synced from JD Edwards</text>
  <text x="30" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">or typed by hand</text>
  <line x1="200" y1="113.0" x2="240" y2="114" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#loinv-arrow)"/>
  <rect x="20" y="172" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="187" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Started from a template</text>
  <text x="30" y="200" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">customer or supplier invoice</text>
  <line x1="200" y1="189.0" x2="240" y2="184" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#loinv-arrow)"/>
  <rect x="1000" y="96" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">NomaUBL as always</text>
  <text x="1010" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">validation · platform · statuses</text>
  <line x1="1000" y1="113.0" x2="960" y2="114" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#loinv-arrow)"/>
  <rect x="1000" y="172" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="187" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Entered in the ERP</text>
  <text x="1010" y="200" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">its number given by the ERP</text>
  <line x1="1000" y1="189.0" x2="960" y2="184" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#loinv-arrow)"/>
</svg>

| What | In Liberty |
|---|---|
| **[Reference data](./reference-data.md)** | A menu of its own: items, the address book (customers and suppliers), business units, accounts and tax codes — copied from JD Edwards by a nomaflow job, or typed by hand. |
| **[Invoices started from a template](./invoicing.md#templates)** | *New invoice* starts blank or from a template — *Customer invoice*, *Supplier invoice*, or one's own —; a line starts with its item, the customer comes from the address book, the company and the document type from lists. |
| **[ERP invoices](./invoicing.md#erp-lines)** | Each line carries the ERP's tax code and G/L account, the invoice its business unit and revenue account: the UBL and the ERP always agree. |
| **[Supplier invoices by hand](./invoicing.md#supplier-invoices)** | A paper or e-mailed supplier invoice entered in the editor, kept as received in NomaUBL and entered as a voucher in the ERP. |
| **[One number in both systems](./invoicing.md#erp-number)** | The ERP's next number taken when the invoice is saved, never before: no hole in the series. |
| **[ERP integrations](./erp-integrations.md)** | The invoice entered in the ERP by a Service — JD Edwards' receivables and payables delivered, another ERP without code —, checked before the ERP is called, sent again once corrected but never twice, every send in the [Integration log](./erp-integrations.md#log). |

### Setup editors rebuilt \{#editors\}

The editors write exactly what NomaUBL's own pages write — the same API, the same files —, but each one is redrawn around the task, with the sample, the PDF or the result in view while the setting is made.

| Editor | What changes in Liberty |
|---|---|
| **[Document editor](./setup-editors.md#document-editor)** | The documents as a list (what each reads, its direction, mapping, burst key and what it adds), then NomaUBL's seven steps as a strip, each saying what it holds. **Identification as one table** — one line per field, read from the document or fixed, the PDF rule that feeds it, a sample's elements picked with a click. **Rules as decision tables**, in the order NomaUBL tries them, dragged to reorder, **tried on a sample** that marks the rule that wins. A **Dry run** of the enrichment on a sample with the live connectors; **Suggest** / **Test** for the UBL ID pattern. |
| **[XSL editor](./setup-editors.md#xsl-editor)** | Three stages — **Edit**, **Validate**, **Result**. Each field shows what its path reads on the sample; a click in the sample's tree writes the path. **ƒx** opens a value part by part; repeating values are edited as cards. The **rule set** says how many required fields are mapped and filters the missing ones. **Map with AI** proposes the paths from the sample. A sample from four sources — a file, NomaUBL's server, a PDF read with its document's rules, a connector's answer —, checked **invoice by invoice** with the document's pre-transform. **Result** shows the UBL as an invoice, its business terms beside it. |
| **[PDF to XML](./setup-editors.md#pdf-to-xml)** | Set up in stages, one setting at a time: pick *Table header*, *End of the lines*, *Rows to ignore*… and click the rows on the PDF — no regular expression typed. Every row shows what the settings make of it, in colour, tried at once; **Result** checks each invoice's lines against its total. |
| **[PDF templates](./setup-editors.md#pdf-templates)** | Liberty's document designer: **the real PDF in the middle** — the sample invoice, a real invoice or a UBL of one's own —, a section picked by a click on it, its options beside. Blocks edited as they print, in plain words or from NomaUBL's ready-made blocks, dragged into place; the **printed texts** in English and French in their own tab. |
| **[UBL defaults](./setup-editors.md#ubl-defaults)** | The thirteen sections side by side, rules as a decision table, a document's override marked against the shared value — and, **before the save**, what NomaUBL would drop or refuse listed, the sections concerned in red. |

The views below show each editor as it looks in Liberty, with what it brings called out.

#### The Document editor \{#view-document-editor\}

*The Document editor on its Identification step — one line per field, read from the document, fixed or none, the PDF rule that feeds it, and a sample beside the table whose elements are picked with a click.*

<svg viewBox="0 0 1320 624" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="ldi-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="ldi-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="ldi-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="ldi-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="16" width="880" height="590" rx="14" fill="url(#ldi-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <rect x="240" y="176" width="840" height="418" rx="10" fill="rgba(255,255,255,0.015)" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Document editor</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">How each kind of document is read and turned into a UBL.</text>
  <rect x="969" y="30" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="999.5" y="44.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Discard</text>
  <rect x="1036" y="30" width="44" height="22" rx="5" fill="url(#ldi-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1058.0" y="44.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save</text>
  <rect x="240" y="80" width="76" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="278.0" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">← Settings</text>
  <text x="328" y="95" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Document templates  ›  </text>
  <text x="456.8" y="95" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">invoices</text>
  <rect x="914" y="80" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="941.5" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Export</text>
  <rect x="975" y="80" width="44" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="997.0" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Copy</text>
  <rect x="1025" y="80" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1052.5" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Remove</text>
  <rect x="240.0" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="249.0" y="129" fill="#4a9eff" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SOURCE</text>
  <text x="249.0" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">XML spool → XSL → U…</text>
  <text x="249.0" y="154" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">13 fields</text>
  <line x1="354.1428571428571" y1="137" x2="360.1428571428571" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="361.1428571428571" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(168,85,247,0.12)" stroke="#c084fc" strokeWidth="1.3"/>
  <text x="370.1428571428571" y="129" fill="#c084fc" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">IDENTIFICATION</text>
  <text x="370.1428571428571" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">10 of 12 set</text>
  <line x1="475.2857142857142" y1="137" x2="481.2857142857142" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="482.2857142857143" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="491.2857142857143" y="129" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ENRICHMENT</text>
  <text x="491.2857142857143" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">1 enrichment rule(s)</text>
  <line x1="596.4285714285714" y1="137" x2="602.4285714285714" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="603.4285714285714" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="612.4285714285714" y="129" fill="#fb923c" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RULES</text>
  <text x="612.4285714285714" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">3 rule(s) · 1 proce…</text>
  <line x1="717.5714285714286" y1="137" x2="723.5714285714286" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="724.5714285714286" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="733.5714285714286" y="129" fill="#4a9eff" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">UBL</text>
  <text x="733.5714285714286" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">invoices.xsl</text>
  <text x="733.5714285714286" y="154" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">11 fields</text>
  <line x1="838.7142857142857" y1="137" x2="844.7142857142857" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="845.7142857142857" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="854.7142857142857" y="129" fill="#c084fc" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">OUTPUT</text>
  <text x="854.7142857142857" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">readable PDF</text>
  <text x="854.7142857142857" y="154" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">8 fields</text>
  <line x1="959.8571428571428" y1="137" x2="965.8571428571428" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="966.8571428571429" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="975.8571428571429" y="129" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ADVANCED</text>
  <text x="975.8571428571429" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">2</text>
  <text x="254" y="198" fill="#e2e8f0" fontSize="10.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">IDENTIFICATION</text>
  <text x="370" y="198" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">pick an element in a field's list, or click the field's line then an element of the sample</text>
  <rect x="936" y="186" width="130" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1001.0" y="200.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">⇄ Set it up from a PDF</text>
  <text x="254" y="240" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">FIELD</text>
  <text x="366" y="240" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">READ FROM</text>
  <text x="554" y="240" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">ELEMENT OR VALUE</text>
  <text x="712" y="235" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">RULE READING IT</text>
  <text x="712" y="245" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">FROM THE PDF</text>
  <line x1="248" y1="252" x2="846" y2="252" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="271" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Activity</text>
  <text x="254" y="283" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">activite</text>
  <rect x="366" y="262" width="178" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="410.0" y="275.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">From the document</text>
  <rect x="455" y="263" width="59" height="18" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="484.5" y="275.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Fixed value</text>
  <line x1="515" y1="266" x2="515" y2="278" stroke="#334155" strokeWidth="1"/>
  <text x="529.5" y="275.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">None</text>
  <rect x="554" y="262" width="148" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="562" y="275.5" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">STORES</text>
  <text x="554" y="292" fill="#4a9eff" fontSize="8" fontFamily="system-ui, sans-serif">3 rule(s) decide it ›</text>
  <line x1="248" y1="296" x2="846" y2="296" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="311" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Type</text>
  <text x="254" y="323" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">typePiece</text>
  <rect x="366" y="302" width="178" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="410.0" y="315.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">From the document</text>
  <rect x="455" y="303" width="59" height="18" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="484.5" y="315.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Fixed value</text>
  <line x1="515" y1="306" x2="515" y2="318" stroke="#334155" strokeWidth="1"/>
  <text x="529.5" y="315.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">None</text>
  <rect x="554" y="302" width="148" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="562" y="315.5" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">INV</text>
  <text x="554" y="332" fill="#4a9eff" fontSize="8" fontFamily="system-ui, sans-serif">3 rule(s) decide it ›</text>
  <line x1="248" y1="336" x2="846" y2="336" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="351" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Document ID</text>
  <text x="254" y="363" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">docID</text>
  <rect x="366" y="342" width="178" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="367" y="343" width="86" height="18" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="410.0" y="355.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">From the document</text>
  <line x1="454" y1="346" x2="454" y2="358" stroke="#334155" strokeWidth="1"/>
  <text x="484.5" y="355.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Fixed value</text>
  <line x1="515" y1="346" x2="515" y2="358" stroke="#334155" strokeWidth="1"/>
  <text x="529.5" y="355.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">None</text>
  <rect x="554" y="342" width="148" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="563" y="355.2" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Number — 10452</text>
  <text x="690" y="355.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <text x="554" y="373" fill="#4ade80" fontSize="8" fontFamily="ui-monospace, monospace">= 10452</text>
  <rect x="554" y="377" width="152" height="16" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="630.0" y="388.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">+ a value when it gives nothing</text>
  <text x="712" y="355.5" fill="#94a3b8" fontSize="7.5" fontFamily="ui-monospace, monospace">rule: Invoice N° (\d+)</text>
  <line x1="248" y1="396" x2="846" y2="396" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="411" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Document Type (JDE)</text>
  <text x="254" y="423" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">typeJDE</text>
  <rect x="366" y="402" width="178" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="367" y="403" width="86" height="18" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="410.0" y="415.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">From the document</text>
  <line x1="454" y1="406" x2="454" y2="418" stroke="#334155" strokeWidth="1"/>
  <text x="484.5" y="415.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Fixed value</text>
  <line x1="515" y1="406" x2="515" y2="418" stroke="#334155" strokeWidth="1"/>
  <text x="529.5" y="415.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">None</text>
  <rect x="554" y="402" width="148" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="563" y="415.2" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">DocType — RI</text>
  <text x="690" y="415.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <text x="554" y="433" fill="#4ade80" fontSize="8" fontFamily="ui-monospace, monospace">= RI</text>
  <text x="712" y="415.5" fill="#94a3b8" fontSize="7.5" fontFamily="ui-monospace, monospace">rule: Type ([A-Z]+)</text>
  <line x1="248" y1="440" x2="846" y2="440" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="455" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Company (JDE)</text>
  <text x="254" y="467" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">societeJDE</text>
  <rect x="366" y="446" width="178" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="367" y="447" width="86" height="18" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="410.0" y="459.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">From the document</text>
  <line x1="454" y1="450" x2="454" y2="462" stroke="#334155" strokeWidth="1"/>
  <text x="484.5" y="459.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Fixed value</text>
  <line x1="515" y1="450" x2="515" y2="462" stroke="#334155" strokeWidth="1"/>
  <text x="529.5" y="459.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">None</text>
  <rect x="554" y="446" width="148" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="563" y="459.2" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Company — 00001</text>
  <text x="690" y="459.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <text x="554" y="477" fill="#4ade80" fontSize="8" fontFamily="ui-monospace, monospace">= 00001</text>
  <text x="712" y="459.5" fill="#94a3b8" fontSize="7.5" fontFamily="ui-monospace, monospace">rule: Company (\d+)</text>
  <line x1="248" y1="484" x2="846" y2="484" stroke="#1f2937" strokeWidth="1"/>
  <rect x="248" y="484" width="598" height="44" rx="4" fill="rgba(74,158,255,0.10)" stroke="rgba(74,158,255,0.35)" strokeWidth="1"/>
  <rect x="248" y="484" width="3" height="44" fill="#4a9eff"/>
  <text x="254" y="499" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Customer Number</text>
  <text x="254" y="511" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">numClient</text>
  <rect x="366" y="490" width="178" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="367" y="491" width="86" height="18" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="410.0" y="503.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">From the document</text>
  <line x1="454" y1="494" x2="454" y2="506" stroke="#334155" strokeWidth="1"/>
  <text x="484.5" y="503.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Fixed value</text>
  <line x1="515" y1="494" x2="515" y2="506" stroke="#334155" strokeWidth="1"/>
  <text x="529.5" y="503.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">None</text>
  <rect x="554" y="490" width="148" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="563" y="503.2" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Customer — ACME</text>
  <text x="690" y="503.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <text x="554" y="521" fill="#4ade80" fontSize="8" fontFamily="ui-monospace, monospace">= ACME</text>
  <line x1="248" y1="528" x2="846" y2="528" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="543" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Amount</text>
  <text x="254" y="555" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">montant</text>
  <rect x="366" y="534" width="178" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="367" y="535" width="86" height="18" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="410.0" y="547.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">From the document</text>
  <line x1="454" y1="538" x2="454" y2="550" stroke="#334155" strokeWidth="1"/>
  <text x="484.5" y="547.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Fixed value</text>
  <line x1="515" y1="538" x2="515" y2="550" stroke="#334155" strokeWidth="1"/>
  <text x="529.5" y="547.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">None</text>
  <rect x="554" y="534" width="148" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="563" y="547.2" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Total — 1,440.00</text>
  <text x="690" y="547.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <text x="554" y="565" fill="#4ade80" fontSize="8" fontFamily="ui-monospace, monospace">= 1,440.00</text>
  <line x1="248" y1="572" x2="846" y2="572" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="588" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Document Date · Due Date · Routing Code · Office · Processing Type…</text>
  <rect x="858" y="216" width="208" height="310" rx="8" fill="#0d1220" stroke="#334155" strokeWidth="1"/>
  <text x="868" y="234" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">SAMPLE</text>
  <rect x="949" y="224" width="85" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="991.5" y="236.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Another sample ▾</text>
  <rect x="1038" y="224" width="18" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1047.0" y="236.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">✕</text>
  <text x="868" y="256" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">invoices_sample.xml</text>
  <rect x="866" y="264" width="192" height="22" rx="5" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.45)" strokeWidth="1"/>
  <text x="874" y="278.5" fill="#4a9eff" fontSize="8.5" fontFamily="system-ui, sans-serif">A click writes into Customer Number</text>
  <rect x="866" y="292" width="192" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="876" y="305.5" fill="#475569" fontSize="8.5" fontFamily="system-ui, sans-serif">Find an element…</text>
  <text x="870" y="330" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">Document</text>
  <text x="880" y="344" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">Number</text>
  <text x="917.62" y="344" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">10452</text>
  <text x="880" y="358" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">DocType</text>
  <text x="922.89" y="358" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">RI</text>
  <text x="880" y="372" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">Company</text>
  <text x="922.89" y="372" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">00001</text>
  <rect x="864" y="375" width="196" height="15" rx="3" fill="rgba(74,158,255,0.16)" stroke="rgba(74,158,255,0.0)" strokeWidth="0"/>
  <text x="880" y="386" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">Customer</text>
  <text x="928.16" y="386" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="880" y="400" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">Total</text>
  <text x="912.35" y="400" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">1,440.00</text>
  <text x="880" y="414" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">InvoiceDate</text>
  <text x="943.97" y="414" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">2026-11-30</text>
  <text x="880" y="428" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">DueDate</text>
  <text x="922.89" y="428" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">2026-12-30</text>
  <text x="880" y="442" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">Routing</text>
  <text x="922.89" y="442" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">B2B</text>
  <text x="880" y="456" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">Lines</text>
  <text x="890" y="470" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">Line</text>
  <text x="917.08" y="470" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">× 2</text>
  <text x="900" y="484" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">Item</text>
  <text x="927.08" y="484" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">A-100</text>
  <text x="900" y="498" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">Amount</text>
  <text x="937.62" y="498" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">600.00</text>
  <rect x="16" y="121" width="190" height="32" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="136" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">NomaUBL's steps as a strip</text>
  <text x="26" y="149" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">each one says what it holds</text>
  <line x1="206" y1="137.0" x2="240" y2="137" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldi-arrow)"/>
  <rect x="16" y="210" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="225" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">One line per field</text>
  <text x="26" y="238" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">read from the document, fixed,</text>
  <text x="26" y="250" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">or nothing</text>
  <line x1="206" y1="232.0" x2="368" y2="262" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldi-arrow)"/>
  <rect x="16" y="267" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="282" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Rules decide it</text>
  <text x="26" y="295" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the Rules step overrides the value;</text>
  <text x="26" y="307" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a click opens it</text>
  <line x1="206" y1="289.0" x2="551" y2="289" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldi-arrow)"/>
  <rect x="16" y="348" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="363" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">What the element gives</text>
  <text x="26" y="376" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the sample's value, read as</text>
  <text x="26" y="388" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">NomaUBL reads the field</text>
  <line x1="206" y1="370.0" x2="551" y2="370" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldi-arrow)"/>
  <rect x="1114" y="170" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Set it up from a PDF</text>
  <text x="1124" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">opens PDF to XML on this document;</text>
  <text x="1124" y="210" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">each line names the PDF rule</text>
  <line x1="1114" y1="192.0" x2="1066" y2="197" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldi-arrow)"/>
  <rect x="1114" y="360" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="375" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A sample beside the table</text>
  <text x="1124" y="388" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">click a field's line, then an</text>
  <text x="1124" y="400" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">element: its name is written</text>
  <line x1="1114" y1="382.0" x2="1066" y2="382" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldi-arrow)"/>
</svg>

*The Document editor on its Rules step — two decision tables in the order NomaUBL tries them, the conditions as chips, and a sample tried that marks the rule that wins.*

<svg viewBox="0 0 1320 686" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="ldr-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="ldr-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="ldr-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="ldr-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="16" width="880" height="592" rx="14" fill="url(#ldr-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Document editor</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">How each kind of document is read and turned into a UBL.</text>
  <rect x="969" y="30" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="999.5" y="44.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Discard</text>
  <rect x="1036" y="30" width="44" height="22" rx="5" fill="url(#ldr-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1058.0" y="44.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save</text>
  <rect x="240" y="80" width="76" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="278.0" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">← Settings</text>
  <text x="328" y="95" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Document templates  ›  </text>
  <text x="456.8" y="95" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">invoices</text>
  <rect x="914" y="80" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="941.5" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Export</text>
  <rect x="975" y="80" width="44" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="997.0" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Copy</text>
  <rect x="1025" y="80" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1052.5" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Remove</text>
  <rect x="240.0" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="249.0" y="129" fill="#4a9eff" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SOURCE</text>
  <text x="249.0" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">XML spool → XSL → U…</text>
  <text x="249.0" y="154" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">13 fields</text>
  <line x1="354.1428571428571" y1="137" x2="360.1428571428571" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="361.1428571428571" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="370.1428571428571" y="129" fill="#c084fc" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">IDENTIFICATION</text>
  <text x="370.1428571428571" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">10 of 12 set</text>
  <line x1="475.2857142857142" y1="137" x2="481.2857142857142" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="482.2857142857143" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="491.2857142857143" y="129" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ENRICHMENT</text>
  <text x="491.2857142857143" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">1 enrichment rule(s)</text>
  <line x1="596.4285714285714" y1="137" x2="602.4285714285714" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="603.4285714285714" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,159,10,0.10)" stroke="#fb923c" strokeWidth="1.3"/>
  <text x="612.4285714285714" y="129" fill="#fb923c" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RULES</text>
  <text x="612.4285714285714" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">3 rule(s) · 1 proce…</text>
  <line x1="717.5714285714286" y1="137" x2="723.5714285714286" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="724.5714285714286" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="733.5714285714286" y="129" fill="#4a9eff" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">UBL</text>
  <text x="733.5714285714286" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">invoices.xsl</text>
  <text x="733.5714285714286" y="154" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">11 fields</text>
  <line x1="838.7142857142857" y1="137" x2="844.7142857142857" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="845.7142857142857" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="854.7142857142857" y="129" fill="#c084fc" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">OUTPUT</text>
  <text x="854.7142857142857" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">readable PDF</text>
  <text x="854.7142857142857" y="154" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">8 fields</text>
  <line x1="959.8571428571428" y1="137" x2="965.8571428571428" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="966.8571428571429" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="975.8571428571429" y="129" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ADVANCED</text>
  <text x="975.8571428571429" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">2</text>
  <text x="254" y="197" fill="#4a9eff" fontSize="10" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">ACTIVITY AND TYPE</text>
  <text x="387.0" y="197" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">set by the first rule that matches; otherwise what Identification reads</text>
  <rect x="988" y="185" width="78" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1027.0" y="199.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Add a rule</text>
  <text x="254" y="226" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Try on a sample</text>
  <rect x="339.6" y="214" width="94" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="386.6" y="227.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Another sample ▾</text>
  <rect x="441.6" y="216" width="103" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="493.1" y="227.2" fill="#4ade80" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">invoices_sample.xml</text>
  <text x="254" y="252" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">gives</text>
  <rect x="289.2" y="241" width="197" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="387.7" y="252.2" fill="#4ade80" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Activity STORES · rule “Stores invoices”</text>
  <rect x="492.2" y="241" width="165" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="574.7" y="252.2" fill="#4ade80" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Type INV · rule “Stores invoices”</text>
  <rect x="240" y="266" width="840" height="22" rx="0" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="280.5" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">#</text>
  <text x="292" y="280.5" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">RULE</text>
  <text x="450" y="280.5" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">WHEN (ALL HOLD)</text>
  <text x="796" y="280.5" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">THEN</text>
  <text x="252" y="304" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">⠿</text>
  <text x="266" y="304" fill="#94a3b8" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">1</text>
  <text x="292" y="304" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Stores credit notes</text>
  <rect x="450" y="294" width="126.48000000000002" height="17" rx="8.5" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="458" y="306" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">JDE type</text>
  <text x="501.4" y="306" fill="#cbd5e1" fontSize="8" fontFamily="system-ui, sans-serif">in list</text>
  <text x="536.76" y="306" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="ui-monospace, monospace">RM, RC</text>
  <rect x="580.48" y="294" width="90.20000000000005" height="17" rx="8.5" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="588.48" y="306" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Company</text>
  <text x="627.08" y="306" fill="#cbd5e1" fontSize="8" fontFamily="system-ui, sans-serif">=</text>
  <text x="636.08" y="306" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="ui-monospace, monospace">00001</text>
  <text x="796" y="304" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Activity</text>
  <text x="837.84" y="304" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">STORES</text>
  <text x="796" y="316" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Type</text>
  <text x="819.92" y="316" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">CN</text>
  <text x="1030" y="304" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">✎</text>
  <text x="1050" y="304" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">✕</text>
  <line x1="240" y1="328" x2="1080" y2="328" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="328" width="840" height="40" rx="0" fill="rgba(50,215,75,0.09)" stroke="rgba(50,215,75,0.0)" strokeWidth="0"/>
  <rect x="240" y="328" width="3" height="40" fill="#4ade80"/>
  <text x="252" y="344" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">⠿</text>
  <text x="266" y="344" fill="#94a3b8" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">2</text>
  <text x="292" y="344" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Stores invoices</text>
  <rect x="292" y="351" width="96" height="15" rx="7.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="340.0" y="361.7" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">wins on the sample</text>
  <rect x="450" y="334" width="106.0" height="17" rx="8.5" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="458" y="346" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">JDE type</text>
  <text x="501.4" y="346" fill="#cbd5e1" fontSize="8" fontFamily="system-ui, sans-serif">in list</text>
  <text x="536.76" y="346" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="ui-monospace, monospace">RI</text>
  <rect x="560.0" y="334" width="90.20000000000005" height="17" rx="8.5" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="568.0" y="346" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Company</text>
  <text x="606.6" y="346" fill="#cbd5e1" fontSize="8" fontFamily="system-ui, sans-serif">=</text>
  <text x="615.6" y="346" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="ui-monospace, monospace">00001</text>
  <text x="796" y="344" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Activity</text>
  <text x="837.84" y="344" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">STORES</text>
  <text x="796" y="356" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Type</text>
  <text x="819.92" y="356" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">INV</text>
  <text x="1030" y="344" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">✎</text>
  <text x="1050" y="344" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">✕</text>
  <line x1="240" y1="368" x2="1080" y2="368" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="384" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">⠿</text>
  <text x="266" y="384" fill="#94a3b8" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">3</text>
  <text x="292" y="384" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Central</text>
  <rect x="450" y="374" width="90.20000000000005" height="17" rx="8.5" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="458" y="386" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Company</text>
  <text x="496.6" y="386" fill="#cbd5e1" fontSize="8" fontFamily="system-ui, sans-serif">=</text>
  <text x="505.6" y="386" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="ui-monospace, monospace">00002</text>
  <text x="796" y="384" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Activity</text>
  <text x="837.84" y="384" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">CENTRAL</text>
  <text x="796" y="396" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Type</text>
  <text x="819.92" y="396" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">INV</text>
  <text x="1030" y="384" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">✎</text>
  <text x="1050" y="384" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">✕</text>
  <line x1="240" y1="408" x2="1080" y2="408" stroke="#1f2937" strokeWidth="1"/>
  <text x="292" y="424" fill="#94a3b8" fontSize="9" fontStyle="italic" fontFamily="system-ui, sans-serif">otherwise</text>
  <text x="450" y="424" fill="#94a3b8" fontSize="9" fontStyle="italic" fontFamily="system-ui, sans-serif">no rule matches</text>
  <text x="796" y="424" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Activity</text>
  <text x="837.84" y="424" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">STORES (fixed)</text>
  <text x="796" y="436" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Type</text>
  <text x="819.92" y="436" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">INV (fixed)</text>
  <rect x="240" y="176" width="840" height="268" rx="10" fill="none" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="479" fill="#4a9eff" fontSize="10" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">PROCESSING</text>
  <text x="338.0" y="479" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">treat as another document type, or exclude — the first rule that matches</text>
  <rect x="988" y="467" width="78" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1027.0" y="481.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Add a rule</text>
  <rect x="240" y="492" width="840" height="22" rx="0" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="506.5" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">#</text>
  <text x="292" y="506.5" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">RULE</text>
  <text x="450" y="506.5" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">WHEN (ALL HOLD)</text>
  <text x="796" y="506.5" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">THEN</text>
  <text x="252" y="530" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">⠿</text>
  <text x="266" y="530" fill="#94a3b8" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">1</text>
  <text x="292" y="530" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Internal customers</text>
  <rect x="450" y="520" width="121.36000000000001" height="17" rx="8.5" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="458" y="532" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Customer</text>
  <text x="501.4" y="532" fill="#cbd5e1" fontSize="8" fontFamily="system-ui, sans-serif">in list</text>
  <text x="536.76" y="532" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="ui-monospace, monospace">99999</text>
  <text x="796" y="530" fill="#fb923c" fontSize="8.5" fontFamily="ui-monospace, monospace">Exclude (recorded only,</text>
  <text x="796" y="542" fill="#fb923c" fontSize="8.5" fontFamily="ui-monospace, monospace">never sent)</text>
  <text x="1030" y="530" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">✎</text>
  <text x="1050" y="530" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">✕</text>
  <line x1="240" y1="554" x2="1080" y2="554" stroke="#1f2937" strokeWidth="1"/>
  <text x="292" y="570" fill="#94a3b8" fontSize="9" fontStyle="italic" fontFamily="system-ui, sans-serif">otherwise</text>
  <text x="450" y="570" fill="#94a3b8" fontSize="9" fontStyle="italic" fontFamily="system-ui, sans-serif">no rule matches</text>
  <text x="796" y="570" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">→ Treat as the processing type</text>
  <text x="796" y="582" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">read (Routing)</text>
  <rect x="240" y="458" width="840" height="132" rx="10" fill="none" stroke="#1f2937" strokeWidth="1"/>
  <rect x="16" y="279" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="294" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Decision table</text>
  <text x="26" y="307" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">first match wins; a line is</text>
  <text x="26" y="319" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">dragged to change the order</text>
  <line x1="206" y1="301.0" x2="249" y2="301" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldr-arrow)"/>
  <rect x="16" y="342.5" width="190" height="32" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="357.5" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The winning rule marked</text>
  <text x="26" y="370.5" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the one that wins on the sample</text>
  <line x1="206" y1="358.5" x2="289" y2="358.5" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldr-arrow)"/>
  <rect x="16" y="454" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="469" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Processing</text>
  <text x="26" y="482" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">treat as another type, or exclude</text>
  <text x="26" y="494" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">(recorded only, never sent)</text>
  <line x1="206" y1="476.0" x2="240" y2="476" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldr-arrow)"/>
  <rect x="1114" y="214" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="229" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Try on a sample</text>
  <text x="1124" y="242" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">an XML, a server file or a PDF;</text>
  <text x="1124" y="254" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">NomaUBL tries the rules as edited</text>
  <line x1="1114" y1="236.0" x2="546.6" y2="224" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldr-arrow)"/>
  <rect x="1114" y="399" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="414" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Otherwise</text>
  <text x="1124" y="427" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">no rule matches: what</text>
  <text x="1124" y="439" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Identification reads</text>
  <line x1="1114" y1="421.0" x2="946" y2="421" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldr-arrow)"/>
  <rect x="640" y="624" width="220" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="650" y="639" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Conditions as chips</text>
  <text x="650" y="652" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a field, an operator, a value —</text>
  <text x="650" y="664" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">all must hold</text>
  <line x1="750.0" y1="624" x2="557.36" y2="537" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldr-arrow)"/>
</svg>

#### The XSL editor \{#view-xsl-editor\}

*The XSL editor on its Edit stage — the mapping's groups, each field with what its path reads on the sample, the sample's tree to pick a path, the rule set counter, ƒx and Map with AI.*

<svg viewBox="0 0 1320 670" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="lxe-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="lxe-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="lxe-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="lxe-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="16" width="880" height="584" rx="14" fill="url(#lxe-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">XSL editor</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">How a document's XML becomes a UBL invoice: each UBL field read from a path of the source.</text>
  <rect x="969" y="30" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="999.5" y="44.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Discard</text>
  <rect x="1036" y="30" width="44" height="22" rx="5" fill="url(#lxe-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1058.0" y="44.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save</text>
  <rect x="240" y="80" width="840" height="66" rx="10" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="103" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Mapping</text>
  <rect x="295.28" y="89" width="140" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="304.28" y="102.2" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">invoices.xsl</text>
  <text x="423.28" y="102.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <rect x="443.28" y="89" width="87" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="486.78" y="102.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">+ New transform</text>
  <text x="544.28" y="103" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Sample</text>
  <rect x="582.52" y="89" width="92" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="628.52" y="102.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Another sample ▾</text>
  <rect x="680.52" y="91" width="164" height="16" rx="4" fill="rgba(50,215,75,0.12)" stroke="rgba(50,215,75,0.45)" strokeWidth="1"/>
  <text x="688.52" y="102.5" fill="#4ade80" fontSize="8" fontWeight="700" fontFamily="ui-monospace, monospace">invoices_sample.xml · 67 paths</text>
  <rect x="850.52" y="89" width="20" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="860.52" y="102.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">✕</text>
  <text x="252" y="131" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Processed as</text>
  <rect x="320.48" y="117" width="180" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="329.48" y="130.2" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">invoices · no pre-transform</text>
  <text x="488.48" y="130.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <text x="514.48" y="131" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Rule set</text>
  <rect x="562.8000000000001" y="117" width="90" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="571.8000000000001" y="130.2" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">EN 16931</text>
  <text x="640.8000000000001" y="130.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <rect x="660.8000000000001" y="119" width="125" height="16" rx="4" fill="rgba(50,215,75,0.12)" stroke="rgba(50,215,75,0.45)" strokeWidth="1"/>
  <text x="668.8000000000001" y="130.5" fill="#4ade80" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Required 13 / 13 mapped</text>
  <rect x="987" y="117" width="81" height="20" rx="5" fill="rgba(168,85,247,0.14)" stroke="rgba(168,85,247,0.60)" strokeWidth="1"/>
  <text x="1027.5" y="130.5" fill="#c084fc" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✦ Map with AI</text>
  <rect x="240.0" y="158" width="270.6666666666667" height="42" rx="8" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1.3"/>
  <text x="250.0" y="172" fill="#4a9eff" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">EDIT</text>
  <text x="250.0" y="185" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Required 13 / 13 mapped</text>
  <line x1="512.6666666666667" y1="179" x2="522.6666666666667" y2="179" stroke="#475569" strokeWidth="1" markerEnd="url(#lxe-flow)"/>
  <rect x="524.6666666666667" y="158" width="270.6666666666667" height="42" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="534.6666666666667" y="172" fill="#fb923c" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">VALIDATE</text>
  <text x="534.6666666666667" y="185" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">not run yet</text>
  <text x="534.6666666666667" y="195" fill="#64748b" fontSize="7" fontFamily="system-ui, sans-serif">EN 16931</text>
  <line x1="797.3333333333335" y1="179" x2="807.3333333333335" y2="179" stroke="#475569" strokeWidth="1" markerEnd="url(#lxe-flow)"/>
  <rect x="809.3333333333334" y="158" width="270.6666666666667" height="42" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="819.3333333333334" y="172" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">RESULT</text>
  <text x="819.3333333333334" y="185" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="240" y="212" width="178" height="372" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="248" y="220" width="162" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="233.5" fill="#475569" fontSize="8" fontFamily="system-ui, sans-serif">Find a field, a BT, a path…</text>
  <rect x="246" y="248" width="166" height="32" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="261" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Document Root</text>
  <text x="254" y="273" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">1 of 1 mapped</text>
  <rect x="386" y="256" width="18" height="15" rx="7.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="395.0" y="266.7" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✓</text>
  <rect x="246" y="284" width="166" height="32" rx="6" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="254" y="297" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Invoice Header</text>
  <text x="254" y="309" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">12 of 20 mapped</text>
  <rect x="246" y="320" width="166" height="32" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="333" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Billing References</text>
  <text x="254" y="345" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">2 of 5 mapped</text>
  <rect x="246" y="356" width="166" height="32" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="369" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Seller / Supplier</text>
  <text x="254" y="381" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">12 of 17 mapped</text>
  <rect x="246" y="392" width="166" height="32" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="405" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Buyer / Customer</text>
  <text x="254" y="417" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">10 of 18 mapped</text>
  <rect x="246" y="428" width="166" height="32" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="441" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Delivery</text>
  <text x="254" y="453" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">6 of 11 mapped</text>
  <rect x="246" y="464" width="166" height="32" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="477" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Payment</text>
  <text x="254" y="489" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">4 of 6 mapped</text>
  <rect x="246" y="500" width="166" height="32" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="513" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Invoice Lines</text>
  <text x="254" y="525" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">9 of 14 mapped</text>
  <rect x="246" y="536" width="166" height="32" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="549" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">VAT Breakdown</text>
  <text x="254" y="561" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">5 of 5 mapped</text>
  <rect x="386" y="544" width="18" height="15" rx="7.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="395.0" y="554.7" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✓</text>
  <rect x="426" y="212" width="446" height="372" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="438" y="231" fill="#e2e8f0" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">INVOICE HEADER</text>
  <rect x="764" y="219" width="98" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="765" y="220" width="38" height="18" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="784.0" y="232.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Fields</text>
  <line x1="804" y1="223" x2="804" y2="235" stroke="#334155" strokeWidth="1"/>
  <text x="833.0" y="232.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Stylesheet</text>
  <text x="756" y="232" fill="#94a3b8" fontSize="8" textAnchor="end" fontFamily="system-ui, sans-serif">12 of 20 mapped</text>
  <line x1="426" y1="246" x2="872" y2="246" stroke="#1f2937" strokeWidth="1"/>
  <rect x="436" y="254" width="233" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="437" y="255" width="25" height="18" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="449.5" y="267.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">All</text>
  <line x1="463" y1="258" x2="463" y2="270" stroke="#334155" strokeWidth="1"/>
  <text x="523.5" y="267.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Required and conditional</text>
  <line x1="584" y1="258" x2="584" y2="270" stroke="#334155" strokeWidth="1"/>
  <text x="626.5" y="267.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Missing required</text>
  <rect x="438" y="283" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="455" y="292" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Show fields outside the set</text>
  <text x="438" y="316" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Invoice document number</text>
  <rect x="553.48" y="307" width="34" height="13" rx="6.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="570.48" y="316.7" fill="#4a9eff" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">BT-1</text>
  <rect x="591.48" y="307" width="51" height="13" rx="6.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="616.98" y="316.7" fill="#4ade80" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">required</text>
  <text x="438" y="329" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">TAG_DOCUMENT_ID</text>
  <rect x="670" y="305" width="160" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="678" y="318.5" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">Header/DocNumber</text>
  <rect x="836" y="305" width="26" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="849.0" y="318.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">ƒx</text>
  <text x="670" y="337" fill="#4ade80" fontSize="8" fontFamily="ui-monospace, monospace">= 10452</text>
  <line x1="436" y1="345" x2="862" y2="345" stroke="#1f2937" strokeWidth="1"/>
  <text x="438" y="362" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Invoice type code</text>
  <rect x="524.92" y="353" width="34" height="13" rx="6.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="541.92" y="362.7" fill="#4a9eff" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">BT-3</text>
  <rect x="562.92" y="353" width="51" height="13" rx="6.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="588.42" y="362.7" fill="#4ade80" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">required</text>
  <text x="438" y="375" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">TAG_INVOICE_TYPE_CODE</text>
  <rect x="670" y="351" width="160" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="678" y="364.5" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">Header/TypeCode</text>
  <rect x="836" y="351" width="26" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="849.0" y="364.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">ƒx</text>
  <text x="670" y="383" fill="#4ade80" fontSize="8" fontFamily="ui-monospace, monospace">= 380</text>
  <line x1="436" y1="391" x2="862" y2="391" stroke="#1f2937" strokeWidth="1"/>
  <text x="438" y="408" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Invoice issue date</text>
  <rect x="529.6800000000001" y="399" width="34" height="13" rx="6.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="546.6800000000001" y="408.7" fill="#4a9eff" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">BT-2</text>
  <rect x="567.6800000000001" y="399" width="51" height="13" rx="6.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="593.1800000000001" y="408.7" fill="#4ade80" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">required</text>
  <text x="438" y="421" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">TAG_ISSUE_DATE</text>
  <rect x="670" y="397" width="160" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="678" y="410.5" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">Header/InvoiceDate</text>
  <rect x="836" y="397" width="26" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="849.0" y="410.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">ƒx</text>
  <text x="670" y="429" fill="#4ade80" fontSize="8" fontFamily="ui-monospace, monospace">= 2026-11-30</text>
  <line x1="436" y1="437" x2="862" y2="437" stroke="#1f2937" strokeWidth="1"/>
  <rect x="430" y="440" width="438" height="44" rx="6" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="438" y="454" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Payment due date</text>
  <rect x="520.16" y="445" width="34" height="13" rx="6.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="537.16" y="454.7" fill="#4a9eff" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">BT-9</text>
  <rect x="558.16" y="445" width="64" height="13" rx="6.5" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="590.16" y="454.7" fill="#fb923c" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">conditional</text>
  <text x="438" y="467" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">TAG_DUE_DATE</text>
  <rect x="670" y="443" width="160" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="678" y="456.5" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">Header/DueDate</text>
  <rect x="836" y="443" width="26" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="849.0" y="456.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">ƒx</text>
  <text x="670" y="475" fill="#4ade80" fontSize="8" fontFamily="ui-monospace, monospace">= 2026-12-30</text>
  <line x1="436" y1="483" x2="862" y2="483" stroke="#1f2937" strokeWidth="1"/>
  <text x="438" y="500" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Buyer reference</text>
  <rect x="515.4" y="491" width="39" height="13" rx="6.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="534.9" y="500.7" fill="#4a9eff" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">BT-10</text>
  <rect x="558.4" y="491" width="64" height="13" rx="6.5" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="590.4" y="500.7" fill="#fb923c" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">conditional</text>
  <text x="438" y="513" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">TAG_BUYER_REF</text>
  <rect x="670" y="489" width="160" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="678" y="502.5" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">Header/BuyerRef</text>
  <rect x="836" y="489" width="26" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="849.0" y="502.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">ƒx</text>
  <text x="670" y="521" fill="#4ade80" fontSize="8" fontFamily="ui-monospace, monospace">= PO-7781</text>
  <line x1="436" y1="529" x2="862" y2="529" stroke="#1f2937" strokeWidth="1"/>
  <text x="438" y="546" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Purchase order reference</text>
  <rect x="558.24" y="537" width="39" height="13" rx="6.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="577.74" y="546.7" fill="#4a9eff" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">BT-13</text>
  <text x="438" y="559" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">TAG_ORDER_REF</text>
  <rect x="670" y="535" width="160" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="678" y="548.5" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">//OrderNumber</text>
  <rect x="836" y="535" width="26" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="849.0" y="548.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">ƒx</text>
  <text x="670" y="567" fill="#4ade80" fontSize="8" fontFamily="ui-monospace, monospace">= PO-7781 · the first of 2</text>
  <rect x="880" y="212" width="200" height="372" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="890" y="231" fill="#e2e8f0" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">PICK A PATH</text>
  <text x="1070" y="231" fill="#94a3b8" fontSize="8" textAnchor="end" fontFamily="system-ui, sans-serif">67 paths</text>
  <line x1="880" y1="242" x2="1080" y2="242" stroke="#1f2937" strokeWidth="1"/>
  <rect x="888" y="250" width="184" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="898" y="263.5" fill="#475569" fontSize="8" fontFamily="system-ui, sans-serif">Filter paths or values…</text>
  <text x="890" y="286" fill="#4a9eff" fontSize="8" fontFamily="system-ui, sans-serif">writes into: Payment due date</text>
  <text x="890" y="306" fill="#c4b5fd" fontSize="8" fontFamily="ui-monospace, monospace">Header</text>
  <text x="900" y="321" fill="#c4b5fd" fontSize="8" fontFamily="ui-monospace, monospace">DocNumber</text>
  <text x="949.64" y="321" fill="#cbd5e1" fontSize="8" fontFamily="ui-monospace, monospace">10452</text>
  <text x="978.4399999999999" y="321" fill="#4ade80" fontSize="7.5" fontFamily="system-ui, sans-serif">· ✓</text>
  <text x="900" y="336" fill="#c4b5fd" fontSize="8" fontFamily="ui-monospace, monospace">TypeCode</text>
  <text x="944.68" y="336" fill="#cbd5e1" fontSize="8" fontFamily="ui-monospace, monospace">380</text>
  <text x="963.56" y="336" fill="#4ade80" fontSize="7.5" fontFamily="system-ui, sans-serif">· ✓</text>
  <text x="900" y="351" fill="#c4b5fd" fontSize="8" fontFamily="ui-monospace, monospace">Company</text>
  <text x="939.72" y="351" fill="#cbd5e1" fontSize="8" fontFamily="ui-monospace, monospace">00001</text>
  <text x="968.52" y="351" fill="#4ade80" fontSize="7.5" fontFamily="system-ui, sans-serif">· ✓</text>
  <text x="900" y="366" fill="#c4b5fd" fontSize="8" fontFamily="ui-monospace, monospace">InvoiceDate</text>
  <text x="959.56" y="366" fill="#cbd5e1" fontSize="8" fontFamily="ui-monospace, monospace">2026-11-30</text>
  <text x="1013.16" y="366" fill="#4ade80" fontSize="7.5" fontFamily="system-ui, sans-serif">· ✓</text>
  <rect x="885" y="371" width="190" height="14" rx="3" fill="rgba(74,158,255,0.16)" stroke="rgba(0,0,0,0)" strokeWidth="0"/>
  <text x="900" y="381" fill="#c4b5fd" fontSize="8" fontFamily="ui-monospace, monospace">DueDate</text>
  <text x="939.72" y="381" fill="#cbd5e1" fontSize="8" fontFamily="ui-monospace, monospace">2026-12-30</text>
  <text x="993.32" y="381" fill="#4ade80" fontSize="7.5" fontFamily="system-ui, sans-serif">· ✓</text>
  <text x="900" y="396" fill="#c4b5fd" fontSize="8" fontFamily="ui-monospace, monospace">BuyerRef</text>
  <text x="944.68" y="396" fill="#cbd5e1" fontSize="8" fontFamily="ui-monospace, monospace">PO-7781</text>
  <text x="983.4" y="396" fill="#4ade80" fontSize="7.5" fontFamily="system-ui, sans-serif">· ✓</text>
  <text x="900" y="411" fill="#c4b5fd" fontSize="8" fontFamily="ui-monospace, monospace">Seller</text>
  <text x="910" y="426" fill="#c4b5fd" fontSize="8" fontFamily="ui-monospace, monospace">Name</text>
  <text x="934.84" y="426" fill="#cbd5e1" fontSize="8" fontFamily="ui-monospace, monospace">Supplier SAS</text>
  <text x="910" y="441" fill="#c4b5fd" fontSize="8" fontFamily="ui-monospace, monospace">Siren</text>
  <text x="939.8" y="441" fill="#cbd5e1" fontSize="8" fontFamily="ui-monospace, monospace">123456789</text>
  <text x="900" y="456" fill="#c4b5fd" fontSize="8" fontFamily="ui-monospace, monospace">Customer</text>
  <text x="910" y="471" fill="#c4b5fd" fontSize="8" fontFamily="ui-monospace, monospace">Name</text>
  <text x="934.84" y="471" fill="#cbd5e1" fontSize="8" fontFamily="ui-monospace, monospace">ACME</text>
  <text x="890" y="486" fill="#c4b5fd" fontSize="8" fontFamily="ui-monospace, monospace">Line</text>
  <text x="914.84" y="486" fill="#cbd5e1" fontSize="8" fontFamily="ui-monospace, monospace">× 2</text>
  <text x="900" y="501" fill="#c4b5fd" fontSize="8" fontFamily="ui-monospace, monospace">Description</text>
  <text x="959.56" y="501" fill="#cbd5e1" fontSize="8" fontFamily="ui-monospace, monospace">Service A</text>
  <text x="900" y="516" fill="#c4b5fd" fontSize="8" fontFamily="ui-monospace, monospace">OrderNumber</text>
  <text x="959.56" y="516" fill="#cbd5e1" fontSize="8" fontFamily="ui-monospace, monospace">PO-7781</text>
  <text x="998.28" y="516" fill="#4ade80" fontSize="7.5" fontFamily="system-ui, sans-serif">· ✓</text>
  <text x="900" y="531" fill="#c4b5fd" fontSize="8" fontFamily="ui-monospace, monospace">Amount</text>
  <text x="934.76" y="531" fill="#cbd5e1" fontSize="8" fontFamily="ui-monospace, monospace">600.00</text>
  <text x="890" y="546" fill="#c4b5fd" fontSize="8" fontFamily="ui-monospace, monospace">Vat</text>
  <text x="900" y="561" fill="#c4b5fd" fontSize="8" fontFamily="ui-monospace, monospace">Rate</text>
  <text x="924.84" y="561" fill="#cbd5e1" fontSize="8" fontFamily="ui-monospace, monospace">20</text>
  <rect x="16" y="130" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="145" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Rule set counter</text>
  <text x="26" y="158" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">required fields mapped; a filter</text>
  <text x="26" y="170" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">shows the missing ones</text>
  <path d="M206,152.0 L723.3000000000001,152.0 L723.3000000000001,136" fill="none" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lxe-arrow)"/>
  <rect x="16" y="180" width="190" height="32" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="195" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Edit · Validate · Result</text>
  <text x="26" y="208" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">each stage says where it stands</text>
  <line x1="206" y1="196.0" x2="240.0" y2="196" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lxe-arrow)"/>
  <rect x="16" y="300" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The mapping's groups</text>
  <text x="26" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">each with how much is mapped;</text>
  <text x="26" y="340" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a click opens its fields</text>
  <line x1="206" y1="322.0" x2="246" y2="300" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lxe-arrow)"/>
  <rect x="1114" y="112" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="127" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Map with AI</text>
  <text x="1124" y="140" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">proposes paths from the sample:</text>
  <text x="1124" y="152" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ticked, accepted, then saved</text>
  <line x1="1114" y1="134.0" x2="1068" y2="127" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lxe-arrow)"/>
  <rect x="1114" y="330" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The sample's tree</text>
  <text x="1124" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a click writes the path into the</text>
  <text x="1124" y="370" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">field picked; ✓ = already used</text>
  <line x1="1114" y1="352.0" x2="1080" y2="378" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lxe-arrow)"/>
  <rect x="350" y="618" width="220" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="360" y="633" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">What the path reads</text>
  <text x="360" y="646" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">on the sample, under each field —</text>
  <text x="360" y="658" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the first of n when it repeats</text>
  <line x1="460.0" y1="618" x2="730" y2="571" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lxe-arrow)"/>
  <rect x="690" y="618" width="230" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="700" y="633" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">ƒx: the value part by part</text>
  <text x="700" y="646" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">an element, a fixed text, a sum</text>
  <text x="700" y="658" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">of amounts — moved by dragging</text>
  <line x1="805.0" y1="618" x2="849" y2="555" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lxe-arrow)"/>
</svg>

*The XSL editor on its Result stage — the UBL the sample gives, read as an invoice, with its business terms beside it; a term clicked is outlined on the sheet.*

<svg viewBox="0 0 1320 698" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="lxr-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="lxr-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="lxr-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="lxr-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="16" width="880" height="612" rx="14" fill="url(#lxr-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">XSL editor</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">How a document's XML becomes a UBL invoice: each UBL field read from a path of the source.</text>
  <rect x="969" y="30" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="999.5" y="44.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Discard</text>
  <rect x="1036" y="30" width="44" height="22" rx="5" fill="url(#lxr-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1058.0" y="44.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save</text>
  <rect x="240" y="80" width="840" height="66" rx="10" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="103" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Mapping</text>
  <rect x="295.28" y="89" width="140" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="304.28" y="102.2" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">invoices.xsl</text>
  <text x="423.28" y="102.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <rect x="443.28" y="89" width="87" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="486.78" y="102.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">+ New transform</text>
  <text x="544.28" y="103" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Sample</text>
  <rect x="582.52" y="89" width="92" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="628.52" y="102.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Another sample ▾</text>
  <rect x="680.52" y="91" width="164" height="16" rx="4" fill="rgba(50,215,75,0.12)" stroke="rgba(50,215,75,0.45)" strokeWidth="1"/>
  <text x="688.52" y="102.5" fill="#4ade80" fontSize="8" fontWeight="700" fontFamily="ui-monospace, monospace">invoices_sample.xml · 67 paths</text>
  <rect x="850.52" y="89" width="20" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="860.52" y="102.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">✕</text>
  <text x="252" y="131" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Processed as</text>
  <rect x="320.48" y="117" width="180" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="329.48" y="130.2" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">invoices · no pre-transform</text>
  <text x="488.48" y="130.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <text x="514.48" y="131" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Rule set</text>
  <rect x="562.8000000000001" y="117" width="90" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="571.8000000000001" y="130.2" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">EN 16931</text>
  <text x="640.8000000000001" y="130.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <rect x="660.8000000000001" y="119" width="125" height="16" rx="4" fill="rgba(50,215,75,0.12)" stroke="rgba(50,215,75,0.45)" strokeWidth="1"/>
  <text x="668.8000000000001" y="130.5" fill="#4ade80" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Required 13 / 13 mapped</text>
  <rect x="987" y="117" width="81" height="20" rx="5" fill="rgba(168,85,247,0.14)" stroke="rgba(168,85,247,0.60)" strokeWidth="1"/>
  <text x="1027.5" y="130.5" fill="#c084fc" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✦ Map with AI</text>
  <rect x="240.0" y="158" width="270.6666666666667" height="42" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250.0" y="172" fill="#4a9eff" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">EDIT</text>
  <text x="250.0" y="185" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Required 13 / 13 mapped</text>
  <line x1="512.6666666666667" y1="179" x2="522.6666666666667" y2="179" stroke="#475569" strokeWidth="1" markerEnd="url(#lxr-flow)"/>
  <rect x="524.6666666666667" y="158" width="270.6666666666667" height="42" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="534.6666666666667" y="172" fill="#fb923c" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">VALIDATE</text>
  <text x="534.6666666666667" y="185" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">valid — EN 16931</text>
  <text x="534.6666666666667" y="195" fill="#64748b" fontSize="7" fontFamily="system-ui, sans-serif">EN 16931</text>
  <line x1="797.3333333333335" y1="179" x2="807.3333333333335" y2="179" stroke="#475569" strokeWidth="1" markerEnd="url(#lxr-flow)"/>
  <rect x="809.3333333333334" y="158" width="270.6666666666667" height="42" rx="8" fill="rgba(50,215,75,0.08)" stroke="rgba(74,222,128,0.7)" strokeWidth="1.3"/>
  <text x="819.3333333333334" y="172" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">RESULT</text>
  <text x="819.3333333333334" y="185" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">invoice 380 · F2026-10452</text>
  <rect x="240" y="212" width="840" height="400" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="231" fill="#e2e8f0" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">THE UBL OF F2026-10452</text>
  <rect x="976" y="219" width="94" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1023.0" y="232.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Download the UBL</text>
  <rect x="889" y="219" width="79" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="890" y="220" width="47" height="18" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="913.5" y="232.0" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Invoice</text>
  <line x1="938" y1="223" x2="938" y2="235" stroke="#334155" strokeWidth="1"/>
  <text x="953.0" y="232.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">XML</text>
  <line x1="240" y1="246" x2="1080" y2="246" stroke="#1f2937" strokeWidth="1"/>
  <rect x="250" y="256" width="560" height="346" rx="8" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <text x="266" y="276" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">SELLER</text>
  <text x="266" y="291" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Supplier SAS</text>
  <text x="266" y="304" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">1 rue de la Paix · 75002 Paris · FR</text>
  <text x="266" y="317" fill="#cbd5e1" fontSize="8" fontFamily="ui-monospace, monospace">SIREN 123456789 · TVA FR12123456789</text>
  <text x="794" y="284" fill="#e2e8f0" fontSize="17" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">Invoice</text>
  <text x="794" y="300" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="end" fontFamily="ui-monospace, monospace">F2026-10452</text>
  <text x="794" y="313" fill="#94a3b8" fontSize="8" textAnchor="end" fontFamily="system-ui, sans-serif">type 380</text>
  <text x="794" y="325" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">Issued 2026-11-30</text>
  <rect x="723.36" y="328" width="74.64" height="14" rx="3" fill="rgba(74,158,255,0.15)" stroke="#4a9eff" strokeWidth="1.5"/>
  <text x="794" y="338" fill="#e2e8f0" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">Due 2026-12-30</text>
  <text x="794" y="352" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">EUR</text>
  <text x="266" y="364" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">REFERENCES</text>
  <text x="266" y="378" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Buyer reference PO-7781</text>
  <text x="266" y="391" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Order PO-7781</text>
  <text x="266" y="404" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Contract CT-2026-04</text>
  <rect x="550" y="352" width="244" height="58" rx="6" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="560" y="366" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">BUYER</text>
  <text x="560" y="380" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="560" y="393" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">69002 Lyon · FR</text>
  <text x="560" y="405" fill="#cbd5e1" fontSize="7.5" fontFamily="ui-monospace, monospace">SIREN 987654321 · TVA FR45987654321</text>
  <text x="266" y="428" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">#</text>
  <text x="290" y="428" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">ITEM</text>
  <text x="566" y="428" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" textAnchor="end" fontFamily="system-ui, sans-serif">QTY</text>
  <text x="636" y="428" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" textAnchor="end" fontFamily="system-ui, sans-serif">PRICE</text>
  <text x="650" y="428" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">VAT</text>
  <text x="794" y="428" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" textAnchor="end" fontFamily="system-ui, sans-serif">NET</text>
  <line x1="266" y1="433" x2="794" y2="433" stroke="#94a3b8" strokeWidth="1"/>
  <text x="266" y="448" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">1</text>
  <text x="290" y="448" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Service A</text>
  <text x="338.84000000000003" y="448" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">A-100</text>
  <text x="566" y="448" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="ui-monospace, monospace">2 C62</text>
  <text x="636" y="448" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="ui-monospace, monospace">300.00</text>
  <text x="650" y="448" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">S 20 %</text>
  <text x="794" y="448" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="ui-monospace, monospace">600.00</text>
  <line x1="266" y1="455" x2="794" y2="455" stroke="#1f2937" strokeWidth="1"/>
  <text x="266" y="468" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">2</text>
  <text x="290" y="468" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Service B</text>
  <text x="338.84000000000003" y="468" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">A-200</text>
  <text x="566" y="468" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="ui-monospace, monospace">1 C62</text>
  <text x="636" y="468" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="ui-monospace, monospace">600.00</text>
  <text x="650" y="468" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">S 20 %</text>
  <text x="794" y="468" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="ui-monospace, monospace">600.00</text>
  <line x1="266" y1="475" x2="794" y2="475" stroke="#1f2937" strokeWidth="1"/>
  <text x="266" y="500" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">VAT BREAKDOWN</text>
  <text x="266" y="516" fill="#94a3b8" fontSize="7" fontWeight="700" fontFamily="system-ui, sans-serif">CAT.</text>
  <text x="356" y="516" fill="#94a3b8" fontSize="7" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">RATE</text>
  <text x="436" y="516" fill="#94a3b8" fontSize="7" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">TAXABLE</text>
  <text x="496" y="516" fill="#94a3b8" fontSize="7" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">VAT</text>
  <line x1="266" y1="521" x2="498" y2="521" stroke="#94a3b8" strokeWidth="1"/>
  <text x="266" y="535" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">S</text>
  <text x="356" y="535" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="ui-monospace, monospace">20 %</text>
  <text x="436" y="535" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="ui-monospace, monospace">1,200.00</text>
  <text x="496" y="535" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="ui-monospace, monospace">240.00</text>
  <text x="266" y="562" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">PAYMENT</text>
  <text x="266" y="576" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">(58) Payment at 30 days</text>
  <text x="266" y="589" fill="#cbd5e1" fontSize="8" fontFamily="ui-monospace, monospace">FR76 3000 1007 9412 3456 7890 185</text>
  <text x="580" y="502" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Sum of lines</text>
  <text x="794" y="502" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="ui-monospace, monospace">1,200.00</text>
  <text x="580" y="517" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Total without VAT</text>
  <text x="794" y="517" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="ui-monospace, monospace">1,200.00</text>
  <text x="580" y="532" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">VAT</text>
  <text x="794" y="532" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="ui-monospace, monospace">240.00</text>
  <text x="580" y="547" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Total with VAT</text>
  <text x="794" y="547" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="ui-monospace, monospace">1,440.00</text>
  <line x1="580" y1="557" x2="794" y2="557" stroke="#94a3b8" strokeWidth="1.2"/>
  <text x="580" y="572" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Amount due</text>
  <text x="794" y="572" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="end" fontFamily="ui-monospace, monospace">1,440.00 EUR</text>
  <rect x="820" y="256" width="250" height="346" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="830" y="274" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">BUSINESS TERMS · 91</text>
  <rect x="828" y="282" width="234" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="838" y="294.5" fill="#475569" fontSize="8" fontFamily="system-ui, sans-serif">Find a term, a value…</text>
  <text x="830" y="314" fill="#4a9eff" fontSize="8" fontFamily="ui-monospace, monospace">BT-1</text>
  <text x="878" y="314" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">F2026-10452</text>
  <text x="878" y="326" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Invoice number</text>
  <text x="830" y="347" fill="#4a9eff" fontSize="8" fontFamily="ui-monospace, monospace">BT-2</text>
  <text x="878" y="347" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">2026-11-30</text>
  <text x="878" y="359" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Invoice issue date</text>
  <text x="830" y="380" fill="#4a9eff" fontSize="8" fontFamily="ui-monospace, monospace">BT-3</text>
  <text x="878" y="380" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">380</text>
  <text x="878" y="392" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Invoice type code</text>
  <text x="830" y="413" fill="#4a9eff" fontSize="8" fontFamily="ui-monospace, monospace">BT-5</text>
  <text x="878" y="413" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">EUR</text>
  <text x="878" y="425" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Invoice currency code</text>
  <rect x="825" y="434" width="240" height="30" rx="5" fill="rgba(74,158,255,0.14)" stroke="rgba(0,0,0,0)" strokeWidth="0"/>
  <text x="830" y="446" fill="#4a9eff" fontSize="8" fontFamily="ui-monospace, monospace">BT-9</text>
  <text x="878" y="446" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">2026-12-30</text>
  <text x="878" y="458" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Due date</text>
  <text x="830" y="479" fill="#4a9eff" fontSize="8" fontFamily="ui-monospace, monospace">BT-10</text>
  <text x="878" y="479" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">PO-7781</text>
  <text x="878" y="491" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Buyer reference</text>
  <text x="830" y="512" fill="#4a9eff" fontSize="8" fontFamily="ui-monospace, monospace">BT-12</text>
  <text x="878" y="512" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">CT-2026-04</text>
  <text x="878" y="524" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Contract reference</text>
  <text x="830" y="545" fill="#4a9eff" fontSize="8" fontFamily="ui-monospace, monospace">BT-13</text>
  <text x="878" y="545" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">PO-7781</text>
  <text x="878" y="557" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Purchase order reference</text>
  <text x="830" y="578" fill="#4a9eff" fontSize="8" fontFamily="ui-monospace, monospace">BT-27</text>
  <text x="878" y="578" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Supplier SAS</text>
  <text x="878" y="590" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Seller name</text>
  <line x1="825" y1="448" x2="800" y2="335" stroke="#4a9eff" strokeWidth="1" strokeDasharray="3 3" opacity="0.8"/>
  <rect x="16" y="184" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="199" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Validate, then Result</text>
  <text x="26" y="212" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">NomaUBL's check on the values</text>
  <text x="26" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">being edited, not yet saved</text>
  <path d="M206,206.0 L564.6666666666667,206.0 L564.6666666666667,201" fill="none" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lxr-arrow)"/>
  <rect x="16" y="290" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The UBL read as an invoice</text>
  <text x="26" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">seller, dates, references, buyer,</text>
  <text x="26" y="330" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">lines, VAT, payment, totals</text>
  <line x1="206" y1="312.0" x2="250" y2="286" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lxr-arrow)"/>
  <rect x="1114" y="170" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Invoice · XML · Download</text>
  <text x="1124" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the same UBL as a sheet or as XML,</text>
  <text x="1124" y="210" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">downloaded in one click</text>
  <line x1="1114" y1="192.0" x2="1070" y2="229" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lxr-arrow)"/>
  <rect x="1114" y="290" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Business terms beside</text>
  <text x="1124" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">searchable; the check's findings</text>
  <text x="1124" y="330" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">first, in red</text>
  <line x1="1114" y1="312.0" x2="1070" y2="291" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lxr-arrow)"/>
  <rect x="1114" y="420" width="190" height="32" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="435" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A term clicked</text>
  <text x="1124" y="448" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">is outlined on the sheet</text>
  <line x1="1114" y1="436.0" x2="1070" y2="448" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lxr-arrow)"/>
  <rect x="550" y="646" width="230" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="560" y="661" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Totals as the UBL holds them</text>
  <text x="560" y="674" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the figures the check validates,</text>
  <text x="560" y="686" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">not recomputed</text>
  <line x1="665.0" y1="646" x2="640" y2="578" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lxr-arrow)"/>
</svg>

#### PDF to XML \{#view-pdf-to-xml\}

*PDF to XML in Liberty: the table of lines set one setting at a time on the PDF's own rows, each row coloured by what the settings make of it, the lines checked against the invoice's total — no regular expression typed.*

<svg viewBox="0 0 1320 626" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="lpx-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="lpx-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="lpx-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="lpx-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="592" rx="14" fill="url(#lpx-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">PDF to XML</text>
  <text x="240" y="62" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">How a PDF becomes the XML its mapping reads: the invoice, the company, the table of lines, the VAT summary.</text>
  <rect x="1035" y="37" width="45" height="20" rx="5" fill="url(#lpx-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1057.5" y="50.5" fill="#e2e8f0" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save…</text>
  <rect x="948" y="37" width="79" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="987.5" y="50.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Download XML</text>
  <rect x="889" y="38" width="51" height="18" rx="9.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="914.5" y="50.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Unsaved</text>
  <line x1="220" y1="76" x2="1100" y2="76" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240.0" y="88" width="158.4" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <circle cx="254.0" cy="103" r="7" fill="none" stroke="#c084fc" strokeWidth="1"/>
  <text x="267.0" y="106" fill="#c084fc" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">INVOICE AND KEY</text>
  <text x="250.0" y="121" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">FA2026-0142 · RI · 00001</text>
  <text x="250.0" y="132" fill="#fb923c" fontSize="7.5" fontFamily="system-ui, sans-serif">One invoice per PDF</text>
  <line x1="399.4" y1="113.0" x2="409.4" y2="113.0" stroke="#475569" strokeWidth="1"/>
  <rect x="410.4" y="88" width="158.4" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <circle cx="424.4" cy="103" r="7" fill="none" stroke="#c084fc" strokeWidth="1"/>
  <text x="437.4" y="106" fill="#c084fc" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">IDENTIFICATION</text>
  <text x="420.4" y="121" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">7 of 9 fields set</text>
  <line x1="569.8" y1="113.0" x2="579.8" y2="113.0" stroke="#475569" strokeWidth="1"/>
  <rect x="580.8" y="88" width="158.4" height="50" rx="8" fill="rgba(255,159,10,0.10)" stroke="#fb923c" strokeWidth="1.3"/>
  <circle cx="594.8" cy="103" r="7" fill="none" stroke="#fb923c" strokeWidth="1"/>
  <text x="607.8" y="106" fill="#fb923c" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LINES</text>
  <text x="590.8" y="121" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">4 line(s) found</text>
  <text x="590.8" y="132" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">5–6 · « Total excl. VAT »</text>
  <line x1="740.1999999999999" y1="113.0" x2="750.1999999999999" y2="113.0" stroke="#475569" strokeWidth="1"/>
  <rect x="751.2" y="88" width="158.4" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <circle cx="765.2" cy="103" r="7" fill="none" stroke="#fb923c" strokeWidth="1"/>
  <text x="778.2" y="106" fill="#fb923c" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">VAT SUMMARY</text>
  <text x="761.2" y="121" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">1 VAT rate(s) found</text>
  <line x1="910.6" y1="113.0" x2="920.6" y2="113.0" stroke="#475569" strokeWidth="1"/>
  <rect x="921.6" y="88" width="158.4" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <circle cx="935.6" cy="103" r="7" fill="none" stroke="#4ade80" strokeWidth="1"/>
  <text x="948.6" y="106" fill="#4ade80" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RESULT</text>
  <text x="931.6" y="121" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">1 invoice(s) · 4 line(s)</text>
  <text x="931.6" y="132" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Lines agree with the total…</text>
  <rect x="240" y="150" width="840" height="34" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="250" y="157" width="83" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="291.5" y="170.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">⤒ Another PDF</text>
  <text x="343" y="170.5" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">invoice-0142.pdf</text>
  <rect x="453" y="156" width="132" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="454" y="157" width="50" height="20" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="479.0" y="170.0" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Text PDF</text>
  <line x1="505" y1="160" x2="505" y2="174" stroke="#334155" strokeWidth="1"/>
  <text x="545.0" y="170.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">JD Edwards PDF</text>
  <rect x="920" y="156" width="150" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="929" y="170.2" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">invoices</text>
  <text x="1058" y="170.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <text x="912" y="170.5" fill="#94a3b8" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">Settings from</text>
  <rect x="240" y="196" width="500" height="400" rx="10" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="215" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">ROWS OF THE PDF</text>
  <rect x="622" y="203" width="108" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="623" y="204" width="31" height="20" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="638.5" y="217.0" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Rows</text>
  <line x1="655" y1="207" x2="655" y2="221" stroke="#334155" strokeWidth="1"/>
  <text x="678.5" y="217.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">The PDF</text>
  <line x1="702" y1="207" x2="702" y2="221" stroke="#334155" strokeWidth="1"/>
  <text x="716.0" y="217.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">XML</text>
  <text x="614" y="217" fill="#4a9eff" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">picking: Rows to ignore</text>
  <line x1="240" y1="228" x2="740" y2="228" stroke="#1f2937" strokeWidth="1"/>
  <text x="350" y="248.0" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">1</text>
  <text x="362" y="248.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">ACME Industries</text>
  <text x="680" y="248.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">INVOICE</text>
  <text x="350" y="265.5" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">2</text>
  <text x="362" y="265.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">12 rue des Lilas, 75011 Paris</text>
  <text x="350" y="283.0" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">3</text>
  <text x="362" y="283.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Invoice No: FA2026-0142</text>
  <text x="600" y="283.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Date: 15/11/2026</text>
  <text x="350" y="300.5" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">4</text>
  <text x="362" y="300.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Customer: Beta SARL</text>
  <text x="600" y="300.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Customer No: 4102</text>
  <rect x="356" y="306.0" width="372" height="17.5" fill="rgba(74,158,255,0.13)"/>
  <rect x="356" y="306.0" width="3" height="17.5" fill="#4a9eff"/>
  <text x="332" y="318.0" fill="#4a9eff" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" textAnchor="end" fontFamily="system-ui, sans-serif">HEADER</text>
  <text x="350" y="318.0" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">5</text>
  <text x="362" y="318.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Item</text>
  <text x="432" y="318.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Description</text>
  <text x="562" y="318.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Qty</text>
  <text x="600" y="318.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Unit price</text>
  <text x="680" y="318.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Amount</text>
  <rect x="356" y="323.5" width="372" height="17.5" fill="rgba(74,158,255,0.13)"/>
  <rect x="356" y="323.5" width="3" height="17.5" fill="#4a9eff"/>
  <text x="350" y="335.5" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">6</text>
  <text x="362" y="335.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">(EUR, excl. VAT)</text>
  <rect x="356" y="341.0" width="372" height="17.5" fill="rgba(50,215,75,0.09)"/>
  <rect x="356" y="341.0" width="3" height="17.5" fill="#4ade80"/>
  <text x="332" y="353.0" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" textAnchor="end" fontFamily="system-ui, sans-serif">LINE · 2</text>
  <text x="350" y="353.0" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">7</text>
  <text x="362" y="353.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">A-100</text>
  <text x="432" y="353.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Steel bracket</text>
  <text x="562" y="353.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">10</text>
  <text x="600" y="353.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">12.50</text>
  <text x="680" y="353.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">125.00</text>
  <rect x="356" y="358.5" width="372" height="17.5" fill="rgba(50,215,75,0.09)"/>
  <rect x="356" y="358.5" width="3" height="17.5" fill="#4ade80"/>
  <text x="350" y="370.5" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">8</text>
  <text x="362" y="370.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">A-220</text>
  <text x="432" y="370.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Hinge set</text>
  <text x="562" y="370.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">4</text>
  <text x="600" y="370.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">30.00</text>
  <text x="680" y="370.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">120.00</text>
  <rect x="356" y="376.0" width="3" height="17.5" fill="#64748b"/>
  <text x="332" y="388.0" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" textAnchor="end" fontFamily="system-ui, sans-serif">IGNORED</text>
  <text x="350" y="388.0" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">9</text>
  <text x="362" y="388.3" fill="#64748b" fontSize="9" fontFamily="ui-monospace, monospace">Subtotal parts</text>
  <line x1="362" y1="385.0" x2="440.12" y2="385.0" stroke="#64748b" strokeWidth="1"/>
  <text x="680" y="388.3" fill="#64748b" fontSize="9" fontFamily="ui-monospace, monospace">245.00</text>
  <line x1="680" y1="385.0" x2="713.48" y2="385.0" stroke="#64748b" strokeWidth="1"/>
  <rect x="356" y="393.5" width="372" height="17.5" fill="rgba(50,215,75,0.09)"/>
  <rect x="356" y="393.5" width="3" height="17.5" fill="#4ade80"/>
  <text x="332" y="405.5" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" textAnchor="end" fontFamily="system-ui, sans-serif">LINE · 2</text>
  <text x="350" y="405.5" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">10</text>
  <text x="362" y="405.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">S-010</text>
  <text x="432" y="405.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Installation</text>
  <text x="562" y="405.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">1</text>
  <text x="600" y="405.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">180.00</text>
  <text x="680" y="405.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">180.00</text>
  <rect x="356" y="411.0" width="372" height="17.5" fill="rgba(50,215,75,0.09)"/>
  <rect x="356" y="411.0" width="3" height="17.5" fill="#4ade80"/>
  <text x="350" y="423.0" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">11</text>
  <text x="362" y="423.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">S-020</text>
  <text x="432" y="423.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Travel</text>
  <text x="562" y="423.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">1</text>
  <text x="600" y="423.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">45.00</text>
  <text x="680" y="423.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">45.00</text>
  <rect x="356" y="428.5" width="3" height="17.5" fill="#fb923c"/>
  <rect x="356" y="428.5" width="372" height="2" fill="#fb923c"/>
  <text x="332" y="440.5" fill="#fb923c" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" textAnchor="end" fontFamily="system-ui, sans-serif">END</text>
  <text x="350" y="440.5" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">12</text>
  <text x="362" y="440.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Total excl. VAT</text>
  <text x="680" y="440.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">470.00</text>
  <rect x="356" y="446.0" width="372" height="17.5" fill="rgba(168,85,247,0.12)"/>
  <rect x="356" y="446.0" width="3" height="17.5" fill="#c084fc"/>
  <text x="332" y="458.0" fill="#c084fc" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" textAnchor="end" fontFamily="system-ui, sans-serif">VAT HEADER</text>
  <text x="350" y="458.0" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">13</text>
  <text x="362" y="458.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">VAT rate</text>
  <text x="432" y="458.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Base</text>
  <text x="562" y="458.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">VAT</text>
  <rect x="356" y="463.5" width="372" height="17.5" fill="rgba(168,85,247,0.12)"/>
  <rect x="356" y="463.5" width="3" height="17.5" fill="#c084fc"/>
  <text x="332" y="475.5" fill="#c084fc" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" textAnchor="end" fontFamily="system-ui, sans-serif">VAT RATE</text>
  <text x="350" y="475.5" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">14</text>
  <text x="362" y="475.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">20.00</text>
  <text x="432" y="475.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">470.00</text>
  <text x="562" y="475.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">94.00</text>
  <rect x="356" y="481.0" width="3" height="17.5" fill="#c084fc"/>
  <rect x="356" y="481.0" width="372" height="2" fill="#c084fc"/>
  <text x="332" y="493.0" fill="#c084fc" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" textAnchor="end" fontFamily="system-ui, sans-serif">VAT END</text>
  <text x="350" y="493.0" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">15</text>
  <text x="362" y="493.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Total incl. VAT</text>
  <text x="680" y="493.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">564.00</text>
  <text x="350" y="510.5" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">16</text>
  <text x="362" y="510.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Payment by transfer</text>
  <rect x="356" y="376.0" width="372" height="17.5" rx="0" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 2"/>
  <rect x="660" y="377.5" width="60" height="14.5" rx="4" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="690.0" y="388.0" fill="#e2e8f0" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Keep row 9</text>
  <rect x="752" y="196" width="328" height="400" rx="10" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="764" y="215" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">LINES</text>
  <line x1="752" y1="228" x2="1080" y2="228" stroke="#1f2937" strokeWidth="1"/>
  <text x="764" y="244" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">The table of the invoice lines: pick each setting,</text>
  <text x="764" y="255" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">the rows show what it gives.</text>
  <rect x="762" y="268" width="308" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <circle cx="776" cy="282" r="6.5" fill="rgba(50,215,75,0.18)" stroke="#4ade80" strokeWidth="1"/>
  <text x="776" y="285" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✓</text>
  <text x="789" y="285.5" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Table header</text>
  <rect x="1014" y="274" width="48" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1038.0" y="286.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Change</text>
  <text x="772" y="300" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">rows 5–6 · starts at « Item »</text>
  <rect x="762" y="315" width="308" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <circle cx="776" cy="329" r="6.5" fill="rgba(50,215,75,0.18)" stroke="#4ade80" strokeWidth="1"/>
  <text x="776" y="332" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✓</text>
  <text x="789" y="332.5" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">End of the lines</text>
  <rect x="1014" y="321" width="48" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1038.0" y="333.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Change</text>
  <text x="772" y="347" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">row 12 « Total excl. VAT »</text>
  <rect x="762" y="362" width="308" height="58" rx="8" fill="rgba(74,158,255,0.08)" stroke="#4a9eff" strokeWidth="1.2"/>
  <circle cx="776" cy="376" r="6.5" fill="rgba(50,215,75,0.18)" stroke="#4ade80" strokeWidth="1"/>
  <text x="776" y="379" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✓</text>
  <text x="789" y="379.5" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Rows to ignore</text>
  <text x="869.56" y="379.5" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">optional</text>
  <rect x="1023" y="368" width="39" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1042.5" y="380.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Done</text>
  <text x="772" y="395" fill="#4a9eff" fontSize="8" fontFamily="system-ui, sans-serif">Click the rows inside the table that are not lines</text>
  <text x="772" y="406" fill="#4a9eff" fontSize="8" fontFamily="system-ui, sans-serif">(a subtotal, a section title); click again to keep one.</text>
  <rect x="762" y="429" width="308" height="50" rx="8" fill="rgba(50,215,75,0.08)" stroke="rgba(50,215,75,0.45)" strokeWidth="1"/>
  <text x="772" y="444" fill="#4ade80" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">4 line(s) found</text>
  <text x="847.4" y="444" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">· 1 row(s) ignored</text>
  <text x="772" y="457" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Sum of the lines 470.00 = Total_excl_VAT 470.00 ✓</text>
  <text x="772" y="470" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Tried at once on this PDF — not saved yet.</text>
  <text x="762" y="497" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">WHAT THE SETTINGS SAY</text>
  <text x="762.0" y="513" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TABLE START</text>
  <rect x="762.0" y="518" width="149.0" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="770.0" y="531.5" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">^Item</text>
  <text x="921.0" y="513" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">HEADER ROWS</text>
  <rect x="921.0" y="518" width="149.0" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="929.0" y="531.5" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">2</text>
  <text x="762.0" y="551" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TABLE END</text>
  <rect x="762.0" y="556" width="149.0" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="770.0" y="569.5" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">^Total excl\. VAT</text>
  <text x="921.0" y="551" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ROWS IGNORED</text>
  <rect x="921.0" y="556" width="149.0" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="929.0" y="569.5" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">^Subtotal parts</text>
  <rect x="16" y="92" width="190" height="32" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="107" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Set up in stages</text>
  <text x="26" y="120" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">each stage says what it found</text>
  <line x1="206" y1="108.0" x2="244.0" y2="114" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lpx-arrow)"/>
  <rect x="16" y="300.0" width="190" height="56" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="315.0" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Every row coloured</text>
  <text x="26" y="328.0" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Header · Line · Ignored · End,</text>
  <text x="26" y="340.0" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">VAT summary — as the settings</text>
  <text x="26" y="352.0" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">read the PDF</text>
  <line x1="206" y1="328.0" x2="270" y2="315.0" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lpx-arrow)"/>
  <rect x="16" y="432.5" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="447.5" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Picked on the rows</text>
  <text x="26" y="460.5" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a drag over the header rows,</text>
  <text x="26" y="472.5" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a click on the row after the lines</text>
  <line x1="206" y1="454.5" x2="402" y2="388.0" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lpx-arrow)"/>
  <rect x="1114" y="92" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="107" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Result: lines vs total</text>
  <text x="1124" y="120" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">each invoice’s lines checked</text>
  <text x="1124" y="132" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">against its total</text>
  <line x1="1114" y1="114.0" x2="1074.0" y2="114" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lpx-arrow)"/>
  <rect x="1114" y="311" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="326" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">One setting at a time</text>
  <text x="1124" y="339" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Table header, End of the lines,</text>
  <text x="1124" y="351" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Rows to ignore — each tried at once</text>
  <line x1="1114" y1="333.0" x2="1070" y2="380" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lpx-arrow)"/>
  <rect x="1114" y="509" width="190" height="32" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="524" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">No regular expression typed</text>
  <text x="1124" y="537" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">written from the rows picked</text>
  <line x1="1114" y1="525.0" x2="1070" y2="529" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lpx-arrow)"/>
</svg>

#### PDF templates \{#view-pdf-templates\}

*PDF templates in Liberty: the page settings in one strip, the sections in print order, the real PDF in the middle with a section picked by a click and its options beside; a block built from ready-made parts dropped on “+ add here”, and the printed texts in English and French.*

<svg viewBox="0 0 1320 924" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="lpt-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="lpt-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="lpt-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="lpt-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
    <marker id="lpt-drag" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#4a9eff"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="888" rx="14" fill="url(#lpt-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">PDF templates</text>
  <text x="240" y="62" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">The layouts of the readable PDF NomaUBL draws from a UBL: its sections, its style, its texts.</text>
  <rect x="1039" y="37" width="41" height="20" rx="5" fill="url(#lpt-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1059.5" y="50.5" fill="#e2e8f0" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save</text>
  <rect x="976" y="37" width="55" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1003.5" y="50.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Discard</text>
  <rect x="865" y="38" width="103" height="18" rx="9.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="916.5" y="50.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">changed, not saved</text>
  <line x1="220" y1="76" x2="1100" y2="76" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="88" width="170" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="249" y="102.2" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">invoices-modern ★</text>
  <text x="398" y="102.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <rect x="420" y="88" width="117" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="421" y="89" width="40" height="20" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="441.0" y="102.0" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Layout</text>
  <line x1="462" y1="92" x2="462" y2="106" stroke="#334155" strokeWidth="1"/>
  <text x="499.5" y="102.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Printed texts</text>
  <rect x="547" y="90" width="60" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="577.0" y="102.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">★ default</text>
  <rect x="617" y="88" width="230" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="626" y="102.5" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Modern layout with our logo</text>
  <rect x="1030" y="89" width="50" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1055.0" y="102.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Delete</text>
  <rect x="981" y="89" width="41" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1001.5" y="102.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Copy</text>
  <rect x="240" y="120" width="840" height="54" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="140.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Style</text>
  <rect x="279.8" y="126" width="89" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="303.3" y="140.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Classic</text>
  <rect x="327.8" y="127" width="40" height="20" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="347.8" y="140.0" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Modern</text>
  <text x="378.8" y="140.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Accent</text>
  <rect x="413.36" y="129" width="18" height="16" rx="3" fill="#1a56db" stroke="#334155" strokeWidth="1"/>
  <text x="437.36" y="140.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">default blue</text>
  <text x="512.6" y="140.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Logo</text>
  <rect x="537.64" y="126" width="79" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="538.64" y="127" width="35" height="20" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="556.14" y="140.0" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Shown</text>
  <line x1="574.64" y1="130" x2="574.64" y2="144" stroke="#334155" strokeWidth="1"/>
  <text x="595.64" y="140.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Hidden</text>
  <text x="626.64" y="140.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Dates</text>
  <rect x="656.4399999999999" y="126" width="80" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="665.4399999999999" y="140.2" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">dd/MM/yyyy</text>
  <text x="724.4399999999999" y="140.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <text x="746.4399999999999" y="140.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Decimals</text>
  <text x="790.52" y="140.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">amounts</text>
  <rect x="829.84" y="126" width="42" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="838.84" y="140.2" fill="#e2e8f0" fontSize="8" fontFamily="system-ui, sans-serif">auto</text>
  <text x="859.84" y="140.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <text x="876.84" y="140.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">prices</text>
  <rect x="911.4000000000001" y="126" width="42" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="920.4000000000001" y="140.2" fill="#e2e8f0" fontSize="8" fontFamily="system-ui, sans-serif">auto</text>
  <text x="941.4000000000001" y="140.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <text x="958.4000000000001" y="140.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">qty</text>
  <rect x="978.6800000000001" y="126" width="42" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="987.6800000000001" y="140.2" fill="#e2e8f0" fontSize="8" fontFamily="system-ui, sans-serif">auto</text>
  <text x="1008.6800000000001" y="140.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <rect x="252" y="155" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="269" y="164" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Trim trailing zeros</text>
  <rect x="240" y="186" width="210" height="420" rx="10" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="204" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SECTIONS, IN PRINT ORDER</text>
  <rect x="248" y="214" width="194" height="38" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="237" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">⋮⋮</text>
  <text x="274" y="230" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Header</text>
  <text x="274" y="243" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">22 of 22 shown</text>
  <text x="428" y="237" fill="#64748b" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">×</text>
  <rect x="248" y="258" width="194" height="38" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="281" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">⋮⋮</text>
  <text x="274" y="274" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Customer + Delivery</text>
  <text x="274" y="287" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">11 of 11 shown</text>
  <text x="428" y="281" fill="#64748b" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">×</text>
  <rect x="248" y="302" width="194" height="38" rx="8" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="258" y="325" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">⋮⋮</text>
  <text x="274" y="318" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Invoice line table</text>
  <text x="274" y="331" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">26 of 27 shown</text>
  <text x="428" y="325" fill="#64748b" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">×</text>
  <rect x="248" y="346" width="194" height="38" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="369" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">⋮⋮</text>
  <text x="274" y="362" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">VAT breakdown</text>
  <text x="274" y="375" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">4 of 4 shown</text>
  <text x="428" y="369" fill="#64748b" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">×</text>
  <rect x="248" y="390" width="194" height="38" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="413" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">⋮⋮</text>
  <text x="274" y="406" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Totals box</text>
  <text x="274" y="419" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">10 of 10 shown</text>
  <text x="428" y="413" fill="#64748b" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">×</text>
  <rect x="248" y="434" width="194" height="38" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="457" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">⋮⋮</text>
  <text x="274" y="450" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Payment</text>
  <text x="274" y="463" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">9 of 9 shown</text>
  <text x="428" y="457" fill="#64748b" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">×</text>
  <rect x="248" y="478" width="194" height="38" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="501" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">⋮⋮</text>
  <text x="274" y="494" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Notes</text>
  <text x="274" y="507" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">1 of 1 shown</text>
  <text x="428" y="501" fill="#64748b" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">×</text>
  <text x="252" y="536" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ADD A SECTION</text>
  <rect x="250" y="544" width="110" height="22" rx="6" fill="none" stroke="#475569" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="260" y="558.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">+ Custom block</text>
  <rect x="460" y="186" width="380" height="420" rx="10" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <rect x="470" y="194" width="188" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="471" y="195" width="78" height="20" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="510.0" y="208.0" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Sample invoice</text>
  <line x1="550" y1="198" x2="550" y2="212" stroke="#334155" strokeWidth="1"/>
  <text x="580.5" y="208.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">An invoice</text>
  <line x1="611" y1="198" x2="611" y2="212" stroke="#334155" strokeWidth="1"/>
  <text x="634.5" y="208.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">My UBL…</text>
  <rect x="790" y="194" width="40" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="800.0" y="208.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">FR</text>
  <rect x="811" y="195" width="18" height="20" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="820.0" y="208.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">EN</text>
  <line x1="460" y1="224" x2="840" y2="224" stroke="#1f2937" strokeWidth="1"/>
  <rect x="486" y="236" width="328" height="362" fill="#ffffff" stroke="#cbd5e1" strokeWidth="0.6"/>
  <rect x="502" y="252" width="38" height="26" rx="3" fill="#dbeafe" stroke="#93c5fd" strokeWidth="1"/>
  <text x="521" y="268" fill="#1a56db" fontSize="6.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">LOGO</text>
  <text x="548" y="261" fill="#1f2937" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">ACME Industries</text>
  <text x="548" y="272" fill="#9ca3af" fontSize="6.5" fontFamily="system-ui, sans-serif">12 rue des Lilas, 75011 Paris</text>
  <text x="548" y="281" fill="#9ca3af" fontSize="6.5" fontFamily="system-ui, sans-serif">VAT FR12345678901</text>
  <text x="798" y="262" fill="#1a56db" fontSize="11" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">INVOICE</text>
  <text x="736" y="274" fill="#9ca3af" fontSize="6.5" textAnchor="end" fontFamily="system-ui, sans-serif">Invoice No.</text>
  <text x="798" y="274" fill="#1f2937" fontSize="6.5" textAnchor="end" fontFamily="system-ui, sans-serif">FA2026-0142</text>
  <text x="736" y="283" fill="#9ca3af" fontSize="6.5" textAnchor="end" fontFamily="system-ui, sans-serif">Issue Date</text>
  <text x="798" y="283" fill="#1f2937" fontSize="6.5" textAnchor="end" fontFamily="system-ui, sans-serif">15/11/2026</text>
  <text x="736" y="292" fill="#9ca3af" fontSize="6.5" textAnchor="end" fontFamily="system-ui, sans-serif">Due Date</text>
  <text x="798" y="292" fill="#1f2937" fontSize="6.5" textAnchor="end" fontFamily="system-ui, sans-serif">15/12/2026</text>
  <rect x="502.0" y="310" width="143.0" height="40" rx="3" fill="#f8fafc" stroke="#e5e7eb" strokeWidth="1"/>
  <text x="510.0" y="322" fill="#1a56db" fontSize="6" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CUSTOMER</text>
  <text x="510.0" y="334" fill="#1f2937" fontSize="7" fontWeight="700" fontFamily="system-ui, sans-serif">Beta SARL</text>
  <text x="510.0" y="344" fill="#9ca3af" fontSize="6.2" fontFamily="system-ui, sans-serif">8 avenue Foch, 69006 Lyon</text>
  <rect x="655.0" y="310" width="143.0" height="40" rx="3" fill="#f8fafc" stroke="#e5e7eb" strokeWidth="1"/>
  <text x="663.0" y="322" fill="#1a56db" fontSize="6" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DELIVERY</text>
  <text x="663.0" y="334" fill="#1f2937" fontSize="7" fontWeight="700" fontFamily="system-ui, sans-serif">Beta SARL — site 2</text>
  <text x="663.0" y="344" fill="#9ca3af" fontSize="6.2" fontFamily="system-ui, sans-serif">ZI Nord, 69120 Vaulx-en-Velin</text>
  <rect x="502" y="366" width="296" height="14" fill="#1a56db"/>
  <text x="507" y="376" fill="#ffffff" fontSize="6.5" fontWeight="700" fontFamily="system-ui, sans-serif">#</text>
  <text x="523" y="376" fill="#ffffff" fontSize="6.5" fontWeight="700" fontFamily="system-ui, sans-serif">Description</text>
  <text x="635" y="376" fill="#ffffff" fontSize="6.5" fontWeight="700" fontFamily="system-ui, sans-serif">Qty</text>
  <text x="665" y="376" fill="#ffffff" fontSize="6.5" fontWeight="700" fontFamily="system-ui, sans-serif">Unit price</text>
  <text x="719" y="376" fill="#ffffff" fontSize="6.5" fontWeight="700" fontFamily="system-ui, sans-serif">Amount</text>
  <text x="769" y="376" fill="#ffffff" fontSize="6.5" fontWeight="700" fontFamily="system-ui, sans-serif">VAT</text>
  <text x="507" y="390" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">1</text>
  <text x="523" y="390" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">Steel bracket</text>
  <text x="635" y="390" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">10</text>
  <text x="665" y="390" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">12.50</text>
  <text x="719" y="390" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">125.00</text>
  <text x="769" y="390" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">20 %</text>
  <rect x="502" y="394" width="296" height="14" fill="#f3f4f6"/>
  <text x="507" y="404" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">2</text>
  <text x="523" y="404" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">Hinge set</text>
  <text x="635" y="404" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">4</text>
  <text x="665" y="404" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">30.00</text>
  <text x="719" y="404" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">120.00</text>
  <text x="769" y="404" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">20 %</text>
  <text x="507" y="418" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">3</text>
  <text x="523" y="418" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">Installation</text>
  <text x="635" y="418" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">1</text>
  <text x="665" y="418" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">180.00</text>
  <text x="719" y="418" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">180.00</text>
  <text x="769" y="418" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">20 %</text>
  <rect x="502" y="422" width="296" height="14" fill="#f3f4f6"/>
  <text x="507" y="432" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">4</text>
  <text x="523" y="432" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">Travel</text>
  <text x="635" y="432" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">1</text>
  <text x="665" y="432" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">45.00</text>
  <text x="719" y="432" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">45.00</text>
  <text x="769" y="432" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">20 %</text>
  <rect x="497" y="360" width="306" height="82" rx="3" fill="none" stroke="#4a9eff" strokeWidth="1.4"/>
  <rect x="497" y="351" width="82.56" height="12" rx="3" fill="#4a9eff" stroke="#4a9eff" strokeWidth="1"/>
  <text x="503" y="359.5" fill="#ffffff" fontSize="7" fontWeight="700" fontFamily="system-ui, sans-serif">Invoice line table</text>
  <text x="502" y="456" fill="#1a56db" fontSize="6.5" fontWeight="700" fontFamily="system-ui, sans-serif">VAT</text>
  <text x="502" y="467" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">20 % · base 470.00 · VAT 94.00</text>
  <rect x="668" y="447" width="130" height="50" rx="3" fill="#f8fafc" stroke="#e5e7eb" strokeWidth="1"/>
  <text x="676" y="459" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">Total excl. VAT</text>
  <text x="790" y="459" fill="#1f2937" fontSize="6.5" textAnchor="end" fontFamily="system-ui, sans-serif">470.00</text>
  <text x="676" y="472" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">VAT</text>
  <text x="790" y="472" fill="#1f2937" fontSize="6.5" textAnchor="end" fontFamily="system-ui, sans-serif">94.00</text>
  <text x="676" y="485" fill="#1f2937" fontSize="7" fontWeight="700" fontFamily="system-ui, sans-serif">Total incl. VAT</text>
  <text x="790" y="485" fill="#1a56db" fontSize="7" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">564.00 EUR</text>
  <text x="502" y="514" fill="#1a56db" fontSize="6" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PAYMENT</text>
  <text x="502" y="525" fill="#1f2937" fontSize="6.3" fontFamily="system-ui, sans-serif">By transfer — IBAN FR76 0000 0000 0000 0000 · BIC ABCDFRPP</text>
  <text x="502" y="535" fill="#9ca3af" fontSize="6.3" fontFamily="system-ui, sans-serif">Due on 15/12/2026</text>
  <rect x="502" y="550" width="296" height="3" fill="#e5e7eb"/>
  <rect x="502" y="559" width="236" height="3" fill="#e5e7eb"/>
  <rect x="502" y="568" width="176" height="3" fill="#e5e7eb"/>
  <rect x="850" y="186" width="230" height="420" rx="10" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="862" y="205" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">INVOICE LINE TABLE</text>
  <text x="862" y="219" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Main line table — up to 7 columns. Optional</text>
  <text x="862" y="230" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">delivery / document-reference band headers</text>
  <text x="862" y="241" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">and per-line item details.</text>
  <line x1="850" y1="249" x2="1080" y2="249" stroke="#1f2937" strokeWidth="1"/>
  <text x="862" y="266" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">GROUPING</text>
  <text x="1068" y="266" fill="#4a9eff" fontSize="8" textAnchor="end" fontFamily="system-ui, sans-serif">all · none</text>
  <rect x="864" y="274" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M866.5,279.5 L868.8,281.8 L872.8,277" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="881" y="283" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Group lines by delivery</text>
  <rect x="864" y="291" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M866.5,296.5 L868.8,298.8 L872.8,294" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="881" y="300" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Group by document reference</text>
  <rect x="864" y="308" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M866.5,313.5 L868.8,315.8 L872.8,311" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="881" y="317" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Group by order</text>
  <rect x="864" y="325" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="881" y="334" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Page break between deliveries</text>
  <text x="1068" y="334" fill="#64748b" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">off by default</text>
  <line x1="850" y1="345" x2="1080" y2="345" stroke="#1f2937" strokeWidth="1"/>
  <text x="862" y="363" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">COLUMNS</text>
  <text x="1068" y="363" fill="#4a9eff" fontSize="8" textAnchor="end" fontFamily="system-ui, sans-serif">all · none</text>
  <rect x="864" y="371" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M866.5,376.5 L868.8,378.8 L872.8,374" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="881" y="380" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Line #</text>
  <rect x="864" y="388" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M866.5,393.5 L868.8,395.8 L872.8,391" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="881" y="397" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Description</text>
  <rect x="864" y="405" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M866.5,410.5 L868.8,412.8 L872.8,408" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="881" y="414" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Quantity</text>
  <rect x="864" y="422" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M866.5,427.5 L868.8,429.8 L872.8,425" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="881" y="431" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Unit</text>
  <rect x="864" y="439" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M866.5,444.5 L868.8,446.8 L872.8,442" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="881" y="448" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Unit price</text>
  <rect x="864" y="456" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="881" y="465" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Net unit price</text>
  <text x="1068" y="465" fill="#64748b" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">off by default</text>
  <rect x="864" y="473" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M866.5,478.5 L868.8,480.8 L872.8,476" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="881" y="482" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Amount</text>
  <rect x="864" y="490" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M866.5,495.5 L868.8,497.8 L872.8,493" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="881" y="499" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Tax</text>
  <line x1="850" y1="510" x2="1080" y2="510" stroke="#1f2937" strokeWidth="1"/>
  <text x="862" y="528" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PER-LINE DETAIL</text>
  <rect x="864" y="536" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M866.5,541.5 L868.8,543.8 L872.8,539" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="881" y="545" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Item description</text>
  <rect x="864" y="553" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M866.5,558.5 L868.8,560.8 L872.8,556" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="881" y="562" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Billing period</text>
  <text x="240" y="630" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">EDIT THE BLOCK — A CUSTOM BLOCK</text>
  <rect x="240" y="640" width="470" height="250" rx="10" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="660" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Payment block</text>
  <rect x="336.8" y="647" width="170" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="337.8" y="648" width="38" height="20" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="356.8" y="661.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Simple</text>
  <line x1="376.8" y1="651" x2="376.8" y2="665" stroke="#334155" strokeWidth="1"/>
  <text x="441.8" y="661.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Advanced (parts and paths)</text>
  <rect x="582" y="648" width="116" height="20" rx="5" fill="url(#lpt-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="640.0" y="661.5" fill="#e2e8f0" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Apply to the template</text>
  <line x1="240" y1="676" x2="710" y2="676" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="692" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ADD TO THE BLOCK</text>
  <text x="252" y="703" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">or drag it to a “+ add here”</text>
  <rect x="250" y="710" width="178" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <rect x="255" y="714" width="14" height="14" rx="3" fill="rgba(74,158,255,0.15)" stroke="none" strokeWidth="1"/>
  <text x="262" y="724" fill="#4a9eff" fontSize="7" textAnchor="middle" fontFamily="system-ui, sans-serif">Aa</text>
  <text x="276" y="724.5" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">A label and a value</text>
  <rect x="250" y="736" width="178" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <rect x="255" y="740" width="14" height="14" rx="3" fill="rgba(74,158,255,0.15)" stroke="none" strokeWidth="1"/>
  <text x="262" y="750" fill="#4a9eff" fontSize="7" textAnchor="middle" fontFamily="system-ui, sans-serif">¶</text>
  <text x="276" y="750.5" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">A text</text>
  <rect x="250" y="762" width="178" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <rect x="255" y="766" width="14" height="14" rx="3" fill="rgba(74,158,255,0.15)" stroke="none" strokeWidth="1"/>
  <text x="262" y="776" fill="#4a9eff" fontSize="7" textAnchor="middle" fontFamily="system-ui, sans-serif">▤</text>
  <text x="276" y="776.5" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">A list</text>
  <rect x="250" y="788" width="178" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <rect x="255" y="792" width="14" height="14" rx="3" fill="rgba(74,158,255,0.15)" stroke="none" strokeWidth="1"/>
  <text x="262" y="802" fill="#4a9eff" fontSize="7" textAnchor="middle" fontFamily="system-ui, sans-serif">§</text>
  <text x="276" y="802.5" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">A legal mention</text>
  <text x="252" y="824" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">READY-MADE</text>
  <rect x="250" y="830" width="178" height="30" rx="6" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <rect x="255" y="838" width="14" height="14" rx="3" fill="rgba(74,158,255,0.15)" stroke="none" strokeWidth="1"/>
  <text x="262" y="848" fill="#4a9eff" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">★</text>
  <text x="276" y="843" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Bank details</text>
  <text x="276" y="854" fill="#94a3b8" fontSize="7" fontFamily="system-ui, sans-serif">IBAN, BIC and account holder</text>
  <rect x="250" y="864" width="178" height="30" rx="6" fill="rgba(74,158,255,0.08)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="255" y="872" width="14" height="14" rx="3" fill="rgba(74,158,255,0.15)" stroke="none" strokeWidth="1"/>
  <text x="262" y="882" fill="#4a9eff" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">★</text>
  <text x="276" y="877" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Payment terms</text>
  <text x="276" y="888" fill="#94a3b8" fontSize="7" fontFamily="system-ui, sans-serif">only when the invoice gives them</text>
  <rect x="438" y="684" width="157" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="439" y="685" width="65" height="20" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="471.5" y="698.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">As it prints</text>
  <line x1="505" y1="688" x2="505" y2="702" stroke="#334155" strokeWidth="1"/>
  <text x="550.0" y="698.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">On the page (PDF)</text>
  <rect x="438" y="714" width="262" height="166" rx="4" fill="#ffffff"/>
  <rect x="448" y="726" width="242" height="14" rx="3" fill="none" stroke="#cbd5e1" strokeWidth="1" strokeDasharray="3 2"/>
  <text x="569.0" y="736" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">+ add here</text>
  <rect x="448" y="746" width="242" height="50" rx="3" fill="none" stroke="#c4b5fd" strokeWidth="1"/>
  <text x="454" y="756" fill="#7c3aed" fontSize="6.5" fontFamily="system-ui, sans-serif">only when IBAN has a value</text>
  <text x="454" y="769" fill="#1f2937" fontSize="7.5" fontFamily="system-ui, sans-serif">IBAN FR76 0000 0000 0000 0000</text>
  <text x="454" y="780" fill="#1f2937" fontSize="7.5" fontFamily="system-ui, sans-serif">BIC ABCDFRPP</text>
  <text x="454" y="791" fill="#1f2937" fontSize="7.5" fontFamily="system-ui, sans-serif">ACME Industries</text>
  <rect x="448" y="804" width="242" height="18" rx="3" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1.2" strokeDasharray="3 2"/>
  <text x="569.0" y="816.5" fill="#1a56db" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">drop it here</text>
  <rect x="448" y="832" width="242" height="14" rx="3" fill="none" stroke="#cbd5e1" strokeWidth="1" strokeDasharray="3 2"/>
  <text x="569.0" y="842" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">+ add here</text>
  <path d="M422,879 C468,874 458,844 478,820" fill="none" stroke="#4a9eff" strokeWidth="1.4" strokeDasharray="4 3" markerEnd="url(#lpt-drag)"/>
  <text x="722" y="630" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PRINTED TEXTS TAB</text>
  <rect x="722" y="640" width="358" height="250" rx="10" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <rect x="734" y="648" width="112" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="754.0" y="662.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Layout</text>
  <rect x="775" y="649" width="70" height="20" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="810.0" y="662.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Printed texts</text>
  <line x1="722" y1="676" x2="1080" y2="676" stroke="#1f2937" strokeWidth="1"/>
  <rect x="732" y="686" width="98" height="28" rx="6" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="740" y="698" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="system-ui, sans-serif">Header</text>
  <text x="740" y="709" fill="#94a3b8" fontSize="7" fontFamily="system-ui, sans-serif">15 texts</text>
  <rect x="808" y="693" width="16" height="14" rx="7.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="816.0" y="703.2" fill="#fb923c" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">1</text>
  <rect x="732" y="718" width="98" height="28" rx="6" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="740" y="730" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="system-ui, sans-serif">Parties</text>
  <text x="740" y="741" fill="#94a3b8" fontSize="7" fontFamily="system-ui, sans-serif">11 texts</text>
  <rect x="732" y="750" width="98" height="28" rx="6" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="740" y="762" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="system-ui, sans-serif">Lines</text>
  <text x="740" y="773" fill="#94a3b8" fontSize="7" fontFamily="system-ui, sans-serif">8 texts</text>
  <rect x="732" y="782" width="98" height="28" rx="6" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="740" y="794" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="system-ui, sans-serif">Totals</text>
  <text x="740" y="805" fill="#94a3b8" fontSize="7" fontFamily="system-ui, sans-serif">10 texts</text>
  <rect x="732" y="814" width="98" height="28" rx="6" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="740" y="826" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="system-ui, sans-serif">Payment</text>
  <text x="740" y="837" fill="#94a3b8" fontSize="7" fontFamily="system-ui, sans-serif">9 texts</text>
  <rect x="732" y="846" width="98" height="28" rx="6" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="740" y="858" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="system-ui, sans-serif">Only the changed…</text>
  <text x="740" y="869" fill="#94a3b8" fontSize="7" fontFamily="system-ui, sans-serif">1</text>
  <rect x="840" y="686" width="230" height="20" rx="4" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="846" y="699.5" fill="#cbd5e1" fontSize="7" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TEXT</text>
  <text x="898" y="699.5" fill="#cbd5e1" fontSize="7" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ENGLISH</text>
  <text x="977.0" y="699.5" fill="#cbd5e1" fontSize="7" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FRANÇAIS</text>
  <text x="846" y="723" fill="#64748b" fontSize="7" fontFamily="ui-monospace, monospace">invoiceNo</text>
  <rect x="898.0" y="712" width="73.0" height="18" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="904.0" y="724" fill="#64748b" fontSize="7" fontFamily="system-ui, sans-serif">Invoice No.</text>
  <rect x="977.0" y="712" width="73.0" height="18" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="983.0" y="724" fill="#64748b" fontSize="7" fontFamily="system-ui, sans-serif">N° facture</text>
  <text x="846" y="749" fill="#64748b" fontSize="7" fontFamily="ui-monospace, monospace">issueDate</text>
  <rect x="898.0" y="738" width="73.0" height="18" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="904.0" y="750" fill="#64748b" fontSize="7" fontFamily="system-ui, sans-serif">Issue Date</text>
  <rect x="977.0" y="738" width="73.0" height="18" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="983.0" y="750" fill="#64748b" fontSize="7" fontFamily="system-ui, sans-serif">Date d’émission</text>
  <text x="846" y="775" fill="#64748b" fontSize="7" fontFamily="ui-monospace, monospace">dueDate</text>
  <rect x="898.0" y="764" width="73.0" height="18" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="904.0" y="776" fill="#64748b" fontSize="7" fontFamily="system-ui, sans-serif">Due Date</text>
  <rect x="977.0" y="764" width="73.0" height="18" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="983.0" y="776" fill="#64748b" fontSize="7" fontFamily="system-ui, sans-serif">Date d’échéance</text>
  <text x="846" y="801" fill="#64748b" fontSize="7" fontFamily="ui-monospace, monospace">orderRef</text>
  <rect x="898.0" y="790" width="73.0" height="18" rx="4" fill="#0a0e1a" stroke="#fb923c" strokeWidth="1"/>
  <text x="904.0" y="802" fill="#e2e8f0" fontSize="7" fontFamily="system-ui, sans-serif">Purchase order</text>
  <rect x="977.0" y="790" width="73.0" height="18" rx="4" fill="#0a0e1a" stroke="#fb923c" strokeWidth="1"/>
  <text x="983.0" y="802" fill="#e2e8f0" fontSize="7" fontFamily="system-ui, sans-serif">Bon de commande</text>
  <text x="1062" y="802" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">↺</text>
  <text x="846" y="827" fill="#64748b" fontSize="7" fontFamily="ui-monospace, monospace">buyerRef</text>
  <rect x="898.0" y="816" width="73.0" height="18" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="904.0" y="828" fill="#64748b" fontSize="7" fontFamily="system-ui, sans-serif">Buyer Ref.</text>
  <rect x="977.0" y="816" width="73.0" height="18" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="983.0" y="828" fill="#64748b" fontSize="7" fontFamily="system-ui, sans-serif">Réf. acheteur</text>
  <text x="846" y="853" fill="#64748b" fontSize="7" fontFamily="ui-monospace, monospace">projectRef</text>
  <rect x="898.0" y="842" width="73.0" height="18" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="904.0" y="854" fill="#64748b" fontSize="7" fontFamily="system-ui, sans-serif">Project</text>
  <rect x="977.0" y="842" width="73.0" height="18" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="983.0" y="854" fill="#64748b" fontSize="7" fontFamily="system-ui, sans-serif">Projet</text>
  <rect x="16" y="114" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="129" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The whole page in one strip</text>
  <text x="26" y="142" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">style, accent, logo, dates,</text>
  <text x="26" y="154" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">decimals</text>
  <line x1="206" y1="136.0" x2="240" y2="137" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lpt-arrow)"/>
  <rect x="16" y="262" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="277" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Sections in print order</text>
  <text x="26" y="290" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">each says what it shows;</text>
  <text x="26" y="302" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">dragged, added, removed</text>
  <line x1="206" y1="284.0" x2="254" y2="280" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lpt-arrow)"/>
  <rect x="16" y="760" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="775" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ready-made blocks</text>
  <text x="26" y="788" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">NomaUBL’s own, or parts in plain</text>
  <text x="26" y="800" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">words, dragged onto “+ add here”</text>
  <line x1="206" y1="782.0" x2="250" y2="879" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lpt-arrow)"/>
  <rect x="1114" y="158" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="173" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The real PDF in the middle</text>
  <text x="1124" y="186" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the sample, a real invoice or</text>
  <text x="1124" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a UBL of one’s own · FR / EN</text>
  <line x1="1114" y1="180.0" x2="750" y2="189" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lpt-arrow)"/>
  <rect x="1114" y="336" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="351" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A click on the page picks</text>
  <text x="1124" y="364" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the section; its options beside,</text>
  <text x="1124" y="376" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">each shown or hidden</text>
  <line x1="1114" y1="358.0" x2="1080" y2="346" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lpt-arrow)"/>
  <rect x="1114" y="750" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="765" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Printed texts, EN and FR</text>
  <text x="1124" y="778" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the default shown, a change</text>
  <text x="1124" y="790" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">marked and reset</text>
  <line x1="1114" y1="772.0" x2="1070" y2="799" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lpt-arrow)"/>
</svg>

### The invoices crossed with the source data \{#source-data\}

The [Data Explorer](./dashboards.md#data-explorer) reads NomaUBL's tables **in place** and puts the **source application's own data** beside them, in one model to filter, group and chart without writing a query: the invoices deposited on the platform but still open in the receivables, the rejections by customer category, the days from issue to deposit, the VAT by rate and month.

- **JD Edwards, as standard**: the model ships with the address book, the receivables and the payables of JD Edwards (F0101, F03B11, F0411) joined to NomaUBL's invoices, eight analyses and the *E-invoicing overview* dashboard. When NomaUBL's database cannot reach JD Edwards', a nomaflow job copies those tables beside NomaUBL's — see [The Data Explorer's database](./setup.md#explorer-database).
- **Another source application** (SAP, NetSuite, a custom ERP): its tables are added to the model through a connector, in Liberty's [model editor](../../liberty/framework/explorer/model.md).
- **Saved, shared, exported**: the analyses and the dashboard are saved and shared, with pivot tables, charts, and export to Excel and PDF.
- **When the databases are apart**, nomaflow jobs copy JD Edwards' tables beside NomaUBL's every night — the receivables and payables in delta on their update date, the whole tables once a week —, so the Explorer works in both set-ups.
- **Asked in plain language**: Liberty's [assistant](../../liberty/framework/ai-assistant.md) queries the model with the user's own rights; the same tools are offered over [MCP](../../liberty/framework/mcp.md) (Claude Desktop, claude.ai).

### Work on invoices \{#work\}

- **Actions on ticked invoices, followed in a window**: resend or reprocess a selection, with progress, counts, **Cancel** and **Run in background**; the run stays visible on its dashboard card — see [Invoices and documents](./invoices.md#selection-actions).
- **Step through invoices from the list**: previous / next in the order of the list (*3 / 50*), with the arrow keys — see [Stepping](./invoices.md#stepping).
- **A fuller invoice window**: JD Edwards document and type, the review mark, reason and action codes, profile, sales order, allowances and charges, line details, the PDF beside the invoice — see [The invoice window](./invoices.md#invoice).
- **Liberty's grids**: lists paged by NomaUBL on everything it holds (the total said), opening on the list views the installation set in NomaUBL — columns, order, widths, sort —, [saved views](../../liberty/framework/saved-views.md) personal or shared, grouping, filters, column chooser, Excel export; statuses in colour from NomaUBL's own groups; a reader view for notifications, failures and references.
- **Only the actions the user may take**: each button follows the user's NomaUBL role — what it does not grant is not offered — see [Actions follow the NomaUBL role](./setup.md#nomaubl-rights).
- **Dashboard cards that act**: a card runs its actions on what it counts — *Resend all*, *Reprocess all*, *Open the invoices*, *Pause the pollers* on the IT dashboard — see [Recoveries](./dashboards.md#recoveries). Every figure is compared with the previous period, every bar or line opens the invoices it counts.
- **Diagnostics that follow an error**: from an event or a failure to its invoice, its error detail, its file's processing log, its run in Scheduled jobs or the other events of its rule; events gathered by invoice, the processing log as runs or flat — see [Diagnostics](./diagnostics-and-reports.md#diagnostics).
- **The accountant's VAT file**: the VAT declaration exported to Excel with a line per zone, rate and transaction type, subtotals and the net VAT signed, and the same declaration as a PDF — see [VAT declaration](./diagnostics-and-reports.md#vat-declaration).

### Ask the assistant \{#assistant\}

Liberty's [assistant](../../liberty/framework/ai-assistant.md) knows e-invoicing and the application:

- **Questions to start from**, by theme — backlog, period, statuses and errors, VAT and e-reporting, technical, setup — and on the main screens: the invoices, the e-documents, e-reporting, the scheduled jobs, the diagnostics, the server log, status integrity, the VAT declaration, the e-directory, the documents to process.
- **Procedures it follows step by step**, naming the application's menus and buttons: an invoice in error to fix and send again, a refusal, dispute or suspension to answer, an invoice stuck in a status, a buyer not found, what awaits an action, the VAT declaration, the e-reporting cycle, a document that does not convert, an invoice that never reached NomaUBL, an invoice and the ERP, a supplier invoice entered by hand, the address book, NomaUBL's scheduled jobs, giving a user access, adding an environment.
- **NomaUBL's own figures**: one invoice whole (status, reason, lifecycle, findings, parties, totals, and what NomaUBL would accept to do with it now), the Statistics page's figures, the VAT declaration's, a buyer looked up in the e-directory — read only, as the signed-in user, in the environment picked, each under the right of the page it comes from.
- **The invoice opened**: its number and JD Edwards keys, its status and why, the expected action, the customer, the dates, the amounts and the findings are told to the assistant, so a question about "this invoice" needs no number.
- **Ask the assistant** ends the row menu of the four Diagnostics screens: the question names the row's values, in the user's language.

The assistant is offered to the users whose role allows the chat.

### Be told \{#be-told\}

- **One bell for everything**: NomaUBL's notices beside Liberty's, tagged *NomaUBL* — a click marks one read in NomaUBL and opens its invoice; each user reads the inbox of his own NomaUBL account — see [Liberty's bell](./notifications.md#bell).
- **Notification rules you can read and test**: each rule written as a sentence and edited one part at a time; a dry run says whether it would fire and why, to whom, and with which calls, before any real send — see [Notification rules](./notifications.md#rules).

### Run several NomaUBL \{#several\}

- **NomaHub**: every NomaUBL environment of a server on one page — create, start, stop, restart, upgrade them all, attach them to Liberty —, with what to look at — see [NomaHub](../../liberty/nomahub/overview.md).
- **One Liberty for several NomaUBL environments**: the user picks the environment, and each screen and job follows it — see [Environments](./setup.md#environments).

### Automate \{#automate\}

- **Scheduling**: NomaUBL's jobs started from Liberty's scheduler, with retries, alerts on failure, missed-run detection, and a history with its logs and files — see [Sync and jobs](./sync-and-jobs.md#nomaflow-jobs).
- **Reference data from JD Edwards**: the items, the address book, the business units, the accounts and the tax codes copied by the job *Items and address book from JD Edwards* — see [Reference data](./reference-data.md#sync).
- **Interfaces**: JD Edwards' (or another system's) data copied into NomaUBL's database, in full or in delta, as a drawn flow — see [Interfaces](../../liberty/framework/interfaces.md).

### Adapt and control \{#control\}

- **Changed without code**: the [Studio](../../liberty/framework/studio.md) shows the whole application; a grid changed, a screen added on JD Edwards, a menu entry added — kept through upgrades.
- **Rights and scope**: Liberty's roles with a data scope (a user sees one company's rows only — see [Row-level access](../../liberty/framework/cookbook/row-level-access.md)); predefined roles — reader, operator, administrator, developer — that add up ([Roles](./setup.md#roles)); single sign-on ([OIDC](../../liberty/framework/cookbook/oidc-sso.md)); every call to NomaUBL made as the signed-in user, so his NomaUBL role decides what he sees and does ([Every call as the signed-in user](./setup.md#acting-user)).
- **NomaUBL accounts kept in step**: Liberty's users who have NomaUBL get their NomaUBL account, with the role their Liberty roles map to — by a nightly job, or one user pushed from *Accounts*; NomaUBL's standard *operator* and *developer* roles created where they are missing — see [NomaUBL accounts for Liberty's users](./setup.md#users-sync).
- **Delivery and checks**: the [history](../../liberty/framework/configuration/config-history.md) of every configuration change; [packages](../../liberty/framework/build/packages.md) promoted from test to production; an integrity check that finds what is unreachable; [non-regression tests](../../liberty/framework/build/tests.md) on NomaUBL's API.
- **Bilingual and responsive**: English and French throughout — the Document editor's steps, fields and hints included —, usable on a tablet or a phone ([Mobile](../../liberty/framework/mobile.md)).

---

## The NomaUBL release it needs \{#release\}

The application is built against **NomaUBL 2026.12.02.1**: use this release or a later one. It is the one that runs each call with the signed-in user's rights and tells Liberty what those rights are: with an older NomaUBL, the actions that follow the user's NomaUBL role are hidden, the other functions that need a newer one say so on screen (for example the invoice editor, or the result of the XSL editor), and the rest works as usual. Invoicing from Liberty needs **NomaUBL 2026.12.09.1**: it stores a supplier invoice entered by hand as received, and records each invoice under its template's activity and type. The NomaUBL release of each environment is shown under **NomaHub** — see [NomaUBL environments](../../liberty/nomahub/nomaubl-environments.md).

---

## Menu map \{#menu-map\}

The Liberty menu follows NomaUBL's own groups, with *Reference data* added. Each entry below names the NomaUBL page that documents the function and the page of this section that says what differs in Liberty.

### Daily \{#menu-daily\}

| Liberty menu entry | Documented in NomaUBL | Differences in Liberty |
|---|---|---|
| **Billing overview** | [Billing overview](../application/billing-overview.md) | [Dashboards](./dashboards.md#billing-overview) |
| **Operations** | [Operations](../application/dashboard.md) | [Dashboards](./dashboards.md#operations) |
| **Statistics** | [Statistics](../application/statistics.md) | [Dashboards](./dashboards.md#statistics) |
| **Data Explorer** | [Explorer](../application/explorer.md) | [Data Explorer](./dashboards.md#data-explorer) |
| **E-Invoicing** | [E-Invoicing](../application/invoices.md), [Invoice detail](../application/invoice-detail.md), [Invoice actions](../application/invoice-actions.md) | [Invoices and documents](./invoices.md) |
| **E-Documents** | [E-Documents](../application/edocuments.md) | [E-Documents](./invoices.md#e-documents) |
| **E-directory** | [E-Directory](../application/edirectory.md) | [E-directory](./diagnostics-and-reports.md#e-directory) |
| **VAT declaration** | [VAT Declaration](../application/vat-declaration.md) | [VAT declaration](./diagnostics-and-reports.md#vat-declaration) |
| **E-reporting** | [E-Reporting](../application/ereporting.md) | [E-reporting](./diagnostics-and-reports.md#e-reporting) |
| **Notifications** | [Notifications](../application/notifications.md) | [Inbox](./notifications.md#inbox), [Liberty's bell](./notifications.md#bell) |

### Reference data \{#menu-reference\}

| Liberty menu entry | Documented in NomaUBL | Differences in Liberty |
|---|---|---|
| **Items** | — (Liberty only) | [Reference data](./reference-data.md#items) |
| **Address book** | — (Liberty only) | [Reference data](./reference-data.md#address-book) |
| **Business units** | — (Liberty only) | [Reference data](./reference-data.md#business-units) |
| **Accounts** | — (Liberty only) | [Reference data](./reference-data.md#accounts) |
| **Tax codes** | — (Liberty only) | [Reference data](./reference-data.md#tax-codes) |

### Sync \{#menu-sync\}

| Liberty menu entry | Documented in NomaUBL | Differences in Liberty |
|---|---|---|
| **Scheduled jobs** | [Scheduled Jobs](../sync/scheduled-jobs/overview.md) | [Sync and jobs](./sync-and-jobs.md#scheduled-jobs) |
| **Platform import** | [Import](../sync/import.md) | [Sync and jobs](./sync-and-jobs.md#nomaflow-jobs) |
| **Status retrieval** | [Retrieve Statuses](../sync/retrieve-statuses.md) | [Sync and jobs](./sync-and-jobs.md#nomaflow-jobs) |
| **Status integrity**, **Lifecycle order** | [Lifecycle Checks](../sync/scheduled-jobs/lifecycle-checks.md) | [Status integrity](./sync-and-jobs.md#status-integrity), [Lifecycle order](./sync-and-jobs.md#lifecycle-order) |
| **Documents to process** | [Fetch Input](../sync/fetch-input.md), [Watched Folders](../management/watched-folders.md) | [Sync and jobs](./sync-and-jobs.md#documents-to-process) |

### Processing \{#menu-processing\}

| Liberty menu entry | Documented in NomaUBL | Differences in Liberty |
|---|---|---|
| **Process** | [Process Document](../processing/document.md) | [Setup editors](./setup-editors.md#processing) |
| **Extract and process** | [Extract and Process](../processing/extract-and-process.md) | [Setup editors](./setup-editors.md#processing) |
| **Validate only** | [Validate](../ubl-tools/validate.md) | [Setup editors](./setup-editors.md#processing) |
| **Extraction → Archive**, **JDE server**, **BI Publisher** | [Extract Archive](../extract/extract-archive.md), [Extract FTP](../extract/extract-ftp.md), [Extract BIP](../extract/extract-bip.md) | [Setup editors](./setup-editors.md#processing) |

### IT \{#menu-it\}

| Liberty menu entry | Documented in NomaUBL | Differences in Liberty |
|---|---|---|
| **IT dashboard** | [IT dashboard](../application/tech-dashboard.md) | [Dashboards](./dashboards.md#it-dashboard) |
| **Diagnostics → Failing rules**, **Integration events** | [Integration Errors](../application/diagnostics/integration-errors.md) | [Diagnostics](./diagnostics-and-reports.md#diagnostics) |
| **Diagnostics → Failures** | [Failures](../application/diagnostics/failures.md) | [Diagnostics](./diagnostics-and-reports.md#diagnostics) |
| **Diagnostics → Processing log** | [Processing Log](../application/diagnostics/processing-log.md) | [Diagnostics](./diagnostics-and-reports.md#diagnostics) |
| **Diagnostics → Integration log** | — (Liberty only) | [ERP integrations](./erp-integrations.md#log) |
| **Server log** | [Server Log](../application/diagnostics/server-log.md) | [Diagnostics](./diagnostics-and-reports.md#server-log) |
| **Notification rules** | [Notification Rules](../management/notification-rules.md) | [Notification rules](./notifications.md#rules) |

### Reports and Documentation \{#menu-reports\}

| Liberty menu entry | Documented in NomaUBL | Differences in Liberty |
|---|---|---|
| **Reports → Integrity checks** | [Reports](../application/reports/overview.md#integrity) | [Reports](./diagnostics-and-reports.md#reports) |
| **Reports → Audit**, **Implementation**, **Technical report** | [Audit](../application/reports/audit-report.md), [Implementation](../application/reports/implementation-report.md), [Technical](../application/reports/technical-report.md) | [Reports](./diagnostics-and-reports.md#reports) |
| **Documentation → Documentation site** | — (opens this section in a new tab) | [Documentation](./diagnostics-and-reports.md#documentation) |
| **Documentation → Releases** (Release notes, Upgrades) | [Release Notes](../release-notes.md), [Upgrade](../installation/upgrade.md) | [Documentation](./diagnostics-and-reports.md#documentation) |
| **Documentation → E-invoicing** (Status reference, Reason codes, UBL reference, Business rules, Business rules guidance, Rule sets, Schematrons) | [Status Reference](../references/status-reference.mdx), [Reason Codes](../references/reason-codes.mdx), [UBL Reference](../references/ubl-reference.mdx), [Business Rules](../references/business-rules.mdx), [Rule Sets](../ubl-tools/rule-sets.md), [Schematrons](../references/schematrons.md) | [Documentation](./diagnostics-and-reports.md#documentation) |
| **Documentation → Developer** (Tables, Configuration keys, Flows, API) | [Database Tables](../references/database-tables.md), [Developer Reference](../references/developer.md), [API Reference](/nomaubl/api-reference/) | [Documentation](./diagnostics-and-reports.md#documentation) |

### Setup \{#menu-setup\}

*Setup* is grouped by use: *Documents*, *Integrations*, *Users & security*, *Administration*.

| Liberty menu entry | Documented in NomaUBL | Differences in Liberty |
|---|---|---|
| **Documents → Document editor** | [Documents](../management/documents.md) | [Setup editors](./setup-editors.md#document-editor) |
| **Documents → XSL editor** | [XSL Editor](../ubl-tools/xsl-editor.md) | [Setup editors](./setup-editors.md#xsl-editor) |
| **Documents → UBL defaults** | [UBL defaults](../ubl-tools/ubl-defaults/overview.md) | [Setup editors](./setup-editors.md#ubl-defaults) |
| **Documents → PDF templates** | [PDF Templates](../management/pdf-templates.md) | [Setup editors](./setup-editors.md#pdf-templates) |
| **Documents → PDF to XML** | [PDF to XML](../processing/pdf-to-xml.md) | [Setup editors](./setup-editors.md#pdf-to-xml) |
| **Integrations → ERP integrations** | — (Liberty only) | [ERP integrations](./erp-integrations.md) |
| **Integrations → Invoice templates** | — (Liberty only) | [Invoicing from Liberty](./invoicing.md#templates) |
| **Integrations → Actions** | [Action Bindings](../management/actions.md) | [Setup editors](./setup-editors.md#actions) |
| **Users & security → Security** | [Users](../configuration/security/users.md), [Roles](../configuration/security/roles.md) | [Settings and security](./settings-and-security.md#security) |
| **Users & security → Liberty users to NomaUBL** | [Users](../configuration/security/users.md) | [NomaUBL accounts for Liberty's users](./setup.md#users-sync) |
| **Administration → Settings** | [Settings Overview](../configuration/settings-overview.md) | [Settings and security](./settings-and-security.md#settings-home) |
| **Administration → Promotion** | [Promotion](../management/promotion.md) | [Setup editors](./setup-editors.md#promotion) |
| **Administration → File versions** | [File Versions](../management/file-versions.md) | [Setup editors](./setup-editors.md#file-versions) |
| **Administration → Demo corpus** | [Demo corpus](../installation/demo-corpus.md) | [Sync and jobs](./sync-and-jobs.md#demo-corpus) |

---

## Access

The application appears in the switcher once the Liberty licence covers NomaUBL and the user holds one of its roles. Its card, **NomaUBL**, under **Liberty → Overview** opens its page, which says what it brings and what it needs, and installs it — see [Overview](../../liberty/framework/studio.md#overview). Setting it up — the server, the account Liberty signs in with, the environments, the users' NomaUBL accounts — is described in [Connecting Liberty to NomaUBL](./setup.md).

---

## Tips & best practices

- **Keep NomaUBL's own screens for what they alone do.** Liberty works through NomaUBL's API: a function that has no Liberty screen stays available in NomaUBL itself.
- **Upgrade NomaUBL first.** A function that needs a newer NomaUBL says so; upgrading every environment to the release the application expects removes those messages.
- **Set up the acting user, then give the users their accounts.** Without the shared secret, every call is made as Liberty's own account; with it, a user without a NomaUBL account is refused — run *Liberty users to NomaUBL*; administrators and superusers act as Liberty's account and need none — see [Every call as the signed-in user](./setup.md#acting-user).
