---
title: E-Invoicing
description: "Configure how NomaUBL talks to a Plateforme Agréée (PA) — through a reusable api-connector reference, an optional SFTP fallback for outbound submission, and a status-retrieval section. Five stages: UBL Validation · PA Connection · FTP/SFTP · Status (with the payments sent as 212 Encaissée / 211 Paiement transmis) · Email (invoices sent by email), and a company's own settings. The api-connector holds the auth flow and endpoints; this page only references it by name and overrides per-task endpoint names when needed."
keywords: [NomaUBL, e-invoicing, CDAR, payment received, 212 Encaissée, invoice by email, Plateforme Agréée, PA, api-connector, paMode, OAUTH2, REST API, SFTP, UBL validation, French e-invoicing, réforme facturation électronique, status retrieval, lifecycle, JD Edwards, SAP, NetSuite]
---

# E-Invoicing

The **E-invoicing** setting tells NomaUBL **how to talk to a Plateforme Agréée (PA)** — the certified platform that receives, validates and dispatches e-invoices to the French e-invoicing public infrastructure. It also defines the local UBL transformation step (XSL directory) and the parameters of the lifecycle-status retrieval loop.

The page applies regardless of source system — JD Edwards, SAP, NetSuite or a custom ERP — once the source is mapped to UBL.

