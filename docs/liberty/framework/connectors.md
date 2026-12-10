---
title: Connectors
description: "A connector is how Liberty Next reaches a data source: a SQL connector holds the named queries of a database pool, an API connector the named endpoints of a web API, its server an HTTP server pool. Pools — databases, HTTP servers, LDAP directories — are set up in Liberty Next → Administer → Pools; connectors in Liberty Next → Data → Connectors."
keywords: [Liberty Next, connector, SQL, API, pool, HTTP server, LDAP directory, Active Directory, named query, endpoint, tables, queries, sequences, lookups, permissions, multi-pool, environments, acting user, X-Acting-User, signing key, create database, optional schema names, Oracle thick]
---

# Connectors

A **connector** is how Liberty Next reaches a data source. Every screen, chart, dashboard, action, job step and assistant answer names the connector and the query — or the endpoint — it uses.

| Type | Reaches | Holds |
|---|---|---|
| **SQL** | A database, through a [pool](#pools). | Named **queries**, in four kinds: tables, queries, sequences, lookups. |
| **API** | A web API (REST, JSON), through an [HTTP server pool](#pool-http) or its own address. | Named **endpoints**: method, path, headers, body, response mapping. |

A connector with a menu and **Show in the application list** on is an **app**, picked in the switcher — see [Apps](./apps/overview.md).

---

## At a glance

<svg viewBox="0 0 1320 440" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="cnp-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="cnp-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="cnp-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="cnp-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="10" width="880" height="415" rx="14" fill="url(#cnp-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="238" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Connectors</text>
  <rect x="784" y="32" width="83" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="825.5" y="46.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Connector</text>
  <rect x="873" y="32" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="903.5" y="46.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Discard</text>
  <rect x="940" y="32" width="44" height="22" rx="5" fill="url(#cnp-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="962.0" y="46.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save</text>
  <rect x="990" y="32" width="94" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1037.0" y="46.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Reload config</text>
  <line x1="220" y1="66" x2="1100" y2="66" stroke="#1f2937" strokeWidth="1"/>
  <rect x="236" y="80" width="196" height="330" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="244" y="88" width="180" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="254" y="102.5" fill="#475569" fontSize="9" fontFamily="system-ui, sans-serif">⌕  filter 4…</text>
  <text x="246" y="126" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">APPS</text>
  <rect x="244" y="134" width="180" height="36" rx="6" fill="rgba(74,158,255,0.08)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="254" y="156.0" fill="#4a9eff" fontSize="10" fontFamily="system-ui, sans-serif">⛁</text>
  <text x="270" y="148" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="ui-monospace, monospace">crm</text>
  <text x="270" y="161" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">sql · 3 table(s) · 3 query(ies)…</text>
  <rect x="244" y="176" width="180" height="36" rx="6" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="254" y="198.0" fill="#4a9eff" fontSize="10" fontFamily="system-ui, sans-serif">⛁</text>
  <text x="270" y="190" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="ui-monospace, monospace">sales</text>
  <text x="270" y="203" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">sql · 2 table(s) · 4 query(ies)</text>
  <text x="246" y="230" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DATA SOURCES</text>
  <rect x="244" y="238" width="180" height="36" rx="6" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="254" y="260.0" fill="#4a9eff" fontSize="10" fontFamily="system-ui, sans-serif">◍</text>
  <text x="270" y="252" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="ui-monospace, monospace">erp_api</text>
  <text x="270" y="265" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">api · 12 endpoint(s)</text>
  <rect x="244" y="280" width="180" height="36" rx="6" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="254" y="302.0" fill="#4a9eff" fontSize="10" fontFamily="system-ui, sans-serif">⛁</text>
  <text x="270" y="294" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="ui-monospace, monospace">reporting</text>
  <text x="270" y="307" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">sql · 9 query(ies)</text>
  <rect x="444" y="80" width="640" height="330" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="458" y="104" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="ui-monospace, monospace">[connectors.crm]  ·  sql</text>
  <rect x="976" y="90" width="94" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1023.0" y="104.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Add queries</text>
  <rect x="456" y="118" width="112" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <rect x="465" y="127" width="15" height="15" rx="4" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="486" y="138" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SETTINGS</text>
  <text x="466" y="156" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">pool crm</text>
  <line x1="569" y1="143" x2="578" y2="143" stroke="#475569" strokeWidth="1" markerEnd="url(#cnp-flow)"/>
  <rect x="579" y="118" width="112" height="50" rx="8" fill="rgba(50,215,75,0.08)" stroke="#4ade80" strokeWidth="1.3"/>
  <rect x="588" y="127" width="15" height="15" rx="4" fill="rgba(50,215,75,0.08)" stroke="#4ade80" strokeWidth="1"/>
  <text x="609" y="138" fill="#4ade80" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TABLES</text>
  <text x="589" y="156" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">3 table(s)</text>
  <line x1="692" y1="143" x2="701" y2="143" stroke="#475569" strokeWidth="1" markerEnd="url(#cnp-flow)"/>
  <rect x="702" y="118" width="112" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <rect x="711" y="127" width="15" height="15" rx="4" fill="rgba(50,215,75,0.08)" stroke="#4ade80" strokeWidth="1"/>
  <text x="732" y="138" fill="#4ade80" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">QUERIES</text>
  <text x="712" y="156" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">3 query(ies)</text>
  <line x1="815" y1="143" x2="824" y2="143" stroke="#475569" strokeWidth="1" markerEnd="url(#cnp-flow)"/>
  <rect x="825" y="118" width="112" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <rect x="834" y="127" width="15" height="15" rx="4" fill="rgba(168,85,247,0.10)" stroke="#c084fc" strokeWidth="1"/>
  <text x="855" y="138" fill="#c084fc" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SEQUENCES</text>
  <text x="835" y="156" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">1 sequence(s)</text>
  <line x1="938" y1="143" x2="947" y2="143" stroke="#475569" strokeWidth="1" markerEnd="url(#cnp-flow)"/>
  <rect x="948" y="118" width="112" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <rect x="957" y="127" width="15" height="15" rx="4" fill="rgba(168,85,247,0.10)" stroke="#c084fc" strokeWidth="1"/>
  <text x="978" y="138" fill="#c084fc" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LOOKUPS</text>
  <text x="958" y="156" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">2 lookup(s)</text>
  <rect x="456" y="182" width="616" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="466" y="196.5" fill="#475569" fontSize="9" fontFamily="system-ui, sans-serif">⌕  filter 3…</text>
  <rect x="456" y="214" width="616" height="38" rx="6" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="468" y="230" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">customers</text>
  <text x="468" y="243" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Customers</text>
  <rect x="884" y="226" width="32" height="15" rx="3" fill="rgba(50,215,75,0.14)" stroke="rgba(50,215,75,0.45)" strokeWidth="1"/>
  <text x="900" y="237" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="ui-monospace, monospace">GET</text>
  <rect x="920" y="226" width="32" height="15" rx="3" fill="rgba(50,215,75,0.14)" stroke="rgba(50,215,75,0.45)" strokeWidth="1"/>
  <text x="936" y="237" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="ui-monospace, monospace">PUT</text>
  <rect x="956" y="226" width="32" height="15" rx="3" fill="rgba(50,215,75,0.14)" stroke="rgba(50,215,75,0.45)" strokeWidth="1"/>
  <text x="972" y="237" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="ui-monospace, monospace">POS</text>
  <rect x="992" y="226" width="32" height="15" rx="3" fill="rgba(50,215,75,0.14)" stroke="rgba(50,215,75,0.45)" strokeWidth="1"/>
  <text x="1008" y="237" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="ui-monospace, monospace">DEL</text>
  <rect x="1034" y="222" width="22" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1045.0" y="237" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⧉</text>
  <rect x="456" y="260" width="616" height="38" rx="6" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="468" y="276" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">deals</text>
  <text x="468" y="289" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Open deals</text>
  <rect x="884" y="272" width="32" height="15" rx="3" fill="rgba(50,215,75,0.14)" stroke="rgba(50,215,75,0.45)" strokeWidth="1"/>
  <text x="900" y="283" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="ui-monospace, monospace">GET</text>
  <rect x="920" y="272" width="32" height="15" rx="3" fill="rgba(50,215,75,0.14)" stroke="rgba(50,215,75,0.45)" strokeWidth="1"/>
  <text x="936" y="283" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="ui-monospace, monospace">PUT</text>
  <rect x="956" y="272" width="32" height="15" rx="3" fill="rgba(50,215,75,0.14)" stroke="rgba(50,215,75,0.45)" strokeWidth="1"/>
  <text x="972" y="283" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="ui-monospace, monospace">POS</text>
  <rect x="992" y="272" width="32" height="15" rx="3" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="1008" y="283" fill="#475569" fontSize="8" textAnchor="middle" fontFamily="ui-monospace, monospace">DEL</text>
  <rect x="1034" y="268" width="22" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1045.0" y="283" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⧉</text>
  <rect x="456" y="306" width="616" height="38" rx="6" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="468" y="322" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">activities</text>
  <text x="468" y="335" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Notes and calls</text>
  <rect x="884" y="318" width="32" height="15" rx="3" fill="rgba(50,215,75,0.14)" stroke="rgba(50,215,75,0.45)" strokeWidth="1"/>
  <text x="900" y="329" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="ui-monospace, monospace">GET</text>
  <rect x="920" y="318" width="32" height="15" rx="3" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="936" y="329" fill="#475569" fontSize="8" textAnchor="middle" fontFamily="ui-monospace, monospace">PUT</text>
  <rect x="956" y="318" width="32" height="15" rx="3" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="972" y="329" fill="#475569" fontSize="8" textAnchor="middle" fontFamily="ui-monospace, monospace">POS</text>
  <rect x="992" y="318" width="32" height="15" rx="3" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="1008" y="329" fill="#475569" fontSize="8" textAnchor="middle" fontFamily="ui-monospace, monospace">DEL</text>
  <rect x="1034" y="314" width="22" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1045.0" y="329" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⧉</text>
  <text x="458" y="366" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">Click a table: the list narrows to a column and the table opens beside it.</text>
  <rect x="20" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Apps and data sources</text>
  <text x="30" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">grouped by their menu</text>
  <line x1="200" y1="157.0" x2="244" y2="152" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cnp-arrow)"/>
  <rect x="20" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">What it holds</text>
  <text x="30" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">tables, queries, endpoints</text>
  <line x1="200" y1="317.0" x2="420" y2="266" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cnp-arrow)"/>
  <rect x="1120" y="40" width="190" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="55" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Page buttons</text>
  <text x="1130" y="68" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">save writes and reloads</text>
  <line x1="1120" y1="57.0" x2="962.0" y2="54" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cnp-arrow)"/>
  <rect x="1120" y="120" width="190" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Five stage cards</text>
  <text x="1130" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">each with its count</text>
  <line x1="1120" y1="137.0" x2="1054" y2="143" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cnp-arrow)"/>
  <rect x="1120" y="230" width="190" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A table, four statements</text>
  <text x="1130" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">read · update · insert · delete</text>
  <line x1="1120" y1="247.0" x2="994" y2="228" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cnp-arrow)"/>
  <rect x="1120" y="330" width="190" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Clone the table</text>
  <text x="1130" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">its four statements</text>
  <line x1="1120" y1="347.0" x2="1054" y2="314" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cnp-arrow)"/>
