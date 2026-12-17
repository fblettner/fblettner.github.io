---
title: Audit report
description: "Audit the electronic invoicing of a period from the NomaUBL tables — executive summary compared with the previous period, volumes, situation by status, backlog, lifecycle and delays, errors and their handling, operations and consistency checks — as a PDF or Markdown file, in French or English."
keywords: [NomaUBL, audit report, e-invoicing audit, period report, KPI, deposit rate, first-pass validation, rejections, refusals, backlog, delays, consistency checks, integrity checks, PDF, Markdown, JD Edwards, SAP, NetSuite, custom ERP]
---

# Audit report

The **Audit report** measures how the electronic invoicing of a period went: how many invoices were processed, deposited, approved, rejected or refused, what is still waiting for an action, how long each step took, which errors occurred and how they were handled. The figures come **only from the NomaUBL tables** at the time of generation; the platform is not queried.

The report is short whatever the volume — it lists no individual invoice — so it can be sent as is to a finance manager, an auditor or a steering committee. It applies to every source system (JD Edwards, SAP, NetSuite or a custom ERP).

Access: **Reports → Audit report**.

---

## At a glance

<svg viewBox="0 0 1200 476" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="rpa-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="rpa-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="rpa-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="rpa-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="426" rx="14" fill="url(#rpa-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <rect x="240" y="80" width="720" height="162" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Audit report</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">A period audited from NomaUBL's tables: key figures against the previous period, volumes, statuses, errors.</text>
  <text x="252" y="100" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">SETTINGS</text>
  <rect x="842" y="88" width="106" height="22" rx="5" fill="url(#rpa-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="895.0" y="102.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Make the report</text>
  <line x1="240" y1="112" x2="960" y2="112" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="132" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PERIOD</text>
  <rect x="252" y="138" width="130" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="262" y="152.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Last month ▾</text>
  <text x="400" y="132" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DATE</text>
  <rect x="400" y="137" width="188" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="401" y="138" width="107" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="454.5" y="152.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Issue date (BT-2)</text>
  <line x1="509" y1="142" x2="509" y2="156" stroke="#334155" strokeWidth="1"/>
  <text x="548.5" y="152.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Last update</text>
  <text x="602" y="132" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DIRECTION</text>
  <rect x="602" y="137" width="162" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="603" y="138" width="42" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="624.0" y="152.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Both</text>
  <line x1="646" y1="142" x2="646" y2="156" stroke="#334155" strokeWidth="1"/>
  <text x="673.0" y="152.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Issued</text>
  <line x1="700" y1="142" x2="700" y2="156" stroke="#334155" strokeWidth="1"/>
  <text x="732.0" y="152.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Received</text>
  <text x="778" y="132" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">COMPANY</text>
  <rect x="778" y="138" width="170" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="788" y="152.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">All companies ▾</text>
  <text x="252" y="182" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LANGUAGE</text>
  <rect x="252" y="187" width="123" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="284.0" y="202.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Français</text>
  <rect x="317" y="188" width="57" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="345.5" y="202.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">English</text>
  <text x="395" y="182" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FORMAT</text>
  <rect x="395" y="187" width="103" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="396" y="188" width="37" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="414.5" y="202.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">PDF</text>
  <line x1="434" y1="192" x2="434" y2="206" stroke="#334155" strokeWidth="1"/>
  <text x="466.0" y="202.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Markdown</text>
  <rect x="252" y="219" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="269" y="228" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Also run the integrity checks against JD Edwards (slower)</text>
  <text x="240" y="264" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">SECTIONS</text>
  <text x="240" y="282" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">8 of 8 ticked   All   None</text>
  <rect x="240.0" y="292" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="250.0" y="300" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M252.5,305.5 L254.8,307.8 L258.8,303" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="267.0" y="309" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Executive summary</text>
  <text x="267.0" y="324" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Key figures compared with the previous period</text>
  <rect x="482.7" y="292" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="492.66666666666663" y="300" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M495.16666666666663,305.5 L497.46666666666664,307.8 L501.46666666666664,303" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="509.66666666666663" y="309" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Volumes</text>
  <text x="509.66666666666663" y="324" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Per activity, company, document, type</text>
  <rect x="725.3" y="292" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="735.3333333333333" y="300" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M737.8333333333333,305.5 L740.1333333333332,307.8 L744.1333333333332,303" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="752.3333333333333" y="309" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Situation by status</text>
  <text x="752.3333333333333" y="324" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Current status at generation time</text>
  <rect x="240.0" y="340" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="250.0" y="348" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M252.5,353.5 L254.8,355.8 L258.8,351" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="267.0" y="357" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Backlog, all periods</text>
  <text x="267.0" y="372" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">What remains to handle</text>
  <rect x="482.7" y="340" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="492.66666666666663" y="348" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M495.16666666666663,353.5 L497.46666666666664,355.8 L501.46666666666664,351" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="509.66666666666663" y="357" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Lifecycle and delays</text>
  <text x="509.66666666666663" y="372" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Milestones and delays between steps</text>
  <rect x="725.3" y="340" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="735.3333333333333" y="348" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M737.8333333333333,353.5 L740.1333333333332,355.8 L744.1333333333332,351" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="752.3333333333333" y="357" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Errors and handling</text>
  <text x="752.3333333333333" y="372" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Findings, rejections, failures</text>
  <rect x="240.0" y="388" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="250.0" y="396" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M252.5,401.5 L254.8,403.8 L258.8,399" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="267.0" y="405" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Operations over the period</text>
  <text x="267.0" y="420" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Jobs, files, notifications, e-reporting</text>
  <rect x="482.7" y="388" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="492.66666666666663" y="396" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M495.16666666666663,401.5 L497.46666666666664,403.8 L501.46666666666664,399" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="509.66666666666663" y="405" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Consistency checks</text>
  <text x="509.66666666666663" y="420" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Between the tables, optionally JD Edwards</text>
  <rect x="20" y="90" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="105" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Settings</text>
  <text x="30" y="118" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">what the report covers</text>
  <line x1="200" y1="107.0" x2="240" y2="100" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rpa-arrow)"/>
  <rect x="20" y="210" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="225" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Language and format</text>
  <text x="30" y="238" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">PDF, or Markdown read here</text>
  <line x1="200" y1="227.0" x2="252" y2="199" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rpa-arrow)"/>
  <rect x="20" y="304" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="319" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Sections as cards</text>
  <text x="30" y="332" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">All / None, a line on each</text>
  <line x1="200" y1="321.0" x2="240" y2="324" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rpa-arrow)"/>
  <rect x="1000" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Make the report</text>
  <text x="1010" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">followed step by step</text>
  <line x1="1000" y1="97.0" x2="948" y2="99" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rpa-arrow)"/>
  <rect x="1000" y="218" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="233" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Option</text>
  <text x="1010" y="246" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">shown when its section is ticked</text>
  <line x1="1000" y1="235.0" x2="948" y2="224" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rpa-arrow)"/>
