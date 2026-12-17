---
title: Server sizes
description: "Monitoring → Server sizes in Nomajde: one line per machine of the JD Edwards EnterpriseOne platform — processors, physical cores, memory, disk, processor family, virtualisation, cluster and a note — stated by you, never collected on the machines. List the servers adds a line per machine found; what is left empty is measured by the database or taken from Oracle's published minimum on OCI. Feeds Platform synthesis, the OCI target and Nomasx-1's processor licence count."
keywords: [Nomajde, JD Edwards, JDE E1, server sizes, sizing, capacity, processors, vCPU, physical cores, memory, disk, Oracle Cloud Infrastructure, OCI, standard configuration, deployment server, processor licences, core factor, cluster, hypervisor, VMware, environments, other names, Oracle minimum]
---

# Server sizes

**Monitoring → Server sizes** holds the size of each machine of the JD Edwards EnterpriseOne platform: its processors, physical cores, memory and disk. Nothing is collected on the machines — Server Manager says what a server *uses*, not how large the machine is — so the size is **stated**, one line per machine. What is left empty is filled from what the database says of its own server, else from a **standard configuration**.

These sizes are what the [Capacity](../synthesis.md#capacity) and [Improvements](../synthesis.md#improvements) tabs of Platform synthesis read, and what the [OCI target](./oci-target.md) sizes production from. With the processor family, the virtualisation and the cluster, they are also what Nomasx-1 counts the **processor licences** on — see [Processor licences](#processor-licences).

---

## At a glance

<svg viewBox="0 0 1200 306" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nssz-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nssz-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nssz-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nssz-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="18" width="760" height="268" rx="14" fill="url(#nssz-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Server sizes</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">The size of each server, as you know it: what is left empty is measured or standard.</text>
  <rect x="240" y="78" width="67" height="22" rx="5" fill="url(#nssz-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="273.5" y="92.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Add row</text>
  <rect x="315" y="78" width="67" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="348.5" y="92.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Bulk edit</text>
  <rect x="390" y="78" width="112" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="446.0" y="92.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">⚡ List the servers</text>
  <rect x="240" y="112" width="720" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="129.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SERVER</text>
  <text x="354" y="129.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ROLE</text>
  <text x="494" y="129.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PROCESSORS</text>
  <text x="578" y="129.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PHYSICAL CORES</text>
  <text x="678" y="129.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MEMORY (GB)</text>
  <text x="758" y="129.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DISK (GB)</text>
  <text x="828" y="129.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NOTE</text>
  <text x="900" y="129.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CHANGED BY</text>
  <rect x="240" y="144" width="720" height="24" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="159.5" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">JDEDB01</text>
  <text x="354" y="159.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">Database server</text>
  <text x="494" y="159.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif"></text>
  <text x="578" y="159.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif"></text>
  <text x="678" y="159.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif"></text>
  <text x="758" y="159.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif"></text>
  <text x="828" y="159.5" fill="#64748b" fontSize="8.8" fontFamily="system-ui, sans-serif"></text>
  <text x="900" y="159.5" fill="#64748b" fontSize="8.8" fontFamily="system-ui, sans-serif">JSMITH</text>
  <rect x="240" y="172" width="720" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="187.5" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">JDEENT01</text>
  <text x="354" y="187.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">Enterprise server</text>
  <text x="494" y="187.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">16</text>
  <text x="578" y="187.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">8</text>
  <text x="678" y="187.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">64</text>
  <text x="758" y="187.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">300</text>
  <text x="828" y="187.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">VM, 2025</text>
  <text x="900" y="187.5" fill="#64748b" fontSize="8.8" fontFamily="system-ui, sans-serif">JSMITH</text>
  <rect x="240" y="200" width="720" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="215.5" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">JDEWEB01</text>
  <text x="354" y="215.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">Web and AIS server</text>
  <text x="494" y="215.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">8</text>
  <text x="578" y="215.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">4</text>
  <text x="678" y="215.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">32</text>
  <text x="758" y="215.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif"></text>
  <text x="828" y="215.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif"></text>
  <text x="900" y="215.5" fill="#64748b" fontSize="8.8" fontFamily="system-ui, sans-serif">JSMITH</text>
  <rect x="240" y="228" width="720" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="243.5" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">JDEDEP01</text>
  <text x="354" y="243.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">Deployment server</text>
  <text x="494" y="243.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">4</text>
  <text x="578" y="243.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">2</text>
  <text x="678" y="243.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">16</text>
  <text x="758" y="243.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">250</text>
  <text x="828" y="243.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">added by hand</text>
  <text x="900" y="243.5" fill="#64748b" fontSize="8.8" fontFamily="system-ui, sans-serif">JSMITH</text>
  <text x="240" y="272" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">An empty cell: the database's own figure for its server, else the standard configuration of the role.</text>
  <rect x="1000" y="56" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="71" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">List the servers</text>
  <text x="1010" y="84" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a line per machine found</text>
  <line x1="1000" y1="73.0" x2="502" y2="89" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nssz-arrow)"/>
  <rect x="20" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">One line per machine</text>
  <text x="30" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">its name and its role</text>
  <line x1="200" y1="167.0" x2="250" y2="157" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nssz-arrow)"/>
  <rect x="20" y="238" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="253" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Added by hand</text>
  <text x="30" y="266" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a machine the reading misses</text>
  <line x1="200" y1="255.0" x2="250" y2="249" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nssz-arrow)"/>
  <rect x="1000" y="120" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Left empty</text>
  <text x="1010" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">measured, else standard</text>
  <line x1="1000" y1="137.0" x2="550" y2="157" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nssz-arrow)"/>
  <rect x="1000" y="196" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Stated figures</text>
  <text x="1010" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">always win, field by field</text>
  <line x1="1000" y1="213.0" x2="690" y2="185" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nssz-arrow)"/>
