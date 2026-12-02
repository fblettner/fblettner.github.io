---
title: NomaUBL in Liberty
description: "The NomaUBL application of Liberty: what it is, what Liberty adds to NomaUBL (dashboards, an invoice window, roles, per-user inbox, nomaflow jobs, Data Explorer beside JD Edwards), the NomaUBL release it needs, and the map from each Liberty menu entry to the NomaUBL page that documents the function."
keywords: [NomaUBL, Liberty, Liberty Next, e-invoicing, facturation électronique, NomaUBL application, menu map, dashboards, Data Explorer, nomaflow, JD Edwards, SAP, NetSuite, custom ERP]
---

# NomaUBL in Liberty

**NomaUBL** also runs as an application of **Liberty**: the same e-invoicing, opened from the Liberty application switcher (group *E-invoicing*), next to the other applications of the installation. Liberty draws the screens; **NomaUBL keeps its API, its data, its settings and its processing logic**. Every invoice read, every resend, every setting saved goes through NomaUBL's own API, so what NomaUBL does — validation, platform exchanges, numbering, notifications — is exactly what it does on its own screens, whatever the source system (JD Edwards, SAP, NetSuite or a custom ERP).

This section describes **only what Liberty adds or does differently**. For the functions themselves, each page links to the NomaUBL page that documents them.

---

## At a glance

<svg viewBox="0 0 1200 410" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nlo-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nlo-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nlo-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nlo-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="372" rx="14" fill="url(#nlo-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">NomaUBL in Liberty</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Liberty draws the screens; NomaUBL keeps the data, the settings and the processing.</text>
  <rect x="240" y="84" width="170" height="30" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="325.0" y="103.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Daily</text>
  <rect x="240" y="122" width="170" height="30" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="325.0" y="141.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Sync</text>
  <rect x="240" y="160" width="170" height="30" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="325.0" y="179.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Processing</text>
  <rect x="240" y="198" width="170" height="30" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="325.0" y="217.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">IT</text>
  <rect x="240" y="236" width="170" height="30" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="325.0" y="255.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Reports</text>
  <rect x="240" y="274" width="170" height="30" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="325.0" y="293.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Documentation</text>
  <rect x="240" y="312" width="170" height="30" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="325.0" y="331.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Setup</text>
  <rect x="480" y="140" width="190" height="52" rx="8" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="575.0" y="163.0" fill="#4a9eff" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">nomaubl connector</text>
  <text x="575.0" y="178.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">its account · names the user</text>
  <rect x="480" y="262" width="190" height="52" rx="8" fill="rgba(168,85,247,0.10)" stroke="rgba(168,85,247,0.50)" strokeWidth="1.2"/>
  <text x="575.0" y="285.0" fill="#c084fc" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">pool nomaubl_db</text>
  <text x="575.0" y="300.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">read only · Data Explorer</text>
  <rect x="740" y="104" width="220" height="46" rx="8" fill="rgba(50,215,75,0.10)" stroke="rgba(50,215,75,0.50)" strokeWidth="1.2"/>
  <text x="850.0" y="124.0" fill="#4ade80" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">NomaUBL · prod</text>
  <text x="850.0" y="139.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">API · settings · processing</text>
  <rect x="740" y="164" width="220" height="46" rx="8" fill="rgba(50,215,75,0.10)" stroke="rgba(50,215,75,0.50)" strokeWidth="1.2"/>
  <text x="850.0" y="184.0" fill="#4ade80" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">NomaUBL · test</text>
  <text x="850.0" y="199.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">one server pool each</text>
  <rect x="740" y="262" width="220" height="52" rx="8" fill="rgba(255,159,10,0.10)" stroke="rgba(255,159,10,0.50)" strokeWidth="1.2"/>
  <text x="850.0" y="285.0" fill="#fb923c" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">NomaUBL's tables</text>
  <text x="850.0" y="300.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">+ JD Edwards F0101 · F03B11 · F0411</text>
  <line x1="410" y1="175" x2="478" y2="166" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nlo-flow)"/>
  <line x1="410" y1="99" x2="478" y2="160" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nlo-flow)"/>
  <line x1="410" y1="99" x2="478" y2="284" stroke="#64748b" strokeWidth="1.4" strokeDasharray="4 3" markerEnd="url(#nlo-flow)"/>
  <line x1="670" y1="160" x2="738" y2="128" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nlo-flow)"/>
  <line x1="670" y1="172" x2="738" y2="186" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nlo-flow)"/>
  <line x1="670" y1="288" x2="738" y2="288" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nlo-flow)"/>
  <line x1="240" y1="344" x2="960" y2="344" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="368" fill="#94a3b8" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Liberty adds</text>
  <rect x="320" y="357" width="41" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="340.5" y="369.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">roles</text>
  <rect x="367" y="357" width="84" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="409.0" y="369.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">inbox per user</text>
  <rect x="457" y="357" width="79" height="18" rx="9.0" fill="rgba(168,85,247,0.18)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="496.5" y="369.2" fill="#c084fc" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">nomaflow jobs</text>
  <rect x="542" y="357" width="79" height="18" rx="9.0" fill="rgba(168,85,247,0.18)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="581.5" y="369.2" fill="#c084fc" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Data Explorer</text>
  <rect x="627" y="357" width="60" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="657.0" y="369.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">assistant</text>
  <rect x="693" y="357" width="103" height="18" rx="9.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="744.5" y="369.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">environment picker</text>
  <rect x="20" y="84" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="99" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The application's menu</text>
  <text x="30" y="112" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">seven groups, as NomaUBL</text>
  <line x1="200" y1="101.0" x2="240" y2="99" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlo-arrow)"/>
  <rect x="20" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Liberty adds</text>
  <text x="30" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">around NomaUBL</text>
  <line x1="200" y1="317.0" x2="240" y2="362" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlo-arrow)"/>
  <rect x="1000" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Settings in NomaUBL</text>
  <text x="1010" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">edited from Liberty</text>
  <line x1="1000" y1="97.0" x2="962" y2="120" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlo-arrow)"/>
  <rect x="1000" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Every call</text>
  <text x="1010" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">through NomaUBL's API</text>
  <line x1="1000" y1="157.0" x2="672" y2="157" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlo-arrow)"/>
  <rect x="1000" y="196" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">One environment picked</text>
  <text x="1010" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">by each user</text>
  <line x1="1000" y1="213.0" x2="962" y2="192" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlo-arrow)"/>
  <rect x="1000" y="280" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="295" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Data Explorer</text>
  <text x="1010" y="308" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">reads the tables in place</text>
  <line x1="1000" y1="297.0" x2="962" y2="290" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlo-arrow)"/>
