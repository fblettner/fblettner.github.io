---
title: Implementation report
description: "Generate the technical and functional documentation of a NomaUBL instance from its configuration and database — context, architecture, built-in rules, documents, UBL transform and mappings, platform settings, operations, security and reference data — as a PDF or Markdown file, in French or English, with secrets masked."
keywords: [NomaUBL, implementation report, documentation, technical documentation, functional documentation, PDF, Markdown, configuration, UBL mapping, BT, pre-transform, XSL, audit trail, JD Edwards, SAP, NetSuite, custom ERP]
---

# Implementation report

The **Implementation report** writes the documentation of the instance you are signed in to: what is configured, how each document is turned into UBL, which rules apply, who can do what. Everything is read from the configuration files and the database at the time of generation, so the report always describes the instance as it runs — whatever the source system (JD Edwards, SAP, NetSuite or a custom ERP).

Typical uses: the hand-over file of a project, the description an auditor or a tax adviser asks for, the snapshot taken before an upgrade, the reference a support team keeps next to the production instance.

Access: **Reports → Implementation report**.

---

## At a glance

<svg viewBox="0 0 1200 450" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="rpi-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="rpi-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="rpi-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="rpi-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="400" rx="14" fill="url(#rpi-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <rect x="240" y="80" width="720" height="118" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Implementation report</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">The instance described from its configuration and its database, for its documentation. Secrets are masked.</text>
  <text x="252" y="100" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">SETTINGS</text>
  <rect x="842" y="88" width="106" height="22" rx="5" fill="url(#rpi-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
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
  <text x="269" y="184" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Show the technical keys next to the settings</text>
  <text x="240" y="220" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">SECTIONS</text>
  <text x="240" y="238" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">9 of 11 ticked   All   None</text>
  <rect x="240.0" y="248" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="250.0" y="256" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M252.5,261.5 L254.8,263.8 L258.8,259" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="267.0" y="265" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Context</text>
  <text x="267.0" y="280" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">The instance, its environment, connections</text>
  <rect x="482.7" y="248" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="492.66666666666663" y="256" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M495.16666666666663,261.5 L497.46666666666664,263.8 L501.46666666666664,259" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="509.66666666666663" y="265" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Architecture</text>
  <text x="509.66666666666663" y="280" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Components and the processing chain</text>
  <rect x="725.3" y="248" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="735.3333333333333" y="256" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M737.8333333333333,261.5 L740.1333333333332,263.8 L744.1333333333332,259" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="752.3333333333333" y="265" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">How it works and built-in rules</text>
  <text x="752.3333333333333" y="280" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Pages, lifecycle, edit and resend rules</text>
  <rect x="240.0" y="296" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="250.0" y="304" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M252.5,309.5 L254.8,311.8 L258.8,307" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="267.0" y="313" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Documents</text>
  <text x="267.0" y="328" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Source, files, options, rules, PDF template</text>
  <rect x="482.7" y="296" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="492.66666666666663" y="304" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M495.16666666666663,309.5 L497.46666666666664,311.8 L501.46666666666664,307" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="509.66666666666663" y="313" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">UBL transform and rules</text>
  <text x="509.66666666666663" y="328" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Defaults, companies, mappings, packs</text>
  <rect x="725.3" y="296" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="735.3333333333333" y="304" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M737.8333333333333,309.5 L740.1333333333332,311.8 L744.1333333333332,307" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="752.3333333333333" y="313" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Platform settings</text>
  <text x="752.3333333333333" y="328" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Document types, connection, Explorer</text>
  <rect x="240.0" y="344" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="250.0" y="352" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M252.5,357.5 L254.8,359.8 L258.8,355" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="267.0" y="361" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Operations</text>
  <text x="267.0" y="376" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Jobs, folders, notifications, actions</text>
  <rect x="482.7" y="344" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="492.66666666666663" y="352" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M495.16666666666663,357.5 L497.46666666666664,359.8 L501.46666666666664,355" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="509.66666666666663" y="361" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Security</text>
  <text x="509.66666666666663" y="376" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Roles and users</text>
  <rect x="725.3" y="344" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="735.3333333333333" y="352" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M737.8333333333333,357.5 L740.1333333333332,359.8 L744.1333333333332,355" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="752.3333333333333" y="361" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Reference data</text>
  <text x="752.3333333333333" y="376" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Statuses, reference lists and tables</text>
  <text x="240" y="404" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">… and 2 more</text>
  <rect x="20" y="90" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="105" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Settings</text>
  <text x="30" y="118" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">what the report covers</text>
  <line x1="200" y1="107.0" x2="240" y2="100" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rpi-arrow)"/>
  <rect x="20" y="166" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="181" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Language and format</text>
  <text x="30" y="194" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">PDF, or Markdown read here</text>
  <line x1="200" y1="183.0" x2="430" y2="149" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rpi-arrow)"/>
  <rect x="20" y="260" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="275" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Sections as cards</text>
  <text x="30" y="288" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">All / None, a line on each</text>
  <line x1="200" y1="277.0" x2="240" y2="280" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rpi-arrow)"/>
  <rect x="1000" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Make the report</text>
  <text x="1010" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">made at once</text>
  <line x1="1000" y1="97.0" x2="948" y2="99" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rpi-arrow)"/>
  <rect x="1000" y="174" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="189" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Option</text>
  <text x="1010" y="202" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">keys next to the settings</text>
  <line x1="1000" y1="191.0" x2="948" y2="180" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rpi-arrow)"/>
