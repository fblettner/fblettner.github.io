---
title: NomaHub
description: "NomaHub runs from Liberty the installations Liberty works with: NomaUBL's hubs, their servers and clusters, the NomaUBL environments (start, stop, restart, upgrade, Restart all / Upgrade all), each application's environments (JD Edwards, NomaSX1, NomaJDE) and the licence keys taken from NomaLMS."
keywords: [NomaHub, Liberty, NomaUBL, hub, environments, servers, cluster, Restart all, Upgrade all, JD Edwards, AIS, Server Manager, NomaLMS, licence, administration]
---

# NomaHub

**NomaHub** runs from Liberty the installations Liberty works with. NomaUBL's **hub** — one NomaUBL server running several environments behind one address — is administered from here: its environments created, started, stopped, restarted and upgraded, their logs read, the other servers of the customer reached through it. The environments of the other applications — a JD Edwards database with its AIS server and its Server Manager, an application's own database — are set up from one form each, and the licence keys are taken from NomaLMS when asked.

NomaHub is an administration tool: it is not licensed and is offered to whoever holds its predefined role, **Installations administrator**. Open it from the application switcher, under **Administration**. A superuser installs it from **Liberty Next → Overview**: its card, **NomaHub**, under *Available applications* opens its page — what it brings, what it needs — and **Install** adds it (see [An application's page](../framework/studio.md#app-page)).

---

## At a glance

<svg viewBox="0 0 1200 438" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nhov-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nhov-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nhov-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nhov-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="406" rx="14" fill="url(#nhov-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Overview</text>
  <text x="240" y="62" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Every hub, server and cluster at hand — start, stop, restart, open — and what to look at.</text>
  <text x="960" y="46" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">↻  Updated 10:12</text>
  <rect x="240.0" y="76" width="137.6" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250.0" y="96" fill="#4a9eff" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">2</text>
  <text x="250.0" y="110" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SERVERS</text>
  <text x="250.0" y="121" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">2 hub(s)</text>
  <rect x="385.6" y="76" width="137.6" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="395.6" y="96" fill="#4ade80" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">4</text>
  <text x="395.6" y="110" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RUNNING</text>
  <rect x="531.2" y="76" width="137.6" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="541.2" y="96" fill="#fb923c" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">1</text>
  <text x="541.2" y="110" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">STOPPED</text>
  <rect x="676.8" y="76" width="137.6" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="686.8" y="96" fill="#c084fc" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">1</text>
  <text x="686.8" y="110" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CLUSTERS</text>
  <text x="686.8" y="121" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">all fine</text>
  <rect x="822.4" y="76" width="137.6" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="832.4" y="96" fill="#fb923c" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">2</text>
  <text x="832.4" y="110" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TO LOOK AT</text>
  <rect x="240" y="138" width="720" height="72" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="156" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">TO LOOK AT</text>
  <circle cx="256" cy="175" r="3.5" fill="#fb923c"/>
  <text x="266" y="178" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">test · srv-b runs, but users cannot pick it in NomaUBL.</text>
  <text x="551.2" y="178" fill="#4a9eff" fontSize="9" fontFamily="system-ui, sans-serif">Attach</text>
  <circle cx="256" cy="195" r="3.5" fill="#4a9eff"/>
  <text x="266" y="198" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">train was started outside the hub (nomaubl.sh start): the hub leaves it alone.</text>
  <text x="240" y="240" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">ENVIRONMENTS · 5</text>
  <rect x="470" y="226" width="77" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="508.5" y="240.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Restart all</text>
  <rect x="553" y="226" width="77" height="22" rx="5" fill="url(#nhov-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="591.5" y="240.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Upgrade all</text>
  <rect x="636" y="226" width="150" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="646" y="240.5" fill="#475569" fontSize="8.5" fontFamily="system-ui, sans-serif">Find an environment or a server…</text>
  <rect x="792" y="226" width="93" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="793" y="227" width="47" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="816.5" y="240.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Cards</text>
  <line x1="841" y1="231" x2="841" y2="243" stroke="#334155" strokeWidth="1"/>
  <text x="863.0" y="240.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">List</text>
  <text x="240" y="270" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">srv-a</text>
  <text x="276" y="270" fill="#64748b" fontSize="8.5" fontFamily="ui-monospace, monospace">2026.12.02.1 · https://srv-a:8100</text>
  <rect x="240.0" y="280" width="234.66666666666666" height="112" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252.0" y="300" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">prod</text>
  <rect x="411.34666666666664" y="288" width="51" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="436.84666666666664" y="299.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">running</text>
  <text x="252.0" y="320" fill="#4a9eff" fontSize="8.5" fontFamily="ui-monospace, monospace">https://srv-a:8100/prod/</text>
  <rect x="252.0" y="330" width="65" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="284.5" y="341.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">in Liberty</text>
  <rect x="323.0" y="330" width="51" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="348.5" y="341.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Primary</text>
  <rect x="252.0" y="354" width="55" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="279.5" y="367.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Restart</text>
  <rect x="311.0" y="354" width="41" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="331.5" y="367.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Stop</text>
  <rect x="356.0" y="354" width="41" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="376.5" y="367.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Open</text>
  <text x="462.66666666666663" y="384" fill="#4a9eff" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">Log &amp; settings</text>
  <rect x="482.66666666666663" y="280" width="234.66666666666666" height="112" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="494.66666666666663" y="300" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">test</text>
  <rect x="654.0133333333332" y="288" width="51" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="679.5133333333332" y="299.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">running</text>
  <text x="494.66666666666663" y="320" fill="#4a9eff" fontSize="8.5" fontFamily="ui-monospace, monospace">https://srv-a:8100/test/</text>
  <rect x="494.66666666666663" y="330" width="84" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="536.6666666666666" y="341.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">not in Liberty</text>
  <rect x="494.66666666666663" y="354" width="55" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="522.1666666666666" y="367.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Restart</text>
  <rect x="553.6666666666666" y="354" width="41" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="574.1666666666666" y="367.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Stop</text>
  <rect x="598.6666666666666" y="354" width="41" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="619.1666666666666" y="367.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Open</text>
  <text x="705.3333333333333" y="384" fill="#4a9eff" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">Log &amp; settings</text>
  <rect x="725.3333333333333" y="280" width="234.66666666666666" height="112" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="737.3333333333333" y="300" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">train</text>
  <rect x="858.5999999999999" y="288" width="89" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="903.0999999999999" y="299.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">outside the hub</text>
  <text x="737.3333333333333" y="320" fill="#4a9eff" fontSize="8.5" fontFamily="ui-monospace, monospace">https://srv-a:8100/train/</text>
  <rect x="737.3333333333333" y="330" width="84" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="779.3333333333333" y="341.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">not in Liberty</text>
  <text x="947.9999999999999" y="384" fill="#4a9eff" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">Log &amp; settings</text>
  <text x="240" y="414" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">srv-b · 2 environments…</text>
  <rect x="20" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Five figures</text>
  <text x="30" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">servers, running, stopped…</text>
  <line x1="200" y1="97.0" x2="240" y2="100" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhov-arrow)"/>
  <rect x="20" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">To look at</text>
  <text x="30" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the worst first, with its fix</text>
  <line x1="200" y1="177.0" x2="252" y2="176" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhov-arrow)"/>
  <rect x="20" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">One card per environment</text>
  <text x="30" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">grouped by server</text>
  <line x1="200" y1="347.0" x2="240" y2="330" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhov-arrow)"/>
  <rect x="1000" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Restart all · Upgrade all</text>
  <text x="1010" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the environments shown</text>
  <line x1="1000" y1="217.0" x2="550" y2="237" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhov-arrow)"/>
  <rect x="1000" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Cards or list</text>
  <text x="1010" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a list beyond twelve</text>
  <line x1="1000" y1="267.0" x2="905" y2="240" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhov-arrow)"/>
  <rect x="1000" y="340" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="355" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Log &amp; settings</text>
  <text x="1010" y="368" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">opens the NomaUBL page</text>
  <line x1="1000" y1="357.0" x2="940" y2="380" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhov-arrow)"/>