</svg>

---

## The grid \{#grid\}

The sizes are kept per JD Edwards: with several behind the connector, the grid shows those of the [environment picked](../overview.md#environment), and two environments may each have a server of the same name.

| Column | Content |
|---|---|
| **Server** | The machine's name. It is matched with the names the [Architecture](./architecture.md) reading finds without the case, the DNS domain or a port: `JDEENT01.example.com`, `jdeent01` and `jdeent01:6017` are one machine. |
| **Role** | *Database server*, *Enterprise server*, *Web and AIS server*, *Deployment server*, *Several roles on one machine*, *Physical host of a cluster (hypervisor)* or *Other*. |
| **Environments** | The environments the machine's instances serve: *This database's environments* or *Other environments (test, development…)*. Empty: as JD Edwards' environment setup says — see [This database and the other environments](../synthesis.md#environments). |
| **Other names** | The machine's other names, separated by commas: the name the web servers and the database use when Server Manager's agent was registered under another. The [Architecture](./architecture.md#diagram) then draws, counts and sizes it once. |
| **Processors (threads, vCPU)** | What the system counts as processors. |
| **Physical cores** | The cores of the machine. |
| **Memory (GB)** | The machine's memory. |
| **Disk (GB)** | The machine's disk. |
| **Processor family** | The chip, with Oracle's core factor in its name (*Intel Xeon, AMD EPYC / Opteron, desktop and laptop chips — 0.5*, *IBM POWER6 and later — 1*…). |
| **Virtualisation** | *Physical machine*, *Hardware partition (accepted by Oracle)*, *VMware virtual machine* or *Other virtual machine*. |
| **Cluster** | The virtualisation cluster the machine belongs to. |
| **Note** | Free text — where the figures come from, for example. |
| **Changed by**, **Changed on** | Who saved the line last, and when. Read-only. |

**Add row** adds a machine by hand; the grid's usual tools — **Bulk edit**, filters, export — apply.

The **Environments** and **Other names** columns are added to the Nomajde database by the upgrade (`./liberty upgrade`, which applies the application's tables — see [Schema migrations](../../installation/upgrading.md#migrations)).

---

## List the servers \{#list\}

**List the servers** adds a line for each machine the architecture reading finds that has none yet, with its name and its role; the sizes are left for you to type. A line that exists is never changed, so the action can be run again after a new server is installed.

A machine the reading does not show — a deployment server Server Manager does not declare, typically — is added by hand with **Add row**, with its role. It then counts with the others, marked *stated only — the architecture reading does not show it* in Platform synthesis.

---

## Where each figure comes from \{#origin\}

Each figure is taken, field by field, from the first source that has it:

| Origin | Where it comes from |
|---|---|
| **stated** | The value typed in this grid. A stated value always wins. |
| **measured by the database** | For the database server only: the processors, cores and memory the database — Oracle, SQL Server or Db2 — reports of its own host. |
| **standard configuration** | Oracle's published minimum for JD Edwards EnterpriseOne 9.2 on Oracle Cloud Infrastructure (One-Click Provisioning), per role the machine carries: 2 cores and 30 GB per server; the disk by role — 50 GB for the database, 75 GB for an enterprise server, 20 GB for a web or AIS server, 30 GB more for the application server, 100 GB for Server Manager, 210 GB for a deployment server. |
| **counted from the other figure** | When only one of processors and cores is known, the other follows it — two processors per core. |

A machine that carries several roles adds up the standard of each role it carries. The **Role** column says what a machine carries when the reading does not show it; *Several roles on one machine* and *Other* keep what the reading found (a deployment server, the Server Manager console…).

The standard configuration is a floor to start from, not a sizing: the Capacity tab and the OCI target say how many machines still rest on it. The reports write only what is known: in the [platform synthesis](../synthesis.md#report-contents) and the [platform analysis](./platform-analysis.md#report) reports, a size neither stated nor measured reads *—*, and an **Oracle minimum** column compares what is known with Oracle's minimum — *Met*, *Below* (with the minimum said) or *No comparison*.

A line of role *Physical host of a cluster (hypervisor)* is not a machine of the platform: Platform synthesis and the OCI target leave it out. It is stated for the processor licences only.

---

## Edit dialog \{#edit\}

A double click on a line, or **Add row**, opens the form, in two tabs of two columns: **Size** and **Processor licences**.

<svg viewBox="0 0 1200 372" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nssd-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nssd-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nssd-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nssd-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="334" rx="14" fill="url(#nssd-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">New · Server sizes</text>
  <rect x="240" y="64" width="42" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="261.0" y="78.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Size</text>
  <rect x="288" y="64" width="112" height="22" rx="5" fill="rgba(255,255,255,0.04)" stroke="#334155" strokeWidth="1"/>
  <text x="344.0" y="78.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Processor licences</text>
  <text x="240.0" y="104" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SERVER (REQUIRED)</text>
  <rect x="240.0" y="110" width="350.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250.0" y="124.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">JDEENT01</text>
  <text x="610.0" y="104" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ROLE</text>
  <rect x="610.0" y="110" width="350.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="620.0" y="124.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Enterprise server ▾</text>
  <text x="240.0" y="148" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ENVIRONMENTS</text>
  <rect x="240.0" y="154" width="350.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250.0" y="168.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Other environments (test, development…) ▾</text>
  <text x="610.0" y="148" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">OTHER NAMES</text>
  <rect x="610.0" y="154" width="350.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="620.0" y="168.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">entjdetest, jdeent01-adm</text>
  <text x="240.0" y="192" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PROCESSORS (THREADS, VCPU)</text>
  <rect x="240.0" y="198" width="350.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250.0" y="212.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">16</text>
  <text x="610.0" y="192" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PHYSICAL CORES</text>
  <rect x="610.0" y="198" width="350.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="620.0" y="212.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">8</text>
  <text x="240.0" y="236" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MEMORY (GB)</text>
  <rect x="240.0" y="242" width="350.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250.0" y="256.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">64</text>
  <text x="610.0" y="236" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DISK (GB)</text>
  <rect x="610.0" y="242" width="350.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="620.0" y="256.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">300</text>
  <text x="240" y="280" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NOTE</text>
  <rect x="240" y="286" width="720" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="300.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">VM, 2026 inventory</text>
  <rect x="820" y="320" width="64" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="852.0" y="334.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Cancel</text>
  <rect x="892" y="320" width="68" height="22" rx="5" fill="url(#nssd-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="926.0" y="334.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save</text>
  <rect x="20" y="96" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Server</text>
  <text x="30" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">its name, matched to the reading</text>
  <line x1="200" y1="113.0" x2="240" y2="118" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nssd-arrow)"/>
  <rect x="20" y="152" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="167" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Environments</text>
  <text x="30" y="180" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">empty: as JD Edwards' setup says</text>
  <line x1="200" y1="169.0" x2="240" y2="162" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nssd-arrow)"/>
  <rect x="20" y="226" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="241" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Processors · cores</text>
  <text x="30" y="254" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">one given, the other follows</text>
  <line x1="200" y1="243.0" x2="240" y2="250" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nssd-arrow)"/>
  <rect x="1000" y="40" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="55" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Second tab</text>
  <text x="1010" y="68" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">chip, virtualisation, cluster</text>
  <line x1="1000" y1="57.0" x2="410" y2="66" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nssd-arrow)"/>
  <rect x="1000" y="152" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="167" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Other names</text>
  <text x="1010" y="180" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the machine under another name</text>
  <line x1="1000" y1="169.0" x2="960" y2="162" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nssd-arrow)"/>
  <rect x="1000" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Memory · disk</text>
  <text x="1010" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">in GB; empty = not known</text>
  <line x1="1000" y1="247.0" x2="960" y2="250" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nssd-arrow)"/>
