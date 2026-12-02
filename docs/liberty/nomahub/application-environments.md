---
title: Applications' environments
description: "NomaHub → JD Edwards, NomaSX1, NomaJDE: each application's environments set up from one form — a JD Edwards environment's database, AIS server and Server Manager, an application's own database — its pools written and bound to the application's connectors; users then pick the environment."
keywords: [NomaHub, environments, JD Edwards, AIS, Server Manager, NomaSX1, NomaJDE, Nomasx-1, Nomajde, pool, database, Test connection, environment picker]
---

# Applications' environments

An application says what **one of its environments** is made of: a JD Edwards environment is a database, an AIS server and a Server Manager; a NomaUBL environment is a NomaUBL server; NomaSX1 and NomaJDE each keep their own database. NomaHub sets these environments up from **one form per environment**: every part of it — database or server — in one place, saved together and bound to the application's connectors. Users then pick the environment under the application list.

Access: **NomaHub → JD Edwards**, **NomaHub → NomaSX1**, **NomaHub → NomaJDE** (and **NomaHub → Hubs** for the hubs themselves, see [Hubs](./hubs.md#hubs)).

---

## At a glance

<svg viewBox="0 0 1200 410" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nhapp-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nhapp-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nhapp-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nhapp-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="370" rx="14" fill="url(#nhapp-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">JD Edwards</text>
  <text x="240" y="62" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">The JD Edwards environments NomaSX1 and NomaJDE work on — users pick the environment.</text>
  <rect x="830" y="32" width="57" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="858.5" y="46.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Discard</text>
  <rect x="893" y="32" width="42" height="22" rx="5" fill="url(#nhapp-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="914.0" y="46.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save</text>
  <rect x="240" y="76" width="190" height="134" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="94" fill="#94a3b8" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">JD Edwards environment</text>
  <rect x="248" y="102" width="174" height="30" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="258" y="115" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">first (the application's own)</text>
  <text x="258" y="127" fill="#94a3b8" fontSize="7.5" fontFamily="ui-monospace, monospace">oracle://srv-a:1521/JDEPROD</text>
  <rect x="248" y="136" width="174" height="30" rx="6" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="258" y="149" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">test</text>
  <text x="258" y="161" fill="#94a3b8" fontSize="7.5" fontFamily="ui-monospace, monospace">oracle://srv-a:1521/JDETEST</text>
  <rect x="248" y="176" width="117" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="306.5" y="189.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Add an environment</text>
  <rect x="442" y="76" width="518" height="300" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="456" y="96" fill="#e2e8f0" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">JD EDWARDS ENVIRONMENT · TEST</text>
  <rect x="880" y="84" width="50" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="905.0" y="97.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Remove</text>
  <rect x="456.0" y="108" width="158.0" height="46" rx="8" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="466.0" y="126" fill="#4a9eff" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">JD EDWARDS DATABASE</text>
  <text x="466.0" y="142" fill="#cbd5e1" fontSize="8" fontFamily="ui-monospace, monospace">srv-a:1521 / JDETEST</text>
  <rect x="622.0" y="108" width="158.0" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="632.0" y="126" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">AIS SERVER</text>
  <text x="632.0" y="142" fill="#cbd5e1" fontSize="8" fontFamily="ui-monospace, monospace">srv-b:7077/jderest/v2</text>
  <rect x="788.0" y="108" width="158.0" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="798.0" y="126" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SERVER MANAGER</text>
  <text x="798.0" y="142" fill="#cbd5e1" fontSize="8" fontFamily="ui-monospace, monospace">srv-b:8998/manage/…</text>
  <text x="456" y="174" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">The environment's business data and control tables · jdedwards_test</text>
  <rect x="456.0" y="184" width="63.2" height="36" rx="6" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="464.0" y="206" fill="#cbd5e1" fontSize="8" fontWeight="700" fontFamily="system-ui, sans-serif">Database</text>
  <rect x="525.2" y="184" width="63.2" height="36" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="533.2" y="206" fill="#cbd5e1" fontSize="8" fontWeight="700" fontFamily="system-ui, sans-serif">Account</text>
  <rect x="594.4" y="184" width="63.2" height="36" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="602.4" y="206" fill="#cbd5e1" fontSize="8" fontWeight="700" fontFamily="system-ui, sans-serif">Schemas</text>
  <rect x="663.6" y="184" width="63.2" height="36" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="671.6" y="206" fill="#cbd5e1" fontSize="8" fontWeight="700" fontFamily="system-ui, sans-serif">Database links</text>
  <rect x="732.8" y="184" width="63.2" height="36" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="740.8" y="206" fill="#cbd5e1" fontSize="8" fontWeight="700" fontFamily="system-ui, sans-serif">Tuning</text>
  <rect x="806" y="191" width="140" height="22" rx="5" fill="url(#nhapp-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="876.0" y="205.5" fill="#e2e8f0" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Test connection</text>
  <text x="456" y="242" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DATABASE TYPE</text>
  <rect x="456" y="248" width="150" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="466" y="262.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Oracle</text>
  <text x="616" y="242" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">HOST</text>
  <rect x="616" y="248" width="150" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="626" y="262.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">srv-a</text>
  <text x="776" y="242" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PORT</text>
  <rect x="776" y="248" width="150" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="786" y="262.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">1521</text>
  <text x="456" y="290" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SERVICE NAME</text>
  <rect x="456" y="296" width="150" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="466" y="310.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">JDETEST</text>
  <text x="456" y="346" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">A new environment starts as a copy of the first one's pools, without passwords.</text>
  <rect x="20" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Its environments</text>
  <text x="30" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the first one is the application's</text>
  <line x1="200" y1="117.0" x2="250" y2="116" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhapp-arrow)"/>
  <rect x="20" y="190" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="205" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Add an environment</text>
  <text x="30" y="218" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">its pools named after it</text>
  <line x1="200" y1="207.0" x2="248" y2="186" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhapp-arrow)"/>
  <rect x="20" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The picked part's pool</text>
  <text x="30" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">as in the Pools editor</text>
  <line x1="200" y1="317.0" x2="456" y2="260" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhapp-arrow)"/>
  <rect x="1000" y="40" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="55" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Discard · Save</text>
  <text x="1010" y="68" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">pools written and bound</text>
  <line x1="1000" y1="57.0" x2="910" y2="56" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhapp-arrow)"/>
  <rect x="1000" y="120" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Its parts as stages</text>
  <text x="1010" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">database, AIS, Server Manager</text>
  <line x1="1000" y1="137.0" x2="900" y2="130" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhapp-arrow)"/>
  <rect x="1000" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Test connection</text>
  <text x="1010" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">before saving</text>
  <line x1="1000" y1="217.0" x2="940" y2="202" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhapp-arrow)"/>
