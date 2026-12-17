---
title: NomaUBL environments
description: "NomaHub → NomaUBL: the NomaUBL environments a hub runs behind one address — state, address, port; Start, Stop, Restart, Upgrade; start settings (with the hub, memory, Java options, own port, primary of its cluster); the log; New environment (database, licence, memory) and attaching an environment to the NomaUBL application of Liberty."
keywords: [NomaHub, NomaUBL, hub, environment, start, stop, restart, upgrade, start settings, log, new environment, attach, acting-user secret, Liberty]
---

# NomaUBL environments

**NomaHub → NomaUBL** shows the NomaUBL environments of the hub picked — each one its own process, users, licence and database, all behind the hub's address. From here an environment is created, started, stopped, restarted and upgraded, its start settings changed and its log read, and it is **attached** to Liberty: the NomaUBL application then lets its users pick it.

What NomaUBL is and how its users work with an environment: see [NomaUBL](../../nomaubl/getting-started.md) and [Environments](../../nomaubl/installation/application.md#environments).

---

## At a glance

<svg viewBox="0 0 1200 440" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nhenv-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nhenv-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nhenv-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nhenv-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="400" rx="14" fill="url(#nhenv-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">NomaUBL</text>
  <text x="240" y="62" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">The NomaUBL environments the hub runs behind one address.</text>
  <rect x="710.6" y="32" width="57" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="739.1" y="46.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Servers</text>
  <rect x="773.6" y="32" width="107" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="827.1" y="46.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">+ New environment</text>
  <text x="960" y="47" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">↻ Updated 10:12</text>
  <rect x="240" y="76" width="190" height="140" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="94" fill="#94a3b8" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Hub · https://srv-a:8100</text>
  <rect x="248" y="102" width="174" height="30" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="258" y="115" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">prod</text>
  <text x="258" y="127" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">/prod/ · in Liberty</text>
  <rect x="360" y="109" width="49" height="15" rx="7.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="384.5" y="119.7" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">running</text>
  <rect x="248" y="136" width="174" height="30" rx="6" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="258" y="149" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">test</text>
  <text x="258" y="161" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">/test/</text>
  <rect x="360" y="143" width="49" height="15" rx="7.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="384.5" y="153.7" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">running</text>
  <rect x="248" y="170" width="174" height="30" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="258" y="183" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">train</text>
  <text x="258" y="195" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">/train/</text>
  <rect x="360" y="177" width="49" height="15" rx="7.5" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="384.5" y="187.7" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">stopped</text>
  <rect x="442" y="76" width="518" height="330" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="456" y="96" fill="#e2e8f0" fontSize="10" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">TEST</text>
  <rect x="532" y="84" width="55" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="559.5" y="97.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Restart</text>
  <rect x="591" y="84" width="41" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="611.5" y="97.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Stop</text>
  <rect x="636" y="84" width="55" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="663.5" y="97.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Upgrade</text>
  <rect x="695" y="84" width="102" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="746.0" y="97.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Attach to NomaUBL</text>
  <text x="456" y="124" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NAME</text>
  <text x="456" y="137" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">test</text>
  <text x="562" y="124" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">STATE</text>
  <text x="562" y="137" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">running</text>
  <text x="672" y="124" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ADDRESS</text>
  <text x="672" y="137" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">https://srv-a:8100/test/</text>
  <text x="456" y="154" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">INTERNAL PORT</text>
  <text x="456" y="167" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">18103</text>
  <text x="562" y="154" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">IN LIBERTY</text>
  <text x="562" y="167" fill="#fb923c" fontSize="8.5" fontFamily="system-ui, sans-serif">not attached</text>
  <text x="456" y="194" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">START SETTINGS</text>
  <text x="456" y="210" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MEMORY</text>
  <rect x="456" y="215" width="110" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="466" y="228.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">2g</text>
  <text x="578" y="210" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">JAVA OPTIONS</text>
  <rect x="578" y="215" width="200" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="588" y="228.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <text x="790" y="210" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">OWN PORT</text>
  <rect x="790" y="215" width="110" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="800" y="228.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">8096</text>
  <rect x="456" y="245" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M458.5,250.5 L460.8,252.8 L464.8,248" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="473" y="254" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Start it with the hub</text>
  <rect x="596.84" y="245" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="613.84" y="254" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Primary of its cluster</text>
  <text x="456" y="282" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">LOG</text>
  <rect x="456" y="290" width="166" height="20" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="475.0" y="303.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">200</text>
  <rect x="495" y="291" width="36" height="18" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="513.0" y="303.5" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">500</text>
  <line x1="532" y1="295" x2="532" y2="305" stroke="#334155" strokeWidth="1"/>
  <text x="553.5" y="303.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">2000</text>
  <line x1="575" y1="295" x2="575" y2="305" stroke="#334155" strokeWidth="1"/>
  <text x="598.5" y="303.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">10000</text>
  <rect x="630" y="290" width="160" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="640" y="303.5" fill="#475569" fontSize="8.5" fontFamily="system-ui, sans-serif">Filter the lines…</text>
  <rect x="456" y="318" width="490" height="76" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="466" y="336" fill="#94a3b8" fontSize="8" fontFamily="ui-monospace, monospace">INFO  SERVE  Listening on port 18103</text>
  <text x="466" y="352" fill="#94a3b8" fontSize="8" fontFamily="ui-monospace, monospace">INFO  SCHEDULER  Scheduling retention purge daily</text>
  <text x="466" y="368" fill="#94a3b8" fontSize="8" fontFamily="ui-monospace, monospace">INFO  UBL  PROCESSING  invoices  00001</text>
  <rect x="20" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">One line per environment</text>
  <text x="30" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">state, in Liberty or not</text>
  <line x1="200" y1="117.0" x2="250" y2="120" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhenv-arrow)"/>
  <rect x="20" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Start settings</text>
  <text x="30" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">used at its next start</text>
  <line x1="200" y1="247.0" x2="456" y2="222" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhenv-arrow)"/>
  <rect x="20" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Its log</text>
  <text x="30" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">200 to 10 000 lines, filtered</text>
  <line x1="200" y1="347.0" x2="456" y2="300" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhenv-arrow)"/>
  <rect x="1000" y="60" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="75" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Servers · New environment</text>
  <text x="1010" y="88" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">in the page header</text>
  <line x1="1000" y1="77.0" x2="740.6" y2="54" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhenv-arrow)"/>
  <rect x="1000" y="120" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Start · Stop · Upgrade</text>
  <text x="1010" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">and attach it to NomaUBL</text>
  <line x1="1000" y1="137.0" x2="900" y2="96" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhenv-arrow)"/>
  <rect x="1000" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Primary of its cluster</text>
  <text x="1010" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">copies its settings (Sync)</text>
  <line x1="1000" y1="267.0" x2="742" y2="251" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhenv-arrow)"/>
