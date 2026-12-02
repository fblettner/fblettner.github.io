---
title: Connecting Liberty to NomaUBL
description: "Set up the NomaUBL application of Liberty: the server pool and the NomaUBL account Liberty signs in with, each user's own inbox (acting user), several NomaUBL environments attached from NomaHub, the read-only database pool of the Data Explorer, and the four predefined roles."
keywords: [NomaUBL, Liberty, setup, server pool, connector, acting user, X-Acting-User, Acting user secret, environments, NomaHub, Data Explorer, nomaubl_db, roles, JD Edwards, SAP, NetSuite, custom ERP]
---

# Connecting Liberty to NomaUBL

Liberty calls NomaUBL through its HTTP API, with an account of its own. This page is for the administrator who sets the link up: where NomaUBL's address and Liberty's account go, how each user reads his own notifications, how several NomaUBL environments are offered, how the Data Explorer reaches NomaUBL's tables, and which roles to give.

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
  <text x="887.5" y="300.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">actions + Act for a user</text>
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
  <text x="30" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">blank: his Liberty name</text>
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
  <text x="1010" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">each user his own inbox</text>
  <line x1="1000" y1="213.0" x2="962" y2="212" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nls-arrow)"/>
  <rect x="1000" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">NomaUBL's role</text>
  <text x="1010" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">what Liberty may do</text>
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
| **Signing key** | The secret shared with NomaUBL so that each user reads his own inbox — see [Each user's own inbox](#acting-user). |
| **Verify SSL** | On, unless NomaUBL's certificate cannot be checked from the Liberty server. |

The connector signs in on NomaUBL's login route (*OAuth2 / JWT*, endpoint path `/api/auth/login`), keeps the session for seven hours and signs in again when NomaUBL refuses it — nothing to set there. Its settings are under **Liberty Next → Data → Connectors → nomaubl** — see [The server of an API connector](../../liberty/framework/connectors.md#api-server).

### The role of Liberty's account in NomaUBL \{#nomaubl-role\}

NomaUBL checks what Liberty's account may do. Give that account, in NomaUBL's [Roles](../configuration/security/roles.md), a role that grants what the application offers: reading the invoices, and the invoice actions — resend, edit, review, status, e-mail, validate, delete, delete a lifecycle event. An action the role does not grant is refused by NomaUBL, and the refusal is shown in Liberty as NomaUBL words it.

What NomaUBL lists — invoices, companies — is what this account may see in NomaUBL. Liberty then decides, user by user, which menu entries and actions are offered (see [Roles](#roles)).

:::info[Who did it]
NomaUBL records every action under Liberty's account. Where an action carries a text — a status reason, a note — Liberty adds the name of the Liberty user who did it: `[JSMITH via Liberty]`.
:::

---

## Each user's own inbox \{#acting-user\}

NomaUBL keeps one notification inbox per NomaUBL user. To let each Liberty user read **his own** inbox, Liberty names the signed-in user to NomaUBL on the notification routes, in a short-lived token signed with a secret both sides share. Three settings:

1. **In NomaUBL** — *Settings › Global › Authentication*: **Acting user secret** (see [Global](../configuration/system/global.md)); and on the role of Liberty's account, the right **Act for a user** (see [Roles](../configuration/security/roles.md)).
2. **In Liberty, on the pool** — the same secret in **Signing key**. The connector's *Acting user* section already names NomaUBL's header, `X-Acting-User`.
3. **For each user** — under **Liberty Next → Administer → Access → Users**, *Accounts on the applications*: his NomaUBL user name, when it differs from his Liberty name (blank: his Liberty user name). See [Users](../../liberty/framework/build/secure/users.md).

Without the secret, every Liberty user reads the inbox of Liberty's own account. A nomaflow job names nobody: it works as Liberty's account.

---

## Several environments \{#environments\}

One application serves every NomaUBL environment of the installation — production, test, training. Each environment is one server pool, attached to the **nomaubl** connector; each user then **picks the environment** under the application list, and every screen, dashboard and action of NomaUBL follows that choice — see [The environment picked under the application list](../../liberty/framework/connectors.md#pool-picker).

The simplest way is **NomaHub**: on **NomaHub → NomaUBL**, an environment of the hub is attached with **Attach to NomaUBL** (Liberty's account in it, its password, its acting user secret) — the pool is written and bound to the connector. See [NomaUBL environments](../../liberty/nomahub/nomaubl-environments.md) and [Each application's environments](../../liberty/nomahub/application-environments.md).

Without NomaHub, the same is done by hand: a pool per environment under *Pools*, then each pool added on the connector's *Environments* tab — see [One server per environment](../../liberty/framework/connectors.md#api-environments).

---

## The Data Explorer's database \{#explorer-database\}

The [Data Explorer](./dashboards.md#data-explorer) reads NomaUBL's tables **in place**, read only, through a second pool: `nomaubl_db`. Point it, under *Pools*, at the database where NomaUBL keeps its tables — usually JD Edwards' own — with an account that may only read (`SELECT`).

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

## Roles \{#roles\}

Four predefined roles come with the application. Add them under **Liberty Next → Administer → Access → Roles → Add a predefined role…** (see [Predefined roles](../../liberty/framework/build/secure/roles-and-permissions.md#predefined)), then give them to the users.

| Role | What it gives |
|---|---|
| **E-invoicing reader** | The overviews, the invoices and the documents, an invoice whole, the e-directory, the Data Explorer, the release notes and the e-invoicing references. Changes nothing; not the IT dashboard. |
| **E-invoicing operator** | What the reader reads, and the actions on an invoice or a selection: resend, reprocess, review, status, fix the buyer, e-mail, NomaUBL's actions. |
| **E-invoicing administrator** | Everything the application offers on NomaUBL: the IT dashboard and its recoveries, the jobs, the setup editors, the settings, deleting an invoice. |
| **E-invoicing developer** | How documents become invoices: the document templates, their XSL mappings, the processing tools to try them, the diagnostics. Not NomaUBL's settings. |

Each action is offered only to the users whose role allows it, and NomaUBL checks it again with the [role of Liberty's account](#nomaubl-role).

---

## Tips & best practices

- **One NomaUBL account for Liberty per environment**, used by nothing else: its history then reads as "done through Liberty", and its password can be changed without disturbing anyone.
- **Set the acting user up from the start.** Users then see their own notifications, and a broadcast read or dismissed is so for them alone.
- **Attach environments from NomaHub** rather than by hand: the pool, its secret and the connector stay consistent.
- **Keep the Data Explorer's account read only.** Only the copy of JD Edwards' tables needs more, and only on its own schema.