</svg>

---

## The form \{#form\}

The page lists the application's environments on the left — the first one is the application's own, *first (the application's own)*, then the others by name, each with its main address. **Add an environment** starts a new one.

The environment picked shows its parts as **stages** above the form (database parts in blue, servers in green), each with its address and its account; a part still without an address is flagged and the form says what is left to fill in. The picked part shows its help line, the name of the pool it writes (`jdedwards_test`), then that pool **whole**, in the same form as the Pools editor — the database or server, the account, the schemas, the database links, the tuning — and **Test connection**. See [Pools](../framework/connectors.md#pools).

**Discard** / **Save** sit in the page header. **Save** writes the pools — their passwords and signing keys encrypted —, binds them to the application's connectors and reloads Liberty. A password or a signing key left blank keeps the one already stored.

### A new environment \{#new\}

A new environment asks its **Name** (lower-case letters, digits and `_`): its pools are named after it (`jdedwards_test`, `jde_ais_test`, `jde_server_manager_test`). It starts as a **copy of the first environment's pools** — their schemas, database links, tuning and options — without their passwords: what differs is changed (the addresses, the schema names), the passwords typed.

### Remove an environment \{#remove\}

**Remove** asks how: **Keep its pools** (the application's connectors no longer use it, the pools stay in Liberty) or **Delete its pools too**. The first environment and an application's own database are never removed.

---

## JD Edwards \{#jdedwards\}

**NomaHub → JD Edwards** holds the JD Edwards environments [Nomasx-1](../nomasx1/overview.md) and [Nomajde](../nomajde/overview.md) read; it shows when either application is part of the licence. Each environment has three parts:

| Part | What it is |
|---|---|
| **JD Edwards database** | The environment's business data and control tables (Oracle, SQL Server or Db2): the account Liberty reads with. |
| **AIS server** | The environment's AIS (`…/jderest/v2`): the account Liberty calls it with, and the key that signs a token per user when users act as themselves. |
| **Server Manager** | The environment's Server Manager REST API (`…/manage/mgmtrestservice`): the account Liberty reads the platform with. |

Saved, the database is added to the JD Edwards connector's databases and each server becomes a server of its connector for that environment. The users of either application then pick the environment in the list under the application list; everything they read follows it — see [The JD Edwards environment picked](../nomajde/overview.md#environment).

---

## NomaSX1 and NomaJDE \{#own-database\}

**NomaHub → NomaSX1** and **NomaHub → NomaJDE** hold each application's **own database** — the PostgreSQL database where it keeps what it computes:

| Page | Part | What it holds |
|---|---|---|
| **NomaSX1** | **NomaSX1 database** | Licences, reviews, results. |
| **NomaJDE** | **NomaJDE database** | Cross reference, upgrade plans, snapshots. |

An application has one such database: the page opens directly on it, which is changed, never added nor removed.

---

## NomaUBL \{#nomaubl\}

A NomaUBL environment has one part, **NomaUBL server**: its address behind the hub (`https://srv-a:8100/prod/`), Liberty's account in it, and its acting-user secret (`global.actingUserSecret`) so that each user reads his own inbox. It is set up from the hub's environment itself, with **Attach to NomaUBL** — see [Attach an environment to NomaUBL](./nomaubl-environments.md#attach).

---

## Access \{#access\}

These pages are for a **superuser**: they write Liberty's pools and connectors, and the server refuses anyone else. Each menu entry shows only when its application is part of the licence.

The same environments can be set up from Liberty's own administration, for every application at once — see [Environments](../framework/environments.md).

---

## Tips & best practices \{#tips\}

- **Set the first environment completely first** — schemas, links, tuning —: every new environment starts from it.
- **Test connection on each part** before **Save**: a database reached but an AIS server refused makes half of the pages fail.
- **Name environments as the users know them** (`prod`, `test`): the name is what they pick, and what the pools are called.

---

## See also

- [NomaHub](./overview.md)
- [A connector on several databases](../framework/connectors.md#multi-pool)
- [Nomajde — the JD Edwards environment picked](../nomajde/overview.md#environment)
