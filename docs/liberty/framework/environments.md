---
title: An application's environments
description: "Liberty Next: an application's environments set up from one form — what one environment of an application is made of (its database, the servers it calls), the environments editor that adds, changes and removes them, how their pools are named and bound to the application's connectors, and how users then pick the environment they work in."
keywords: [Liberty Next, environments, environment editor, pools, multi-pool, production, test, JD Edwards, AIS, Server Manager, NomaUBL, NomaHub, SAP, NetSuite, custom ERP]
---

# An application's environments

An **environment** of an application is the set of connections it works with: its database and the servers it calls. A JD Edwards EnterpriseOne environment is a database, an AIS server and a Server Manager; a NomaUBL environment is its server. An application that runs against production, test and development has three environments, and its users pick the one they work in under the application list.

Each application that describes what **one** of its environments is made of can have its environments set up from one form, the **environments editor**: a new environment is a name and, for each part, the address and the account — Liberty Next writes the pools and binds them to the application's connectors.

Access: the editor is opened from [NomaHub](../nomahub/application-environments.md) — its **Hubs**, **JD Edwards**, **NomaSX1** and **NomaJDE** entries, each on its application; its **NomaUBL** page shows the same form to attach a hub's environment in place. Superusers only: the server refuses anyone else.

---

## At a glance

