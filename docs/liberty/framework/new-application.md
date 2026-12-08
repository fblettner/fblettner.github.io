---
title: New application
description: "Liberty Next → Build → New application: one page that makes a whole application from nothing, in six stages — its name in each language, where its data lives (a new PostgreSQL database, a pool that exists, another database), its tables typed, started from a file or read from the database, a screen per table, its menu — then Create, step by step."
keywords: [Liberty Next, new application, scaffold, PostgreSQL, create database, tables, import Excel, CSV, screens, menu, low-code, JD Edwards, SAP, NetSuite, custom ERP]
---

# New application

**New application** makes an application from nothing in one page: its name, the database it keeps its data in, its tables, a screen for each table and its menu. Each stage only describes; nothing is written until **Create**, which runs the work step by step and shows each step as it goes. The application then opens in the [Studio](./studio.md#studio), where everything it holds is edited like any other application.

Access: **Liberty Next → Build → New application**, or **A new application** on [Overview](./studio.md#overview). Superusers and developers (`liberty:develop` — see [Developers](build/secure/developers.md)).

---

## At a glance

<svg viewBox="0 0 1320 490" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nap-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nap-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nap-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nap-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="448" rx="14" fill="url(#nap-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">New application</text>
  <rect x="1006" y="34" width="74" height="22" rx="5" fill="url(#nap-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1043.0" y="48.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Create</text>
  <text x="996" y="49" fill="#94a3b8" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">2 things to fix</text>
  <rect x="240.0" y="70" width="128.3" height="60" rx="9" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1.1"/>
  <rect x="249.0" y="78" width="16" height="16" rx="4" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="271.0" y="90" fill="#4a9eff" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">APPLICATION</text>
  <text x="250.0" y="108" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Orders</text>
  <text x="250.0" y="122" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">orders</text>
  <rect x="382.3" y="70" width="128.3" height="60" rx="9" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1.1"/>
  <rect x="391.3" y="78" width="16" height="16" rx="4" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="413.3" y="90" fill="#4a9eff" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DATABASE</text>
  <text x="392.3" y="108" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">A new database</text>
  <text x="392.3" y="122" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">on default's server</text>
  <line x1="368.3" y1="100.0" x2="381.3" y2="100.0" stroke="#475569" strokeWidth="1.2" markerEnd="url(#nap-flow)"/>
  <rect x="524.7" y="70" width="128.3" height="60" rx="9" fill="rgba(50,215,75,0.10)" stroke="#4ade80" strokeWidth="1.1"/>
  <rect x="533.7" y="78" width="16" height="16" rx="4" fill="rgba(50,215,75,0.10)" stroke="#4ade80" strokeWidth="1"/>
  <text x="555.7" y="90" fill="#4ade80" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TABLES</text>
  <text x="534.7" y="108" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">3 tables</text>
  <text x="534.7" y="122" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">2 made · 1 read</text>
  <line x1="510.7" y1="100.0" x2="523.7" y2="100.0" stroke="#475569" strokeWidth="1.2" markerEnd="url(#nap-flow)"/>
  <rect x="667.0" y="70" width="128.3" height="60" rx="9" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1.1"/>
  <rect x="676.0" y="78" width="16" height="16" rx="4" fill="rgba(50,215,75,0.10)" stroke="#4ade80" strokeWidth="1"/>
  <text x="698.0" y="90" fill="#4ade80" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SCREENS</text>
  <text x="677.0" y="108" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">3 screens</text>
  <text x="677.0" y="122" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">grid + form each</text>
  <line x1="653.0" y1="100.0" x2="666.0" y2="100.0" stroke="#475569" strokeWidth="1.2" markerEnd="url(#nap-flow)"/>
  <rect x="809.3" y="70" width="128.3" height="60" rx="9" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1.1"/>
  <rect x="818.3" y="78" width="16" height="16" rx="4" fill="rgba(168,85,247,0.10)" stroke="#c084fc" strokeWidth="1"/>
  <text x="840.3" y="90" fill="#c084fc" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MENU</text>
  <text x="819.3" y="108" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">3 entries</text>
  <text x="819.3" y="122" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">1 folder</text>
  <line x1="795.3" y1="100.0" x2="808.3" y2="100.0" stroke="#475569" strokeWidth="1.2" markerEnd="url(#nap-flow)"/>
  <rect x="951.7" y="70" width="128.3" height="60" rx="9" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1.1"/>
  <rect x="960.7" y="78" width="16" height="16" rx="4" fill="rgba(255,159,10,0.10)" stroke="#fb923c" strokeWidth="1"/>
  <text x="982.7" y="90" fill="#fb923c" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CREATE</text>
  <text x="961.7" y="108" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Review</text>
  <text x="961.7" y="122" fill="#fb923c" fontSize="8" fontFamily="system-ui, sans-serif">2 things to fix</text>
  <line x1="937.7" y1="100.0" x2="950.7" y2="100.0" stroke="#475569" strokeWidth="1.2" markerEnd="url(#nap-flow)"/>
  <rect x="240" y="150" width="250" height="300" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="170" fill="#64748b" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">TABLES</text>
  <text x="478" y="170" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">3</text>
  <rect x="248" y="182" width="234" height="40" rx="6" fill="rgba(74,158,255,0.14)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="258" y="198" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="ui-monospace, monospace">orders</text>
  <text x="258" y="213" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">new · 5 columns · key id</text>
  <rect x="248" y="228" width="234" height="40" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="258" y="244" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="ui-monospace, monospace">customers</text>
  <text x="258" y="259" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">from a file · 4 columns · key code</text>
  <rect x="248" y="274" width="234" height="40" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="258" y="290" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="ui-monospace, monospace">items</text>
  <text x="258" y="305" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">in the database · 6 columns · key itm_id</text>
  <rect x="250" y="328" width="77" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="288.5" y="342.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">+ New table</text>
  <rect x="250" y="356" width="82" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="291.0" y="370.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">From a file…</text>
  <rect x="338" y="356" width="112" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="394.0" y="370.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">From the database…</text>
  <rect x="502" y="150" width="578" height="300" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="514" y="170" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="ui-monospace, monospace">orders</text>
  <rect x="930" y="159" width="33" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="946.5" y="171.2" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">new</text>
  <rect x="996" y="157" width="72" height="20" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="1032.0" y="170.5" fill="#f87171" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Remove</text>
  <text x="514" y="190" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TABLE</text>
  <rect x="514" y="196" width="176" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="524" y="210.5" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">orders</text>
  <text x="700" y="190" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LABEL</text>
  <rect x="700" y="196" width="176" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="710" y="210.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Orders</text>
  <text x="886" y="190" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LABEL FR</text>
  <rect x="886" y="196" width="176" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="896" y="210.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Commandes</text>
  <rect x="514" y="232" width="554" height="24" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="524" y="247.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">COLUMN</text>
  <text x="616" y="247.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LABEL</text>
  <text x="712" y="247.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TYPE</text>
  <text x="830" y="247.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SIZE</text>
  <text x="882" y="247.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">KEY</text>
  <text x="922" y="247.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">REQ.</text>
  <text x="972" y="247.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LIST</text>
  <rect x="514" y="260" width="554" height="22" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="524" y="274.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">id</text>
  <text x="616" y="274.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Id</text>
  <text x="712" y="274.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Whole number</text>
  <text x="830" y="274.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <text x="882" y="274.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">☑</text>
  <text x="922" y="274.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <text x="972" y="274.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">—</text>
  <rect x="514" y="286" width="554" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="524" y="300.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">customer</text>
  <text x="616" y="300.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Customer</text>
  <text x="712" y="300.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Text</text>
  <text x="830" y="300.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">20</text>
  <text x="882" y="300.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <text x="922" y="300.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">☑</text>
  <text x="972" y="300.5" fill="#4a9eff" fontSize="9" fontFamily="system-ui, sans-serif">customers</text>
  <rect x="514" y="312" width="554" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="524" y="326.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">ordered_on</text>
  <text x="616" y="326.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Ordered on</text>
  <text x="712" y="326.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Date</text>
  <text x="830" y="326.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <text x="882" y="326.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <text x="922" y="326.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">☑</text>
  <text x="972" y="326.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">—</text>
  <rect x="514" y="338" width="554" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="524" y="352.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">amount</text>
  <text x="616" y="352.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Amount</text>
  <text x="712" y="352.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Decimal number</text>
  <text x="830" y="352.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">15,2</text>
  <text x="882" y="352.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <text x="922" y="352.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <text x="972" y="352.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">—</text>
  <rect x="514" y="364" width="554" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="524" y="378.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">status</text>
  <text x="616" y="378.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Status</text>
  <text x="712" y="378.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Text</text>
  <text x="830" y="378.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">10</text>
  <text x="882" y="378.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <text x="922" y="378.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <text x="972" y="378.5" fill="#4a9eff" fontSize="9" fontFamily="system-ui, sans-serif">Values…</text>
  <text x="514" y="402" fill="#4a9eff" fontSize="9" fontFamily="system-ui, sans-serif">+ a column</text>
  <rect x="20" y="76" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="91" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Six stages</text>
  <text x="30" y="104" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a click opens one; orange: to fix</text>
  <line x1="200" y1="93.0" x2="240" y2="100" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nap-arrow)"/>
  <rect x="20" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The tables</text>
  <text x="30" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">new, from a file, read</text>
  <line x1="200" y1="217.0" x2="248" y2="220" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nap-arrow)"/>
  <rect x="20" y="392" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="407" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Three ways to add one</text>
  <text x="30" y="420" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">typed, a file, the database</text>
  <line x1="200" y1="409.0" x2="250" y2="340" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nap-arrow)"/>
  <rect x="1120" y="30" width="190" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="45" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Create</text>
  <text x="1130" y="58" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">runs every step, one by one</text>
  <line x1="1120" y1="47.0" x2="1080" y2="45" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nap-arrow)"/>
  <rect x="1120" y="200" width="190" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Labels per language</text>
  <text x="1130" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">table and columns</text>
  <line x1="1120" y1="217.0" x2="1060" y2="204" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nap-arrow)"/>
  <rect x="1120" y="330" width="190" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A column's list</text>
  <text x="1130" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">another table, or fixed values</text>
  <line x1="1120" y1="347.0" x2="1050" y2="297" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nap-arrow)"/>
