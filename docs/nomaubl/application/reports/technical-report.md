---
title: Technical report
description: "The NomaUBL technical report — the developer documentation of the release generated from the code scans bundled at build: architecture, data model, flows, configuration reference, status model, impact matrix, API reference, command line, build and packaging, as PDF or Markdown, in French or English."
keywords: [NomaUBL, technical report, developer documentation, data model, flows, configuration reference, status model, impact matrix, API reference, command line, build, packaging, PDF, Markdown, -techreport, JD Edwards, SAP, NetSuite, custom ERP]
---

# Technical report

The **Technical report** writes the **developer documentation of the release**: how NomaUBL is built, what each table and configuration key is for, which flows touch them, what the API offers. It is generated from the code scans bundled in the application at build — the same sources as the [Developer reference](../../references/developer.md) — so it is **identical on every instance of a release**, whatever the source system (JD Edwards, SAP, NetSuite or a custom ERP).

Access: **Reports → Technical report**. It complements the two other reports: the [implementation report](./implementation-report.md) describes how *this* instance is configured, the [audit report](./audit-report.md) what happened over a period.

---

## At a glance

<svg viewBox="0 0 1200 450" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="rpt-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="rpt-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="rpt-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="rpt-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="400" rx="14" fill="url(#rpt-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <rect x="240" y="80" width="720" height="118" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Technical report</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">The release described: architecture, data, flows, configuration, statuses, API, command line, build.</text>
  <text x="252" y="100" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">SETTINGS</text>
  <rect x="842" y="88" width="106" height="22" rx="5" fill="url(#rpt-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="895.0" y="102.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Make the report</text>
  <line x1="240" y1="112" x2="960" y2="112" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="132" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DATE ON THE COVER</text>
  <rect x="252" y="138" width="150" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="262" y="152.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">Empty: today</text>
  <text x="430" y="132" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LANGUAGE</text>
  <rect x="430" y="137" width="123" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="462.0" y="152.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Français</text>
  <rect x="495" y="138" width="57" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="523.5" y="152.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">English</text>
  <text x="573" y="132" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FORMAT</text>
  <rect x="573" y="137" width="103" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="574" y="138" width="37" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="592.5" y="152.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">PDF</text>
  <line x1="612" y1="142" x2="612" y2="156" stroke="#334155" strokeWidth="1"/>
  <text x="644.0" y="152.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Markdown</text>
  <rect x="252" y="175" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="269" y="184" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Detail every API operation (description, parameters)</text>
  <rect x="620" y="175" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="637" y="184" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Include the code snippets (long)</text>
  <text x="240" y="220" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">SECTIONS</text>
  <text x="240" y="238" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">11 of 11 ticked   All   None</text>
  <rect x="240.0" y="248" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="250.0" y="256" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M252.5,261.5 L254.8,263.8 L258.8,259" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="267.0" y="265" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Scope</text>
  <text x="267.0" y="280" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Release, build date, sources</text>
  <rect x="482.7" y="248" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="492.66666666666663" y="256" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M495.16666666666663,261.5 L497.46666666666664,263.8 L501.46666666666664,259" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="509.66666666666663" y="265" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Architecture</text>
  <text x="509.66666666666663" y="280" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Components, runtime, security</text>
  <rect x="725.3" y="248" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="735.3333333333333" y="256" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M737.8333333333333,261.5 L740.1333333333332,263.8 L744.1333333333332,259" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="752.3333333333333" y="265" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Data model</text>
  <text x="752.3333333333333" y="280" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Tables and columns</text>
  <rect x="240.0" y="296" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="250.0" y="304" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M252.5,309.5 L254.8,311.8 L258.8,307" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="267.0" y="313" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Flows</text>
  <text x="267.0" y="328" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Processing flows, call sites</text>
  <rect x="482.7" y="296" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="492.66666666666663" y="304" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M495.16666666666663,309.5 L497.46666666666664,311.8 L501.46666666666664,307" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="509.66666666666663" y="313" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Configuration reference</text>
  <text x="509.66666666666663" y="328" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Every key, who reads it</text>
  <rect x="725.3" y="296" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="735.3333333333333" y="304" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M737.8333333333333,309.5 L740.1333333333332,311.8 L744.1333333333332,307" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="752.3333333333333" y="313" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Status model</text>
  <text x="752.3333333333333" y="328" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Invoice and e-reporting statuses</text>
  <rect x="240.0" y="344" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="250.0" y="352" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M252.5,357.5 L254.8,359.8 L258.8,355" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="267.0" y="361" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Impact matrix</text>
  <text x="267.0" y="376" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Impact per flow</text>
  <rect x="482.7" y="344" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="492.66666666666663" y="352" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M495.16666666666663,357.5 L497.46666666666664,359.8 L501.46666666666664,355" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="509.66666666666663" y="361" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">API reference</text>
  <text x="509.66666666666663" y="376" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Every endpoint with its access</text>
  <rect x="725.3" y="344" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="735.3333333333333" y="352" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M737.8333333333333,357.5 L740.1333333333332,359.8 L744.1333333333332,355" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="752.3333333333333" y="361" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Command line</text>
  <text x="752.3333333333333" y="376" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Modes and built-in help</text>
  <text x="240" y="404" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">… and 2 more</text>
  <rect x="20" y="90" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="105" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Settings</text>
  <text x="30" y="118" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">what the report covers</text>
  <line x1="200" y1="107.0" x2="240" y2="100" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rpt-arrow)"/>
  <rect x="20" y="166" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="181" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Language and format</text>
  <text x="30" y="194" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">PDF, or Markdown read here</text>
  <line x1="200" y1="183.0" x2="430" y2="149" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rpt-arrow)"/>
  <rect x="20" y="260" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="275" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Sections as cards</text>
  <text x="30" y="288" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">All / None, a line on each</text>
  <line x1="200" y1="277.0" x2="240" y2="280" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rpt-arrow)"/>
  <rect x="1000" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Make the report</text>
  <text x="1010" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">made at once</text>
  <line x1="1000" y1="97.0" x2="948" y2="99" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rpt-arrow)"/>
  <rect x="1000" y="174" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="189" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Option</text>
  <text x="1010" y="202" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">shown when its section is ticked</text>
  <line x1="1000" y1="191.0" x2="948" y2="180" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rpt-arrow)"/>
