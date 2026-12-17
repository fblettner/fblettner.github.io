---
title: Global
description: "Application-wide NomaUBL settings, each a setting of its own on the Settings page: directories and environment, processing, server log, PDF rendering, email (with the test redirect of invoice emails), AI assistant, job defaults (quiet window, bulk send, retention, several servers, BIP print queue), BI Publisher watermarks, license, authentication, navigation and lists."
keywords: [NomaUBL, global settings, directories, SMTP, invoice email redirect, Ghostscript, XSL, Anthropic, license, server log, retention, job defaults, BI Publisher watermarks, AI assistant, JD Edwards, SAP, NetSuite, custom ERP]
---

# Global

The **Global** settings hold what applies to the **whole NomaUBL application**: file system layout and environment, processing options, the server log, PDF rendering, the email server, the AI assistant, the defaults shared by the scheduled jobs, the license and the authentication. They apply whatever the source system — JD Edwards, SAP, NetSuite or a custom ERP; the few BIP-specific settings are flagged where they appear.

They are stored together, but each part is a setting of its own on the [Settings](../settings-overview.md) page (**Setup → Administration → Settings**): *Directories & environment*, *Processing*, *Server log*, *PDF rendering*, *Email*, *AI assistant* and *License* in **Platform**, *Authentication* in **Security**, *Job defaults* and *BI Publisher watermarks* in **Jobs & inbound**, *Navigation & lists* in **Views & UI**. The search of the Settings home finds any of their fields by its label or key.

The jobs themselves — polls, batch document jobs, daily digests, auto-retries, lifecycle checks, retention purge — are not set here: they are on the [Scheduled jobs](../../sync/scheduled-jobs/overview.md) page.

---

## At a glance

