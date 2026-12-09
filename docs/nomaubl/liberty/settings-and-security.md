---
title: Settings and security in Liberty
description: "NomaUBL in Liberty — the Settings page (a home of areas, each setting as a form in NomaUBL's stages, lists of entries, list views, value lists, status catalogues, document types, print queue, watermarks, watched folders, promotion targets, entry forms, licence, company settings) and Setup → Users & security → Security with its Accounts (Push a Liberty user) and Roles (Copy, Create the standard roles)."
keywords: [NomaUBL, Liberty, settings, NomaUBL settings, list views, value lists, status catalogue, document types, BI Publisher print queue, watermarks, watched folders, promotion targets, entry forms, licence, users, accounts, roles, JD Edwards, SAP, NetSuite, custom ERP]
---

# Settings and security in Liberty

**Setup → Administration → Settings** shows every NomaUBL setting, grouped as NomaUBL's own [Settings](../configuration/settings-overview.md) page groups them, and changes them where NomaUBL keeps them. **Setup → Users & security → Security** manages NomaUBL's accounts and roles. NomaUBL's pages describe what each setting does; this page describes how Liberty draws and edits them.

Each form is drawn from NomaUBL's **settings reference** — the description NomaUBL generates from its own editors —, so a setting NomaUBL adds or changes arrives with its next release, labelled, grouped and conditioned as NomaUBL's editor shows it.

---

## At a glance

<svg viewBox="0 0 1200 394" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nlset-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nlset-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nlset-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nlset-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="344" rx="14" fill="url(#nlset-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Settings</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">NomaUBL's settings, grouped as in NomaUBL.</text>
  <rect x="240" y="82" width="260" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="96.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">Find a setting or a field…</text>
  <rect x="910" y="82" width="50" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="935.0" y="96.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ New</text>
  <text x="240" y="122" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">PLATFORM</text>
  <text x="302.4" y="122" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">3</text>
  <rect x="240.0" y="130" width="234.66666666666666" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250.0" y="148" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Directories &amp; environment</text>
  <text x="250.0" y="164" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">folders, environment name</text>
  <rect x="482.66666666666663" y="130" width="234.66666666666666" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="492.66666666666663" y="148" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">License</text>
  <text x="492.66666666666663" y="164" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">License key of this instance</text>
  <rect x="725.3333333333333" y="130" width="234.66666666666666" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="735.3333333333333" y="148" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">NomaUBL database</text>
  <text x="735.3333333333333" y="164" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">connection, tables, initialisation</text>
  <text x="240" y="196" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">SECURITY</text>
  <text x="302.4" y="196" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">2</text>
  <rect x="240.0" y="204" width="234.66666666666666" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250.0" y="222" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Authentication</text>
  <text x="250.0" y="238" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">sign-in, local or single sign-on</text>
  <rect x="482.66666666666663" y="204" width="234.66666666666666" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="492.66666666666663" y="222" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Single sign-on (OIDC)</text>
  <text x="492.66666666666663" y="238" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">identity provider, claims</text>
  <text x="240" y="270" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">JOBS &amp; INBOUND</text>
  <text x="340.2" y="270" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">3</text>
  <rect x="240.0" y="278" width="234.66666666666666" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250.0" y="296" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">BI Publisher watermarks</text>
  <text x="250.0" y="312" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">last job per host</text>
  <rect x="482.66666666666663" y="278" width="234.66666666666666" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="492.66666666666663" y="296" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">JD Edwards print queue (BIP)</text>
  <text x="492.66666666666663" y="312" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">reports, output types</text>
  <rect x="725.3333333333333" y="278" width="234.66666666666666" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="735.3333333333333" y="296" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Watched folders</text>
  <text x="735.3333333333333" y="312" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">folders scanned, a scan now</text>
  <text x="240" y="344" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">… E-invoicing · E-reporting · Views &amp; UI · API / SQL / FTP connectors · Reference data · Custom data</text>
  <rect x="20" y="82" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="97" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Search</text>
  <text x="30" y="110" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a setting, or a field it holds</text>
  <line x1="200" y1="99.0" x2="240" y2="93" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlset-arrow)"/>
  <rect x="20" y="132" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="147" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Areas as tiles</text>
  <text x="30" y="160" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">in NomaUBL's order</text>
  <line x1="200" y1="149.0" x2="240" y2="118" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlset-arrow)"/>
  <rect x="20" y="212" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="227" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A setting picked</text>
  <text x="30" y="240" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">takes the whole page</text>
  <line x1="200" y1="229.0" x2="250" y2="222" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlset-arrow)"/>
  <rect x="1000" y="82" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="97" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">+ New</text>
  <text x="1010" y="110" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">connector, custom list, form…</text>
  <line x1="1000" y1="99.0" x2="960" y2="93" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlset-arrow)"/>
  <rect x="1000" y="212" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="227" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Accounts and roles</text>
  <text x="1010" y="240" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">in Setup → Users &amp; security</text>
  <line x1="1000" y1="229.0" x2="695.3333333333333" y2="222" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlset-arrow)"/>
  <rect x="1000" y="292" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="307" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Watched folders</text>
  <text x="1010" y="320" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">cards and four stages</text>
  <line x1="1000" y1="309.0" x2="920" y2="296" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlset-arrow)"/>
