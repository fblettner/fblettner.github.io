---
title: Daily Digest
description: "NomaUBL Sync → Scheduled jobs → Digest: a recurring e-mail of the integration errors, of every archived invoice, of a saved Explorer analysis or dashboard, or of the Billing overview or Statistics — each digest with its time, its window, its recipients, its severities and column filters, tried without sending or sent now."
keywords: [NomaUBL, daily digest, integration errors, email, Excel attachment, PDF, recurring, scheduler, lookback window, severity filter, column filters, billing overview, statistics, Explorer, company, activity, business unit, JD Edwards, SAP, NetSuite, custom ERP]
---

# Daily Digest

A **Digest** job sends, at a set time, an e-mail of what happened over the last days: the integration errors with the full event list attached as an Excel file, every archived invoice, a saved [Explorer](../../application/explorer.md) analysis or dashboard, or the figures of the [Billing overview](../../application/billing-overview.md) or [Statistics](../../application/statistics.md). Instead of asking a team to open NomaUBL every morning, the digest pushes the day's cut to their inbox. Several digests can coexist so different teams receive different cuts of the same data — the accounting team for company `00001`, the operations team for activity `Central`, the on-call team for everything of severity `FATAL`.

Open it from **Sync → Scheduled jobs**: **Change its settings** on a job of kind *Digest*, or **New job → Digest** to create one. **Save and apply** reloads the schedules at once — no server restart.

The digest works the same whatever the source system — JD Edwards, SAP, NetSuite or a custom ERP: the errors come from the validation pipeline and are stored in `F564236`.

---

## At a glance

<svg viewBox="0 0 1320 480" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="dgs-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="dgs-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="dgs-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="dgs-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="392" rx="14" fill="url(#dgs-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Digest · ops-digest</text>
  <text x="240" y="78" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DESCRIPTION</text>
  <rect x="240" y="84" width="520" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="98.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Integration errors of the night</text>
  <text x="240" y="126" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">REPORT</text>
  <rect x="240" y="132" width="250" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="146.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Integration errors ▾</text>
  <text x="240" y="174" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">E-MAIL ADDRESSES</text>
  <rect x="240" y="180" width="520" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="194.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">ops@example.com; it@example.com</text>
  <text x="240" y="222" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SUBJECT</text>
  <rect x="240" y="228" width="520" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="242.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">NomaUBL daily digest — &#123;date&#125;</text>
  <text x="240" y="270" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SEVERITIES</text>
  <rect x="240" y="279" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M242.5,284.5 L244.8,286.8 L248.8,282" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="257" y="288" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">FATAL</text>
  <rect x="299.6" y="279" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M302.1,284.5 L304.40000000000003,286.8 L308.40000000000003,282" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="316.6" y="288" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">ERROR</text>
  <rect x="359.20000000000005" y="279" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="376.20000000000005" y="288" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">WARNING</text>
  <rect x="429.44000000000005" y="279" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="446.44000000000005" y="288" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">INFO</text>
  <text x="240" y="316" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">COLUMN FILTERS</text>
  <rect x="240" y="322" width="150" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="336.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">KCO</text>
  <rect x="398" y="322" width="120" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="408" y="336.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">00001</text>
  <rect x="530" y="322" width="100" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="580.0" y="336.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Add a filter</text>
  <line x1="776" y1="70" x2="776" y2="350" stroke="#1f2937" strokeWidth="1"/>
  <rect x="790" y="77" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M792.5,82.5 L794.8,84.8 L798.8,80" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="807" y="86" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Active</text>
  <rect x="790" y="99" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M792.5,104.5 L794.8,106.8 L798.8,102" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="807" y="108" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Sent even when there is nothing</text>
  <text x="790" y="136" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">WHEN</text>
  <text x="790" y="158" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Every day at</text>
  <rect x="970" y="145" width="70" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="980" y="159.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">06:00</text>
  <text x="790" y="184" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Only on day of the month</text>
  <rect x="970" y="171" width="40" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="980" y="185.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">—</text>
  <text x="790" y="210" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Report over the last</text>
  <rect x="970" y="197" width="40" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="980" y="211.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">2</text>
  <text x="1016" y="210" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">days</text>
  <rect x="790" y="228" width="270" height="60" rx="10" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="802" y="248" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Every day at 06:00, “Integration errors”</text>
  <text x="802" y="262" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">over the last 2 day(s) is sent to</text>
  <text x="802" y="276" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">ops@example.com; it@example.com.</text>
  <line x1="240" y1="362" x2="1080" y2="362" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="374" width="55" height="22" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="267.5" y="388.5" fill="#f87171" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Delete</text>
  <rect x="303" y="374" width="122" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="364.0" y="388.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Try (nothing sent)</text>
  <rect x="433" y="374" width="66" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="466.0" y="388.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Send now</text>
  <rect x="830" y="374" width="80" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="870.0" y="388.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Cancel</text>
  <rect x="920" y="374" width="160" height="22" rx="5" fill="url(#dgs-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1000.0" y="388.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save and apply</text>
  <rect x="20" y="120" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Report</text>
  <text x="30" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">errors, invoices, Explorer, overview…</text>
  <line x1="200" y1="137.0" x2="240" y2="143" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgs-arrow)"/>
  <rect x="20" y="190" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="205" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Recipients</text>
  <text x="30" y="218" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">separated by , or ;</text>
  <line x1="200" y1="207.0" x2="240" y2="191" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgs-arrow)"/>
  <rect x="20" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Severities · filters</text>
  <text x="30" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">errors report only</text>
  <line x1="200" y1="307.0" x2="240" y2="300" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgs-arrow)"/>
  <rect x="1120" y="90" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="105" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Active</text>
  <text x="1130" y="118" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">and sent even when empty</text>
  <line x1="1120" y1="107.0" x2="850" y2="96" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgs-arrow)"/>
  <rect x="1120" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">When</text>
  <text x="1130" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">daily or monthly · window</text>
  <line x1="1120" y1="177.0" x2="1040" y2="158" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgs-arrow)"/>
  <rect x="1120" y="240" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="255" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The sentence</text>
  <text x="1130" y="268" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">what the job will do</text>
  <line x1="1120" y1="257.0" x2="1060" y2="258" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgs-arrow)"/>
  <rect x="20" y="430" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="445" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Try · Send now</text>
  <text x="30" y="458" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the digest as saved</text>
  <line x1="200" y1="447.0" x2="420" y2="397" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgs-arrow)"/>
