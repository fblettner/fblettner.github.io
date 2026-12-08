---
title: Rehearsals and go-live
description: "Runs of a Liberty Next cutover plan: a rehearsal on a lower environment, then the go-live — the window's tasks copied and followed live (clock since T0, ahead or behind, expected end, Start / Done / Failed / Review / Skip, notes and log, filtered by application or entity), owners and contributors told when their task may start, runs compared with the plan phase by phase, lessons, real durations taken as the plan."
keywords: [Liberty Next, cutover plan, rehearsal, dress rehearsal, go-live, run, live board, go / no-go, rollback, lessons learned, notifications]
---

# Rehearsals and go-live

A **run** is one execution of a [cutover plan](./overview.md)'s window: a **rehearsal** on a lower environment, as many as needed, then the **go-live**. It is opened from the **Runs** view of the plan, followed live during the night, then compared with the plan and with the other runs.

---

## At a glance

<svg viewBox="0 0 1200 445" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="col-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="col-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="col-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="col-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="384" rx="14" fill="url(#col-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <rect x="240" y="36" width="72" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="276.0" y="50.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">← The plan</text>
  <text x="320" y="45" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">ERP upgrade — weekend · Rehearsal 1</text>
  <text x="320" y="60" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">Rehearsal · PY920 · T0 2026-11-28 17:35 · refreshed every 30 s</text>
  <rect x="786" y="66" width="174" height="22" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="873.0" y="80.5" fill="#f87171" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Cancel the run (no-go, rollback)</text>
  <rect x="706" y="66" width="74" height="22" rx="5" fill="url(#col-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="743.0" y="80.5" fill="#e2e8f0" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">End the run</text>
  <rect x="636" y="68" width="53" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="662.5" y="80.2" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Running</text>
  <rect x="240" y="96" width="250" height="92" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="112" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SINCE T0</text>
  <text x="252" y="140" fill="#e2e8f0" fontSize="22" fontWeight="700" fontFamily="system-ui, sans-serif">T+5:07</text>
  <rect x="252" y="150" width="226" height="7" rx="3.5" fill="#0a0e1a" stroke="#334155" strokeWidth="0.8"/>
  <rect x="252" y="150" width="118" height="7" rx="3.5" fill="#4a9eff"/>
  <rect x="430" y="149" width="2" height="9" fill="#fb923c"/>
  <text x="252" y="172" fill="#fb923c" fontSize="8" fontWeight="700" fontFamily="system-ui, sans-serif">0 h 25 behind the plan</text>
  <text x="252" y="183" fill="#94a3b8" fontSize="7" fontFamily="system-ui, sans-serif">expected end 2026-11-29 04:00 · must end 2026-11-29 07:35</text>
  <rect x="500.0" y="96" width="87.2" height="56" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="509.0" y="118" fill="#4ade80" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">5 / 21</text>
  <text x="509.0" y="143" fill="#94a3b8" fontSize="6.6" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">DONE</text>
  <rect x="593.2" y="96" width="87.2" height="56" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="602.2" y="118" fill="#4a9eff" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">1</text>
  <text x="602.2" y="143" fill="#94a3b8" fontSize="6.6" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">RUNNING</text>
  <rect x="686.4" y="96" width="87.2" height="56" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="695.4" y="118" fill="#4ade80" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">0</text>
  <text x="695.4" y="134" fill="#94a3b8" fontSize="6.6" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">WAITING ON A</text>
  <text x="695.4" y="143" fill="#94a3b8" fontSize="6.6" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">DECISION</text>
  <rect x="779.6" y="96" width="87.2" height="56" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="788.6" y="118" fill="#c084fc" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">1</text>
  <text x="788.6" y="143" fill="#94a3b8" fontSize="6.6" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">MAY START</text>
  <rect x="872.8" y="96" width="87.2" height="56" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="881.8" y="118" fill="#e2e8f0" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">14</text>
  <text x="881.8" y="143" fill="#94a3b8" fontSize="6.6" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">TO COME</text>
  <rect x="240" y="198" width="440" height="104" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="216" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">NOW</text>
  <line x1="246" y1="226" x2="674" y2="226" stroke="#1f2937" strokeWidth="1"/>
  <rect x="241" y="228" width="2.5" height="32" fill="#f87171"/>
  <text x="252" y="242" fill="#94a3b8" fontSize="8" fontFamily="ui-monospace, monospace">2.1.06</text>
  <text x="292" y="241" fill="#e2e8f0" fontSize="8.8" fontFamily="system-ui, sans-serif">Backup of the databases</text>
  <rect x="292" y="246" width="59" height="13" rx="6.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="321.5" y="255.7" fill="#4a9eff" fontSize="6.8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">In progress</text>
  <text x="357" y="256" fill="#64748b" fontSize="7.2" fontFamily="system-ui, sans-serif">DBA · 1 h 00 · Started 2026-11-28 21:42</text>
  <rect x="630" y="234" width="40" height="19" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="650.0" y="247.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Review</text>
  <rect x="586" y="234" width="40" height="19" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="606.0" y="247.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Failed</text>
  <rect x="551" y="234" width="31" height="19" rx="5" fill="url(#col-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="566.5" y="247.0" fill="#e2e8f0" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Done</text>
  <line x1="246" y1="262" x2="674" y2="262" stroke="#1f2937" strokeWidth="1"/>
  <rect x="241" y="264" width="2.5" height="32" fill="#f87171"/>
  <text x="252" y="278" fill="#94a3b8" fontSize="8" fontFamily="ui-monospace, monospace">2.1.07</text>
  <text x="292" y="277" fill="#e2e8f0" fontSize="8.8" fontFamily="system-ui, sans-serif">Snapshot the databases (rollback)</text>
  <rect x="292" y="282" width="52" height="13" rx="6.5" fill="rgba(168,85,247,0.18)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="318.0" y="291.7" fill="#c084fc" fontSize="6.8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">may start</text>
  <text x="350" y="292" fill="#64748b" fontSize="7.2" fontFamily="system-ui, sans-serif">CNC · MJONES · 0 h 30</text>
  <rect x="639" y="270" width="31" height="19" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="654.5" y="283.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Skip</text>
  <rect x="604" y="270" width="31" height="19" rx="5" fill="url(#col-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="619.5" y="283.0" fill="#e2e8f0" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Done</text>
  <rect x="564" y="270" width="36" height="19" rx="5" fill="url(#col-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="582.0" y="283.0" fill="#e2e8f0" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Start</text>
  <rect x="690" y="198" width="270" height="194" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="702" y="216" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">WHAT HAPPENED</text>
  <rect x="702" y="226" width="196" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="712" y="240.5" fill="#475569" fontSize="8.5" fontFamily="system-ui, sans-serif">Write in the log…</text>
  <rect x="904" y="226" width="46" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="927.0" y="240.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Add</text>
  <text x="702" y="264" fill="#64748b" fontSize="7.2" fontFamily="system-ui, sans-serif">11-28 21:42</text>
  <text x="754" y="264" fill="#94a3b8" fontSize="7.2" fontFamily="ui-monospace, monospace"></text>
  <text x="786" y="264" fill="#cbd5e1" fontSize="7.6" fontFamily="system-ui, sans-serif">notified — JSMITH (2.1.07)</text>
  <text x="950" y="264" fill="#64748b" fontSize="7" textAnchor="end" fontFamily="system-ui, sans-serif">MJONES</text>
  <text x="702" y="284" fill="#64748b" fontSize="7.2" fontFamily="system-ui, sans-serif">11-28 21:42</text>
  <text x="754" y="284" fill="#94a3b8" fontSize="7.2" fontFamily="ui-monospace, monospace">2.1.06</text>
  <text x="786" y="284" fill="#cbd5e1" fontSize="7.6" fontFamily="system-ui, sans-serif">In progress</text>
  <text x="950" y="284" fill="#64748b" fontSize="7" textAnchor="end" fontFamily="system-ui, sans-serif">MJONES</text>
  <text x="702" y="304" fill="#64748b" fontSize="7.2" fontFamily="system-ui, sans-serif">11-28 21:41</text>
  <text x="754" y="304" fill="#94a3b8" fontSize="7.2" fontFamily="ui-monospace, monospace">2.1.05</text>
  <text x="786" y="304" fill="#cbd5e1" fontSize="7.6" fontFamily="system-ui, sans-serif">Done</text>
  <text x="950" y="304" fill="#64748b" fontSize="7" textAnchor="end" fontFamily="system-ui, sans-serif">MJONES</text>
  <text x="702" y="324" fill="#64748b" fontSize="7.2" fontFamily="system-ui, sans-serif">11-28 21:20</text>
  <text x="754" y="324" fill="#94a3b8" fontSize="7.2" fontFamily="ui-monospace, monospace"></text>
  <text x="786" y="324" fill="#cbd5e1" fontSize="7.6" fontFamily="system-ui, sans-serif">note — DBA on call</text>
  <text x="950" y="324" fill="#64748b" fontSize="7" textAnchor="end" fontFamily="system-ui, sans-serif">JSMITH</text>
  <text x="702" y="344" fill="#64748b" fontSize="7.2" fontFamily="system-ui, sans-serif">11-28 21:15</text>
  <text x="754" y="344" fill="#94a3b8" fontSize="7.2" fontFamily="ui-monospace, monospace">2.1.04</text>
  <text x="786" y="344" fill="#cbd5e1" fontSize="7.6" fontFamily="system-ui, sans-serif">Done</text>
  <text x="950" y="344" fill="#64748b" fontSize="7" textAnchor="end" fontFamily="system-ui, sans-serif">JSMITH</text>
  <text x="702" y="364" fill="#64748b" fontSize="7.2" fontFamily="system-ui, sans-serif">11-28 17:35</text>
  <text x="754" y="364" fill="#94a3b8" fontSize="7.2" fontFamily="ui-monospace, monospace"></text>
  <text x="786" y="364" fill="#cbd5e1" fontSize="7.6" fontFamily="system-ui, sans-serif">run started — Rehearsal 1</text>
  <text x="950" y="364" fill="#64748b" fontSize="7" textAnchor="end" fontFamily="system-ui, sans-serif">JSMITH</text>
  <rect x="240" y="312" width="440" height="80" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="330" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">EVERY TASK OF THE RUN</text>
  <text x="252" y="352" fill="#94a3b8" fontSize="8" fontFamily="ui-monospace, monospace">2.1.02</text>
  <text x="292" y="352" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Wait for the end of the batch chain</text>
  <text x="520" y="352" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">1 h 00</text>
  <text x="560" y="352" fill="#f87171" fontSize="8" fontWeight="700" fontFamily="system-ui, sans-serif">1 h 18</text>
  <rect x="600" y="340" width="54" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="607" y="352.5" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Done ▾</text>
  <rect x="658" y="340" width="18" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="667" y="352.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">✎</text>
  <text x="252" y="376" fill="#94a3b8" fontSize="8" fontFamily="ui-monospace, monospace">2.1.03</text>
  <text x="292" y="376" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Suspend the scheduled jobs</text>
  <text x="520" y="376" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">0 h 20</text>
  <text x="560" y="376" fill="#cbd5e1" fontSize="8" fontFamily="system-ui, sans-serif">0 h 20</text>
  <rect x="600" y="364" width="54" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="607" y="376.5" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Done ▾</text>
  <rect x="658" y="364" width="18" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="667" y="376.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">✎</text>
  <rect x="20" y="30" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="45" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Back to the plan</text>
  <text x="30" y="58" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the Runs view</text>
  <line x1="200" y1="47.0" x2="240" y2="47" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#col-arrow)"/>
  <rect x="20" y="120" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Clock since T0</text>
  <text x="30" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ahead or behind, expected end</text>
  <line x1="200" y1="137.0" x2="252" y2="166" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#col-arrow)"/>
  <rect x="20" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Now</text>
  <text x="30" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">one click per status</text>
  <line x1="200" y1="247.0" x2="292" y2="250" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#col-arrow)"/>
  <rect x="20" y="372" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="387" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Took / planned</text>
  <text x="30" y="400" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">in red when over by 10 %</text>
  <line x1="200" y1="389.0" x2="572" y2="356" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#col-arrow)"/>
  <rect x="1000" y="40" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="55" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">End or cancel</text>
  <text x="1010" y="68" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a no-go, a rollback</text>
  <line x1="1000" y1="57.0" x2="960" y2="77" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#col-arrow)"/>
  <rect x="1000" y="120" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Where the run stands</text>
  <text x="1010" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">refreshed every 30 s</text>
  <line x1="1000" y1="137.0" x2="960" y2="124" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#col-arrow)"/>
  <rect x="1000" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The log</text>
  <text x="1010" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">statuses, notes, who was told</text>
  <line x1="1000" y1="247.0" x2="960" y2="266" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#col-arrow)"/>
  <rect x="1000" y="398" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="413" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">✎ Comment on a task</text>
  <text x="1010" y="426" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">kept as a lesson</text>
  <line x1="1000" y1="415.0" x2="678" y2="380" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#col-arrow)"/>
