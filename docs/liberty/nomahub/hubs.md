---
title: Hubs, servers and clusters
description: "NomaHub → Hubs: the NomaUBL hubs Liberty administers (address and administrator token), the hub picked, a hub's servers (Servers: this server's name, the other servers' hubs), clusters — the primary environment, Sync of its settings to the other servers, the server that runs the scheduled jobs."
keywords: [NomaHub, NomaUBL, hub, administrator token, servers, cluster, primary, sync, scheduled jobs, Run the jobs here, Liberty]
---

# Hubs, servers and clusters

A **hub** is a NomaUBL server running several environments behind one address (`https://srv-a:8100/prod/`, `https://srv-a:8100/test/`). Liberty administers it with the hub's **administrator token**, never with an environment's account: the hub acts on the whole server. When the customer runs NomaUBL on several servers, one hub administers the hubs of the others, and the environments of one name on those servers form a **cluster**.

Access: **NomaHub → Hubs** for the hubs; **NomaHub → NomaUBL → Servers** for a hub's servers.

---

## At a glance

<svg viewBox="0 0 1200 340" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nhhub-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nhhub-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nhhub-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nhhub-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="300" rx="14" fill="url(#nhhub-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">NomaUBL</text>
  <rect x="790" y="32" width="57" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="818.5" y="46.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Servers</text>
  <rect x="853" y="32" width="107" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="906.5" y="46.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">+ New environment</text>
  <rect x="240" y="70" width="190" height="150" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="88" fill="#94a3b8" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">This server · srv-a</text>
  <rect x="248" y="96" width="174" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="258" y="113" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">prod</text>
  <rect x="370" y="101" width="49" height="15" rx="7.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="394.5" y="111.7" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">running</text>
  <rect x="248" y="126" width="174" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="258" y="143" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">test</text>
  <rect x="370" y="131" width="49" height="15" rx="7.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="394.5" y="141.7" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">running</text>
  <text x="250" y="172" fill="#94a3b8" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">srv-b · 2026.12.02.1</text>
  <rect x="248" y="180" width="174" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="258" y="197" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">prod</text>
  <rect x="370" y="185" width="49" height="15" rx="7.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="394.5" y="195.7" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">running</text>
  <rect x="442" y="70" width="518" height="230" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="456" y="90" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">Servers</text>
  <text x="456" y="106" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">The servers of the cluster as this hub sees them.</text>
  <text x="456" y="126" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">THIS SERVER · 2026.12.02.1</text>
  <text x="456" y="144" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NAME OF THIS SERVER</text>
  <rect x="456" y="150" width="200" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="466" y="164.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">srv-a</text>
  <text x="456" y="194" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">OTHER SERVERS · 1</text>
  <rect x="830" y="180" width="88" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="874.0" y="193.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Add a server</text>
  <rect x="456" y="206" width="490" height="22" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="466" y="220.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NAME</text>
  <text x="536" y="220.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ADDRESS</text>
  <text x="686" y="220.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RELEASE</text>
  <text x="776" y="220.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif"></text>
  <text x="866" y="220.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif"></text>
  <rect x="456" y="232" width="490" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="466" y="248.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">srv-b</text>
  <text x="536" y="248.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">https://srv-b:9000</text>
  <text x="686" y="248.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">2026.12.02.1</text>
  <rect x="776" y="237.0" width="60" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="806.0" y="248.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">connected</text>
  <text x="866" y="248.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Change · Remove</text>
  <text x="456" y="284" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Token blank on Change: the one the hub holds is kept.</text>
  <rect x="20" y="90" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="105" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Per server</text>
  <text x="30" y="118" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">this one, then the others</text>
  <line x1="200" y1="107.0" x2="250" y2="88" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhhub-arrow)"/>
  <rect x="20" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Another server</text>
  <text x="30" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">reached through this hub</text>
  <line x1="200" y1="217.0" x2="250" y2="192" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhhub-arrow)"/>
  <rect x="1000" y="90" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="105" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Servers</text>
  <text x="1010" y="118" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">opens this panel</text>
  <line x1="1000" y1="107.0" x2="810" y2="54" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhhub-arrow)"/>
  <rect x="1000" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Name of this server</text>
  <text x="1010" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">shown to the others</text>
  <line x1="1000" y1="177.0" x2="656" y2="161" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhhub-arrow)"/>
  <rect x="1000" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Other servers' hubs</text>
  <text x="1010" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">address, token, certificate</text>
  <line x1="1000" y1="247.0" x2="940" y2="245" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhhub-arrow)"/>
</svg>

---

## The hubs Liberty knows \{#hubs\}

