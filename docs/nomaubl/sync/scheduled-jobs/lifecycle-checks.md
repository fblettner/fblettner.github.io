---
title: Lifecycle Checks
description: "Schedule NomaUBL's lifecycle integrity check (record the platform statuses the poll missed) and its order check (put back in order the events recorded out of order) to run every day without an operator — a Lifecycle check job edited from Scheduled jobs, the same repairs as the Integrity menu's screens, and the matching CLI modes for cron."
keywords: [NomaUBL, lifecycle checks, lifecycle check, integrity check, order check, status backfill, scheduled jobs, cron, status-integrity, status-order-check, JD Edwards, SAP, NetSuite, custom ERP]
---

# Lifecycle Checks

A **Lifecycle check** is a scheduled job that runs the two lifecycle maintenance checks **every day without an operator** — the same checks as the [Integrity](../retrieve-statuses.md#integrity-checks) menu's screens:

- the **integrity check** — finds again the status events the Plateforme Agréée delivered but the regular poll missed, and records them;
- the **order check** — finds the lifecycle events recorded out of order and puts them back in order.

Both are safe to repeat and chronologically ordered: running a check again over a lifecycle already clean changes nothing, so overlapping windows are harmless.

Access: **Sync → Scheduled jobs** — a job of kind *Lifecycle check* → **Change its settings**; **New job** → *Lifecycle check — integrity and order of the statuses* to create one. Several checks may coexist, for example a nightly repair and a wider weekly report. What every job of the list shares — run now, pause, run history, the editor's frame — is on [Scheduled jobs](./overview.md).

---

## At a glance

<svg viewBox="0 0 1320 350" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="lck-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="lck-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="lck-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="lck-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="310" rx="14" fill="url(#lck-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Lifecycle check · nightly-check</text>
  <text x="240" y="78" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DESCRIPTION</text>
  <rect x="240" y="84" width="520" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="98.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Nightly reconciliation</text>
  <text x="240" y="128" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">WHAT IS CHECKED</text>
  <rect x="240" y="136" width="255" height="52" rx="8" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <rect x="252" y="147" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M254.5,152.5 L256.8,154.8 L260.8,150" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="269" y="156" fill="#e2e8f0" fontSize="10" fontFamily="system-ui, sans-serif">Integrity with the platform</text>
  <text x="269" y="174" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Delivered by the platform, missed by the poll…</text>
  <rect x="505" y="136" width="255" height="52" rx="8" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <rect x="517" y="147" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M519.5,152.5 L521.8,154.8 L525.8,150" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="534" y="156" fill="#e2e8f0" fontSize="10" fontFamily="system-ui, sans-serif">Order of the lifecycle</text>
  <text x="534" y="174" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Events recorded out of order are found.</text>
  <rect x="240" y="198" width="255" height="52" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="252" y="209" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="269" y="218" fill="#e2e8f0" fontSize="10" fontFamily="system-ui, sans-serif">Record / clean what is found</text>
  <text x="269" y="236" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Not ticked: only reported, in the server log.</text>
  <rect x="505" y="198" width="255" height="52" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="517" y="209" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="534" y="218" fill="#e2e8f0" fontSize="10" fontFamily="system-ui, sans-serif">Send the notifications</text>
  <text x="534" y="236" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">The rules fire for the statuses put back.</text>
  <line x1="776" y1="70" x2="776" y2="262" stroke="#1f2937" strokeWidth="1"/>
  <rect x="790" y="77" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M792.5,82.5 L794.8,84.8 L798.8,80" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="807" y="86" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Active</text>
  <text x="790" y="116" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">WHEN</text>
  <text x="790" y="141" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Every day at</text>
  <rect x="970" y="128" width="70" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="980" y="142.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">03:00</text>
  <text x="790" y="171" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Invoices of the last</text>
  <rect x="970" y="158" width="40" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="980" y="172.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">1</text>
  <text x="1016" y="171" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">days</text>
  <rect x="790" y="190" width="270" height="60" rx="10" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="802" y="210" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Every day at 03:00, the invoices of the</text>
  <text x="802" y="224" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">last 1 day(s) are checked: integrity with</text>
  <text x="802" y="238" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">the platform, order of the lifecycle.</text>
  <line x1="240" y1="280" x2="1080" y2="280" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="292" width="55" height="22" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="267.5" y="306.5" fill="#f87171" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Delete</text>
  <rect x="830" y="292" width="80" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="870.0" y="306.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Cancel</text>
  <rect x="920" y="292" width="160" height="22" rx="5" fill="url(#lck-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1000.0" y="306.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save and apply</text>
  <rect x="20" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Description</text>
  <text x="30" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">shown in the list</text>
  <line x1="200" y1="97.0" x2="240" y2="95" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lck-arrow)"/>
  <rect x="20" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">What is checked</text>
  <text x="30" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">cards ticked or not</text>
  <line x1="200" y1="167.0" x2="240" y2="162" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lck-arrow)"/>
  <rect x="20" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Report or repair</text>
  <text x="30" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Record / clean ticked: repaired</text>
  <line x1="200" y1="247.0" x2="240" y2="220" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lck-arrow)"/>
  <rect x="1120" y="70" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="85" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Active</text>
  <text x="1130" y="98" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">off: kept, never run</text>
  <line x1="1120" y1="87.0" x2="850" y2="82" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lck-arrow)"/>
  <rect x="1120" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">When</text>
  <text x="1130" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">one time field · window in days</text>
  <line x1="1120" y1="157.0" x2="1040" y2="140" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lck-arrow)"/>
  <rect x="1120" y="210" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="225" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The sentence</text>
  <text x="1130" y="238" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">what the job will do</text>
  <line x1="1120" y1="227.0" x2="1060" y2="220" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lck-arrow)"/>
  <rect x="1120" y="286" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="301" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Save and apply</text>
  <text x="1130" y="314" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">schedules reloaded at once</text>
  <line x1="1120" y1="303.0" x2="1080" y2="303" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lck-arrow)"/>
