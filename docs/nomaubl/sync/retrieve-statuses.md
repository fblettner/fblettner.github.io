---
title: Status retrieval
description: "NomaUBL's status retrieval: pull the lifecycle status events of the Plateforme Agréée (XP Z12-012 codes 200, 201, 206, 207, 210, 213…) into the lifecycle and the invoice header, as a job run by hand or on a schedule — and the Integrity menu: Status integrity, Lifecycle order and Platform UUID checks."
keywords: [NomaUBL, sync, status retrieval, retrieve statuses, lifecycle, XP Z12-012, status events, 200, 201, 206, 207, 210, 213, F564231, F564235, watermark, integrity, status integrity, lifecycle order, platform UUID, resolve-invoice, JD Edwards, SAP, NetSuite, custom ERP]
---

# Status retrieval

The **status retrieval** pulls the **invoice lifecycle events** from the Plateforme Agréée — the status codes defined by the French e-invoicing reform (XP Z12-012): `200` Submitted, `201` Acknowledged, `206` Partially approved, `207` Disputed, `210` Refused, `213` Rejected, and the rest of the lifecycle. Each event is added to the local lifecycle table and the invoice's current status is updated.

The retrieval is **distinct from the [platform import](./import.md)**:

- the *platform import* handles the **asynchronous import confirmation** that follows a successful submission (`9906` → `10` / `9907`);
- the *status retrieval* handles the **lifecycle codes** the PA emits *after* the import is complete (`200`, `201`, `206`, `207`, `210`, `213`, …).

Both run as scheduled jobs with their own intervals — see *Tips* below. The retrieval applies regardless of source system — JD Edwards, SAP, NetSuite or a custom ERP — since the lifecycle reporting is a PA-side responsibility.