</svg>

| Field | Notes |
|---|---|
| **Server** | Required. The name as the architecture reading shows it, or the machine's own name for a machine added by hand. |
| **Role** | From the list of roles; it decides the standard configuration of what is left empty. |
| **Environments** | Empty, *This database's environments* or *Other environments (test, development…)*. |
| **Other names** | The machine's other names, separated by commas. |
| **Processors (threads, vCPU)**, **Physical cores** | One of the two is enough: the other is counted from it. |
| **Memory (GB)**, **Disk (GB)** | Empty when not known. |
| **Note** | Optional. |

The **Processor licences** tab holds what the licence count needs:

<svg viewBox="0 0 1200 240" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nsszl-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nsszl-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nsszl-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nsszl-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="18" width="760" height="210" rx="14" fill="url(#nsszl-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Edit · Server sizes</text>
  <line x1="220" y1="60" x2="980" y2="60" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="78" fill="#64748b" fontSize="8.5" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">SIZE</text>
  <text x="286.744" y="78" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">PROCESSOR LICENCES</text>
  <line x1="286.744" y1="83" x2="389" y2="83" stroke="#4a9eff" strokeWidth="2"/>
  <text x="240.0" y="104" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PROCESSOR FAMILY</text>
  <rect x="240.0" y="109" width="352.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250.0" y="123.5" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Intel Xeon, AMD EPYC / Opteron, desktop and laptop chips — 0.5 ▾</text>
  <text x="608.0" y="104" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">VIRTUALISATION</text>
  <rect x="608.0" y="109" width="352.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="618.0" y="123.5" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">VMware virtual machine ▾</text>
  <text x="240.0" y="148" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CLUSTER</text>
  <rect x="240.0" y="153" width="352.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250.0" y="167.5" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">PROD-CLUSTER</text>
  <line x1="220" y1="186" x2="980" y2="186" stroke="#1f2937" strokeWidth="1"/>
  <rect x="900" y="194" width="60" height="22" rx="5" fill="url(#nsszl-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="930.0" y="208.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save</text>
  <rect x="828" y="194" width="64" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="860.0" y="208.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Cancel</text>
  <rect x="20" y="96" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Processor family</text>
  <text x="30" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Oracle's core factor</text>
  <line x1="200" y1="113.0" x2="240" y2="120" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nsszl-arrow)"/>
  <rect x="20" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Cluster</text>
  <text x="30" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">same name on its hosts</text>
  <line x1="200" y1="177.0" x2="240" y2="164" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nsszl-arrow)"/>
  <rect x="1000" y="96" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Virtualisation</text>
  <text x="1010" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">empty = physical machine</text>
  <line x1="1000" y1="113.0" x2="960" y2="120" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nsszl-arrow)"/>