</svg>

---

## What Liberty brings \{#what-liberty-brings\}

### Performance

- **Lists paged by NomaUBL.** *E-Invoicing* and *E-Documents* read 500 rows a page and ask NomaUBL for the next ones: every invoice can be reached, the total is said, the sort and the filters are applied by NomaUBL on everything it holds.
- **Dashboards read NomaUBL's own figures**, already grouped on its side; the IT dashboard and the notification inbox read themselves again on their own (every 30 s and 60 s).
- **The Data Explorer reads NomaUBL's tables in place**, read only, without going through the API — see [Dashboards and Data Explorer](./dashboards.md#data-explorer).

### Design

- **Dashboards drawn with Liberty's charts**: each figure compared with the previous period, each bar or line opening the invoices it counts.
- **An invoice window** that steps through the rows of the list (previous / next, arrow keys), shows the PDF beside the invoice and groups the actions by purpose — see [Invoices and documents](./invoices.md).
- **Statuses in colour on every screen**, from NomaUBL's own status groups.
- **Reader views** for notifications, failures and references: a list grouped by day or by family, the picked item read beside it.

### Extra features

- **Liberty's roles**: a reader, an operator, an administrator and a developer role, each giving its menu entries and actions — see [Connecting Liberty to NomaUBL](./setup.md#roles).
- **One application, several environments**: each user picks the NomaUBL environment (production, test…) in the application picker — see [Environments](./setup.md#environments).
- **Each user's own inbox**, NomaUBL's notifications read under his own NomaUBL account — see [Notifications](./notifications.md).
- **nomaflow jobs** that run NomaUBL's platform import, status retrieval or any of its scheduled jobs on Liberty's schedules, with alerts — see [Sync and jobs](./sync-and-jobs.md#nomaflow-jobs).
- **A Data Explorer beside JD Edwards**: NomaUBL's invoices analysed with JD Edwards' address book, receivables and payables.
- **The assistant** of Liberty, which reads the invoice opened as context.

---

## The NomaUBL release it needs \{#release\}

The application is built against **NomaUBL 2026.12.01.1**: use this release or a later one. With an older NomaUBL, the functions that need a newer one say so on screen (for example the invoice editor, or the result of the XSL editor) and the others work as usual. The NomaUBL release of each environment is shown under **NomaHub** — see [NomaUBL environments](../../liberty/nomahub/nomaubl-environments.md).

---

## Menu map \{#menu-map\}

The Liberty menu follows NomaUBL's own groups. Each entry below names the NomaUBL page that documents the function and the page of this section that says what differs in Liberty.

### Daily \{#menu-daily\}

| Liberty menu entry | Documented in NomaUBL | Differences in Liberty |
|---|---|---|
| **Billing overview** | [Billing overview](../application/billing-overview.md) | [Dashboards](./dashboards.md#billing-overview) |
| **Operations** | [Operations](../application/dashboard.md) | [Dashboards](./dashboards.md#operations) |
| **Statistics** | [Statistics](../application/statistics.md) | [Dashboards](./dashboards.md#statistics) |
| **Data Explorer** | [Explorer](../application/explorer.md) | [Data Explorer](./dashboards.md#data-explorer) |
| **E-Invoicing** | [E-Invoicing](../application/invoices.md), [Invoice detail](../application/invoice-detail.md), [Invoice actions](../application/invoice-actions.md) | [Invoices and documents](./invoices.md) |
| **E-Documents** | [E-Documents](../application/edocuments.md) | [E-Documents](./invoices.md#e-documents) |
| **E-directory** | [E-Directory](../application/edirectory.md) | [E-directory](./diagnostics-and-reports.md#e-directory) |
| **VAT declaration** | [VAT Declaration](../application/vat-declaration.md) | [VAT declaration](./diagnostics-and-reports.md#vat-declaration) |
| **E-reporting** | [E-Reporting](../application/ereporting.md) | [E-reporting](./diagnostics-and-reports.md#e-reporting) |
| **Notifications** | [Notifications](../application/notifications.md) | [Inbox](./notifications.md#inbox) |

### Sync \{#menu-sync\}

| Liberty menu entry | Documented in NomaUBL | Differences in Liberty |
|---|---|---|
| **Scheduled jobs** | [Scheduled Jobs](../sync/scheduled-jobs/overview.md) | [Sync and jobs](./sync-and-jobs.md#scheduled-jobs) |
| **Platform import** | [Import](../sync/import.md) | [Sync and jobs](./sync-and-jobs.md#nomaflow-jobs) |
| **Status retrieval** | [Retrieve Statuses](../sync/retrieve-statuses.md) | [Sync and jobs](./sync-and-jobs.md#nomaflow-jobs) |
| **Status integrity**, **Lifecycle order** | [Lifecycle Checks](../sync/scheduled-jobs/lifecycle-checks.md) | [Status integrity](./sync-and-jobs.md#status-integrity), [Lifecycle order](./sync-and-jobs.md#lifecycle-order) |
| **Documents to process** | [Fetch Input](../sync/fetch-input.md), [Watched Folders](../management/watched-folders.md) | [Sync and jobs](./sync-and-jobs.md#documents-to-process) |

### Processing \{#menu-processing\}

| Liberty menu entry | Documented in NomaUBL | Differences in Liberty |
|---|---|---|
| **Process** | [Process Document](../processing/document.md) | [Setup editors](./setup-editors.md#processing) |
| **Extract and process** | [Extract and Process](../processing/extract-and-process.md) | [Setup editors](./setup-editors.md#processing) |
| **Validate only** | [Validate](../ubl-tools/validate.md) | [Setup editors](./setup-editors.md#processing) |
| **Extraction → Archive**, **JDE server**, **BI Publisher** | [Extract Archive](../extract/extract-archive.md), [Extract FTP](../extract/extract-ftp.md), [Extract BIP](../extract/extract-bip.md) | [Setup editors](./setup-editors.md#processing) |

### IT \{#menu-it\}

| Liberty menu entry | Documented in NomaUBL | Differences in Liberty |
|---|---|---|
| **IT dashboard** | [IT dashboard](../application/tech-dashboard.md) | [Dashboards](./dashboards.md#it-dashboard) |
| **Diagnostics → Failing rules**, **Integration events** | [Integration Errors](../application/diagnostics/integration-errors.md) | [Diagnostics](./diagnostics-and-reports.md#diagnostics) |
| **Diagnostics → Failures** | [Failures](../application/diagnostics/failures.md) | [Diagnostics](./diagnostics-and-reports.md#diagnostics) |
| **Diagnostics → Processing log** | [Processing Log](../application/diagnostics/processing-log.md) | [Diagnostics](./diagnostics-and-reports.md#diagnostics) |
| **Server log** | [Server Log](../application/diagnostics/server-log.md) | [Diagnostics](./diagnostics-and-reports.md#server-log) |
| **Notification rules** | [Notification Rules](../management/notification-rules.md) | [Notification rules](./notifications.md#rules) |

### Reports and Documentation \{#menu-reports\}

| Liberty menu entry | Documented in NomaUBL | Differences in Liberty |
|---|---|---|
| **Reports → Integrity checks** | [Reports](../application/reports/overview.md#integrity) | [Reports](./diagnostics-and-reports.md#reports) |
| **Reports → Audit**, **Implementation**, **Technical report** | [Audit](../application/reports/audit-report.md), [Implementation](../application/reports/implementation-report.md), [Technical](../application/reports/technical-report.md) | [Reports](./diagnostics-and-reports.md#reports) |
| **Documentation → Releases** (Release notes, Upgrades) | [Release Notes](../release-notes.md), [Upgrade](../installation/upgrade.md) | [Documentation](./diagnostics-and-reports.md#documentation) |
| **Documentation → E-invoicing** (Status reference, Reason codes, UBL reference, Business rules, Business rules guidance, Rule sets, Schematrons) | [Status Reference](../references/status-reference.mdx), [Reason Codes](../references/reason-codes.mdx), [UBL Reference](../references/ubl-reference.mdx), [Business Rules](../references/business-rules.mdx), [Rule Sets](../ubl-tools/rule-sets.md), [Schematrons](../references/schematrons.md) | [Documentation](./diagnostics-and-reports.md#documentation) |
| **Documentation → Developer** (Tables, Configuration keys, Flows, API) | [Database Tables](../references/database-tables.md), [Developer Reference](../references/developer.md), [API Reference](/nomaubl/api-reference/) | [Documentation](./diagnostics-and-reports.md#documentation) |

### Setup \{#menu-setup\}

| Liberty menu entry | Documented in NomaUBL | Differences in Liberty |
|---|---|---|
| **Document editor** | [Documents](../management/documents.md) | [Setup editors](./setup-editors.md#document-editor) |
| **XSL editor** | [XSL Editor](../ubl-tools/xsl-editor.md) | [Setup editors](./setup-editors.md#xsl-editor) |
| **UBL defaults** | [UBL defaults](../ubl-tools/ubl-defaults/overview.md) | [Setup editors](./setup-editors.md#ubl-defaults) |
| **PDF to XML** | [PDF to XML](../processing/pdf-to-xml.md) | [Setup editors](./setup-editors.md#pdf-to-xml) |
| **PDF templates** | [PDF Templates](../management/pdf-templates.md) | [Setup editors](./setup-editors.md#pdf-templates) |
| **Actions** | [Action Bindings](../management/actions.md) | [Setup editors](./setup-editors.md#actions) |
| **File versions** | [File Versions](../management/file-versions.md) | [Setup editors](./setup-editors.md#file-versions) |
| **Promotion** | [Promotion](../management/promotion.md) | [Setup editors](./setup-editors.md#promotion) |
| **Security** | [Users](../configuration/security/users.md), [Roles](../configuration/security/roles.md) | [Settings and security](./settings-and-security.md#security) |
| **Settings** | [Settings Overview](../configuration/settings-overview.md) | [Settings and security](./settings-and-security.md#settings-home) |

---

## Access

The application appears in the switcher once the Liberty licence covers NomaUBL and the user holds one of its roles. Setting it up — the server, the account Liberty signs in with, the environments — is described in [Connecting Liberty to NomaUBL](./setup.md).

---

## Tips & best practices

- **Keep NomaUBL's own screens for what they alone do.** Liberty works through NomaUBL's API: a function that has no Liberty screen stays available in NomaUBL itself.
- **Upgrade NomaUBL first.** A function that needs a newer NomaUBL says so; upgrading every environment to the release the application expects removes those messages.
- **Set up the acting user.** Without it, every user reads the inbox of Liberty's own account — see [Each user's own inbox](./setup.md#acting-user).