<svg viewBox="0 0 1200 536" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nlgm-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nlgm-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nlgm-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nlgm-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="18" width="760" height="488" rx="14" fill="url(#nlgm-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Settings</text>
  <rect x="900" y="32" width="60" height="22" rx="5" fill="url(#nlgm-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="930.0" y="46.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save</text>
  <rect x="826" y="32" width="66" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="859.0" y="46.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Discard</text>
  <rect x="240" y="66" width="78" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="279.0" y="80.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">← Settings</text>
  <text x="330" y="81" fill="#94a3b8" fontSize="10.5" fontFamily="system-ui, sans-serif">Platform</text>
  <text x="383.04" y="81" fill="#64748b" fontSize="10.5" fontFamily="system-ui, sans-serif">›</text>
  <text x="395.04" y="81" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Email</text>
  <rect x="905" y="66" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="932.5" y="80.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Remove</text>
  <rect x="853" y="66" width="44" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="875.0" y="80.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Copy</text>
  <text x="240" y="112" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">SMTP server, credentials and sender address</text>
  <text x="254" y="144" fill="#4a9eff" fontSize="9" fontWeight="700" letterSpacing="0.07em" fontFamily="system-ui, sans-serif">SMTP SERVER</text>
  <rect x="250" y="154" width="700" height="44" rx="0" fill="none" stroke="#1f2937" strokeWidth="1"/>
  <text x="262" y="171" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Host</text>
  <text x="262" y="184" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">smtpHost</text>
  <rect x="620" y="165" width="300" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="630" y="179.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">smtp.example.com</text>
  <rect x="250" y="198" width="700" height="44" rx="0" fill="none" stroke="#1f2937" strokeWidth="1"/>
  <text x="262" y="215" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Port</text>
  <text x="262" y="228" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">smtpPort</text>
  <rect x="620" y="209" width="300" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="630" y="223.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">587</text>
  <rect x="250" y="242" width="700" height="44" rx="0" fill="none" stroke="#1f2937" strokeWidth="1"/>
  <text x="262" y="259" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">TLS (STARTTLS)</text>
  <text x="262" y="272" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">smtpTls</text>
  <rect x="620" y="253" width="300" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="630" y="267.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Y – Yes ▾</text>
  <rect x="240" y="124" width="720" height="170" rx="10" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="254" y="306" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">SSL …</text>
  <text x="254" y="336" fill="#4a9eff" fontSize="9" fontWeight="700" letterSpacing="0.07em" fontFamily="system-ui, sans-serif">SMTP CREDENTIALS</text>
  <rect x="250" y="346" width="700" height="44" rx="0" fill="none" stroke="#1f2937" strokeWidth="1"/>
  <text x="262" y="363" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Password</text>
  <text x="262" y="376" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">smtpPassword</text>
  <rect x="620" y="357" width="230" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="630" y="371.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">set — leave blank to keep it</text>
  <rect x="858" y="357" width="66" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="891.0" y="371.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Empty it</text>
  <rect x="240" y="316" width="720" height="82" rx="10" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="254" y="426" fill="#4a9eff" fontSize="9" fontWeight="700" letterSpacing="0.07em" fontFamily="system-ui, sans-serif">TEST ENVIRONMENT</text>
  <rect x="250" y="436" width="700" height="54" rx="0" fill="none" stroke="#1f2937" strokeWidth="1"/>
  <text x="262" y="453" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Redirect invoice emails to</text>
  <text x="262" y="466" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Every invoice email goes here instead. Blank in production.</text>
  <text x="262" y="479" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">invoiceEmailRedirect</text>
  <rect x="620" y="447" width="300" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="630" y="461.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">test@example.com</text>
  <rect x="240" y="406" width="720" height="92" rx="10" fill="none" stroke="#334155" strokeWidth="1"/>
  <rect x="20" y="66" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="81" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">One setting of Global</text>
  <text x="30" y="94" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Platform › Email</text>
  <line x1="200" y1="83.0" x2="240" y2="77" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlgm-arrow)"/>
  <rect x="20" y="170" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">SMTP server</text>
  <text x="30" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">host, port, TLS or SSL</text>
  <line x1="200" y1="187.0" x2="262" y2="190" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlgm-arrow)"/>
  <rect x="20" y="336" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="351" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Password</text>
  <text x="30" y="364" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">blank keeps it</text>
  <line x1="200" y1="353.0" x2="262" y2="364" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlgm-arrow)"/>
  <rect x="1000" y="336" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="351" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Empty it</text>
  <text x="1010" y="364" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">cleared at the next save</text>
  <line x1="1000" y1="353.0" x2="950" y2="368" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlgm-arrow)"/>
  <rect x="1000" y="446" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="461" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Test environment</text>
  <text x="1010" y="474" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">every invoice email to one address</text>
  <line x1="1000" y1="463.0" x2="942" y2="458" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlgm-arrow)"/>
</svg>

---

## Directories & environment \{#directories\}

### Home Directories

| Field | Description |
|---|---|
| **Application Home** | Root install directory of NomaUBL (e.g. `/app/nomaubl`). Resolved by the `%APP_HOME%` placeholder used in document paths. |
| **Demo instance** | `N` (default) / `Y`. Marks the instance as a demonstration instance: only then can it be filled with fictitious invoices — see [Demo corpus](../../installation/demo-corpus.md). Never on a customer instance. |
| **Environment** | Short environment name (e.g. `demo`, `PD`). Resolves the `%ENV%` placeholder used in document paths (`rtf`, `xsl`, `ublXslt`) so the same template can target multiple environments. The name is also shown as a **badge right of the application title** and in the browser tab. |
| **Theme colour** | Accent colour of the environment. Replaces the accent blue of the whole interface — title, environment badge, primary buttons, links, focus rings — so each environment is told apart at a glance. Badge and colour are served by a public endpoint, so the login page already carries them. Blank keeps the default blue. |
| **Process Home** | Working directory used by NomaUBL during processing (e.g. `/app/nomaubl/process`). |


The path fields — *Process Home*, the directories below and the *Server log file* of *Server log* — carry the placeholder button `{ }` (*Insert…*): it lists `%APP_HOME%`, `%ENV%` and `%PROCESS_HOME%` and inserts the one picked at the cursor.

