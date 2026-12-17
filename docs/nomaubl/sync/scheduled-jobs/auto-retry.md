---
title: Automatic Resend
description: "NomaUBL Sync → Scheduled jobs → Automatic resend: once a day, every invoice in the chosen technical-error statuses (9904 by default at 03:00) is sent again to the Plateforme Agréée, with an issue-date window, a pause between two sends and several sends at the same time; each invoice goes through the resend rules."
keywords: [NomaUBL, automatic resend, auto-retry, nightly resend, send failed, status 9904, 9907, Plateforme Agréée, platform resend, scheduled job, throttle, parallel sends, JD Edwards, SAP, NetSuite, custom ERP]
---

# Automatic Resend

An **Automatic resend** job sends again to the Plateforme Agréée (PA), once a day, every invoice currently in the chosen statuses. The usual job resends the *Send failed* (`9904`) invoices at 03:00, so that what failed during the day — a platform outage, a timeout — is sent again before the morning.

Open it from **Sync → Scheduled jobs**: **Change its settings** on a job of kind *Retry*, or **New job → Automatic resend** to create one. **Save and apply** reloads the schedules at once — no server restart.

Several jobs can coexist, each with its own time and its own statuses. The job uses the same resend as the **Resend all** button of the [IT dashboard](../../application/tech-dashboard.md)'s *Send failed* card, and each invoice goes through the [resend rules](../../application/invoices.md#resend-reprocess-rules). The job works the same whatever the source system — JD Edwards, SAP, NetSuite or a custom ERP: it resends the UBL stored for each invoice.

---

## At a glance

<svg viewBox="0 0 1320 350" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="art-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="art-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="art-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="art-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="310" rx="14" fill="url(#art-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Automatic resend · retry-send-failed</text>
  <text x="240" y="78" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DESCRIPTION</text>
  <rect x="240" y="84" width="520" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="98.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Send failed, every night</text>
  <text x="240" y="128" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">STATUSES RESENT</text>
  <rect x="240" y="136" width="166" height="44" rx="8" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <rect x="252" y="145" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M254.5,150.5 L256.8,152.8 L260.8,148" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="269" y="154" fill="#e2e8f0" fontSize="10" fontFamily="system-ui, sans-serif">9904</text>
  <text x="269" y="171" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Send failed</text>
  <rect x="417" y="136" width="166" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="429" y="145" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="446" y="154" fill="#e2e8f0" fontSize="10" fontFamily="system-ui, sans-serif">9907</text>
  <text x="446" y="171" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">PA import failed</text>
  <rect x="594" y="136" width="166" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="606" y="145" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="623" y="154" fill="#e2e8f0" fontSize="10" fontFamily="system-ui, sans-serif">9909</text>
  <text x="623" y="171" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">PA export failed</text>
  <text x="240" y="200" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">The technical errors (never 9905: a validation failure is not resent).</text>
  <line x1="776" y1="70" x2="776" y2="262" stroke="#1f2937" strokeWidth="1"/>
  <rect x="790" y="77" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M792.5,82.5 L794.8,84.8 L798.8,80" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="807" y="86" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Active</text>
  <text x="790" y="112" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">WHEN</text>
  <text x="790" y="134" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Every day at</text>
  <rect x="970" y="121" width="70" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="980" y="135.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">03:00</text>
  <text x="790" y="160" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Invoices of the last</text>
  <rect x="970" y="147" width="40" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="980" y="161.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">0</text>
  <text x="1016" y="160" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">days</text>
  <text x="790" y="186" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">HOW FAST</text>
  <text x="790" y="208" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">At the same time</text>
  <rect x="970" y="195" width="40" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="980" y="209.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">4</text>
  <text x="790" y="234" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Pause between two</text>
  <rect x="970" y="221" width="50" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="980" y="235.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">100</text>
  <text x="1026" y="234" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">ms</text>
  <rect x="240" y="222" width="520" height="42" rx="10" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="252" y="240" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Every day at 03:00, the invoices in 9904 (any date) are sent again,</text>
  <text x="252" y="255" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">4 at a time.</text>
  <line x1="240" y1="280" x2="1080" y2="280" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="292" width="55" height="22" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="267.5" y="306.5" fill="#f87171" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Delete</text>
  <rect x="830" y="292" width="80" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="870.0" y="306.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Cancel</text>
  <rect x="920" y="292" width="160" height="22" rx="5" fill="url(#art-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1000.0" y="306.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save and apply</text>
  <rect x="20" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Description</text>
  <text x="30" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">shown in the list</text>
  <line x1="200" y1="97.0" x2="240" y2="95" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#art-arrow)"/>
  <rect x="20" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Statuses resent</text>
  <text x="30" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">technical errors, ticked</text>
  <line x1="200" y1="167.0" x2="240" y2="158" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#art-arrow)"/>
  <rect x="20" y="228" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="243" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The sentence</text>
  <text x="30" y="256" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">what the job will do</text>
  <line x1="200" y1="245.0" x2="240" y2="243" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#art-arrow)"/>
  <rect x="1120" y="70" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="85" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Active</text>
  <text x="1130" y="98" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">off: kept, never run</text>
  <line x1="1120" y1="87.0" x2="850" y2="82" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#art-arrow)"/>
  <rect x="1120" y="130" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="145" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">When</text>
  <text x="1130" y="158" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">daily time · issue-date window</text>
  <line x1="1120" y1="147.0" x2="1040" y2="134" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#art-arrow)"/>
  <rect x="1120" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">How fast</text>
  <text x="1130" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">workers · pause in ms</text>
  <line x1="1120" y1="217.0" x2="1030" y2="220" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#art-arrow)"/>
  <rect x="1120" y="286" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="301" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Save and apply</text>
  <text x="1130" y="314" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">schedules reloaded at once</text>
  <line x1="1120" y1="303.0" x2="1080" y2="303" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#art-arrow)"/>
