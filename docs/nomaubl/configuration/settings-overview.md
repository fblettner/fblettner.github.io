---
title: Settings Overview
description: "How NomaUBL's Settings page is organised — a home of areas (Platform, Security, E-invoicing, E-reporting, Jobs & inbound, Views & UI, API, SQL and FTP connectors, Reference data, Custom data) with a search over every field, each setting as a form in stages, a company's own e-invoicing and e-reporting settings, lists of entries, the connector tests, the licence, secrets and the checks on save."
keywords: [NomaUBL, settings, configuration, search, stages, company settings, platform, security, e-invoicing, e-reporting, jobs, connectors, reference data, licence, JD Edwards, SAP, NetSuite, custom ERP]
---

# Settings Overview

The **Settings** page holds the configuration of the instance: platform, security, e-invoicing, e-reporting, jobs, connectors and reference data. Access: **Setup → Administration → Settings**. Each page of this section describes what one setting does; this page describes how the Settings page draws and edits them.

The settings apply whatever the source system — JD Edwards, SAP, NetSuite or a custom ERP. The document templates have a page of their own, [Documents](../management/documents.md); NomaUBL's accounts and roles are under **Setup → Users & security → Security** ([Users](./security/users.md), [Roles](./security/roles.md)); the jobs themselves — polls, batch jobs, digests, auto-retries, lifecycle checks — are run and scheduled from [Scheduled jobs](../sync/scheduled-jobs/overview.md).

---

## At a glance

<svg viewBox="0 0 1200 394" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nlset-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nlset-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nlset-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nlset-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="344" rx="14" fill="url(#nlset-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Settings</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">NomaUBL's settings, grouped as in NomaUBL.</text>
  <rect x="240" y="82" width="260" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="96.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">Find a setting or a field…</text>
  <rect x="910" y="82" width="50" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="935.0" y="96.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ New</text>
  <text x="240" y="122" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">PLATFORM</text>
  <text x="302.4" y="122" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">3</text>
  <rect x="240.0" y="130" width="234.66666666666666" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250.0" y="148" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Directories &amp; environment</text>
  <text x="250.0" y="164" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">folders, environment name</text>
  <rect x="482.66666666666663" y="130" width="234.66666666666666" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="492.66666666666663" y="148" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">License</text>
  <text x="492.66666666666663" y="164" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">License key of this instance</text>
  <rect x="725.3333333333333" y="130" width="234.66666666666666" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="735.3333333333333" y="148" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">NomaUBL database</text>
  <text x="735.3333333333333" y="164" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">connection, tables, initialisation</text>
  <text x="240" y="196" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">SECURITY</text>
  <text x="302.4" y="196" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">2</text>
  <rect x="240.0" y="204" width="234.66666666666666" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250.0" y="222" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Authentication</text>
  <text x="250.0" y="238" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">sign-in, local or single sign-on</text>
  <rect x="482.66666666666663" y="204" width="234.66666666666666" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="492.66666666666663" y="222" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Single sign-on (OIDC)</text>
  <text x="492.66666666666663" y="238" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">identity provider, claims</text>
  <text x="240" y="270" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">JOBS &amp; INBOUND</text>
  <text x="340.2" y="270" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">3</text>
  <rect x="240.0" y="278" width="234.66666666666666" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250.0" y="296" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">BI Publisher watermarks</text>
  <text x="250.0" y="312" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">last job per host</text>
  <rect x="482.66666666666663" y="278" width="234.66666666666666" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="492.66666666666663" y="296" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">JD Edwards print queue (BIP)</text>
  <text x="492.66666666666663" y="312" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">reports, output types</text>
  <rect x="725.3333333333333" y="278" width="234.66666666666666" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="735.3333333333333" y="296" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Watched folders</text>
  <text x="735.3333333333333" y="312" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">folders scanned, a scan now</text>
  <text x="240" y="344" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">… E-invoicing · E-reporting · Views &amp; UI · API / SQL / FTP connectors · Reference data · Custom data</text>
  <rect x="20" y="82" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="97" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Search</text>
  <text x="30" y="110" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a setting, or a field it holds</text>
  <line x1="200" y1="99.0" x2="240" y2="93" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlset-arrow)"/>
  <rect x="20" y="132" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="147" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Areas as tiles</text>
  <text x="30" y="160" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">in NomaUBL's order</text>
  <line x1="200" y1="149.0" x2="240" y2="118" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlset-arrow)"/>
  <rect x="20" y="212" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="227" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A setting picked</text>
  <text x="30" y="240" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">takes the whole page</text>
  <line x1="200" y1="229.0" x2="250" y2="222" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlset-arrow)"/>
  <rect x="1000" y="82" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="97" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">+ New</text>
  <text x="1010" y="110" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">connector, custom list, form…</text>
  <line x1="1000" y1="99.0" x2="960" y2="93" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlset-arrow)"/>
  <rect x="1000" y="212" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="227" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Accounts and roles</text>
  <text x="1010" y="240" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">in Setup → Users &amp; security</text>
  <line x1="1000" y1="229.0" x2="695.3333333333333" y2="222" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlset-arrow)"/>
  <rect x="1000" y="292" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="307" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Watched folders</text>
  <text x="1010" y="320" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">cards and four stages</text>
  <line x1="1000" y1="309.0" x2="920" y2="296" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlset-arrow)"/>
