---
title: Schedules
description: "When Nomaflow jobs run: a job's named schedules — each with its preset, its parameter values, its environment, when it runs and whether it is active —, the Schedule a job dialog and where it opens, the five-field cron syntax and its day-of-week numbering, timezones, the preview of the next runs, the Schedule view, and missed schedules recorded as MISSED runs."
keywords: [Nomaflow, cron, schedule, schedules, schedule a job, active, timezone, environment, Schedule view, presets, missed schedules, MISSED, grace, Liberty Next]
---

# Schedules

A job runs on its **schedules**. Each one has a **name**, says **when** the job runs — a cron expression and a timezone —, **what it runs with** — one of the job's [presets](#presets) or the job as it is, and its own values of the job's shared parameters —, its **environment**, and whether it is **active**. A job has as many as it needs — *Production nightly*, *Test weekly* — without a copy of the job. A job without any schedule runs only when someone starts it.

Schedules are set in one dialog, **Schedule a job**, opened from the Schedule page, from the Jobs page and from the job editor.

---

## Cron in Nomaflow \{#cron\}

A schedule has **five fields**:

```
┌──── minute (0-59)
│ ┌── hour (0-23)
│ │ ┌── day of month (1-31)
│ │ │ ┌── month (1-12)
│ │ │ │ ┌── day of week (mon-sun)
0 2 * * *
```

| Operator | Meaning | Example |
|---|---|---|
| `*` | every value | `* * * * *` — every minute |
| `,` | a list | `0 6,12,18 * * *` — at 06:00, 12:00 and 18:00 |
| `-` | a range | `0 9 * * mon-fri` — weekdays at 09:00 |
| `/` | a step | `*/10 * * * *` — every 10 minutes |

:::warning[Write the days of the week as names]
The scheduler numbers the days of the week from **0 = Monday** to **6 = Sunday** — not like Unix cron, where 0 is Sunday. `0 9 * * 1` runs on **Tuesday**. Write `mon`, `tue`… `sun` (`mon-fri`, `sat,sun`): the names leave no doubt, and the preview under the field confirms the days.
:::

When both the day of the month and the day of the week are set, **both** must match: `0 9 15 * mon` runs on a 15th that falls on a Monday.

| Need | Cron |
|---|---|
| Every 5 minutes | `*/5 * * * *` |
| Every hour at :15 | `15 * * * *` |
| Every day at 02:00 | `0 2 * * *` |
| Weekdays at 09:00 | `0 9 * * mon-fri` |
| Every Monday at 06:00 | `0 6 * * mon` |
| The 1st of every month at 07:00 | `0 7 1 * *` |
| Every quarter (1st of Jan, Apr, Jul, Oct) at 03:00 | `0 3 1 1,4,7,10 *` |

---

## Schedule a job \{#schedule-a-job\}

One dialog sets, changes and removes a schedule. It opens from these places:

| From | Opens on |
|---|---|
| The **Schedule** page, **Schedule a job** | Nothing picked: the **Job** is chosen first, by its name or its id. |
| The **Schedule** page, a line, or a job of *Run by hand only* | That schedule; for a job without any, a new one. |
| The **Jobs** page, the *when it runs* column of a line | The job's schedules — its first one shown, the others and *A new schedule…* in **Schedule**. |
| The **Jobs** page, the calendar icon of a line | A new schedule, the job already picked. |
| The job editor, section **Schedules** | A schedule of the job being edited, or a new one (**Add a schedule**). |