</svg>

---

## The home \{#settings-home\}

The page opens on a **home**: the areas as tiles in NomaUBL's order — *Platform*, *Security*, *E-invoicing*, *E-reporting*, *Jobs & inbound*, *Views & UI*, *API connectors*, *SQL connectors*, *FTP connectors*, *Reference data*, *Custom data* —, each listing its settings by name with what it holds (a long area folded past six, *+ n more*). The search above them finds a setting or a field it holds. The document templates have a page of their own, the [Document editor](./setup-editors.md#document-editor); the accounts and roles are under [Setup → Users & security → Security](#security).

A setting picked takes the whole page. A bar above it says where it is (*area › setting*) with **← Settings** back to the home, **Copy** and **Remove**:

- **+ New** creates an API connector, a SQL connector, a custom list or an entry form — and single sign-on or the integrity checks while NomaUBL has none;
- **Copy** and **Remove** act on what the installation made itself; NomaUBL's own settings are neither copied nor removed.

A setting Liberty does not edit is shown read only, grouped as NomaUBL's editor groups it, secrets hidden.

---

## A setting's form \{#setting-forms\}

A setting's tabs are drawn as **stages**, each saying what it holds. Each group of fields is a section, listed on the left to jump to it; each field sits on its own row — label, hint and key on the left, control on the right sized to what it holds:

- a choice is a list (fixed options, or the roles, connectors or PDF templates read live); a few short fixed choices (Y / N, three modes) are a switch;
- a field appears only under the condition NomaUBL's editor shows it under; a group says how many fields of another mode it hides;
- the placeholders a field accepts are put where the cursor is with **Insert…**; a query's SQL and a request's JSON body are edited in the code editor;
- a **secret** is a password box: left blank it is kept, **Empty it** clears it at the next save;
- a field changed since the last save is marked, its default said under it; **Save** writes only what changed, **Discard** drops the changes.

The keys NomaUBL stores without showing them in its editor are named on one line under the form.

### Stages Liberty adds \{#extra-stages\}

