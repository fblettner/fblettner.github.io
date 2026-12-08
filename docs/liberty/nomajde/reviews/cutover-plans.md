---
title: Cutover plans
description: "Reviews → Cutover plans in Nomajde: the go-live of a JD Edwards EnterpriseOne Tools upgrade, an application upgrade or an implementation project, task by task — three templates ready to use, planned, rehearsed on a lower environment and run live — the project's people and who is told, the Excel runbook followed by the teams and imported back, a plan moved between installations, and the Sample cutover plans job."
keywords: [Nomajde, JD Edwards, JDE E1, cutover plan, go-live, Tools upgrade, application upgrade, implementation project, data migration, cut-off, rehearsal, go / no-go, hypercare, runbook, Excel runbook, resources, referent, contributors, export plan]
---

# Cutover plans

**Reviews → Cutover plans** prepares and follows the go-live of a JD Edwards EnterpriseOne change: a **Tools upgrade**, an **application upgrade** or an **implementation project**. Nomajde ships one template for each: a plan made from it starts with every phase, section and task such a go-live usually needs — in English and in French, with a team and a duration per task —, then is adapted to the project, rehearsed on a lower environment and run live on the night of the go-live.

The page is the framework's cutover plans: how a plan, its views and its runs work is described in [Cutover plans](../../framework/cutover/overview.md). This page covers what Nomajde adds — the three templates, who may open the page, and the sample plans.

---

## At a glance