</svg>

---

## Start a run \{#start\}

The **Runs** view offers **Start a rehearsal** and **Start the go-live**. Both open the same dialog:

| Field | Content |
|---|---|
| **Name** | Blank: *Rehearsal 1*, *Rehearsal 2*… or *Go-live*. |
| **Environment** | Where the run takes place, as free text — `PY920`, `PP — dress rehearsal`. |
| **Real T0 (blank: now)** | When the run started — for a run entered afterwards. |

**Start** copies the tasks of the plan's window phases into the run and opens its live board. A plan changed afterwards does not change a run already started. A plan with no task in its window cannot be run. Starting the go-live of a plan in *Draft* or *Planned* sets it *Running*.

### The runs of a plan

The **Runs** view lists the runs, the latest first:

| Column | Content |
|---|---|
| **Run** | Its name — a click opens its live board. |
| **Kind** | *Rehearsal* or *Go-live*. |
| **Environment** | As entered. |
| **T0** | When it started. |
| **Done** | Tasks done or skipped, out of the run's tasks. |
| **Took / planned** | The real length — the expected one while it runs — against what the plan takes. |
| **Against the plan** | Behind (in red), ahead, or on the plan. |
| **State** | *Running*, *Done* or *Cancelled*. |

---

## The live board \{#live\}