</svg>

---

## The six stages \{#stages\}

The stages are drawn as a strip of cards; a click on a card opens its stage, in any order. Each card says what its stage holds — *3 tables · 2 made · 1 read*, *A new database on default's server* — and turns orange while something in it must be corrected.

| # | Stage | Holds |
|---|---|---|
| 1 | **Application** | Its name, in each language, and its id. |
| 2 | **Database** | Where its data lives: a new PostgreSQL database, a pool that exists, or another database. |
| 3 | **Tables** | Its tables: new ones typed here, ones started from a file, ones read from the database. |
| 4 | **Screens** | A screen per table, ticked or not. |
| 5 | **Menu** | The menu's entries, in the order given, at the top or in folders. |
| 6 | **Create** | What remains to fix, then what Create will do — and, once started, each step as it runs. |

The header says how many things are left to fix (*2 things to fix*); **Create** stays greyed out until there are none. Leaving the page with something described asks first.

---

## 1 · Application \{#application\}

| Field | Description |
|---|---|
| **Name** | What users see in the application list — *Orders*. |
| **Id** | Lower case: its connector, its menu and its permissions are named by it. It follows the name until it is typed, and is refused when a connector or a menu already has it. |
| **In the other languages** | The name in each other language of the installation. Left blank, the name above is shown. |