<svg viewBox="0 0 1200 398" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="njco-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="njco-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="njco-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="njco-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="362" rx="14" fill="url(#njco-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="44" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">New cutover plan</text>
  <line x1="230" y1="56" x2="970" y2="56" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240.0" y="70" width="233.3" height="212" rx="9" fill="rgba(168,85,247,0.12)" stroke="#c084fc" strokeWidth="1.1"/>
  <text x="252.0" y="90" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Tools upgrade</text>
  <text x="252.0" y="106" fill="#94a3b8" fontSize="8.2" fontFamily="system-ui, sans-serif">A new Tools release on the servers: services</text>
  <text x="252.0" y="117" fill="#94a3b8" fontSize="8.2" fontFamily="system-ui, sans-serif">stopped, system tables and agents updated,</text>
  <text x="252.0" y="128" fill="#94a3b8" fontSize="8.2" fontFamily="system-ui, sans-serif">packages rebuilt, tested.</text>
  <text x="254.0" y="143" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">• Project</text>
  <text x="254.0" y="154" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">• Install in the lower environments</text>
  <text x="254.0" y="165" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">• Developments the new Tools change</text>
  <text x="254.0" y="176" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">• Tests and rehearsal</text>
  <text x="254.0" y="187" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">• Freeze</text>
  <text x="254.0" y="198" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">• Servers</text>
  <rect x="252.0" y="256" width="51" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="277.5" y="267.2" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">5 phases</text>
  <rect x="308.0" y="256" width="51" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="333.5" y="267.2" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">44 tasks</text>
  <rect x="364.0" y="256" width="85" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="406.5" y="267.2" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">window ≈ 10 h 30</text>
  <rect x="483.3" y="70" width="233.3" height="212" rx="9" fill="#0a0e1a" stroke="#334155" strokeWidth="1.1"/>
  <text x="495.33333333333337" y="90" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Application upgrade</text>
  <text x="495.33333333333337" y="106" fill="#94a3b8" fontSize="8.2" fontFamily="system-ui, sans-serif">A new release of the applications: custom</text>
  <text x="495.33333333333337" y="117" fill="#94a3b8" fontSize="8.2" fontFamily="system-ui, sans-serif">objects retrofitted and promoted, data</text>
  <text x="495.33333333333337" y="128" fill="#94a3b8" fontSize="8.2" fontFamily="system-ui, sans-serif">converted, security merged, users accept.</text>
  <text x="497.33333333333337" y="143" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">• Project and organisation</text>
  <text x="497.33333333333337" y="154" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">• New infrastructure (when the platform changes)</text>
  <text x="497.33333333333337" y="165" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">• Software and Tools</text>
  <text x="497.33333333333337" y="176" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">• Path code, retrofit and full package</text>
  <text x="497.33333333333337" y="187" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">• Configuration staged in advance</text>
  <text x="497.33333333333337" y="198" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">• Rehearsal</text>
  <rect x="495.33333333333337" y="256" width="51" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="520.8333333333334" y="267.2" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">6 phases</text>
  <rect x="551.3333333333334" y="256" width="51" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="576.8333333333334" y="267.2" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">77 tasks</text>
  <rect x="607.3333333333334" y="256" width="85" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="649.8333333333334" y="267.2" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">window ≈ 26 h 35</text>
  <rect x="726.7" y="70" width="233.3" height="212" rx="9" fill="#0a0e1a" stroke="#334155" strokeWidth="1.1"/>
  <text x="738.6666666666667" y="90" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Implementation project</text>
  <text x="738.6666666666667" y="106" fill="#94a3b8" fontSize="8.2" fontFamily="system-ui, sans-serif">A company, a country or modules going live:</text>
  <text x="738.6666666666667" y="117" fill="#94a3b8" fontSize="8.2" fontFamily="system-ui, sans-serif">data migrated at a cut-off and reconciled,</text>
  <text x="738.6666666666667" y="128" fill="#94a3b8" fontSize="8.2" fontFamily="system-ui, sans-serif">interfaces switched, users opened.</text>
  <text x="740.6666666666667" y="143" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">• Project and cut-off</text>
  <text x="740.6666666666667" y="154" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">• Configuration and set-up</text>
  <text x="740.6666666666667" y="165" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">• Security and users</text>
  <text x="740.6666666666667" y="176" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">• Interfaces</text>
  <text x="740.6666666666667" y="187" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">• Master data migration</text>
  <rect x="738.6666666666667" y="256" width="51" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="764.1666666666667" y="267.2" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">3 phases</text>
  <rect x="794.6666666666667" y="256" width="55" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="822.1666666666667" y="267.2" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">119 tasks</text>
  <rect x="854.6666666666667" y="256" width="68" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="888.6666666666667" y="267.2" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">window ≈ 2 d</text>
  <text x="240" y="296" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">NAME</text>
  <rect x="240" y="302" width="260" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="316.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Tools upgrade 9.2.9 — production</text>
  <text x="520" y="296" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">GO-LIVE STARTS (T0)</text>
  <rect x="520" y="302" width="200" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="530" y="316.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">2026-12-12 21:00</text>
  <text x="740" y="296" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">MUST END BY</text>
  <rect x="740" y="302" width="220" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="750" y="316.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">2026-12-13 11:00</text>
  <line x1="230" y1="338" x2="970" y2="338" stroke="#1f2937" strokeWidth="1"/>
  <rect x="818" y="348" width="142" height="22" rx="5" fill="url(#njco-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="889.0" y="362.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Create from the template</text>
  <rect x="735" y="348" width="77" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="773.5" y="362.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Start empty</text>
  <rect x="677" y="348" width="52" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="703.0" y="362.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Cancel</text>
  <rect x="20" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A template per kind</text>
  <text x="30" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">its phases, tasks, window</text>
  <line x1="200" y1="97.0" x2="240" y2="100" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#njco-arrow)"/>
  <rect x="20" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">First sections</text>
  <text x="30" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the first six, as examples</text>
  <line x1="200" y1="217.0" x2="250" y2="200" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#njco-arrow)"/>
  <rect x="20" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Name, T0, end</text>
  <text x="30" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the name is required</text>
  <line x1="200" y1="317.0" x2="240" y2="312" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#njco-arrow)"/>
  <rect x="1000" y="120" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Window length</text>
  <text x="1010" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the window tasks chained</text>
  <line x1="1000" y1="137.0" x2="910" y2="255" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#njco-arrow)"/>
  <rect x="1000" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Start empty</text>
  <text x="1010" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">three phases, no task</text>
  <line x1="1000" y1="317.0" x2="773.5" y2="348" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#njco-arrow)"/>
  <rect x="1000" y="360" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="375" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Create</text>
  <text x="1010" y="388" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the plan opens</text>
  <line x1="1000" y1="377.0" x2="889.0" y2="370" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#njco-arrow)"/>