</svg>

The page shows the **Settings**, with **Make the report**, then the **Sections**.

| Control | Description |
|---|---|
| **Period** | The period picker, **Last month** by default. Compared with the previous period of the same kind: a month with the previous month, other dates with the same number of days just before. |
| **Date** | **Issue date (BT-2)** *(default)* — an invoice belongs to the period by its issue date — or **Last update**. Statuses and amounts are always those of the generation day. |
| **Direction** | **Both** *(default)*, **Issued** or **Received**. |
| **Company** | **All companies** *(default)*, or one company. |
| **Language** | **Français** or **English**; defaults to the interface language. |
| **Format** | **PDF** *(default)* or **Markdown**. |
| **Sections** | One card per section with a line on what it holds, all ticked by default; the header gives the count (`8 of 8 ticked`) and the **All** / **None** links. At least one section is needed. |
| **Also run the integrity checks against JD Edwards (slower)** | Shown while *Consistency checks* is ticked. Runs the checks configured under [Integrity reports](../../configuration/system/integrity-reports.md) on the period and adds their discrepancy counts. Each check queries the source system. |
| **Make the report** | Starts the generation **in NomaUBL's background** and follows it: the page names the step being made (`step — done / total`). At the end the file is downloaded — *Download again* keeps it at hand — and NomaUBL keeps a copy in its reports folder (`<appHome>/<env>/reports/nomaubl-audit-<date>-<time>.pdf` or `.md`). A Markdown report is also shown in the page. |