---

## 2 · Database \{#database\}

Three cards say where the data lives.

| Card | What happens | Fields |
|---|---|---|
| **A new database** | Created on the PostgreSQL server of an admin pool: its account, its database, a read-only account if wanted. Its pool is added. | **Admin pool** (a PostgreSQL pool allowed to create databases and accounts — `default` when the installation has it), **Database** and **Account** (both follow the id), **Password** (generated, can be changed), **Read-only account** (ticked: its name, `<database>_read` by default, and its password). |
| **A pool that exists** | The application works on a pool of the installation. On a PostgreSQL pool, its database is created when missing; otherwise it is used as it is. | **Pool**; on PostgreSQL, **Its database** — *Create it when missing*: the database and account its address names, with its password, on the same server as the **Admin pool** picked below, with a read-only account if wanted. |
| **Another database** | Oracle, SQL Server, Db2…: a new pool on it, edited in the form of the Pools page — database, account, schemas, database links, tuning — with **Test connection**. Its tables are read or created. | **Pool name** (follows the id), then the pool's form. |

See [A new database](./connectors.md#new-database) for the same creation from **Liberty Next → Administer → Pools**.

---

## 3 · Tables \{#tables\}

The application's tables are listed on the left, each with where it comes from (*new*, *from a file*, *in the database*), its number of columns and its key; the picked one is edited beside the list. Three buttons under the list add a table.

| Button | The table |
|---|---|
| **New table** | Asks its name in the database (lower case), then starts empty: its columns are typed here. |
| **From a file…** | An `xlsx` or `csv` file: the first row names the columns, a few rows tell their types. The first column is the key when its values are all present and all different. **Its rows** — *Load the rows of …* — loads every row once the table is made (every row or none). |
| **From the database…** | Offered on **A pool that exists**: a table of that pool, its schema then the table, read as the database has it — **Read it**. Its name, its columns and their types are kept; it is never created. |

**Remove** takes a table out of the application; a list of another table that read it is removed with it.

### A table's settings \{#table\}

| Field | Description |
|---|---|
| **Table** | Its name in the database. Fixed for a table read from the database. |
| **Label**, **Label** in each other language | What the screen and the menu call it. |
| **Its rows** | A table from a file: load its rows once it is made. |
| **Schema** | A table read from the database: the schema it was read in. |

### Its columns \{#columns\}

One line per column; **+ a column** adds one, the bin removes one.

| Column | Description |
|---|---|
| **Column** | Its name in the database: lower-case letters, digits and `_`. |
| **Label**, **Label** in each other language | What the grid and the record form call it. Blank: the name, made readable. |
| **Type** | *Text*, *Whole number*, *Large whole number*, *Decimal number*, *Date*, *Date and time*, *Yes / no*, *Long text*. |
| **Size** | A text's length (`255`), a decimal's digits and decimals (`15,2`). |
| **Key** | Part of the table's key. A table without a key gets a grid and a form to add rows: a row is not changed afterwards. |
| **Required** | A value must be given. |
| **List** | The values the field takes: another table of the application (its key is the value), or **Values…** typed here (`open, closed`). |

A table read from the database keeps its names and types — the database has them: only its labels, its key and its lists are set here.

---

## 4 · Screens \{#screens\}

One card per table, ticked by default: *a grid and its form, 5 columns*. A ticked table gets a screen — its grid and its record form, every column, the keys first — and a menu entry. A table left unticked still gets its read and write statements and its labels, so that a list of another table can read it.

---

## 5 · Menu \{#menu\}

The menu is named after the application. It holds one entry per screen, in the order given here — **Up** / **Down** on each line —, each **At the top** or in a folder. **A folder** adds one; its name is typed in each language. A folder no entry uses is not created. With no screen ticked, the menu is made empty.

Who may open the application is not set here: it is given in **Liberty Next → Administer → Access**, where a role may open several applications — see [Roles & permissions](./build/secure/roles-and-permissions.md).

---

## 6 · Create \{#create\}

Before it runs, the stage lists what remains to fix — each line opens its stage — and what **Create** will do, one line per step. **Create**, in the page header, runs them one after the other:

| Step | When |
|---|---|
| *Database orders and its account orders* | **A new database**. |
| *The database of …, when missing* | **A pool that exists** with *Create it when missing*. |
| *Pool orders, connector and menu orders* | Always: the application's pool (unless it exists), its connector and its menu — each file kept in the [configuration history](./configuration/config-history.md) first —, then the configuration is reloaded. |
| *Table orders created (5 columns)* | Each new table and each table from a file. |
| *Rows of customers.xlsx loaded into customers* | A table from a file whose rows are to be loaded. |
| *orders: its read · add · change · delete, labels, screen and menu entry* | Each table: its statements, its dictionary entries (its lists among them) and, when ticked, its screen and its menu entry. |

<svg viewBox="0 0 1200 254" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nac-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nac-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nac-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nac-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="224" rx="14" fill="url(#nac-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">WHAT IS DONE, STEP BY STEP</text>
  <text x="244" y="70" fill="#4ade80" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">✓</text>
  <text x="264" y="70" fill="#4ade80" fontSize="10" fontFamily="system-ui, sans-serif">Database orders and its account orders</text>
  <text x="264" y="85" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">4 statement(s) run</text>
  <text x="244" y="106" fill="#4ade80" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">✓</text>
  <text x="264" y="106" fill="#4ade80" fontSize="10" fontFamily="system-ui, sans-serif">Pool orders, connector and menu orders</text>
  <text x="244" y="129" fill="#4ade80" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">✓</text>
  <text x="264" y="129" fill="#4ade80" fontSize="10" fontFamily="system-ui, sans-serif">Table orders created (5 columns)</text>
  <text x="244" y="152" fill="#4ade80" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">✓</text>
  <text x="264" y="152" fill="#4ade80" fontSize="10" fontFamily="system-ui, sans-serif">Rows of customers.xlsx loaded into customers</text>
  <text x="264" y="167" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">212 row(s) loaded</text>
  <text x="244" y="188" fill="#4a9eff" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">●</text>
  <text x="264" y="188" fill="#4a9eff" fontSize="10" fontFamily="system-ui, sans-serif">orders: its read · add · change · delete, labels, screen and menu entry</text>
  <text x="244" y="211" fill="#64748b" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">○</text>
  <text x="264" y="211" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">items: its read · add · change · delete, labels, screen and menu entry</text>
  <rect x="20" y="60" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="75" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Done</text>
  <text x="30" y="88" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">with what the server said</text>
  <line x1="200" y1="77.0" x2="242" y2="66" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nac-arrow)"/>
  <rect x="20" y="190" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="205" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Running</text>
  <text x="30" y="218" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">one call at a time</text>
  <line x1="200" y1="207.0" x2="242" y2="186" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nac-arrow)"/>
  <rect x="1000" y="181" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="196" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Waiting</text>
  <text x="1010" y="209" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a failure stops the rest</text>
  <line x1="1000" y1="198.0" x2="662.0" y2="207" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nac-arrow)"/>
