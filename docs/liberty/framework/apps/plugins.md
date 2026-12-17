---
title: Plugins
description: "Custom code an application brings to Liberty Next — where plugin packages live, how a Nomaflow python step, a screen's call_plugin action and an API endpoint call a module:function, what the framework injects (connectors, ctx, settings, changesets, uploads, instance), how to query connectors and what to return, files sent to a function and a file it answers; and the pages an application ships, the contract they receive and its versions."
keywords: [Liberty Next, plugins, custom Python, callable, module:function, python step, call_plugin, connectors, RunContext, StepResult, op_kwargs, uploads, application page, page contract, sdk, useParams, useTexts]
---

# Plugins

Everything in Liberty Next is configured, except one thing: **plugins**, plain Python functions for what a query or an API call cannot express — a transformation, a call sequence specific to a source system, an integration.

A plugin function is referenced as `"package.module:function"` from these places:

| Caller | Setting |
|---|---|
| A Nomaflow **`python`** step | `callable` and `op_kwargs` on the step — see [Step types](../../nomaflow/steps.md). |
| A screen action **`call_plugin`** | `callable` and `param_binds` on the action — see [Actions and lifecycle](../build/screens/actions-and-lifecycle.md#types). |
| An **API endpoint** | **Served by a function**: the function answers instead of an HTTP call — see [API endpoints](../build/api-endpoints.md#function). |
| A **generator** of an API connector | **Create from…** in the endpoint list — see [API endpoints](../build/api-endpoints.md#create-from). |
| A **page** an application ships | Its `call(…)`, and `upload(…)` for files — see [below](#pages). |

The lists of the editors offer the top-level functions of `plugins/` whose name starts with `j_`, with the first line of their docstring; an endpoint can only name such a function. The server keeps the list of these functions and reads a plugin file again only when it changes: a call answers in the time its own work takes, and a function added or changed is offered within two seconds, without a restart.

The task pages are under [Logic → Plugins](../build/plugins/overview.md): [Write a callable](../build/plugins/write-a-callable.md), [ETL primitives](../build/plugins/etl-primitives.md), [Deploy and debug](../build/plugins/deploy-and-debug.md). This page is the summary.

---

## Where plugins live \{#folder\}

Plugins are Python packages in the `plugins/` folder next to the apps configuration folder — `<LIBERTY_APPS_DIR>/../plugins/` (in Docker, `/apps/plugins`):

```text
apps/
├── config/            ← LIBERTY_APPS_DIR
└── plugins/
    └── billing/
        ├── __init__.py
        └── invoicing.py   ← callable = "billing.invoicing:reissue_drafts"
```

At startup the server puts this folder at the front of the Python path and logs `liberty.plugins importable from …`. A package installed in the server's Python environment works too; its functions are referenced the same way.

The module is imported when the step or the action runs, not when the configuration is saved: a wrong path shows up as a failed run with the import error.

---

## The function \{#function\}

```python
# plugins/billing/invoicing.py
from liberty.jobs.steps.base import StepResult

async def reissue_drafts(*, connectors, ctx, period: str, dry_run: bool = False, **_) -> StepResult:
    billing = connectors.sql("billing")
    drafts = (await billing.execute("drafts_for_period", {"PERIOD": period})).rows
    if dry_run:
        return StepResult(rows_affected=0, extras={"matched": len(drafts)})
    for d in drafts:
        await billing.execute("issue_invoice", {"INVOICE_ID": d["INVOICE_ID"]})
    return StepResult(rows_affected=len(drafts), extras={"run": ctx.run_id})
```

### What it receives

| Argument | Source |
|---|---|
| Its own parameters (`period`, `dry_run`) | The step's `op_kwargs`, the action's `param_binds`, or what a page sends. Values are converted to the annotated type (`int`, `bool`, dates…); a parameter annotated `Any` receives the value as it is (a list of rows a page sends). A value given under another case reaches the parameter when no parameter bears that exact name: `WHICH` — the action editor writes a bind's name in capitals — reaches `which`. |
| **`connectors`** | Injected: every SQL and API connector. A SQL connector on several databases comes bound to the environment of the moment — the pool picked on the page, or the one of the job and its step; a pool that is not one of the connector's leaves it on its main database. See [A connector on several databases](../connectors.md#pool-follows). |
| **`ctx`** | Injected for a step: the run's context — `run_id`, `job_id`, `trigger`, `prev_rows_affected`, `parent_chain`. |
| **`settings`** | Injected: the live configuration. |
| **`changesets`** | Injected for a step: the change-package store. |
| **`uploads`** | Injected for a call that sends files: one entry per file — see [Files in and out of a function](#files). |
| **`instance`** | Injected: the installation. `await instance.notify(subject=…, recipients=[…], body=…, link=…, channels=["portal", "email"], attachments=[(name, bytes)])` tells people as a notification rule does — recipients written `user:<name>`, `role:<name>` or `email:<address>` — and answers who was reached; `await instance.people()` gives the active users (name, full name, roles, whether they have an e-mail) and the roles, for a picker. Changing the licence key or a pool's secret through it is for a superuser only. |

An injected argument is passed only when the function declares it by name or accepts `**kwargs`.

**What the server hands is never the caller's.** `connectors`, `ctx`, `settings`, `changesets`, `instance`, `uploads`, `app_state` — and `connector` for an endpoint served by a function — given by a caller are refused (400, whatever their case), whether this call hands them or not: in a step's `op_kwargs`, an action's binds, what a page sends to `/api/plugins/run`, `/upload` or `/file`, an assistant's tool. A caller never replaces the connector registry, the run or the files received. A parameter that only shares the name and is annotated as a plain value — `instance: str`, an instance of JD Edwards — stays the function's own argument, given by the caller like any other, and the server hands it nothing.

**A function pointed at another connector.** The `plugin:` permission covers what the function does on its own connector. When a caller gives it another one — a parameter named `connector` or ending in `_connector`, or any parameter whose default is a connector's name, set to another value — the caller must also be allowed that connector: one of its queries or endpoints, by name, a pattern or a menu grant. Otherwise the call is refused (403, *Missing permission: the connector …*). A superuser may point it anywhere; a job's own run is not asked.

### Querying connectors

| Call | Returns |
|---|---|
| `await connectors.sql("billing").execute("query_name", {"PARAM": value})` | A result with `.rows` (list of dicts) and `.rowcount`. Runs the named query with its tokens and dictionary rules; pass `user="…"` to set the name written by `LOGIN` / `{{LOGIN}}` (`ANONYMOUS` otherwise). |
| `await connectors.api("crm").call("endpoint_name", {"param": value})` | The endpoint's response. |

### What it returns

| Return | Recorded as |
|---|---|
| `None` | Nothing. |
| `int` | The number of rows affected. |
| `dict` | Extra details stored with the step (not a row count). |
| `StepResult(rows_affected=…, extras={…})` | Both. |

From a screen action, the return value is kept in the chain's context when the action has `bind_result` on, for the next steps to read.

### Sync or async

An `async def` function is awaited; a plain `def` runs in a worker thread. A thread cannot be interrupted: cancelling the run marks it cancelled, but the function goes on until it returns — long work is better written `async`. Raising an exception fails the step (and triggers its retries); `StepFailed` gives a clearer message. Messages logged through `register_namespace` appear in the run's log — see [Write a callable](../build/plugins/write-a-callable.md).

---

## Files in and out of a function \{#files\}

A page hands files to a function of its application, and a function hands a file back, through two routes behind the same gate as `POST /api/plugins/run`: the permission `plugin:<function>`, the licence, the list of known functions.

### Files sent to a function \{#files-in\}

`POST /api/plugins/upload` takes a form: `callable`, the `files`, `params` (the other arguments, as a JSON object) and `paths` (each file's path inside the folder dropped, in the files' order). Each file is written to a temporary folder first — at most **Largest file uploaded (MB)** each, 1024 by default, in [Liberty Next → Administer → App → Display](../build/settings-app.md#display) — then the function runs with its parameters and `uploads`, one entry per file:

| Key | Holds |
|---|---|
| `name` | The file's name. |
| `rel` | Its path inside the folder sent (`invoices/2026/a.pdf`), else its name. A path that tries to leave its folder (`..`, a drive, a root) is reduced to the name. |
| `path` | Where its temporary copy is on the server's disk. |
| `size` | Its size in bytes. |
| `content_type` | The type the browser gave. |

The temporary folder is removed after the call: the function moves or copies what it keeps. It answers as `/run` does.

```python
import shutil
from pathlib import Path

INBOUND = Path("/data/inbound")

async def j_deposit(*, uploads=None, **_) -> dict:
    for u in uploads or []:
        dest = INBOUND / u["rel"]
        dest.parent.mkdir(parents=True, exist_ok=True)
        shutil.move(u["path"], dest)
    return {"saved": len(uploads or [])}
```

Another system deposits a file the same way, with an API token sent as `Authorization: Bearer …`:

```bash
curl -H "Authorization: Bearer <token>" -F callable=billing.inbound:j_deposit -F files=@invoice.xml https://srv-a/api/plugins/upload
```

### A file a function answers \{#files-out\}

`POST /api/plugins/file` with `{ callable, params, inline }` runs the function, which returns the file to send: `{ path, filename, media_type?, delete_after? }` — a file on the server's disk, named by an **absolute** `path` **and** its `filename`. An answer with a relative path, or with a `path` alone (a place of the function's own: a folder it made, a name inside a space), names no file. The path is followed to its target, which must be a regular file and never one of the installation's own: the configuration folders (the applications', the connectors' and the accounts' files), the plugins, the folder the server runs in, the framework's code, `/proc`, `/sys`, `/dev` — a file of the server's temporary folder (a zip made for the answer) excepted. It goes as a download, or with `inline` to be shown in the page; its name is `filename`, else the file's; its type `media_type`, else the one its name gives; `delete_after` removes it once sent (a zip made for this answer). It is sent so that the browser never runs it as a page of the site. A function that names no file gets a 404, *no file to send*.

From a page: `sdk.upload`, `sdk.fetchFile` and `sdk.downloadFile`, with the drop zone and the file viewer — see [Page kit → Files](./page-kit.md#files).

---

## Pages an application ships \{#pages\}

A configured screen is a grid and a form. What is neither — a structure to browse, a guided flow — an application ships as a **page**: one built JavaScript module per page, in its plugin folder.

```text
plugins/
└── crm/
    └── pages/
        ├── pipeline.tsx    ← the source: TypeScript and JSX
        └── pipeline.js     ← the module built from it, opens at /app/crm/pipeline
```

The application builds each `<page>.tsx` into its `<page>.js` (esbuild, JSX compiled to calls of `h`, which the page takes from the framework's React): nothing is imported at run time.

- A menu entry of type `page` with the target `/app/<app>/<page>` opens it in a tab — see [Item types](../build/menus/item-types.md#app-page).
- The permission is `page:<app>:<page>`, asked of the menu entry too; the role editor knows it.
- The module's default export is a function that receives what the framework's own pages are made of — React, the shared components, the shared grid (search, filters, sort, grouping, columns, export, saved views), the API client, the theme, the interface language — and returns the component to draw. The page imports nothing, so it looks like the rest of the application. The components are described in the [Page kit](./page-kit.md).
- The shared grid (`Grid`) takes the page's columns and rows. With a `detail` function, a row can be opened: every row gets a chevron, and what the function returns is drawn under the row — an object's dependencies, a nested list.
- `call('module:j_function', { … })` runs a function of the application and returns its answer; the caller needs `plugin:<that reference>`.
- **A function that only reads** is listed by its module, next to the code: `READ_ONLY = frozenset({"j_review", "j_export"})`. A role's **Read** on the page's menu entry — or on a screen whose actions call that function — then gives it; any other function needs **Read and change**. The page's functions are found in the built page by their names written out (`'review:j_review'`): a name built at run time is not seen. A forgotten mark refuses, it never grants too much — see [Roles → A page an application ships](../build/secure/roles-and-permissions.md#pages).
- The page runs in the user's session: it reads only what that user's permissions let the API answer.

### What the page receives \{#page-contract\}

The object the page receives is a contract: a field is added, never renamed or removed, and its `version` goes up when a page could tell the difference. A page that relies on a recent field checks `version` first and says so.

| Field | Gives | Version |
|---|---|---|
| `version`, `app`, `page` | The contract's version, the application and the page being drawn. | 1 |
| `React`, `styled`, `theme`, `ui`, `icon` | The framework's React, its styled components, the theme's tokens (they follow dark / light), the shared components (`PageLayout`, `Card`, `Button`, `Input`, `SearchSelect`, `Tag`, `Banner`, `Modal`…), a menu icon by its name. | 1 |
| `api`, `call` | The API client, in the user's session; `call` runs a function of the application. | 1 |
| `useLang`, `useUser`, `useOpen` | Hooks: the interface's language (the page ships its own texts), who is signed in, a function that opens a route of the application in its tab. | 1 |
| `useCan` | Hook: a function that says whether the user holds a permission (`job:<id>`, `plugin:…`) — to show a button only to who may use it. The server decides in the end. | 1 |
| `Grid` | The shared grid. | 2 |
| `Grid` with `detail` | A row of the grid opens. | 3 |
| `useAssistantContext(title, facts)` | Tells the [assistant](../ai-assistant.md#context) what the user is looking at. | 4 |
| `Diagram` | A diagram laid out by the server, drawn — see [below](#page-diagram). | 5 |
| `download(path, name, body)` | Gives the user a file a route of the server answers — see [below](#page-download). | 6 |
| `callKept(fn, params, refresh?)` | Runs a function and gets its **kept answer**, with the moment it was computed — see [below](#page-kept). | 7 |
| `Record` | A screen's own record form, opened from the page — see [below](#page-record). | 8 |
| `Import`, `workbook(name, sheets)` | The screens' import dialog, opened from the page; an Excel file of several sheets for the user — see [below](#page-import). | 9 |
| `Grid` with `toolbarEnd`, `noExport` | Buttons at the end of the grid's toolbar, after *Export*; no export of the grid's own, when the page gives its own. | 9 |
| `pool()` | The environment picked for the application — see [below](#page-pool). | 10 |

#### Versions 11 to 20 \{#page-contract-recent\}

| Field | Gives | Version |
|---|---|---|
| `useParams()` | The values of the page's link, one tab per set of values — see [below](#page-params). | 11 |
| `Chart`, `Kpi`, `Pivot`, `Markdown` | A chart, a figure card with its change, the Explorer's pivot, markdown text — see the [Page kit](./page-kit.md#views). | 12 |
| `usePeriod(own?, basis?)`, `useTitle(title)`, `useDirtyGuard(dirty)`, `useBack()`, `useOpen` with `{ inline }` | The page's period kept per user, its tab's name, unsaved changes guarded, a page opened over another one — see [below](#page-tab). | 12 |
| `Grid` with `selection` | Rows the user ticks: a box per row and one in the heading. | 12 |
| `Screen` | A framework screen shown inside the page — see the [Page kit](./page-kit.md#screen). | 13 |
| `Screen` with `light` | The screen drawn quietly: one toolbar line, the grid's tools behind **⋯**. | 14 |
| `CodeEditor` | Liberty's code editor — see the [Page kit](./page-kit.md#codeeditor). | 15 |
| `useTexts(section)` | The page's texts, from its application's `locales` — see [below](#page-texts). | 16 |
| `CodeEditor` with `caretRef` | The editor's cursor, for the placeholder picker. | 17 |
| `CodeEditor` with `original` | Two texts compared side by side. | 18 |
| `PdfView`, `parseRegions` | A PDF drawn with the regions a server drew; with `ui.DocDesigner` and `ui.BlockTree`, a document designer — see the [Page kit](./page-kit.md#designer). | 19 |
| `upload`, `fetchFile`, `downloadFile`, `fileKind`, `sizeText` | Files sent to a function and a file it answers; with `ui.DropZone`, `ui.pickFiles` and `ui.FileViewer` — see [Files in and out of a function](#files). | 20 |

#### Versions 21 to 25 \{#page-contract-latest\}

| Field | Gives | Version |
|---|---|---|
| `rights(screen)` | The rights the signed-in user holds in the application, as one of its screens reads them — see [below](#page-rights). | 21 |
| `Kpi` with `small` | A compact figure card, for a strip of them — see the [Page kit](./page-kit.md#figures). | 22 |
| `askAssistant(question, { send })` | The assistant asked a question from the page — see [below](#page-assistant). | 23 |
| `useOpen()` with `{ replace: true }` | A route opened in place of the page, its tab closed — see [below](#page-tab). | 24 |
| `Diagram` with `lines="picked"`, a line's `weight`, a host's card | A large platform's diagram read at a glance — see [below](#page-diagram-large). | 25 |

The shared components of `ui` (`StageStrip`, `NavList`, `Stats`, `TickCards`, `EnvironmentsEditor`…) are added without a version of their own: a page checks that a recent one is there (`ui.TickCards`) before relying on it.

#### A page opened on something \{#page-params\}

The values of a page's link reach it: `/app/billing/invoice?doc=9012&kco=00001` gives `sdk.useParams()` → `{ doc: '9012', kco: '00001' }`. Each set of values opens its own tab, titled by them until the page names it (`useTitle`).

- **From a screen's row.** A screen whose **Page route** (`row_click_route`) is `/app/billing/invoice?doc={DOC}&kco={KCO}` opens the page on the row clicked. Whoever may read the screen may open that page: reading the screen gives the page's permission too. What the page reads through its functions stays their own grant (`plugin:<function>`).
- **From a menu entry.** A page entry's **Fixed values** (`params`) become the values of its link (`/app/billing/operations?view=jobs`): several entries share one page, each opening it on one of its parts, each tab named by its entry's label, and only the open entry is marked in the sidebar — see [Item types](../build/menus/item-types.md#app-page).
- **As the application's home.** A page entry may be the application's **Home page** (also **Home page** on an API connector — the connector's settings, see [Make a connector an app](../build/menus/make-connector-an-app.md)): the application opens on that page.

#### Its texts \{#page-texts\}

`const t = sdk.useTexts('invoice')` gives the page the section `[invoice]` of its application's texts — `plugins/<app>/locales/<code>.toml` — in the language picked, every text missing there taken from English. The page is drawn again when the reader changes language. Placeholders such as `{n}` are the page's to fill.

```toml
# plugins/billing/locales/fr.toml
[invoice]
title = "Facture"
resend = "Renvoyer {n} facture(s)"
```

An installation may reword these texts, or add a language, in its own `locales` folder — see [i18n → An application's texts](./i18n.md#applications). A page is opened once the installation's texts are read (five seconds at most), so it never first draws without them.

#### Its tab \{#page-tab\}

| Hook | What it does |
|---|---|
| `useTitle(title)` | Names the tab by what the page shows (an invoice by its number) rather than by its menu entry or its link's values; a page opened over another names itself in the crumbs. |
| `usePeriod(own?, basis?)` | The page's period as the user left it, kept per user on the server — it follows the user to another browser. Without a pick of their own: the page's menu entry's **Opens on**, else the application's **Default period (dashboards)**, else `own`. Gives `{ ready, preset, range, basis, set, setBasis }`: wait for `ready` before reading the figures. |
| `useDirtyGuard(dirty)` | The page holds unsaved changes: closing its tab, switching the language or the environment, or reloading the browser asks first, and the tab is marked. |
| `useOpen()` with `{ inline: true }` | Opens an application's page **over** this one in the same tab, as a screen's in-place drill: the opener stays as it was left, the crumbs above lead back. Without `inline`, **Drill-downs open inside the current tab** in [App settings](../build/settings-app.md#display) decides. |
| `useOpen()` with `{ replace: true }` | Opens the route **in place of** this page, as the **Back** button does: the page's tab is closed — for a page opened over another, that drill is closed — and the route opens. A form page saved shows what it made (the new record's page) instead of staying open in a tab of its own. |
| `useBack()` | Closes a page opened over another one and shows that one again (after a delete); `null` on the tab's own page. |

#### The assistant on a page \{#page-assistant\}

`useAssistantContext('Cross Reference', { object: 'P4210', form: 'W4210A' })` gives a title and a few facts in a few words — the object open, the tab, a filter, never rows. Blank facts are left out, long ones cut, 20 at most. The chat shows them as its usual chip, sends them with each question while this page is the one on screen, and offers the application's starter questions for the page — declared like a screen's, under the page's name (Liberty Next → Logic → AI, *Starter questions per screen*, or `[ai.<app>.screens.<page>]`).

`askAssistant('Why was invoice 9012 refused?')` opens the chat and sends the question in a new conversation — the one under way stays in the chat's history —, with what the page told the assistant, as any question. With `{ send: false }`, the question is put in the chat's input for the user to complete. It answers `false` for a blank question. Show the button only to who may chat — `useCan()('ai:chat')` —; on an installation whose assistant is off, the chat says so. A screen gives its users the same button without code — an action *Ask the assistant* (`ask_assistant`).

#### The user's rights in the application \{#page-rights\}

An application that keeps its own rights — the actions a user may take on its server — tells its screens through a function (`rights_from`); `await rights('invoices')` gives the page the same answer: the keys granted to the signed-in user (`['invoice.create', 'invoice.resend']`), read as that screen reads them and kept a minute on the server, or `null` when they could not be read — then offer nothing that asks one. The server still decides when the action runs.

#### A diagram \{#page-diagram\}

For a picture of a platform or a system, the application's function builds the model — **groups** (a tier, drawn as a column, or a host, drawn as a box inside its tier), **nodes** (a card in a group: a kind, a label, a second line, a state `ok` / `warn` / `down` / `unknown`, whether it is declared, a few badges) and **links** (from a card or a box to another, with a label and the *evidence* each one is drawn on) — and returns it laid out by `liberty.diagram.lay_out`, on the server. The page draws it with `<Diagram layout={answer.diagram} picked={id} onPick={(node) => …} words={{ ok, warn, down, unknown, undeclared }} />`, in a box that has a height: the tiers as columns, a card per element with its state, a dashed outline for what is not declared, the links on their paths, a legend, the zoom. The same coordinates give the picture of a PDF report: `liberty.diagram.render_svg` paints it in print colours, the state as a mark and a word, each text cut to fit. In the PDF, a picture placed on a landscape page has that page to itself: the heading written just above it goes onto the landscape page with its number — the table of contents points at it there —, and the chapter that follows starts on a new portrait page.

##### A large platform \{#page-diagram-large\}

Dozens of servers and hundreds of lines hide the cards. Three things keep such a diagram readable:

- **How much goes along a line.** A link may carry a `weight` — calls, sessions. Its line is then drawn as thick as its share of the largest line of the same evidence, faint under a fifth of it; past 15 lines, only the 8 largest of each evidence keep their label, the others show it when one of their cards is picked. The page and the PDF draw them alike (`liberty.diagram.line_styles`). Without weights, every line is drawn the same.
- **One card per host.** `liberty.diagram.by_host(model)` gives the same diagram with each host as one card: its cards counted by kind (`1 application · 5 web`, the words given by the model's `kinds`), the worst of their states, and `members`, the cards it stands for. The lines follow: those between the same two hosts on the same evidence become one, its weight their sum and its label the total written by the model's `totals` (`{n} calls`). `keep_open` names the hosts left drawn as boxes.
- **The lines of the card picked.** `<Diagram lines="picked" … />` draws no line until a card is picked, then that card's own.

#### A file for the user \{#page-download\}

`download('/api/reports/<scope>/<id>/run', 'report.pdf', { format: 'pdf', params })` asks a route of the server for a file — a report as a PDF, an export — and saves it on the user's machine: with a body the route is called with a `POST`, without one with a `GET`. The file takes the name the server gives it, else the one passed. A refusal comes back as the server's message, for the page to show. The applications' own pages use it for their documents — the platform report, the OCI estimate, the weekly upgrade report.

#### A kept answer \{#page-kept\}

Some pages read a whole platform, or every user and every rule, before they can draw — and what they show changes when a collection runs, not while one looks. Their function can be asked for its **kept answer**: `callKept('review:j_review', { … })` gives back at once what the function answered before, with `at` (when it was computed), `by` (a user, or `job`), `ms` (how long it took) and `fresh` (computed by this very call). The page shows that moment, so an old figure is never taken for the present. With nothing kept yet, the function runs, and its answer is kept and returned.

`callKept(fn, params, true)` is the re-reading the user asks for on the page (a *Read again* button): the function runs now, however long, and its answer replaces the kept one for everybody.

- An answer is kept per function, parameters **and data scope**: what a user with a row-level [data scope](../build/secure/roles-and-permissions.md#data-scope) computed is never given to another scope. A job's answer — computed without a scope — goes to the users who have none.
- It is kept per **environment** too, when the application runs on several databases: what was read on one database is never shown for another; with no environment picked, the answer is the main database's.
- The permission `plugin:<reference>` is checked before anything kept is read.
- Only an answer that is an object is kept.
- A job prepares the answer, so the first person to open the page after the night's collection does not wait: the step `liberty.kept:j_keep` — see [Steps → Prepare a kept answer](../../nomaflow/steps.md#kept).
- Outside a page, `POST /api/plugins/run` takes `kept: "use"` or `kept: "refresh"` in its body for the same behaviour.

#### The environment picked \{#page-pool\}

When the application runs on several databases, the page reads the one picked under the application list, as the screens do: the functions it calls are handed their connectors on that database, and an open page starts again when another one is picked — see [A connector on several databases](../connectors.md#pool-follows). `pool()` gives the name of the environment picked, `''` when none is (the connectors' main database). The server follows it by itself: a page needs it only to keep apart what it holds in the browser, one reading per environment.

One request may name another environment than the one picked: `api.get(path, { pool: 'jde_prod' })`, `api.post(path, body, { pool })` — `''` or `null` for the connectors' main database. Liberty's bell reads each application's notices this way, each in the environment picked for that application.

#### A screen's record form \{#page-record\}

`<Record app="crm" screen="customers" mode="add" values={{ COUNTRY: 'FR' }} onClose={…} onSaved={…} />` adds or changes a record through a screen's own form — its fields, its rules per value, its lookups, its defaults, its save and its hooks — without sending the user to the screen. With `mode="add"` the form opens on `values`; with `mode="edit"`, `values` are the record's key values: the record is read through the screen and opened (without a match, the form opens on `values`). The values are given by column name. The menu entry of the page names the screen in **Screens the page works through** so that its users get what the form needs — see [A page an application ships](../build/menus/item-types.md#app-page).

#### The screens' import, a workbook \{#page-import\}

`<Import screens={[{ app: 'crm', screen: 'customers' }]} onClose={…} onSaved={(n) => …} />` opens the data screens' [import dialog](../cookbook/bulk-import.md) from the page: the same modes, the same check against the rules then the database, each row saved through its screen. For one screen, the file's first sheet is read; for several, a workbook with a sheet per screen, each found by its `sheet` name (else the screen's id). `onSaved` receives the number of rows saved.

`workbook('customers-FR', [{ name: 'Customers', rows, columns }])` gives the user an Excel file of several sheets; `columns` are the headings in order (by default, the rows' keys). A sheet named as an `Import` screen's `sheet`, with the screen's column names as headings, is what that import reads back — an export to fix and load again.

---

## Its card and its page on the Overview \{#catalog\}

An application says what it is on **Liberty Next → Overview** — its card under *Available applications* and [its page](../studio.md#app-page) — with a catalogue shipped beside its code, so that an application not installed has its page too: `plugins/<app>/catalog/catalog.toml`, its pictures in the same folder.

```toml
# plugins/billing/catalog/catalog.toml
pitch = "Invoices issued and followed, inside Liberty."
description = "A paragraph: what it is for, who uses it."
points = ["Invoices drafted, checked and sent", "Payments matched every night"]
needs = ["Its own PostgreSQL database, created at install", "Optional: an SMTP server, to send invoices by e-mail"]
liberty = "7.0.107"        # the oldest Liberty Next it runs on (optional)
installing = ""            # what installing it does, when more than the usual (optional)

[l.fr]
pitch = "Des factures émises et suivies, dans Liberty."
points = ["Factures préparées, contrôlées et envoyées", "Paiements rapprochés chaque nuit"]

[[pictures]]
file = "invoices.png"
caption = "Invoices: the list and the invoice open"
l = { fr = { caption = "Factures : la liste et la facture ouverte" } }
```

| Key | What the page shows |
|---|---|
| `label` | The application's name, when the delivery does not give one. |
| `pitch` | One line of what it is for — on its card and at the top of its page. |
| `description`, `points` | A paragraph, then what it brings, as a short list. |
| `needs` | What it needs besides Liberty — its databases, its servers, what is optional. The licence and the Liberty version are checked by the page itself. |
| `liberty` | The oldest Liberty Next version it runs on, checked against the one running. |
| `installing` | What installing it does, when it does more than adding its configuration and running its set-up jobs (sample files, reference data). |
| `pictures` | `file` (png, jpg or webp, in the catalogue's folder) and `caption`; the first one is the card's cover. Only the pictures listed are served. |
| `l.<lang>` | The texts in another language, as in the application's other files; a text left out keeps the first language's. |

The figures — screens, pages, menu entries, dashboards, Explorer models, jobs, predefined roles, assistant procedures, interfaces, connectors — are never typed: they are counted from the delivery. An application without a catalogue still has its card and its page, with a cover drawn in a colour of the theme.

---

## Testing \{#testing\}

A plugin is ordinary Python: test it with pytest, passing fake `connectors` and `ctx` as arguments.

```python
from unittest.mock import AsyncMock, MagicMock
from billing.invoicing import reissue_drafts

async def test_dry_run_counts_only():
    billing = MagicMock(execute=AsyncMock(return_value=MagicMock(rows=[{"INVOICE_ID": 1}, {"INVOICE_ID": 2}])))
    connectors = MagicMock(sql=MagicMock(return_value=billing))
    result = await reissue_drafts(connectors=connectors, ctx=MagicMock(run_id="r1"), period="2026-05", dry_run=True)
    assert result.extras == {"matched": 2}
```

---

## Good practices

- **One function per step.** Short functions are easier to follow in the run history.
- **Annotate the parameters** (`period: str`, `apps_id: int`): values coming from the UI are converted, and a wrong value fails clearly.
- **Call named queries** through `connectors.sql(...)` rather than raw SQL: the query stays visible in Settings, and its tokens and dictionary rules apply.
- **Let exceptions out.** A `try / except: pass` turns a failure into a green run that did nothing.
- **Keep the plugins with the apps configuration**, under version control, so they move with it between environments.

---

## What's next

- [Logic → Plugins](../build/plugins/overview.md) — the step-by-step pages.
- [Step types](../../nomaflow/steps.md) — the `python` step.
- [Actions and lifecycle](../build/screens/actions-and-lifecycle.md) — `call_plugin` from a screen.
