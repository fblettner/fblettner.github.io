---
title: Connecting Liberty to NomaUBL
description: "Set up the NomaUBL application of Liberty: the server pool and the NomaUBL account Liberty signs in with, every call made as the signed-in user (acting user) with his NomaUBL rights, the job that gives Liberty's users their NomaUBL accounts and the standard roles, several NomaUBL environments attached from NomaHub, the database pool of the Data Explorer and of the invoicing tables (run Create nomaubl's tables once after an upgrade, then the reference sync), and the four predefined roles."
keywords: [NomaUBL, Liberty, setup, server pool, connector, acting user, X-Acting-User, Acting user secret, users sync, role map, push a Liberty user, standard roles, environments, NomaHub, Data Explorer, nomaubl_db, roles, JD Edwards, SAP, NetSuite, custom ERP]
---

# Connecting Liberty to NomaUBL

Liberty calls NomaUBL through its HTTP API, with an account of its own, and makes each call as the signed-in user. This page is for the administrator who sets the link up: where NomaUBL's address and Liberty's account go, how each call carries the user's rights, how Liberty's users get their NomaUBL accounts, how several NomaUBL environments are offered, how the Data Explorer reaches NomaUBL's tables, where invoicing keeps its own, and which roles to give.

The connector **nomaubl** is delivered set up: what an installation fills in is the **pool** that names each NomaUBL server, and the account Liberty uses in it.

---

## At a glance

<svg viewBox="0 0 1200 420" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nls-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nls-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nls-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nls-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="380" rx="14" fill="url(#nls-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">From a Liberty user to a NomaUBL environment</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">One connector, one server pool per environment, one account for Liberty in each NomaUBL.</text>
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
  <text x="887.5" y="143.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Liberty's account</text>
  <rect x="815" y="182" width="145" height="60" rx="8" fill="rgba(255,159,10,0.10)" stroke="rgba(255,159,10,0.50)" strokeWidth="1.2"/>
  <text x="887.5" y="209.0" fill="#fb923c" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Global ›</text>
  <text x="887.5" y="224.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Acting user secret</text>
  <rect x="815" y="258" width="145" height="60" rx="8" fill="rgba(168,85,247,0.10)" stroke="rgba(168,85,247,0.50)" strokeWidth="1.2"/>
  <text x="887.5" y="285.0" fill="#c084fc" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Its role</text>
  <text x="887.5" y="300.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">admin + Act for a user</text>
  <line x1="400" y1="130" x2="423" y2="130" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nls-flow)"/>
  <line x1="595" y1="160" x2="618" y2="160" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nls-flow)"/>
  <line x1="790" y1="130" x2="813" y2="130" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nls-flow)"/>
  <line x1="790" y1="280" x2="813" y2="212" stroke="#64748b" strokeWidth="1.4" strokeDasharray="4 3" markerEnd="url(#nls-flow)"/>
  <line x1="320" y1="200" x2="320" y2="168" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nls-flow)"/>
  <line x1="240" y1="340" x2="960" y2="340" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="362" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">NomaHub → NomaUBL → Attach to NomaUBL writes the pool and binds it to the connector.</text>
  <text x="240" y="380" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Same secret on both sides: the pool's signing key = NomaUBL's Acting user secret.</text>
  <rect x="20" y="96" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">His NomaUBL account</text>
  <text x="30" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">given by the users sync</text>
  <line x1="200" y1="113.0" x2="240" y2="120" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nls-arrow)"/>
  <rect x="20" y="210" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="225" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Each user picks</text>
  <text x="30" y="238" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">prod or test</text>
  <line x1="200" y1="227.0" x2="240" y2="223" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nls-arrow)"/>
  <rect x="20" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Connector</text>
  <text x="30" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">how it signs in, its endpoints</text>
  <line x1="200" y1="347.0" x2="437" y2="236" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nls-arrow)"/>
  <rect x="1000" y="34" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="49" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Server pool</text>
  <text x="1010" y="62" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">address and secrets</text>
  <line x1="1000" y1="51.0" x2="740" y2="90" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nls-arrow)"/>
  <rect x="1000" y="196" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Shared secret</text>
  <text x="1010" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">every call as the user</text>
  <line x1="1000" y1="213.0" x2="962" y2="212" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nls-arrow)"/>
  <rect x="1000" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Liberty's account</text>
  <text x="1010" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">acts for each user</text>
  <line x1="1000" y1="307.0" x2="962" y2="288" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nls-arrow)"/>
