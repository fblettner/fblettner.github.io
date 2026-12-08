---
title: REST API reference
description: "A map of the Liberty Next REST API by domain — health, sign-in, connectors and data, screens, dashboards, menus, reports, notifications, saved views, Nomaflow jobs, change packages, access and configuration — with the access rule of each family. The exact request and response shapes are in the built-in OpenAPI pages."
keywords: [Liberty Next, REST API, OpenAPI, endpoints, auth, API token, token:api, sql, screens, dashboards, jobs, changesets, access, admin config, databases, interfaces, environments, applications, plugin files, table structure, Socket.IO]
---

# REST API reference

This page maps the endpoints by domain. The exact request and response shapes are in the server's own OpenAPI pages: **`/docs`** (Swagger UI), **`/redoc`** and **`/openapi.json`** — generate typed clients from the latter. The first two open from the Liberty menu, in a new tab: **Liberty Next → Document → API reference (try it)** and **API reference (to read)**.

---

## Conventions \{#conventions\}

- **Authentication** — `Authorization: Bearer <access token>` on every call, except `/health`, `/ready`, `/info`, `/api/theme`, `/api/locales`, `POST /auth/login`, `POST /auth/refresh` and the OIDC pair. Another system calling the `/api/…` routes sends a personal API token instead — see [A token for another system](../framework/build/secure/sign-in.md#api-token).
- **Access rules** — data endpoints check the permission of what they run (`sql:<connector>:<query>`, `api:<connector>:<endpoint>`), and SQL reads and writes apply the caller's [data scope](../framework/build/secure/roles-and-permissions.md#data-scope). Everything under **`/admin/`** is reserved to superusers, except the routes that build the applications, which a developer (`liberty:develop`) may also use — the developer reference says `liberty:develop` on each of them — and those opened to a permission of their own (the tests, the jobs). A caller never gives what the server hands an application's function (`connectors`, `ctx`, `settings`, `uploads`…): such a parameter is refused with `400`.
- **Language** — `X-Liberty-Lang: fr` (else `Accept-Language`) chooses the language of labels in screens, dictionary and menus.
- **Pool** — `X-Liberty-Pool: <pool>` names the environment of the call: a connector on several databases runs on that one when it is among its databases — its queries, the functions of `/api/plugins/run`, the Data Explorer, the reports — and an API connector with one server per environment calls that environment's server. Without the header, each connector reads its main database. See [A connector on several databases](../framework/connectors.md#multi-pool).
- **Errors** — a JSON `{"detail": …}` body with a non-2xx status. A database error gives regular users the driver's message and an `error_id`; the statement itself is never echoed to them.
- **Request id** — every response carries `X-Request-ID`; the server log lines of that request carry the same id.

---

## Health \{#health\}

| Method | Path | Description |
|---|---|---|
| `GET` | `/health` | Liveness: `{"status": "ok", "version"}`. |
| `GET` | `/ready` | Readiness: `200` when the framework database answers, `503` otherwise. |
| `GET` | `/info` | Version, counts and flags; names and details for a signed-in caller. |

See [Health endpoints](../monitoring/health-endpoints.md).

---

## Sign-in and profile \{#auth\}

| Method | Path | Description |
|---|---|---|
| `POST` | `/auth/login` | `{username, password}` → access and refresh tokens. `429` after too many failures. |
| `POST` | `/auth/refresh` | A refresh token → a new pair. The refresh token presented is consumed: keep the new one. |
| `GET` | `/auth/me` | The token's identity: roles, permissions, attributes, data scope — and `implied`, what the role's menu grants give, so a button a page shows or hides agrees with the server. |
| `GET` / `PATCH` | `/auth/profile` | The signed-in user's profile. |
| `POST` | `/auth/change-password` | Change one's own password (local users). |
| `POST` | `/auth/tokens` | Create a personal access token (`{days, use}`, 90 days by default) → `{token, expires_at, days}`. `use = "mcp"` (default): for the MCP endpoint, requires `mcp:use`. `use = "api"`: for another system calling the `/api/…` routes as the account, never as a superuser — requires `token:api`, capped by **Longest API token (days)**. |
| `GET` | `/auth/mcp/extension` | The Claude Desktop extension (a `.mcpb` file named after the instance) with the server's address filled in. Requires `mcp:use`. |
| `GET` / `POST` | `/.well-known/oauth-protected-resource`, `/.well-known/oauth-authorization-server`, `/oauth/register`, `/oauth/token` | The sign-in of an MCP client: discovery, client registration, code exchange and renewal. The consent page is `/oauth/authorize`. |
| `GET` | `/oauth/grants` | The clients the caller connected by sign-in: name, connection, last use, end of the access — never a token. `?everyone=1` for a superuser. |
| `DELETE` | `/oauth/grants/{id}` | End the access of one client, refused from its next call. |
| `GET` | `/auth/oidc/login`, `/auth/oidc/callback` | OpenID Connect sign-in. |

See [Sign-in](../framework/build/secure/sign-in.md).

---

## Connectors and data \{#data\}

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/connectors`, `/api/connectors/{connector}` | The connectors and their queries / endpoints. |
| `GET` | `/api/sql/{connector}/{query}` | Run a read query; query-string parameters bind to it, with filters, paging and sorting. With `?_stream=1` the rows come back as NDJSON as the database sends them; when the client goes away — the request cancelled, the tab closed — the query is cancelled in the database. |
| `POST` | `/api/sql/{connector}/{query}` | Run a write query with a JSON body. |
| `GET` | `/api/sql/{connector}/_schemas`, `/_schema` | Schemas and tables of the connector's database. |
| `POST` | `/api/sql/{connector}/_import` | Import rows (the grid's Excel import). |
| `POST` | `/api/http/{connector}/{endpoint}` | Call an API connector's endpoint. |
| `GET` | `/api/actions`, `/api/actions/{action_id}` | Services (Logic → Services). |
| `POST` | `/api/plugins/upload` | Hand files to an application's function (multipart: `callable`, `files`, `params`, `paths` for a folder dropped): each file written to a temporary folder first — at most **Largest file uploaded (MB)** each, App settings —, the function given `uploads` (name, path inside the folder sent, place on disk, size, type), the folder removed after the call. Same rule as `run`: `plugin:<function>`, the licence. |
| `POST` | `/api/plugins/file` | The file a function names (`{callable, params, inline}`), sent to download or, with `inline`, to show — never run as a page of the site. Only an answer naming an absolute `path` and its `filename` is a file; never one of the installation's own (its configuration, plugins, code, `/proc`…) — see [A file a function answers](../framework/apps/plugins.md#files-out). |
| `GET` / `POST` | `/api/plugins/callables`, `/api/plugins/run` | Plugin functions callable from screens: `callables` gives a developer or a superuser every function the licence offers, with the plugins' folder; anyone else only the functions they may run (`plugin:<function>`, a menu grant on a page included), without the folder. A function pointed at another connector than its own asks the caller's grant on that connector (`403` otherwise). `kept: "use"` in the body of `run` returns the function's [kept answer](../framework/apps/plugins.md#page-kept) at once, `kept: "refresh"` computes it anew and keeps it — one answer per environment named by `X-Liberty-Pool`. A function of an application the licence does not cover is refused. |

---

## Screens, dashboards, menus \{#screens\}

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/screens`, `/api/screens/{app}`, `/api/screens/{app}/{screen_id}` | Screen definitions, localised. |
| `POST` | `/api/screens/{app}/{screen_id}/export` | Excel export of the screen's current view. |
| `GET` | `/api/screens/{app}/{screen_id}/rights` | The rights the caller holds in the screen's application, as its function answers them (`{granted: [key, …]}`, `null` when they could not be read); `404` for a screen that names none. |
| `GET` | `/api/dashboards`, `/api/dashboards/{dashboard_id}` | Dashboards and their widgets. |
| `GET` | `/api/charts`, `/api/charts/{chart_id}` | Saved charts. |
| `GET` | `/api/menus`, `/api/menus/{app}` | Menu trees, pruned to what the caller may open. |
| `GET` | `/api/theme` | Branding and UI defaults (public). |
| `GET` | `/api/locales` | The languages the installation holds and their texts — those it adds and the applications' (public). |
| `GET` | `/api/pages`, `/api/pages/{app}/{page}` | The pages an application ships, and one page's module — each asks `page:<app>:<page>`. |
| `GET` / `PUT` / `DELETE` | `/api/views/{kind}` | Saved grid views. |

---

## Reports, notifications, licence \{#other\}

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/reports`, `/api/reports/{scope}/{report_id}` | Reports and their parameters. |
| `POST` | `/api/reports/{scope}/{report_id}/run` | Run a report (PDF or Markdown). A report's own refusal — no application picked, a value it cannot use — is answered `422` with its sentence in `detail`. |
| `GET` | `/api/notifications` (`?unread=1`), `/api/notifications/unread_count` | The caller's notifications. |
| `POST` | `/api/notifications/read` | Mark notifications read (`{ids}`, or all). |
| `GET` | `/api/notifications/sources`, `/api/notifications/sources/{app}?limit=&before=` | The applications whose own notices the bell lists, as the caller may read them; one application's notices, read as the caller in the environment named by `X-Liberty-Pool` — see [Notifications](../nomaflow/notifications.md#sources). |
| `POST` | `/api/notifications/sources/{app}/read` (`{id}`), `/api/notifications/sources/{app}/read_all` | Mark one of an application's notices read, or all of them. |
| `POST` | `/api/notify/fire` | Fire an action-kind notification rule (used by the `send_notification` screen action) — for who may read a screen whose actions send that rule; a superuser may fire any. |
| `GET` | `/api/license` | Whether the licensed applications run and, when they do not, why — for everyone; the licence holder's name and e-mail, the plan, the applications covered and the expiry for a superuser — see [What a key covers](../framework/build/secure/license-key.md#coverage). |

---

## AI assistant \{#ai\}

| Method | Path | Description |
|---|---|---|
| `GET` | `/ai/tools` | The assistant's tool catalogue. |
| `POST` | `/ai/chat` | Send the conversation (`{messages, model?}`); the answer streams back. Requires `ai:chat`. |
| `POST` | `/ai/attachments` | A file attached to a question. |
| `POST` | `/ai/screen-write`, `/ai/screen-write-many`, `/ai/screen-action`, `/ai/job-run`, `/ai/api-run`, `/ai/app-tool` | Apply a card of the drawer: a record written through its screen (one or several), an action, a job run, an API endpoint that changes data, an application's tool that changes something. Requires `ai:write` and the permission of what is run. |
| — | `/mcp` | The MCP endpoint: the assistant's tools for an external client, with `Authorization: Bearer <personal access token>`. See [Connect Claude (MCP)](../framework/mcp.md). |
| `POST` | `/mcp/files?job=<id>&filename=<name>` | A file sent by the Claude Desktop extension for a job that loads one: it lands in the job's upload area, nothing runs. Personal access token; requires `ai:write`, `job:<id>` and **Allow changes over MCP**. |
| `GET` | `/admin/ai-usage` | The assistant's usage over a period (`days`, `username`, `channel`, `failed`, `limit`). Superusers. See [AI usage](../monitoring/ai-usage.md). |

---

## Administration \{#admin-config\}

| Family | Paths | Description |
|---|---|---|
| Access | `/admin/access/users`, `/admin/access/users/{username}` (+ `/password`; `PATCH` `is_active` disables or enables, `DELETE` removes), `/admin/access/users/{username}/duplicate` (`POST`), `/admin/access/check` (`GET`: what a person can use in an application, entry by entry), `/admin/access/roles`, `/admin/access/roles/{name}`, `/admin/access/menu-rules`, `/admin/access/role-templates`, `/admin/access/user-accounts` | Users (create, update, attributes, password), roles (permissions, data scope), what each menu entry gives in read and in read and change, the predefined roles the applications ship, and the accounts a user may have on the servers the applications call — see [Users](../framework/build/secure/users.md#accounts). |
| Configuration | `/admin/config/{section}/parsed` (`GET` / `PUT`) for `connectors`, `dictionary`, `menus`, `screens`, `charts`, `dashboards`, `actions`, `notifications`, `theme`, `jobs`, `app`, `reports`, `explorer`; `/admin/config/pools` | Read and save a configuration file as JSON; a save is validated, then applied. |
| Configuration tools | `/admin/config/connectors/{connector}/test-sql`, `/admin/config/api/test`, `/admin/config/api/date-format` (`POST`: the date format an API connector's function detects — [Dates sent to the server](../framework/connectors.md#api-dates)), `/admin/config/api/export` (`POST`, steps `options`, `build`, and — experimental — `check`, `deliver`: [Export for another tool](../framework/build/api-endpoints.md#export)), `/admin/config/rename`, `/admin/config/move`, `/admin/config/clone-app`, `/admin/config/delete-app`, `/admin/config/integrity`, `/admin/config/schema` | Tests, cross-file renames and moves, integrity check, JSON schemas — their labels and help in the request's language (`X-Liberty-Lang`). |
| Studio, services, tests | `/admin/studio/overview`, `/admin/studio/map`, `/admin/studio/services`, `/admin/studio/run` and `/admin/studio/expose` (`POST`) — the [Overview and the Studio](../framework/studio.md), [Services](../framework/build/services.md). `/admin/tests` (`GET`), `/admin/tests/{suite}` (`GET` / `PUT` / `DELETE`), `/admin/tests/{suite}/run`, `/admin/tests/try` and `/admin/tests/starter` (`POST`), `/admin/test-results` — the [tests](../framework/build/tests.md), open to the holders of `tests:view` / `tests:run` / `tests:edit` and to a developer; each call a test makes asks its endpoint's `api:` permission. `/admin/config/api/generate` (`POST`) — [Create from…](../framework/build/api-endpoints.md#create-from); `/admin/config/pools/test` (`POST`) — **Test connection** on a pool. |

### History, packages and the server \{#admin-ops\}

| Family | Paths | Description |
|---|---|---|
| History | `/admin/config/versions…`, `/admin/config/screen-versions…`, `/admin/upgrades`, `/admin/upgrades/{id}/report`, `/admin/release-notes` | Configuration versions, upgrade history and reports, release notes. |
| Reload | `POST /admin/reload` | Re-read every configuration file. |
| Packages | `/admin/find-dependencies`, `/admin/build-package`, `/admin/import-package`, `/admin/clone-with-deps`, `/admin/delete-with-deps` | Packages and dependency-aware clone and delete. |
| Change packages | `/admin/changesets…` | See [Change packages](../nomaflow/change-packages.md#api-contract). |
| Notifications | `POST /admin/notify/test` | Send a test through the channels. |
| Server log | `/admin/logs` (`GET`), `/admin/logs/export`, `/admin/logs/download`, `/admin/logs/levels` (`GET` / `POST`) | Search, export and download the server log; the level of each module. See [Server log](../monitoring/server-log.md). |
| Retention | `/admin/retention` (`GET`), `/admin/retention/{store}/run` (`POST`, `dry_run=true` by default) | Every store's policy and size; preview or purge one. See [Retention](../monitoring/retention.md). |

### Databases, tables and interfaces \{#admin-data\}

| Family | Paths | Description |
|---|---|---|
| Pools | `/admin/config/pools/create-database` (`POST` `{admin_pool, database, owner, password, readonly?, readonly_password?}`); `/admin/config/pools/{pool}/create-database` (`POST` `{admin_pool, readonly?, readonly_password?}`) | Create, on the PostgreSQL server of `admin_pool`, the owner account, the database and an optional read-only account → `{steps, pool}`: what was done, and the pool that reaches the new database (password encrypted), for the editor to add and save. Nothing is saved by this call. The second creates the database and the account a saved pool's URL names, with its password, on the same server → `{steps}`; what exists is kept and the pool is not changed. See [Connectors](../framework/connectors.md#pool-database). |
| Tables | `/admin/config/tables/plan`, `/admin/config/tables/apply`, `/admin/config/tables/read`, `/admin/config/tables/load` (`POST`); `/admin/config/tables/owned?connector=` (`GET`) | A table's declared structure, on the connector's database named by `pool` (its main one by default): what applying it would do (`{statements, refused, kept}`, reads only), apply it in one transaction, read an existing table as a declaration, load an xlsx / csv file into it (multipart: `connector`, `table`, `schema`, `pool`, `replace`, `sheet`, `file`; all rows or none); the tables the application owning the connector's database declares in its models. See [A table's structure](../framework/table-structure.md). |
| Interfaces | `/admin/config/interfaces/parsed` (`GET` / `PUT`); `/admin/interfaces/preview` (`POST` `{interface, id?}` — `id` for a saved one), `/admin/interfaces/source-columns` (`POST` `{interface}`), `/admin/interfaces/run` (`POST` `{id, full?}`); `/admin/interfaces/pools`, `/admin/interfaces/tables?pool=&schema=`, `/admin/interfaces/columns?pool=&table=&app=`, `/admin/interfaces/usages`, `/admin/interfaces/marks` (`GET`) | Read and save the interfaces — a save that removes an interface a job runs is refused with `409`, the jobs named, and *Drop and create anew* on a table Liberty or an application owns with `422`; preview the transformed rows without writing (a saved delta as its next run), list the source's columns, run a saved interface — `full` reads every row of a delta — (`{read, written, mode, target, seconds}`, with `load` and `since` for a delta, `deleted` / `flagged` for the rows no longer in the source, `calls` and `capped` for an API source; all rows or none); the pools (with their database links), schemas, tables and columns the editor offers, each column with its `label` from the dictionary (`app` = the interface's application); the jobs that run each interface (`{usages: {interface: [{id, label}]}}`); each delta interface's watermark (`{marks: {interface: {mark, load, read, written, at}}}`). See [Interfaces](../framework/interfaces.md). |
| Databases | `/admin/databases?history_days=90` (`GET`), `/admin/databases/{pool}/backup` (`GET`), `/admin/databases/{pool}/drop` (`POST` `{confirm}`) | The analysis of the PostgreSQL databases the pools reach; a `pg_dump` of one (custom format; `503` where `pg_dump` is not installed beside the server); drop one, its name typed in `confirm` (`409` for Liberty's own databases). See [Databases](../monitoring/databases.md). |

### Applications and environments \{#admin-apps\}

| Family | Paths | Description |
|---|---|---|
| Applications | `/admin/applications` (`GET`), `/admin/applications/{app}/catalog` (`GET`), `/admin/applications/{app}/catalog/pictures/{file}` (`GET`), `/admin/applications/new` (`POST`) | The applications installed and those that can be added, each with its state (`installed`, `ready`, `unlicensed`), what its catalogue says on its card, its figures, and what removing or adding it takes (`{installed, addable}`); one application's page, in the request's language — see [An application's page](../framework/studio.md#app-page); a picture its catalogue lists (png, jpg, webp); create a new application's base — its pool, its SQL connector and its menu — then reload (`409` when the id is taken). |
| Environments | `/admin/environments` (`GET`), `/admin/environments/{app}` (`GET` / `PUT`), `/admin/environments/{app}/{name}` (`DELETE`, `drop_pools`) | Per application that describes its environments: what one is made of and those set up; add or update one — its pools written and bound to the application's connectors, secrets encrypted, a password or key left blank kept —; unbind one (never the first), its pools removed when asked. |

---

## Nomaflow jobs \{#jobs\}

| Method | Path | Description |
|---|---|---|
| `GET` | `/admin/jobs` | Jobs with their state, next and last run. |
| `POST` | `/admin/jobs/{job_id}/run` | Run now. Body (optional): `{params, op_kwargs, step_enabled, log_level}` → `{job_id, run_id, triggered_by, status: "queued"}`. The overrides — a step's arguments, the steps switched, the log level, an undeclared parameter, a file path — are for a superuser or a holder of `nomaflow:edit`; with `job:<id>` alone, only the job's declared parameters and its uploads (`403` otherwise). `409` while the job awaits approval. |
| `GET` | `/admin/jobs/approvals` (`?job=`) | The jobs whose steps that reach the server await a superuser's approval: who changed them, the `digest` to approve, each step with its function and arguments or its folders. Superusers. |
| `POST` | `/admin/jobs/{job_id}/approve` | `{digest}`: approve those steps as shown (`409` when they changed since). Superusers. See [Create a job](../nomaflow/jobs/create.md#approval). |
| `POST` | `/admin/jobs/{job_id}/upload` | Upload a file for a `file_load` step (multipart `file`). |
| `GET` | `/admin/jobs/runs/{run_id}` | Run detail: steps, log, overrides. |
| `POST` | `/admin/jobs/runs/{run_id}/cancel` | Cancel a run in progress. |
| `GET` | `/admin/jobs/runs/{run_id}/files/{name}` | Download a run's file (rejected rows). |
| `GET` | `/admin/jobs/cron-preview?schedule=…&timezone=…&count=5` | The next runs of a cron. |
| `GET` | `/admin/jobs/callables` | Python functions available to `python` steps. |
| `GET` | `/admin/jobs/interfaces` | The interfaces an `interface` step may run: `{interfaces: {id: {label, source, target}}}`, the label in the language of `X-Liberty-Lang`. Open to the holders of `nomaflow:edit`. |
| `GET` / `POST` | `/admin/jobs/retention`, `/admin/jobs/retention/sweep` | Retention status; run a clean-up now. |
| `GET` / `POST` | `/admin/jobs/missed`, `/admin/jobs/missed/check` | Missed-schedule status; run a check now. |
| `POST` | `/admin/jobs/{job_id}/enabled` | `{enabled}`: switches all the job's schedules off or on. `422` when switching on would leave a required parameter empty. |

The pages, the list and `/admin/jobs/{id}/definition` give the jobs as the file writes them: a `${VAR}` reference is never sent with its value. Jobs themselves are edited through `/admin/config/jobs/parsed` (`nomaflow:edit`; a new `${VAR}` reference is a superuser's); a save whose changed jobs hold an active schedule that leaves a required parameter empty is refused with `422`, the job, the schedule and the parameter named — see [Schedules](../nomaflow/jobs/schedules.md#required).

---

## Socket.IO \{#socketio\}

`/socket.io` carries the live updates, authenticated with the same token in the handshake: run and step state changes of Nomaflow (`job_run.state`, `step_run.state`), new notifications for the bell, record locks, and the Monitoring page's snapshots and log tail.
