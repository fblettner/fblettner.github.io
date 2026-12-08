---
title: Cutover plans
description: "Liberty Next cutover plans: the go-live of an upgrade or a project, task by task — a plan made from a template an application ships or empty, phases before the go-live, in its window and after it, tasks with team, owner, referent, contributors, application, entity, file, kind, minutes, dependencies and due dates, the window computed from T0 with its critical path, kept per application and environment, a plan exported and imported between installations."
keywords: [Liberty Next, cutover plan, go-live, upgrade, implementation project, runbook, T0, critical path, rehearsal, go / no-go, cutover template, sample plans, referent, contributors, export plan, import plan, .cutover.json]
---

# Cutover plans

A **cutover plan** describes the go-live of an upgrade or a project task by task: what has to be ready in the weeks before, what is done during the window when the applications are stopped, and what is watched after it. The plan is **planned** (who does what, how long it takes, what waits for what), **rehearsed** on a lower environment, then **run live** on the night of the go-live — see [Rehearsals and go-live](./runs.md).

Cutover plans belong to an application: a menu entry of type **page** whose target is `/cutover/<app>` opens them — for example **Reviews → Cutover plans** in [Nomajde](../../nomajde/reviews/cutover-plans.md). An application may ship **templates**, each a ready-made plan for one kind of go-live; a plan made from a template is then its own, and changes made to it never touch the template.

---

## At a glance