</svg>

---

## The home \{#settings-home\}

The page opens on a **home**: the areas as tiles, in this order, each listing its settings by name with one line saying what it holds (a long area is folded past six, *+ n more*). A setting picked takes the whole page.

| Area | Settings |
|---|---|
| **Platform** | The [global settings](./system/global.md) *Directories & environment*, *Processing*, *Server log*, *PDF rendering*, *Email*, *AI assistant* and *License*, then **Promotion targets** (the instances the [Promotion](../management/promotion.md#targets) page promotes to) and the databases: [NomaUBL database](./database-connectors/nomaubl.md), [JD Edwards database](./database-connectors/jdedwards.md) and any other database connector. |
| **Security** | *Authentication* (global) and [Single sign-on (OIDC)](./system/oidc.md). |
| **E-invoicing** | [E-invoicing](./system/einvoicing.md), [Document types](./system/document-types.md), [Status catalogue](./system/statuses.md), [Directory lookup](./system/edirectory.md). |
| **E-reporting** | [E-reporting](./system/ereporting.md) and the *E-reporting status catalogue*. |
| **Jobs & inbound** | *Job defaults* (global), *BI Publisher watermarks*, [JD Edwards print queue (BIP)](./system/fetch-invoices.md), [Watched folders](../management/watched-folders.md), [Integrity checks](./system/integrity-reports.md). |
| **Views & UI** | [Navigation & lists](./default-periods.md#navigation-and-lists) (global), [List views](./list-views.md) and each [entry form](./entry-forms.md) (*Entry form : name*, with the `form` badge). |
| **API connectors** | One entry per [API connector](./api-connectors.md), with the `api` badge. |
| **SQL connectors** | One entry per [SQL connector](./sql-connectors.md), with the `sql` badge. |
| **FTP connectors** | *JD Edwards file transfer* and the other [FTP connectors](./ftp-connectors.md). |
| **Reference data** | The [reference lists](./reference-lists.md) shipped with NomaUBL, with the `list` badge. |
| **Custom data** | The [custom lists](./custom-lists.md). |

**Search.** The box above the tiles — *Find a setting or a field…* — finds a setting by its name or its line, and also by **any field it holds**: its label or its key. Searching `smtp`, `retention` or `cutoff` lands on the right setting without knowing where it is kept.

**+ New** creates an API connector, a SQL connector, a custom list or an entry form — and single sign-on or the integrity checks while the instance has none.

---

## A setting's form \{#setting-forms\}

<svg viewBox="0 0 1200 488" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nlsf-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nlsf-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nlsf-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nlsf-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="18" width="760" height="444" rx="14" fill="url(#nlsf-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Settings</text>
  <rect x="900" y="32" width="60" height="22" rx="5" fill="url(#nlsf-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="930.0" y="46.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save</text>
  <rect x="826" y="32" width="66" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="859.0" y="46.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Discard</text>
  <rect x="240" y="66" width="78" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="279.0" y="80.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">← Settings</text>
  <text x="330" y="81" fill="#94a3b8" fontSize="10.5" fontFamily="system-ui, sans-serif">E-invoicing</text>
  <text x="400.68" y="81" fill="#64748b" fontSize="10.5" fontFamily="system-ui, sans-serif">›</text>
  <text x="412.68" y="81" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">E-invoicing</text>
  <rect x="905" y="66" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="932.5" y="80.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Remove</text>
  <rect x="853" y="66" width="44" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="875.0" y="80.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Copy</text>
  <text x="240" y="112" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Settings of</text>
  <rect x="311.6" y="99" width="200" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="321.6" y="113.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Every company (the default) ▾</text>
  <rect x="519.6" y="99" width="167" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="603.1" y="113.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ A company's own settings</text>
  <rect x="240" y="132" width="136" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <circle cx="255" cy="146" r="6" fill="none" stroke="#4a9eff" strokeWidth="1.3"/>
  <text x="266" y="149.5" fill="#4a9eff" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">UBL VALIDATION</text>
  <text x="250" y="164" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">%APP_HOME%/%ENV%/ubl</text>
  <text x="250" y="176" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">6 fields</text>
  <line x1="376" y1="157" x2="384" y2="157" stroke="#475569" strokeWidth="1"/>
  <rect x="384" y="132" width="136" height="50" rx="8" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1.4"/>
  <circle cx="399" cy="146" r="6" fill="none" stroke="#c084fc" strokeWidth="1.3"/>
  <text x="410" y="149.5" fill="#c084fc" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">PA CONNECTION</text>
  <text x="394" y="164" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">pa-default</text>
  <text x="394" y="176" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">11 fields</text>
  <line x1="520" y1="157" x2="528" y2="157" stroke="#475569" strokeWidth="1"/>
  <rect x="528" y="132" width="136" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <circle cx="543" cy="146" r="6" fill="none" stroke="#4ade80" strokeWidth="1.3"/>
  <text x="554" y="149.5" fill="#4ade80" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">FTP/SFTP</text>
  <text x="538" y="164" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">API – Send via REST API</text>
  <text x="538" y="176" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">9 fields</text>
  <line x1="664" y1="157" x2="672" y2="157" stroke="#475569" strokeWidth="1"/>
  <rect x="672" y="132" width="136" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <circle cx="687" cy="146" r="6" fill="none" stroke="#fb923c" strokeWidth="1.3"/>
  <text x="698" y="149.5" fill="#fb923c" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">STATUS</text>
  <text x="682" y="164" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Per invoice (GET by id)</text>
  <text x="682" y="176" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">15 fields</text>
  <line x1="808" y1="157" x2="816" y2="157" stroke="#475569" strokeWidth="1"/>
  <rect x="816" y="132" width="136" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <circle cx="831" cy="146" r="6" fill="none" stroke="#4a9eff" strokeWidth="1.3"/>
  <text x="842" y="149.5" fill="#4a9eff" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">EMAIL</text>
  <text x="826" y="164" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">no subject (fr)</text>
  <text x="826" y="176" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">4 fields</text>
  <rect x="240" y="198" width="720" height="242" rx="10" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="254" y="220" fill="#4a9eff" fontSize="9" fontWeight="700" letterSpacing="0.07em" fontFamily="system-ui, sans-serif">API CONNECTOR</text>
  <rect x="250" y="232" width="700" height="44" rx="0" fill="none" stroke="#1f2937" strokeWidth="1"/>
  <text x="262" y="249" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Connector</text>
  <text x="262" y="262" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">connector</text>
  <rect x="620" y="243" width="300" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="630" y="257.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">pa-default ▾</text>
  <rect x="250" y="276" width="700" height="54" rx="0" fill="none" stroke="#1f2937" strokeWidth="1"/>
  <text x="262" y="293" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Status (CDAR)</text>
  <text x="262" y="306" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Deposit of a status sent by NomaUBL (212 Encaissée) as a CDAR flow.</text>
  <text x="262" y="319" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">endpoint.cdar-import</text>
  <rect x="250" y="276" width="3" height="54" fill="#fb923c"/>
  <rect x="620" y="287" width="300" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="630" y="301.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">cdar-import</text>
  <text x="620" y="326" fill="#fb923c" fontSize="8" fontFamily="system-ui, sans-serif">default: cdar-import</text>
  <rect x="250" y="330" width="700" height="54" rx="0" fill="none" stroke="#1f2937" strokeWidth="1"/>
  <text x="262" y="347" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Status (CDAR) check</text>
  <text x="262" y="360" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Acknowledgement of a status flow sent: accepted or refused.</text>
  <text x="262" y="373" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">endpoint.cdar-status</text>
  <rect x="620" y="341" width="300" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="630" y="355.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">cdar-status</text>
  <rect x="250" y="384" width="700" height="44" rx="0" fill="none" stroke="#1f2937" strokeWidth="1"/>
  <text x="262" y="401" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Timeout (ms)</text>
  <text x="262" y="414" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">defaultTimeout</text>
  <rect x="620" y="395" width="300" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="630" y="409.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">30000</text>
  <text x="254" y="448" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Also stored, not in NomaUBL's editor: …</text>
  <rect x="20" y="66" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="81" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Where it is</text>
  <text x="30" y="94" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">back to the home, copy, remove</text>
  <line x1="200" y1="83.0" x2="240" y2="77" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlsf-arrow)"/>
  <rect x="20" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Settings of</text>
  <text x="30" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the default, or one company</text>
  <line x1="200" y1="117.0" x2="311.6" y2="110" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlsf-arrow)"/>
  <rect x="20" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Stages</text>
  <text x="30" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">one per tab, what each holds</text>
  <line x1="200" y1="157.0" x2="240" y2="157" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlsf-arrow)"/>
  <rect x="20" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Field on its own row</text>
  <text x="30" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">label, hint, key</text>
  <line x1="200" y1="307.0" x2="262" y2="300" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlsf-arrow)"/>
  <rect x="1000" y="32" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="47" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Save / Discard</text>
  <text x="1010" y="60" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">only what changed is written</text>
  <line x1="1000" y1="49.0" x2="950" y2="43" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlsf-arrow)"/>
  <rect x="1000" y="132" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="147" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A company's own settings</text>
  <text x="1010" y="160" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">replace the default whole</text>
  <line x1="1000" y1="149.0" x2="686.6" y2="110" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlsf-arrow)"/>
  <rect x="1000" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Changed, not saved</text>
  <text x="1010" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">marked, its default under it</text>
  <line x1="1000" y1="307.0" x2="950" y2="300" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlsf-arrow)"/>
  <rect x="1000" y="420" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="435" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Keys without a field</text>
  <text x="1010" y="448" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">named under the form</text>
  <line x1="1000" y1="437.0" x2="520" y2="444" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlsf-arrow)"/>