</svg>

---

## The list \{#list\}

The list on the left shows one line per environment: its name (or its label), its path (`/prod/`), *in Liberty* when it is attached, a **Primary** tag for a cluster's primary, and its state — *running* or *stopped*. With several servers, the environments are grouped per server: this server first, then the other servers this hub administers, each with its release (see [A hub's servers](./hubs.md#servers)). A server that does not answer is said above the list.

The page header holds **Servers** (the hub's servers), **New environment** and the refresh with the time of the last reading. A link from the [Overview](./overview.md#environments) (**Log & settings**, **Manage**) opens the page on its environment, whichever hub it belongs to.

---

## An environment \{#environment\}

The environment picked shows its actions in its header — **Start** for a stopped one; **Restart** and **Stop** for a running one; **Upgrade**; **Attach to NomaUBL** (or **Change in Liberty** once attached) — and its facts:

| Fact | Content |
|---|---|
| **Name** | The environment's name, also its path behind the hub. |
| **Server** | The server it runs on, with several servers. |
| **Displayed as** | Its label, when it has one. |
| **State** | *running* or *stopped*. |
| **Address** | Its address behind the hub (`https://srv-a:8100/test/`). |
| **Internal port** | The port the hub reaches it on. |
| **Direct address** | Its address on its own port, when it has one. |
| **In Liberty** | *nomaubl · name* when it is attached (*first* for the application's first environment), else *not attached — users cannot pick it*. |

**Stop** and **Restart** ask first: the environment's users are cut off. **Upgrade** asks too, then stops the environment, upgrades it to the hub's release — its backup taken first — and starts it again; the result and NomaUBL's log of the upgrade are shown.

:::info[Started outside the hub]
An environment started with `nomaubl.sh start` belongs to that launcher: the page says so and offers no action on it. Stop it with `nomaubl.sh stop` first to hand it to the hub.
:::

### Cluster \{#cluster\}

With several servers, the **Cluster** section says which server runs the scheduled jobs — **Runs the jobs**, or *Scheduled jobs run on srv-b* with **Run the jobs here** — and, for the primary, **Sync…**; an environment that received a sync says where from and when. See [Clusters](./hubs.md#clusters).

### Start settings \{#start-settings\}

| Field | Content |
|---|---|
| **Memory** | A number and `m` or `g` (`2g`, `512m`); blank, NomaUBL's own. |
| **Java options** | One line, used at its next start. |
| **Own port** | A port of its own beside the hub's address; blank, through the hub only. |
| **Start it with the hub** | The hub starts it when it starts itself. |
| **Primary of its cluster** | Its settings are copied to the environment of the same name on the other servers (**Sync…**). |

**Discard** / **Save**, in the page header, act on these settings; they are used at the environment's next start.

### Log \{#log\}

The **Log** section reads the environment's last **200**, **500**, **2000** or **10000** lines; **Filter the lines…** keeps those that hold the text typed, and the refresh icon reads them again.

---

## Attach an environment to NomaUBL \{#attach\}

An environment that runs but is not attached is not offered to NomaUBL's users. **Attach to NomaUBL** opens, in place, the form of a new environment of the NomaUBL application, filled in from the hub: its name and its address. Its one part, **NomaUBL server**, asks:

- **the address** behind the hub — filled in;
- **Liberty's account** in that environment and its password;
- **the acting-user secret** of that environment (its `global.actingUserSecret`), so that each user reads his own inbox.

**Save** writes the pool, binds it to the NomaUBL application and reloads Liberty; the users then pick the environment in NomaUBL. **Change in Liberty** reopens the same form on an attached environment. The same environments are listed in [Applications' environments](./application-environments.md); how users pick one: [Connecting Liberty to NomaUBL](../../nomaubl/installation/application.md).

---

## New environment \{#create\}

**New environment** asks what NomaUBL needs; NomaUBL then installs the environment, writes its database connection and licence, prepares its database and starts it.

| Field | Content |
|---|---|
| **Name** | Lower-case letters, digits, `-` and `_`; it is also the address: `https://srv-a:8100/name/`. `hub`, `api`, `static` and `assets` are reserved. |
| **On** | The server to create it on, with several servers. |
| **Licence key** | The environment's NomaUBL licence key. |
| **Memory**, **Own port** | As in the start settings. |
| **Database** | **PostgreSQL**, **Oracle** or **SQL Server**: **Address (JDBC)**, **Account**, **Password**, **Schema**. Left empty, the environment is installed without a database, to set up in it. |
| **Start it once ready** · **Start it with the hub** | Both ticked by default. |
| **Attach to NomaUBL once created** | **Account**, **Password** and **Acting-user secret**: the environment is attached as soon as it exists. |

**Create** runs the installation — a few minutes —, then says the environment's address and shows **What NomaUBL did**. A failed creation says why; the environment's folder is kept, to fix and set up again.

---

## Access \{#access\}

The page is for the **Installations administrator** role. Attaching an environment — **Attach to NomaUBL**, **Change in Liberty**, the *In Liberty* fact — needs a superuser: it writes a pool of Liberty.

---

## Tips & best practices \{#tips\}

- **Create with Attach ticked**: the environment is offered to NomaUBL's users as soon as it runs.
- **Give Liberty its own account** in each environment: NomaUBL's audit then tells what Liberty did from what a person did.
- **Read the log before Upgrade** on a busy environment: an upgrade restarts it.
- **Set an own port only when needed**: through the hub, every environment shares one address.

---

## See also

- [NomaHub](./overview.md)
- [Hubs, servers and clusters](./hubs.md)
- [NomaUBL hub — Administration](../../nomaubl/installation/hub.md#administration)
