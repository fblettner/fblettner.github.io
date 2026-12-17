---
title: The Jobs page
description: "The Nomaflow Jobs page: search and filters, the jobs grouped by application then by category with the main jobs first, each job by its name, when it runs and its schedules, Schedule a job, Run now and Run with parameters (presets, parameters, several values, steps, file uploads, log level), Cancel, Clone, Delete and Export."
keywords: [Nomaflow, jobs, catalogue, job name, job category, schedules, schedule a job, run now, run with parameters, presets, cancel, clone, delete, export, retention, missed schedules, Liberty Next]
---

# The Jobs page

The **Jobs** page lists every job of `jobs.toml`, one line per job, grouped by application and, inside each application, by category — each job by its name, with its last run, when it runs and its actions. Open it from **Operations → Jobs** in the Nomaflow menu. Superusers see it, and the roles granted *Follow the jobs* (`nomaflow:view`) — see [Administration](../administration.md#permissions).

---

## At a glance

<svg viewBox="0 0 1320 452" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nfjl-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nfjl-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nfjl-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nfjl-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="408" rx="14" fill="url(#nfjl-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#4a9eff" fontSize="13" fontFamily="system-ui, sans-serif">⛓</text>
  <text x="262" y="44" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Jobs</text>
  <text x="262" y="60" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">nomaflow — scheduled ETL + task jobs</text>
  <line x1="220" y1="74" x2="1100" y2="74" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="88" width="72" height="22" rx="5" fill="url(#nfjl-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="276.0" y="102.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">+ New job</text>
  <rect x="320" y="88" width="78" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="359.0" y="102.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">▦ Schedule</text>
  <rect x="406" y="88" width="66" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="439.0" y="102.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">↻ Reload</text>
  <rect x="240" y="120" width="290" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="134.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">Search jobs (name, id, description, tag)…</text>
  <rect x="538" y="120" width="160" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="548" y="134.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">All applications ▾</text>
  <rect x="706" y="120" width="110" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="716" y="134.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Any status ▾</text>
  <rect x="824" y="120" width="120" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="834" y="134.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Any tag ▾</text>
  <text x="1080" y="135" fill="#64748b" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">24 of 24 jobs</text>
  <rect x="240" y="156" width="840" height="26" rx="6" fill="rgba(255,255,255,0.04)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="173" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">⌄</text>
  <text x="268" y="173" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">☆</text>
  <text x="284" y="173" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Main jobs</text>
  <text x="344.4" y="173" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">3</text>
  <rect x="240" y="182" width="840" height="20" fill="rgba(255,255,255,0.015)" stroke="#1f2937" strokeWidth="0.6"/>
  <text x="260" y="196" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">⌄</text>
  <text x="274" y="196" fill="#cbd5e1" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Daily work</text>
  <text x="338.44800000000004" y="196" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">1</text>
  <rect x="240" y="202" width="840" height="34" fill="#0d1220" stroke="#1f2937" strokeWidth="0.6"/>
  <text x="260" y="217" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Collect everything</text>
  <text x="260" y="229" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">nomasx1-collect-all</text>
  <text x="450" y="223" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Collect everything nomasx1 needs for one…</text>
  <rect x="698" y="211" width="58" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="727.0" y="222.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Succeeded</text>
  <text x="780" y="219" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">⏱ 2 schedules</text>
  <text x="792" y="231" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">next in 9 h</text>
  <text x="950" y="223" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">▶</text>
  <text x="974" y="223" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">▦</text>
  <text x="998" y="223" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">✎</text>
  <text x="1022" y="223" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⧉</text>
  <text x="1046" y="223" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⇩</text>
  <text x="1070" y="223" fill="#f87171" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">✕</text>
  <rect x="240" y="236" width="840" height="20" fill="rgba(255,255,255,0.015)" stroke="#1f2937" strokeWidth="0.6"/>
  <text x="260" y="250" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">⌄</text>
  <text x="274" y="250" fill="#cbd5e1" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Reports</text>
  <text x="321.5136" y="250" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">2</text>
  <rect x="240" y="256" width="840" height="34" fill="#0d1220" stroke="#1f2937" strokeWidth="0.6"/>
  <text x="260" y="271" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Licence audit report</text>
  <text x="260" y="283" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">nomasx1-report-licences</text>
  <text x="450" y="277" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Monthly licence audit report (PDF…</text>
  <text x="710" y="277" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">—</text>
  <text x="780" y="273" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">⏱ on day 1 of each month at 06:00</text>
  <text x="792" y="285" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">next in 3 d</text>
  <text x="950" y="277" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">▶</text>
  <text x="974" y="277" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">▦</text>
  <text x="998" y="277" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">✎</text>
  <text x="1022" y="277" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⧉</text>
  <text x="1046" y="277" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⇩</text>
  <text x="1070" y="277" fill="#f87171" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">✕</text>
  <rect x="240" y="290" width="840" height="34" fill="#0d1220" stroke="#1f2937" strokeWidth="0.6"/>
  <text x="260" y="305" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Security &amp; SoD report</text>
  <text x="260" y="317" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">nomasx1-report-security-sox</text>
  <text x="450" y="311" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Monthly security &amp; segregation-of-duties…</text>
  <text x="710" y="311" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">—</text>
  <text x="780" y="311" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">⏱ on day 1 of each month at 06:00</text>
  <line x1="792" y1="308" x2="937.08" y2="308" stroke="#64748b" strokeWidth="0.8"/>
  <text x="950" y="311" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">▶</text>
  <text x="974" y="311" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">▦</text>
  <text x="998" y="311" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">✎</text>
  <text x="1022" y="311" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⧉</text>
  <text x="1046" y="311" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⇩</text>
  <text x="1070" y="311" fill="#f87171" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">✕</text>
  <rect x="240" y="332" width="840" height="26" rx="6" fill="rgba(255,255,255,0.04)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="349" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">›</text>
  <text x="268" y="349" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">nomajde</text>
  <text x="317.2" y="349" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">15</text>
  <rect x="240" y="366" width="840" height="26" rx="6" fill="rgba(255,255,255,0.04)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="383" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">⌄</text>
  <text x="268" y="383" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Framework</text>
  <text x="328.4" y="383" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">3</text>
  <rect x="240" y="392" width="840" height="20" fill="rgba(255,255,255,0.015)" stroke="#1f2937" strokeWidth="0.6"/>
  <text x="260" y="406" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">›</text>
  <text x="274" y="406" fill="#cbd5e1" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Installation and maintenance</text>
  <text x="440.0544" y="406" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">3</text>
  <rect x="20" y="156" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="171" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Main jobs first</text>
  <text x="30" y="184" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">then one group per application</text>
  <line x1="200" y1="173.0" x2="240" y2="169" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfjl-arrow)"/>
  <rect x="20" y="214" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="229" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A category</text>
  <text x="30" y="242" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Daily work, Reports…</text>
  <line x1="200" y1="231.0" x2="274" y2="192" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfjl-arrow)"/>
  <rect x="20" y="276" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="291" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Name, id under it</text>
  <text x="30" y="304" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a click opens the editor</text>
  <line x1="200" y1="293.0" x2="260" y2="219" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfjl-arrow)"/>
  <rect x="20" y="385" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="400" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Opens closed</text>
  <text x="30" y="413" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">installation, demonstration</text>
  <line x1="200" y1="402.0" x2="274" y2="402" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfjl-arrow)"/>
  <rect x="1120" y="24" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="39" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Schedule</text>
  <text x="1130" y="52" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the day-by-day view</text>
  <line x1="1120" y1="41.0" x2="360" y2="88" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfjl-arrow)"/>
  <rect x="1120" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">When it runs</text>
  <text x="1130" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a click opens its schedules</text>
  <line x1="1120" y1="177.0" x2="860" y2="219" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfjl-arrow)"/>
  <rect x="1120" y="222" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="237" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Schedule a job</text>
  <text x="1130" y="250" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a new schedule, the job picked</text>
  <line x1="1120" y1="239.0" x2="974" y2="213" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfjl-arrow)"/>
  <rect x="1120" y="347" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="362" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Struck through</text>
  <text x="1130" y="375" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">no schedule active</text>
  <line x1="1120" y1="364.0" x2="880" y2="311" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfjl-arrow)"/>