</svg>

---

## Fields

The editor reads like a sentence: what is resent on the left; whether it runs, when and how fast on the side; under them, the sentence saying it — *Every day at 03:00, the invoices in 9904 (any date) are sent again, 4 at a time.*

### What is resent

| Field | Default | Description |
|---|---|---|
| **Name** | — | Given when the job is created (**New job**): letters, digits, `-` and `_`. It identifies the job on Scheduled jobs. |
| **Description** | empty | Free text: what the job covers. |
| **Statuses resent** | `9904` | One card per status of the *Error – tech* group of the [status catalogue](../../configuration/system/statuses.md), ticked or not; never `9905` — a validation failure is not resent. Several statuses add up. None ticked: nothing is resent. |

A resend accepts only the internal `99xx` statuses other than `9905`, `9911` and `9913` (see the [resend rules](../../application/invoices.md#resend-reprocess-rules)):

| Code | Label | Resent? |
|---|---|---|
| `9904` | *Send failed* | Yes — the usual target. |
| `9907` | *PA import failed* | Yes. |
| `9909` | *PA export failed* | Yes. |
| `9905` | *Validation failed* | Not offered — a UBL that failed validation is never sent: correct the invoice, or run a [full reprocess](../../application/invoices.md#reprocess), which validates it again. |
| `213` | *Rejected* | No — a platform status, refused by the resend and counted as failed. A `213` for an addressing reason (`ADR_ERR`, `REJ_ADR`, `DEST_INC`) is reopened by [Fix buyer](../../application/invoice-detail.md#fix-buyer), which revalidates it and can resend it. |

### When and how fast

| Field | Default | Description |
|---|---|---|
| **Active** | ticked | Unticked, the job is kept but never fired on schedule. |
| **Every day at** | `03:00` | Time of the daily run, server time, in one field (`3`, `3:05`, `0305` are read too). Shifting the minutes keeps two jobs from starting together. |
| **Invoices of the last … days** | `0` | Keeps only the invoices whose **issue date** falls in the last N days. `0` keeps every invoice in the chosen statuses. |
| **At the same time** | `4` | Number of sends run at the same time (1 to 8). `1` sends one invoice after the other. |
| **Pause between two (ms)** | `100` | Pause between two sends. Raise it when the platform limits the request rate; `0` sends without pause. The pause applies to each concurrent send, so the rate towards the platform is about *sends at the same time ÷ pause*. |

The connector's own [request limits](../../configuration/api-connectors.md) apply on top of these settings.

---

## What happens at the scheduled time

1. The job selects the invoices whose status is one of the chosen codes, narrowed to the last N days of issue date when set — up to 100,000 invoices per run.
2. Each invoice is resent with the [resend rules](../../application/invoices.md#resend-reprocess-rules): document type *Do not send*, missing UBL, validation failure or platform status → failed, without a call to the platform.
3. The run ends with a summary `ok=… fail=… of …`, shown as the run's message in the job's [run history](./overview.md#runs).

**Run now** on Scheduled jobs fires the job at once with its current settings; the next scheduled run is unchanged. A run missed while the server was stopped is not caught up: the next one fires at its usual time.

---

## Tips & best practices

- **One job for 9904 is enough in most cases.** Add a job only for another time or another set of statuses.
- **Leave `213` out.** A `213` is always refused by the resend; an addressing reject goes through Fix buyer.
- **Shift the minutes.** Two jobs at the same minute compete for the database connections and the platform.
- **Raise the wait on `429`.** A *Too Many Requests* answer from the platform means the rate is too high: raise the pause or lower the sends at the same time.
- **Untick Active rather than delete** during a known platform outage: the job stays visible and is easy to turn back on.