The header names the plan and the run, its kind, environment and T0. While the run is going on, the board is **refreshed every 30 s**.

### Where the run stands

- **The clock**: the time since T0 (`T+5:07`), with a bar of the time gone against the expected length, the plan's length marked on it.
- **Ahead or behind**: `0 h 25 behind the plan`, `… ahead of the plan` or `on the plan` — the end computed with the real durations known so far, against the plan's.
- **expected end** and **must end** — the run's T0 plus the time the plan allows.
- **The figures**: tasks **done**, **running**, **waiting on a decision** (in review or failed), that **may start**, and **to come**.

A task **may start** when what it waits for is done or skipped; a task that waits for nothing may start when the window phases before its own are over.

On a plan whose tasks name an application or an entity, **All applications** and **All entities** narrow the lists of the board to one system or one company, with how many of the run's tasks are shown; the figures stay those of the whole run.

### Now \{#now\}

*What runs, what waits, what may start.* The tasks failed, in review, in progress and that may start — in that order — each with its application, entity and file, its team, owner, duration and start time, and the buttons of what can be done next:

| The task is | Buttons |
|---|---|
| To do (may start) | **Start**, **Done**, **Skip** |
| In progress | **Done**, **Failed**, **Review** |
| In review or failed | **Start**, **Done**, **Skip** |

