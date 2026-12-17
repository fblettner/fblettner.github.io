---
title: Install the application
sidebar_label: Application
description: "Install the NomaUBL application in Liberty Next and connect it to the NomaUBL server: the server pool and the account the application signs in with, every call made as the signed-in user, several NomaUBL environments attached from NomaHub, the database pool of the Data Explorer and of the invoicing tables, the NomaUBL release it needs — whatever the source system (JD Edwards, SAP, NetSuite, custom ERP)."
keywords: [NomaUBL, install, application, Liberty Next, server pool, connector, acting user, X-Acting-User, Acting user secret, environments, NomaHub, Data Explorer, nomaubl_db, invoicing tables, JD Edwards, SAP, NetSuite, custom ERP]
---

# Install the application

NomaUBL's screens — the menu, the dashboards, the invoices, the setup editors — are those of the **NomaUBL application**, installed in **Liberty Next** next to the installation's other applications. The application calls the NomaUBL server through its HTTP API, with an account of its own, and makes each call **as the signed-in user**: NomaUBL keeps its API, its data, its settings and its processing, whatever the source system (JD Edwards, SAP, NetSuite or a custom ERP).

This page is for the administrator who installs the application and connects it: where the server's address and the application's account go, how each call carries the user's rights, how several NomaUBL environments are offered, how the Data Explorer reaches NomaUBL's tables and where invoicing keeps its own. The server itself is installed first — see [Install and layout](./install-and-layout.md); the users' accounts and roles are on [Users](../configuration/security/users.md) and [Roles](../configuration/security/roles.md).

---

## At a glance

<svg viewBox="0 0 1200 420" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nia-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nia-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nia-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nia-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="380" rx="14" fill="url(#nia-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">From a user to a NomaUBL environment</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">One connector, one server pool per environment, one account for Liberty Next in each NomaUBL.</text>
  <rect x="240" y="96" width="160" height="70" rx="8" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="320.0" y="128.0" fill="#4a9eff" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">JSMITH</text>
  <text x="320.0" y="143.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Accounts on the applications</text>
  <rect x="240" y="200" width="160" height="46" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="320.0" y="220.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Environment picker</text>
  <text x="320.0" y="235.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">prod · test</text>
  <rect x="425" y="90" width="170" height="230" rx="8" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="437" y="110" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">NOMAUBL CONNECTOR</text>
  <text x="437" y="136" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">METHOD</text>
  <rect x="437" y="142" width="146" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="447" y="156.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">OAuth2 / JWT</text>
  <text x="437" y="180" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ENDPOINT PATH</text>
  <rect x="437" y="186" width="146" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="447" y="200.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">/api/auth/login</text>
  <text x="437" y="224" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ACTING USER</text>
  <rect x="437" y="230" width="146" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="447" y="244.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">X-Acting-User</text>
  <text x="437" y="268" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ENVIRONMENTS</text>
  <rect x="437" y="274" width="146" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="447" y="288.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">one server each</text>
  <rect x="620" y="90" width="170" height="230" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="632" y="110" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">POOL NOMAUBL</text>
  <text x="632" y="136" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">URL</text>
  <rect x="632" y="142" width="146" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="642" y="156.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">https://srv-a/prod/</text>
  <text x="632" y="180" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ACCOUNT</text>
  <rect x="632" y="186" width="146" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="642" y="200.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">liberty</text>
  <text x="632" y="224" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PASSWORD</text>
  <rect x="632" y="230" width="146" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="642" y="244.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">••••••••</text>
  <text x="632" y="268" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SIGNING KEY</text>
  <rect x="632" y="274" width="146" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="642" y="288.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">••••••••</text>
  <rect x="815" y="96" width="145" height="70" rx="8" fill="rgba(50,215,75,0.10)" stroke="rgba(50,215,75,0.50)" strokeWidth="1.2"/>
  <text x="887.5" y="128.0" fill="#4ade80" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">NomaUBL prod</text>
  <text x="887.5" y="143.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Liberty Next's account</text>
  <rect x="815" y="182" width="145" height="60" rx="8" fill="rgba(255,159,10,0.10)" stroke="rgba(255,159,10,0.50)" strokeWidth="1.2"/>
  <text x="887.5" y="209.0" fill="#fb923c" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Global ›</text>
  <text x="887.5" y="224.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Acting user secret</text>
  <rect x="815" y="258" width="145" height="60" rx="8" fill="rgba(168,85,247,0.10)" stroke="rgba(168,85,247,0.50)" strokeWidth="1.2"/>
  <text x="887.5" y="285.0" fill="#c084fc" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Its role</text>
  <text x="887.5" y="300.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">admin + Act for a user</text>
  <line x1="400" y1="130" x2="423" y2="130" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nia-flow)"/>
  <line x1="595" y1="160" x2="618" y2="160" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nia-flow)"/>
  <line x1="790" y1="130" x2="813" y2="130" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nia-flow)"/>
  <line x1="790" y1="280" x2="813" y2="212" stroke="#64748b" strokeWidth="1.4" strokeDasharray="4 3" markerEnd="url(#nia-flow)"/>
  <line x1="320" y1="200" x2="320" y2="168" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nia-flow)"/>
  <line x1="240" y1="340" x2="960" y2="340" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="362" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">NomaHub → NomaUBL → Attach to NomaUBL writes the pool and binds it to the connector.</text>
  <text x="240" y="380" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Same secret on both sides: the pool's signing key = NomaUBL's Acting user secret.</text>
  <rect x="20" y="96" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">His NomaUBL account</text>
  <text x="30" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">given by the users sync</text>
  <line x1="200" y1="113.0" x2="240" y2="120" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nia-arrow)"/>
  <rect x="20" y="210" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="225" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Each user picks</text>
  <text x="30" y="238" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">prod or test</text>
  <line x1="200" y1="227.0" x2="240" y2="223" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nia-arrow)"/>
  <rect x="20" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Connector</text>
  <text x="30" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">how it signs in, its endpoints</text>
  <line x1="200" y1="347.0" x2="437" y2="236" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nia-arrow)"/>
  <rect x="1000" y="34" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="49" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Server pool</text>
  <text x="1010" y="62" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">address and secrets</text>
  <line x1="1000" y1="51.0" x2="740" y2="90" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nia-arrow)"/>
  <rect x="1000" y="196" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Shared secret</text>
  <text x="1010" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">every call as the user</text>
  <line x1="1000" y1="213.0" x2="962" y2="212" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nia-arrow)"/>
  <rect x="1000" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Liberty Next's account</text>
  <text x="1010" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">acts for each user</text>
  <line x1="1000" y1="307.0" x2="962" y2="288" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nia-arrow)"/>