### File Paths

| Field | Description |
|---|---|
| **Input Directory** | Where new documents to process are dropped (XML spools, attachments…). |
| **Process Directory** | Where in-flight files live during processing. |
| **Temp Directory** | Scratch space for temporary artefacts. |
| **Single Output Dir** | Output directory for documents processed in *single* mode. |
| **Bursting Directory** | Output directory for documents produced by *bursting* mode (one file per invoice). |
| **Errors Directory** | Where a file that fails processing is moved. During a directory run, moving the failed file aside stops a repeated scan from retrying the same file endlessly. Blank = the file stays in place. |

---

## Processing \{#processing\}

### XSL Paths

| Field | Description |
|---|---|
| **XDO Config** | Path to the BI Publisher `xdo.cfg` configuration file used during PDF generation. |

### Options

| Field | Values | Description |
|---|---|---|
| **Update DB** | `Y` / `N` | When `Y`, processing runs persist their results to the database. Set to `N` only for dry runs / debugging. |
| **Max threads** | *(blank = all cores)* | Caps how many invoices are processed at once. An XML-spool template can process its whole input folder in a single **parallel** pass — much faster on a folder of thousands of single-invoice files, and used the same way by a scheduled scan, an on-demand run and the command-line batch. Each file stays its own unit (name, source archive and traceability kept) and one file's failure doesn't stop the others. Set a value to keep headroom for other services on a shared host; leave it blank to use every available core. UBL templates and per-job (BIP) processing are unaffected. It also bounds the bulk reprocess, which runs one batch per template. |
| **`debugProfile`** | `Y` / `N` | When `Y`, every processing run writes **per-step timing rows** to `F564237` covering each pipeline stage: header parsing, lines parsing, validation, UBL emit, PA send. The rows surface on the [IT dashboard](../../application/tech-dashboard.md) — the *Live process events* tail flags them with their step name, and the *Template processing time* widget breaks the average down by stage. Leave at `N` in production; flip to `Y` for the duration of a batch run when triaging a slow pipeline. Disable once the slow stage is identified — the extra rows inflate `F564237` quickly under load. |

### Ghostscript

| Field | Description |
|---|---|
| **GS Command** | Full Ghostscript command line used for PDF post-processing (e.g. `gs -dBATCH ...`). Multi-line values are accepted. |

---

## Server log \{#server-log\}

### Server log

| Field | Default | Description |
|---|---|---|
| **Server log file** | *(blank = automatic)* | File read by the [Server log](../../application/diagnostics/server-log.md) view. Blank = the file the launcher redirects the server output to (`nomaubl-<env>.log`); set it when the server runs under another launcher. |
| **Log size cap (MB)** | `100` | Above this size the live log is copied to `.1` and truncated in place, the older copies being shifted. The launcher keeps writing to the same file. `0` = never rotate. |
| **Log files kept** | `5` | Rotated copies kept next to the log. |
| **Log repeat window (s)** | `600` | A WARN or ERROR line identical to one written within this window is counted, not written; one summary line follows with the count. `0` = off. |
| **Log levels** | *(blank = everything)* | Minimum level per module — `DEBUG`, `INFO`, `WARN`, `ERROR` — as `MODULE=LEVEL` pairs separated by commas; `*` stands for all other modules (e.g. `STATUS=WARN, API=INFO, *=INFO`). |

The rotation, the repeat suppression and the levels apply in server mode only; a command-line run writes to its own output. For a PA code missing from the status catalogue or an invoice unknown to NomaUBL, the status poll writes no warning per event: the run ends with one line per code, with its count and a sample invoice, and the unmapped codes are listed by the configuration check of the [Tech dashboard](../../application/tech-dashboard.md).

---

## PDF rendering \{#pdf\}

### PDF

