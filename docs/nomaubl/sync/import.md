---
title: Platform import
description: "NomaUBL's platform import — confirm that invoices submitted to the Plateforme Agréée have actually been imported: the async import poll that updates each pending 9906 invoice to 10 (Deposited) or 9907 (PA rejected the import), run from Sync → Platform import or on a schedule."
keywords: [NomaUBL, sync, platform import, import, 9906, 9907, 10, Plateforme Agréée, async, polling, scheduled job, JD Edwards, SAP, NetSuite, custom ERP]
---

# Platform import

The **platform import** confirms that invoices submitted to the Plateforme Agréée have actually been imported on the platform's side. It is **not** the lifecycle status retrieval (see [Status retrieval](./retrieve-statuses.md)) but the **async import confirmation** that follows a successful submission.

When a platform imports invoices **asynchronously**, a successful submission only puts the invoice in a local `9906` (pending) status — the platform acknowledges receipt but defers the import itself. The platform import asks the platform about every `9906` invoice and updates the local status with the actual outcome.

Access: **Sync → Platform import**. The import applies whatever the source system — JD Edwards, SAP, NetSuite or a custom ERP —, since the platform's async import does not depend on the system that produced the invoice.

---

## At a glance

<svg viewBox="0 0 1200 386" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="pim-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="pim-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="pim-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="pim-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="332" rx="14" fill="url(#pim-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Platform import</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Asks the platform what became of the invoices NomaUBL sent and is waiting on (status 9906)…</text>
  <rect x="240" y="80" width="50" height="26" rx="5" fill="url(#pim-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="265.0" y="96.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">▶ Run</text>
  <rect x="240" y="124" width="720" height="92" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="144" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LOG</text>
  <rect x="290" y="134" width="58" height="15" rx="7.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="319.0" y="144.7" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">SUCCEEDED</text>
  <text x="254" y="166" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">08:00:01 INFO   nomaubl the platform import started (job)</text>
  <text x="254" y="182" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">08:00:04 INFO   PA · FA-2026-00123 · 9906 → 10</text>
  <text x="254" y="198" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">08:00:04 WARN   PA · FA-2026-00124 · 9906 → 9907</text>
  <text x="240" y="244" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PREVIOUS RUNS</text>
  <rect x="240" y="254" width="720" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="271.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">STARTED</text>
  <text x="400" y="271.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif"></text>
  <text x="540" y="271.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DURATION</text>
  <text x="650" y="271.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">BY</text>
  <text x="790" y="271.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif"></text>
  <rect x="240" y="286" width="720" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="302.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">10 min ago</text>
  <rect x="400" y="291.0" width="60" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="430.0" y="302.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Succeeded</text>
  <text x="540" y="302.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">3s</text>
  <text x="650" y="302.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">schedule</text>
  <text x="790" y="302.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif"></text>
  <rect x="240" y="316" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="332.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1 h ago</text>
  <rect x="400" y="321.0" width="46" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="423.0" y="332.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Failed</text>
  <text x="540" y="332.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">5s</text>
  <text x="650" y="332.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">JSMITH</text>
  <text x="790" y="332.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">… ended with 1 error(s)</text>
  <rect x="20" y="76" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="91" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Run</text>
  <text x="30" y="104" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">starts the import in NomaUBL</text>
  <line x1="200" y1="93.0" x2="240" y2="93" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pim-arrow)"/>
  <rect x="20" y="170" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Log of the run</text>
  <text x="30" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">its state, refreshed while running</text>
  <line x1="200" y1="187.0" x2="240" y2="154" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pim-arrow)"/>
  <rect x="1000" y="170" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">One line per invoice</text>
  <text x="1010" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">9906 → 10 or 9907</text>
  <line x1="1000" y1="187.0" x2="720" y2="182" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pim-arrow)"/>
  <rect x="1000" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Previous runs</text>
  <text x="1010" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">by hand or scheduled</text>
  <line x1="1000" y1="307.0" x2="960" y2="298" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pim-arrow)"/>
</svg>

---

## Run \{#run\}