</svg>

---

## Liberty Next → Data → Connectors \{#page\}

The left list has a filter and two groups: **Apps** (connectors with a menu) and **Data sources** (the others). Each line says what the connector holds, each kind under its own name — `sql · 118 table(s) · 34 query(ies) · 19 sequence(s) · 14 lookup(s)`, `api · 68 endpoint(s)`. The page header holds **＋ Connector** (a name, the type SQL or API), **Discard** (drops the pending changes), **Save** (writes in `connectors.toml` only the connectors that changed — the others, the pools and the comments stay as written, and a save that changes nothing writes nothing — then applies the change without a restart) and **Reload config**. The picked connector opens on the right, its buttons in its header — **Find usages**, **Clone** (with its dictionary scope, screens, menu, charts and dashboards), **Rename** (every reference rewritten), **Delete** (with everything that belongs to it).

### Pools \{#pools\}

A pool is a connection of the installation, defined in **Liberty Next → Administer → Pools** and named by whatever uses it. What belongs to the installation — an address, an account, a password, a key — is set there once, and nowhere else. The beginning of its URL says what the pool reaches:

| Kind | URL | Named by |
|---|---|---|
| **A database** — PostgreSQL, Oracle, MySQL, MariaDB, SQL Server, Db2, Db2 for i (IBM i, AS/400), SQLite | `postgresql+asyncpg://…`, `oracle+oracledb://…`, `mssql+pymssql://…`, `db2+ibm_db://…`, `ibmi://…` | SQL connectors, job steps, the environment a screen runs on. |
| **An HTTP server** | `http://…` or `https://…` | API connectors and each of their environments — see [An HTTP server](#pool-http). |
| **An LDAP directory** | `ldap://…` or `ldaps://…` | The `ldap_sync` step of a job and the code of an application — see [An LDAP directory](#pool-ldap). |

The list says what each pool reaches — `postgresql · host:5432 / database`, `http · host:8443/api/v2`, `ldap · host:636 / dc=example,dc=com` — and its header holds **＋ Add pool**, **New database…** (see [A new database](#new-database)), **Discard**, **Save** and **Reload config**. A field of a screen can offer the pools as a list: the dictionary rule [`POOL`](./dictionary.md#rules).

<svg viewBox="0 0 1320 470" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="pol-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="pol-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="pol-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="pol-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="10" width="880" height="450" rx="14" fill="url(#pol-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="238" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Pools</text>
  <rect x="990" y="32" width="94" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1037.0" y="46.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Reload config</text>
  <rect x="940" y="32" width="44" height="22" rx="5" fill="url(#pol-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="962.0" y="46.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save</text>
  <rect x="873" y="32" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="903.5" y="46.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Discard</text>
  <rect x="757" y="32" width="110" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="812.0" y="46.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⛁ New database…</text>
  <rect x="673" y="32" width="78" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="712.0" y="46.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Add pool</text>
  <line x1="220" y1="66" x2="1100" y2="66" stroke="#1f2937" strokeWidth="1"/>
  <rect x="236" y="80" width="210" height="370" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="244" y="90" width="194" height="36" rx="6" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="254" y="112" fill="#4a9eff" fontSize="10" fontFamily="system-ui, sans-serif">⛁</text>
  <text x="270" y="104" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="ui-monospace, monospace">default</text>
  <text x="270" y="117" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">postgresql · db-host:5432 / liberty</text>
  <rect x="244" y="132" width="194" height="36" rx="6" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="254" y="154" fill="#4a9eff" fontSize="10" fontFamily="system-ui, sans-serif">⛁</text>
  <text x="270" y="146" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="ui-monospace, monospace">erp</text>
  <text x="270" y="159" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">oracle · erp-db:1521 / ORCL</text>
  <rect x="244" y="174" width="194" height="36" rx="6" fill="rgba(74,158,255,0.08)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="254" y="196" fill="#4a9eff" fontSize="10" fontFamily="system-ui, sans-serif">⛁</text>
  <text x="270" y="188" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="ui-monospace, monospace">erp_api</text>
  <text x="270" y="201" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">http · api.example.com:8443/api/v2</text>
  <rect x="244" y="216" width="194" height="36" rx="6" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="254" y="238" fill="#4a9eff" fontSize="10" fontFamily="system-ui, sans-serif">⛁</text>
  <text x="270" y="230" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="ui-monospace, monospace">corp_directory</text>
  <text x="270" y="243" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">ldap · ad.example.com:636 / dc=exa…</text>
  <rect x="458" y="80" width="626" height="370" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="472" y="104" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="ui-monospace, monospace">erp_api</text>
  <rect x="1026" y="90" width="46" height="22" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="1049.0" y="104.5" fill="#f87171" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Delete</text>
  <rect x="925" y="90" width="96" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="973.0" y="104.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Reload from disk</text>
  <rect x="874" y="90" width="46" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="897.0" y="104.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Rename</text>
  <rect x="798" y="90" width="71" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="833.5" y="104.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Find usages</text>
  <rect x="702" y="90" width="91" height="22" rx="5" fill="url(#pol-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="747.5" y="104.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Test connection</text>
  <rect x="470" y="122" width="602" height="24" rx="6" fill="rgba(50,215,75,0.08)" stroke="rgba(50,215,75,0.45)" strokeWidth="1"/>
  <text x="480" y="138" fill="#4ade80" fontSize="9.2" fontFamily="system-ui, sans-serif">Connected in 85 ms — http HTTP 404 The server answers at this address, whatever the status.</text>
  <rect x="470" y="156" width="290" height="60" rx="8" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1.3"/>
  <rect x="479" y="165" width="15" height="15" rx="4" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="500" y="176" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DATABASE</text>
  <text x="480" y="194" fill="#e2e8f0" fontSize="9.2" fontFamily="system-ui, sans-serif">http · api.example.com:8443/api/v2</text>
  <text x="480" y="207" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">https</text>
  <line x1="761" y1="186" x2="779" y2="186" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#pol-flow)"/>
  <rect x="782" y="156" width="290" height="60" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <rect x="791" y="165" width="15" height="15" rx="4" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="812" y="176" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ACCOUNT</text>
  <text x="792" y="194" fill="#e2e8f0" fontSize="9.2" fontFamily="system-ui, sans-serif">svc_liberty</text>
  <text x="792" y="207" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">password set</text>
  <text x="470" y="240" fill="#94a3b8" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DATABASE TYPE</text>
  <rect x="470" y="246" width="192" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="479" y="261.5" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">HTTP server (an API)</text>
  <text x="648" y="261.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">⌄</text>
  <text x="675" y="240" fill="#94a3b8" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">HOST</text>
  <rect x="675" y="246" width="192" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="684" y="261.5" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">api.example.com</text>
  <text x="880" y="240" fill="#94a3b8" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PORT</text>
  <rect x="880" y="246" width="192" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="889" y="261.5" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">8443</text>
  <rect x="470" y="276" width="192" height="172" rx="6" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <text x="482" y="291.0" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">PostgreSQL</text>
  <text x="482" y="307.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Oracle</text>
  <text x="482" y="324.0" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">MySQL</text>
  <text x="482" y="340.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">MariaDB</text>
  <text x="482" y="357.0" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">SQL Server</text>
  <text x="482" y="373.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Db2</text>
  <text x="482" y="390.0" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Db2 for i (IBM i, AS/400)</text>
  <text x="482" y="406.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">SQLite</text>
  <text x="482" y="423.0" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">LDAP directory</text>
  <rect x="472" y="428.0" width="188" height="16" rx="4" fill="rgba(74,158,255,0.14)"/>
  <text x="482" y="439.5" fill="#4a9eff" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">HTTP server (an API)</text>
  <text x="650" y="439.5" fill="#4a9eff" fontSize="9" fontFamily="system-ui, sans-serif">✓</text>
  <text x="675" y="290" fill="#94a3b8" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">BASE PATH</text>
  <rect x="675" y="296" width="192" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="684" y="311.5" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">api/v2</text>
  <text x="676" y="352" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">›  Advanced: driver, options, URL</text>
  <text x="676" y="376" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">URL composed from the fields:</text>
  <rect x="676" y="384" width="396" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="686" y="398.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">https://svc_liberty@api.example.com:8443/api/v2</text>
  <rect x="20" y="96" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A pool per line</text>
  <text x="30" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">kind · address</text>
  <line x1="200" y1="113.0" x2="256" y2="112" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pol-arrow)"/>
  <rect x="20" y="196" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">An HTTP server</text>
  <text x="30" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">what an API connector calls</text>
  <line x1="200" y1="213.0" x2="256" y2="196" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pol-arrow)"/>
  <rect x="20" y="256" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="271" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">An LDAP directory</text>
  <text x="30" y="284" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">read by the ldap_sync step</text>
  <line x1="200" y1="273.0" x2="256" y2="238" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pol-arrow)"/>
  <rect x="20" y="350" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="365" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The kind</text>
  <text x="30" y="378" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ten kinds, one list</text>
  <line x1="200" y1="367.0" x2="470" y2="380" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pol-arrow)"/>
  <rect x="1120" y="40" width="190" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="55" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Test connection</text>
  <text x="1130" y="68" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a server: does it answer?</text>
  <line x1="1120" y1="57.0" x2="732" y2="90" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pol-arrow)"/>
  <rect x="1120" y="120" width="190" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The answer</text>
  <text x="1130" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">time and HTTP status</text>
  <line x1="1120" y1="137.0" x2="1072" y2="134" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pol-arrow)"/>
  <rect x="1120" y="190" width="190" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="205" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Two stages</text>
  <text x="1130" y="218" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">no schema, no tuning</text>
  <line x1="1120" y1="207.0" x2="1072" y2="190" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pol-arrow)"/>
  <rect x="1120" y="290" width="190" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Base path</text>
  <text x="1130" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">what follows the host</text>
  <line x1="1120" y1="307.0" x2="867" y2="310" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pol-arrow)"/>
</svg>

#### A pool, stage by stage \{#pool-stages\}