</svg>

| Control | Description |
|---|---|
| **Language** | **Français** or **English**. Defaults to the language of the interface. Labels of settings, statuses and lists follow the language. |
| **Date on the cover** | Free text printed on the cover (e.g. *Go-live V2*). Blank = today's date. |
| **Show the technical keys next to the settings** | Adds the configuration key after each label (`Allow reprocess · allowReprocess`). Useful for a technical reader; off by default. |
| **Format** | **PDF** *(default)* or **Markdown**. |
| **Sections** | One card per section with a line on what it holds; the first nine are ticked by default, the two appendices are optional because of their length. The header gives the count and the **All** / **None** links. |
| **Make the report** | Makes the file at once and downloads it — *Download again* keeps it at hand; a Markdown report is also shown in the page. A copy is kept in the environment's `reports` folder (`<appHome>/<env>/reports/nomaubl-implementation-<date>-<time>.pdf` or `.md`). |

---

## What the report contains

### The instance and how it works \{#contents-instance\}

| Section | Content |
|---|---|
| **Context** | Environment, release and standard version (XP Z12-014), generation date, application home, database type and schema, companies, number of documents, author, and whether the instance is a demo instance. |
| **Architecture** | The flows enabled on the instance and their trigger: sending to the PA, import poll, status poll, received invoices, e-reporting, directory check, scheduled batch jobs, watched folders, JDE print queue reports, connectors per type, authentication. A flow shown as *off* is configured without a trigger and can still be run on demand. Then the processing chain: sources, transform, validation, archive tables, directions. |
| **How it works and built-in rules** | The functional guide: what every page is for (in menu order — Billing overview, Operations, IT dashboard, Statistics, … Explorer, Schematrons), the invoice lifecycle, the protection of deposited invoices, the rules of edit / fix buyer / resend / validate / set status / e-mail with the permission each one requires, the two reprocess modes, the status poll with the integrity and ordering checks, the review flag and notifications, a quick reference of the platform statuses (AFNOR XP Z12-014) and of the internal `99xx` stages, then **Dashboards, lists and exports**: sales or purchases, the comparison period, the five stages, *Exclude reviewed errors*, *Yesterday*, exports with labels, list views, and the table of the instance's [default periods](../../configuration/default-periods.md) (every view and per view, with their key). |

### Configuration, security and appendices \{#contents-configuration\}

| Section | Content |
|---|---|
| **Documents** | One table of every document (source, direction, processing type, PDF template), the path variables with their value on this instance, then one subsection per document: folders, XSL and RTF files, UBL sheet, reprocess options, links to its pre-transform and UBL sheet, index fields and other settings. Then the PDF templates: documents that use each one, layout, logo, colours, sections and their options. |
| **UBL transform and rules** | Shared defaults (currency, specification identifier, schemes, defaults per BT), issuing companies, mapping tables and rules (transaction type, VAT category, exemption, payment means, unit of measure…), validation packs with their version and rule counts, house rules, coverage per document, then one subsection per pre-transform (renames, custom rules, drops) and per UBL sheet: profile, redefined mappings, and the full **source field → BT → UBL path** mapping. |
| **Platform settings** | E-invoicing settings (default and per company), e-reporting, directory, document types with their send and validation flags. |
| **Operations** | Scheduled jobs with their trigger, watched folders, notification rules with the actions they trigger, invoice actions, integrity checks, connectors with their host and authentication type, then the [Explorer](../explorer.md) analyses and dashboards saved on the instance. |
| **Security** | Authentication mode and session timeout, roles (pages, actions, companies, features, users), users with role, state and pending password change. |
| **Reference data** | The status catalogue (labels, PA codes, groups), every reference and custom list with its entries, the configured table names. |
| **Appendix: configuration keys** | Every property of every system template, secrets masked. |
| **Appendix: API reference** | The API document of the instance, operation by operation. |

:::info[Secrets are never printed]
Passwords, tokens, client secrets, API keys, URLs of connectors and instance keys appear as `••••••`. The report can be handed to a third party without editing; check only that the business content (customer e-mails in notification rules, user names) may be shared.
:::

---

## PDF layout

The PDF follows the document conventions of the product: a cover with the environment, date, author and version; a clickable table of contents and a PDF outline; a running header and a page *x / y* footer; reading notes in shaded boxes; path variables (`APP_HOME`, `ENV`, `PROCESS_HOME`, `TEMPLATE`, `FILE_NAME`) shown as chips inside paths; *see § 5.10* links between a document and its UBL sheet. The Markdown file carries the same content for a wiki or a Git repository.

---

## Command line

The same report is available without the interface, for a scheduled snapshot or a pipeline:

```bash
java -jar nomaubl.jar -report <configFile> [--lang fr|en] [--format md|pdf] [--out <file>] \
     [--date <label>] [--keys] [--sections context,architecture,...]
```

Defaults: the first nine sections, Markdown, French. See [Command line](../../management/command-line.md#report).

---

## Access

The implementation report belongs to the e-invoicing administrator role. See [Roles](../../configuration/security/roles.md).

---

## Tips & best practices

- **Generate it after each go-live and each upgrade.** The copy kept in the `reports` folder becomes the dated history of the configuration, next to [File versions](../../management/file-versions.md).
- **Keep the technical keys off for a business reader.** Labels are enough for a project team; turn the keys on for the people who edit configuration files or read the API.
- **Add the appendices for an audit file only.** The configuration-keys and API appendices make the PDF several times longer.