Access: **Sync → Status retrieval** to run it; **Integrity → Status integrity**, **Lifecycle order** and **Platform UUID** for the [checks](#integrity-checks).

---

## At a glance

<svg viewBox="0 0 1000 460" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="rs-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#4a9eff"/></marker>
    <marker id="rs-arrow-slate" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="rs-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.18"/><stop offset="100%" stopColor="#4a9eff" stopOpacity="0.04"/></linearGradient>
    <linearGradient id="rs-g-blue-strong" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.28"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.08"/></linearGradient>
    <linearGradient id="rs-g-slate" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#94a3b8" stopOpacity="0.14"/><stop offset="100%" stopColor="#64748b" stopOpacity="0.04"/></linearGradient>
  </defs>
  <rect x="40" y="20" width="240" height="60" rx="10" fill="url(#rs-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="160" y="44" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">⏱ Status retrieval</text>
  <text x="160" y="62" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.7">job run or schedule</text>
  <rect x="40" y="110" width="240" height="60" rx="10" fill="url(#rs-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="160" y="134" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">📅 Read watermark</text>
  <text x="160" y="152" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.7">last retrieval date</text>
  <line x1="160" y1="80" x2="160" y2="110" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#rs-arrow)"/>
  <rect x="350" y="100" width="320" height="80" rx="10" fill="url(#rs-g-blue-strong)" stroke="#4a9eff" strokeWidth="2"/>
  <text x="510" y="126" fill="#4a9eff" fontSize="13" fontWeight="800" textAnchor="middle" fontFamily="system-ui, sans-serif">📡 Call PA status-events</text>
  <text x="510" y="146" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="ui-monospace, monospace" opacity="0.78">since = last retrieval date</text>
  <text x="510" y="164" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="ui-monospace, monospace" opacity="0.78">codes = statuses retrieved</text>
  <line x1="280" y1="140" x2="350" y2="140" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#rs-arrow)"/>
  <rect x="730" y="100" width="220" height="80" rx="10" fill="url(#rs-g-blue-strong)" stroke="#4a9eff" strokeWidth="2" strokeDasharray="6 3"/>
  <text x="840" y="128" fill="#4a9eff" fontSize="13" fontWeight="800" textAnchor="middle" fontFamily="system-ui, sans-serif">🔁 For each event</text>
  <text x="840" y="148" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">loop</text>
  <line x1="670" y1="140" x2="730" y2="140" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#rs-arrow)"/>
  <rect x="40" y="240" width="380" height="80" rx="10" fill="url(#rs-g-blue)" stroke="#4a9eff" strokeWidth="1.5"/>
  <text x="230" y="266" fill="#4a9eff" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">📜 Append to lifecycle</text>
  <text x="230" y="286" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="ui-monospace, monospace" opacity="0.78">F564235 — append-only event</text>
  <text x="230" y="304" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.7">code · message · reason · action</text>
  <rect x="500" y="240" width="380" height="80" rx="10" fill="url(#rs-g-blue)" stroke="#4a9eff" strokeWidth="1.5"/>
  <text x="690" y="266" fill="#4a9eff" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">📋 Update invoice header</text>
  <text x="690" y="286" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="ui-monospace, monospace" opacity="0.78">F564231 — current status</text>
  <text x="690" y="304" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.7">= event code</text>
  <path d="M 840 180 L 840 220 L 230 220 L 230 240" stroke="#4a9eff" strokeWidth="1.4" fill="none" markerEnd="url(#rs-arrow)"/>
  <text x="510" y="213" fontSize="9" fill="#4a9eff" textAnchor="middle" fontFamily="ui-monospace, monospace" fontWeight="700">per event</text>
  <line x1="420" y1="280" x2="500" y2="280" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#rs-arrow)"/>
  <path d="M 690 320 L 690 350 L 920 350 L 920 180" stroke="#94a3b8" strokeWidth="1.3" strokeDasharray="4 3" fill="none" markerEnd="url(#rs-arrow-slate)"/>
  <text x="930" y="270" fontSize="9" fill="#94a3b8" textAnchor="start" fontFamily="ui-monospace, monospace" fontWeight="700">next event</text>
  <rect x="350" y="380" width="220" height="60" rx="10" fill="url(#rs-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="460" y="404" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">📅 Advance watermark</text>
  <text x="460" y="422" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.7">last retrieval date</text>
  <path d="M 950 140 L 980 140 L 980 360 L 460 360 L 460 380" stroke="#94a3b8" strokeWidth="1.3" strokeDasharray="4 3" fill="none" markerEnd="url(#rs-arrow-slate)"/>
  <text x="720" y="352" fontSize="9" fill="#94a3b8" textAnchor="middle" fontFamily="ui-monospace, monospace" fontWeight="700">all events done</text>
  <rect x="640" y="380" width="200" height="60" rx="10" fill="url(#rs-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="740" y="404" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">📋 Log</text>
  <text x="740" y="422" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.7">run log</text>
  <line x1="570" y1="410" x2="640" y2="410" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#rs-arrow)"/>
</svg>

Each run reads only the events newer than the watermark and advances it after a successful sweep — the next run picks up exactly where this one stopped.

---

## Run \{#run\}

**Sync → Status retrieval** opens the page of the job **Status retrieval** (`nomaubl-status-retrieval`): **Run**, its schedules and its last runs. A run starts NomaUBL's retrieval and follows it until it ends; a retrieval NomaUBL is already doing is waited for, never started twice. The run fails when NomaUBL ends it with errors, so the job's alert goes out — what a run keeps, who it acts as and how long it waits: [Jobs run by Nomaflow](./scheduled-jobs/overview.md#nomaflow-jobs) and [What a run keeps](./scheduled-jobs/overview.md#run-outcome).

The retrieval has no parameters: every event newer than the watermark, for every status of the catalogue marked **Retrieved from the platform**, is fetched in the same run. There is no per-invoice scope.

NomaUBL also runs the retrieval on its own schedule: the job **Status retrieval** on **Sync → Scheduled jobs**, with its **Interval (minutes)** and the quiet window (**Quiet from** / **Quiet until**) in its editor — see [Scheduled jobs](./scheduled-jobs/overview.md). Plan it in one place only: NomaUBL's interval or a Nomaflow schedule, never both.

---

## How it works

Each run goes through four steps:

1. **Read the watermark.** The date of the last retrieval is kept in the E-invoicing settings (**Last retrieved at**, tab *Status*). It is used as the `since` parameter of the PA call. A company whose own settings poll their own status connector or endpoint keeps its own date.
2. **Call the PA status-events endpoint** — the **Lifecycle endpoints** of the same settings (blank: `invoice-statuses`; e.g. `invoice-statuses, invoice-statuses-selfbilled` when the platform splits the sales and the self-billed lifecycles). The events asked for are those of the statuses marked **Retrieved from the platform** in the [status catalogue](../configuration/system/statuses.md).
3. **Apply each event.** For every event the PA returns:
   - a new row is added to the **lifecycle table** (`F564235`) at its chronological position — the full audit trail of every status the invoice has been through;
   - the **invoice header** (`F564231`) is updated so the *current status* on the invoice list matches the latest event.
4. **Advance the watermark** to the timestamp of the latest event received. The next run starts from there.

The retrieval only adds rows: it never changes nor removes an event already recorded, and running it again cannot create duplicates because the watermark only ever moves forward. Only the [checks](#integrity-checks) below rewrite, re-sequence or remove history rows, on the events picked.

:::info[Search or per invoice]
This is the **Search** mode of the setting **Lifecycle status mode** — one bulk poll over a date window. For a platform without a search API, the **Per invoice** mode reads each active invoice's full history instead (no watermark), within the limits of its *Poll statuses*, *Poll batch* and *Poll max days* fields. Both are set in the [E-Invoicing settings](../configuration/system/einvoicing.md).
:::

---

## Status codes retrieved

The lifecycle covers the **post-submission** codes from XP Z12-012 — `200` to `228`, plus `500` / `501`. The full list is documented in the [Status Reference](../references/status-reference.mdx); the set actually retrieved is the statuses marked **Retrieved from the platform** in the status catalogue.

Common subsets:

- **All codes** *(default)* — every code of the standard reference list. Suitable for any deployment that needs full traceability.
- **Mandatory only** — retrieval limited to the PPF-mandatory codes (`200`, `201`, `213` …). Reduces the volume on very high-throughput installations where intermediate statuses are not consumed downstream.

The `9906` / `9907` codes are **not** part of this retrieval — those are local NomaUBL statuses tied to the asynchronous import confirmation handled by the [platform import](./import.md).

---

## Results

Each run writes its log — one row per event applied, plus pipeline-level events, with the usual `Severity / Module / Submodule / Message` columns. A run of NomaUBL's schedule is read on **Sync → Scheduled jobs** → *Status retrieval* → **Run history** (a run opens on its lines); a run of the Nomaflow job keeps the number of log lines, errors and warnings and NomaUBL's last messages in its run history.

Typical log content for a successful run:

- an `INFO` row reporting how many events were returned by the PA;
- one `INFO` or `SUCCESS` row per event applied — invoice key + new status code;
- a final `INFO` row reporting the new watermark date.

When the PA call fails for transport reasons (network, timeout, credentials), the run logs an `ERROR` row and leaves the watermark unchanged — the next run retries from the same `since` date.

---

## Integrity checks \{#integrity-checks\}

The **Integrity** menu gathers the checks that reconcile the recorded lifecycle with the platform and with itself, apart from the synchronisation jobs:

| Entry | What it checks |
|---|---|
| **Status integrity** | The platform's status events over a period against NomaUBL's; the missing ones may be recorded — [below](#status-integrity). |
| **Lifecycle order** | Events out of order or in contradiction with the invoice; the ones picked may be cleaned — [below](#lifecycle-order). |
| **Platform UUID** | Sent invoices without a platform UUID, looked up on the platform — [below](#platform-uuid). |
| **Integrity checks** | The SQL checks against a source system — see [Reports](../application/reports/overview.md). |

The first three are screens of the same kind: the grid shows what the **last check** found — read again when the screen opens, filtered and exported like any grid, a line opening its invoice —, a check is started from the toolbar and its figures are given in a notice when it ends. A check runs in the background in NomaUBL: when it lasts longer than three minutes, the screen stops waiting and says so — the list is read again a moment later. Each check is safe to run again at any time. To run the integrity and order checks every day without an operator, schedule a [lifecycle check](./scheduled-jobs/lifecycle-checks.md).

### Status integrity \{#status-integrity\}

<svg viewBox="0 0 1320 440" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="rst-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="rst-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="rst-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="rst-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="400" rx="14" fill="url(#rst-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Status integrity</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Compares the platform's status events with NomaUBL's over a period; the missing ones may then be recorded.</text>
  <rect x="240" y="84" width="55" height="22" rx="5" fill="url(#rst-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="267.5" y="98.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Check…</text>
  <rect x="305" y="84" width="200" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="315" y="98.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">Search…</text>
  <rect x="950" y="83" width="104" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="951" y="84" width="50" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="976.0" y="98.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Table</text>
  <line x1="1002" y1="88" x2="1002" y2="102" stroke="#334155" strokeWidth="1"/>
  <text x="1028.0" y="98.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Chart</text>
  <rect x="240" y="116" width="840" height="26" rx="6" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="252" y="133" fill="#93c5fd" fontSize="9" fontFamily="system-ui, sans-serif">Events 1240 · Already recorded 1233 · Missing 2 · To replace 1 · Superseded 2 · Invoice not found 1 · Unknown code 1</text>
  <text x="240" y="166" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">3 selected</text>
  <rect x="350" y="153" width="55" height="22" rx="5" fill="url(#rst-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="377.5" y="167.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Record</text>
  <rect x="240" y="178" width="840" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="195.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif"></text>
  <text x="276" y="195.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">INVOICE NUMBER</text>
  <text x="408" y="195.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DOC</text>
  <text x="478" y="195.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DCT</text>
  <text x="524" y="195.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">COMPANY</text>
  <text x="594" y="195.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PLATFORM CODE</text>
  <text x="706" y="195.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">STATUS</text>
  <text x="766" y="195.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ON</text>
  <text x="886" y="195.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">STATE</text>
  <rect x="240" y="210" width="840" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="226.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">☑</text>
  <text x="276" y="226.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">FA-2026-00123</text>
  <text x="408" y="226.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">10423</text>
  <text x="478" y="226.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">RI</text>
  <text x="524" y="226.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="594" y="226.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">RECEIVED</text>
  <text x="706" y="226.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">202</text>
  <text x="766" y="226.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">05/11/2026 09:12</text>
  <rect x="886" y="215.0" width="51" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="911.5" y="226.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Missing</text>
  <rect x="240" y="240" width="840" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="256.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">☑</text>
  <text x="276" y="256.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">FA-2026-00124</text>
  <text x="408" y="256.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">10424</text>
  <text x="478" y="256.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">RI</text>
  <text x="524" y="256.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="594" y="256.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">REFUSED</text>
  <text x="706" y="256.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">210</text>
  <text x="766" y="256.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">05/11/2026 10:40</text>
  <rect x="886" y="245.0" width="51" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="911.5" y="256.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Missing</text>
  <rect x="240" y="270" width="840" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="286.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">☑</text>
  <text x="276" y="286.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">FA-2026-00097</text>
  <text x="408" y="286.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">10397</text>
  <text x="478" y="286.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">RI</text>
  <text x="524" y="286.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="594" y="286.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">DEPOSITED</text>
  <text x="706" y="286.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">200</text>
  <text x="766" y="286.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">28/10/2026 17:03</text>
  <rect x="886" y="275.0" width="65" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="918.5" y="286.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">To replace</text>
  <rect x="240" y="300" width="840" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="316.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">☐</text>
  <text x="276" y="316.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">FA-2026-00118</text>
  <text x="408" y="316.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">10418</text>
  <text x="478" y="316.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">RI</text>
  <text x="524" y="316.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="594" y="316.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">ISSUED</text>
  <text x="706" y="316.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">201</text>
  <text x="766" y="316.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">02/11/2026 08:55</text>
  <rect x="886" y="305.0" width="65" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="918.5" y="316.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Superseded</text>
  <rect x="240" y="330" width="840" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="346.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">☐</text>
  <text x="276" y="346.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">FA-2026-00131</text>
  <text x="408" y="346.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="478" y="346.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="524" y="346.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="594" y="346.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">APPROVED</text>
  <text x="706" y="346.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">205</text>
  <text x="766" y="346.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">06/11/2026 14:21</text>
  <rect x="886" y="335.0" width="98" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="935.0" y="346.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Invoice not found</text>
  <rect x="240" y="360" width="840" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="376.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">☐</text>
  <text x="276" y="376.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">FA-2026-00140</text>
  <text x="408" y="376.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">10440</text>
  <text x="478" y="376.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">RI</text>
  <text x="524" y="376.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="594" y="376.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">processing</text>
  <text x="706" y="376.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="766" y="376.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">06/11/2026 15:02</text>
  <rect x="886" y="365.0" width="75" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="923.5" y="376.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Unknown code</text>
  <text x="240" y="404" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">A line opens its invoice.</text>
  <rect x="20" y="78" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="93" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Check…</text>
  <text x="30" y="106" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">from · to · company · endpoint</text>
  <line x1="200" y1="95.0" x2="240" y2="95" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rst-arrow)"/>
  <rect x="20" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Tick, then Record</text>
  <text x="30" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">with or without notifications</text>
  <line x1="200" y1="167.0" x2="350" y2="164" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rst-arrow)"/>
  <rect x="20" y="260" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="275" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Grid of the last check</text>
  <text x="30" y="288" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">filtered, exported</text>
  <line x1="200" y1="277.0" x2="240" y2="270" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rst-arrow)"/>
  <rect x="1120" y="112" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="127" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The check's figures</text>
  <text x="1130" y="140" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">per state</text>
  <line x1="1120" y1="129.0" x2="1080" y2="129" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rst-arrow)"/>
  <rect x="1120" y="215" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="230" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Missing</text>
  <text x="1130" y="243" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">at the platform, not in NomaUBL</text>
  <line x1="1120" y1="232.0" x2="950" y2="222" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rst-arrow)"/>
  <rect x="1120" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">To replace</text>
  <text x="1130" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">already there at another date</text>
  <line x1="1120" y1="307.0" x2="950" y2="282" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rst-arrow)"/>
  <rect x="1120" y="370" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="385" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Left as they are</text>
  <text x="1130" y="398" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">superseded · not found · unknown</text>
  <line x1="1120" y1="387.0" x2="1028" y2="364" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rst-arrow)"/>