</svg>

---

## The three templates \{#templates\}

**New plan** offers the three templates, in this order. Each one counts its phases, its tasks and the length of its window — the window tasks chained one after the other, as a new plan lays them out.

| Template | For | Phases | Tasks | Window |
|---|---|---|---|---|
| **Tools upgrade** | A new Tools release on the servers | 5 | 44 | ≈ 10 h 30 |
| **Application upgrade** | A new release of the applications | 6 | 77 | ≈ 26 h 35 |
| **Implementation project** | A company, a country or modules going live | 3 | 119 | ≈ 2 days |

### Tools upgrade \{#tools\}

*Services stopped, system tables and agents updated, packages rebuilt, tested.* No data conversion and no retrofit of the applications — but the custom objects a new Tools feature affects have their tasks.

- **Preparation** (19 tasks): the project four weeks before (window, decision makers, the release's prerequisites, communication); the installation in the lower environments three weeks before — Server Manager console and agents, deployment server, then development, test, pristine and pre-production —; the developments the new Tools change two weeks before; the tests and rehearsal one week before, ending with the Change Advisory Board and the go / no-go for production.
- **Freeze and shutdown** (7): banner to the users, end of the batch chain, scheduled jobs and interfaces suspended, nobody signed in, servers stopped, backups and snapshot for the rollback.
- **Tools upgrade** (9): system tables, the release on the enterprise, web, AIS and BSSV servers, the INI changes, then the full package built, deployed and the servers started.
- **Validation** (5): technical smoke test, the test cases replayed through AIS, the key users' test, the interfaces restarted, and the go / no-go to open to the users.
- **Opening and hypercare** (4): opening the day after, five days of watching, the former Tools release removed once stable.

### Application upgrade \{#application\}

*Custom objects retrofitted and promoted, data converted, security merged, users accept.*

- **Preparation** (38 tasks, six sections from six weeks before): project and organisation; the new infrastructure when the platform changes; software and Tools; the new path code, the specification merge, the retrofit of the custom objects — the [Prepare for upgrade](../upgrade/analysis.md) analysis lists them — and what still differs from the pristine ([Back to standard](./back-to-standard.md)), then the full package; the configuration staged in advance (web servers, AIS, business services, SSO, DNS); the rehearsal on a refreshed and neutralised pre-production, ending with the go / no-go for the weekend and the Change Advisory Board.
- **Freeze and shutdown** (8): banner, night batch chain, interfaces stopped, final backup of the databases, go / no-go to start the upgrade.
- **Data upgrade** (6): table conversions on the production data, merge of the control tables, structure changes, conversion logs read, row counts and key totals reconciled before and after.
- **Switch** (9): DNS aliases, load balancer and certificates; the services of the new platform started, SSO / LDAP, the security re-merged (a task of kind *Job*), the platform checked.
- **Validation** (6): technical and business tests, interfaces and schedulers restarted, go / no-go to open, the GO mail to the stakeholders.
- **Opening and hypercare** (10): opening and business validation the day after, a week of hypercare, the decommissioning of the former servers, the hand-over to Run and the end of the project — each closing step a go / no-go.

### Implementation project \{#implementation\}

*Data migrated at a cut-off and reconciled, interfaces switched, users opened.* The data migration is detailed **object by object**: each object is its own section, with one task per step.

- **Preparation** (67 tasks, from eight weeks before): the project and the cut-off date; the configuration (companies, chart of accounts, AAIs, UDCs, processing options, versions); the security and the users; the interfaces; the **master data migration** of six objects — address book, customer master, supplier master, item master and item branch / plant, prices and costs, fixed assets — each extracted, cleansed, loaded, checked, reconciled and signed off; the rehearsal: two mock loads, the dress rehearsal of the cut-off migration, the fallback validated, the go / no-go and the Change Advisory Board.
- **Cut-off** (44): the last transactions and the period closed in the legacy system, which turns read-only; the **open data at the cut-off** for seven objects — general ledger opening balances, open receivables, open payables, inventory on hand and its cost, open purchase orders, open sales orders, fixed assets balances —, each extracted, loaded, checked, reconciled with the legacy balances and signed off; then the opening: trial balance, interfaces switched, users enabled, first transactions, go / no-go.
- **Hypercare** (8): the first days of support and interface watching, then the first month-end closing in JD Edwards, the legacy system archived and the emergency fixes retrofitted.

A plan made from a template is its own: tasks can be added, changed, removed, given an owner and chained differently — see [Plan views](../../framework/cutover/views.md#tasks).

---

## Running a JD Edwards project with its plan \{#project\}

Beyond its template, a plan holds the project's people and the details of each task, follows the teams in Excel and moves from one installation to another. On a JD Edwards project:

- **The project's people** — the integrator's consultants, the CNC and DBA teams, the key users of each module, a hosting provider — are the plan's [resources](../../framework/cutover/views.md#resources). **Take the names from the tasks** makes them from the owners the tasks hold; a person without a Liberty account is told by e-mail when a task of theirs may start.
- **Each task's details** — **Application** (*JDE*, a third-party tool, *Excel*), **Entity** (*ALL*, or a company on an implementation project going live company by company), the **Referent** who validates it — a key user for a business check —, the **Contributors** beside the owner, and the **File** it uses (a setup workbook, a script) — let each team filter the tasks and the live board on its own part — see [What a task holds](../../framework/cutover/overview.md#task-fields).
- **The Excel runbook** goes to the teams who follow the cutover in Excel — the integrator's, a supplier's — and comes back filled: **Import the runbook** shows each change before it is applied — see [Excel runbook](../../framework/cutover/views.md#excel).
- **A plan prepared on another installation** — the integrator's, a test platform — comes to the production installation with **Export** and **Import a plan**, its tasks back to *To do* — see [Move a plan to another installation](../../framework/cutover/overview.md#transfer).

---

## The plans of each environment \{#environment\}

The plans follow the [environment picked](../overview.md#environment): the plans of production and those of a test environment are listed apart. A rehearsal is still run from the production plan — the **Environment** of the run names where it takes place (`PY920`, a pre-production) — see [Rehearsals and go-live](../../framework/cutover/runs.md#start).

---

## Sample cutover plans \{#samples\}

The job **Sample cutover plans** (`nomajde-cutover-samples`), under **Demonstration** on the Jobs page, makes one sample plan per template — *Tools upgrade — sample*, *Application upgrade — sample*, *Implementation project — sample* —, each with its go-live two weeks ahead, its past-due preparation done and a rehearsal under way, to look at the page and try it before a real project. It is not scheduled. Run again, it replaces its sample plans only; the plans of real projects are never touched. The plans are made for the environment the job runs on — see [Sample plans](../../framework/cutover/overview.md#samples).

---

## Access \{#access\}

The page is the **Cutover plans** entry of the **Reviews** folder. On a role, the entry (or the folder) in **Read** opens the plans, their views, their runs and their resources, downloads the Excel runbook and exports a plan; in **Read and change**, it also creates and changes plans, tasks and resources, imports a plan or a filled runbook, and runs them (see [The Access tab](../../framework/build/secure/roles-and-permissions.md#access)). Among the [predefined roles](../overview.md#roles), the **Cutover lead** and the **Administrator** hold it in read and change; the **Developer** and the **Platform operator** in read.

Running the *Sample cutover plans* job is granted like any other job.

---

## Tips & best practices \{#tips\}

- Start from the template closest to the project, then remove what does not apply — the *New infrastructure* section when the platform stays, for example.
- Give each window task an owner who is a Liberty user: during the go-live, they are told when their task may start. Add the people without an account as resources with their e-mail.
- Rehearse on a refreshed copy of production, then take the rehearsal's durations as the plan before the go / no-go.

---

## Related

- [Cutover plans](../../framework/cutover/overview.md) — how a plan, its window and its critical path work.
- [Rehearsals and go-live](../../framework/cutover/runs.md) — a run followed live, compared with the plan.
- [Prepare for upgrade](../upgrade/analysis.md) — what a release asks to retrofit.
- [Back to standard](./back-to-standard.md) — what still differs from the pristine.