</svg>

---

## The menu \{#menu\}

| Entry | What it does |
|---|---|
| **Overview** | Every hub, server and cluster at hand, what to look at, and every environment with Start / Stop / Restart / Open — this page. |
| **Hubs** | The hubs Liberty administers: each one's address and administrator token. See [Hubs, servers and clusters](./hubs.md). |
| **NomaUBL** | The NomaUBL environments of the hub picked: created, started, stopped, upgraded, attached to Liberty. See [NomaUBL environments](./nomaubl-environments.md). |
| **JD Edwards** | The JD Edwards environments — database, AIS server, Server Manager — users pick. See [Applications' environments](./application-environments.md). |
| **NomaSX1**, **NomaJDE** | Each application's own database. See [Applications' environments](./application-environments.md#own-database). |
| **Licences** | The licence keys taken from NomaLMS: Liberty's and each NomaUBL environment's. See [Licences](./licences.md). |

The **NomaUBL**, **JD Edwards**, **NomaSX1** and **NomaJDE** entries follow the licence: each one shows only when the application it serves is part of the installation (JD Edwards when NomaSX1 or NomaJDE is).

---

## The Overview page \{#overview\}

The **Overview** reads every hub Liberty knows at once, whatever their number. Each server is listed once — a hub's own server, then the other servers that hub administers; a server reached through its own hub is not listed again under another hub. A hub or a server that does not answer is said with its reason, and the others are read anyway.

### The figures \{#figures\}

| Figure | Content |
|---|---|
| **Servers** | How many servers are read; under it, how many do not answer, or how many hubs. |
| **Running** · **Stopped** | The environments in each state. |
| **Clusters** | The environments of one name on several servers; under it, how many need a look, or *all fine*. |
| **To look at** | How many lines the **To look at** panel holds (the information lines excepted). |

### To look at \{#to-look-at\}

The panel lists what needs attention, the worst first, each line with what fixes it:

| Line | Tone | What fixes it |
|---|---|---|
| A hub, or a server, does not answer | red | **Manage** (the hubs) or **Servers** (the hub's servers). |
| A cluster out of order — no primary, several primaries, stopped on a server, nobody runs the scheduled jobs | red | **Manage**: the environments page on the cluster's primary. |
| A cluster's servers not on the same release, or never synced to a server | orange | **Manage**. |
| An environment that runs, but that users cannot pick in NomaUBL | orange | **Attach**. Only a cluster's primary is expected to be attached. |
| An environment picked in NomaUBL, but stopped | red | **Start**. |
| An environment started outside the hub (`nomaubl.sh start`) | blue | Nothing: the hub leaves it alone. |

Beyond three environments in the same case, one line names the first ones and **List** shows them all. Eight lines are shown; **n more…** unfolds the rest.

### Clusters \{#clusters\}

A **cluster** is the environments of one name on several servers that know each other. The panel shows, for each one:

| Column | Content |
|---|---|
| **Cluster** | Its name. |
| **Servers** | One tag per server, the primary and the stopped ones said. |
| **Scheduled jobs** | The server that runs them, or *each server runs its own*. |
| **Last settings sync** | The date of the last sync from the primary, or *never*. |
| **State** | *in order*, or the first problem found (the others on hover). |

**Manage** opens the cluster's primary on the [NomaUBL page](./nomaubl-environments.md). How clusters work: [Hubs, servers and clusters](./hubs.md#clusters).

### Environments \{#environments\}

The environments are **cards** grouped by server — the server's name, release and address above its cards — running ones first. Beyond twelve, or with **List**, they become one list to search, group, filter and export (columns *Server*, *Environment*, *State*, *Cluster*, *Liberty*, *Address*, *Hub*). **Find an environment or a server…** narrows both.

Each card or line gives the environment's address, whether it is **in Liberty** (attached to NomaUBL) or not, its **Primary** and **runs the jobs** marks, and its actions: **Start** for a stopped one, **Restart** and **Stop** for a running one, **Open** (its NomaUBL in a new tab), and **Log & settings**, which opens the [NomaUBL page](./nomaubl-environments.md) on it. Stop and Restart ask first: the environment's users are cut off. An environment started outside the hub offers none of these.

### Restart all · Upgrade all \{#all\}

**Restart all** and **Upgrade all**, above the environments, act on every environment shown — the search narrows them — after a confirmation:

- one environment at a time on each server, the servers side by side;
- an upgrade stops the environment, upgrades it to the release already on its server (its backup taken first) and starts it again;
- the stopped environments and those started outside the hub are left out, and said.

A panel follows the run, one line per environment: *waiting*, *restarting…* / *upgrading…*, *done* or *failed* with how long it took, an upgrade's release before → after (for an environment of the hub's own server) and its **Log**. **Stop after the current one** ends the run cleanly: the environments not reached yet are said *not run*. The list is read again at the end.

### Applications in Liberty \{#applications\}

At the bottom, one button per application page — **JD Edwards** with its number of environments, **NomaSX1** and **NomaJDE** with their own database — opens [Applications' environments](./application-environments.md).

With no hub set up yet, the page offers **Set up a hub**, which opens [Hubs](./hubs.md).

---

## Access \{#access\}

| Who | What |
|---|---|
| **Installations administrator** (predefined role) | Every NomaHub page: environments started, stopped, upgraded, logs read, licence keys of the NomaUBL environments applied. |
| A **superuser** | Also what Liberty itself holds: the hubs and the applications' environments (their pools), attaching a NomaUBL environment, Liberty's own licence key, enrolling the server with NomaLMS. |

Without superuser rights, the Overview leaves out what Liberty holds: the *in Liberty* marks, the lines about attaching, and the application buttons.

---

## Tips & best practices \{#tips\}

- **Start the day on To look at**: an environment picked by users but stopped is the first thing they will notice.
- **Attach only the primary** of a cluster: the other servers' environments receive its settings by [Sync](./hubs.md#sync).
- **Upgrade all on a narrowed list** — type a server's name in the search — to upgrade one server at a time.
- **Stop after the current one** rather than closing the page: an environment is never left half upgraded.

---

## See also

- [Hubs, servers and clusters](./hubs.md)
- [NomaUBL environments](./nomaubl-environments.md)
- [Applications' environments](./application-environments.md)
- [Licences](./licences.md)
- [NomaUBL hub](../../nomaubl/installation/hub.md) — the hub on the NomaUBL side.