</svg>

**Integrity → Status integrity** compares **every platform event of a period** with the lifecycle already recorded.

1. **Check…** asks for the period and its scope, then waits for NomaUBL and gives its figures (*Events*, *Already recorded*, *Missing*, *To replace*, *Superseded*…):

   | Field | Default | Description |
   |---|---|---|
   | **From** | a week back | Start of the period. |
   | **To** | today | End of the period. It reaches the connector as the `{{toDate}}` / `{{toDateRaw}}` placeholders (Esker `updatedBefore`); plain dates are widened to the full day. |
   | **Company** | blank: every company | A run scoped to a company only queries that company's status connector and only looks up its invoices. |
   | **Lifecycle endpoint** | blank: all | Asks one lifecycle endpoint only (e.g. the self-billing one), picked among the *Lifecycle endpoints* of the e-invoicing settings; blank asks all of them, as the retrieval does. |
   | **Replace existing status** | off | A status already in the history at another date is listed **To replace**, instead of being skipped. |

2. The events are listed: invoice number, DOC, DCT, company, platform code, status, date (**On**) and **State** in colour.
3. Tick the events to record, then **Record** — with or without **Send the notifications** (off by default: the [notification rules](../management/notification-rules.md) fire for the recorded transitions only when ticked) —, after a confirmation.