The picked pool is drawn as stage cards, each saying what it holds: **Database**, **Account**, **Schemas**, **Database links**, **Tuning** for a database — two stages only for an HTTP server, **Server** and **Account**, and for a directory, **Database** and **Account**: they run no SQL. The **Account** card says *password set* or *no password*; for an HTTP server without a user — a server that takes a token — *token set* or *no token or password*. Its buttons are **Test connection**, **Find usages**, **Rename**, **Reload from disk** and **Delete** — and, on a saved PostgreSQL pool, **Create its database…** (see [A pool's own database](#pool-database)).

| Stage | Fields |
|---|---|
| **Database** | The address, typed as an address: the **Database type** (PostgreSQL, Oracle, MySQL, MariaDB, SQL Server, Db2, Db2 for i (IBM i, AS/400), SQLite, *LDAP directory*, *HTTP server (an API)*), **Host**, **Port**, and the one name the type needs — **Database**, an Oracle **Service name** (a **SID** when the URL is written with one), a SQLite **File**, a directory's **Base DN**, a server's **Base path**. Picking another type moves the pool to it: its driver, its usual port; the type also chooses a query's [per-dialect variant](./build/queries/per-dialect-sql.md). **Advanced: driver, options, URL** holds the **Driver**, the **Options** (what follows the `?` of the URL) and the **URL** composed from the fields, which stays editable (`${VARIABLE}` accepted). A URL the page cannot show field by field is kept exactly as written. |
| **Account** | The **User** and the **Password**, kept out of the URL and encrypted when saved; the password field has a show / hide button. A password written in the URL is flagged, with **Move it to the password field**. A directory's account is the **Account (bind DN, DOMAIN\user or user@domain)**, typed as it is; an HTTP server's is the **Account**, with its **Signing key**, **Certificate** and **Verify SSL** — see [below](#pool-http). |
| **Schemas**, **Database links** | The values of the `#SCHEMA.<NAME>#` and `#DBLINK.<NAME>#` tokens — see [below](#schema-and-db-link-tokens). |
| **Tuning** | How many connections the pool keeps, when it renews them, what it logs, and what each database needs (rows per round trip on Oracle, trailing spaces, empty values, query compilation on PostgreSQL) — see [Tuning](#pool-tuning). |

**Test connection** opens one connection with the pool as it is on the page — saved or not — and answers *Connected in N ms* with the server's version, or *Could not connect* with the driver's own words. A directory is bound to once with its account. An HTTP server receives one request at its address, and any HTTP status is an answer: *Connected in 85 ms — http HTTP 404 The server answers at this address, whatever the status…* — whether its account is accepted is checked by the **Test** of the API connector, which knows how it signs in. Nothing is saved and the running pools are not touched.

On Oracle the test runs `SELECT 1 FROM DUAL`, on Db2 and Db2 for i `SELECT 1 FROM SYSIBM.SYSDUMMY1`, elsewhere `SELECT 1`.

#### Tuning \{#pool-tuning\}

The **Tuning** stage of a database pool. Each field shows a one-line hint under its label; **more** unfolds the full description.

| Field | Default | Effect |
|---|---|---|
| **Connections kept open** | 5 | How many connections stay open, ready to be used. |
| **Extra connections** | 10 | How many more connections may be opened when the server is busy. |
| **Test before use** | on | Checks that a connection still answers before handing it out. |
| **Renew after (seconds)** | -1 | A connection older than this is replaced; -1 keeps it for ever. |
| **Log every statement** | off | Writes every statement to the server log. For a diagnosis only. |
| **Let PostgreSQL compile queries** | off | PostgreSQL only — see [below](#pool-jit). |
| **Rows read at most** | empty (1 000) | How many rows a screen reads from this database unless it says otherwise. |
| **Rows per round trip** | empty (driver default) | Oracle only: how many rows are fetched at a time. Raise it to 500–1 000 for large reads. |
| **Trim trailing spaces** | off | Removes the spaces a fixed-width text column adds at the end of its values (Oracle `CHAR`, JD Edwards). |
| **Fill empty values** | off | On a write, puts a space or a zero where a value is left empty, for columns that refuse empty (Oracle `NOT NULL` text columns). |
| **Log statements and values** | off | Writes each statement with its values to the server log. For a diagnosis only. |

##### Query compilation on PostgreSQL \{#pool-jit\}

PostgreSQL compiles (JIT) a query it estimates to be heavy before running it, at every run. On the short queries of screens, searches and dashboards the estimate is often wrong, and the compilation then costs far more than the query itself — measured on a search: 145 ms of compilation for 4 ms of work, and seconds on a server with one processor. Each PostgreSQL pool therefore turns JIT off for its own sessions; the database's other users keep the server's setting. The collections and the Nomaflow jobs run on the same pools, and their heavy reads are as fast or faster without it.

Switch **Let PostgreSQL compile queries** on to leave the database's own setting to the pool's sessions. The field has no effect on the other databases.

#### SQL Server, Db2 and IBM i \{#pool-sql-server-db2\}

A pool reaches these databases like any other: the screens, the queries, the jobs and the applications read it the same way, and an application's tables, an interface's target and work tables and a table's [structure](./table-structure.md) are created and read there as on PostgreSQL. Their drivers do not ship with the base package:

| Database type | Driver (URL) | Usual port | Database field | Driver to install |
|---|---|---|---|---|
| **SQL Server** | `mssql+pymssql` — `mssql+aioodbc` is also offered under *Advanced* | 1433 | **Database** | `liberty-next[mssql]` — nothing else to install on the server. `mssql+aioodbc` needs Microsoft's ODBC driver on the server. |
| **Db2** (Linux, UNIX, Windows) | `db2+ibm_db` — `db2+pyodbc` is also offered | 50000 | **Database** | `liberty-next[db2]`. IBM publishes the driver for x86-64 Linux, macOS and Windows, not for arm64 Linux. |
| **Db2 for i (IBM i, AS/400)** | `ibmi` (through ODBC) | none | **Database** — the system's own name | `liberty-next[ibmi]`, plus unixODBC and IBM's *IBM i Access ODBC Driver* (IBM's download, under its own licence) on the server. |

The Docker image carries the SQL Server driver, and the Db2 driver on amd64 only; the IBM i driver is not in the image. On a [Python install](../installation/python-server.md#install), add the extras that match the pools. When the driver of a pool is missing, the pool's error and the result of **Test connection** name the extra to install — *no driver for a 'db2+ibm_db' database is installed — install it with: pip install 'liberty-next[db2]'*.

#### An HTTP server \{#pool-http\}

A pool whose URL starts with `http://` or `https://` is the server an API connector calls — `https://svc_liberty@api.example.com:8443/api/v2`. The API connector names it in its **Server** field, and so can each of its environments: the address, the account and the secrets are then the pool's, and the connector keeps how it authenticates and its endpoints — see [The server of an API connector](#api-server).

| Stage | Field | Effect |
|---|---|---|
| Server | **Host**, **Port**, **Base path** | The address the endpoints' paths are added to. The scheme (`https` or `http`) is the **Driver** under *Advanced*. |
| Account | **Account** | The account the connector signs in with. Blank when the server takes a token: the **Password** field then holds the token. |
| Account | **Password** | The account's password — or the token. Encrypted when saved; `${VARIABLE}` accepted. |
| Account | **Signing key** | For a connector that makes each call as the signed-in user, or that names him in an [acting-user header](#api-acting-user): the key that signs the tokens — the PEM text, the path of a PEM file on the server, or the secret shared with the server. Encrypted when saved, like the password. Whoever holds it can act as any user of that server: protect it like the master key. |
| Account | **Certificate** | Optional: the certificate of the signing key (the PEM text, or the path of the `.cer` / `.pem` file given to the server); its fingerprint is then written in the token's header. |
| Account | **Check the server's certificate** | Checks the server's TLS certificate. Turn it off only for a test server with a self-signed certificate. |

An HTTP server runs no SQL: a query, a screen or a copy that names it is refused, with the reason.

#### An LDAP directory \{#pool-ldap\}

A pool whose URL starts with `ldap://` or `ldaps://` (over TLS) is a directory — an Active Directory, an OpenLDAP. It is created like a database, with the kind **LDAP directory**: **Host**, **Port** (636 for `ldaps`, 389 for `ldap`), **Base DN** — where the searches start, optional —, the **Account (bind DN, DOMAIN\user or user@domain)** typed as it is (`cn=liberty,ou=services,dc=example,dc=com`, `EXAMPLE\svc_liberty`, `svc_liberty@example.com`), and the **Password**, kept like any pool's (`ENC:` or `${VARIABLE}`). **Test connection** binds once with the account and lets go.

Whatever reads a directory names the pool instead of carrying a server and an account of its own: the **Directory pool** of a job's [`ldap_sync` step](../nomaflow/steps.md#ldap-sync), and an application's code through `connectors.pools.directory(name)`. A directory runs no SQL, and a database pool is not a directory: either mistake is refused by name. `connectors.pools.where(name)` tells where any pool points — host, port, database or base — without its account, which is what a report prints of a system.

The directory client is an optional part of the server: when it is missing, the test says so and names the `ldap` extra to install.

#### A new database \{#new-database\}

**New database…**, in the header of **Liberty Next → Administer → Pools**, creates on a PostgreSQL server the database of an application, the account that owns it and, if asked, a read-only account — then adds the pool that reaches it to the page.

<svg viewBox="0 0 1200 452" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="ndb-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="ndb-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="ndb-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="ndb-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="320" y="20" width="560" height="412" rx="14" fill="url(#ndb-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="340" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">New database</text>
  <line x1="320" y1="60" x2="880" y2="60" stroke="#1f2937" strokeWidth="1"/>
  <text x="340" y="80" fill="#94a3b8" fontSize="8.6" fontFamily="system-ui, sans-serif">An account and the database it owns, created on the PostgreSQL server of an admin pool (an account</text>
  <text x="340" y="93" fill="#94a3b8" fontSize="8.6" fontFamily="system-ui, sans-serif">allowed to create roles and databases). The pool that reaches it is then added here, to save and test.</text>
  <text x="340" y="120" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Created through the pool</text>
  <rect x="340" y="126" width="520" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="350" y="141.5" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">default  ▾</text>
  <text x="340" y="170" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Database (and pool) name</text>
  <rect x="340" y="176" width="520" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="350" y="191.5" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">crm</text>
  <text x="340" y="220" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Account (empty: the database name)</text>
  <rect x="340" y="226" width="520" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="350" y="241.5" fill="#475569" fontSize="9.5" fontFamily="ui-monospace, monospace">crm</text>
  <text x="340" y="270" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Password</text>
  <rect x="340" y="276" width="520" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="350" y="291.5" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">Hq7tVm2KxR9bWcN4pZ3e</text>
  <rect x="340" y="309" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M342.5,314.5 L344.8,316.8 L348.8,312" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="357" y="318" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Also a read-only account (reads every table, those created later too)</text>
  <text x="340" y="342" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Read-only account</text>
  <rect x="340" y="348" width="520" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="350" y="363.5" fill="#475569" fontSize="9.5" fontFamily="ui-monospace, monospace">crm_read</text>
  <line x1="320" y1="384" x2="880" y2="384" stroke="#1f2937" strokeWidth="1"/>
  <rect x="805" y="396" width="55" height="22" rx="5" fill="url(#ndb-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="832.5" y="410.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Create</text>
  <rect x="742" y="396" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="769.5" y="410.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Cancel</text>
  <rect x="20" y="118" width="200" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="133" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Admin pool</text>
  <text x="30" y="146" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">PostgreSQL, CREATEROLE + CREATEDB</text>
  <line x1="220" y1="135.0" x2="340" y2="138" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ndb-arrow)"/>
  <rect x="20" y="180" width="200" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="195" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Database = pool name</text>
  <text x="30" y="208" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">lower case, digits, _</text>
  <line x1="220" y1="197.0" x2="340" y2="188" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ndb-arrow)"/>
  <rect x="20" y="238" width="200" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="253" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Owner account</text>
  <text x="30" y="266" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">empty: the database name</text>
  <line x1="220" y1="255.0" x2="340" y2="238" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ndb-arrow)"/>
  <rect x="980" y="280" width="200" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="990" y="295" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Generated password</text>
  <text x="990" y="308" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">20 characters, editable</text>
  <line x1="980" y1="297.0" x2="860" y2="288" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ndb-arrow)"/>
  <rect x="20" y="330" width="200" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Read-only account</text>
  <text x="30" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">empty: &lt;database&gt;_read</text>
  <line x1="220" y1="347.0" x2="340" y2="360" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ndb-arrow)"/>
  <rect x="980" y="380" width="200" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="990" y="395" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Create</text>
  <text x="990" y="408" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">steps listed, pool added to the page</text>
  <line x1="980" y1="397.0" x2="850" y2="407" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ndb-arrow)"/>
</svg>

| Field | Effect |
|---|---|
| **Created through the pool** | The saved PostgreSQL pool whose server receives the database — `default` when there is one. Its account must be allowed to create roles and databases (`CREATEROLE` and `CREATEDB`), as the `default` pool of an installation made by `liberty-admin init-db` is. Without any PostgreSQL pool, the dialog says to add the server first. |
| **Database (and pool) name** | The new database, and the name of the pool added for it: lower-case letters, digits and `_`, starting with a letter, 63 characters at most. A name already taken by a pool is refused, with the way to its database: *pick it and use “Create its database…”*. |
| **Account (empty: the database name)** | The account that owns the database. Its tables go in `public`, as the applications' do. |
| **Password** | Filled with a 20-character password drawn by the browser; it can be replaced. |
| **Also a read-only account (reads every table, those created later too)** | Adds a second account, **Read-only account** — `<database>_read` when left empty — with its own **Password**. It may connect to the database and read every table of `public`, including the tables created later by the owner: for a reporting tool, or a person who must not change anything. It must be another account than the owner. |

**Create** says what was done, step by step — *account crm: created*, *database crm: created, owned by crm*, *account crm_read: reads every table of crm, those created later too* — and adds the pool `crm` to the list, the owner account in its **Account** stage and the password in its encrypted field. **Save**, then **Test connection**, as for any pool.

Nothing is dropped: an account that exists already gets the password given, and a database that exists is kept as it is. The database is then ready for an application's install, for [a table declared in the configuration](./table-structure.md), or for a [backup](../monitoring/databases.md#backup) restored with `pg_restore`.

#### A pool's own database \{#pool-database\}

A pool may exist before its database: written by an application's install, or by hand with the address of a database still to create. **Create its database…**, among the buttons of a saved PostgreSQL pool, creates on the server the database and the account its URL names, with the password the pool holds — *The database crm and its account crm, as the pool names them, with its password — created on the server of an admin pool (the same server). What exists is kept.*

| Field | Effect |
|---|---|
| **Created through the pool** | Another saved PostgreSQL pool on the same server, whose account may create roles and databases — `default` when there is one. |
| **Also a read-only account (reads every table, those created later too)** | As for a new database: a **Read-only account** (`<database>_read` when left empty) with its own **Password**. |

**Create** lists what was done — *Database crm: done.* — and leaves the pool as it is. While the pool holds unsaved changes the button stays inactive — *Save the pool first: its saved settings are used*.

### Tables and queries beside their list \{#list-beside\}

A SQL connector's sections are stage cards with their counts: **Settings** (its pool), **Tables**, **Queries**, **Sequences**, **Lookups**. Picking one lists its content; **＋ Add queries** (Tables), **＋ Add query**, **＋ Add sequence** or **＋ Add lookup** is in the connector's header.

Opening a table keeps the list beside it: the list narrows to a column — each table's four statements as dots — and the table opens next to it, so going from one table to the next is one click; the same for a query, a sequence, a lookup. The connector's sections and the table's stages then fold to one line each, so the statement starts high on the page. A table is drawn as its stages — **General**, **Structure**, then **Read**, **Update**, **Insert**, **Delete** — each statement stage saying whether the statement is *set* or *not set*, and in orange *not writable: refused at run time* when a write statement is there but not allowed. Its actions are a row of icons beside **Open visual builder** (find usages, rename, change type, move, clone, delete). The **Build a SELECT / INSERT / UPDATE / DELETE** dialogs write the statement from the table's columns, with a preview. See [Queries — overview](./build/queries/overview.md).

The **Structure** stage holds the table's columns and indexes when the table belongs to the application: the framework then creates it in the database and keeps it up to date — a missing column or index added, a text or a number widened —, on demand and at each `liberty-admin migrate`. The stage card says *N column(s) · created and widened by the framework*, *owned by nomasx1* for a table an application's own models create, or *not the application's* for a table the framework never touches (a JD Edwards table). From the same stage, a spreadsheet or a CSV file can be loaded into the table. See [A table declared in the configuration](./table-structure.md).

## SQL connector \{#sql\}

A SQL connector has five stage cards: **Settings**, **Tables**, **Queries**, **Sequences**, **Lookups**. The four query sections are described on [Queries — overview](./build/queries/overview.md).

### Settings \{#connection-fields\}

The **Settings** card of a SQL connector holds its connection settings.

| Field | Effect |
|---|---|
| **Database** | The pool the queries run on — a dropdown of the pools defined in *Liberty Next → Administer → Pools*. The connector takes the pool's address, credentials and database type. |
| **Other databases** | The other databases a user may switch to — the same screens on another environment. See [A connector on several databases](#multi-pool). |
| **Show in the application list** | Shows the connector as an application in the switcher at the top of the sidebar — together with a menu, see [Make a connector an app](./build/menus/make-connector-an-app.md). |
| **Home page** | The menu entry opened when the application is picked. |
| **Home page per role** | A landing menu entry per role: a user lands on the entry of the first of their roles listed here, otherwise on **Home page**. |
| **Serves the applications** | The licensed applications the connector belongs to: it is loaded when the licence covers one of them. Empty: it stands alone. See [What a key covers](./build/secure/license-key.md#connector-applications). |
| **Rows read at most** | Default row limit of a read; otherwise the pool's, then 1 000. A screen's or a request's limit wins. |
| **Optional schema names** | Schema names a database need not define: such a name then takes the value of another one (`UDO_SEC` = `SY`). See [Optional schema names](#schema-defaults). |
| **Column prefix length** | Length of the table prefix in column names (JD Edwards: `2`, so `ABCO`, `MCCO` and `SDCO` all carry the dictionary item `CO`). Used by a role's [data scope](./build/secure/roles-and-permissions.md#data-scope). `0`: column names are the items. |

### Query editor

**＋ Add query**, or a click on a query, opens the query editor beside the list. Its header holds **back**, the query's name and its buttons — **Find usages**, **Rename**, **Change type**, **Move**, **Clone**, **Delete** (described on [Create a custom query](./build/queries/create-custom.md)). The query is drawn as three stage cards:

| Stage | Fields |
|---|---|
| **What it is** | **Label** and **Description** — shown in the pickers, and read by the AI assistant to choose its queries. The name used in the URL (`/api/sql/billing/<name>`) and the permission (`sql:billing:<name>`) is the one in the header. |
| **Statement** | **Statement** — the SQL, with `:name` parameters and `{{TOKEN}}` server values; one text, or one variant per database (see [Per-dialect SQL](./build/queries/per-dialect-sql.md)). **Changes data** — off: only a SELECT is accepted; on: INSERT / UPDATE / DELETE / CALL / MERGE. |
| **Parameters** | The declared parameters, one line each: **Name**, **Label**, **Default value**, **Help**, **Example**, **Allowed values**, **Required** — see [Parameter binding](./build/queries/parameter-binding.md). |

The SQL editor highlights the syntax and completes table and column names from the pool. Above it, **Token** inserts a server value (`{{LOGIN}}`, `{{SYSDATE}}`…) or one of the pool's schemas, **Wizard** opens the SELECT builder, and **Run** tries a read statement on the connector's pool.

### Schema and DB-link tokens \{#schema-and-db-link-tokens\}

A SQL query can carry two placeholder tokens that let the same text run against any pool — local or remote — without maintaining a per-environment variant of the query:

| Token | Resolves to | Where it's configured |
|---|---|---|
| `#SCHEMA.<NAME>#` | The pool's mapping for schema `<NAME>` (e.g. `SY920.`). Empty when the pool has no entry — the token drops out and the table name is written bare. | The pool's **Schemas** stage. |
| `#DBLINK.<NAME>#` | The pool's DB-link suffix for schema `<NAME>` (e.g. `@ORCLPROD`). Appended **after** the table name, so a `#SCHEMA.SY#F0092#DBLINK.SY#` resolves to `SY920.F0092@ORCLPROD`. Empty when no entry — nothing is appended, and the query stays local. | The pool's **Database links** stage (`SY` = `@ORCLPROD`). |

The two are position-independent: `#SCHEMA.…#` prefixes the table, `#DBLINK.…#` suffixes it. The same query works locally (both mappings empty), against a remote schema without a link (schema mapped, dblink empty) or via a database link (both mapped) — the pool decides which shape to emit.

A non-empty DB-link value must be a bare `@link` reference (starts with `@`, letters, digits, `_`, `$`, `#` and `.` only). Anything else makes the query fail when it runs — a guard against a DB-link value that would try to smuggle SQL into the statement.

#### Optional schema names \{#schema-defaults\}

Some tables sit in their usual library on most installations and elsewhere on a few. Rather than a second query, the connector declares the schema name as optional, in **Optional schema names** on its **Settings** card: one line per name, with the name whose value it takes when the database does not define it — `UDO_SEC` = `SY`.

`#SCHEMA.UDO_SEC#` is then the pool's `UDO_SEC` when the pool sets one, and its `SY` otherwise. The database links follow the same rule: `#DBLINK.UDO_SEC#` is the pool's `UDO_SEC` link, else its `SY` link. The queries name the table once; only the installation that differs adds a line to its pool's **Schemas** (and **Database links**, if needed).

### Oracle thick mode \{#oracle-thick\}

The Oracle driver runs in *thin* mode by default: no Oracle client needed, every call on the server's event loop. Two cases need the *thick* mode, which goes through the Oracle Instant Client:

- **Native Network Encryption** (NNE) required by the database — thin mode fails with `DPY-3001`;
- reading a **LOB across a database link** — thin mode fails with `ORA-22992` / `ORA-03149`.

Tick **Oracle thick mode** in **Liberty Next → Administer → App** (section *App*) and restart the server: every Oracle pool then runs in thick mode — the setting applies to the whole server, not to one pool. PostgreSQL pools are not affected. The Instant Client is included in the Docker image (amd64 and arm64); a Python install needs it on the host.

---

### A connector on several databases \{#multi-pool\}

One SQL connector can run on **several databases** — one per environment: production, test, development, or two JD Edwards installations — without cloning the connector or duplicating its screens. **Database** is its main database; **Other databases** lists the others (both are dropdowns of the configured pools, on the connector's **Settings** card). The same named queries and the same screens then run on any of them.

#### The environment picked under the application list \{#pool-picker\}

When the screens of the current application use a connector on several databases — or an API connector with one server per environment (see [One server per environment](#api-environments)) —, a **Pool** list appears in the sidebar, under the application list:

- its first choice is the **main database, under its name** (`jde_prod`), listed once; the other databases follow, by name;
- when the application's connectors on several databases do not share the same main database, the first choice reads *Default*: each connector then reads its own main database;
- the choice is kept per application in the browser; picking the main database is the same as picking nothing;
- it applies only to the connectors that have that database — the application's other connectors keep their main database rather than fail.

Picking another environment draws the application's open tabs again — its screens, its dashboards and its own pages —, so that each reads from the environment picked instead of keeping what it loaded from the previous one. When one of those tabs holds unsaved changes, the switch asks first, as the language switch does.

#### What follows the environment picked \{#pool-follows\}

| What | On the environment picked |
|---|---|
| **Screens** | Their queries, lists, record forms and saves run on that database. |
| **API connectors** with one server per environment | The call goes to that environment's server — see [One server per environment](#api-environments). |
| **Application pages** | The functions a page calls are handed each such connector bound to the database picked; a database that is not one of the connector's leaves it on its main database. An answer kept for a page is kept per environment, and an open page starts again when another environment is picked — see [Pages an application ships](./apps/plugins.md#page-kept). |
| **Data Explorer** | The analyses read that database. See [Data Explorer](./explorer/overview.md). |
| **Reports** | A report run from the **Reports** page reads that database. |
| **A query's `:LIBERTY_POOL`** | Set by the server to the environment picked — blank for the main database. See [Parameter binding](./build/queries/parameter-binding.md#liberty-pool). |

#### In jobs \{#pool-jobs\}

A step that names its own **Environment** works on it (for a SQL copy, one per side). Otherwise the steps — function, report, API, SQL query and both sides of a SQL copy — work on the schedule's or the job's **Environment**, else on the pool picked on the page the job was started from, when their connector runs on it; a connector that does not, or a scheduled run with none of these, reads the main database. A SQL copy may name its schemas as the pool does (`#SCHEMA.CTL#`), so that the same step follows each environment's own schema names. See [Steps](../nomaflow/steps.md).

#### What can be reached \{#pool-reach\}

The reachable set is the **Database** plus the **Other databases**; a request or a job can never reach a pool outside it, and only pool **names** reach the list — never a URL or credentials. A connector with no other database runs on its main database only. A call to the API names the environment in the `X-Liberty-Pool` header — see [REST API → Conventions](../references/rest-api.md#conventions).

An API connector called from those screens — AIS, for JD Edwards — follows the same environments: see [One server per environment](#api-environments).

---

## API connector \{#api\}

An API connector calls a web API. Its server — address, account, secrets, TLS check — is best an [HTTP server pool](#pool-http), named in **Server**; the connector then keeps how it authenticates and its endpoints. It is drawn as six stage cards, each saying what it holds or still lacks — the server pool it names (`→ erp_api`) or the server's host, the kind of authentication and what it still lacks, the environments, the number of endpoints and how many write, the webhooks, the test:

<svg viewBox="0 0 1320 440" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="cna-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="cna-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="cna-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="cna-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="10" width="880" height="425" rx="14" fill="url(#cna-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="238" y="46" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="ui-monospace, monospace">[connectors.erp_api]  ·  api</text>
  <rect x="1033" y="32" width="51" height="22" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="1058.5" y="46.5" fill="#f87171" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Delete</text>
  <rect x="976" y="32" width="51" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1001.5" y="46.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Rename</text>
  <rect x="924" y="32" width="46" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="947.0" y="46.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Clone</text>
  <rect x="840" y="32" width="78" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="879.0" y="46.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Find usages</text>
  <rect x="238" y="66" width="134" height="60" rx="8" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1.3"/>
  <rect x="247" y="75" width="15" height="15" rx="4" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="268" y="86" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CONNECTION</text>
  <text x="248" y="104" fill="#e2e8f0" fontSize="9.2" fontFamily="system-ui, sans-serif">→ erp_api</text>
  <line x1="373" y1="96" x2="382" y2="96" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#cna-flow)"/>
  <rect x="383" y="66" width="134" height="60" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <rect x="392" y="75" width="15" height="15" rx="4" fill="rgba(168,85,247,0.10)" stroke="#c084fc" strokeWidth="1"/>
  <text x="413" y="86" fill="#c084fc" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">AUTHENTICATION</text>
  <text x="393" y="104" fill="#e2e8f0" fontSize="9.2" fontFamily="system-ui, sans-serif">User and password</text>
  <line x1="518" y1="96" x2="527" y2="96" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#cna-flow)"/>
  <rect x="528" y="66" width="134" height="60" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <rect x="537" y="75" width="15" height="15" rx="4" fill="rgba(50,215,75,0.08)" stroke="#4ade80" strokeWidth="1"/>
  <text x="558" y="86" fill="#4ade80" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ENVIRONMENTS</text>
  <text x="538" y="104" fill="#e2e8f0" fontSize="9.2" fontFamily="system-ui, sans-serif">one server for all</text>
  <line x1="663" y1="96" x2="672" y2="96" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#cna-flow)"/>
  <rect x="673" y="66" width="134" height="60" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <rect x="682" y="75" width="15" height="15" rx="4" fill="rgba(50,215,75,0.08)" stroke="#4ade80" strokeWidth="1"/>
  <text x="703" y="86" fill="#4ade80" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ENDPOINTS</text>
  <text x="683" y="104" fill="#e2e8f0" fontSize="9.2" fontFamily="system-ui, sans-serif">12 endpoint(s)</text>
  <text x="683" y="117" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">3 that write</text>
  <line x1="808" y1="96" x2="817" y2="96" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#cna-flow)"/>
  <rect x="818" y="66" width="134" height="60" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <rect x="827" y="75" width="15" height="15" rx="4" fill="rgba(255,159,10,0.10)" stroke="#fb923c" strokeWidth="1"/>
  <text x="848" y="86" fill="#fb923c" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">WEBHOOKS</text>
  <text x="828" y="104" fill="#e2e8f0" fontSize="9.2" fontFamily="system-ui, sans-serif">not available yet</text>
  <line x1="953" y1="96" x2="962" y2="96" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#cna-flow)"/>
  <rect x="963" y="66" width="134" height="60" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <rect x="972" y="75" width="15" height="15" rx="4" fill="rgba(255,159,10,0.10)" stroke="#fb923c" strokeWidth="1"/>
  <text x="993" y="86" fill="#fb923c" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TEST</text>
  <text x="973" y="104" fill="#e2e8f0" fontSize="9.2" fontFamily="system-ui, sans-serif">try an endpoint</text>
  <rect x="238" y="142" width="470" height="280" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="162" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">CONNECTION</text>
  <text x="252" y="184" fill="#94a3b8" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SERVER</text>
  <rect x="252" y="190" width="442" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="261" y="205.5" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">erp_api</text>
  <text x="310.23" y="205.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">api.example.com:8443/api/v2</text>
  <text x="680" y="205.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">⌄</text>
  <text x="252" y="228" fill="#94a3b8" fontSize="8.2" fontFamily="system-ui, sans-serif">The address, the account, the password or token and the TLS check are read from this pool.</text>
  <text x="252" y="250" fill="#94a3b8" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TIMEOUT (MS)</text>
  <rect x="252" y="256" width="442" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="261" y="271.5" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">30000</text>
  <text x="252" y="304" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">DEFAULT HEADERS</text>
  <text x="252" y="322" fill="#94a3b8" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">HEADERS</text>
  <rect x="252" y="328" width="442" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="261" y="343.5" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">Accept: application/json</text>
  <text x="252" y="372" fill="#64748b" fontSize="8.5" fontStyle="italic" fontFamily="system-ui, sans-serif">Without a server: Base URL and SSL Verify are written here instead.</text>
  <rect x="720" y="142" width="362" height="280" rx="8" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="734" y="162" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">AUTH TYPE</text>
  <text x="734" y="184" fill="#94a3b8" fontSize="8.4" fontFamily="system-ui, sans-serif">The account and its secrets are those of the pool erp_api:</text>
  <text x="734" y="197" fill="#94a3b8" fontSize="8.4" fontFamily="system-ui, sans-serif">only how the connector authenticates is set here.</text>
  <text x="734" y="218" fill="#94a3b8" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">METHOD</text>
  <rect x="734" y="224" width="334" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="743" y="239.5" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Basic (username + password)</text>
  <text x="1054" y="239.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">⌄</text>
  <text x="734" y="278" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Without a server, the method's fields:</text>
  <text x="734" y="296" fill="#94a3b8" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">USERNAME</text>
  <rect x="734" y="302" width="160" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="743" y="317.5" fill="#475569" fontSize="9.5" fontFamily="system-ui, sans-serif">svc_liberty</text>
  <text x="908" y="296" fill="#94a3b8" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PASSWORD</text>
  <rect x="908" y="302" width="160" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1" strokeDasharray="3 2"/>
  <text x="917" y="317.5" fill="#475569" fontSize="9.5" fontFamily="system-ui, sans-serif">••••••••</text>
  <text x="1054" y="317.5" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">👁</text>
  <rect x="734" y="302" width="160" height="24" rx="5" fill="none" stroke="#334155" strokeWidth="1" strokeDasharray="3 2"/>
  <text x="734" y="350" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Each user as himself: Signing key, Certificate</text>
  <text x="734" y="363" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">— the pool's when a server is named.</text>
  <rect x="20" y="70" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="85" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Card summary</text>
  <text x="30" y="98" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">server named, or what is missing</text>
  <line x1="200" y1="87.0" x2="250" y2="116" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cna-arrow)"/>
  <rect x="20" y="186" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="201" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Server</text>
  <text x="30" y="214" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">an HTTP server pool</text>
  <line x1="200" y1="203.0" x2="252" y2="203" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cna-arrow)"/>
  <rect x="20" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Base URL, SSL Verify</text>
  <text x="30" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">only without a server</text>
  <line x1="200" y1="317.0" x2="252" y2="368" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cna-arrow)"/>
  <rect x="1120" y="70" width="190" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="85" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Six stage cards</text>
  <text x="1130" y="98" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">what each part holds or lacks</text>
  <line x1="1120" y1="87.0" x2="1097" y2="96" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cna-arrow)"/>
  <rect x="1120" y="176" width="190" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="191" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">How it authenticates</text>
  <text x="1130" y="204" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">stays on the connector</text>
  <line x1="1120" y1="193.0" x2="1068" y2="236" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cna-arrow)"/>
  <rect x="1120" y="300" width="190" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Secrets</text>
  <text x="1130" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">show / hide button</text>
  <line x1="1120" y1="317.0" x2="1054" y2="314" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cna-arrow)"/>
</svg>

### The stages of the connector \{#api-stages\}

| Stage | Content |
|---|---|
| **Connection** | Section *App*: **Show in switcher**, **Home page**, **Home page per role** — a different home page for the users of a role: the role and the menu entry are both picked, one line per role —, and **Serves the applications** — the licensed applications the connector belongs to, picked among the other connectors: it is loaded when the licence covers one of them (see [What a key covers](./build/secure/license-key.md#connector-applications)). Section *Connection*: **Server** — an HTTP server pool, or *Set on this connector*; with a pool, the address, the account, the password or token and the TLS check are read from it. Without one, **Base URL** (`https://api.example.com`, `${VARIABLE}` accepted) and **SSL Verify** (*true*, *false*, or a variable such as `${API_VERIFY_SSL:-true}`, kept as written) are set here. **Timeout (ms)** in both cases, then **Date format** and **Date format detected by** — see [Dates sent to the server](#api-dates). Section *Default headers*: **Headers**, `Key:Value` pairs separated by semicolons, sent with every request. |
| **Authentication** | **Method**: *None*, *Basic* (username and password), *Bearer* (static token), *API Key* (header name and key), *OAuth2 / JWT* (token endpoint path, body template and Content-Type, token request headers, token field, token lifetime, the header the token is sent in, the answers that mean it has ended — see [A sign-in that gives a token](#api-token-signin)), *Each user as himself (a signed token)* — each call made as the signed-in user, see [Each call as the signed-in user](#api-user-jwt). When the connector names a server, only the method and its own settings are set here: the account, the password or token, the signing key and its certificate are the pool's. Otherwise the method's fields are here; the secrets are encrypted when saved, and the password, the token and the signing key have a show / hide button. The card names the method and what it still lacks: *no user yet*, *no token, no token address*, *no token address*, *no signing key yet*. Section *Acting user*: the header that names the signed-in user beside the connector's own sign-in, and the users it never names — see [The signed-in user named to the server](#api-acting-user). Section *Session*: for a server that keeps something between calls — see [A session on the server](#api-session). |
| **Environments** | One server per environment, for a connector used with several JDE environments — see [One server per environment](#api-environments). |
| **Endpoints** | The named endpoints — see [API endpoints](./build/api-endpoints.md). |
| **Webhooks** | Not available yet: external systems cannot push events into Liberty Next. |
| **Test** | Pick an **Endpoint**, fill its **Parameters**, **Run**: the **Result** comes back, nothing is saved. On a connector without endpoints, **Test connection** checks the address and the authentication. |

An endpoint is one named call — **What it is** (name, label, description, *Changes data*, group), **Inputs** (its parameters), **The call** (method, URL path, headers, body, query parameters — or a function or a service that answers instead) and **The answer** (rows, columns, error and warning fields, response field and mappings). Each stage is described on [API endpoints](./build/api-endpoints.md).

### The server of an API connector \{#api-server\}

The **Server** field names an [HTTP server pool](#pool-http): what belongs to the installation — the address, the account, the password or token, the signing key and its certificate, the TLS check — is then in one place, under Liberty Next → Administer → Pools, and a credential is changed there once for every connector that uses it. What stays on the connector is how it authenticates (the method and its settings: token endpoint, user attribute, signature…) and its endpoints.

A connector an application ships holds none of the installation's values: an upgrade refreshes it whatever the address, and keeps the **Server** the installation named. A connector that names no server keeps its own **Base URL** and credential fields.

A server pool that is missing, or that has no address yet, does not stop the server from starting: each call made through the connector fails and says what to set — *the connector names the server pool 'erp_api': there is no such pool — create it under Liberty → Pools (kind HTTP server)*. The connector's **Test** runs with the pool's address and account: it checks that the account is accepted, where the pool's own *Test connection* only checks that the server answers.

```toml
[pools.erp_api]
url = "https://svc_liberty@api.example.com:8443/api/v2"
password = "ENC:…"

[connectors.erp_api]
type = "api"
server = "erp_api"          # address, account, secrets: the pool's
auth_type = "basic"         # how it authenticates: the connector's
```

Endpoints are called by screens (an endpoint with rows is read like a query), screen actions (`call_api`), [services](./build/services.md), menu entries (type `endpoint`), notification rules (`action` channel), plugins (`connectors.api(…).call(…)`), [tests](./build/tests.md) and — when allowed — the AI assistant. A Nomaflow `http` step calls a URL directly, without a connector.

### A sign-in that gives a token \{#api-token-signin\}

With **OAuth2 / JWT**, the connector signs in once at a token endpoint and sends the token it gets with every call. Its fields:

| Field | Meaning |
|---|---|
| **Endpoint path** | Where it signs in — a path under the connector's address (`/tokenrequest`) or a full URL. |
| **Body template** and **Body Content-Type** | What it posts there. `{{username}}` and `{{password}}` are the connector's account (the server pool's when it names one); in a JSON body a value stays inside its string, a quote in a password included. Empty JSON body: `{"username", "password"}`; empty form body: `grant_type=client_credentials`. |
| **Token request headers** | Extra headers of the sign-in only. |
| **Token field** | Where the answer gives the token, a dot path (`userInfo.token`). Empty: `access_token`, then `token`, then `id_token`. |
| **Token TTL** | How long a token is kept before a new sign-in (55 minutes). |
| **Token sent in** | The header the token goes in, the token alone in it — JD Edwards AIS: `jde-AIS-Auth`. Empty: `Authorization: Bearer <token>`. |
| **Sign in again on** | The answers that mean the token has ended: the connector signs in again and makes the call once more. Default `401`; JD Edwards AIS answers an ended session with `444`. |

One sign-in serves every call: calls that start together wait for it, calls refused together cause one new sign-in. When the sign-in is refused, the call is **not sent** and fails with what the server answered (its status and message); the **Test** tab signs in first, says the same, then calls the endpoint picked.

A connector that keeps [a session on the server](#api-session) starts and ends that session **without** its token: a server sent a token with a sign-in gives that same session back (JD Edwards AIS does), and the run's sign-out would end it for every other call. Its starting endpoint signs in with `{{username}}` / `{{password}}` in its body.

For JD Edwards AIS whose WebLogic refuses HTTP Basic, the whole setting is in [AIS when WebLogic refuses Basic](../nomajde/ais/sign-in.md).

### Each call as the signed-in user \{#api-user-jwt\}

With the method **Each user as himself (a signed token)**, the connector no longer calls the server under one service account: each call is made **as the user signed in to Liberty**. Liberty signs a short-lived JSON Web Token that names the user, and sends it as `Authorization: Bearer`; the server trusts the certificate of the connector's key. No password of the user is kept anywhere. The method is made for JD Edwards AIS — its HTML server's external JWT trust — and works with any server that accepts a signed token.

<svg viewBox="0 0 1200 425" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="cnj-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="cnj-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="cnj-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="cnj-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="396" rx="14" fill="url(#cnj-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="ui-monospace, monospace">[connectors.erp_api]  ·  api</text>
  <rect x="240.0" y="60" width="113.3" height="26" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="296.6666666666667" y="76" fill="#94a3b8" fontSize="8" fontWeight="700" letterSpacing="0.04em" textAnchor="middle" fontFamily="system-ui, sans-serif">CONNECTION</text>
  <rect x="361.3" y="60" width="113.3" height="26" rx="6" fill="rgba(168,85,247,0.10)" stroke="#c084fc" strokeWidth="1.2"/>
  <text x="418.0" y="76" fill="#c084fc" fontSize="8" fontWeight="700" letterSpacing="0.04em" textAnchor="middle" fontFamily="system-ui, sans-serif">AUTHENTICATION</text>
  <rect x="482.7" y="60" width="113.3" height="26" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="539.3333333333333" y="76" fill="#94a3b8" fontSize="8" fontWeight="700" letterSpacing="0.04em" textAnchor="middle" fontFamily="system-ui, sans-serif">ENVIRONMENTS</text>
  <rect x="604.0" y="60" width="113.3" height="26" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="660.6666666666666" y="76" fill="#94a3b8" fontSize="8" fontWeight="700" letterSpacing="0.04em" textAnchor="middle" fontFamily="system-ui, sans-serif">ENDPOINTS</text>
  <rect x="725.3" y="60" width="113.3" height="26" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="781.9999999999999" y="76" fill="#94a3b8" fontSize="8" fontWeight="700" letterSpacing="0.04em" textAnchor="middle" fontFamily="system-ui, sans-serif">WEBHOOKS</text>
  <rect x="846.7" y="60" width="113.3" height="26" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="903.3333333333333" y="76" fill="#94a3b8" fontSize="8" fontWeight="700" letterSpacing="0.04em" textAnchor="middle" fontFamily="system-ui, sans-serif">TEST</text>
  <text x="240" y="112" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">AUTH TYPE</text>
  <line x1="240" y1="118" x2="585" y2="118" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="134" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">METHOD</text>
  <rect x="240" y="140" width="345" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="154.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Each user as himself (a signed token)  ⌄</text>
  <text x="240" y="184" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">THE USER OF EACH CALL</text>
  <line x1="240" y1="190" x2="585" y2="190" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="204" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Each call is made as the signed-in user: Liberty signs a short-lived token</text>
  <text x="240" y="215" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">that names him on the server, which trusts the certificate of this key. No</text>
  <text x="240" y="226" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">password of the user is kept.</text>
  <text x="240" y="262" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SIGNING KEY</text>
  <rect x="240" y="268" width="345" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="282.5" fill="#94a3b8" fontSize="10" fontFamily="ui-monospace, monospace">••••••••••••••••••••</text>
  <text x="240" y="304" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CERTIFICATE (OPTIONAL)</text>
  <rect x="240" y="310" width="345" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="324.5" fill="#94a3b8" fontSize="10" fontFamily="ui-monospace, monospace">/etc/liberty/liberty-jde.cer</text>
  <text x="240" y="346" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">USER ATTRIBUTE</text>
  <rect x="240" y="352" width="345" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="366.5" fill="#94a3b8" fontSize="10" fontFamily="ui-monospace, monospace">jde_user</text>
  <text x="615" y="134" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NAME SENT</text>
  <rect x="615" y="140" width="345" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="625" y="154.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">In upper case (JD Edwards)  ⌄</text>
  <text x="615" y="178" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">WHEN NO USER CAN BE NAMED</text>
  <rect x="615" y="184" width="345" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="625" y="198.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Refuse the call  ⌄</text>
  <text x="615" y="218" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">A job or a schedule has no user; a user may have no name on the server.</text>
  <text x="615" y="252" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">THE TOKEN</text>
  <line x1="615" y1="258" x2="960" y2="258" stroke="#1f2937" strokeWidth="1"/>
  <text x="615" y="274" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FIELD THAT CARRIES THE USER</text>
  <rect x="615" y="280" width="167.5" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="625" y="294.5" fill="#94a3b8" fontSize="10" fontFamily="ui-monospace, monospace">sub</text>
  <text x="792.5" y="274" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SIGNATURE</text>
  <rect x="792.5" y="280" width="167.5" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="802.5" y="294.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">RS256  ⌄</text>
  <text x="615" y="318" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ISSUER (ISS)</text>
  <rect x="615" y="324" width="167.5" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="625" y="338.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif"></text>
  <text x="792.5" y="318" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">AUDIENCE (AUD)</text>
  <rect x="792.5" y="324" width="167.5" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="802.5" y="338.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif"></text>
  <text x="615" y="362" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">VALID FOR (SECONDS)</text>
  <rect x="615" y="368" width="167.5" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="625" y="382.5" fill="#94a3b8" fontSize="10" fontFamily="ui-monospace, monospace">300</text>
  <rect x="20" y="128" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="143" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Each user as himself</text>
  <text x="30" y="156" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">each call as the signed-in user</text>
  <line x1="200" y1="145.0" x2="240" y2="151" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cnj-arrow)"/>
  <rect x="20" y="258" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="273" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Signing key</text>
  <text x="30" y="286" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">PEM file or text, ENC: accepted</text>
  <line x1="200" y1="275.0" x2="240" y2="279" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cnj-arrow)"/>
  <rect x="20" y="345" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="360" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">User attribute</text>
  <text x="30" y="373" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">his name on the server</text>
  <line x1="200" y1="362.0" x2="240" y2="363" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cnj-arrow)"/>
  <rect x="1000" y="128" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="143" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Name sent</text>
  <text x="1010" y="156" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">upper case for JD Edwards</text>
  <line x1="1000" y1="145.0" x2="960" y2="151" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cnj-arrow)"/>
  <rect x="1000" y="178" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="193" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">No user to name</text>
  <text x="1010" y="206" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">refuse, or the service account</text>
  <line x1="1000" y1="195.0" x2="960" y2="195" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cnj-arrow)"/>
  <rect x="1000" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The token</text>
  <text x="1010" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">claim, RS256/384/512, iss, aud</text>
  <line x1="1000" y1="317.0" x2="960" y2="291" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cnj-arrow)"/>
  <rect x="1000" y="356" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="371" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Short-lived</text>
  <text x="1010" y="384" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">300 s by default, 30 to 3600</text>
  <line x1="1000" y1="373.0" x2="782.5" y2="379" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cnj-arrow)"/>
</svg>

| Field | Default | Effect |
|---|---|---|
| **Signing key** | — | The private key: the path of a PEM file on the Liberty server, or the PEM text (an `ENC:` value is accepted). Whoever holds it can act as any user of the server: protect it like the master key. When the connector names a server, it is a field of the [pool](#pool-http) and is not shown here. |
| **Certificate (optional)** | — | The certificate given to the server (its file, or its PEM text). Its fingerprint is written in the token (`x5t`), which some servers pick the certificate by. A field of the pool too when the connector names a server. |
| **User attribute** | `jde_user` | The attribute of the Liberty user that holds his name on the server — set by an administrator in the user's [data-scope attributes](./build/secure/users.md#attributes), never by the user. Blank: the Liberty user name itself. |
| **Name sent** | *In upper case (JD Edwards)* | Or *As written*. |
| **When no user can be named** | *Refuse the call* | Or *Use the service account below*: the **Credentials** section then appears, and the call is made with that username and password. A job or a schedule has no user; a user may have no attribute. |
| **Field that carries the user** | `sub` | The claim of the token that holds the name. |
| **Signature** | `RS256` | `RS256`, `RS384` or `RS512`. |
| **Issuer (iss)**, **Audience (aud)** | blank | Written in the token when the server checks them. |
| **Valid for (seconds)** | `300` | From 30 to 3600. A token is reused for the same user until shortly before it expires, then a new one is signed. |

A call with nobody to name — and the fallback left on *Refuse the call* — is not sent: it fails with a message that says why (nobody signed in, or the account has no such attribute) and asks to see an administrator. The choice is made per connector: a connector left on another method keeps its service account.

### The signed-in user named to the server \{#api-acting-user\}

Some servers take a service account and are told, call by call, for whom they work — NomaUBL reads its user from `X-Acting-User`: his inbox, his rights. The *Acting user* section of the **Authentication** card sets that: the connector keeps signing in with its own account and method, and adds a header holding a short-lived signed token that names the user signed in to Liberty.

| Field | Default | Effect |
|---|---|---|
| **Header** | blank | The header the server reads the user from (NomaUBL: `X-Acting-User`). Blank: never sent, and the other fields are hidden. |
| **Which calls** | *The endpoints marked only* | Or *Every call*: every endpoint names the signed-in user, and the server applies his rights everywhere — an endpoint may still say no (see below). |
| **Never named: these roles** | none | Liberty roles, picked in the list of Access or typed: their holders are never named to the server. Their calls go as the connector's own account, on every endpoint — one marked for the header included. |
| **Superusers** | *Named like everyone* | Or *Never named: the connector's account*: the calls of Liberty's superusers go as the connector's own account too. |
| **Signing key** | — | The secret shared with the server (`HS…`) or a private key in PEM (`RS…`). Encrypted when saved. When the connector names a [server pool](#pool-http), it is the pool's **Signing key** and is not shown here. |
| **Signature** | `HS256` | `HS256`, `HS384`, `HS512`, `RS256`, `RS384` or `RS512` — as the server checks it. |
| **User attribute** | blank | The user attribute holding his name on the server. Blank: his Liberty user name. |
| **Name sent** | *As written* | Or *In upper case (JD Edwards)*. |
| **Field that carries the user** | `sub` | The claim of the token that holds the name. |
| **Valid for (seconds)** | `300` | From 30 to 3600. |

#### Which calls carry it \{#api-acting-calls\}

With *The endpoints marked only*, the header goes only with the endpoints marked for it: in an endpoint's **The call** stage, **Name the signed-in user to the server (the connector's acting-user header)** — see [API endpoints](./build/api-endpoints.md#call). With *Every call*, the box is ticked on every endpoint and reads *Name the signed-in user to the server (the connector names him on every call: untick to keep this one the connector's own)*: an endpoint unticked keeps the connector's own account — an account kept in step by a job, for instance.

**Never named** is made for a server that refuses to act as one of its administrators: NomaUBL refuses an account whose role has its *Settings*, so its connector never names its administrators, nor Liberty's superusers. Their calls go as the connector's account, whatever the endpoint; the other users are named as usual. An application's job that keeps the server's accounts in step asks the connector the same question, and leaves those users out.

A call made for nobody — a scheduled job, a check the server makes by itself — carries no header, and the connector's own account acts; so does a call made before a signing key is set up. A job started by hand (**Run now**) acts as the person who started it; a scheduled one, as the connector's own account.

When a user's name on that server differs from his Liberty user name, an administrator sets it in **Administer → Access → Users**, in the user's **Accounts on the applications** — one field per application whose connector names a **User attribute**, which the field fills; empty, his Liberty user name is sent. See [Users](./build/secure/users.md#accounts).

### Dates sent to the server \{#api-dates\}

A server often reads a date in its own format only: a JD Edwards form reads it in the date format of the account the calls are made as, and refuses `2026-12-07` — *Date - Order/Transaction is invalid*. Liberty's date fields and the AI assistant give a date as `2026-12-07`; the connector says how its server writes one, and each variable marked **Date** is sent that way.

<svg viewBox="0 0 1200 400" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="cnd-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="cnd-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="cnd-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="cnd-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="360" rx="14" fill="url(#cnd-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="ui-monospace, monospace">[connectors.erp_api]  ·  api</text>
  <rect x="240" y="60" width="350" height="300" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="80" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">CONNECTION</text>
  <text x="254" y="102" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TIMEOUT (MS)</text>
  <rect x="254" y="108" width="322" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="264" y="122.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">30000</text>
  <text x="254" y="150" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DATE FORMAT</text>
  <rect x="254" y="156" width="322" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="264" y="170.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">MM/dd/yyyy</text>
  <text x="254" y="198" fill="#94a3b8" fontSize="8.2" fontFamily="system-ui, sans-serif">Blank: the format detected on the server is used — MM/dd/yyyy</text>
  <text x="568" y="198" fill="#64748b" fontSize="11" fontFamily="system-ui, sans-serif">↻</text>
  <text x="254" y="234" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DATE FORMAT DETECTED BY</text>
  <rect x="254" y="240" width="322" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="264" y="254.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">nomajde.ais_steps:j_date_format</text>
  <text x="254" y="278" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Asked once per environment, again after a reload.</text>
  <text x="254" y="312" fill="#fb923c" fontSize="8.5" fontFamily="system-ui, sans-serif">Neither set: a date is sent as given (2026-12-07),</text>
  <text x="254" y="324" fill="#fb923c" fontSize="8.5" fontFamily="system-ui, sans-serif">which a JD Edwards form refuses.</text>
  <rect x="610" y="60" width="350" height="300" rx="8" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="624" y="80" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">INPUTS  ·  SALES_ORDER_ADD</text>
  <rect x="624" y="92" width="322" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="634" y="109" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">ORDER_DATE</text>
  <text x="720" y="109" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Order date</text>
  <rect x="872" y="96" width="53" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="898.5" y="107.2" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Required</text>
  <text x="634" y="140" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NAME</text>
  <rect x="634" y="146" width="302" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="644" y="160.5" fill="#94a3b8" fontSize="10" fontFamily="ui-monospace, monospace">ORDER_DATE</text>
  <text x="634" y="186" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">EXAMPLE</text>
  <rect x="634" y="192" width="302" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="644" y="206.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">2026-12-07</text>
  <rect x="634" y="227" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M636.5,232.5 L638.8,234.8 L642.8,230" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="651" y="236" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Required</text>
  <rect x="740" y="227" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M742.5,232.5 L744.8,234.8 L748.8,230" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="757" y="236" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Date</text>
  <text x="634" y="262" fill="#4ade80" fontSize="9" fontFamily="ui-monospace, monospace">2026-12-07 given → 12/07/2026 sent</text>
  <rect x="624" y="282" width="322" height="58" rx="6" fill="rgba(255,159,10,0.08)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="634" y="299" fill="#fb923c" fontSize="8.5" fontFamily="system-ui, sans-serif">On a connector without a format nor a function:</text>
  <text x="634" y="312" fill="#fb923c" fontSize="8.5" fontFamily="system-ui, sans-serif">The dates of ORDER_DATE are sent as given</text>
  <text x="634" y="325" fill="#fb923c" fontSize="8.5" fontFamily="system-ui, sans-serif">(2026-12-07) … Set it under Connection → Date format.</text>
  <rect x="20" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Date format</text>
  <text x="30" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">written: always wins</text>
  <line x1="200" y1="167.0" x2="254" y2="168" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cnd-arrow)"/>
  <rect x="20" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">What is detected</text>
  <text x="30" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">said under the blank field</text>
  <line x1="200" y1="217.0" x2="254" y2="196" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cnd-arrow)"/>
  <rect x="20" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Detected by</text>
  <text x="30" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">an application's function</text>
  <line x1="200" y1="267.0" x2="254" y2="252" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cnd-arrow)"/>
  <rect x="1000" y="220" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="235" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Variable of type Date</text>
  <text x="1010" y="248" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ticked on the parameter</text>
  <line x1="1000" y1="237.0" x2="751" y2="232" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cnd-arrow)"/>
  <rect x="1000" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Warning</text>
  <text x="1010" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">dates sent as given</text>
  <line x1="1000" y1="317.0" x2="946" y2="311" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cnd-arrow)"/>
</svg>

| Field (Connection) | Default | Effect |
|---|---|---|
| **Date format** | blank | How the server reads a date — `MM/dd/yyyy`, `dd.MM.yyyy`, `yyyyMMdd`: one year (`yyyy` or `yy`), one month (`MM` or `M`) and one day (`dd` or `d`), with or without separators. A format written here always wins. |
| **Date format detected by** | *No function — the format above only* | When **Date format** is blank: an application's function that asks the server how it reads a date — for JD Edwards, `nomajde.ais_steps:j_date_format` reads the account's format from AIS. It is asked once per environment — once per user when each call is made [as the signed-in user](#api-user-jwt) —, kept until the next reload, and asked again a minute after a failure. |

Under the blank **Date format**, the editor says what applies: *Blank: the format detected on the server is used — MM/dd/yyyy* (↻ asks the server again), *Save the connector: its date format is then detected on the server* for a function not saved yet, or — in orange — *Not detected (…)* and *Blank and nothing detects it: a date is sent as given (2026-12-07)…*. The **Test** card writes the dates the same way.

On an endpoint, a variable is a date when **Date** is ticked among its fields (stage *Inputs*): a value given as `2026-12-07` is sent in the connector's format, any other value as it is given. An endpoint with date variables on a connector that neither writes nor detects a format says so above its variables — *The dates of ORDER_DATE are sent as given (2026-12-07)…* —, and **Deploy → Integrity** warns about it too (*Date format not set*).

When the server refuses a call and its error speaks of a date, the error says, in the user's language, how each date was sent — as given, or in which format, written or detected — and which setting of which connector decides it. The assistant reads the same text, and explains instead of trying again.

A function for **Date format detected by** is a function of an application's plugin (`j_` name): it receives `connectors`, `connector` (the connector's name), `pool` (the environment) and `settings` when it declares them, and answers the pattern — `"MM/dd/yyyy"` or `{"date_format": "MM/dd/yyyy"}`. Anything else is not a format: the dates are then sent as given, and the editor and the server log say why.

### A session on the server \{#api-session\}

<svg viewBox="0 0 1200 290" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="aps-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="aps-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="aps-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="aps-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="248" rx="14" fill="url(#aps-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">SESSION</text>
  <text x="240" y="64" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">For a server that keeps something between calls (JD Edwards AIS: the form a button opened, the next call</text>
  <text x="240" y="77" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">acting on it). An endpoint that writes &#123;&#123;session&#125;&#125; in its path, body, query or headers is made in a session.</text>
  <text x="240" y="110" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Started by</text>
  <rect x="420" y="96" width="300" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="430" y="109.5" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">ais_session_start ▾</text>
  <text x="732" y="110" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">called with the connector's account</text>
  <text x="240" y="142" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Session in its answer</text>
  <rect x="420" y="128" width="300" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="430" y="141.5" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">userInfo.token</text>
  <text x="240" y="174" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Kept from each answer</text>
  <rect x="420" y="160" width="300" height="56" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="430" y="175" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">stackId = stackId</text>
  <text x="430" y="190" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">stateId = stateId</text>
  <text x="430" y="205" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">rid = rid</text>
  <text x="732" y="174" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">sent back as &#123;&#123;session.name&#125;&#125;</text>
  <text x="240" y="242" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Ended by</text>
  <rect x="420" y="228" width="300" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="430" y="241.5" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">ais_session_end ▾</text>
  <text x="732" y="242" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">None: the server's own timeout</text>
  <rect x="20" y="89" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="104" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Started by</text>
  <text x="30" y="117" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the sign-in endpoint</text>
  <line x1="200" y1="106.0" x2="236" y2="106" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#aps-arrow)"/>
  <rect x="20" y="171" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="186" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Kept from each answer</text>
  <text x="30" y="199" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">name = where the answer gives it</text>
  <line x1="200" y1="188.0" x2="236" y2="174" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#aps-arrow)"/>
  <rect x="20" y="221" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="236" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ended by</text>
  <text x="30" y="249" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">when the run ends, whatever happened</text>
  <line x1="200" y1="238.0" x2="236" y2="238" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#aps-arrow)"/>
  <rect x="1000" y="121" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="136" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Session in its answer</text>
  <text x="1010" y="149" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">where the token is read</text>
  <line x1="1000" y1="138.0" x2="720" y2="138" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#aps-arrow)"/>
</svg>

Some servers keep something between calls: JD Edwards' AIS keeps the form a button opened, and the next call acts on it. The calls then name a **session** of the server. The *Session* section of the **Authentication** card says how the connector starts and ends one:

| Field | Meaning |
|---|---|
| **Started by** | The endpoint of this connector that signs in and answers a session — for AIS, the token request —, called with the connector's account (`{{username}}` / `{{password}}`). *No session*: the connector works without one. |
| **Session in its answer** | Where that answer gives the session, a dot path (`userInfo.token`). Needed with **Started by**. |
| **Kept from each answer** | One line per value, `name = where the answer gives it`: what the next call must send back, read by an endpoint as `{{session.name}}` — for AIS, `stackId`, `stateId` and `rid`, the place in the form stack, which every call moves on. Blank until an answer gives it. |
| **Ended by** | The endpoint that ends it, its `{{session}}` filled — for AIS, the logout. None: the server ends the session at its own timeout. |

An endpoint that writes `{{session}}` — or `{{session.<name>}}` — in its path, its body, its query parameters or its headers is **made in a session**: the connector fills them, never the caller.

- **In a service**, one session per connector and server lasts the whole run and is ended when the run ends — finished, refused or failed, a cancellation included; a service it calls shares it. See [Where a service runs](./build/services.md#where).
- **Called on its own** — from a screen, a test, the connector's **Test** tab —, such an endpoint gets a session for that call, opened before it and ended after it.
- **With OAuth2**, the session is opened and ended without the connector's token, and its starting endpoint signs in with `{{username}}` / `{{password}}` in its body — see [A sign-in that gives a token](#api-token-signin).
- A session the server refuses to open fails the call that needed it, with the server's answer.

Saving the connector checks the section: an endpoint that names `{{session}}` needs **Started by** and **Session in its answer**; **Started by** and **Ended by** name endpoints of this connector; the starting endpoint cannot itself name `{{session}}`. An endpoint served by a function or a service is never made in a session: it makes its own calls.

Nomajde's AIS connector is delivered with its session set — see [An entry through several forms, one session](../nomajde/ais/services.md#service-session).

### One server per environment \{#api-environments\}

When the screens run on a [multi-pool connector](#multi-pool) — several JD Edwards environments — each environment usually has its own AIS server. The **Environments** card gives the API connector one server per environment; the endpoints stay defined once.

| Field | Effect |
|---|---|
| **Environment (pool)** | The environment (pool) of the connector's own server — its **Server**, or its **Base URL** and credentials. Required as soon as there is another environment. |
| **Other environments** | One entry per other pool: its **Server** — an HTTP server pool, whose address, account, secrets and TLS check are then read —, or, set on the connector, **Base URL**, **Username**, **Password**, **Token**, **SSL Verify**. A blank field takes the connector's value. Passwords and tokens are encrypted when saved. The line of an environment shows `→ pool` or its base URL. |

Nobody chooses the server. A call follows the environment the screen runs on — the **Pool** picked under the application list — and the environment of a job or of its step. That covers screen actions (`call_api`), the applications' functions and pages, `/api/http` and the AI assistant.

With no pool picked, the SQL connectors read their main database, and the API connector calls the server of that same database — not its own when its **Environment (pool)** names another one. When the two differ, the server log says so at start. (When the SQL connectors of its environments have different main databases, the connector's own server is called.)

A call made for one of the connector's environments with no server is **refused** ("no target for pool …"); it is never sent to the connector's own server, which is another environment — often production. The environments are the connector's pool plus every pool of the SQL connectors running on it, so a JDE environment added on the SQL side and forgotten here is refused too. The card lists those environments without a server, and so does *Settings → Integrity*.

```toml
[connectors.ais_connection]
server = "jde_ais"                          # the HTTP server pool of production
pool = "jdedwards"                          # the environment of that server

[connectors.ais_connection.targets.jdedwards_dev]
server = "jde_ais_dev"                      # the HTTP server pool of this environment
```

An application that reads an API alone — no SQL connector — offers the same choice: the connector's environments are its own pool and the pools of its other environments, and the **Pool** list under the application list offers them as it offers a SQL connector's databases. The calls follow the pick, through the `X-Liberty-Pool` header.

To name the environment before a sensitive call, use `#POOL#` in a `confirm` message: `Reset the password of {INPUT.user} on #POOL#?`. An upgrade of the licensed apps keeps an install's `server`, `pool` and `targets`.

---

## Schema discovery and column hints \{#schema-discovery-and-column-hints\}

A query has no declared column list: the columns are those the database returns when it runs. How a column looks on a screen is decided, in this order, by:

1. the **column settings of the screen** (Columns tab) — label, format, width, rule, conditions;
2. the **dictionary entry** whose key is the column's name, or the one named in the column's `dd` field — label per language, format, rule (Boolean, enum, lookup…);
3. otherwise the column's name and the default display for its type.

A column does not need a setting of its own: a dictionary entry with its name is enough. See [Dictionary](./dictionary.md#column-reference) and [Screens → Columns](./build/screens/columns.md).

---

## Permissions

Each query and each endpoint has its own permission:

| Permission | Allows |
|---|---|
| `sql:<connector>:<query>` | Running the query — read or write alike. |
| `api:<connector>:<endpoint>` | Calling the endpoint. |

They are granted through roles: allowing a menu entry grants what it opens, and the **Other access** tab grants a query, an endpoint or a whole connector — patterns such as `sql:billing:report_*` are accepted. See [Roles & permissions](./build/secure/roles-and-permissions.md#other).

### Who edits the connectors \{#who-edits\}

The Connectors page is for the superusers and for a developer (`liberty:develop`, see [Roles & permissions](./build/secure/roles-and-permissions.md)). A developer builds the connectors, their queries and their endpoints, never the installation's secrets:

- **the pools stay a superuser's** — a developer reads them without their passwords, and a connectors save of his never writes a pool;
- **Liberty's own pools are out of reach** — the databases holding the accounts and roles, the job runs and approvals, the change packages, the inbox, the cutover plans…: a connector on one of them is not added, changed, moved there or removed, and its tables, schemas and SQL test are refused (403);
- **a secret never follows its server elsewhere** — when he points an API connector at another place (its **Base URL**, its token endpoint, an absolute endpoint path, its **Server**, an environment's), the secrets he did not type again are dropped: passwords, tokens, signing keys, `ENC:` values and `${VARIABLE}` references. **Save** says which — *Pointed at another server, it goes without the secrets that were not typed again (…): type that server's own.* A new connector or a new pool does not take a secret written for another server either;
- **no new `${VARIABLE}`** — a reference to the server's environment that is not already written at the same place is refused: a superuser writes it.

A write under `/admin` that breaks one of these rules, whatever the route, is undone — every configuration file put back as it was — and answered 403.

---

## Tips

- **Name queries after the entity** — `invoices_get`, `invoices_by_status_get` — the lists read themselves.
- **Describe the queries** the AI assistant should use: label and description (stage *What it is*).
- **Prefer the dictionary to per-screen labels**: one entry serves every screen.
- **Put a server's address and account in a pool**, not on the API connector: one place to change a password, and a connector an upgrade can refresh.
- **Say how the server reads a date** — **Date format**, or the function that detects it — as soon as an endpoint takes a date: tick **Date** on those variables.
- **Keep secrets out of the files** with `${VARIABLE}` references when a secrets manager is used — see [Encryption & secrets](./configuration/encryption-secrets.md).

---

## Under the hood

Connectors and pools are stored in `connectors.toml`, in the apps configuration folder. The Liberty Next pages are the normal way to edit them; the same configuration is reachable through the REST API under `/admin/config/connectors` — see [REST API](../references/rest-api.md#admin-config).

---

## What's next

- [Queries — overview](./build/queries/overview.md) — the four kinds of queries and their editors.
- [Dictionary](./dictionary.md) — labels, formats and lists of values of the columns.
- [Parameter binding](./build/queries/parameter-binding.md) — parameters, built-ins and tokens.
- [Screens](./build/screens/overview.md) — grids and dialogs on the queries.
