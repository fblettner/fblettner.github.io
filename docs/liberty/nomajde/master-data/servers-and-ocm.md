---
title: Servers and OCM
description: "JD Edwards data → Servers and OCM in Nomajde: four read-only screens on what JD Edwards EnterpriseOne holds about its own platform — the servers and their details (path codes, shared paths, packages), the data sources, and the Object Configuration Manager (OCM) — read from the system tables of the environment picked, on Oracle, SQL Server and Db2."
keywords: [Nomajde, JD Edwards, JDE E1, CNC, servers, F9650, F9651, data sources, F98611, OCM, Object Configuration Manager, F986101, path code, environment, data source, platform operator]
---

# Servers and OCM

**JD Edwards data → Servers and OCM** gathers four screens on what JD Edwards EnterpriseOne holds about its own platform: **Servers** — the machines and what each is for —, **Server Details** — what each server holds: path codes, shared paths, packages —, **Data Sources** — the server, database and owner of each data source — and **Object Configuration (OCM)** — the data source each environment uses for a table, a report or a function. The questions a CNC administrator answers in several JD Edwards applications are answered here in four grids.

The four screens are **read-only**: nothing is changed in JD Edwards. They read the system tables of the [environment picked](../overview.md#environment), on Oracle, SQL Server and Db2.

---

## At a glance

<svg viewBox="0 0 1320 482" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="sco-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="sco-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="sco-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="sco-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="14" width="880" height="454" rx="14" fill="url(#sco-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <rect x="238" y="30" width="168" height="222" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="50" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">JD EDWARDS DATA</text>
  <text x="250" y="72" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">▾ Servers and OCM</text>
  <rect x="246" y="82" width="152" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="258" y="97" fill="#4a9eff" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Servers</text>
  <text x="258" y="127" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Server Details</text>
  <text x="258" y="157" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Data Sources</text>
  <text x="258" y="187" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Object Configuration (OCM)</text>
  <text x="250" y="220" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">read only · on Oracle,</text>
  <text x="250" y="234" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">SQL Server and Db2</text>
  <text x="424" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Servers</text>
  <text x="424" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">The machines JD Edwards knows and what each one is for.</text>
  <rect x="1024" y="36" width="58" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="1053.0" y="48.2" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">SELECT</text>
  <rect x="424" y="80" width="150" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="434" y="94.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Search…</text>
  <rect x="582" y="80" width="50" height="22" rx="5" fill="url(#sco-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="607.0" y="94.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">▶ Run</text>
  <rect x="1033" y="80" width="49" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1057.5" y="94.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Export</text>
  <rect x="972" y="80" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="999.5" y="94.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Columns</text>
  <rect x="922" y="80" width="44" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="944.0" y="94.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Group</text>
  <rect x="861" y="80" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="888.5" y="94.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Filters</text>
  <rect x="811" y="80" width="44" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="833.0" y="94.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Views</text>
  <rect x="424" y="114" width="658" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="434" y="131.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MACHINE KEY</text>
  <text x="526" y="131.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MACHINE USAGE</text>
  <text x="676" y="131.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PORT</text>
  <text x="724" y="131.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">HOST TYPE</text>
  <text x="828" y="131.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RELEASE</text>
  <text x="890" y="131.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DATA SOURCE</text>
  <rect x="424" y="146" width="658" height="24" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="434" y="161.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">JDEDEPLOY</text>
  <text x="526" y="161.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">15 · Deployment Server</text>
  <text x="676" y="161.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">0</text>
  <text x="724" y="161.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">50 · Intel NT</text>
  <text x="828" y="161.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">E920</text>
  <text x="890" y="161.5" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="424" y="174" width="658" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="434" y="189.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">JDEENT01</text>
  <text x="526" y="189.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">20 · Enterprise Server</text>
  <text x="676" y="189.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">6017</text>
  <text x="724" y="189.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">35 · Linux</text>
  <text x="828" y="189.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">E920</text>
  <text x="890" y="189.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">JDEENT01 - 920 Server Map</text>
  <rect x="424" y="202" width="658" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="434" y="217.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">JDEDB01</text>
  <text x="526" y="217.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">25 · Data Server</text>
  <text x="676" y="217.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">0</text>
  <text x="724" y="217.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">35 · Linux</text>
  <text x="828" y="217.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">E920</text>
  <text x="890" y="217.5" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="424" y="230" width="658" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="434" y="245.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">JDEWEB01</text>
  <text x="526" y="245.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">30 · JAVA Application Server</text>
  <text x="676" y="245.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">8080</text>
  <text x="724" y="245.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">35 · Linux</text>
  <text x="828" y="245.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">E920</text>
  <text x="890" y="245.5" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="424" y="268" width="658" height="186" rx="8" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="438" y="288" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">View · Servers</text>
  <rect x="438" y="298" width="61" height="22" rx="5" fill="rgba(255,255,255,0.04)" stroke="#334155" strokeWidth="1"/>
  <text x="468.5" y="312.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">General</text>
  <rect x="505" y="298" width="61" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="535.5" y="312.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Details</text>
  <rect x="438" y="330" width="630" height="22" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="448" y="344.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MACHINE DETAIL TYPE</text>
  <text x="648" y="344.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NAME</text>
  <text x="788" y="344.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PORT</text>
  <rect x="438" y="356" width="630" height="20" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="448" y="369.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">30 · Environments</text>
  <text x="648" y="369.5" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">PD920</text>
  <text x="788" y="369.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">6017</text>
  <rect x="438" y="380" width="630" height="20" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="448" y="393.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">30 · Environments</text>
  <text x="648" y="393.5" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">PY920</text>
  <text x="788" y="393.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">6017</text>
  <rect x="438" y="404" width="630" height="20" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="448" y="417.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">60 · Server Share Path</text>
  <text x="648" y="417.5" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">\E920</text>
  <text x="788" y="417.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">0</text>
  <text x="1068" y="444" fill="#94a3b8" fontSize="9.5" textAnchor="end" fontFamily="system-ui, sans-serif">✕ Cancel</text>
  <rect x="20" y="60" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="75" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Servers and OCM</text>
  <text x="30" y="88" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">four screens, one folder</text>
  <line x1="200" y1="77.0" x2="238" y2="72" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#sco-arrow)"/>
  <rect x="20" y="190" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="205" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The machines</text>
  <text x="30" y="218" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">what each one is for</text>
  <line x1="200" y1="207.0" x2="424" y2="172" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#sco-arrow)"/>
  <rect x="20" y="338" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="353" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A row opens its record</text>
  <text x="30" y="366" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">General, then Details</text>
  <line x1="200" y1="355.0" x2="438" y2="308" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#sco-arrow)"/>
  <rect x="1120" y="40" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="55" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Read only</text>
  <text x="1130" y="68" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">nothing written in JD Edwards</text>
  <line x1="1120" y1="57.0" x2="1082" y2="46" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#sco-arrow)"/>
  <rect x="1120" y="120" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Filters, group, export</text>
  <text x="1130" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the usual grid tools</text>
  <line x1="1120" y1="137.0" x2="1056" y2="102" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#sco-arrow)"/>
  <rect x="1120" y="348" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="363" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Details</text>
  <text x="1130" y="376" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">path codes, shared paths…</text>
  <line x1="1120" y1="365.0" x2="1068" y2="368" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#sco-arrow)"/>
</svg>

---

## How the screens work \{#grids\}

Each screen is a grid on one JD Edwards system table, loaded when it opens: search, **Advanced filters**, **Views**, **Filters**, **Group**, **Columns**, and export to Excel. The advanced filters offer the columns a person searches by — named for each screen below.

A value that JD Edwards codes with a UDC — a machine usage, a host type, a data source type, an object type, a status — shows as two columns: the code (**… (ID)**) and its description.

A row opens its **record**, a dialog titled **View** and the screen's name — *View · Servers* — with a **General** tab that shows every column of the row. On **Servers**, a **Details** tab lists the server details of that machine. The record is for reading: it closes with **Cancel**.

The last columns of each table are JD Edwards' audit columns: **User ID**, **Program ID**, **Work Station ID**, **Date Updated**, **Time Last Updated** — who changed the row last, from which program, and when.

---

## Servers \{#servers\}

**Servers** lists the machines JD Edwards knows (F9650): the deployment server, the enterprise servers, the database servers, the web servers. A machine appears once per use, so a server that is both enterprise and database server has two rows.

| Column | Content |
|---|---|
| **Machine Key** | The machine's name. |
| **Machine Usage** | What it is for: deployment server, enterprise server, data server, Java application server… |
| **Port Number** | The port of that use (`6017` for an enterprise server, `0` when the use has none). |
| **Description** | The description typed in JD Edwards. |
| **Host Type** | The platform — Intel NT, Linux, AS/400… |
| **Release** | The JD Edwards release (`E920`). |
| **Data Source**, **Data Source Type** | The server map data source of an enterprise server, and its database type. |
| **Logical Machine Name**, **Primary User**, **Location** | The machine's logical name, its primary user and its location. |
| **Deployment Server Name**, **Primary Deployment Server** | The deployment server it depends on, and whether it is the primary one. |
| **Package Name**, **Package Date / Time**, **Package Update Name**, **Package Update Date / Time**, **System Update Date / Time** | The package deployed on the machine, the last update package, and the last system update. |

Advanced filters: **Machine Key**, **Machine Usage**, **Description**, **Host Type**, **Release**, **Location**.

The record's **Details** tab lists the rows of [Server Details](#server-details) of the machine, all ports together.

---

## Server Details \{#server-details\}

**Server Details** lists what each server holds (F9651): one row per machine, port, detail type and name.

| Column | Content |
|---|---|
| **Machine Key**, **Port Number** | The machine and the port the detail belongs to. |
| **Machine Detail Type** | The kind of detail: environments, install paths, server share path, server status, the JAS install path, the HTML client login, the protocol, the server URL… |
| **Machine Detail Record Name** | The value of the detail — for the type *Environments*, a path code or an environment (`PD920`, `PY920`). |
| **Logical Machine Name** | The machine's logical name. |
| **Server Share Path** | The shared path, for a detail that has one. |

Advanced filters: **Machine Key**, **Machine Detail Type**, **Machine Detail Record Name**.

Filtering on the detail type *Environments* answers *which server serves `PD920`?*; grouping by **Machine Key** gives each machine's own list.

---

## Data Sources \{#data-sources\}

**Data Sources** says where the data is (F98611): for each data source, its server, its database and the owner of its tables.

| Column | Content |
|---|---|
| **Data Source** | Its name — *Business Data - PROD*, *Central Objects - PD920*, *System - 920*… |
| **Data Class**, **Data Source Type** | What it holds (business data, central objects, control tables…) and the database type (Oracle, SQL Server, Db2…). |
| **Server Name**, **Database Name**, **Object Owner ID** | The database server, the database, and the owner — the schema or library — of its tables (`PRODDTA`, `PD920`). |
| **DLL Name**, **Library List Name**, **Library Name** | The database driver, and for Db2 for i the library list and the library. |
| **Use Connect ID/PWD (Y/N)**, **Use Table Owner (Y/N)**, **Use Decimal Shift (Y/N)**, **Use Julian Dates (Y/N)**, **Concurrency** | The data source's settings as JD Edwards uses them. |
| **Database Instance**, **Server Port Number**, **JDBNET Use Flag**, **Unicode Flag**, **LOB Support Flag** | The instance, the port, and the data source's flags. |

Advanced filters: **Data Source**, **Data Class**, **Data Source Type**, **Server Name**, **Database Name**, **Object Owner ID**.

---

## Object Configuration (OCM) \{#ocm\}

**Object Configuration (OCM)** gives the data source each environment uses for an object (F986101): where a table is read, where a report runs, where a business function is called — for everybody (`*PUBLIC`) or for one user or role.

| Column | Content |
|---|---|
| **Environment Name** | The environment the mapping belongs to (`PD920`, `JPD920`, a deployment environment…). |
| **Object Name** | The object — a table, a report, a business function —, or `DEFAULT` for the mapping of every object of that type. |
| **Object Type** | `TBLE` for a table, `UBE` for a report, `BSFN` for a business function… |
| **User / Role** | Who the mapping is for: `*PUBLIC`, a role or a user. |
| **Object Status** | Whether the mapping is active. |
| **Data Source**, **Data Source Mode** | The data source used, and whether it is the primary one. |
| **Override Application**, **Product Code** | The application the mapping is limited to (`*ALL` for every one), and the product code of the object. |

Advanced filters: **Environment Name**, **Object Name**, **Object Type**, **User / Role**, **Object Status**, **Data Source**.

The OCM holds thousands of rows: start from the advanced filters — an environment and an object to see where a table is read, an environment and a user or role to list what is mapped for them only, a data source to see which objects point at it.

---

## Access \{#access\}

The **Servers and OCM** folder is held by the predefined roles **Platform operator** and **Administrator** (see [Predefined roles](../overview.md#roles)); a role that holds the folder follows the screens a later version adds to it. The connection used to read JD Edwards needs read access to F9650, F9651, F98611 and F986101, in the system library.

---

## Tips & best practices \{#tips\}

- Before an upgrade or a new environment, export **Data Sources** and **Object Configuration (OCM)**: they are the platform's map, as JD Edwards itself holds it.
- To find why a user sees other data than their colleagues, filter the OCM on the environment and on that user or one of their roles: a mapping for a user or a role takes precedence over `*PUBLIC`.
- An inactive mapping in **Object Status** stays in the table: filter on the active ones to read what JD Edwards really uses.
- With several JD Edwards behind the connector, pick the environment first: the four screens read the system tables of the one picked.

---

## Related

- [Architecture](../monitoring/architecture.md) — the platform drawn from Server Manager and the database.
- [Server Manager](../monitoring/server-manager.md) — the instances, read live from the console.
- [Companies, items, setup and OMW](./delivered-screens.md) — the other screens delivered on the JD Edwards tables.