Recording needs no period: the days the ticked events carry are covered. Each event is recorded through its own company — a company with its own status connector is read through it; events of several companies are recorded one company after the other. A *Missing* event is added; a *To replace* one rewrites the history row with the platform's event (reason, date, message), and the invoice's header when it is the latest.

| State | Meaning |
|---|---|
| **Missing** | At the platform, not in NomaUBL: can be recorded. |
| **To replace** | Already in the history at another date (*Replace existing status* ticked): can be rewritten. |
| **Recorded** / **Status replaced** | Recorded or rewritten by the last run. |
| **Superseded** | An obsolete internal status: the invoice has already moved past this platform stage. |
| **Invoice not found** | No invoice in NomaUBL for the event. |
| **Unknown code** | The platform's code is not in the status catalogue. |

The options **Lifecycle endpoint** and **Replace existing status** belong to the manual check: the scheduled lifecycle check asks every endpoint and never replaces. *Replace existing status* is meant for a history that holds the right status with the wrong details — a deposit that never received its "not transmitted" reason, say; the very same event (same status, same date) is still skipped.

#### How missing events are recorded

A recovered event is inserted at its **chronological position** — from the event's platform timestamp — not appended at the end, and the invoice's current status only moves when the recovered event is genuinely the most recent. Backfilling an old missing status therefore can't knock an invoice back to a past state. The same chronological insertion applies to the regular status retrieval.