<svg viewBox="0 0 1320 584" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nfsj-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nfsj-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nfsj-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nfsj-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="330" y="20" width="660" height="544" rx="12" fill="url(#nfsj-g-card)" stroke="#334155" strokeWidth="1.4"/>
  <text x="350" y="46" fill="#4a9eff" fontSize="13" fontFamily="system-ui, sans-serif">▦</text>
  <text x="370" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Change a schedule</text>
  <line x1="330" y1="62" x2="990" y2="62" stroke="#1f2937" strokeWidth="1"/>
  <text x="350" y="80" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Job</text>
  <rect x="350" y="86" width="620" height="26" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="360" y="102.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif"></text>
  <text x="360" y="103" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">nomasx1-collect-all</text>
  <text x="490" y="103" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Collect everything</text>
  <text x="956" y="103" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">▾</text>
  <text x="350" y="124" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Schedule</text>
  <rect x="350" y="130" width="620" height="26" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="360" y="146.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Production nightly</text>
  <text x="956" y="147" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">▾</text>
  <text x="350" y="168" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Name</text>
  <rect x="350" y="174" width="620" height="26" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="360" y="190.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Production nightly</text>
  <text x="350" y="212" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Run it with</text>
  <rect x="350" y="218" width="304" height="26" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="360" y="234.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Security and SoD ▾</text>
  <text x="666" y="212" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Environment</text>
  <rect x="666" y="218" width="304" height="26" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="676" y="234.5" fill="#94a3b8" fontSize="10" fontFamily="ui-monospace, monospace">jde_prod ▾</text>
  <text x="350" y="256" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Parameters</text>
  <text x="350" y="278" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Applications</text>
  <rect x="550" y="262" width="420" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="560" y="277.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">all</text>
  <text x="350" y="302" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">What this schedule runs with. A value left as the job's (or its preset's) follows it.</text>
  <text x="350" y="318" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Schedule (cron)</text>
  <rect x="350" y="324" width="230" height="26" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="360" y="340.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">On chosen days, at a set time ▾</text>
  <text x="590" y="341" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">at</text>
  <rect x="606" y="324" width="70" height="26" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="616" y="340.5" fill="#94a3b8" fontSize="10" fontFamily="ui-monospace, monospace">02:00</text>
  <rect x="350" y="358" width="50" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="375.0" y="371.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Monday</text>
  <rect x="406" y="358" width="55" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="433.5" y="371.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Tuesday</text>
  <rect x="467" y="358" width="64" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="499.0" y="371.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Wednesday</text>
  <rect x="537" y="358" width="60" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="567.0" y="371.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Thursday</text>
  <rect x="603" y="358" width="50" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="628.0" y="371.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Friday</text>
  <rect x="659" y="358" width="60" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="689.0" y="371.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Saturday</text>
  <rect x="725" y="358" width="50" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="750.0" y="371.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Sunday</text>
  <text x="350" y="392" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">No day picked: every day.</text>
  <text x="970" y="392" fill="#cbd5e1" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">every day at 02:00</text>
  <rect x="350" y="402" width="620" height="46" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="360" y="418" fill="#64748b" fontSize="8.5" fontFamily="ui-monospace, monospace">▦ Next runs</text>
  <text x="360" y="436" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">29/11/2026 02:00 · 30/11/2026 02:00 · 01/12/2026 02:00 …</text>
  <text x="350" y="464" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Timezone</text>
  <rect x="350" y="470" width="304" height="26" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="360" y="486.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Europe/Paris ▾</text>
  <rect x="666" y="478" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M668.5,483.5 L670.8,485.8 L674.8,481" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="683" y="487" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Active</text>
  <line x1="330" y1="510" x2="990" y2="510" stroke="#1f2937" strokeWidth="1"/>
  <rect x="350" y="524" width="157" height="26" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="428.5" y="540.5" fill="#f87171" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">🗑 Remove the schedule</text>
  <rect x="926" y="524" width="44" height="26" rx="5" fill="url(#nfsj-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="948.0" y="540.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save</text>
  <rect x="863" y="524" width="55" height="26" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="890.5" y="540.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Cancel</text>
  <rect x="20" y="80" width="290" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Opened on a job</text>
  <text x="30" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">picked here from the Schedule page</text>
  <line x1="310" y1="97.0" x2="350" y2="99" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfsj-arrow)"/>
  <rect x="20" y="140" width="290" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Its schedules</text>
  <text x="30" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">or A new schedule… — one job, no copy</text>
  <line x1="310" y1="157.0" x2="350" y2="143" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfsj-arrow)"/>
  <rect x="20" y="260" width="290" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="275" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A preset, or the job as it is</text>
  <text x="30" y="288" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">its values and the steps it runs</text>
  <line x1="310" y1="277.0" x2="350" y2="231" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfsj-arrow)"/>
  <rect x="20" y="340" width="290" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="355" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Its own values</text>
  <text x="30" y="368" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">of the job's shared parameters</text>
  <line x1="310" y1="357.0" x2="350" y2="274" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfsj-arrow)"/>
  <rect x="20" y="430" width="290" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="445" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">When it runs</text>
  <text x="30" y="458" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">said in words, then previewed</text>
  <line x1="310" y1="447.0" x2="350" y2="337" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfsj-arrow)"/>
  <rect x="1010" y="200" width="290" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1020" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Its environment</text>
  <text x="1020" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">in place of the job's; blank: the job's own</text>
  <line x1="1010" y1="217.0" x2="970" y2="231" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfsj-arrow)"/>
  <rect x="1010" y="430" width="290" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1020" y="445" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Active</text>
  <text x="1020" y="458" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">unticked: kept, does not run</text>
  <line x1="1010" y1="447.0" x2="668" y2="481" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfsj-arrow)"/>
  <rect x="20" y="520" width="290" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="535" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Remove the schedule</text>
  <text x="30" y="548" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the job stays, run by hand</text>
  <line x1="310" y1="537.0" x2="350" y2="537" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfsj-arrow)"/>