Each click records who did it and when, sets the task's start or end, and writes the change in the log.

### Every task of the run

All the tasks of the run with their phase and section, team and owner, planned minutes, **Took / planned** — in red when a task took more than 10 % over its plan —, when it started, its status and its **Comments, evidence**. While the run is going on, each status can be changed from its list, **Back to do** included, and the pencil beside a comment opens *Comment on 2.1.03* — *What this task taught: the comparison of the runs lists it as a lesson.* Saving it writes the comment on the task and a note in the log; a comment alone leaves who did the task as it was.

### The log \{#log\}

*What happened* lists the last 200 events, the latest first: each change of status, the notes, the start and the end of the run, and who was notified — with the moment, the task code and the user. **Write in the log…** adds a note (Enter or **Add**); the comparison keeps these notes as lessons, with the tasks' comments.

---

## Who is told \{#notify\}

When a status frees tasks — what they waited for is now done or skipped —, the **owner** and the **contributors** of each freed task are told that it may start, each once, according to the plan's [resources](./views.md#resources):

| The person is | Told |
|---|---|
| A Liberty user — a resource linked to one, or a name that is a user name | In the inbox of the bell, and by mail where an e-mail account is set up (see [What users see](../../nomaflow/notifications.md#inbox)). |
| A resource with an e-mail and no Liberty user | By mail, to that address. |
| Neither | Not told. |

The message opens the live board of the run. The log records `notified — <person> (<code>)`. A notification that fails never stops the run.

---

## End, cancel or delete a run \{#end\}

- **End the run** closes it as *Done*; its tasks stay as they are. Ending the go-live as done sets the plan *Done*.
- **Cancel the run (no-go, rollback)** closes it as *Cancelled*.
- A closed run can no longer be changed. **Delete the run** removes it with its tasks and its log.

---

## Compare with the plan \{#compare\}

Under the list of runs, **The plan against its runs** gives one row per window phase: what the plan takes (**Planned**) and what each run really took — from the first task started to the last one finished —, in red when more than 10 % over. The last row, **To the end of the window**, compares the whole length — in red as soon as a run takes longer than the plan.

Then, per run (the latest first), a card with its name and environment:

- **Where the time went** — the tasks furthest over their plan (eight at most), planned against real;
- **Lessons** — the comments of its tasks, each with its code, then the notes written in its log.

### Take a run's durations as the plan \{#take\}

**Take its durations as the plan**, on a run with tasks done, gives each of those tasks in the plan the time it really took, rounded up to 5 minutes (5 at least), after a confirmation. The page says how many tasks changed, and the window, the critical path and the margin are computed again: the go-live is planned on measured times.

---

## Access \{#access\}

Opening the runs, their board and the comparison needs `cutover:<app>`; starting a run, changing its tasks, writing in its log, ending, cancelling or deleting it, and taking its durations need `cutover:<app>:change` — see [Access](./overview.md#access).

---

## Tips & best practices \{#tips\}

- Enter the real environment of each rehearsal: the comparison then reads *PY920 — 11 h 40, PP — 10 h 55*.
- Write in the log as the night goes — an incident, a decision, a workaround — and comment on the task it concerns: both become the lessons of the run.
- After the last rehearsal, take its durations as the plan, then check the margin before the go / no-go.

---

## Related

- [Cutover plans](./overview.md) — the plan, its tasks and its window.
- [Plan views](./views.md) — overview, tasks, timeline and Excel runbook.
- [Notifications](../../nomaflow/notifications.md) — the inbox and the e-mail account.
