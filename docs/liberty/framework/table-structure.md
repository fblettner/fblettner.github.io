---
title: A table's structure
description: "Liberty Next → Data → Connectors → a table → Structure: the columns and indexes of a table the application owns, declared in the configuration — checked against the database, created or completed without losing data, read from an existing table, loaded from a spreadsheet or a CSV file — and the tables an installed application creates itself, shown read-only."
keywords: [Liberty Next, table structure, declared table, columns, indexes, primary key, ALTER TABLE, CREATE TABLE, liberty-admin migrate, seed data, load a file, xlsx, csv, PostgreSQL, Oracle, SQL Server]
---

# A table's structure

A table of a SQL connector can carry its **structure** — its columns and indexes — when it belongs to the application: a table of settings, of references, of results that no other system creates. The framework then creates the table in the database and keeps it up to date: a missing column or index is added, a text or a number widened, on demand from the table's **Structure** stage and at each `liberty-admin migrate`. Nothing is ever dropped, narrowed or retyped by itself. A table without a structure — a JD Edwards table, a table of another system — is never touched.

Open it from **Liberty Next → Data → Connectors** → a SQL connector → **Tables** → a table → the **Structure** stage, between **General** and **Read**.

---

## At a glance

<svg viewBox="0 0 1320 726" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="tst-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="tst-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="tst-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="tst-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="686" rx="14" fill="url(#tst-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="44" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="ui-monospace, monospace">customers</text>
  <text x="320" y="44" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">· connector crm</text>
  <rect x="240" y="58" width="80" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="74" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">General</text>
  <rect x="326" y="58" width="270" height="40" rx="8" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="336" y="74" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Structure</text>
  <text x="336" y="89" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">5 column(s) · created and widened by the framework</text>
  <rect x="602" y="58" width="110" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="612" y="74" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Read</text>
  <text x="612" y="89" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">set</text>
  <rect x="718" y="58" width="120" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="728" y="74" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Update</text>
  <text x="728" y="89" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">set</text>
  <rect x="844" y="58" width="110" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="854" y="74" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Insert</text>
  <text x="854" y="89" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">set</text>
  <rect x="960" y="58" width="110" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="970" y="74" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Delete</text>
  <text x="970" y="89" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">set</text>
  <line x1="220" y1="108" x2="1100" y2="108" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="126" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">The table the application owns: the framework creates it, adds a missing column or index, widens a text or a number — on demand here</text>
  <text x="240" y="139" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">and at each upgrade (liberty-admin migrate). Nothing is dropped, narrowed or retyped by itself.</text>
  <text x="240" y="163" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Database</text>
  <rect x="294.56" y="150" width="150" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="304.56" y="164.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">crm_test  ▾</text>
  <text x="456.56" y="164" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Checked, applied, read and loaded on this one. An upgrade (liberty-admin migrate) applies the structure to every database of the connector.</text>
  <rect x="240" y="178" width="220" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="192.5" fill="#475569" fontSize="10" fontFamily="ui-monospace, monospace">customers</text>
  <rect x="468" y="178" width="200" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="478" y="192.5" fill="#475569" fontSize="8.5" fontFamily="system-ui, sans-serif">Schema (empty: the connection's)</text>
  <text x="240" y="222" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Columns</text>
  <text x="246" y="242" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NAME</text>
  <text x="366" y="242" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TYPE</text>
  <text x="506" y="242" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SIZE / DIGITS</text>
  <text x="590" y="242" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DECIMALS</text>
  <text x="660" y="242" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">KEY</text>
  <text x="708" y="242" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">REQUIRED</text>
  <text x="778" y="242" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DEFAULT</text>
  <text x="878" y="242" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DICTIONARY ITEM</text>
  <text x="1006" y="242" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif"></text>
  <rect x="243" y="250" width="112" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="253" y="263.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">customer_id</text>
  <rect x="363" y="250" width="132" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="373" y="263.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Large whole number  ▾</text>
  <rect x="668" y="255" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M670.5,260.5 L672.8,262.8 L676.8,258" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="685" y="264" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="716" y="255" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M718.5,260.5 L720.8,262.8 L724.8,258" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="733" y="264" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="775" y="250" width="92" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="785" y="263.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="875" y="250" width="120" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="885" y="263.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">CUSTOMER_ID</text>
  <text x="1006" y="264" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">↑  ↓  🗑</text>
  <rect x="243" y="274" width="112" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="253" y="287.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">name</text>
  <rect x="363" y="274" width="132" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="373" y="287.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Text  ▾</text>
  <rect x="503" y="274" width="76" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="513" y="287.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">120</text>
  <rect x="587" y="274" width="62" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="597" y="287.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="668" y="279" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="685" y="288" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="716" y="279" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M718.5,284.5 L720.8,286.8 L724.8,282" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="733" y="288" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="775" y="274" width="92" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="785" y="287.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="875" y="274" width="120" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="885" y="287.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">NAME</text>
  <text x="1006" y="288" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">↑  ↓  🗑</text>
  <rect x="243" y="298" width="112" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="253" y="311.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">country</text>
  <rect x="363" y="298" width="132" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="373" y="311.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Text  ▾</text>
  <rect x="503" y="298" width="76" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="513" y="311.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">2</text>
  <rect x="587" y="298" width="62" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="597" y="311.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="668" y="303" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="685" y="312" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="716" y="303" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="733" y="312" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="775" y="298" width="92" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="785" y="311.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">FR</text>
  <rect x="875" y="298" width="120" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="885" y="311.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">COUNTRY</text>
  <text x="1006" y="312" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">↑  ↓  🗑</text>
  <rect x="243" y="322" width="112" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="253" y="335.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">credit_limit</text>
  <rect x="363" y="322" width="132" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="373" y="335.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Decimal number  ▾</text>
  <rect x="503" y="322" width="76" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="513" y="335.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">15</text>
  <rect x="587" y="322" width="62" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="597" y="335.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">2</text>
  <rect x="668" y="327" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="685" y="336" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="716" y="327" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="733" y="336" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="775" y="322" width="92" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="785" y="335.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">0</text>
  <rect x="875" y="322" width="120" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="885" y="335.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace"></text>
  <text x="1006" y="336" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">↑  ↓  🗑</text>
  <rect x="243" y="346" width="112" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="253" y="359.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">created_at</text>
  <rect x="363" y="346" width="132" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="373" y="359.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Date and time  ▾</text>
  <rect x="668" y="351" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="685" y="360" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="716" y="351" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="733" y="360" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="775" y="346" width="92" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="785" y="359.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="875" y="346" width="120" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="885" y="359.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace"></text>
  <text x="1006" y="360" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">↑  ↓  🗑</text>
  <rect x="240" y="372" width="92" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="286.0" y="385.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Add a column</text>
  <text x="240" y="410" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Indexes</text>
  <rect x="240" y="418" width="200" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="431.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">customers_ix1</text>
  <rect x="448" y="418" width="340" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="458" y="431.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">country</text>
  <rect x="800" y="423" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="817" y="432" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Unique</text>
  <rect x="240" y="444" width="92" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="286.0" y="457.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Add an index</text>
  <rect x="240" y="476" width="135" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="307.5" y="490.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Preview the changes</text>
  <rect x="383" y="476" width="159" height="22" rx="5" fill="url(#tst-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="462.5" y="490.5" fill="#e2e8f0" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">▶ Apply to the database</text>
  <rect x="550" y="476" width="141" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="620.5" y="490.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Write the statements</text>
  <rect x="699" y="476" width="170" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="784.0" y="490.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Read it from the database</text>
  <rect x="877" y="476" width="141" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="947.5" y="490.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Forget the structure</text>
  <rect x="240" y="510" width="840" height="62" rx="8" fill="rgba(255,159,10,0.08)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="252" y="527" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">2 statement(s) bring customers to what is declared.</text>
  <text x="260" y="543" fill="#fb923c" fontSize="9" fontFamily="system-ui, sans-serif">• country: 3 characters in the database, 2 declared — a column is not narrowed</text>
  <text x="252" y="560" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Kept, not declared: legacy_code.</text>
  <rect x="240" y="580" width="840" height="44" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="597" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">ALTER TABLE customers ADD credit_limit NUMERIC(15, 2) DEFAULT 0;</text>
  <text x="252" y="614" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">CREATE INDEX customers_ix1 ON customers (country)</text>
  <text x="240" y="646" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Load a file</text>
  <text x="240" y="661" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">A spreadsheet or a delimited file, its first row naming the columns: every row goes in, or none.</text>
  <rect x="240" y="670" width="260" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="684.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">customers.xlsx</text>
  <rect x="512" y="676" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="529" y="685" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Empty the table first</text>
  <rect x="648.84" y="670" width="80" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="688.84" y="684.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">⤒ Load</text>
  <rect x="20" y="60" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="75" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Structure stage</text>
  <text x="30" y="88" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">between General and Read</text>
  <line x1="200" y1="77.0" x2="326" y2="78" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#tst-arrow)"/>
  <rect x="20" y="176" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="191" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Name in the database</text>
  <text x="30" y="204" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">empty: the table's own</text>
  <line x1="200" y1="193.0" x2="240" y2="189" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#tst-arrow)"/>
  <rect x="20" y="266" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="281" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Columns</text>
  <text x="30" y="294" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">type, size, key, required, default</text>
  <line x1="200" y1="283.0" x2="243" y2="280" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#tst-arrow)"/>
  <rect x="20" y="404" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="419" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Indexes</text>
  <text x="30" y="432" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">name, columns, unique</text>
  <line x1="200" y1="421.0" x2="240" y2="428" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#tst-arrow)"/>
  <rect x="20" y="520" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="535" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Refused, and why</text>
  <text x="30" y="548" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">narrower, retyped, key changed</text>
  <line x1="200" y1="537.0" x2="260" y2="540" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#tst-arrow)"/>
  <rect x="20" y="656" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="671" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Load a file</text>
  <text x="30" y="684" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">xlsx / csv, all rows or none</text>
  <line x1="200" y1="673.0" x2="240" y2="681" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#tst-arrow)"/>
  <rect x="1120" y="266" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="281" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Dictionary item</text>
  <text x="1130" y="294" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">label and rules of the column</text>
  <line x1="1120" y1="283.0" x2="912" y2="280" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#tst-arrow)"/>
  <rect x="20" y="470" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="485" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Preview the changes</text>
  <text x="30" y="498" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">reads only, says what is missing</text>
  <line x1="200" y1="487.0" x2="240" y2="487" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#tst-arrow)"/>
  <rect x="1120" y="414" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="429" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Apply to the database</text>
  <text x="1130" y="442" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">statements shown, one transaction</text>
  <line x1="1120" y1="431.0" x2="462.5" y2="476" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#tst-arrow)"/>
  <rect x="1120" y="516" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="531" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Read it from the database</text>
  <text x="1130" y="544" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a table already there</text>
  <line x1="1120" y1="533.0" x2="784.0" y2="498" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#tst-arrow)"/>
  <rect x="1120" y="580" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="595" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The statements</text>
  <text x="1130" y="608" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">in the database's own dialect</text>
  <line x1="1120" y1="597.0" x2="1080" y2="602" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#tst-arrow)"/>
  <rect x="1120" y="120" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Database</text>
  <text x="1130" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">when the connector has several</text>
  <line x1="1120" y1="137.0" x2="432.56" y2="156" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#tst-arrow)"/>
</svg>

---

## Three kinds of table \{#kinds\}

The stage card says which kind the table is, and the stage shows what fits:

| The card says | The table | The stage shows |
|---|---|---|
| *not the application's* | Declares no structure: the framework never creates nor changes it (a JD Edwards table, a table of another system). | A short explanation, **Declare its structure** and **Read it from the database**. |
| *N column(s) · created and widened by the framework* | Declares its structure. | The editor of the columns and indexes, the buttons that compare and apply it, and **Load a file**. |
| *N column(s) · owned by nomasx1* | Belongs to an installed application, which creates and changes it at each of its upgrades. | Its columns and indexes, read-only — see [An application's own tables](#owned). |

---

## Declare a structure \{#declare\}

Two ways to start:

- **Declare its structure** starts from one column, `id`, a **Large whole number** that is the key.
- **Read it from the database** fills the structure from the table the database already has — its columns, their types and sizes, the key, the indexes. The usual way for a table created by hand or by a script, whose structure the framework should look after.

Above the columns, two fields:

| Field | Effect |
|---|---|
| **Its name in the database (empty: the table's own name)** | The name of the table in the database, when it differs from the table's name in the connector. |
| **Schema (empty: the connection's)** | The database schema the table is in. Empty, the schema the pool's account works in. |

The structure is saved with the connector by **Save** on the Connectors page. Declaring, changing or forgetting it changes nothing in the database by itself: [Apply to the database](#apply) does, and so does the next `liberty-admin migrate`.

### Columns \{#columns\}

| Column | Effect |
|---|---|
| **Name** | The column's name in the database: letters, digits and `_`, starting with a letter. |
| **Type** | **Text**, **Whole number**, **Large whole number**, **Decimal number**, **Date**, **Date and time**, **Yes / no**, **Long text** — written in each database's own type. |
| **Size / digits** | A **Text**: the most characters it holds, 255 when empty (4,000 at most). A **Decimal number**: its digits in all (38 at most); empty, as many as the database allows. |
| **Decimals** | A **Decimal number**: the digits after the decimal point. |
| **Key** | Part of the table's primary key. A key column is always required. No automatic numbering: a key value comes from the data or from a sequence, as the screens expect. |
| **Required** | The column may not be left empty. |
| **Default** | The value written when a row gives none — a number as digits, a text as it is. |
| **Dictionary item** | The [dictionary](./dictionary.md) entry that names and formats the column in the screens. |

The arrows move a column up or down; the bin removes it from the structure — not from the database. **Add a column** adds a **Text** column at the end.

### Indexes \{#indexes\}

Each index has a **Name** (offered as `<table>_ix1`, `<table>_ix2`…), its **Columns, separated by commas**, in order, and **Unique** when no two rows may share the same values. **Add an index** adds one.

### Checks \{#checks\}

A banner lists what keeps the structure from being compared or applied, and the buttons stay disabled until it is fixed:

| Message | Cause |
|---|---|
| *Declare at least one column.* | The structure has no column. |
| *Column X: letters, digits and _ only.* | A column name is empty or holds another character. |
| *Column X is declared twice.* | Two columns have the same name (case ignored). |
| *Index X: give it a name and columns of the table.* | An index has no name, no column, or a column the structure does not declare. |

---

## Compare and apply \{#apply\}

| Button | Effect |
|---|---|
| **Preview the changes** | Compares the structure, as it is on the page — saved or not — with the table in the connector's database, and shows the statements that would bring it there. Reads only. |
| **Apply to the database** | Shows the same statements in a confirmation; once confirmed, runs them in one transaction — all of them or none. |

The answer is a banner, with the statements beneath it:

- *customers is as declared: nothing to do.*
- *customers does not exist: 3 statement(s) create it.* — the table with its key, then its indexes.
- *2 statement(s) bring customers to what is declared.*
- *customers: 2 statement(s) applied.*

The statements are written in the dialect of the connector's database — PostgreSQL, Oracle, SQL Server, Db2, MySQL, MariaDB… The structure is read, compared and applied the same way on each of them, Oracle in thick mode included. On SQLite, which does not enforce a column's size, nothing is widened.

### Several databases \{#database\}

When the connector serves several databases — [a connector on several databases](./connectors.md#multi-pool) —, a **Database** picker appears under the stage's explanation, set to the connector's own pool at first: *Checked, applied, read and loaded on this one.* **Preview the changes**, **Apply to the database**, **Read it from the database** and **Load a file** work on the database picked. `liberty-admin migrate` applies the structure to every database of the connector.

### What is done \{#done\}

| In the structure | In the database |
|---|---|
| A table the database lacks | Created, with its key and indexes. |
| A column the table lacks | Added. A required column also needs a **Default**: a table that already has rows would refuse it. |
| A **Text** given a larger size | Widened. |
| A **Decimal number** given more digits | Widened. |
| A column unticked **Required** | Made optional. |
| An index the table lacks | Created. |

### What is refused \{#refused\}

A change that could lose data or fail on the rows already there is not made. The banner lists it with the reason, and the rest is applied:

| Change | Reason given |
|---|---|
| A column narrowed — fewer characters or fewer digits | *a column is not narrowed* / *a number is not narrowed* |
| A column given another type | *a type is not changed* — except a **Whole number** column of the database declared as **Large whole number** or **Decimal number**, which is accepted as it is. |
| A column the database lets empty, declared **Required** | *made required by hand once every row has a value* |
| A new **Required** column without a **Default** | *a new column that may not be empty needs a default* |
| Another primary key | *a key is not changed* |

A column the database has and the structure does not declare is kept, and said: *Kept, not declared: legacy_code.* Such a change is made by hand on the database — then **Read it from the database** brings the structure in line.

---

## Write the statements \{#statements\}

**Write the statements** writes the table's four statements — **Read**, **Update**, **Insert**, **Delete** — from its columns, with the conventions the screens use: upper-case parameters (`:NAME`), and a row found by its key's original value (`:CUSTOMER_ID_ORIGINAL`). The write statements are marked writable. A table without a key gets the **Read** only. When the table already has statements, a confirmation names those that will be replaced.

---

## Forget the structure \{#forget\}

**Forget the structure** removes the declaration from the connector, after a confirmation. The table stays in the database as it is; the framework neither creates nor changes it.

---

## Load a file \{#load\}

**Load a file**, at the bottom of the stage, fills the table from a spreadsheet (`.xlsx`, `.xlsm`) or a delimited file (`.csv`, `.txt`, `.tsv`) — reference values, a first set of settings:

- the first row names the columns; each column of the file goes into the table's column of the same name, its values converted to the column's type;
- every row goes in, or none: the first line that cannot be read stops the load and is named — *customers.csv, line 42: … — nothing was loaded*;
- **Empty the table first** deletes the table's rows before loading, in the same transaction;
- the table must exist in the database — apply its structure first; a file of more than 200,000 rows is refused.

The answer gives the rows loaded and the columns they filled: *1,240 row(s) loaded (customer_id, name, country).* For a file that comes back every day or every month, a Nomaflow job with a [`file_load` step](../nomaflow/steps.md#file-load) is the tool: rejects kept, partitions, a watched folder.

---

## An application's own tables \{#owned\}

An installed application — Nomasx-1, Nomajde — creates and changes its own tables at each of its upgrades. On a connector that reaches the database of such an application, a table it owns shows, in its **Structure** stage, the columns the application gives it — **Name**, **Type**, **Key**, **Required** — and its indexes, read-only, under the banner *The application nomasx1 owns this table…*. To change such a table, change the application: a structure declared on top of it would compete with its upgrades.

**Write the statements** and **Load a file** stay available on these tables.

---

## At each upgrade \{#migrate\}

`liberty-admin migrate` — run by every upgrade, `./liberty upgrade` and `liberty-ops upgrade` — applies every declared table on each database of its connector, as **Apply to the database** does: the missing tables are created, what they lack is added, the refused changes are listed. `--dry-run` lists the tables that would change without touching them. A table that fails does not stop the others. When the command is limited to one application (`--app`), the declared tables are left aside. See [Schema migrations](../installation/upgrading.md#migrations) and the [CLI](../references/cli.md#migrate).

---

## Under the hood \{#under-the-hood\}

The structure is saved with the table in `connectors.toml`, under the table's `structure`. The Structure stage is the way to edit it.

---

## Access \{#access\}

The Connectors page belongs to the Liberty Next workspace: superusers and developers (`liberty:develop`); a developer never reaches the tables of Liberty's own pools — see [Developers](build/secure/developers.md). The server checks it on each call — preview, apply, read, load.

---

## Tips & best practices \{#tips\}

- **Start from the database**: for a table that already exists, **Read it from the database** gives the exact columns and key; then adjust.
- **Preview before applying**, on each database of the connector — pick it in **Database**: a table may differ from one database to another.
- **Give a required column a default** when the table already has rows — or add it optional, fill it, then make it required by hand.
- **Fill the Dictionary item** of each column: the screens then show its label and format without more work.
- **Load reference values with Load a file** once; for a file that keeps coming, use a Nomaflow job.

---

## Related

- [Connectors](./connectors.md#list-beside) — a table's stages and statements.
- [A new database](./connectors.md#new-database) — the database the tables are created in.
- [Dictionary](./dictionary.md) — the labels and formats of the columns.
- [Upgrading](../installation/upgrading.md#migrations) — what `liberty-admin migrate` applies.