</svg>

| Field | Notes |
|---|---|
| **Job** | The job scheduled, listed by its name with its id. Not shown in the job editor. |
| **Schedule** | Shown when the job has schedules: the one changed, or *A new schedule…*. |
| **Name** | What the schedule is called — *Production nightly, Test weekly…*. Unique in its job. A new one is offered the job's name, then the job's name and a number. |
| **Run it with** | One of the job's presets, or *The job as it is*. The preset gives its values, the steps it runs or skips and its log level — see [Presets and schedules](#presets). |
| **Environment** | Shown when a connector runs on several databases or servers — an API connector with one server per environment, such as NomaUBL's instances: the pool the run works on, in place of the job's own **Environment**; blank, *the job's own*. See [Create a job](./create.md#environment). |
| **Parameters** | The job's shared parameters, each with the value this schedule runs with — a list of choices for a parameter that offers one. A value left as the job's (or its preset's) follows it; several values are separated by commas, or `all` takes every value. |
| **Schedule (cron)** | When it runs, said in words — see [below](#editor). |
| **Timezone** | The time zone the schedule is evaluated in; blank, the job's. |
| **Active** | Unticked, the schedule is kept and does not run. |

**Save** is refused while something is missing, and the footer says what: *Pick a job.*, *Give this schedule a name.*, *The job already has a schedule with this name.*, *Say when it runs.*, *Give a value to … (required), or switch the schedule off.* **Remove the schedule**, on a schedule that exists, deletes it: the job stays, run by hand when it has no other.

#### A required parameter left empty \{#required\}

A job's parameter marked required must have a value when a schedule starts the job. An **Active** schedule whose run would leave it empty — the job's value, the step's own, the preset's and the schedule's own, each over the one before, all blank — is refused: the dialog names the parameter by its label (*Give a value to Application (required), or switch the schedule off.*). The same check runs when the job is saved, and when **Resume its schedules** switches a job's schedules back on: the server refuses and names the schedule and the parameter. A schedule switched off is saved as it is, whatever it leaves empty; a `jobs.toml` holding such a schedule still loads.

Opened from the Schedule page or the Jobs page, **Save** writes `jobs.toml` and reloads the scheduler at once. Opened from the job editor, the button reads **Apply**: the schedule goes into the job being edited, saved with it by the editor's **Save**.

### When it runs \{#editor\}

The **Schedule (cron)** field says the schedule in words: first how often, then only the fields that choice needs. The dialog saves the matching cron expression. A new schedule opens with nothing chosen, and the field says *Say when it runs.* until a choice is made: a schedule always says when the job runs — a job run only by hand is a job without a schedule.

| How often | Then | Saved as |
|---|---|---|
| *Every few minutes* | Every **N** `minutes` (1 to 59). | `*/15 * * * *` |
| *Every hour, or every few hours* | Every **N** `hour(s), at` **M** `minutes past the hour`. | `0 */2 * * *` |
| *On chosen days, at a set time* | `at` a time, then the days of the week as buttons, Monday to Sunday — *No day picked: every day.* | `0 2 * * *` |
| *Once a month* | `on day` **N** `at` a time. | `0 7 1 * *` |
| *Something else (typed)* | The cron expression itself — lists of hours, ranges, months: see [above](#cron). | as typed |

A schedule saved earlier opens on the choice that says it (`30 2 * * *` opens as *On chosen days, at a set time*, 02:30, no day picked); one that no choice says opens as *Something else (typed)*. Under the fields, the schedule is said back in words — *every day at 02:00*, *every 15 minutes* — and **Next runs** lists the next five runs in the schedule's timezone, dated in the user's language; it is recomputed shortly after each change, and an invalid expression is reported there.

**Timezone** is picked in the list of time zones (`Europe/Paris`, `America/New_York`). The schedule is evaluated in that timezone, daylight saving time included: `0 2 * * *` in `Europe/Paris` runs at 02:00 Paris time all year round.

### What a scheduled run takes \{#run-values\}

A run started by a schedule takes, in this order, each one over the previous:

1. the job's shared parameters;
2. the values of the schedule's preset, with its step values, the steps it runs or skips and its log level;
3. the schedule's own parameter values.

It works on the schedule's **Environment**, else the job's, else on each connector's main database. The run history records which schedule started it (`schedule:<name>`) and the environment it was for — see [Run history](../runs/history.md#detail). Two schedules of a job never run at the same time: a schedule that comes while the job is still running is dropped, and recorded as missed.

---

## The Schedule view \{#schedule-view\}

**Operations → Schedule**, in the Nomaflow menu, shows what runs when, day by day.

<svg viewBox="0 0 1320 420" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nfsc-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nfsc-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nfsc-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nfsc-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="370" rx="14" fill="url(#nfsc-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#4a9eff" fontSize="13" fontFamily="system-ui, sans-serif">▦</text>
  <text x="262" y="44" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Schedule</text>
  <text x="262" y="60" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">What runs when, day by day</text>
  <line x1="220" y1="74" x2="1100" y2="74" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="88" width="120" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="105" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">2</text>
  <text x="266" y="105" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">in the next 24 h</text>
  <rect x="368" y="88" width="120" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="378" y="105" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">4</text>
  <text x="394" y="105" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">active schedules</text>
  <rect x="496" y="88" width="100" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="506" y="105" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">1</text>
  <text x="522" y="105" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">switched off</text>
  <rect x="604" y="88" width="100" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="614" y="105" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">12</text>
  <text x="630" y="105" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">by hand only</text>
  <rect x="1014" y="90" width="66" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1047.0" y="104.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">↻ Reload</text>
  <rect x="895" y="90" width="111" height="22" rx="5" fill="url(#nfsc-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="950.5" y="104.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Schedule a job</text>
  <text x="240" y="134" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">UPCOMING (3)</text>
  <rect x="240" y="144" width="840" height="20" rx="4" fill="rgba(255,255,255,0.04)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="158" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Today</text>
  <rect x="240" y="164" width="840" height="34" fill="#0d1220" stroke="#1f2937" strokeWidth="0.6"/>
  <text x="252" y="185" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="ui-monospace, monospace">14:00</text>
  <text x="330" y="185" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Platform snapshot</text>
  <rect x="434.962" y="173" width="94" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="481.962" y="184.2" fill="#4a9eff" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Platform snapshot</text>
  <text x="538.962" y="185" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">✎</text>
  <text x="670" y="179" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">every hour at :00</text>
  <text x="670" y="191" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">0 · · · ·</text>
  <text x="870" y="185" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">in 1 h</text>
  <rect x="980" y="173" width="58" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="1009.0" y="184.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Succeeded</text>
  <rect x="240" y="202" width="840" height="20" rx="4" fill="rgba(255,255,255,0.04)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="216" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Tomorrow</text>
  <rect x="240" y="222" width="840" height="34" fill="#0d1220" stroke="#1f2937" strokeWidth="0.6"/>
  <text x="252" y="243" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="ui-monospace, monospace">02:00</text>
  <text x="330" y="243" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Collect everything</text>
  <rect x="440.548" y="231" width="98" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="489.548" y="242.2" fill="#4a9eff" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Production nightly</text>
  <text x="548.548" y="243" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">✎</text>
  <text x="670" y="237" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">every day at 02:00</text>
  <text x="670" y="249" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">0 2 · · ·</text>
  <text x="870" y="243" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">in 13 h</text>
  <rect x="980" y="231" width="58" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="1009.0" y="242.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Succeeded</text>
  <rect x="240" y="256" width="840" height="34" fill="#0d1220" stroke="#1f2937" strokeWidth="0.6"/>
  <text x="252" y="277" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="ui-monospace, monospace">04:00</text>
  <text x="330" y="277" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Collect everything</text>
  <rect x="440.548" y="265" width="67" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="474.048" y="276.2" fill="#4a9eff" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Test weekly</text>
  <text x="517.548" y="277" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">✎</text>
  <text x="670" y="271" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">every Sunday at 04:00</text>
  <text x="670" y="283" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">0 4 · · sun</text>
  <text x="870" y="277" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">in 15 h</text>
  <rect x="980" y="265" width="44" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="1002.0" y="276.2" fill="#f87171" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Failed</text>
  <text x="240" y="306" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">SCHEDULED BUT SWITCHED OFF (1)</text>
  <rect x="240" y="316" width="840" height="34" fill="#0d1220" stroke="#1f2937" strokeWidth="0.6"/>
  <text x="252" y="337" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="ui-monospace, monospace">—</text>
  <text x="330" y="337" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Licence audit report</text>
  <rect x="451.72" y="325" width="107" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="505.22" y="336.2" fill="#4a9eff" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Licence audit report</text>
  <text x="568.72" y="337" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">✎</text>
  <text x="670" y="331" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">on day 1 of each month at 06:00</text>
  <text x="670" y="343" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">0 6 1 · ·</text>
  <rect x="870" y="325" width="53" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="896.5" y="336.2" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">disabled</text>
  <text x="990" y="337" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">—</text>
  <text x="244" y="370" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">›</text>
  <text x="256" y="370" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">RUN BY HAND ONLY (12)</text>
  <rect x="20" y="88" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="103" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">At a glance</text>
  <text x="30" y="116" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">next 24 h, active, off, by hand</text>
  <line x1="200" y1="105.0" x2="240" y2="101" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfsc-arrow)"/>
  <rect x="20" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Job name, schedule name</text>
  <text x="30" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a click opens that schedule</text>
  <line x1="200" y1="217.0" x2="330" y2="239" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfsc-arrow)"/>
  <rect x="1120" y="350" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="365" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Switched off</text>
  <text x="1130" y="378" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Active unticked</text>
  <line x1="1120" y1="367.0" x2="940" y2="333" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfsc-arrow)"/>
  <rect x="20" y="356" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="371" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">By hand only</text>
  <text x="30" y="384" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a job opens Schedule a job</text>
  <line x1="200" y1="373.0" x2="244" y2="366" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfsc-arrow)"/>
  <rect x="1120" y="130" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="145" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Schedule a job</text>
  <text x="1130" y="158" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">pick the job, then when</text>
  <line x1="1120" y1="147.0" x2="950.5" y2="112" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfsc-arrow)"/>
  <rect x="1120" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">✎ Open the job</text>
  <text x="1130" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">its editor, in a tab</text>
  <line x1="1120" y1="217.0" x2="552.548" y2="239" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfsc-arrow)"/>
  <rect x="1120" y="280" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="295" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">In words</text>
  <text x="1130" y="308" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the cron under it</text>
  <line x1="1120" y1="297.0" x2="740" y2="279" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfsc-arrow)"/>