| Field | Description |
|---|---|
| **Logo path** | Path to the company logo drawn at the top of the supplier block when a PDF template has *Show logo* on (see [PDF Templates](../../management/pdf-templates.md)). Accepts the path variables `%APP_HOME%`, `%ENV%`, `%PROCESS_HOME%`, `%KCO%`, `%DOC%`, `%DCT%` and any `{{token}}` from the invoice catalogue — e.g. `%APP_HOME%/logos/{{kco}}.png`, so each company resolves to its own logo. A `{ }` button opens a searchable token list. PNG, JPG and GIF are supported. |
| **Logo offset X (pt)** | Horizontal shift of the logo, in points, to absorb whitespace baked into the source image. Default `0`. |
| **Logo width (pt)** / **Logo height (pt)** | Box the logo is scaled to fit, in points: ratio kept, enlarged when the image is smaller; one dimension alone lets the other follow the image. Blank = the previous cap of 200 × 80 points, without enlarging. The visual builder preview uses the same size as the produced PDF. |

---

## Email \{#email\}

Configures the outbound mail server NomaUBL uses to send notifications, digests and invoices by email.

### SMTP Server

| Field | Description |
|---|---|
| **Host** | SMTP host (e.g. `smtp.example.com`). |
| **Port** | SMTP port (typically `587` for STARTTLS, `465` for implicit SSL, `25` plain). |
| **TLS (STARTTLS)** | `Y` / `N` — upgrade the connection to TLS via `STARTTLS`. |
| **SSL** | `Y` / `N` — open the connection in implicit SSL mode (rare in modern SMTP, mutually exclusive with STARTTLS). |

### SMTP Credentials

| Field | Description |
|---|---|
| **Username** | SMTP authentication user. |
| **Password** | SMTP authentication password. |

### Sender

| Field | Description |
|---|---|
| **From address** | Default `From:` address on outbound mail (e.g. `facturation@example.com`). |

### Test environment \{#invoice-email-redirect\}

| Field | Description |
|---|---|
| **Redirect invoice emails to** | On a test environment, every invoice sent by email goes to this address instead of the buyer's, the buyer's address shown in the subject. Blank in production. |

