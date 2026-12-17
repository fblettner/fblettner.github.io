---
title: Developers
description: "Liberty Next developers without superuser rights: the liberty:develop permission opens the Liberty Next workspace — Studio, connectors, screens, menus, services, tests, dashboards, packages — without Administer; what stays a superuser's (settings, pools, access, Liberty's own databases, installing applications, approvals), and the predefined Liberty developer role."
keywords: [Liberty Next, developer, liberty:develop, Liberty developer, superuser, Administer, workspace, Studio, connectors, roles, permissions, job approval]
---

# Developers

Building the applications — connectors, screens, menus, services, dashboards, packages — does not require a superuser. The permission **`liberty:develop`** opens the **Liberty Next** workspace without its **Administer** folder: a developer builds and delivers the applications, while the installation itself — its settings, its connections, who signs in, Liberty's own databases — stays a superuser's.

Access: a role gives it in **Liberty Next → Administer → Access → Roles**, tab **Other access**, type **Liberty Next** — *Build the applications in Liberty Next (connectors, screens, menus, actions, Studio, packages) — not Administer*; or add the predefined role [Liberty developer](#role).

---

## At a glance

<svg viewBox="0 0 1200 480" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="accv-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="accv-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="accv-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="accv-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="450" rx="14" fill="url(#accv-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Liberty Next — as a developer sees it</text>
  <rect x="240" y="64" width="250" height="390" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="88" fill="#e2e8f0" fontSize="10" fontFamily="system-ui, sans-serif">Overview</text>
  <text x="254" y="114" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">▾ Build</text>
  <text x="266" y="129" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Studio · New application · Interfaces · Assi…</text>
  <text x="254" y="152" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">▾ Data</text>
  <text x="266" y="167" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Connectors · Dictionary</text>
  <text x="254" y="190" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">▾ Screens</text>
  <text x="266" y="205" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Screens · Menus</text>
  <text x="254" y="228" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">▾ Logic</text>
  <text x="266" y="243" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Services · Tests · Notifications · AI</text>
  <text x="254" y="266" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">▾ Insight</text>
  <text x="266" y="281" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Dashboards · Charts · Explorer · Report temp…</text>
  <text x="254" y="304" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">▾ Operate</text>
  <rect x="436" y="293" width="44" height="15" rx="7.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="458.0" y="303.7" fill="#4ade80" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">read</text>
  <text x="266" y="319" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Test results · Monitoring · Databases · Jobs</text>
  <text x="254" y="342" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">▾ Deploy</text>
  <text x="266" y="357" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Integrity · Package · Changes · History</text>
  <text x="254" y="380" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">▾ Document</text>
  <text x="266" y="395" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Developer reference · Release notes · API</text>
  <rect x="248" y="404" width="234" height="22" rx="5" fill="rgba(255,69,58,0.06)" stroke="rgba(255,69,58,0.35)" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="254" y="419" fill="#f87171" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Administer — not shown</text>
  <rect x="506" y="64" width="454" height="200" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="520" y="86" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A role → Other access</text>
  <text x="520" y="104" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">What the menus do not say: … building the applications.</text>
  <rect x="520" y="114" width="103" height="18" rx="9.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="571.5" y="126.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">liberty:develop  ×</text>
  <rect x="520" y="144" width="89" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="521" y="145" width="45" height="20" rx="4" fill="rgba(50,215,75,0.18)" stroke="#4ade80" strokeWidth="1"/>
  <text x="543.5" y="158.0" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✓ Allow</text>
  <line x1="567" y1="148" x2="567" y2="162" stroke="#334155" strokeWidth="1"/>
  <text x="588.0" y="158.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">⊘ Deny</text>
  <rect x="617" y="144" width="110" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="627" y="158.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Liberty Next  ▾</text>
  <rect x="520" y="174" width="426" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="530" y="188.5" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Build the applications in Liberty Next (connectors, screens…) — not Administer</text>
  <rect x="890" y="206" width="56" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="918.0" y="220.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Add</text>
  <text x="520" y="250" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Given by name only: Full access does not give it.</text>
  <rect x="506" y="278" width="454" height="176" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="520" y="300" fill="#f87171" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Stays a superuser's</text>
  <text x="520" y="322" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">· App settings · Pools · Access · Theme</text>
  <text x="520" y="343" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">· Liberty's own databases (accounts, runs…)</text>
  <text x="520" y="364" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">· Installing or removing an application</text>
  <text x="520" y="385" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">· Backup or drop of a database, log level, purge</text>
  <text x="520" y="406" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">· Package import, change package applied, promotion</text>
  <text x="520" y="427" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">· Approving the job steps that reach the server</text>
  <rect x="20" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The workspace</text>
  <text x="30" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">in the app picker</text>
  <line x1="200" y1="97.0" x2="254" y2="84" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accv-arrow)"/>
  <rect x="20" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Every builder</text>
  <text x="30" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">connectors, screens, menus…</text>
  <line x1="200" y1="217.0" x2="254" y2="152" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accv-arrow)"/>
  <rect x="20" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Operate in read</text>
  <text x="30" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">jobs edited with nomaflow:edit</text>
  <line x1="200" y1="317.0" x2="436" y2="300" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accv-arrow)"/>
  <rect x="20" y="410" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="425" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">No Administer</text>
  <text x="30" y="438" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a superuser's pages</text>
  <line x1="200" y1="427.0" x2="254" y2="415" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accv-arrow)"/>
  <rect x="1000" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The permission</text>
  <text x="1010" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Other access → Liberty Next</text>
  <line x1="1000" y1="117.0" x2="616" y2="123" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accv-arrow)"/>
  <rect x="1000" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Or the predefined role</text>
  <text x="1010" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Liberty developer</text>
  <line x1="1000" y1="217.0" x2="946" y2="250" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accv-arrow)"/>
  <rect x="1000" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Refused to a developer</text>
  <text x="1010" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">403, nothing written</text>
  <line x1="1000" y1="347.0" x2="666" y2="296" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accv-arrow)"/>