<svg viewBox="0 0 1200 518" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="cop-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="cop-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="cop-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="cop-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="482" rx="14" fill="url(#cop-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Cutover plans</text>
  <text x="240" y="62" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">The go-live of an upgrade or a project, task by task: planned, rehearsed, run.</text>
  <rect x="240" y="84" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="270.5" y="98.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">← Plans</text>
  <text x="316" y="92" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">ERP upgrade — weekend</text>
  <text x="316" y="106" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">T0 2026-12-12 21:00 · Must end by 2026-12-13 11:00</text>
  <rect x="618" y="114" width="81" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="658.5" y="128.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Excel runbook</text>
  <rect x="705" y="114" width="106" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="758.0" y="128.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Import the runbook</text>
  <rect x="817" y="114" width="46" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="840.0" y="128.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Export</text>
  <rect x="869" y="114" width="91" height="22" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="914.5" y="128.5" fill="#f87171" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Delete the plan</text>
  <text x="240" y="152" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">GO-LIVE STARTS (T0)</text>
  <rect x="240" y="157" width="200" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="171.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">2026-12-12   21:00</text>
  <text x="452" y="152" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">MUST END BY</text>
  <rect x="452" y="157" width="200" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="462" y="171.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">2026-12-13   11:00</text>
  <text x="664" y="152" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">STATE</text>
  <rect x="664" y="157" width="120" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="674" y="171.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Planned ▾</text>
  <rect x="240.0" y="190" width="136.0" height="38" rx="8" fill="rgba(50,215,75,0.08)" stroke="rgba(50,215,75,0.55)" strokeWidth="1.1"/>
  <text x="250.0" y="206" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Overview</text>
  <text x="250.0" y="220" fill="#94a3b8" fontSize="7.4" fontFamily="system-ui, sans-serif">Where the plan stands</text>
  <rect x="386.0" y="190" width="136.0" height="38" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.1"/>
  <text x="396.0" y="206" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Tasks</text>
  <text x="396.0" y="220" fill="#94a3b8" fontSize="7.4" fontFamily="system-ui, sans-serif">Every task, changed beside</text>
  <rect x="532.0" y="190" width="136.0" height="38" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.1"/>
  <text x="542.0" y="206" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Timeline</text>
  <text x="542.0" y="220" fill="#94a3b8" fontSize="7.4" fontFamily="system-ui, sans-serif">The window from T0</text>
  <rect x="678.0" y="190" width="136.0" height="38" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.1"/>
  <text x="688.0" y="206" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Runs</text>
  <text x="688.0" y="220" fill="#94a3b8" fontSize="7.4" fontFamily="system-ui, sans-serif">Rehearsals and the go-live</text>
  <rect x="824.0" y="190" width="136.0" height="38" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.1"/>
  <text x="834.0" y="206" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Resources</text>
  <text x="834.0" y="220" fill="#94a3b8" fontSize="7.4" fontFamily="system-ui, sans-serif">The project's people</text>
  <rect x="240.0" y="240" width="97.71428571428571" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="249.0" y="262" fill="#4ade80" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">10 / 44</text>
  <text x="249.0" y="275" fill="#94a3b8" fontSize="6.6" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">TASKS DONE</text>
  <rect x="343.7142857142857" y="240" width="97.71428571428571" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="352.7142857142857" y="262" fill="#4ade80" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">0</text>
  <text x="352.7142857142857" y="275" fill="#94a3b8" fontSize="6.6" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">TO REVIEW OR FAILED</text>
  <rect x="447.42857142857144" y="240" width="97.71428571428571" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="456.42857142857144" y="262" fill="#f87171" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">3</text>
  <text x="456.42857142857144" y="275" fill="#94a3b8" fontSize="6.6" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">OVERDUE</text>
  <rect x="551.1428571428571" y="240" width="97.71428571428571" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="560.1428571428571" y="262" fill="#4a9eff" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">10 h 30</text>
  <text x="560.1428571428571" y="275" fill="#94a3b8" fontSize="6.6" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">THE WINDOW TAKES</text>
  <rect x="654.8571428571429" y="240" width="97.71428571428571" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="663.8571428571429" y="262" fill="#4a9eff" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">14 h 00</text>
  <text x="663.8571428571429" y="275" fill="#94a3b8" fontSize="6.6" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">THE WINDOW ALLOWS</text>
  <rect x="758.5714285714286" y="240" width="97.71428571428571" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="767.5714285714286" y="262" fill="#4ade80" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">3 h 30</text>
  <text x="767.5714285714286" y="275" fill="#94a3b8" fontSize="6.6" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">MARGIN</text>
  <rect x="862.2857142857142" y="240" width="97.71428571428571" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="871.2857142857142" y="262" fill="#f87171" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">17</text>
  <text x="871.2857142857142" y="275" fill="#94a3b8" fontSize="6.6" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">ON THE CRITICAL PATH</text>
  <rect x="240" y="298" width="720" height="196" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="316" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">PHASES</text>
  <text x="252" y="338" fill="#cbd5e1" fontSize="7.8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PHASE</text>
  <text x="462" y="338" fill="#cbd5e1" fontSize="7.8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">WHEN</text>
  <text x="652" y="338" fill="#cbd5e1" fontSize="7.8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TASKS</text>
  <text x="712" y="338" fill="#cbd5e1" fontSize="7.8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DONE</text>
  <text x="772" y="338" fill="#cbd5e1" fontSize="7.8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">REVIEW / FAILED</text>
  <text x="872" y="338" fill="#cbd5e1" fontSize="7.8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PROGRESS</text>
  <line x1="248" y1="348" x2="952" y2="348" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="362" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">1 · Preparation</text>
  <text x="252" y="373" fill="#64748b" fontSize="7.8" fontFamily="system-ui, sans-serif">before the go-live</text>
  <text x="462" y="366" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">2026-11-14 → 2026-12-05</text>
  <text x="652" y="366" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">19</text>
  <text x="712" y="366" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">10</text>
  <rect x="872" y="360" width="80" height="6" rx="3" fill="#0a0e1a" stroke="#334155" strokeWidth="0.8"/>
  <rect x="872" y="360" width="42.1" height="6" rx="3" fill="#4ade80"/>
  <line x1="248" y1="376" x2="952" y2="376" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="390" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">2 · Freeze and shutdown</text>
  <text x="252" y="401" fill="#64748b" fontSize="7.8" fontFamily="system-ui, sans-serif">in the window</text>
  <text x="462" y="394" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">T+0:00 → T+3:00</text>
  <text x="652" y="394" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">7</text>
  <text x="712" y="394" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">0</text>
  <rect x="872" y="388" width="80" height="6" rx="3" fill="#0a0e1a" stroke="#334155" strokeWidth="0.8"/>
  <line x1="248" y1="404" x2="952" y2="404" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="418" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">3 · Upgrade</text>
  <text x="252" y="429" fill="#64748b" fontSize="7.8" fontFamily="system-ui, sans-serif">in the window</text>
  <text x="462" y="422" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">T+2:30 → T+8:30</text>
  <text x="652" y="422" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">9</text>
  <text x="712" y="422" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">0</text>
  <rect x="872" y="416" width="80" height="6" rx="3" fill="#0a0e1a" stroke="#334155" strokeWidth="0.8"/>
  <line x1="248" y1="432" x2="952" y2="432" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="446" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">4 · Validation</text>
  <text x="252" y="457" fill="#64748b" fontSize="7.8" fontFamily="system-ui, sans-serif">in the window</text>
  <text x="462" y="450" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">T+8:30 → T+10:30</text>
  <text x="652" y="450" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">5</text>
  <text x="712" y="450" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">0</text>
  <rect x="872" y="444" width="80" height="6" rx="3" fill="#0a0e1a" stroke="#334155" strokeWidth="0.8"/>
  <line x1="248" y1="460" x2="952" y2="460" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="474" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">5 · Opening and hypercare</text>
  <text x="252" y="485" fill="#64748b" fontSize="7.8" fontFamily="system-ui, sans-serif">after the go-live</text>
  <text x="462" y="478" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">2026-12-13 → 2026-12-17</text>
  <text x="652" y="478" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">4</text>
  <text x="712" y="478" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">0</text>
  <rect x="872" y="472" width="80" height="6" rx="3" fill="#0a0e1a" stroke="#334155" strokeWidth="0.8"/>
  <rect x="20" y="50" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="65" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Back to the plans</text>
  <text x="30" y="78" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the list of this environment</text>
  <line x1="200" y1="67" x2="240" y2="95" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cop-arrow)"/>
  <rect x="20" y="196" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Five views</text>
  <text x="30" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">overview to resources</text>
  <line x1="200" y1="213" x2="240" y2="209" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cop-arrow)"/>
  <rect x="20" y="302" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="317" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Phases</text>
  <text x="30" y="330" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">before · in the window · after</text>
  <line x1="200" y1="319" x2="252" y2="358" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cop-arrow)"/>
  <rect x="20" y="142" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="157" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">T0 and the end</text>
  <text x="30" y="170" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">moving T0 moves the due dates</text>
  <line x1="200" y1="159" x2="240" y2="168" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cop-arrow)"/>
  <rect x="1000" y="60" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="75" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Excel runbook</text>
  <text x="1010" y="88" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">download it, import it filled</text>
  <line x1="1000" y1="77" x2="658.5" y2="114" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cop-arrow)"/>
  <rect x="1000" y="222" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="237" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Margin or overrun</text>
  <text x="1010" y="250" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">window against the end</text>
  <line x1="1000" y1="239" x2="807.4285714285714" y2="260" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cop-arrow)"/>
  <rect x="1000" y="292" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="307" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Critical path</text>
  <text x="1010" y="320" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the chain that sets the end</text>
  <line x1="1000" y1="309" x2="950" y2="278" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cop-arrow)"/>
  <rect x="1000" y="392" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="407" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Progress</text>
  <text x="1010" y="420" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">done and skipped tasks</text>
  <line x1="1000" y1="409" x2="952" y2="364" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cop-arrow)"/>
  <rect x="1000" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Export · Import a plan</text>
  <text x="1010" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">to another installation</text>
  <line x1="1000" y1="167" x2="840.0" y2="136" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cop-arrow)"/>