</svg>

Each line shows its state as it runs — done (with what the server said: *4 statement(s) run*, *212 row(s) loaded*), running, waiting — and the strip counts the steps done. While Create runs, the other stages show what was asked, read-only.

A step that fails stops the run there, with the server's message. What was done before is kept and said — *Stopped. Done before and kept (nothing is undone): …* —; the rest is not run. Once the application's base is made, **Open in the Studio** is offered even after a failure, to finish the work there.

When every step is done — *Orders is ready.* — **Open in the Studio** opens the new application on its map.

---

## Access \{#access\}

The page is for superusers and developers, like the rest of the **Liberty Next** workspace; a developer does not make an application on one of Liberty's own pools — see [Developers](build/secure/developers.md). The new application then appears in the application list for the users whose roles give its menu entries.

---

## Tips & best practices \{#tips\}

- Start from a spreadsheet the team already keeps: **From a file…** gives the columns and their types, and *Load the rows* brings the data in the same run.
- Set each column's **List** here rather than later: it becomes the dropdown of the record form and the filter of the grid.
- Give a key to every table that is edited; a table without one only takes new rows.
- For a single screen on a table that already exists, the [Screen Assistant](./build/screen-assistant.md) is quicker.
- After Create, check the application in the [Studio](./studio.md#studio) and give it to a role in **Access**.

---

## Related

- [Overview and Studio](./studio.md) — where an application is seen whole and edited in place.
- [Connectors](./connectors.md#pools) — pools and the databases they reach.
- [Table structure](./table-structure.md) — a table's columns changed later.
- [Apps](./apps/overview.md) — what an application is made of.