</svg>

---

## The server and Liberty's account \{#server\}

Each NomaUBL environment is a pool of type **HTTP server (an API)**, under **Liberty Next → Administer → Pools** — see [An HTTP server](../../liberty/framework/connectors.md#pool-http). The delivered pool is named `nomaubl`.

| Field | What to enter |
|---|---|
| **URL** | NomaUBL's address. Behind NomaUBL's [hub](../installation/hub.md), the environment's address: `https://srv-a/<environment>/`. |
| **Account** | The NomaUBL account Liberty signs in with — a local NomaUBL user created for Liberty. |
| **Password** | That account's password. It is encrypted when saved. |
| **Signing key** | The secret shared with NomaUBL so that each call is made as the signed-in user — see [Every call as the signed-in user](#acting-user). |
| **Check the server's certificate** | On, unless NomaUBL's certificate cannot be checked from the Liberty server. |

The connector signs in on NomaUBL's login route (*OAuth2 / JWT*, endpoint path `/api/auth/login`), keeps the session for seven hours and signs in again when NomaUBL refuses it — nothing to set there. Its settings are under **Liberty Next → Data → Connectors → nomaubl** — see [The server of an API connector](../../liberty/framework/connectors.md#api-server).

### The role of Liberty's account in NomaUBL \{#nomaubl-role\}

Liberty's account signs in, then names the user each call is made for: NomaUBL applies that user's rights, not the account's. The account itself does four things, and its role in NomaUBL's [Roles](../configuration/security/roles.md) must allow them:

- **Act for a user** — the feature that lets it name the signed-in user;
- **Settings access** — the [users sync](#users-sync) creates NomaUBL's accounts and roles through it;
- **every action** (no list of actions) — a scheduled job acts as Liberty's account: the platform import, the status retrieval, NomaUBL's own jobs;
- **NomaUBL's administration** — the calls of the administrators and superusers, and the management of NomaUBL's users and roles, its database and its upgrades, are made as Liberty's account — see [Calls made as Liberty's account](#as-liberty).

A copy of NomaUBL's `admin` role with *Act for a user* ticked does all four.

:::info[Who did it]
A call made for a user is that user's in NomaUBL: his role decides it, and NomaUBL's log names both him and Liberty's account he came through. Where an action carries a text — a status reason, a note — Liberty also adds the name of the Liberty user who did it: `[JSMITH via Liberty]`.
:::

---

## Every call as the signed-in user \{#acting-user\}

Liberty names the signed-in user to NomaUBL **on every call**, in a short-lived token signed with a secret both sides share. NomaUBL then works as that user: his companies, his row filters, his pages and his actions apply, and he reads his own notification inbox. Three settings:

1. **In NomaUBL** — *Settings › Global › Authentication*: **Acting user secret** (see [Global](../configuration/system/global.md)); and on the role of Liberty's account, the right **Act for a user** (see [above](#nomaubl-role)).
2. **In Liberty, on the pool** — the same secret in **Signing key**. The connector's *Acting user* section already names NomaUBL's header, `X-Acting-User`.
3. **For each user** — under **Liberty Next → Administer → Access → Users**, *Accounts on the applications*: his NomaUBL user name, when it differs from his Liberty name (blank: his Liberty user name). See [Users](../../liberty/framework/build/secure/users.md).

Each Liberty user then needs an **enabled account in NomaUBL**, or NomaUBL refuses his calls — except those whose calls go as Liberty's account ([below](#as-liberty)): the job [Liberty users to NomaUBL](#users-sync) gives one to every user who has the application.

- A job started by hand acts as the user who started it; a scheduled run acts as Liberty's account. The users sync and the demo corpus always act as Liberty's account.
- Without the secret, every call is made as Liberty's account, and every user reads that account's inbox.

### Calls made as Liberty's account \{#as-liberty\}

NomaUBL refuses to be acted as an account whose role holds its Settings. So Liberty never names to NomaUBL:

- **a holder of the *E-invoicing administrator* role, nor a Liberty superuser**: every call of theirs goes as Liberty's account. They need no NomaUBL account; NomaUBL's log names Liberty's account, and Liberty's log names who did it;
- for **every user**, the calls that manage NomaUBL's users and roles (*Setup → Users & security → Security*), the **initialization** of its database and its **upgrade history**: they go as Liberty's account, and Liberty's own permissions decide who reaches them.

The call that tells Liberty who the signed-in user is in NomaUBL is still made as him.

### Actions follow the user's NomaUBL role \{#nomaubl-rights\}

Liberty asks NomaUBL, as the user, which actions his NomaUBL role grants — NomaUBL's action keys, such as `invoice.create`, `invoice.resend`, `invoice.review`, `invoice.edit-ubl`, `ereporting.generate`, `ereporting.resend`, `integration.run` — and keeps the answer a minute. On the **E-Invoicing**, **E-Documents** (and a document's UBL), **E-reporting** and **Scheduled jobs** screens and in the invoice window, an action is offered only when both allow it: the user's Liberty role, and his NomaUBL role through the action's key. *New invoice* appears only with `invoice.create`.

A read-only NomaUBL role grants no action; a NomaUBL without sign-in grants them all. When NomaUBL cannot answer, these actions are hidden. The keys and what each allows: [Action catalog](../configuration/security/roles.md#action-catalog).

---

## NomaUBL accounts for Liberty's users \{#users-sync\}

The job **Liberty users to NomaUBL** keeps NomaUBL's accounts in step with Liberty's users. **Setup → Users & security → Liberty users to NomaUBL** opens its page — *Run*, its schedule, its last runs —; its schedule *Every night* (01:30) is off as delivered. It is given to the *E-invoicing administrator* role.

| What | How the job handles it |
|---|---|
| **Who** | Every active Liberty user holding a role that gives NomaUBL: one of the application's [predefined roles](#roles), or any role that opens an entry of its menu. |
| **Account name** | His NomaUBL name under *Accounts on the applications*, else his Liberty user name — the name each call is made under. |
| **NomaUBL role** | The one the role map gives for his Liberty roles; with several, the highest. A role the environment lacks is created first ([standard roles](#standard-roles)); failing that, the user is skipped and the run log says so. |
| **Password** | None: the user comes through Liberty. |
| **Administrators and superusers** | A holder of *E-invoicing administrator* and a Liberty superuser act as [Liberty's account](#as-liberty) and need no NomaUBL account: none is made or changed for them, one they already have is left as it is — never disabled as a leaver —, and the run log says *acts as Liberty's account*. |
| **Leavers** | An account the job created whose user no longer has NomaUBL — disabled, removed, role taken away — is disabled, never deleted. |
| **Other accounts** | An account the job did not create — NomaUBL's own admin, an API account, Liberty's account — is never touched. |

Nothing is set user by user: what a user sees in NomaUBL — companies, pages, actions — is what his NomaUBL role gives. The run log lists, environment by environment, the accounts created, updated, disabled and skipped.

**Run** asks for **One Liberty user only (blank: every user)**, **Environments (blank: the main one only)** and **Dry run: only say what it would do** — a dry run changes nothing and says what a run would do.

### The role map \{#role-map\}

The role map and its rules are parameters of the job, changed in **Nomaflow → Jobs → Liberty users to NomaUBL** (*Shared params* — see [Create a job](../../liberty/nomaflow/jobs/create.md#sections)):

| Parameter | As delivered | What it says |
|---|---|---|
| `role_map` | `nomaubl_viewer = viewer, nomaubl_operator = operator, nomaubl_developer = developer, nomaubl_admin = admin` | Each Liberty role and the NomaUBL role it gives: reader → `viewer`, operator → `operator`, developer → `developer`, administrator → `admin`. |
| `role_order` | `viewer, operator, developer, admin` | From the lowest to the highest: the highest of a user's roles wins. |
| `default_role` | `viewer` | The NomaUBL role of a Liberty role that opens the menu without being in the map. |
| `superuser_role` | blank | The least NomaUBL role a Liberty superuser gets. Blank: a superuser counts through his roles only. |
| `create_roles` | `yes` | Creates the standard roles an environment lacks; `no` never creates any. |

### Push a Liberty user \{#push-user\}

To give one user his account at once, **Setup → Users & security → Security → Accounts** has **Push a Liberty user**: pick the **Liberty user** and, if needed, tick **Only say what it would do**. His NomaUBL account is created or brought in line in the environment picked, by the job's rules and role map; a user whose roles give no NomaUBL is refused, and the answer says why in the user's language. Reserved to the *E-invoicing administrator* role.

### The standard roles \{#standard-roles\}

NomaUBL ships two roles, `admin` and `viewer`. The role map also names `operator` and `developer`: where an environment lacks them, the sync creates them before their users, from their definitions — the job parameters `define_role_operator` and `define_role_developer`, changed in the same place (a `define_role_<name>` defines a role of your own). The run log and a dry run say so. A role that exists is never changed, `admin` and `viewer` included.

| NomaUBL role | Mirrors | Gives |
|---|---|---|
| `operator` | *E-invoicing operator* | The dashboards, the invoices, the e-documents, e-reporting, the VAT declaration, the e-directory, the notifications, the audit report, the diagnostics and the e-invoicing documentation; every invoice action but deleting an invoice, deleting a lifecycle event and editing the raw UBL. No settings. |
| `developer` | *E-invoicing developer* | The documents, the XSL editor, the UBL defaults, the PDF templates, processing and extraction, the e-documents, the diagnostics and the documentation, with the action `integration.run` that NomaUBL asks on its processing routes (process, validate, BI Publisher extraction…). No invoice action, no settings. |

Both cover every company. A `developer` role already created in an environment keeps what it had: add `integration.run` to it there by hand, in NomaUBL's [Roles](../configuration/security/roles.md). **Setup → Users & security → Security → Roles** offers **Create the standard roles**: the missing ones are created in the environment picked, with a dry run if wanted — reserved to the *E-invoicing administrator* role.

---

## Several environments \{#environments\}

One application serves every NomaUBL environment of the installation — production, test, training. Each environment is one server pool, attached to the **nomaubl** connector; each user then **picks the environment** under the application list, and every screen, dashboard and action of NomaUBL follows that choice — see [The environment picked under the application list](../../liberty/framework/connectors.md#pool-picker).

The simplest way is **NomaHub**: on **NomaHub → NomaUBL**, an environment of the hub is attached with **Attach to NomaUBL** (Liberty's account in it, its password, its acting user secret) — the pool is written and bound to the connector. See [NomaUBL environments](../../liberty/nomahub/nomaubl-environments.md) and [Each application's environments](../../liberty/nomahub/application-environments.md).

Without NomaHub, the same is done by hand: a pool per environment under *Pools*, then each pool added on the connector's *Environments* tab — see [One server per environment](../../liberty/framework/connectors.md#api-environments).

The users sync works on the main environment unless others are picked when it runs: give each new environment its accounts with a run that names it.

---

## The Data Explorer's database \{#explorer-database\}

The [Data Explorer](./dashboards.md#data-explorer) reads NomaUBL's tables **in place**, read only, through a second pool: `nomaubl_db`. Point it, under *Pools*, at the database where NomaUBL keeps its tables — usually JD Edwards' own. Its account reads NomaUBL's tables (`SELECT`) and also creates and writes the [invoicing tables](#invoicing-tables) beside them.

| Stage of the pool | What to enter |
|---|---|
| **Schemas** | `NOMAUBL`: the schema of NomaUBL's tables (F564230 to F564253). `JDE`: the schema of JD Edwards' address book, receivables and payables (F0101, F03B11, F0411); left out, the same schema as `NOMAUBL`. |
| **Database links** | `JDE`: when NomaUBL has its own Oracle database, the database link that reaches JD Edwards' tables. |

:::info[JDE-specific]
When NomaUBL's database cannot reach JD Edwards' at all (no shared database, no database link), the nomaflow job **Copy JD Edwards' tables for the Explorer** copies the columns the Explorer reads from the `jdedwards` pool into the schema `JDE` of `nomaubl_db`. Before running it:

- map `JDE` on the pool to a schema of its own in NomaUBL's database — never JD Edwards' data schema; the job stops until it is mapped;
- give the pool's account, on that schema only, the rights to create tables, insert, delete and read.

Run the job once, then switch on its *Every night* schedule (02:00, off as delivered). The address book is read whole; the receivables and payables only for the rows changed since the last run. **Copy JD Edwards' tables for the Explorer (whole)** reads them whole on Sundays (03:00, off as delivered).
:::

---

## The invoicing tables \{#invoicing-tables\}

Invoicing from Liberty — the [reference data](./reference-data.md), the [invoice templates](./invoicing.md#templates), the [ERP integrations](./erp-integrations.md) and their log — keeps its rows in tables of its own, **F564270 to F564278**, named the JD Edwards way and created beside NomaUBL's in the schema `NOMAUBL` of the pool `nomaubl_db`, one set of rows per NomaUBL environment. The pool's account must also **create these tables and write to them**.

After installing or upgrading the application:

1. run the job **Create nomaubl's tables** (`nomaubl-init-db`) once, under **Nomaflow → Jobs**: it creates the tables or adds the columns they lack, then adds in each environment what is delivered where it is missing — the templates *Customer invoice* and *Supplier invoice*, the integrations *JD Edwards receivables* and *JD Edwards payables*, off and in test mode. It can be run again at no risk: what exists is left as it is;
2. then run **Items and address book from JD Edwards** (`nomaubl-reference-sync`), which fills the reference data from JD Edwards — see [Synced from JD Edwards](./reference-data.md#sync). Its *Every night* schedule (02:30) is off as delivered.

Until the tables exist, no ERP integration is offered.

---

## Roles \{#roles\}

Four predefined roles come with the application. Add them under **Liberty Next → Administer → Access → Roles → Add a predefined role…** (see [Predefined roles](../../liberty/framework/build/secure/roles-and-permissions.md#predefined)), then give them to the users.

| Role | What it gives | NomaUBL role (role map) |
|---|---|---|
| **E-invoicing reader** | The overviews, the invoices and the documents, an invoice whole, the e-directory, the Data Explorer, the notifications (read and marked read, in the bell too), the release notes and the e-invoicing references; the reference data, the invoice templates and the integration log, read only. Changes nothing; not the IT dashboard. | `viewer` |
| **E-invoicing operator** | What the reader reads, and the actions on an invoice or a selection: resend, reprocess, review, status, fix the buyer, e-mail, NomaUBL's actions; invoices made from the reference data, his own invoice templates, invoices sent to the ERP. | `operator` |
| **E-invoicing administrator** | Everything the application offers on NomaUBL: the IT dashboard and its recoveries, the jobs, the setup editors, the settings, the security and the users sync, deleting an invoice; the invoice editor, the reference data, the invoice templates and the ERP integrations, changed. | `admin` |
| **E-invoicing developer** | How documents become invoices: the five editors of *Setup* that do it — Document editor, XSL editor, UBL defaults, PDF to XML, PDF templates —, the *Processing* pages to try them, the e-documents, the diagnostics and the documentation. Not *Actions*, *File versions*, *Promotion*, *Security* nor *Settings*. | `developer` |

A user sees a menu entry when his Liberty role opens it; an action is offered when his NomaUBL role grants it too — see [Actions follow the user's NomaUBL role](#nomaubl-rights). The [users sync](#users-sync) gives each user the NomaUBL role that matches his Liberty roles.

---

## Tips & best practices

- **One NomaUBL account for Liberty per environment**, used by nothing else: its password can be changed without disturbing anyone, and NomaUBL's log shows what came through Liberty.
- **Set the acting user up from the start, then run the users sync.** A dry run first says which accounts would be created and with which role; switch the nightly schedule on once it reads right.
- **Keep the role map close to the predefined roles.** A user's NomaUBL role then follows the Liberty role given to him, and the actions offered match the menu he sees.
- **Attach environments from NomaHub** rather than by hand: the pool, its secret and the connector stay consistent.
- **Give the `nomaubl_db` account no more than it needs.** Reading NomaUBL's tables, creating and writing the invoicing tables, and — for the copy of JD Edwards' tables only — its own schema.
- **Run Create nomaubl's tables after each upgrade.** It adds what a new release needs, leaves the rest untouched, and brings back a delivered template or integration that was deleted.