The invoices are sent by email for the [document types](./document-types.md) with *Email* ticked; their subject and body are set under [E-invoicing › Email](./einvoicing.md#email).

---

## AI assistant \{#ai\}

Settings of NomaUBL's link to Anthropic's models. The **API Key**, the **Model** and **Max output tokens** serve the mapping the [XSL editor](../../ubl-tools/xsl-editor.md) asks NomaUBL to propose; the documentation, the playbooks and the data tools serve [Claude (MCP)](../../application/claude-mcp.md) when the MCP endpoint is on. *System Prompt* and *Custom Tools* apply to the answers of NomaUBL's chat route (`/api/ai/chat`) only; the mapping proposal ignores them. The assistant of the screens is described in [AI capabilities](../../application/ai-capabilities.md).

### Anthropic AI

| Field | Description |
|---|---|
| **API Key** | Anthropic API key. Without a valid key, NomaUBL calls no model. |
| **Model** | Model NomaUBL calls, unless the request names another one. Default *Sonnet 5.5*; Opus, Fable and Haiku are also offered. |
| **Max output tokens** | Length cap of one answer, from `1024` to `32000` (default `8192`). |

### Documentation

| Field | Description |
|---|---|
| **Source** | `llms` *(default)*: the documentation file is downloaded and searched on this server. `sitemap`: the model fetches the pages itself. |
| **llms-full.txt URL** | English pages (default `https://docs.nomana-it.fr/llms-full.txt`). Refreshed every 6 hours; a URL, a local path or a `file:` URL. If it cannot be reached at start, the copy bundled in the application is used. |
| **llms-full.fr.txt URL** | French pages, used when the interface is in French (default `https://docs.nomana-it.fr/llms-full.fr.txt`, also used when the field is blank). When the French file cannot be loaded, the assistant falls back to the English pages. |
| **Section** | Part of the file to index (its `# === … ===` header, e.g. `NomaUBL`). Blank = the whole file. |

### Playbooks

| Field | Description |
|---|---|
| **Custom playbooks** | Diagnostic procedures the assistant loads on demand, one per `## name` heading. A built-in name — `refused-invoice`, `missing-invoice`, `ereporting-error`, `status-not-updated` — replaces the built-in procedure. |

### Assistant behaviour

| Field | Description |
|---|---|
| **System Prompt** | Optional prompt used in place of the built-in NomaUBL prompt. Empty = the built-in prompt. |
| **Allowed Doc Domains** / **Docs Sitemap URL** / **Docs Path Prefix** | *Sitemap* mode only: domains the model may fetch, sitemap address (cached 6 hours), prefix of the entries kept. |
| **Custom Tools** | Read-only tools on this instance's data (invoices, errors, history, dashboards, server log, settings with secrets masked, sample files and mapping) for the chat route's answers. `N`: the documentation only. Claude over MCP has its own switch, *MCP endpoint*, below. |
| **AI usage kept (days)** | How long the record of the [AI usage](../../application/diagnostics/ai-usage.md) view is kept. Blank = 90. |

### MCP server

| Field | Description |
|---|---|
| **MCP endpoint** | `N` by default. `Y`: Claude Desktop, Claude Code and a claude.ai connector use this instance's tools at `/mcp`, as a user whose role has *MCP access* — see [Claude (MCP)](../../application/claude-mcp.md). |
| **Allow changes over MCP** | `N` by default: read only. `Y`: Claude may save analyses, mappings and documents when the user asks — see [Changes](../../application/claude-mcp.md#changes). |

What these settings let out of the instance is described on [Data sent to Anthropic](../../application/ai-data-sent.md).

The **TLS / corporate proxy** group holds a custom truststore path and password, and *Disable TLS validation* for a short diagnosis only.

---

## Job defaults \{#job-defaults\}

<a id="tab-7--job-defaults"></a>

Settings shared by the background jobs. The jobs themselves — intervals, daily times, batch document jobs, digests, auto-retries and lifecycle checks — are managed on **Sync → [Scheduled jobs](../../sync/scheduled-jobs/overview.md)**; saving there reloads the schedules at once.

### Quiet window \{#quiet-window\}

| Field | Description |
|---|---|
| **Quiet window from / to (HH:mm)** | A daily window during which both PA pollers (import poll and status retrieval) skip their runs automatically — set it over a send campaign so per-invoice import polls don't pile up while the PA is integrating the batch. May cross midnight; leave both empty to disable. It applies without a restart and shows on the IT dashboard's *Scheduler* card, highlighted while active. |

### Bulk Send \{#bulk-send\}

Defaults for every bulk send to the PA — *Send all waiting* and *Resend all* on the [IT dashboard](../../application/tech-dashboard.md), the [invoice-list bulk resend](../../application/invoices.md#bulk-resend), and the `-send-waiting` CLI. Each nightly [Auto-Retry](../../sync/scheduled-jobs/auto-retry.md) routine can override them on its own row.

| Field | Description |
|---|---|
| **Parallel workers** | *(default `4`)* How many invoices are sent to the PA at the same time. Set `1` for sequential sending. |
| **Delay per worker (ms)** | *(default `100`)* Pause each worker waits between two calls, to stay inside the PA's rate budget. |

### Retention \{#retention\}

Database rows kept per store by the daily **Retention purge** job. Off by default: nothing is deleted until a number of days is set, except the notifications, which keep their 90 days, so an upgrade deletes nothing by itself. The server log file is bounded separately ([Server log](#server-log)).

| Field | Default | Description |
|---|---|---|
| **Processing log (days)** | `0` | Per-file START / END / error rows of the runtime log (`F564237`). Empty or `0` = keep forever; suggested `180`. |
| **Step timings (days)** | `0` | Per-step timing rows written by `debugProfile` (`F564237`). Suggested `30`. |
| **Job runs (days)** | `0` | Run rows of the scheduled jobs (`F564237`). Suggested `90`. |
| **Validation errors of finished invoices (days)** | `0` | Errors (`F564236`) of invoices in a terminal status (completed, deposited, refused…). Suggested `365`. |
| **Notifications (days)** | `90` | Inbox notifications (`F564253`). Empty = 90 days; `0` = keep forever. |

Before setting a value, the **Count only** button of the Retention purge job (or `java -jar nomaubl.jar -purge <configFile> --dry-run`) reports what each store would lose with the saved values.

### Several servers \{#several-servers\}

| Field | Description |
|---|---|
| **Run the jobs on one server only** | `N` *(default)* / `Y`. For servers sharing this database: the scheduled jobs and the polling command lines (`-fetch-import`, `-fetch-status`, `-fetch-received`, `-ereporting`, `-ereporting-status`, `-cdar-payments`, `-cdar-status`, `-watch-folders`, `-send-waiting`, `-fetch-all` — see [Command line](../../management/command-line.md#cdar)) run on one of them; the others wait, and one of them takes over within two minutes if it stops, from where the jobs had got to — the progress marks never go back. The same cron line can therefore be set on every server. Before turning it off, switch the jobs off on the other servers. |

With `Y`, the [Scheduled jobs](../../sync/scheduled-jobs/overview.md#several-servers) page says which server runs the jobs, a batch can still run on every server, and a command line takes `--every-server` to run anyway — see [Command line](../../management/command-line.md#every-server). The hub's Administration moves the jobs to another server and its sync then carries which jobs run and how often — see [Hub](../../installation/hub.md#one-server).

### BIP print queue \{#bip-print-queue\}

| Field | Description |
|---|---|
| **BIP Lookback (days)** | Date floor on the BIP scan. `0` = no floor — every job after the watermark is eligible. `N > 0` = only jobs updated in the last N days. Handy on a first install or after a long gap, to skip years of history rather than walking the whole queue. Applies to the manual scan, the scheduled batch and the `nomaubl -fetch-all` command. *(BIP / JDE-specific.)* |

**BI Publisher watermarks** (*Jobs & inbound*) hold one mark **per JD Edwards execution host** (`RJRPDEXHST`), one line per host: **Host**, **Last job number**, **Completed on**. The mark tracks each host by **job completion time**, not by job number — a job number is assigned at submission, so a long-running job that finishes after a shorter, higher-numbered one could otherwise fall below the mark and never be fetched. The job number is used only while no completion time is set; the first batch after an upgrade fills it, and it can be changed or emptied. Add each host with its starting number, or click **Take the last jobs from JD Edwards**: after a confirmation, it reads the last BI Publisher job of each JD Edwards host and saves it as that host's mark, adding the hosts not listed yet. From then on the marks advance after each job, so an interrupted batch resumes exactly where it stopped. **Only the hosts listed are scanned.** *(BIP / JDE-specific.)*

**Reports running in subsystem.** A report running in subsystem keeps the same job number until it is restarted, and each trigger adds an entry to the print queue under that number. The scheduled batch picks up every trigger, each as its own batch: the first batch of a job number is named `report_version_job`, the following ones `report_version_job-entry`, the entry being the report definition job number (`RJRPDJBNBR`). The host must be scanned by completion date, which is the case once its first scheduled batch has run. *(BIP / JDE-specific.)*

---

## License \{#license\}

### License

| Field | Description |
|---|---|
| **License Key** | Full NomaUBL license key. **Without a valid key, the *Navigation*, *Synchronisation* and *UBL* menus are disabled.** |

Under the field, a line shows what the **saved** key gives — *Saved key: customer · plan · expires on … (n days left) · n users*, with *no expiry* or *unlimited users* when the licence sets none — or *Restricted:* followed by the reason the key is refused (no key, invalid format or signature, expired key).

| Topic | Behaviour |
|---|---|
| **Expiry** | From 30 days before the expiry, a banner reminds the users who have the Settings access: *The licence expires on … (n days left). Renew it to keep the full application.* |
| **User limit** | A licence may set a maximum number of enabled accounts. Once it is reached, creating a user, enabling a disabled one and the automatic creation of an account at a first SSO sign-in are refused; the accounts already enabled keep working. The [users list](../security/users.md) shows the enabled accounts against the limit. |
| **Usage report** | Once a day the server sends the licence tool, with the licence key, the number of invoices per month, the number of enabled accounts, the environment name and the version — no invoice content, no user name. It is the *Licence usage report* job of the [Scheduled jobs](../../sync/scheduled-jobs/overview.md#usage-report) page. |

---

## Authentication \{#authentication\}

<a id="tab-9--authentication"></a>

### Authentication

| Field | Description |
|---|---|
| **Enable Authentication** | `Y` / `N` — turn on password-based user login. When `N`, NomaUBL runs without a login wall (typically dev / on-prem behind a corporate VPN). |
| **Auth Mode** | `internal` / `oidc` / `both` — drives the login screen. `internal` *(default)* keeps the local username + password form. `oidc` switches to a single-sign-on button only. `both` shows the SSO button above the local form, so operators with a database account can still sign in if the IdP is unavailable. The SSO side is set in [Single sign-on (OIDC)](./oidc.md). |
| **Public address** | Address the users reach this instance at (`https://nomaubl.example.com`): the password reset links and [Claude's sign-in](../../application/claude-mcp.md#connect) use it. Blank = the address of the request. Set it behind a reverse proxy. Behind the [hub](../../installation/hub.md), blank is enough: the links carry the environment's path; a set address includes it (`https://server/prod`). |
| **Session Timeout (minutes)** | How long an authenticated user session remains valid. Default `480` (8 hours). |
| **Acting user secret** | Secret shared with an application allowed to act for a user — a role with the **Act for a user** right ([Roles](../security/roles.md#features)); the screens need it so that each call is made as the signed-in user ([Every call as the signed-in user](../../installation/application.md#acting-user)). Blank = off. |

:::info[Self-service password reset]
With **Auth Mode = `internal`** (or `both`), the login screen offers a *Forgot password?* link. The user is prompted for both username and email; if they match an active account that has a local password, a one-shot link valid 60 minutes is sent to the email on file. An account that signs in through single sign-on only gets no link, and the screen answers the same, so nothing tells which kind of account it is. The link lands on a dedicated page that lets the user choose a new password.

Requires the [Email](#email) settings. Tokens are stored in `F564255` (see [Database tables](../../references/database-tables.md#f564255--password-reset-tokens)) and expire after a single use.
:::

---

## Navigation & lists \{#periods\}

**Navigation & lists** (*Views & UI*) holds the start page (`startPage`), the navigation (`navAutoCollapse`), the default periods (`defaultPeriod`, `defaultPeriod.<view>`), the default sizes of the lists (`defaultPageSize`, `defaultMaxRows`) and the dashboard cache (`dashboardCacheMinutes`) — what each drives is on [Navigation and lists](../default-periods.md).

---

## Tips & best practices

- **Set Environment and Theme colour.** The `%ENV%` placeholder lets one configuration roll forward from `demo` to `PD` without editing every path, and a distinct colour per environment avoids working on production by mistake.
- **Bound the server log before going live.** The defaults (100 MB, 5 copies) suit most servers; add `STATUS=WARN` to the levels when the status poll is verbose.
- **Turn the retention on once the volumes are known.** Start with the suggested values, run *Count only*, then enable the purge job.
- **License gates the runtime.** If the Navigation, Synchronisation and UBL menus are disabled, check the License Key first.
- **Redirect invoice emails on a test environment.** Fill *Redirect invoice emails to* before ticking *Email* on a document type there.
- **Point the documentation at the French pages** for French-speaking users: fill *llms-full.fr.txt URL*.