</svg>

| Field | Notes |
|---|---|
| **Processor family** | From Oracle's *Processor Core Factor Table*; each choice names its factor. Empty is read as Intel / AMD (0.5). |
| **Virtualisation** | Empty is read as *Physical machine*. |
| **Cluster** | For a virtual machine: the cluster it runs on. For a physical host of that cluster: the same name, with the role *Physical host of a cluster (hypervisor)*. |

---

## Processor licences \{#processor-licences\}

Nomasx-1 reads these lines to count the licences of a product sold per processor — the database, Oracle Data Integrator, Oracle Analytics Server — on the machines where it runs, by Oracle's rule:

- **cores × core factor**: the physical cores of the machine (its processors when no core is stated) times the factor of its processor family; the cores are added up before the factor is applied, and the result is rounded up once;
- **a hardware partition** counts the cores given to the partition;
- **a virtual machine that is not a hardware partition** (*VMware virtual machine*, *Other virtual machine*) counts **every physical host of its cluster**, whatever the size of the virtual machine — the lines of that cluster whose role is *Physical host of a cluster (hypervisor)*. A cluster is counted once, however many machines of the product run on it;
- a cluster whose hosts are not stated cannot be counted: Nomasx-1 says so, and keeps the virtual machine's own cores as a floor.