| Setting | Stage | What it does |
|---|---|---|
| **NomaUBL database** | **Columns** | The column names by table, found by a few letters; a name typed only where the database names it differently |
| | **List Views** | The [list views](#list-views) |
| | **Initialize** | **Initialize the database** creates the missing tables, the first administrator and the roles (asked first, its log shown) |
| | Tables | **Check the schema** compares the database with the tables NomaUBL ships; nothing is changed |
| An **API connector** | **Test** | **Try the sign-in**, then run an endpoint with values for its parameters: status, address called, values read, the answer |
| A **SQL connector** | **Test** | Run a query: its rows |

A test runs the connector as saved: save or discard the changes first. Field by field: [NomaUBL Database](../configuration/database-connectors/nomaubl.md), [API Connectors](../configuration/api-connectors.md), [SQL Connectors](../configuration/sql-connectors.md).

### A company's own settings \{#company-settings\}

*E-invoicing* and *E-reporting* open on the default (**Settings of** *Every company (the default)*) and offer each company that has settings of its own. **A company's own settings** creates them from the default, without its account; for that company they replace the default whole. **Remove this company's settings** puts the company back on the default.

---

## Lists of entries \{#lists-of-entries\}

The integrity checks, a connector's endpoints and a SQL connector's queries are edited as lists: one line per entry (its name, its description), unfolded to its fields grouped as NomaUBL's editor groups them, each shown under NomaUBL's condition (a check's target only when it compares two sides, its tolerance only for a mismatch). Parameters and response mappings are small tables; an integrity check is added from one of NomaUBL's known comparisons (**Add from a starting point…**). The list is written back in the form's own save, a stored secret following its entry.

Other lists are framework screens inside the setting — a grid, a form, added, changed or removed one at a time:

| Setting | What the screen edits |
|---|---|
| **Promotion targets** | Each instance: **Instance**, **Address**, **Account**, password (never read back, blank keeps it), **Check its certificate**; **Password stored** says whether one is kept. The [Promotion](./setup-editors.md#promotion) page promotes to these instances |
| **JD Edwards print queue (BIP)** | **Default output types** (one form above the list) and the **reports taken**: **Report (UBE)**, **Version** or **Every version**, **Processed through** (the document template), its own output types |
| **BI Publisher watermarks** | One line per JD Edwards host: **Last job number**, **Completed on**; **Take the last jobs from JD Edwards** reads them from JD Edwards (asked first) |

NomaUBL's pages: [Promotion targets](../management/promotion.md), [Fetch Invoices](../configuration/system/fetch-invoices.md), [Integrity Reports](../configuration/system/integrity-reports.md).

:::info[JDE-specific]
The print queue and the BI Publisher watermarks only concern a JD Edwards source: they say which BI Publisher jobs NomaUBL takes, and from which job each host's scan resumes.
:::

---

## Views, value lists and status catalogues \{#views-and-lists\}

### List views \{#list-views\}

**Views & UI → List views** — NomaUBL's [List Views](../configuration/list-views.md) — lists NomaUBL's lists grouped as in NomaUBL, those with their own layout marked. The picked one shows its **Sort and sizes** (sort, order, rows per page, rows read at most) and its **Columns** as a grid — labels in English and French, type, format, alignment, width, hidden, filter, wrap, value list —, edited row by row or all at once; a column is added from those NomaUBL offers for the list, moved up or down, removed. **Use NomaUBL's layout** puts the standard one back. The same screen is the *List Views* stage of the NomaUBL database.

### Value lists \{#value-lists\}

**Reference data** and **Custom data** — NomaUBL's [Reference Lists](../configuration/reference-lists.md) and [Custom Lists](../configuration/custom-lists.md) — open one list in a grid: each code with its **French label** and **English label** (an invoice type also its **Kind** and whether it is **Offered**), added, changed or deleted in the grid or the form. A custom list is created with **New custom list**, described with **Change the description**, removed with **Delete this list**.

### Status catalogues \{#status-catalogues\}

**Status catalogue** and **E-reporting status catalogue** — NomaUBL's [Statuses](../configuration/system/statuses.md) — list one line per status: **Code**, **Tag**, French and English labels, platform code, **Retrieved from the platform**, and the **Groups** as coloured tags ticked in the form. The tag is never changed: NomaUBL's code names a status by it. *E-invoicing → Status* is shown in three groups by purpose: the status of the invoices sent, the lifecycle events, the connector and its cutoff.

---

## Document types and watched folders \{#document-types\}

**E-invoicing → Document types** — NomaUBL's [Document Types](../configuration/system/document-types.md) — lists NomaUBL's seven codes; each is changed in its form: **Description**, **Default** (the one ticked replaces the former default), **Platform** (*Sent*, *Not sent*, *Forced*, *Held for review*), **Mode**, **Schematron**, **Ghostscript**, **Keep the UBL**, **Keep the PDF**, with **What it covers** read only.

### Watched folders \{#watched-folders\}

**Jobs & inbound → Watched folders** — NomaUBL's [Watched Folders](../management/watched-folders.md) — starts with **Conversions at once** (one field above the list), then the folders as cards — the directory, its files and template, its mode as a badge — and the picked one's form in four stages:

| Stage | Fields |
|---|---|
| **Folder** | **Directory** (a mounted share or a local folder), **Pattern** |
| **Document** | **Document template**, **Manifest** (a JD Edwards PDF only) |
| **Scan** | **Files taken** (since the last scan, or every file), **Overlap (hours)** and **Last scan** when the scan takes the files since the last one, **Must be mounted** |
| **Batch** | **Mode**, **Platform**, **Replace what exists** |

Each field carries its help line. The save goes through NomaUBL's own checks (a directory and a template on each folder). **Scan now** opens [Sync → Documents to process](./sync-and-jobs.md#watched-folders) on the watched folders, where one run can be narrowed — *Until* a date, *One file*, *Replace* or not — without changing what is set here.

---

## Entry forms and licence \{#entry-forms\}

**Views & UI → Entry form** — NomaUBL's [Entry forms](../configuration/entry-forms.md) — edits a form of the invoice editor: its labels in English and French and, for each section and field, **Shown** / **Read-only** / **Hidden**, **Required** and a **Default value** (picked from the reference list where there is one). NomaUBL's warning shows when the rule set requires a field the form does not let fill. A section or field the form never mentioned stays unmentioned until it is shown; a save as read writes nothing. **+ New** starts an entry form from NomaUBL's own complete definition; **Preview** opens the invoice editor with the form.

### Licence \{#licence\}

**Platform → License** says what the saved key gives: customer, plan, expiry and days left, accounts allowed. The key itself is NomaUBL's — see [Licences](../../liberty/nomahub/licences.md) to take it from NomaLMS.

---

## Setup → Users & security → Security \{#security\}

**Setup → Users & security → Security** is one page with two tabs, **Accounts** and **Roles** — NomaUBL's [Users](../configuration/security/users.md) and [Roles](../configuration/security/roles.md).

### Accounts \{#accounts\}

NomaUBL's accounts in a grid: **User name**, **Full name**, **E-mail**, **Role**, **Enabled**. The line above the grid counts the enabled accounts against what the licence allows (*n / m enabled (licence)*) and, with single sign-on, recalls that an account without a password signs in through it. An account is created, changed or deleted through its form: **Password (blank keeps it)** — never read back —, **Ask for a new password at the first local sign-in**.

**Push a Liberty user** gives a Liberty user his NomaUBL account at once, in the environment picked, as the users sync would: pick the **Liberty user**, tick **Only say what it would do** to see the answer first — see [Push a Liberty user](./setup.md#push-user).

### Roles \{#roles\}

A role opens beside the list in stages, each saying what it grants:

| Stage | What it holds |
|---|---|
| **Access** | **Role**, **What the role is for**, **Features** and **Pages (none ticked: every page)** as cards to tick, grouped by menu with what each gives (NomaUBL's own description), **Entry forms** and the **Entry form opened first** |
| **Actions** | **Only the actions ticked**, then the **Actions allowed**, grouped by view |
| **Companies** | **Companies (none: every company)** |
| **Row filters** | A list of its own: **Filtered on** (a key or a column), **Values (any of them passes)** |
| **Members** | The accounts holding the role |

A save keeps the row filters. A role is created from nothing or deleted after a confirmation.

- **Copy**, in a role's row menu (and its row icon), asks **The new role's name** and, if wanted, **What it is for (blank: the role's own, marked a copy)**, then creates the role in NomaUBL with the same grants — pages, features, actions, companies, row filters, entry forms. Pages and actions NomaUBL's catalogue no longer knows are left out, and the answer names them; a role whose pages have all been retired is not copied, since without a page it would reach them all.
- **Create the standard roles** creates NomaUBL's `operator` and `developer` roles where the environment picked lacks them, with a dry run if wanted — see [The standard roles](./setup.md#standard-roles).

These roles are NomaUBL's and apply to NomaUBL's accounts. A Liberty user reaches the menu entries his Liberty roles open; what he sees and does inside them is what his NomaUBL role gives — see [Every call as the signed-in user](./setup.md#acting-user).

---

## Access

Settings and Security belong to the *E-invoicing administrator* role. Every save is written to Liberty's log with who made it. An administrator's calls — and a superuser's — go as Liberty's account, so NomaUBL's log names that account (see [Calls made as Liberty's account](./setup.md#as-liberty)); so do the accounts and roles of *Security*, for every user. *Push a Liberty user* and *Create the standard roles* always act as Liberty's account.

---

## Tips & best practices

- **Search rather than browse.** The home's search finds a field inside a setting (`smtp`, `cutoff`), not only a setting's name.
- **Test a connector as saved.** Save, then run the *Test* stage: it calls the connector exactly as NomaUBL will.
- **Check the schema after an upgrade.** *Check the schema* compares the database with the tables NomaUBL ships and changes nothing.
- **Keep company settings for real differences.** A company's own settings replace the default whole: a later change to the default does not reach it.