</svg>

A setting picked fills the page. The bar above it says where it is (*area › setting*), with **← Settings** back to the home, **Copy** and **Remove**. **Save** and **Discard** sit in the page header.

- **Copy** duplicates what the installation made itself — a connector, a custom list, an entry form — under a new name; **Remove** deletes it after a confirmation. NomaUBL's own settings are neither copied nor removed.
- **Save** writes only what changed and says how many values were saved; **Discard** drops the changes. Leaving a setting with unsaved changes asks first.
- A setting without a form is shown read only, grouped as NomaUBL holds it, secrets hidden.

### Stages and fields \{#section-cards\}

A setting with several tabs shows them as **stages** across the top — [E-invoicing](./system/einvoicing.md), [E-reporting](./system/ereporting.md), [Directory lookup](./system/edirectory.md), the connectors, the [NomaUBL database](./database-connectors/nomaubl.md) and the [JD Edwards database](./database-connectors/jdedwards.md). Each stage gives its name, its state — the first value set among its fields, or *no …* when nothing is set — and its number of fields; a click shows its fields below. The values are the same whichever stage is open, and **Save** saves the whole setting. A setting with a single tab shows its fields directly.

Each group of fields is a section; each field sits on its own row — label, help line and key on the left, control on the right:

- a choice is a list: fixed options, or the roles, connectors or PDF templates read from the instance;
- a field appears only under the condition that makes it useful; a group says how many fields of another mode it hides (*n field(s) of another mode, hidden: they apply once that mode is picked*);
- the placeholders a field accepts are put where the cursor is with **Insert…**; a query's SQL and a request's JSON body are edited in a code editor;
- a field changed since the last save is marked, its default said under it (*default: …*);
- the keys a setting stores without a field are named on one line under the form (*Also stored, not in NomaUBL's editor: …*).

The field labels, help lines and stage names are those of NomaUBL's settings reference, in English whatever the interface language.

### Stages that act \{#extra-stages\}

| Setting | Stage | What it does |
|---|---|---|
| **NomaUBL database** | **Columns** | The column names by table, found by a few letters; a name typed only where the database names it differently — see [NomaUBL Database](./database-connectors/nomaubl.md). |
| | **List Views** | The [list views](./list-views.md). |
| | **Initialize** | **Initialize the database** creates the missing tables, the first administrator and the roles, after a confirmation, its log shown. |
| | **Tables** | **Check the schema** compares the database with the tables NomaUBL ships; nothing is changed. |
| An **API connector** | **Test** | Try the sign-in, then run an endpoint with values for its parameters: status, address called, values read, the answer — see [API Connectors](./api-connectors.md#test). |
| A **SQL connector** | **Test** | Run a query and see its rows — see [SQL Connectors](./sql-connectors.md). |

A test runs the connector **as saved**: save or discard the changes first.

---

## A company's own settings \{#company-settings\}

*E-invoicing* and *E-reporting* open on the default — **Settings of** *Every company (the default)* — and offer each company that has settings of its own.

- **+ A company's own settings** asks the **Company code** and creates them as a copy of the default, without its account: the platform credentials of *E-invoicing*, the company list of *E-reporting* start blank. The other secrets are taken from the default.
- For that company, its own settings **replace the default whole**: nothing is taken from the default key by key, and a later change to the default does not reach it.
- **Remove this company's settings** puts the company back on the default.

---

## Lists of entries \{#lists-of-entries\}

The endpoints of an API connector, the queries of a SQL connector and the [integrity checks](./system/integrity-reports.md) are edited as **lists**: one line per entry (its name, its description), unfolded to its fields grouped as the setting groups them, each shown only where it applies (a check's target only when it compares two sides, its tolerance only for a mismatch). Parameters and response mappings are small tables; an integrity check can start from one of NomaUBL's known comparisons (**Add from a starting point…**). The list is written with the form's **Save**.

Other settings are grids, one entry added, changed or removed at a time through its form:

| Setting | What the grid edits |
|---|---|
| **Document types** | NomaUBL's seven codes — see [Document Types](./system/document-types.md). |
| **Status catalogue**, **E-reporting status catalogue** | One line per status — see [Statuses](./system/statuses.md). |
| **BI Publisher watermarks**, **JD Edwards print queue (BIP)** | The last job per JD Edwards host; the reports taken and their output types — see [Fetch Invoices](./system/fetch-invoices.md). |
| **Watched folders** | The folders scanned — see [Watched Folders](../management/watched-folders.md). |
| **Promotion targets** | The instances to promote to — see [Promotion](../management/promotion.md#targets). |
| A **reference list**, a **custom list** | Its codes — see [Reference Lists](./reference-lists.md) and [Custom Lists](./custom-lists.md). |

A change made in a grid starts from the entry as it stands: the fields not changed keep their value.

---

## Licence \{#licence\}

**Platform → License** holds the **License Key**. Under it, a line says what the saved key gives: customer, plan, expiry and days left, accounts allowed (*Saved key: … · expires on … (n days left) · unlimited accounts*). Without a valid key, the Navigation, Synchronisation and UBL menus are disabled. The key can be taken from NomaLMS — see [Licences](../../liberty/nomahub/licences.md).

---

## Passwords and keys \{#secrets\}

Passwords, tokens, API keys, client secrets and the licence key never leave the server: a stored value is shown as a password box saying *set — leave blank to keep it*.

- **To change one**, type the new value, then save.
- **To keep it**, leave the box blank.
- **To clear it**, click **Empty it** (*emptied at the next save*), then save; **Keep it** cancels.
- **Copy** takes the credentials of the setting it starts from; a company's own settings start without the account (see [above](#company-settings)).

---

## Checks on save \{#save-checks\}

A save is checked by the server, whatever the screen it comes from. A refused save changes nothing and lists its problems in a banner above the form.

**Who may save.** Changing settings takes the *Settings access* feature of the NomaUBL role, or the page that edits that kind of settings — documents from *Documents* or *Process Document*, PDF templates from *PDF Templates*, and so on (the full list is in [Roles](./security/roles.md#server-checks)). Without either, the save is refused: *Your role cannot change '…' (Settings access needed).*

**What is refused.** A value the save changes is refused, with the reason, when it would break processing or be silently ignored later:

| Check | Settings concerned |
|---|---|
| Regular expression that does not compile | The PDF reading rules of a document (page match, invoice key, table start / end / skip, VAT table, extraction fields written `Name\|expression`) and the invoice number pattern. |
| JSON that does not parse | Processing and value rules of a document, PDF templates, entry forms, list views, batch job parameters. |
| Time that is not `HH:mm`, number that is not a number | A batch job's daily time and the *Quiet window* of the polls; a batch job's interval (minutes); a watched folder's overlap (hours). |
| Invalid file pattern | The file pattern of a watched folder. |
| Name missing or used twice | An API connector endpoint, an action binding, a custom action. |
| Unknown template | A default PDF template that does not exist. |
| Invalid name | A new setting's name: letters, digits, dot, dash and underscore, 80 characters at most, starting with a letter or a digit. |

Only the values a save changes are checked: a value stored earlier never blocks the save of another setting.

Every save is recorded in [File versions](../management/file-versions.md), and the connectors, lists and settings — except the global settings and single sign-on — can be carried to another environment with [Promotion](../management/promotion.md).

---

## Access

The Settings page is given by the *E-invoicing administrator* role — see [Roles](./security/roles.md#predefined-roles). A role given the page in read only opens the settings, tries a connector's sign-in and checks the database schema, but saves nothing.

---

## Tips & best practices

- **Search rather than browse.** The home's search finds a field inside a setting (`smtp`, `cutoff`), not only a setting's name.
- **Test a connector as saved.** Save, then run its *Test* stage: it calls the connector exactly as NomaUBL will.
- **Check the schema after an upgrade.** *Check the schema* compares the database with the tables NomaUBL ships and changes nothing.
- **Keep company settings for real differences.** A company's own settings replace the default whole: a later change to the default does not reach it.
- **Name custom connectors and lists clearly.** Their name is the label of their tile on the home.