</svg>

---

## Digest fields

The editor reads like a sentence: the report, its recipients and its e-mail on the left; whether it runs, when and over which window on the side; under them, the sentence saying it — *Every day at 06:00, “Integration errors” over the last 2 day(s) is sent to ops@example.com.*

### Report and recipients

| Field | Default | What |
|---|---|---|
| **Name** | — | Given when the digest is created (**New job**): letters, digits, `-` and `_`. |
| **Description** | empty | Free text, shown in the editor. |
| **Report** | Integration errors | What the digest reports. **Integration errors** collects the failing events of [Integration events](../../application/diagnostics/integration-errors.md). **Every archived invoice** reports every archived invoice of the window, the spreadsheet carrying the [E-Documents](../../application/edocuments.md) columns — a daily archive extract. **A saved analysis (Explorer)** and **A dashboard (Explorer)** send an analysis or a whole dashboard. **Billing overview** and **Statistics** send the figures of a [business dashboard](#business-dashboards). |
| **Analysis** / **Dashboard** | — | With an Explorer report: the analysis or dashboard to send. It is run over the window — its own period is replaced — and attached. |
| **Attachment** | Excel | With an Explorer report or a business dashboard: **Excel** or **PDF**, built on the server at send time. |
| **E-mail addresses** | — | One or more addresses, separated by `,` or `;`. Every address gets the same e-mail; create another digest for another cut. |
| **Subject** | `NomaUBL daily digest — {date}` | `{date}` is replaced by the day of the send. |
| **Text** | empty | An introduction written above the figures of the e-mail. |

### Severities and column filters

With the **Integration errors** report, **Severities** ticks `FATAL`, `ERROR`, `WARNING` and / or `INFO`; none ticked: every severity.

| Severity | When to use |
|---|---|
| `FATAL` | Critical pipeline aborts only — typically the on-call channel. |
| `ERROR` | The standard production set — Schematron failures, platform rejections. |
| `WARNING` | Lower-severity issues that do not block submission. |
| `INFO` | Verbose — diagnostic digests during an incident. |

With **Integration errors** or **Every archived invoice**, **Column filters** narrow the rows: each filter is a column and a value (**+ Add a filter**), an equality; together they all hold. A column appears once.

| Column | Example value | Common use |
|---|---|---|
| **Company** (`KCO`) | `00001` | One digest per company on a multi-company installation. |
| **Activity code** | `Stores`, `Central` | One digest per business activity. |
| **Source** | `EN16931`, `CIUSFR`, `XSD`, `UBL`, `INTEG` | The UBL-validation set to the template team, the integration set to operations. |
| **Rule** | `BR-CL-23`, `UBL_CREATION` | Watch a specific failing rule. |
| **Business unit** | `100` | Per business unit routing. |

### When

| Field | Default | What |
|---|---|---|
| **Active** | ticked | Unticked, the digest is kept but skipped at send time — useful during a maintenance window. |
| **Sent even when there is nothing** | ticked | Ticked, an empty window still sends a short e-mail (no attachment): knowing the digest ran without failures is itself information. Hidden for the business dashboards, which are always sent. |
| **Every day at** | `06:00` | Time of the send, server time, in one field. |
| **Only on day of the month** | empty | `1` to `28` sends the digest on that day of the month only — `1` with *Last month* sends last month's overview on the 1st. Empty: every day. **Send now** ignores it. |
| **Report over the last … days** | `2` | The window: `1` = today, `2` = yesterday and today, `7` = the last week. |

### Business dashboards \{#business-dashboards\}

With **Billing overview** or **Statistics**, the digest sends the figures of the [Billing overview](../../application/billing-overview.md) or [Statistics](../../application/statistics.md) page; severities and column filters are hidden.

| Field | Default | What |
|---|---|---|
| **Period** | Last month | **Last month** (1st to last day of the previous month), **Month to date** (1st of the month to today) or **The days looked back**. Compared with the previous period of the same kind, as on the page. |
| **Invoices** | Sales | **Sales** or **Purchases**. |
| **As a role sees it** | Everything (no restriction) | The report shows what a user of this role sees: its companies and [row filters](../../configuration/security/roles.md). The role must grant the page; otherwise the run fails with a message naming the role. One digest per role sends each recipient group its own scope. |
| **Attachment** | Excel | **PDF** — the page's figures, charts and tables in the layout of the audit report — or **Excel** — one sheet per table. |

The attachment holds the sections of the page: for the Billing overview, the key figures with the previous period, the amount invoiced per month, what needs a decision, per company, per transaction type and, for sales, e-reporting; for Statistics, the key figures, the stages, the trend, the waiting time, the statuses and the detail by activity, status and reason. It is in French unless the instance language is English. The e-mail states the period and that the report is attached.

### Try and send now \{#try\}

**Try (nothing sent)** runs the digest **as saved** without sending it: to whom it would go, its subject, its text and its attachment (name and size) — or that nothing would be sent. **Send now** sends it at once to its recipients, after a confirmation, whatever the scheduled time; the window and the filters are those saved. Both use the saved digest: save first.

---

## What the email looks like

The body gives the text written in the digest, then the period and the counts:

```text title="Daily digest e-mail body"
Subject: NomaUBL daily digest — 2026-06-02

Period: 2026-06-01 → 2026-06-02 (2 days)

Events recorded: 7
Invoices affected: 3
  • FATAL   : 1
  • ERROR   : 6

Full event list attached (.xlsx).

— NomaUBL 2026-06-02 06:00
```

The attachment (`nomaubl-digest-<date>.xlsx`) carries every event of every invoice in scope, with the columns of [Integration events](../../application/diagnostics/integration-errors.md) by invoice.

When the window has **no errors**, the digest sends a short *No integration errors recorded in this window* body, without attachment — unless *Sent even when there is nothing* is unticked, in which case nothing is sent.

---

## How it runs

Each active digest is a job of the scheduler, fired once a day at its time (server time) and listed on [Scheduled jobs](./overview.md) with its last and next run.

| State | What |
|---|---|
| **Active** ticked | At its time, the digest collects the rows of its window, builds the attachment and sends the e-mail. The run and its outcome are kept in the job's [run history](./overview.md#runs). |
| **Active** unticked | The digest stays listed as **Off**; nothing is sent. |
| SMTP failure | The run ends in error, shown in the run history and in [Diagnostics → Failures](../../application/diagnostics/failures.md). **Send now** sends it again once the cause is fixed. |

The digest uses the SMTP settings of [System → Global](../../configuration/system/global.md) — the same SMTP as [notification rules](../../management/notification-rules.md). Check them before wiring a digest.

---

## Tips & best practices

- **One digest per team, not per recipient.** A single digest with three CC addresses costs less to maintain than three digests with one address each — the cuts are typically aligned by team, not by individual.
- **Keep the window short.** The default `2` days (yesterday and today) is usually right. A `7`-day window means re-reading the same errors every morning, which dilutes the signal.
- **Untick *Active* for maintenance windows.** Pausing a digest during a planned outage prevents a flood of expected errors from reaching the recipients. Re-enable when the window closes.
- **Try, then send now.** After creating or editing a digest, *Try (nothing sent)* shows the e-mail as it would go; *Send now* confirms the delivery before the next scheduled run.
- **Severity routing keeps the on-call clean.** A FATAL-only digest to the on-call channel + an ERROR digest to the production team is the typical setup — the on-call doesn't drown in Schematron noise.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| The digest's last run is in error. | SMTP rejection (authentication, relay refused, recipient bounce). | Open the job's [run history](./overview.md#runs) and read the error. Fix the [Global → SMTP](../../configuration/system/global.md) settings, then *Send now*. |
| The e-mail arrived without attachment. | The filters match nothing in the window. | Loosen one filter (e.g. drop the activity code) or widen the window; *Try (nothing sent)* to check. |
| The attachment contains errors older than the window. | The window selects **invoices** that have at least one error in it, then exports **every** error of those invoices — the same behaviour as [Integration events by invoice](../../application/diagnostics/integration-errors.md). This is intentional. | For a strict-window export, export the events from Integration events. |
| Two recipients get the same digest twice. | Two digests have overlapping recipient lists. | Review the digests on Scheduled jobs; merge them. |
| The digest fires at an unexpected hour. | The time is the server's. | Set *Every day at* in the server's time. |

---

## What's next

- [Integration events](../../application/diagnostics/integration-errors.md) — the screen the digest summarises; same data, interactive triage.
- [Notification rules](../../management/notification-rules.md) — per-invoice e-mails; useful when latency matters more than the daily roll-up.
- [System → Global → SMTP](../../configuration/system/global.md) — the outbound SMTP the digest uses.
- [Scheduled jobs](./overview.md) — the digest's state, last run and run history.