</svg>

---

## Search and filters \{#toolbar\}

| Element | Use |
|---|---|
| **Search** | Finds a job by its id, its name, its description or a tag. |
| **All applications**, **Any status**, **Any tag** | Narrow the list. Status: *Scheduled (a schedule is active)*, *Run by hand only*, *Running now*, *Last run failed*, *Awaiting approval*. |
| **Clear** | Resets the search and the filters. |
| *N of M jobs* | How many jobs the filters leave. |
| **New job** | Opens the job editor — see [Create a job](./create.md). |
| **Schedule** | Opens the day-by-day view of the schedules, where a job is scheduled too — see [Schedules](./schedules.md#schedule-view). |
| **Reload** | Reads the list again. |

The search and the filters are kept in the browser from one visit to the next. Two folded panels hold the policies shared by every job: **Run history retention** ([Administration](../administration.md#retention)) and **Missed schedules** ([Schedules](./schedules.md#missed)).

---

## Groups and categories \{#groups\}

- **Main jobs** comes first: the jobs tagged `main`, the ones operators run most — the collection of an application, a nightly sync.
- Then one group per **application**, in alphabetical order: a job belongs to the first application its **Applications** field names — see [Create a job](./create.md#sections) —; a job that names none, to the application its tags or its id name (`nomasx1-collect-all` → Nomasx-1); the others go to **Framework**, last.

Inside each group, the jobs are listed under their **category**, in this order:

| Category | For |
|---|---|
| **Daily work** | What the users of the application start or schedule every day — a collection, a re-merge. |
| **Data loads** | Loading files or copying tables. |
| **Analyses** | Long readings that prepare a page — an upgrade analysis, a comparison. |
| **Reports** | Documents rendered and sent. |
| **Monitoring** | Checks and readings of a platform, usually on a short schedule. |
| **Tools** | Jobs run now and then, by hand, with parameters. |
| **Installation and maintenance** | What an installation or an upgrade runs once, and the housekeeping. |
| **Demonstration** | What only a demonstration platform needs. |

A category of the installation's own comes after these, by name; a job without a category is listed last, under **Other**. Inside a category, the jobs are sorted by name. The category is set in the job editor — see [Create a job](./create.md#sections).

A click on a group's title or on a category folds or unfolds it. **Installation and maintenance** and **Demonstration** open closed; a search or a filter shows what it finds, whatever is closed.

---

## A job line \{#card\}

| Element | Meaning |
|---|---|
| Name, id | The job's name in the reader's language, its id under it — a job without a name shows its id only. A click opens the job editor. *Awaiting approval* follows the name when the job's steps that reach the server wait for a superuser — see [Create a job](./create.md#approval). |
| Description | The job's description, cut to the width of the line. |
| Last run | The state of the last run; a click opens its detail. |
| When it runs | *Run by hand only*, the job's one schedule in words (*every day at 02:30*), or *N schedules*; with the next run (*next in 9 h*) when one is active. Struck through when the job has schedules but none is active. A click opens [Schedule a job](./schedules.md#schedule-a-job) on the job's schedules. |

The icons at the end of the line:

| Icon | Effect |
|---|---|
| **Run now** | Runs the job. When there is something to choose — parameters, step arguments, several steps, a `file_load` step, the environments of an installation that has several — it opens **Run with parameters** first. While the job runs, it becomes **Cancel**. Disabled while the job awaits approval. |
| **Approve** (shield) | For a superuser, on a job awaiting approval: lists the steps to approve, then approves them — see [Create a job](./create.md#approval). |
| **Schedule a job** | Opens [Schedule a job](./schedules.md#schedule-a-job) on a new schedule, the job already picked. |
| **Edit** | Opens the job editor. |
| **Clone** | Asks for a new id, creates the copy and opens it in the editor. The copy has no schedule: it does not run alongside the original until it is given one of its own. |
| **Export** | Downloads a ZIP with the job's `jobs.toml` entry and a `MANIFEST.md`. The connectors and queries it uses are not included. |
| **Delete** | Removes the job from `jobs.toml` after confirmation — its schedules with it. Its run history is kept. |

**Run now** shows for whoever may run the job; **Schedule a job**, **Edit**, **Clone** and **Delete** for the roles that may create and edit jobs; **Approve** for superusers; **Export** for a developer (`liberty:develop`) or a superuser — see [Administration](../administration.md#permissions).

---

## Run with parameters \{#run-with-parameters\}

The window applies to this run only — `jobs.toml` is not changed.

| Part | Content |
|---|---|
| **Preset** | Pick a saved preset and **Apply** it: the window first goes back to the job's saved values, then applies the preset — as the scheduler does. *(pick a preset…)* returns to the saved values. **Save as preset…** saves the window's current state under a name, in `jobs.toml`. |
| **Environment** | Shown when a connector runs on several databases or servers, or when the job has an environment: the environment of this run, in place of the job's. Left empty: *the job's own*, followed by its pool, or *the page's, else the main database* for a job without one. Someone who may only run the job (`job:<id>`) cannot change it. See [Create a job](./create.md#environment). |
| **Shared params (apply to every step)** | The job's shared parameters, editable for this run. A parameter offered to users shows as a dropdown — its choices may come from a query, such as the applications of Nomasx-1 —, or as checkboxes headed by **All** when several values are allowed. |
| **Steps** | One line per step with a checkbox to skip it (**All** / **None**); **Edit parameters** opens a step's arguments. A `file_load` step gets a file picker — see [Steps](../steps.md#file-load). |
| **Log level** | *WARNING — warnings + errors only*, *INFO — row counts + progress markers*, *DEBUG — full SQL of every query*. |
| **Run** | Uploads the chosen files, then starts the run. |

**Several values, several runs.** A job built to run *per value* — per application, per company — runs once for each value ticked, one run after the other, each with a single value; a failed value does not stop the next ones. **All** takes every value offered. In [Job Runs](../runs/history.md), each run shows the value it ran for.

Who may only run the job (`job:<id>`) sets the parameters it declares for the user and the files its steps take; changing a step's arguments, the steps that run or the log level is refused (403) — that is for who edits jobs.

Typical uses: rerun only the step that failed, load one month again, run with `DEBUG` to see the SQL, run a preset by hand, collect three applications in one go.

---

## Cancel \{#cancel\}

**Cancel** asks the run to stop. SQL, HTTP, file-load and `async` Python steps stop at once; the run ends **CANCELED**. A synchronous Python function cannot be interrupted: the run is marked cancelled and the function finishes on its own — see [Troubleshoot](../runs/troubleshoot.md#cancellation-doesnt-stop-my-step).