Events outside the requested window are dropped with a logged count (a connector bounding only the start date returns everything up to now), events delivered twice are collapsed, and each invoice is looked up once. The list of missing events is not capped; only the informational *not found* and *unknown code* rows stop being listed past two thousand, with a log line saying so.

**Resent invoices.** After a rejection and a resend, the statuses of the new cycle (deposited, received, transmitted…) are recorded like the first ones: a code counts as already recorded only since the invoice's last send, pending or reprocess event, while the exact same platform event — same code, same timestamp — is still recognised across cycles. The regular status retrieval follows the same rule.

### Lifecycle order \{#lifecycle-order\}

**Integrity → Lifecycle order** scans the database for history rows out of order or in contradiction with the invoice. **Check** runs the scan and gives its figures; each finding shows DOC, DCT, company, **Step**, **Found**, **Expected** and its **State**. Tick the findings, then **Clean** (*Clean … event(s) of their invoices' lifecycle?*). A line opens its invoice.

| State | What was found | After **Clean** |
|---|---|---|
| **Out of place** | An internal platform stage recorded after a standard status of the same cycle | **Removed** |
| **Invalid** | An invalid code — raw platform text stored by a mapping mistake | **Removed** |
| **Out of order** | Standard statuses recorded in the wrong order (e.g. `202` *Received* before `200` *Submitted*, the numeric order of standard codes being canonical) | **Reordered** — re-sequenced, internal statuses keeping their positions |
| **Header drifted** | An invoice whose status differs from the latest real state of its history, shown *current → expected* | **Realigned** |

Two cases are handled on their own terms:

- **Re-emitted invoices.** An invoice sent again after a correction (*Fix the buyer*, edit window, reprocess) carries several PA cycles. Each cycle — opened by a sent, pending or reprocess event — is ordered on its own, an event belonging to the cycle its timestamp falls in; an internal stage following a submission marker belongs to the new cycle and is in order.
- **Disputed (`207`) and suspended (`208`).** These interim statuses may be followed by a lower code such as `205` *Approved* or `210` *Refused*: they keep their chronological position within their cycle and never count as an inversion.

Histories ordered wrongly by an earlier rule are detected and put back in order by the next run.

The *latest real state* of a history looks past the reprocess marker (`9912`) and the mail-sent marker (`9908`) in whatever order they appear — so a deposited `200` `NON_TRANSMISE` stays as such. The same rule applies to every header realignment: integrity backfill, status retrieval and deletion of a history event. The mail-sent marker counts as an application event: it is never reported as misordered. A generation event sitting directly under a reprocess marker — the trace an earlier reprocess left — is ignored like the marker, and so is a history row without a code. The scan reads the history once, in a single pass, and logs its progress every 50 000 rows, the result by *current → expected* pair and a closing summary.

### Platform UUID \{#platform-uuid\}

**Integrity → Platform UUID** lists the **sent invoices whose platform UUID is empty or holds the text `null`** — past sending, so neither created, validated, failed, excluded nor mailed — and looks each one up on the platform by its **invoice number**, through the connector's `resolve-invoice` endpoint (`resolve-invoice-selfbilled` for a self-billed invoice when the connector defines it, as for sending).

1. **Check…** asks for a **Company** (blank: every company), then gives its figures — *Invoices without a UUID*, *UUID found*, *Not found on the platform*.
2. Each invoice shows its number, DOC, DCT, company, **Invoice type**, **Status**, **PA UUID** (the one stored), **UUID found** and its **State** — *Found*, *Not found on the platform* (with the **Reason**), *Saved*, *Already set* (a UUID was stored meanwhile), *Failed*.
3. Tick the invoices found, then **Save the UUIDs**, after a confirmation: only an empty or `null` UUID is written, never over a real one. The status and the history are untouched.

An invoice without its platform UUID cannot be acted on at the platform; the check repairs the ones a platform answer left empty. One invoice's UUID can also be looked up, or typed, from the [E-Documents](../application/edocuments.md) screen.

---

## Access

**Sync → Status retrieval** and the **Integrity** menu belong to the *E-invoicing administrator* role. Each call is made as the signed-in user, so NomaUBL applies the user's own rights on top: running the retrieval and the checks, recording, cleaning and saving the UUIDs need the **Run batch jobs** action (`integration-run`) in the user's NomaUBL role.

---

## Tips & best practices

- **Schedule the retrieval.** Give the job *Status retrieval* an interval on **Sync → Scheduled jobs** — every 15 minutes to 1 hour is typical —, or plan the Nomaflow job; never both.
- **Distinct from the platform import.** The import handles the post-submission `9906` → `10` / `9907` asynchronous confirmation; the retrieval handles the lifecycle codes the PA emits afterwards. Both run on their own intervals.
- **The watermark only ever moves forward.** Running the retrieval again has no effect on events already applied. To replay a window (e.g. after restoring an old database backup), set an earlier **Last retrieved at** in the E-invoicing settings — the next run fetches every event since that date. For a period only, **Status integrity** is the lighter way: it never moves the watermark.
- **Trim the collected statuses if volume is an issue.** The default catalogue covers every reform code; high-throughput installations that only need the PPF-mandatory codes can clear **Retrieved from the platform** on the others.
- **Record after a check.** On *Status integrity*, record only the *Missing* events once the period checked looks right; tick *Send the notifications* when the notification rules must fire for them, and leave it off for a wide catch-up that would flood recipients with past transitions.
- **The lifecycle is the audit trail.** The lifecycle table (`F564235`) holds the complete history; the invoice header (`F564231`) only carries the most recent status. Use the lifecycle when investigating disputes or chasing a missing PA-side update.