</svg>

---

## The plans of an application \{#plans\}

The page opens on the list of the plans of the **environment picked** — the database chosen in the selector under the application list (see [Pools](../connectors.md#pools)). Two environments of the same application keep their own plans: switching the environment shows the other one's list.

| Column | Content |
|---|---|
| **Plan** | The name given at creation. A click opens the plan. |
| **Template** | The template the plan was made from; blank for a plan started empty. |
| **Go-live starts (T0)** | The moment the window opens. |
| **Must end by** | The moment the window has to be over. |
| **Tasks** / **Done** | How many tasks the plan holds, how many are done or skipped; an orange count beside **Done** gives the tasks to review or failed. |
| **State** | Draft, Planned, Running, Done or Cancelled. |

**Read again** reloads the list; **Import a plan** makes a new plan from a plan's file — see [Move a plan to another installation](#transfer); **New plan** opens the creation dialog. Moments are shown and entered in the browser's time zone.

---

## A new plan \{#new\}

**New plan** opens *New cutover plan*. Each template the application ships is a card: its name, what it covers, its first sections as examples — a data migration named once, not once per object —, and three figures — the number of phases, of tasks, and the length of the window (`window ≈ 10 h 30`, in days beyond two: `window ≈ 3.5 d`).

| Field | Content |
|---|---|
| **Name** | Required — up to 200 characters. |
| **Go-live starts (T0)** | Optional at creation; without it the window is shown in hours from T0 (`T+2:30`) and the due dates stay blank. |
| **Must end by** | Optional; when given, it must come after T0. |

**Create from the template** makes the plan from the card selected; **Start empty** makes a plan with three phases — *Preparation* (before the go-live), *Cutover* (the window) and *Hypercare* (after it) — and no task. The new plan opens at once. An application that ships no template only offers **Start empty**.

A plan made from a template takes a copy of all its phases, sections and tasks in English and French. Before and after the window, each task's due date is set from T0 by its section (for example 28 days before); in the window, each task waits for the one before it.

---

## Move a plan to another installation \{#transfer\}

A plan prepared on one Liberty installation — a test platform, the integrator's — moves to another one as a file.

**Export**, in the plan's header, downloads `<plan name>.cutover.json`: its window, its notes, its phases and its tasks in plan order, each with its team, owner, referent, contributors, application, entity, file, kind, minutes, what it waits for, status, comments and due date, and the plan's [resources](./views.md#resources). Its runs are not in it, nor when its tasks were started or finished.

**Import a plan**, on the list of plans, reads such a file: the dialog says what it holds — its phases, its tasks, its owners, and how many of its tasks are started or done — and makes a **new plan** of it in the application and the environment picked.

| Field | Content |
|---|---|
| **Name** | The file's plan name, which can be changed. |
| **Every task back to To do** | Ticked by default: a plan moved to another platform starts afresh — its tasks go back to *To do*, their comments are kept. Untick it to keep the statuses as in the file. |

The file is checked whole before anything is written, and every problem is named with its task: an unknown phase, kind or status, a wait for a code that is not in the file, a code used twice, negative minutes, a text too long, a wrong date. A file of another application is refused (*import it in its own application*), and so is a file written by a newer Liberty. A resource keeps its Liberty user when this installation has that user.

---

## Phases, sections and tasks \{#tasks\}

### Phases

A plan is cut into **phases**, each in one of three places:

| Place | Its tasks |
|---|---|
| **Before the go-live** | Have a **due date**: preparation, installation in the lower environments, tests, the go / no-go meeting. |
| **In the window** | Have a **duration** and wait for one another: the timeline is computed from T0. |
| **After the go-live** | Have a due date: opening to the users, hypercare. |

A plan may have several window phases — *Freeze and shutdown*, *Upgrade*, *Validation*… — laid out one after the other.

### Sections and codes

Inside a phase, tasks are grouped in **sections**. Each task has a **code** `phase.section.task` — `2.1.03` is the third task of the first section of the second phase. A task added later takes the next number of its section; a new section takes the next section number of its phase. The codes are what a task names when it waits for others.

### What a task holds \{#task-fields\}

| Field | Content |
|---|---|
| **Task** | What is to be done, in English and in French — the page shows the session's language, and the other one when a text is missing. |
| **Phase**, **Section** | Where the task sits. |
| **Team** | The team that does it (CNC, DBA, Business…), picked from the plan's teams or typed. |
| **Owner** | The person in charge, picked among the plan's [resources](./views.md#resources) — or, while the plan has none, among the Liberty users — or any name typed. Told when the task may start during a run — see [Who is told](./runs.md#notify). |
| **Referent** | Who validates the task, picked or typed as the owner. |
| **Contributors** | Who works on it with the owner, separated by commas (`jdoe, Jane Smith`). They are told when the task may start, as the owner is. |
| **Application** | The system the task touches: JDE, Excel, a third-party tool… The lists filter on it. |
| **Entity** | The company or entity concerned: `ALL`, a company… The lists filter on it. |
| **File** | The setup file or script the task uses: a name, a path or a link. A link is shown under its name and opens in a new tab. |
| **Kind** | **Manual**, **Check**, **Job** or **Go / no-go**. |
| **Minutes** | How long it takes. A window task of 0 minutes is a **milestone**. |
| **After (codes)** | The codes of the tasks it waits for, separated by commas, spaces or semicolons (`2.1.03, 2.1.04`). Each code must exist in the plan. In the window, they set the timeline. |
| **Due** | Tasks before or after the window: the moment it must be done by. |
| **Status** | To do, In progress, Done, Review, Failed or Skipped. *In progress* sets when it started, *Done*, *Failed* or *Skipped* when it finished. |
| **Comments, evidence** | Free text: what was checked, where the proof is. |

---

## The window from T0 \{#window\}

The window is computed from the tasks of its phases:

- a task starts when the tasks it waits for are over — when it waits for several, at the latest of their ends;
- a task that waits for nothing starts when the window phases before its own are over (the first one at T0);
- two tasks that wait for the same one run at the same time.

The **critical path** is the chain of tasks that sets the end of the window: starting from the task that ends last, each task is the one whose end made the next one start. A task on it is flagged in red in the lists; shortening the window means shortening one of these tasks.

With **Must end by**, the plan compares the length of the window with the time allowed: the overview shows the **margin**, or by how much it runs **over the window**. Tasks that wait for each other in a loop are left out of the timeline, and a banner names them.

Moving **T0** alone in the plan's header moves **Must end by** and every due date by the same amount: the whole plan follows.

---

## The plan's state \{#state\}

The header of an open plan shows its name, T0 and end, and changes them in place, along with its **State**:

| State | Meaning |
|---|---|
| **Draft** | Being written. |
| **Planned** | Agreed: the plan is the reference. |
| **Running** | The go-live has started — set when a go-live run is started on a draft or planned plan. |
| **Done** | The go-live is over — set when the go-live run is ended as done. |
| **Cancelled** | Given up. |

**Delete the plan** asks for confirmation, then deletes the plan with its tasks and its runs. Each view of the plan is described in [Plan views](./views.md).

---

## Where plans are kept \{#kept\}

Plans and their runs are kept in the framework's own database, per **application** and per **environment**: the plans of a production environment and those of a test environment never mix. An environment left blank means the application's main database.

---

## Templates an application ships \{#templates\}

For application builders: an application ships its templates as TOML files in `plugins/<app>/cutover/`, one file per template — beside the pages and functions of the application (see [Plugins](../apps/plugins.md#folder)). A file gives the template's names and description in English and French, its place in the list, its phases (`before`, `window` or `after`), their sections — a section before or after the window says how many days from T0 its tasks are due — and the tasks:

```toml
[[phases.sections]]
label = "Freeze"
fr = "Gel"
tasks = [
  ["Ops", 60, "manual", "Wait for the end of the batch chain", "Attendre la fin de la chaîne batch"],
  ["CNC", 30, "manual", "Snapshot the databases", "Prendre un instantané des bases", "with"],
]
```

A task is `[team, minutes, kind, English, French]`; a sixth value `"with"` runs it at the same time as the task before. A task's application, referent, contributors, entity and file are set on its section — for all its tasks — or by an inline table ending its row, which wins: `["DBA", 60, "manual", "Backup", "Sauvegarde", {application = "JDE", entity = "ALL"}]`. A section can also cross a list of objects with a list of steps — one section per object, one task per step —, which suits a data migration. The files are read when the dialog opens: a changed template is offered without a restart, to new plans only.

---

## Sample plans \{#samples\}

To look at the feature or try it out, the job step `liberty.cutover.samples:j_sample_plans` makes **one sample plan per template** of an application, named after the template (`… — sample`):

- its go-live 14 days ahead at 20:00 UTC (`days_ahead`), and its end a quarter beyond the window's length;
- state *Planned*, the tasks before the go-live whose due date has passed already done;
- with `rehearsal` (on by default), a rehearsal under way: the first window tasks done with real durations a little over or under the plan, the next one in progress.

The step takes the application in `app`. The plans are made for the environment the step runs on. Run again, it replaces the sample plans it made, and nothing else. Nomajde ships it as the job *Sample cutover plans* — see [Nomajde → Cutover plans](../../nomajde/reviews/cutover-plans.md#samples).

---

## Access \{#access\}

| Permission | Gives |
|---|---|
| `cutover:<app>` | Opens the plans of the application, their views, their runs and their resources; downloads the Excel runbook and exports a plan — read only. |
| `cutover:<app>:change` | Creates, changes and deletes plans, tasks and resources, imports a plan or a filled runbook, starts and follows runs. Includes the read. |

Both come from the menu entry that opens `/cutover/<app>`: on a role, the entry (or its folder) in **Read** gives `cutover:<app>`, in **Read and change** gives `cutover:<app>:change` — see [The Access tab](../build/secure/roles-and-permissions.md#access). The application must be covered by the licence.

---

## Tips & best practices \{#tips\}

- Fill **Must end by** as soon as the window is agreed: the margin and the shaded overrun on the timeline only appear with it.
- Name a Liberty user as **owner** of the window tasks: they are told when their task may start, by the inbox and by mail. For the project's people who have no account, add them as [resources](./views.md#resources) with their e-mail.
- Fill **Application** and **Entity** on a large plan: each team then filters the tasks and the live board on its own system or company.
- Rehearse at least once on a lower environment, then use **Take its durations as the plan** so that the go-live plan rests on measured times.
- Keep the evidence of each check in **Comments, evidence**: the Excel runbook carries it.

---

## Related

- [Plan views](./views.md) — the overview, the tasks, the timeline and the Excel runbook.
- [Rehearsals and go-live](./runs.md) — a run followed live and compared with the plan.
- [Nomajde → Cutover plans](../../nomajde/reviews/cutover-plans.md) — the three templates for JD Edwards EnterpriseOne.
- [Menu item types](../build/menus/item-types.md) — the `page` entry that opens the plans.