</svg>

---

## Install it \{#install\}

The application comes with Liberty Next's delivery. Its card, **NomaUBL**, under **Liberty → Overview**, opens its page: what it brings, what it needs — a NomaUBL server with an account for the application, and optionally a read access to NomaUBL's database for the Data Explorer —, and **Install**. Installing it adds its connectors, screens, menu, jobs and predefined roles, then runs its set-up job, *Create nomaubl's tables* — see [Add or remove an application](../../liberty/framework/studio.md#add-remove). Only a superuser installs it.

The application appears in the application switcher, group *E-invoicing*, once the Liberty Next licence covers NomaUBL and the user holds one of its roles.

Then, in this order:

1. point the pool `nomaubl` at the server, with the application's account — [below](#server);
2. set the shared secret so that every call is made as the signed-in user — [below](#acting-user);
3. give the users their NomaUBL accounts and roles — [Users](../configuration/security/users.md), [Roles](../configuration/security/roles.md);
4. for the Data Explorer and invoicing into the ERP, point the pool `nomaubl_db` at NomaUBL's database — [below](#explorer-database).

---

## The NomaUBL release it needs \{#release\}

Use the NomaUBL release delivered with the application, or a later one: the latest functions — the extension fields of the invoice editor among them — need **NomaUBL 2026.12.16.1**. With an older NomaUBL, a function that needs a newer release says so on screen or is not offered, and the rest works as usual. The release of each environment is shown under **NomaHub** — see [NomaUBL environments](../../liberty/nomahub/nomaubl-environments.md).

Upgrade NomaUBL first, then the application — see [Upgrade](./upgrade.md#application).

---

## The server and the application's account \{#server\}

Each NomaUBL environment is a pool of type **HTTP server (an API)**, under **Liberty Next → Administer → Pools** — see [An HTTP server](../../liberty/framework/connectors.md#pool-http). The delivered pool is named `nomaubl`.

| Field | What to enter |
|---|---|
| **URL** | NomaUBL's address. Behind NomaUBL's [hub](./hub.md), the environment's address: `https://srv-a/<environment>/`. |
| **Account** | The NomaUBL account the application signs in with — a local NomaUBL user created for it. |
| **Password** | That account's password. It is encrypted when saved. |
| **Signing key** | The secret shared with NomaUBL so that each call is made as the signed-in user — see [Every call as the signed-in user](#acting-user). |
| **Check the server's certificate** | On, unless NomaUBL's certificate cannot be checked from the Liberty Next server. |

The connector signs in on NomaUBL's login route (*OAuth2 / JWT*, endpoint path `/api/auth/login`), keeps the session for seven hours and signs in again when NomaUBL refuses it — nothing to set there. Its settings are under **Liberty Next → Data → Connectors → nomaubl** — see [The server of an API connector](../../liberty/framework/connectors.md#api-server).

### The role of the application's account in NomaUBL \{#nomaubl-role\}

The account signs in, then names the user each call is made for: NomaUBL applies that user's rights, not the account's. The account itself does four things, and its role in NomaUBL's [Roles](../configuration/security/roles.md) must allow them:

- **Act for a user** — the feature that lets it name the signed-in user;
- **Settings access** — the [users sync](../configuration/security/users.md) creates NomaUBL's accounts and roles through it;
- **every action** (no list of actions) — a scheduled job acts as the application's account: the platform import, the status retrieval, NomaUBL's own jobs;
- **NomaUBL's administration** — the calls of the administrators and superusers, and the management of NomaUBL's users and roles, its database and its upgrades, are made as the application's account — see [Calls made as the application's account](#as-liberty).

A copy of NomaUBL's `admin` role with *Act for a user* ticked does all four.

:::info[Who did it]
A call made for a user is that user's in NomaUBL: his role decides it, and NomaUBL's log names both him and the application's account he came through. Where an action carries a text — a status reason, a note — the application also adds the name of the user who did it: `[JSMITH via Liberty]`.
:::

---

## Every call as the signed-in user \{#acting-user\}

The application names the signed-in user to NomaUBL **on every call**, in a short-lived token signed with a secret both sides share. NomaUBL then works as that user: his companies, his row filters, his pages and his actions apply, and he reads his own notification inbox. Three settings:

1. **In NomaUBL** — **Setup → Administration → Settings**, *Authentication*: **Acting user secret** (see [Global](../configuration/system/global.md)); and on the role of the application's account, the right **Act for a user** (see [above](#nomaubl-role)).
2. **On the pool** — the same secret in **Signing key**. The connector's *Acting user* section already names NomaUBL's header, `X-Acting-User`.
3. **For each user** — under **Liberty Next → Administer → Access → Users**, *Accounts on the applications*: his NomaUBL user name, when it differs from his Liberty Next user name (blank: the same name). See [Users](../../liberty/framework/build/secure/users.md).

Each user then needs an **enabled account in NomaUBL**, or NomaUBL refuses his calls — except those whose calls go as the application's account ([below](#as-liberty)): the job *Liberty users to NomaUBL* gives one to every user who has the application — see [Users](../configuration/security/users.md).

- A job started by hand acts as the user who started it; a scheduled run acts as the application's account. The users sync and the demo corpus always act as the application's account.
- Without the secret, every call is made as the application's account, and every user reads that account's inbox.

### Calls made as the application's account \{#as-liberty\}

NomaUBL refuses to be acted as an account whose role holds its Settings. So the application never names to NomaUBL:

- **a holder of the *E-invoicing administrator* role, nor a Liberty Next superuser**: every call of theirs goes as the application's account. They need no NomaUBL account; NomaUBL's log names the application's account, and Liberty Next's log names who did it;
- for **every user**, the calls that manage NomaUBL's users and roles (**Setup → Users & security → Security**), the **initialization** of its database and its **upgrade history**: they go as the application's account, and Liberty Next's own permissions decide who reaches them.

The call that tells the application who the signed-in user is in NomaUBL is still made as him. Which actions each user is offered then follows his NomaUBL role — see [Roles](../configuration/security/roles.md).

---

## Several environments \{#environments\}

One application serves every NomaUBL environment of the installation — production, test, training. Each environment is one server pool, attached to the **nomaubl** connector; each user then **picks the environment** under the application list, and every screen, dashboard and action of NomaUBL follows that choice — see [The environment picked under the application list](../../liberty/framework/connectors.md#pool-picker).

The simplest way is **NomaHub**: on **NomaHub → NomaUBL**, an environment of the hub is attached with **Attach to NomaUBL** (the application's account in it, its password, its acting user secret) — the pool is written and bound to the connector. See [Attach an environment to NomaUBL](../../liberty/nomahub/nomaubl-environments.md#attach) and [Each application's environments](../../liberty/nomahub/application-environments.md).

Without NomaHub, the same is done by hand: a pool per environment under *Pools*, then each pool added on the connector's *Environments* tab — see [One server per environment](../../liberty/framework/connectors.md#api-environments).

Two jobs work environment by environment:

- the users sync works on the main environment unless others are picked when it runs: give each new environment its accounts with a run that names it — see [Users](../configuration/security/users.md);
- *Items and address book from JD Edwards* fills the environment it runs on — its schedule's environment, or the one picked in *Run with parameters*: give each environment a schedule of its own — see [Reference data](../application/reference-data.md#sync).

---

## The Data Explorer's database \{#explorer-database\}

The [Data Explorer](../application/explorer.md) reads NomaUBL's tables **in place**, read only, through a second pool: `nomaubl_db`. Point it, under *Pools*, at the database where NomaUBL keeps its tables — usually JD Edwards' own. Its account reads NomaUBL's tables (`SELECT`) and also creates and writes the [invoicing tables](#invoicing-tables) beside them.

| Stage of the pool | What to enter |
|---|---|
| **Schemas** | `NOMAUBL`: the schema of NomaUBL's tables (F564230 to F564253). `JDE`: the schema of JD Edwards' address book, receivables and payables (F0101, F03B11, F0411); left out, the same schema as `NOMAUBL`. |
| **Database links** | `JDE`: when NomaUBL has its own Oracle database, the database link that reaches JD Edwards' tables. |

:::info[JDE-specific]
When NomaUBL's database cannot reach JD Edwards' at all (no shared database, no database link), the Nomaflow job **Copy JD Edwards' tables for the Explorer** copies the columns the Explorer reads from the `jdedwards` pool into the schema `JDE` of `nomaubl_db`. Before running it:

- map `JDE` on the pool to a schema of its own in NomaUBL's database — never JD Edwards' data schema; the job stops until it is mapped;
- give the pool's account, on that schema only, the rights to create tables, insert, delete and read.

Run the job once, then switch on its *Every night* schedule (02:00, off as delivered). The address book is read whole; the receivables and payables only for the rows changed since the last run. **Copy JD Edwards' tables for the Explorer (whole)** reads them whole on Sundays (03:00, off as delivered).
:::

---

## The invoicing tables \{#invoicing-tables\}

Invoicing into the ERP — the [reference data](../application/reference-data.md), the [invoice templates](../application/invoicing.md#templates), the [ERP integrations](../management/erp-integrations.md) and their log — keeps its rows in tables of its own, **F564270 to F564278**, named the JD Edwards way and created beside NomaUBL's in the schema `NOMAUBL` of the pool `nomaubl_db`, one set of rows per NomaUBL environment. The pool's account must also **create these tables and write to them**.

- **At the installation**, the job **Create nomaubl's tables** (`nomaubl-init-db`) creates them, then adds in each environment what is delivered where it is missing — the templates *Customer invoice* and *Supplier invoice*, the integrations *JD Edwards receivables* and *JD Edwards payables*, off and in test mode. It can be run again at no risk, under **Nomaflow → Jobs**: what exists is left as it is, and a delivered template or integration that was deleted comes back.
- **At each upgrade of Liberty Next**, `liberty upgrade` brings the tables up to date like those of the other applications: it says *up-to-date* when nothing is missing, and what it adds otherwise — see [Upgrade](./upgrade.md#application). An installation without a NomaUBL database has nothing to migrate.

Then run **Items and address book from JD Edwards** (`nomaubl-reference-sync`), which fills the reference data from JD Edwards — see [Synced from JD Edwards](../application/reference-data.md#sync). Its *Every night* schedule (02:30) is off as delivered.

Until the tables exist, no ERP integration is offered.

---

## Access

Installing the application is reserved to a Liberty Next superuser; the pools and the connector are under **Liberty Next → Administer** and **Data**. In the application, what each user sees follows his roles — the four predefined e-invoicing roles and *Reader, every application* — and what he does follows his NomaUBL role too: see [Roles](../configuration/security/roles.md).

---

## Tips & best practices

- **One NomaUBL account for the application per environment**, used by nothing else: its password can be changed without disturbing anyone, and NomaUBL's log shows what came through the application.
- **Set the acting user up from the start, then give the users their accounts.** Without the shared secret, every call is made as the application's account; with it, a user without a NomaUBL account is refused — administrators and superusers act as the application's account and need none.
- **Attach environments from NomaHub** rather than by hand: the pool, its secret and the connector stay consistent.
- **Give the `nomaubl_db` account no more than it needs.** Reading NomaUBL's tables, creating and writing the invoicing tables, and — for the copy of JD Edwards' tables only — its own schema.
- **Upgrade NomaUBL first.** A function that needs a newer NomaUBL says so; upgrading every environment to the release the application expects removes those messages.