<svg viewBox="0 0 1320 470" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="env-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="env-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="env-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="env-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="432" rx="14" fill="url(#env-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">JD Edwards</text>
  <rect x="1030" y="34" width="50" height="22" rx="5" fill="url(#env-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1055.0" y="48.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save</text>
  <rect x="962" y="34" width="60" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="992.0" y="48.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Discard</text>
  <rect x="240" y="70" width="240" height="170" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="90" fill="#94a3b8" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">JD Edwards environment</text>
  <rect x="248" y="100" width="224" height="38" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="258" y="115" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">first (the application's own)</text>
  <text x="258" y="129" fill="#94a3b8" fontSize="8" fontFamily="ui-monospace, monospace">oracle://jde-prod:1521/JDEPROD</text>
  <rect x="248" y="144" width="224" height="38" rx="6" fill="rgba(74,158,255,0.14)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="258" y="159" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="ui-monospace, monospace">py</text>
  <text x="258" y="173" fill="#94a3b8" fontSize="8" fontFamily="ui-monospace, monospace">oracle://jde-test:1521/JDEPY</text>
  <rect x="250" y="192" width="122" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="311.0" y="206.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Add an environment</text>
  <rect x="492" y="70" width="588" height="370" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="504" y="90" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">JD EDWARDS ENVIRONMENT · PY</text>
  <rect x="1008" y="77" width="60" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1038.0" y="90.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Remove</text>
  <rect x="504.0" y="104" width="178.7" height="58" rx="9" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1.1"/>
  <rect x="513.0" y="112" width="16" height="16" rx="4" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="535.0" y="124" fill="#4a9eff" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">JD EDWARDS DATABASE</text>
  <text x="514.0" y="142" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">jde-test:1521 / JDEPY</text>
  <text x="514.0" y="156" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">JDE_READ</text>
  <rect x="696.7" y="104" width="178.7" height="58" rx="9" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1.1"/>
  <rect x="705.7" y="112" width="16" height="16" rx="4" fill="rgba(50,215,75,0.10)" stroke="#4ade80" strokeWidth="1"/>
  <text x="727.7" y="124" fill="#4ade80" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">AIS SERVER</text>
  <text x="706.7" y="142" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">jde-test:7077/jderest/v2</text>
  <text x="706.7" y="156" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">JDE</text>
  <line x1="682.7" y1="133.0" x2="695.7" y2="133.0" stroke="#475569" strokeWidth="1.2" markerEnd="url(#env-flow)"/>
  <rect x="889.3" y="104" width="178.7" height="58" rx="9" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1.1"/>
  <rect x="898.3" y="112" width="16" height="16" rx="4" fill="rgba(50,215,75,0.10)" stroke="#4ade80" strokeWidth="1"/>
  <text x="920.3" y="124" fill="#4ade80" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SERVER MANAGER</text>
  <text x="899.3" y="142" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">jde-test:8998/manage/…</text>
  <text x="899.3" y="156" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">jde_admin</text>
  <line x1="875.3" y1="133.0" x2="888.3" y2="133.0" stroke="#475569" strokeWidth="1.2" markerEnd="url(#env-flow)"/>
  <text x="504" y="182" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">The environment's business data and control tables: the account Liberty reads with. · jdedwards_py</text>
  <rect x="504.0" y="196" width="104.8" height="56" rx="9" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1.1"/>
  <rect x="513.0" y="204" width="16" height="16" rx="4" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="535.0" y="216" fill="#4a9eff" fontSize="7" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DATABASE</text>
  <text x="514.0" y="234" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">oracle · jde-test</text>
  <rect x="618.8" y="196" width="104.8" height="56" rx="9" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1.1"/>
  <rect x="627.8" y="204" width="16" height="16" rx="4" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="649.8" y="216" fill="#4a9eff" fontSize="7" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ACCOUNT</text>
  <text x="628.8" y="234" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">JDE_READ</text>
  <text x="628.8" y="248" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">password set</text>
  <line x1="608.8" y1="224.0" x2="617.8" y2="224.0" stroke="#475569" strokeWidth="1.2" markerEnd="url(#env-flow)"/>
  <rect x="733.6" y="196" width="104.8" height="56" rx="9" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1.1"/>
  <rect x="742.6" y="204" width="16" height="16" rx="4" fill="rgba(50,215,75,0.10)" stroke="#4ade80" strokeWidth="1"/>
  <text x="764.6" y="216" fill="#4ade80" fontSize="7" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SCHEMAS</text>
  <text x="743.6" y="234" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">6 schema(s)</text>
  <text x="743.6" y="248" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">CTL · DTA · SY</text>
  <line x1="723.6" y1="224.0" x2="732.6" y2="224.0" stroke="#475569" strokeWidth="1.2" markerEnd="url(#env-flow)"/>
  <rect x="848.4" y="196" width="104.8" height="56" rx="9" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1.1"/>
  <rect x="857.4" y="204" width="16" height="16" rx="4" fill="rgba(50,215,75,0.10)" stroke="#4ade80" strokeWidth="1"/>
  <text x="879.4" y="216" fill="#4ade80" fontSize="7" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DATABASE LINKS</text>
  <text x="858.4" y="234" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">0 link(s)</text>
  <line x1="838.4" y1="224.0" x2="847.4" y2="224.0" stroke="#475569" strokeWidth="1.2" markerEnd="url(#env-flow)"/>
  <rect x="963.2" y="196" width="104.8" height="56" rx="9" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1.1"/>
  <rect x="972.2" y="204" width="16" height="16" rx="4" fill="rgba(168,85,247,0.10)" stroke="#c084fc" strokeWidth="1"/>
  <text x="994.2" y="216" fill="#c084fc" fontSize="7" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TUNING</text>
  <text x="973.2" y="234" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">1 + 9</text>
  <line x1="953.2" y1="224.0" x2="962.2" y2="224.0" stroke="#475569" strokeWidth="1.2" markerEnd="url(#env-flow)"/>
  <rect x="504" y="262" width="124" height="22" rx="5" fill="url(#env-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="566.0" y="276.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Test connection</text>
  <text x="504" y="306" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DATABASE TYPE</text>
  <rect x="504" y="312" width="182" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="514" y="326.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Oracle ▾</text>
  <text x="696" y="306" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">HOST</text>
  <rect x="696" y="312" width="182" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="706" y="326.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">jde-test</text>
  <text x="888" y="306" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PORT</text>
  <rect x="888" y="312" width="182" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="898" y="326.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">1521</text>
  <text x="504" y="356" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SERVICE NAME</text>
  <rect x="504" y="362" width="182" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="514" y="376.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">JDEPY</text>
  <text x="504" y="408" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">› Advanced: driver, options, URL</text>
  <rect x="20" y="110" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="125" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Its environments</text>
  <text x="30" y="138" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the first is the application's own</text>
  <line x1="200" y1="127.0" x2="248" y2="120" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#env-arrow)"/>
  <rect x="20" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Add an environment</text>
  <text x="30" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a copy of the first, no secrets</text>
  <line x1="200" y1="247.0" x2="250" y2="226" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#env-arrow)"/>
  <rect x="1120" y="170" width="190" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Each part's pool</text>
  <text x="1130" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">named &lt;pool&gt;_&lt;environment&gt;</text>
  <line x1="1120" y1="187.0" x2="1060" y2="182" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#env-arrow)"/>
  <rect x="1120" y="110" width="190" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="125" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Its parts</text>
  <text x="1130" y="138" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the database, the servers it calls</text>
  <line x1="1120" y1="127.0" x2="1040" y2="132" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#env-arrow)"/>
  <rect x="1120" y="250" width="190" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The Pools editor's form</text>
  <text x="1130" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">account, schemas, links, tuning</text>
  <line x1="1120" y1="267.0" x2="1060" y2="224" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#env-arrow)"/>
  <rect x="1120" y="30" width="190" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="45" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Discard / Save</text>
  <text x="1130" y="58" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">pools written, bound, reloaded</text>
  <line x1="1120" y1="47.0" x2="1080" y2="45" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#env-arrow)"/>
</svg>

---

## What an environment is made of \{#parts\}