</svg>

---

## What a developer opens \{#opens\}

The workspace shows in the application picker as it does for a superuser, without **Administer**:

| Folder | Pages |
|---|---|
| **Overview** | The applications and their pages, in read — installing or removing an application stays a superuser's. |
| **Build** | Studio, New application (its database and its pool included), Interfaces, the Screen Assistant and the assistant's building tools. |
| **Data** | Connectors — queries, endpoints, the SQL and API tests, the pools' schemas —, Dictionary. |
| **Screens** | Screens, Menus. |
| **Logic** | Services, Tests (as `tests:edit`), Notifications rules, AI. |
| **Insight** | Dashboards, Charts, Explorer models, Report templates. |
| **Operate** | In read: Test results, Monitoring (the live view, the server log searched), Databases (the list and the figures), Jobs — editing a job needs `nomaflow:edit`. |
| **Deploy** | Integrity, Package (the build), Change packages, History. |
| **Document** | Developer reference, Documentation reports, Release notes, the API reference. |

The developer reference marks the routes open to a developer with `liberty:develop`.

A link to a workspace page the person may not open says who may: an **Administer** page *Superuser required*, any other page *For a developer or a superuser*. **Tests** and **Test results** also open to whoever holds a tests right (`tests:view`, `tests:run` or `tests:edit`) — they can be put in an application's menu: see [Tests → Access](../tests.md#access).

---

## What stays a superuser's \{#superuser\}

| Area | Superuser only |
|---|---|
| **Administer** | App settings, Pools, Access, Theme. |
| Applications | Installing or removing an application. |
| Databases | A database's backup or drop. |
| Server | A log level changed, the log exported, a retention purge, the AI usage. |
| Delivery | A package imported, a change package applied (and its post-apply steps), promotion to another instance. |
| Jobs | The approval of the job steps that reach the server — see [Nomaflow administration](../../../nomaflow/administration.md#permissions). |

**Liberty's own databases.** The pools that hold the framework's stores — the accounts and roles, the job runs and approvals, the change packages, the saved views, the inbox, the AI usage, the cutover plans — are never reached by a developer: the SQL test, a table's structure, an interface (source or target), a pool's schemas, the dictionary scan, an Explorer model, a report's columns, the Screen Assistant and the assistant's building tools refuse them (*403*), and the Interfaces page does not list them. A connector on one of them is not added, changed or removed, and **New application** is not made on one. The SQL test stays in read and write on the business pools.

**Secrets.** What a developer is shown never carries the server's secrets: the pools without their passwords, an API connector's secret as its reference, and the history of the app settings, pools, accounts, theme and roles neither listed nor restored. A change may not bring a new `${VAR}` reference to the server's environment: a superuser writes those. An API connector pointed at another server by a developer keeps none of the secrets of the previous one — see [Connectors](../../connectors.md).

A change refused on these grounds writes nothing: the configuration is left as it was and the answer is a *403*.

---

## How it is given \{#given\}

- **By name only.** **Full access** — a role holding `*` — does not make a developer: building the applications is a role of its own, given on purpose.
- **A deny wins.** A *Deny* on `liberty:develop` under **Other access** takes it away, whatever another role gives.
- **A superuser is a developer** — and keeps **Administer**.

A developer usually also needs `nomaflow:edit` to edit the jobs, `tests:edit` to write the tests and `ai:chat` for the assistant: the predefined role below holds them.

---

## The Liberty developer role \{#role\}

**Liberty developer** (`liberty_developer`) is Liberty Next's own predefined role, offered on every installation in **Add a predefined role…** — see [Predefined roles](./roles-and-permissions.md#predefined). It gives:

| Right | For |
|---|---|
| `liberty:develop` | The Liberty Next workspace without Administer. |
| `nomaflow:edit`, `tests:edit` | Editing the jobs and writing the tests. |
| `ai:chat` | The assistant. |
| The menus of NomaSX1, NomaJDE, NomaUBL and Nomaflow, in **Read** | Reading the applications built on — their screens and pages, never what acts: an instance restarted, a JD Edwards INI read, NomaUBL's configuration changed. |

NomaHub and Files, which have rights of their own, and the optional demo are not in it. Like every predefined role it [follows the delivery](./roles-and-permissions.md#follow).

---

## What's next

- [Roles and permissions](./roles-and-permissions.md) — the tabs of a role, the predefined roles.
- [Check a user](./check-a-user.md) — what a developer's menu gives, entry by entry.
- [The Liberty Next workspace](../../configuration/settings-ui.md) — the pages of the workspace.