**NomaHub → Hubs** lists the hubs, each one an environment of NomaHub. It is the [environments form](./application-environments.md#form) on the hub's one part, **NomaUBL hub**, drawn as two stages:

| Stage | Content |
|---|---|
| **Server** | The kind *HTTP server (an API)*, the hub's **Host**, **Port** and **Base path** — the address `nomaubl.sh hub start` serves. |
| **Account** | The hub's administrator token, printed by `nomaubl.sh hub token` on that server. It acts on the whole server. |

**Test connection** checks the address before saving.

The first hub is NomaHub's own; **Add an environment** adds another one, under a name of its own. Saving writes the hub's pool — its token encrypted — and Liberty is reloaded. Pick the hub to work on in the environment list under the application list: the **NomaUBL** page follows the hub picked, while the [Overview](./overview.md#overview) and [Licences](./licences.md) read every hub at once.

:::info[NomaUBL release]
A hub of NomaUBL 2026.11.30.1 or later is needed for several servers and clusters; an older hub shows its own server only.
:::

---

## A hub's servers \{#servers\}

**Servers**, in the header of the [NomaUBL page](./nomaubl-environments.md), shows the servers of the cluster as this hub sees them. The environment list of that page then groups the environments per server — this server first, then each other server with its release (*other release* when it differs from this one), or the reason it does not answer. Every action on another server's environment — start, stop, restart, upgrade, start settings, log, create — goes through this hub.

| Part | Content |
|---|---|
| **Name of this server** | The name shown to the other servers; blank, its host name. **Discard** / **Save** in the page header. |
| **Other servers** | One line per server: its name, its hub's address (*certificate not checked* when so), its release, its state — *connected*, *token refused*, *unreachable* —, **Change** and **Remove**. |
| **Add a server** | A dialog: **Name**, **Address of its hub**, **Its administrator token**, **Check its certificate**. |

The token is kept by the hub, encrypted — never by Liberty. On **Change**, a blank token keeps the one the hub holds. **Remove** stops administering that server: nothing changes on it.

---

## Clusters \{#clusters\}

A **cluster** is the environments of one name — `prod` on `srv-a` and on `srv-b` — on servers that know each other. One of them is its **primary**: its settings are the reference.

### The primary \{#primary\}

An environment is made primary in its start settings (**Primary of its cluster**, on the [NomaUBL page](./nomaubl-environments.md#start-settings)). Its **Cluster** section then shows the **Primary** tag and, while it runs, **Sync…**. An environment that received a sync says where from and when (*Settings from srv-a · 2026-12-02 06:10*).

### Sync of the settings \{#sync\}

**Sync…** first asks each other server what it would receive and shows it per server (a segmented choice when there are several):

- a summary — changed, new, identical, only there; files changed and new;
- one row per element — its kind (file, document, PDF template, entry form, list, notification rule, digest, automatic resend, lifecycle check, settings, connector, analysis, dashboard), its name, its state (*new*, *changed*, *identical*, *only there*, *skipped*) and how many fields differ;
- a row unfolds its field differences: key, change, the value on that server, the primary's value.

Secrets, paths, the licence and which jobs run on each server never travel; what exists only on a server stays there. **Apply on n server(s)** asks first — the primary's settings replace those of the servers listed, a version of each file being kept first — then shows the result, row by row. The jobs re-read their settings on those servers at once.

### The scheduled jobs on one server \{#jobs\}

When several servers share one database, the scheduled jobs run on one of them. The environment's **Cluster** section says it: **Runs the jobs**, or *Scheduled jobs run on srv-b* with **Run the jobs here** (for a running environment). Moving them asks first: the scheduled jobs and the polling command lines move to this server, the other one stops running them at its next check, and a run in progress there finishes.

On the NomaUBL side, see [Several servers](../../nomaubl/installation/hub.md#servers), [Same settings on every server](../../nomaubl/installation/hub.md#sync) and [Scheduled jobs on one server](../../nomaubl/installation/hub.md#one-server).

---

## Access \{#access\}

**Hubs** is for a superuser: the hubs are pools of Liberty. **Servers**, **Sync…** and **Run the jobs here** are for the **Installations administrator** role.

---

## Tips & best practices \{#tips\}

- **One hub per server is enough**: add the other servers under **Servers** of one hub rather than as separate hubs, so that each server is listed once and its clusters are seen whole.
- **Read the preview before Apply**: a row *only there* is a setting the primary does not have — it stays, but says the servers have drifted apart.
- **Keep the servers on one release**: a cluster on two releases is flagged on the Overview until they match.

---

## See also

- [NomaHub](./overview.md)
- [NomaUBL environments](./nomaubl-environments.md)
- [NomaUBL hub](../../nomaubl/installation/hub.md)