An environment is made of **parts**; each part is a [pool](./connectors.md#pools) — a database or an HTTP server — bound to some of the application's connectors. One part is the environment's **main** part: its pool is the environment the users pick.

| Environment | Parts | Notes |
|---|---|---|
| **JD Edwards environment** (Nomasx-1, Nomajde) | **JD Edwards database** (main — Oracle, SQL Server or Db2), **AIS server**, **Server Manager** | Shared by both applications: it is offered as long as the licence covers one of them. The AIS part also asks for the key that signs a token per user. |
| **NomaUBL environment** | **NomaUBL server** (main) | The address behind the hub, Liberty's account in it, and its acting-user secret. |
| **Hub** (NomaHub) | **NomaUBL hub** | The hub's address and its administrator token. |
| **NomaSX1 database**, **NomaJDE database** | The application's own PostgreSQL database | One instance only: changed, never added nor removed. |

Under each part, a line says what it is for and the pool it is written to (`jdedwards_py`). A part whose connector does not exist in the installation says so: *This installation has no connector …: nothing is bound to this part.*

---

## The environments editor \{#editor\}

The list on the left groups the environments by application. The first one is **first (the application's own)** — the pools the application was installed with —; the others carry their name. Each line shows the address of its main part.

The picked environment opens beside the list:

- its **parts**, drawn as stages — each with its address and its account (*password set* when one is stored, *no address yet* in orange when it has none); a click on a stage shows that part;
- the picked part's pool, **whole**, in the form of **Liberty Next → Administer → Pools**: its stages *Database*, *Account*, *Schemas*, *Database links*, *Tuning*, and **Test connection** — see [A pool, stage by stage](./connectors.md#pool-stages).

An application with a single environment opens on it at once.

### Add an environment \{#add\}

**Add an environment**, under an application in the list, opens a new environment — *New environment — JD Edwards environment*:

| Field | Description |
|---|---|
| **Name** | Lower-case letters, digits and `_` — `py`, `test`. It names the pools: `<pool>_<name>` for each part (`jdedwards_py`, `jde_ais_py`, `jde_server_manager_py`). |
| Each part | Starts as a copy of the first environment's pool — its schemas, database links, tuning and options — **without its secrets**: what differs (the address, the schema names) is changed, the password typed. |

*To fill in: …* names the parts that still have no address; **Save** waits for them.

### Save \{#save\}

**Save** writes each part's pool (its secrets encrypted), binds the environment to the application's connectors, keeps the previous files in the [configuration history](./configuration/config-history.md) and reloads Liberty: *Saved: its pools written, bound to the application, Liberty reloaded.*

| Connector of a part | What the binding does |
|---|---|
| SQL connector (a database part) | The environment's database becomes one of the connector's databases — see [A connector on several databases](./connectors.md#multi-pool). |
| API connector (a server part) | The environment's server becomes one of the connector's servers, keyed by the environment's main pool — see [One server per environment](./connectors.md#api-environments). |

A password or a signing key left blank on an existing environment keeps the one stored. **Discard** puts the form back as it was opened, and drops a new environment.

### Remove an environment \{#remove\}

**Remove**, on an environment other than the first, asks what becomes of its pools:

| Choice | Effect |
|---|---|
| **Keep its pools** | The application's connectors stop using the environment; its pools stay in **Pools**. |
| **Delete its pools too** | The pools are deleted as well. |

The first environment — the application's own — is never removed.

---

## Users pick the environment \{#pick\}

Once an application has several environments, a **Pool** list appears under the application list, its main database first. The screens, dashboards and pages of the application read from the environment picked; picking another one reads the application's open tabs again, and asks first when one of them holds unsaved changes. An application reached through an API connector alone offers its servers the same way. See [The environment picked under the application list](./connectors.md#pool-picker).

---

## What an application ships \{#model\}

The description of one environment ships with the application, as `environment.toml` in its plugin folder — the parts, each with its kind (`database` or `server`), its label and help in each language, its pool, the connectors bound to it, which one is the main part, and what its form asks (an account, a token or nothing; a signing key). An application's own database is described with `single = true`.

```toml title="plugins/<app>/environment.toml — one part"
label = "JD Edwards environment"

[[parts]]
id = "database"
kind = "database"
label = "JD Edwards database"
pool = "jdedwards"            # the first environment's pool; another one's: jdedwards_<name>
connectors = ["jdedwards"]
main = true
```

The environments set up are not stored apart: they are read from the connectors as they stand — a SQL connector's databases, an API connector's servers.

---

## Tips & best practices \{#tips\}

- Name environments after what they are for — `py`, `test`, `dev` — short: the name ends every pool's name.
- Set up the first environment fully, schemas and tuning included: every new environment starts from it.
- Run **Test connection** on each part before saving.
- Remove an environment with **Keep its pools** first; delete the pools once nothing else needs them.

---

## Related

- [Connectors](./connectors.md) — pools, a connector on several databases, an API connector's servers.
- [NomaHub — Applications' environments](../nomahub/application-environments.md) — where the editor is opened.
- [Apps](./apps/overview.md) — the application and environment pickers.