---

## Sections

### Scope

Environment, period and comparison period, date basis, companies, direction, generation date and author, release, and the tables read: invoice header (status and amounts), archive, VAT breakdown, lifecycle, validation findings.

### Executive summary

The key figures of the period next to the previous period and the variation:

| Indicator | Meaning |
|---|---|
| **Invoices processed** | Invoices of the period, whatever their status. |
| **Not sent to the platform** | Invoices whose transaction type is configured not to be sent (B2C, international… per [Document types](../../configuration/system/document-types.md)). |
| **Deposited on the platform** | Invoices whose current status comes from the platform (`200` and following). The **deposit rate** is taken over the invoices **to send**. |
| **Deposited but not transmitted** | `200` with reason `NON_TRANSMISE`: the recipient is registered with no platform; the invoice has to be delivered through another channel. |
| **Approved / completed / paid**, **Refused (`210`)**, **Rejected (`213`)** | Outcomes of the period. |
| **To fix and resend** | `213`, `9905`, `9907`. |
| **Answer to the buyer expected** | `207`, `208`, `210`. |
| **In error today**, **Waiting for the platform (`9906`)**, **Excluded by rule (`9914`)**, **Received invoices** | States at generation time. |
| **Net and gross amounts deposited** | Totals BT-109 and BT-112 of the deposited invoices. |
| **First-pass validation** | Share of invoices validated without a fatal finding at their first run, taken from the lifecycle. |
| **Share in a terminal status** | Among the invoices to send. |
| **Delays** | Creation → deposit and deposit → first buyer status, median and 90th percentile. |
| **Send attempts, resends, send failure rate** | Every send ends in a failure (`9904`) or an acknowledgement (`9906`); the failure rate measures the platform's availability (HTTP 429, 503…). Resends include the automatic retries. |

A breakdown follows where every level adds up: not to send, to send, deposited (not transmitted, waiting for the next status, in progress at the platform, approved, rejected or refused), not deposited (validation, send or import failure, not sent yet, other). Then the **findings** in plain words — invoices in error not yet reviewed, deposited but not transmitted, to fix and resend, awaiting an answer to the buyer, failed e-reporting envelopes, backlog over all periods, resends, reprocesses and buyer-identifier fixes of the period.

### Volumes

The evolution inside the period — per day up to one month, per week up to six months, per month beyond — with the invoices, those to send, deposited and in error per bucket, and a chart. Then per **activity** (count, share, previous period, variation, amounts; deposit and error rates in a second table), per **company**, per **document**, per **transaction type** (with its send flag) and per **VAT category and rate** (base and VAT).

### Situation at generation time

The current status of the invoices of the period: code, label, catalogue groups, count, share, gross amount; the same per **family** (terminal, in progress, technical error, business error, excluded, other) with a donut chart; and the points of attention (waiting for the platform for more than 2 days, deposited but not transmitted, in error and not reviewed).

### Backlog, all periods

What still waits for an action **whatever its date**: invoices in error or refused not reviewed by customer service, waiting for the platform, deposited without being transmitted. Per status with the count older than 30 days, the reviewed count and the net amount; per company; per age (30 days or less, 31–90, 91–180, over 180) with a chart. The **Min invoice date** of the [e-invoicing settings](../../configuration/system/einvoicing.md) bounds these figures: older invoices are left out.

:::info[What « reviewed » means]
An invoice is *reviewed* once customer service has marked it handled in the invoice window. It leaves the backlog even if its status did not change (credit note issued outside NomaUBL, abandoned invoice, duplicate…).
:::

### Lifecycle and delays

The invoices of the period reaching each milestone for the first time — created, validated, validation failed, sent, deposited (first platform status), received, approved, refused, rejected, paid — per bucket with a chart; the delays creation → first send, first send → deposit, creation → deposit, deposit → first buyer status (median and 90th percentile, calendar days); then the action counters: send attempts and failures, resends, reprocesses (`9912`), buyer-identifier fixes.