</svg>

---

## The check's editor \{#editor\}

The editor reads like a sentence: **what is checked** on the left, **whether it runs and when** on the right, and under them one sentence saying it — *Every day at 03:00, the invoices of the last 1 day(s) are checked: integrity with the platform, order of the lifecycle.*

| Field | Description |
|---|---|
| **Description** | Free text shown in the list (e.g. *Nightly reconciliation*). |
| **What is checked** | Four cards, ticked or not (below). |
| **Active** | Off: the check stays in the list but never runs — the sentence then reads *Off — nothing runs until Active is ticked.* |
| **Every day at** | Time of day the check runs, in the server's time zone, typed as one field (`03:00`). |
| **Invoices of the last … days** | The integrity window. The platform's events of these days are read again; reading again what is recorded changes nothing, so a wide window is safe. |

| Card | Effect |
|---|---|
| **Integrity with the platform** | Statuses the platform delivered but the poll missed are found again. |
| **Order of the lifecycle** | Events recorded out of order are found. |
| **Record / clean what is found** | Ticked: the missing statuses are put back at their place and the events in order. Not ticked: only reported, in the server log. |
| **Send the notifications** | The [notification rules](../../management/notification-rules.md) fire for the statuses put back. |

With neither of the first two cards ticked, the sentence says *nothing is checked: tick what to check*.

**Save and apply** writes the check and reloads NomaUBL's schedules at once — no server restart. **Delete** removes it, after a confirmation. **Cancel** asks first when something was changed.

A new check's name uses letters, digits, `-` and `_`: it becomes the name of its file in NomaUBL.

The scheduled check always asks every lifecycle endpoint and never replaces an existing status: the **Lifecycle endpoint** and **Replace existing status** options belong to the manual [Status integrity](../retrieve-statuses.md#status-integrity) check.

:::info[Report first, repair once confident]
Start a new check with **Record / clean what is found** left off and read what a few runs report before ticking it — the [Status integrity](../retrieve-statuses.md#status-integrity) and [Lifecycle order](../retrieve-statuses.md#lifecycle-order) screens show exactly which events would be recorded or put back in order.
:::

---

## Command line

The same two checks run from the CLI for a cron outside the web server:

```bash
# Integrity check — record the missing platform statuses
java -jar nomaubl.jar -status-integrity <configFile> [--lookback <days>] [--since <ISO>] [--until <ISO>] [--company <kco>] [--apply] [--notify]

# Order check — put back in order the events recorded out of order
java -jar nomaubl.jar -status-order-check <configFile> [--apply]
```

| Flag | Effect |
|---|---|
| **`--lookback <days>`** | Integrity window in days (default: the last day). |
| **`--since <ISO>`** | Start of the window as an ISO instant (e.g. `2026-09-01T00:00:00Z`); overrides `--lookback`. |
| **`--until <ISO>`** | End of the window. |
| **`--company <kco>`** | One company only. |
| **`--apply`** | Apply the repairs; omit to report only. |
| **`--notify`** | Fire the notification rules for the statuses recorded (integrity only). |

---

## Tips & best practices

- **One nightly repair, one wider report.** A `1`-day repair every night keeps the lifecycle current; a weekly `7`-day check with *Record / clean what is found* off catches what the nightly window missed without changing any data on its own.
- **The repairs are the Integrity screens'.** Nothing here does more than the manual [Status integrity and Lifecycle order](../retrieve-statuses.md#integrity-checks) checks — the job only puts them on a timer.
- **Leave the notifications off for wide catch-up runs.** Recording a large window with *Send the notifications* (or `--notify`) on can flood recipients with past transitions; tick it only on the tight nightly window.