</svg>

| Part | Content |
|---|---|
| Counters | The runs due in the next 24 hours, the active schedules, the schedules switched off, the jobs run by hand only. |
| Notice | *The scheduler is not running on this server: the active schedules have no next run here.* — shown when active schedules exist and none has a next run. |
| **Schedule a job** | Opens [Schedule a job](#schedule-a-job), the job to pick first. |
| **Upcoming** | Each active schedule at its next run, grouped by day: *Today*, *Tomorrow*, then the date. Each line shows the time, the job's name with the schedule's name beside it, the schedule in words (*every day at 03:00*, *every Monday at 07:00*) with the cron under it, when it comes, and the state of the last run. |
| **Active, no next run** | The active schedules that have no next run — the scheduler is not running on this server. They stay active: they run again as soon as the scheduler does. |
| **Scheduled but switched off** | The schedules that are not active, tagged *disabled*. |
| **Run by hand only** | The jobs without any schedule, folded. |

The lists other than *Upcoming* are ordered by the job's name, then the schedule's.

A click on a line opens that schedule in [Schedule a job](#schedule-a-job); a click on a job of *Run by hand only* opens the dialog on a new schedule of that job. The pencil beside the schedule's name opens the job editor (*Open the job*).

Schedules the page cannot put into words — lists of hours, several months — show their cron only.

---

## Presets and schedules \{#presets\}

A **preset** is a set of values and steps — shared parameters, step arguments, steps run or skipped, log level —, created from the **Run with parameters** window with **Save as preset…** and changed in the job editor ([Create a job](./create.md#presets)). It is picked by its name: by hand in **Run with parameters**, from a [menu entry](./run-from-menu.md#preset), or by a schedule in **Run it with**.

One job thus runs on several schedules with different inputs — a nightly full load and an hourly incremental of the same ETL, the collection of the production every night and of the test every Sunday — without a copy of the job. A schedule that names a preset the job does not have runs with the job's own values, and the job editor refuses to save it: *runs with a preset the job does not have*. Deleting a preset in the job editor deletes the schedules that run with it — see [Presets](./create.md#presets).

A job's schedule written in an older `jobs.toml` — on the job itself, or on a preset — is read as a schedule: the job's own as a schedule named after the job (switched off when the job was), a preset's as a schedule of the same name that runs with that preset.

---

## Missed schedules \{#missed\}

A run can fail to happen: the server was stopped at that time, or the previous run of the same job was still in progress. Nomaflow checks each active schedule for such gaps and records each one as a run in state **MISSED**, with the expected time, in the run history and as the job's last run. A rule on the `missed` event can warn someone — see [Notifications](../notifications.md).

The **Missed schedules** panel of the Jobs page (next to the retention panel) shows the policy and the last check, and **Check now** runs a check at once.

| Setting | Default | Meaning |
|---|---|---|
| **Check** | on | Switches the check on or off. |
| **Grace (min)** | 10 | A run started within this delay after the expected time — a scheduled one, or a manual one — counts for it. |
| **Check interval (min)** | 5 | How often the check runs. |
| **Look back (hours)** | 24 | How far back a check looks, at most. A job that never ran is checked from the scheduler's start only. |

The policy is saved in `jobs.toml` under `[meta.missed]`. A missed time is recorded once: a restart does not report it again.

A job *Awaiting approval* — its steps that reach the server not yet approved by a superuser, see [Create a job](./create.md#approval) — does not run on its schedule: each fire is recorded as a run in state **CANCELED** that says why (*not run (the schedule …)*), and neither a missed nor a late alert is raised for it. The Schedule view shows the tag beside the job.

---

## Pausing a schedule \{#pause\}

| Option | Effect |
|---|---|
| **Active** unticked in [Schedule a job](#schedule-a-job) | That schedule stops; the job's other schedules keep running. |
| **Pause its schedules** on a dashboard's jobs card | Every schedule of the job stops at once, without a reload; **Resume its schedules** switches them all on again — refused while one of them leaves a [required parameter](#required) empty. **Run** still works. |
| **Remove the schedule** | The schedule is deleted. |

A job whose schedules are all switched off shows its schedule struck through on the Jobs page, and its schedules under *Scheduled but switched off* on the Schedule page.

---

## Upgrades and packages \{#upgrade\}

When a job runs belongs to the installation. An upgrade of the applications refreshes a shipped job's steps but keeps its schedules as the installation set them. The schedules the applications ship are switched off, but for a few housekeeping ones — see [Bundled jobs](../bundled-jobs.md#shipped). A [deployment package](../../framework/build/packages.md) keeps the target's schedules for a job it already has, and brings a new job with its schedules switched off, so that it does not start running before someone looks at it.

---

## Tips \{#tips\}

- Spread heavy jobs over the night (02:00, 02:30, 03:00) rather than starting them all at midnight.
- Prefer `15 * * * *` to `0 * * * *` for hourly jobs: many other systems run on the hour.
- Use a timezone name, never a fixed offset, so that daylight saving time is followed.
- Check the **Next runs** preview after every change: it is the quickest way to catch a wrong day.