### Errors and their handling

- **Validation findings by rule**: source (CIUS-FR, EXT-CTC-FR, CPRO-B2G, XSD, NomaUBL rules…), rule, level, findings, invoices, sample message; a chart of the most frequent rules and a per-source table of fatal findings and warnings. The findings of a reprocessed invoice are those of its last run.
- **Platform and buyer rejections and refusals**: status, reason code and label, events, invoices.
- **Send and import failures**: the 30 most frequent messages with their counts.
- **Handling**: invoices with an error in the period, resolved (status left the error statuses), still in error but reviewed, open for 7 days or less, 8 to 30 days, over 30 days; events per status; resends, reprocesses and fixes.

### Operations over the period

What the server did, independently of the invoice date: **scheduled job runs** (runs, errors, average and maximum duration, last outcome), **files processed and invoices integrated** per document with the previous period, **portal notifications** per rule, **e-reporting envelopes** per status. A failed envelope is flagged: its operations are not declared until it is fixed and filed again.

### Consistency checks

Each check counts the invoices that break a rule, for the period and over all periods; `0` means compliant.

| Check | What it finds |
|---|---|
| Platform status without platform identifier | The identifier is missing when the status was set by hand or by a status poll without an import confirmation. Not blocking. |
| Sent invoice without archived UBL | A sent invoice whose UBL is not stored. |
| Waiting for the platform for more than 2 days | Stale `9906`. |
| Duplicate invoice number within a company | Two invoices with the same number. |
| VAT total (BT-110) ≠ sum of the breakdown (BT-117) | Header against the stored VAT breakdown. |
| Net total (BT-109) ≠ sum of the lines (BT-131) | Header against the stored lines. |
| VAT breakdown with an amount but no rate (BT-119) | The invoice is declared with VAT and no rate. |
| To fix and resend without follow-up | `213`, `9905`, `9907` neither followed up nor reviewed. |
| Answer to the buyer expected without follow-up | `207`, `208`, `210` neither followed up nor reviewed; an internal credit note is mandatory for a refused invoice. |

With the integrity option, the **SQL integrity checks against JDE** follow, with their discrepancy count; the detail is under [Integrity checks](./overview.md#integrity). The lifecycle ordering and the platform events missing locally are left to the daily [lifecycle check](../../sync/scheduled-jobs/lifecycle-checks.md).

---

## PDF layout

Same layout as the [implementation report](./implementation-report.md): cover with environment, period, date, author and version; clickable table of contents; running header and footer; shaded reading notes; charts drawn in the PDF (bars per bucket and per activity, status-family donut, milestones per bucket, most frequent rules).

---

## Command line

```bash
java -jar nomaubl.jar -audit <configFile> [--from <yyyy-MM-dd> --to <yyyy-MM-dd>] \
     [--basis issue|update] [--kco a,b] [--direction I|R] [--lang fr|en] \
     [--format md|pdf] [--out <file>] [--date <label>] [--sections a,b,...] [--integrity]
```

Defaults: the previous month, every section, Markdown, French. See [Command line](../../management/command-line.md#audit).

The API runs the same report in the background: `POST /api/reports/audit/start` returns a job id, `GET /api/jobs/{id}` gives the current step, `GET /api/reports/audit/result/{jobId}` returns the file once.

---

## Access

The e-invoicing reader, operator and administrator roles, and the *Reader, every application* role, make the audit report. The figures cover every company, or the one picked. See [Roles](../../configuration/security/roles.md).

---

## Tips & best practices

- **Generate it on the first working day of the month** for the previous month: the default period is exactly that.
- **Read the backlog with the findings.** The summary covers the invoices of the period; the backlog shows what older periods still leave open.
- **Mark the invoices handled outside NomaUBL as reviewed.** A credit note issued directly in the ERP does not change the status of the original invoice; marking it reviewed keeps the backlog meaningful.
- **Set the Min invoice date after a go-live.** Test or migration invoices dated before the go-live then stay out of the all-periods figures.
- **Each step's duration is written to the server log.** On a large instance, the [Server log](../diagnostics/server-log.md) shows which section takes the time.