The setting shows its **five stages** across the top. Each stage gives its name, its state — the first value set among its fields — and its number of fields; a click shows its fields ([how the stages work](../settings-overview.md#section-cards)):

1. **UBL Validation** — directory of XSL transforms used to convert the source XML into UBL.
2. **PA Connection** — picks the api-connector that holds the PA's HTTP transport, plus per-task endpoint name overrides and connection-level parameters.
3. **FTP/SFTP** — Send Mode toggle and the SFTP server credentials used when the toggle is set to `FTP`.
4. **Status** — how the status of the invoices sent and their lifecycle events are retrieved, and where the payments sent to the platform are read.
5. **Email** — subject and body of the invoices sent by email.

---

## Opening the setting \{#opening\}

- Access: **Setup → Administration → Settings → E-invoicing → E-invoicing**.
- **Settings of** picks the scope: *Every company (the default)*, or a company that has settings of its own. **+ A company's own settings** gives a company its own, started from the default without the platform account; for that company they replace the default whole, and NomaUBL reads them first. See [A company's own settings](../settings-overview.md#company-settings).

---

## At a glance

<svg viewBox="0 0 1000 624" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="einv-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="einv-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="einv-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.10"/></linearGradient>
    <marker id="einv-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="580" height="584" rx="14" fill="url(#einv-g-card)" stroke="#1f2937" strokeWidth="1.4"/>

  <rect x="232" y="30" width="127" height="44" rx="8" fill="#0f1626" stroke="#334155" strokeWidth="1"/>
  <rect x="240" y="37" width="16" height="16" rx="5" fill="rgba(74,158,255,0.14)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="248.0" y="48.5" fill="#4a9eff" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✓</text>
  <text x="262" y="48.5" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">UBL VALIDATION</text>
  <text x="241" y="66" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">%APP_HOME%/%ENV%/…</text>
  <line x1="360" y1="52.0" x2="372" y2="52.0" stroke="#475569" strokeWidth="1.4" markerEnd="url(#einv-flow)"/>
  <rect x="375" y="30" width="127" height="44" rx="8" fill="rgba(168,85,247,0.14)" stroke="#c084fc" strokeWidth="1.3"/>
  <rect x="383" y="37" width="16" height="16" rx="5" fill="rgba(168,85,247,0.14)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="391.0" y="48.5" fill="#c084fc" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">⇄</text>
  <text x="405" y="48.5" fill="#c084fc" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PA CONNECTION</text>
  <text x="384" y="66" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">pa-default · impo…</text>
  <line x1="503" y1="52.0" x2="515" y2="52.0" stroke="#475569" strokeWidth="1.4" markerEnd="url(#einv-flow)"/>
  <rect x="518" y="30" width="127" height="44" rx="8" fill="#0f1626" stroke="#334155" strokeWidth="1"/>
  <rect x="526" y="37" width="16" height="16" rx="5" fill="rgba(255,159,10,0.14)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="534.0" y="48.5" fill="#fb923c" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">≡</text>
  <text x="548" y="48.5" fill="#fb923c" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FTP/SFTP</text>
  <text x="527" y="66" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">API · 22</text>
  <line x1="646" y1="52.0" x2="658" y2="52.0" stroke="#475569" strokeWidth="1.4" markerEnd="url(#einv-flow)"/>
  <rect x="661" y="30" width="127" height="44" rx="8" fill="#0f1626" stroke="#334155" strokeWidth="1"/>
  <rect x="669" y="37" width="16" height="16" rx="5" fill="rgba(50,215,75,0.14)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="677.0" y="48.5" fill="#4ade80" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">☰</text>
  <text x="691" y="48.5" fill="#4ade80" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">STATUS</text>
  <text x="670" y="66" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">pa-default · 100</text>
  <line x1="220" y1="84" x2="800" y2="84" stroke="#1f2937" strokeWidth="1"/>

  <g transform="translate(0,24)">

  <text x="240" y="86" fill="#cbd5e1" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">API connector</text>
  <text x="240" y="104" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">The PA's HTTP transport — auth flow, base URL, endpoints — lives in a reusable api-connector.</text>

  <text x="240" y="128" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CONNECTOR</text>
  <rect x="320" y="118" width="280" height="26" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="330" y="135" fill="#e2e8f0" fontSize="11" fontFamily="ui-monospace, monospace">pa-default ▾</text>
  <text x="610" y="135" fill="#64748b" fontSize="9" fontStyle="italic" fontFamily="system-ui, sans-serif">edit under API Connectors</text>

  <text x="240" y="170" fill="#cbd5e1" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">Per-task endpoint overrides</text>
  <text x="240" y="186" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">Endpoint name on pa-default for each PA task. Leave blank to use the default name shown.</text>

  <rect x="240" y="196" width="540" height="22" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="211" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">Import            |  import</text>
  <rect x="240" y="220" width="540" height="22" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="235" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">Import status     |  import-status</text>
  <rect x="240" y="244" width="540" height="22" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="259" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">Invoice statuses  |  invoice-statuses</text>
  <rect x="240" y="268" width="540" height="22" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="283" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">Resolve invoice   |  resolve-invoice</text>
  <rect x="240" y="292" width="540" height="22" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="307" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">Post status       |  post-status</text>
  <rect x="240" y="316" width="540" height="22" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="331" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">Report import     |  report-import</text>

  <line x1="240" y1="358" x2="780" y2="358" stroke="#1f2937" strokeWidth="1"/>

  <text x="240" y="382" fill="#cbd5e1" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">Connection</text>
  <text x="240" y="404" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TIMEOUT (MS)</text>
  <rect x="320" y="394" width="120" height="26" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="330" y="411" fill="#e2e8f0" fontSize="11" fontFamily="ui-monospace, monospace">30000</text>

  <text x="460" y="404" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SSL VERIFY</text>
  <rect x="540" y="394" width="240" height="26" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="550" y="411" fill="rgb(50,215,75)" fontSize="11" fontFamily="ui-monospace, monospace">true ▾</text>

  <line x1="240" y1="438" x2="780" y2="438" stroke="#1f2937" strokeWidth="1"/>

  <text x="240" y="462" fill="#cbd5e1" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">FTP/SFTP section — preview</text>
  <text x="240" y="484" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SEND MODE</text>
  <rect x="320" y="474" width="200" height="26" rx="5" fill="rgba(50,215,75,0.10)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="330" y="491" fill="rgb(50,215,75)" fontSize="11" fontFamily="ui-monospace, monospace">API ▾</text>
  <text x="540" y="491" fill="#64748b" fontSize="9" fontStyle="italic" fontFamily="system-ui, sans-serif">SFTP card dimmed when not FTP</text>

  <rect x="240" y="510" width="540" height="60" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1" opacity="0.5"/>
  <text x="252" y="528" fill="#94a3b8" fontSize="10" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">SFTP SERVER</text>
  <text x="252" y="542" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">Host / Port / User / Password / Outbound / Inbound</text>
  <text x="252" y="558" fill="#64748b" fontSize="9" fontStyle="italic" fontFamily="system-ui, sans-serif">used when Send Mode = FTP</text>

  <rect x="20" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Reusable api-connector</text>
  <text x="30" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">no inline auth or endpoints here</text>
  <line x1="200" y1="115" x2="320" y2="128" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#einv-arrow)"/>

  <rect x="820" y="220" width="160" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="830" y="235" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Per-task overrides</text>
  <text x="830" y="248" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">match endpoint names on connector</text>
  <line x1="820" y1="236" x2="780" y2="236" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#einv-arrow)"/>

  <rect x="20" y="396" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="411" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Timeout + SSL verify</text>
  <text x="30" y="424" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">connection-level only</text>
  <line x1="200" y1="412" x2="320" y2="406" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#einv-arrow)"/>

  <rect x="820" y="476" width="160" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="830" y="491" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">paMode = API / FTP</text>
  <text x="830" y="504" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">empty = skip outbound send</text>
  <line x1="820" y1="492" x2="520" y2="492" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#einv-arrow)"/>

  </g></svg>

---

## Card 1 — UBL Validation

This section configures the **directory of XSL files** used to **transform the source XML into UBL**. The local UBL conformity check runs through standard schematrons and is documented separately on the [Validate](../../ubl-tools/validate.md) page.

| Field | Description |
|---|---|
| **XSLT Directory** | Directory containing the `.xsl` transform files used to convert the source XML into UBL. The placeholder `%APP_HOME%` expands to the NomaUBL install root. |

### Manual / template-less invoice defaults

Applied when an invoice has **no document** — one created in the manual editor, or an already-formed UBL processed without a doc-template. A document's own values always take precedence.

| Field | Description |
|---|---|
| **Activity (FEAA10)** | Mandatory activity code written to the `F564230` log row. Without it a manual invoice can't save. |
| **Type (typePiece)** | Document type stamped on the log row. |
| **LISIBLE** | `Y` renders a readable PDF from the UBL and embeds it as the LISIBLE copy. |
| **PDF template** | Which template renders the LISIBLE — *Built-in*, or any custom one from [PDF Templates](../../management/pdf-templates.md). |
| **Locale** | Locale for the rendered PDF (e.g. `fr_FR`, `en_US`). |

---

## Card 2 — PA Connection

### API connector

The PA's HTTP transport — authentication flow, base URL, endpoints — lives in a reusable [api-connector](../api-connectors.md). This page **references it by name only** and never carries auth fields or HTTP endpoints inline. The bundled `pa-default` connector covers the standard flow; pick another one when the PA exposes a non-standard auth scheme or when several PAs need different connectors.

| Field | Description |
|---|---|
| **Connector** | Dropdown listing every `api-connector` template. The selected connector holds the PA's `baseUrl`, `authType`, credentials, token endpoint and the catalogue of HTTP endpoints. Edit the connector itself under [API Connectors](../api-connectors.md). |

### Per-task endpoint overrides

Each PA task in NomaUBL has a default endpoint name. When the api-connector exposes a different name for the same task, set an override below. Leave a field blank to use the default name shown.

| Field | Default | Used by |
|---|---|---|
| **Import** | `import` | Submitting an invoice to the PA. |
| **Import status** | `import-status` | Polling whether the PA has accepted an import. |
| **Invoice statuses** | `invoice-statuses` | The lifecycle-status retrieval loop. |
| **Resolve invoice** | `resolve-invoice` | Looking up a PA-assigned identifier from a NomaUBL document key. **Optional** — when it is left undefined, pushing a status back to the platform uses the platform UUID captured at submission instead of a lookup, so a connector without a search endpoint still works. Platforms that require the lookup keep using it. |
| **Post status** | `post-status` | Pushing seller statuses (regulatory actions) back to the PA. |
| **Report import** | `report-import` | E-Reporting submission when the [e-reporting](./ereporting.md) settings fall back to the e-invoicing connector. |
| **Status (CDAR)** | `cdar-import` | Deposit of a status NomaUBL sends — 212 Encaissée, the buyer's statuses, 211 Paiement transmis — as a lifecycle status flow (CDAR). Without it, the statuses are built and checked but not sent. |
| **Status (CDAR) check** | `cdar-status` | The platform's acknowledgement of a status flow sent: accepted, or refused with its reason (the same flow lookup as `report-status`). |

### Connection

Connection-level parameters that apply to **every call routed through the picked api-connector**.

| Field | Default | Description |
|---|---|---|
| **Timeout (ms)** | `30000` | HTTP request timeout in milliseconds. Long-running calls are aborted past this. |
| **SSL Verify** | `true` | Whether to validate the PA's TLS certificate. Set to `false` only in non-production environments using self-signed certificates. |

---

## Card 3 — FTP/SFTP

### Send Mode

| Field | Values | Description |
|---|---|---|
| **Send Mode** *(`paMode`)* | `API` *(default)* / `FTP` / *(empty)* | Transport used to **send invoices to the PA**. `API` routes the submission through the api-connector picked on the previous card; `FTP` spools the UBL to a temp file and uploads it via SFTP using the server below; *(empty)* skips outbound submission entirely (useful while wiring up a new document type). Status retrieval, import polling and seller actions always go through the API regardless of this choice. |

### SFTP Server

The whole card is dimmed when *Send Mode* ≠ `FTP` — these fields only apply to the SFTP transport.

| Field | Description |
|---|---|
| **Host** | SFTP host (e.g. `ftp.plateformeagree.fr`). |
| **Port** | SFTP port. Default `22`. |
| **User** | SFTP user. |
| **Password** | SFTP password. |
| **Outbound Dir** | Remote directory where NomaUBL drops UBL files for the PA (e.g. `/out/invoices/`). |
| **Inbound Dir** | Remote directory where the PA writes status updates that NomaUBL pulls back (e.g. `/in/status/`). |

---

## Card 4 — Status

The **Status Retrieval** section drives the lifecycle-status retrieval loop.

| Field | Default | Description |
|---|---|---|
| **Page size** | `100` | Number of statuses fetched per page when polling the PA. For an AFNOR flow search (a `limit`, no offset) it must match what the endpoint sends as `limit` through the `{{pageSize}}` placeholder: in *Last event* mode a full page is followed by a new search from its newest event until a page comes back short, so a burst larger than one page is never cut. |
| **Last retrieved at** | *(updated automatically)* | ISO datetime of the most recent successful retrieval (e.g. `2025-01-01T00:00:00Z`). Updated automatically after each retrieval run; manual edits act as a starting point — useful to re-replay a window. Kept **per status source**: a company override that polls through its own status connector or endpoint keeps its own date (on its first run it starts from the default's), while overrides sharing the default connector follow the default template's date. A failed page holds back only that source. |
| **Status connector** | *(blank = same as the PA connector)* | Connector used **only** for lifecycle status retrieval. Set it on a company override when the PA issues separate status credentials per company (Esker): sending keeps the shared PA connector, statuses go through this one. |
| **Watermark advance** | `Now` *(default)* | Search mode only. *Now* moves the cursor to the poll time. *Last event* moves it to the source `updatedAt` of the newest fetched item — for PAs that cap their search without paging (Yooz: 200 flows), so a burst is drained over successive polls instead of losing its tail. Needs the connector mapping `event.updatedAt` (e.g. `item.updatedAt`) and items returned oldest-first. |

### Import and lifecycle poll

| Field | Default | Description |
|---|---|---|
| **Import status mode** | `per-invoice` *(default)* | `per-invoice` polls each pending invoice by its stored transaction id. `search` instead asks the platform for every flow updated since the last check (the date is kept between runs) and matches the results to the pending invoices — for platforms with no per-invoice status lookup, such as Yooz Rising. |
| **Import parallel** | *(default `4`, max `8`)* | How many pending invoices (status 9906) the import-status check polls **at the same time**. Raise it to clear a large pending backlog faster; set `1` for the previous one-at-a-time behaviour. |
| **Import group size** | *(default `1`, max `100`)* | `per-invoice` import mode only. Number of invoices per request, for a platform that accepts a list of ids (TX2: `10`): the endpoint body then carries `{{uuids}}` inside its JSON array — the ids, each in double quotes, separated by commas; `{{uuid}}` stays the first id. Invoices are grouped by company and flow, and an invoice without a platform id is polled alone. An invoice absent from the response, or without a status in it, stays pending. `1` = one request per invoice. |
| **Poll parallel** | *(default `4`)* | Same setting for the per-invoice lifecycle poll — how many invoices its status is fetched for concurrently. |
| **Poll group size** | *(default `1`, max `100`)* | Same grouping for the per-invoice lifecycle poll, for a platform that accepts a list of document ids (TX2: `10`), with `{{uuids}}` in the endpoint body. `1` = one request per invoice (`{{uuid}}`). |
| **Min invoice date** | *(empty = no cutoff)* | An **ingestion cutoff**: an XML-pipeline invoice dated before this date is skipped at the door — no database write, no generation, no PA send. It guards re-runs of old BIP jobs and legacy archives (a document with an archive row but no header would otherwise look "never sent" and be resent). Empty or unparseable invoice dates are never blocked. |
| **Lifecycle endpoints** | *(blank = `invoice-statuses`)* | Connector endpoint name(s) to poll for lifecycle events, comma-separated. Add `invoice-statuses-selfbilled` next to `invoice-statuses` when the platform splits its sales and purchase (self-billing) lifecycle across separate endpoints, so both are collected. Unknown endpoints are skipped. |

### Payments (212 Encaissée, 211 Paiement transmis) \{#payments\}

On the default settings only. The job *Payments received (212)* reads the payments of this source and sends one *Payment received* status (212 Encaissée) per payment of an issued B2B invoice at the platform, and — when a supplier payments query is set — one *Payment transmitted* status (211 Paiement transmis) per payment made to a supplier, on the received invoice it pays (found by the supplier's invoice number and SIREN). Each status is checked against the AFNOR rules before it is sent; a payment is never sent twice, and a payment whose invoice is not yet at the platform waits for it. The statuses are listed on [Statuses sent](../../sync/statuses-sent.md#payments); its [setup](../../sync/statuses-sent.md#setup) lists what to put in place.

| Field | Default | Description |
|---|---|---|
| **Payments source** | *— none —* | SQL connector returning the payments, e.g. [`jde-sql`](../sql-connectors.md#jde-sql). |
| **Payments query** | `getPayments` | Query of that connector, returning `DOC`, `DCT`, `KCO`, `PAYMENT_ID`, `PAYMENT_DATE`, `AMOUNT`, `CURRENCY`. |
| **Invoices** | Every B2B invoice | Issued B2B invoices accepted by the platform: *Every B2B invoice*, or *VAT due on payment only (212 mandatory)*. |
| **Days read back** | `30` | Payments of the last N days. |
| **Supplier payments query** | *— none —* | Query of the payments made to suppliers, sent as 211 Paiement transmis (e.g. `getSupplierPayments`). Blank: none sent. |

The job's interval is set on [Scheduled jobs](../../sync/scheduled-jobs/overview.md).

### Self-billed invoices and polling intervals

:::info[Self-billed invoices route to their own endpoints]
A self-billed invoice (type 261, 389, 471, 473, 500, 501 or 502) is submitted through the platform's procurement channel: NomaUBL automatically uses the `-selfbilled` variant of an endpoint (`import-selfbilled`, `import-status-selfbilled`) when the connector defines it, and falls back to the standard endpoint otherwise. The platform connection — URL and credentials — is unchanged; only the endpoints differ.
:::

:::info[Polling intervals live on `global`]
The intervals that drive how often the background scheduler polls the PA — `fetchImportInterval`, `fetchStatusInterval`, e-reporting cadence — are global settings edited from each job of the [Scheduled jobs](../../sync/scheduled-jobs/overview.md) page; they apply across all companies.
:::

---

## Card 5 — Email \{#email\}

Subject and body of the invoices sent by email, for the [document types](./document-types.md#email) with *Email* ticked. The language follows the readable PDF; blank = the built-in text shown in the field. A document template may set its own.

| Field | Built-in text |
|---|---|
| **Subject (FR)** · **Body (FR)** | `{{documentType}} {{number}} du {{date}} - {{issuer}}` and a short letter giving the number, the date and the amount. |
| **Subject (EN)** · **Body (EN)** | `{{documentType}} {{number}} of {{date}} - {{issuer}}` and the same letter in English. |

**Insert…** lists the placeholders: `{{documentType}}` (Facture / Avoir), `{{number}}`, `{{date}}`, `{{dueDate}}`, `{{amount}}`, `{{currency}}`, `{{issuer}}`, `{{customer}}`. The mail server is set under [Email](./global.md#email).

---

## Action bindings

Multi-call action bindings are edited on their own page under [Management → Action Bindings](../../management/actions.md). They are stored on this template (`action.N.id` / `.connector` / `.endpoint` / `.params`). That page handles the multi-call list, the per-call *Stop on failure* flag, and the response chaining via `{call.N.fieldName}` placeholders.

---

## Tips & best practices

- **Pick the api-connector first.** Without a connector, the *Per-task endpoint overrides* fields stay hidden and the PA cannot be reached. The bundled `pa-default` connector is a reasonable starting point.
- **Leave the per-task overrides blank when the connector's endpoint names already match.** A `pa-default` connector with an endpoint literally named `import` does not need an override on the *Import* row. The page only stores values that differ from the default — typing the default name is harmless but adds noise.
- **Start with `paMode=` (empty)** when first wiring up a new document type. The UBL pipeline runs end-to-end without involving the PA, so source mappings and Schematron failures surface before the network is in the loop. Flip to `API` once the data side is clean.
- **Use SFTP only when the PA actually requires it.** REST is simpler to debug, and the api-connector test runner gives clear feedback. SFTP is appropriate when the PA mandates file drop or for high-volume batch submissions.
- **Edit polling intervals on the Scheduled jobs page, not here.** Open the *PA import poll* or *PA status retrieval* job; saving reloads the schedules at once.
- **Test against a Postman mock or a local stub** when offline: point the api-connector at the mock URL.
- **Give a company its own settings only when it differs.** **+ A company's own settings** starts from the default; change only what differs — typically the connector, a couple of endpoint overrides, or the SFTP credentials when company `00070` uses a separate PA.
- **Add the `cdar-import` and `cdar-status` endpoints to the platform connector** before setting the interval of the payments job.