</svg>

---

## Controls

| Control | Description |
|---|---|
| **Language** | **Français** or **English**; defaults to the interface language. |
| **Date on the cover** | Free text printed on the cover; blank = today's date. |
| **Format** | **PDF** *(default)* or **Markdown**. |
| **Sections** | The eleven sections as cards, each with a line on what it holds, all ticked by default; the header gives the count and the **All** / **None** links. |
| **Detail every API operation (description, parameters)** | Shown when *API reference* is ticked. Off by default: the reference then lists the operations with their access only. |
| **Include the code snippets in the appendix (long)** | Shown when *Appendix: code references* is ticked. Off by default. |
| **Make the report** | Makes the file at once and downloads it (`nomaubl-technical-<date>-<time>.pdf` or `.md`). A copy is kept in the environment's `reports` folder. |

---

## Sections

| Section (id) | Content |
|---|---|
| **Scope** (`scope`) | The NomaUBL release, its build date, the code scan behind the document, the generation date and author, and the environment whose table names are resolved. |
| **Architecture** (`architecture`) | Components (interface, server, platform clients, reports), runtime (one folder and one server per environment), the **dashboards and analyses** layer (`/api/dashboard/synthese`, `overview`, `tech`, `statistics`, the Explorer), the **shared interface** (value lists, the period picker and its `/api/ui/period-defaults`, the status stages) and security (authentication, sessions). |
| **Data model** (`data`) | Every table with its columns, the configuration keys, flows and call sites that use them, and the name resolved in this instance when it differs. |
| **Flows** (`flows`) | The flow documents — process a file, import poll, status poll, e-reporting, watched folders, reprocess — each completed with the tables, statuses and keys its code touches. |
| **Configuration reference** (`configuration`) | Every key with its settings field, where it is edited, the flows that read it, its call sites and its state, with a summary of the gaps. |
| **Status model** (`statuses`) | Invoice and e-reporting statuses: tags, codes, labels, groups and the flows that set them. |
| **Impact matrix** (`impact`) | Per flow, the most referenced columns and keys. |
| **API reference** (`api`) | The operations of the API with the access each requires; with the option, their description and parameters. |
| **Command line** (`cli`) | The switches, from the built-in help. |
| **Build and packaging** (`build`) | The build steps, the generated artefacts and the layout of the jar. |
| **Appendix: code references** (`appendix`) | The code references behind the sections; with the option, the snippets. |

---

## Command line and API

```bash
java -jar nomaubl.jar -techreport /opt/nomaubl/demo/config/config.json [--lang fr|en] [--format md|pdf] [--out <file>] [--date <label>] [--sections a,b,...] [--api-detail] [--snippets]
```

Defaults: every section, Markdown, French, output `nomaubl-technical-<lang>.md` in the current folder (the command line keeps no copy in `reports`). See [Command line](../../management/command-line.md#techreport).

The API route is `GET /api/reports/technical` with the parameters `lang`, `format`, `date`, `sections`, `apiDetail` and `snippets`.

---

## Access

The technical report belongs to the e-invoicing administrator role. See [Roles](../../configuration/security/roles.md).

---

## Tips & best practices

- **Generate it at each upgrade** and keep it with the release notes: it is the developer view of what changed.
- **Hand it to an integrator** with the [implementation report](./implementation-report.md) of the instance: the first explains the product, the second its configuration.
- **Tick only the sections needed** for a focused document — the data model and the configuration reference for a database or settings question, the API reference for an integration.