**Sync → Platform import** opens the page of the job *Platform import*: **Run**, the **Log** of the run with its state, then the **Previous runs** — start, state, duration, who ran it (or the schedule), rows and the start of the error; a click on a run shows its log. See [The job's page](../../liberty/nomaflow/jobs/run-from-menu.md#page).

**Run** starts the import in NomaUBL and follows it until NomaUBL ends it; an import NomaUBL is already doing is waited for, never started twice. Every `9906` invoice is checked in the same run: there is no per-invoice selection — to act on one invoice, use the row actions of [Daily → E-Invoicing](../application/invoices.md). The run **fails when NomaUBL ends the import with errors**, so its alert goes out; what a run keeps: [What a run keeps](./scheduled-jobs/overview.md#run-outcome).

The same import runs on a schedule in two ways — pick one:

- NomaUBL's own job **Platform import** on [Scheduled jobs](./scheduled-jobs/overview.md) — **Interval (minutes)** and the quiet window in its editor;
- a schedule of the job above — see [Jobs run by Nomaflow](./scheduled-jobs/overview.md#nomaflow-jobs).

---

## Pipeline at a glance

<svg viewBox="0 0 1000 480" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="imp-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#4a9eff"/></marker>
    <marker id="imp-arrow-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#4ade80"/></marker>
    <marker id="imp-arrow-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#f87171"/></marker>
    <marker id="imp-arrow-slate" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="imp-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.18"/><stop offset="100%" stopColor="#4a9eff" stopOpacity="0.04"/></linearGradient>
    <linearGradient id="imp-g-blue-strong" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.28"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.08"/></linearGradient>
    <linearGradient id="imp-g-slate" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#94a3b8" stopOpacity="0.14"/><stop offset="100%" stopColor="#64748b" stopOpacity="0.04"/></linearGradient>
    <linearGradient id="imp-g-green" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4ade80" stopOpacity="0.18"/><stop offset="100%" stopColor="#4ade80" stopOpacity="0.04"/></linearGradient>
    <linearGradient id="imp-g-red" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#f87171" stopOpacity="0.16"/><stop offset="100%" stopColor="#f87171" stopOpacity="0.04"/></linearGradient>
  </defs>
  <rect x="40" y="20" width="220" height="60" rx="10" fill="url(#imp-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="150" y="44" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">▶ Platform import</text>
  <text x="150" y="62" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.7">run or schedule</text>
  <rect x="40" y="110" width="220" height="60" rx="10" fill="url(#imp-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="150" y="134" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">🔎 Query DB</text>
  <text x="150" y="152" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="ui-monospace, monospace" opacity="0.7">invoices in status 9906</text>
  <line x1="150" y1="80" x2="150" y2="110" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#imp-arrow)"/>
  <rect x="40" y="200" width="220" height="60" rx="10" fill="url(#imp-g-blue-strong)" stroke="#4a9eff" strokeWidth="2" strokeDasharray="6 3"/>
  <text x="150" y="224" fill="#4a9eff" fontSize="13" fontWeight="800" textAnchor="middle" fontFamily="system-ui, sans-serif">🔁 For each 9906</text>
  <text x="150" y="244" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">loop</text>
  <line x1="150" y1="170" x2="150" y2="200" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#imp-arrow)"/>
  <rect x="320" y="200" width="290" height="60" rx="10" fill="url(#imp-g-blue-strong)" stroke="#4a9eff" strokeWidth="2"/>
  <text x="465" y="224" fill="#4a9eff" fontSize="12" fontWeight="800" textAnchor="middle" fontFamily="ui-monospace, monospace">📡 GET /api/v1/sale/invoices/import/&#123;uuid&#125;</text>
  <text x="465" y="244" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">PA endpoint</text>
  <line x1="260" y1="230" x2="320" y2="230" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#imp-arrow)"/>
  <text x="290" y="222" fontSize="9" fill="#4a9eff" textAnchor="middle" fontFamily="ui-monospace, monospace" fontWeight="700">per invoice</text>
  <rect x="660" y="200" width="180" height="60" rx="10" fill="url(#imp-g-blue)" stroke="#4a9eff" strokeWidth="2" strokeDasharray="6 3"/>
  <text x="750" y="224" fill="#4a9eff" fontSize="13" fontWeight="800" textAnchor="middle" fontFamily="system-ui, sans-serif">⚙ PA outcome</text>
  <text x="750" y="244" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">decision</text>
  <line x1="610" y1="230" x2="660" y2="230" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#imp-arrow)"/>
  <rect x="320" y="320" width="240" height="80" rx="10" fill="url(#imp-g-green)" stroke="#4ade80" strokeWidth="1.5"/>
  <text x="440" y="346" fill="#4ade80" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✅ Status → 10 Deposited</text>
  <text x="440" y="366" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">store invoice UUID</text>
  <text x="440" y="384" fill="#4ade80" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="ui-monospace, monospace">success</text>
  <rect x="600" y="320" width="240" height="80" rx="10" fill="url(#imp-g-red)" stroke="#f87171" strokeWidth="1.5"/>
  <text x="720" y="346" fill="#f87171" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✕ Status → 9907 Rejected</text>
  <text x="720" y="366" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">store error messages</text>
  <text x="720" y="384" fill="#f87171" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="ui-monospace, monospace">failed</text>
  <rect x="40" y="320" width="240" height="80" rx="10" fill="url(#imp-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="160" y="346" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">⏳ No change</text>
  <text x="160" y="366" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">retry on next sweep</text>
  <text x="160" y="384" fill="currentColor" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="ui-monospace, monospace" opacity="0.7">still pending</text>
  <path d="M 720 260 L 720 295 L 440 295 L 440 320" stroke="#4ade80" strokeWidth="1.4" fill="none" markerEnd="url(#imp-arrow-green)"/>
  <line x1="750" y1="260" x2="720" y2="320" stroke="#f87171" strokeWidth="1.4" markerEnd="url(#imp-arrow-red)"/>
  <path d="M 680 260 L 680 280 L 160 280 L 160 320" stroke="#94a3b8" strokeWidth="1.4" fill="none" markerEnd="url(#imp-arrow-slate)"/>
  <path d="M 160 400 L 160 440 L 25 440 L 25 230 L 40 230" stroke="#94a3b8" strokeWidth="1.3" strokeDasharray="4 3" fill="none" markerEnd="url(#imp-arrow-slate)"/>
  <text x="50" y="432" fill="#94a3b8" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">next iteration</text>
  <rect x="780" y="20" width="180" height="60" rx="10" fill="url(#imp-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="870" y="44" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">📋 Aggregated logs</text>
  <text x="870" y="62" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.7">all done</text>
  <path d="M 260 230 L 290 230 L 290 50 L 780 50" stroke="#94a3b8" strokeWidth="1.3" strokeDasharray="4 3" fill="none" markerEnd="url(#imp-arrow-slate)"/>
  <text x="540" y="42" fill="#94a3b8" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="ui-monospace, monospace">when loop ends</text>
</svg>

Only invoices in `9906` are checked — those already at `10` or `9907` are skipped. Running the import several times is therefore safe: no invoice is processed twice and no duplicates are created.

---

## Why the import exists

Some Plateformes Agréées return a synchronous outcome on submission — the invoice's status moves directly from the local pre-submission state to a final platform state (`10`, `9907`, etc.) at submission time. Those platforms do not need the import.

Other platforms accept the submission immediately and import asynchronously: the invoice sits in `9906` (pending) on the local side until the platform's import worker has actually processed it. **For those platforms the import is the way to confirm it** — without it, `9906` invoices stay pending forever locally even though the platform has long since accepted or rejected them.

---

## Status outcomes

The import only ever moves invoices from `9906` to one of the three states below:

| From | Platform reports | To | Side effects |
|---|---|---|---|
| `9906` (pending) | success | `10` (Deposited) | The platform's invoice UUID is stored on the local record. |
| `9906` (pending) | failed | `9907` (PA rejected the import) | Error messages returned by the platform are stored on the local record. |
| `9906` (pending) | still pending | `9906` (unchanged) | No update — the next run checks again. |

A `9907` is **not** a Schematron / XSD failure (those block submission before reaching the platform's import worker, and result in a different status). `9907` covers platform acceptance issues that the platform only surfaces at import time.

See the [Status Reference](../references/status-reference.mdx) for the meaning of each code.

---

## Results \{#results\}

The run's log holds one line per invoice checked, plus the run's own lines (`Level / Module / Message`). A run over a `9906` invoice typically logs at least:

- An `INFO` line noting which invoice was checked.
- A `SUCCESS` (transition to `10`), `WARNING` (transition to `9907`) or `INFO` (still pending) line carrying the platform's response.

When the platform call fails for transport reasons (network, timeout, credentials), the run logs an `ERROR` line and leaves the invoice in `9906` — a later run retries.

---

## Access

The **Sync** menu belongs to the *E-invoicing administrator* role (see [Roles](../configuration/security/roles.md)), and the job's page to who may run the job. NomaUBL also checks the **Run batch jobs** action (`integration.run`) in the user's NomaUBL role.

---

## Tips & best practices

- **Schedule the import.** For a platform with async import, every 5 to 15 minutes is a typical setup — on NomaUBL's job *Platform import* or on a schedule of the job, never both.
- **A run does not generate duplicate submissions.** It only reads — the platform returns the import outcome of an invoice already submitted. Running it by hand after a scheduled run is safe.
- **`9907` invoices need the corrective action elsewhere.** The import only reports the rejection; resolving it (correcting the data, then submitting again) is done from [Daily → E-Invoicing](../application/invoices.md) (*Resend*) or by processing the corrected file.
- **Keep it distinct from the status retrieval.** The [status retrieval](./retrieve-statuses.md) handles the lifecycle codes (200, 201, 206, 207, 210, 213…) the platform emits after the import is complete; the import only handles the async confirmation (9906 → 10 / 9907). Both run on a schedule with their own intervals.
- **A long-pending `9906` is a flag.** If an invoice stays in `9906` for hours despite repeated runs, the platform has likely lost the submission or the `uuid` does not resolve on its side. Check the platform's own dashboard before suspecting NomaUBL.