The count is a reading of Oracle's rules, an assumption to discuss — never a certified position. See the Nomasx-1 [licence pages](../../nomasx1/licenses/odi.md#processors).

---

## Access \{#access\}

The screen shows to the roles that hold its menu entry; saving a line and **List the servers** need the entry in **Read and change** (`edit:nomajde:server_sizes`). The predefined roles **Platform operator** and **Administrator** hold them (see [Predefined roles](../overview.md#roles)).

---

## Tips & best practices \{#tips\}

- Run **List the servers** first, then type the sizes from the virtualisation console or the system: the names then match the reading.
- Write in **Note** where the figures come from (the hypervisor, an inventory, a date): a sizing is discussed on its sources.
- Add the deployment server by hand when Server Manager does not declare it: the OCI target counts one.
- An enterprise server drawn twice in the Architecture: write the name the web servers use in its **Other names**.
- State **Environments** on the machines of a test or development environment that the JD Edwards setup does not place: the synthesis then keeps them out of this database's findings.
- For the database server, leave the sizes empty if the database is Oracle, SQL Server or Db2: its own figures are taken.
- Behind a VMware cluster, state each physical host once, with its cores, its processor family, the role *Physical host of a cluster (hypervisor)* and the cluster's name: without them, the licence count is only a floor.

---

## Related

- [Platform synthesis → Capacity](../synthesis.md#capacity) — every machine with its size and the origin of each figure.
- [OCI target](./oci-target.md) — the platform proposed on Oracle Cloud Infrastructure from these sizes.
- [Architecture](./architecture.md) — the machines the reading finds.
- Nomasx-1 [licence pages](../../nomasx1/licenses/odi.md#processors) — the processor licences counted on these lines.
