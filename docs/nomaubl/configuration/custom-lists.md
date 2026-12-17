---
title: Custom Lists
description: "Create operator-defined reference lists (code / FR / EN labels) and assign them to grid columns so dropdowns and filters render automatically. Each list can be edited row by row or synced from an API / SQL connector."
keywords: [NomaUBL, custom lists, reference list, dropdown, picker, filter, grid, list views, refList, sync, api connector, sql connector]
---

# Custom Lists

A **Custom List** is an operator-defined reference list — a `code → labelFr / labelEn` table managed outside the regulated catalogs in [Reference Lists](./reference-lists.md). Its job is to power a grid: assign a custom list to a column in the [List Views](./list-views.md) editor and the column gets a dropdown filter, a multi-select picker in *Advanced Filters*, and a `code — label` cell renderer — all automatically, without any code change.

Each list can be edited row by row, **refreshed from the NomaUBL tables** (the codes actually found in the processed documents), or **synced from a connector** ([API](./api-connectors.md) or [SQL](./sql-connectors.md)) when the source of truth lives in an external system. Same query / endpoint can power several lists by feeding different parameters per list.

The custom lists have their own area on the [Settings](./settings-overview.md) home, **Custom data**, right after *Reference data* (which keeps the shipped lists).

---

## At a glance

<svg viewBox="0 0 1200 334" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nlcl-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nlcl-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nlcl-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nlcl-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="18" width="760" height="288" rx="14" fill="url(#nlcl-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Settings</text>
  <rect x="240" y="62" width="78" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="279.0" y="76.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">← Settings</text>
  <text x="330" y="77" fill="#94a3b8" fontSize="10.5" fontFamily="system-ui, sans-serif">Custom data</text>
  <text x="400.68" y="77" fill="#64748b" fontSize="10.5" fontFamily="system-ui, sans-serif">›</text>
  <text x="412.68" y="77" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">list-activities</text>
  <rect x="905" y="62" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="932.5" y="76.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Remove</text>
  <rect x="853" y="62" width="44" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="875.0" y="76.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Copy</text>
  <text x="240" y="108" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Activities of the invoices</text>
  <rect x="240" y="118" width="72" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="276.0" y="132.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Add row</text>
  <rect x="320" y="118" width="72" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="356.0" y="132.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Bulk edit</text>
  <rect x="400" y="118" width="106" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="453.0" y="132.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">New custom list</text>
  <rect x="514" y="118" width="145" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="586.5" y="132.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Change the description</text>
  <rect x="667" y="118" width="111" height="22" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="722.5" y="132.5" fill="#f87171" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Delete this list</text>
  <rect x="240" y="152" width="720" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CODE</text>
  <text x="340" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FRENCH LABEL</text>
  <text x="600" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ENGLISH LABEL</text>
  <rect x="240" y="184" width="720" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="200.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">STORES</text>
  <text x="340" y="200.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Magasins</text>
  <text x="600" y="200.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Stores</text>
  <rect x="240" y="214" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="230.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">CENTRAL</text>
  <text x="340" y="230.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Centrale</text>
  <text x="600" y="230.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Central</text>
  <rect x="240" y="244" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="260.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">WEB</text>
  <text x="340" y="260.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Vente en ligne</text>
  <text x="600" y="260.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Online sales</text>
  <text x="240" y="290" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">A row opens its form: code and labels</text>
  <rect x="20" y="120" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">One list, its codes</text>
  <text x="30" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">added, changed, deleted</text>
  <line x1="200" y1="137.0" x2="250" y2="192" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlcl-arrow)"/>
  <rect x="20" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Two labels</text>
  <text x="30" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">code — label in the grids</text>
  <line x1="200" y1="247.0" x2="340" y2="236" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlcl-arrow)"/>
  <rect x="1000" y="50" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="65" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The list itself</text>
  <text x="1010" y="78" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">new, describe, delete</text>
  <line x1="1000" y1="67.0" x2="778" y2="129" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlcl-arrow)"/>
  <rect x="1000" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Used by a list view</text>
  <text x="1010" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">filters and pickers</text>
  <line x1="1000" y1="247.0" x2="780" y2="236" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlcl-arrow)"/>
</svg>

---

## The list and its codes \{#rows\}

Access: **Setup → Administration → Settings → Custom data**, then the list; **+ New** on the Settings home, or **New custom list** above a list's grid, creates one — its name is the identifier that the [List Views](./list-views.md) reference. The list opens in a grid, one line per code:

| Column | Description |
|---|---|
| **Code** | The stored value — what the column cell holds in the grid (e.g. `PAR`, `MCU0070`, `01`). |
| **French label** | French label shown next to the code in the picker and in the cell (`code — label`). |
| **English label** | English label shown when the interface is in English; when empty, the French label is reused. |

**+ Add row** adds a code, **Bulk edit** changes several lines at once, a line opens its form and its menu deletes it. **Change the description** rewrites the line shown under the list's name; **Delete this list** removes the list after a confirmation. Rows are sorted by code in dropdowns and pickers.

---

## Sync source

A custom list can be backed by an external system instead of being edited by hand. The *Sync source (optional)* group sits below the row table. Pick an [API connector](./api-connectors.md) or a [SQL connector](./sql-connectors.md), pick an endpoint / query, then map the response fields to the list's three columns.

| Field | Description |
|---|---|
| **Connector** | **NomaUBL database** (`@nomaubl`, see below), then every `api-connector` and `sql-connector` template defined on the platform. Picking one limits the next field to that connector's targets. |
| **Endpoint / Query** | Dropdown of the connector's endpoints (API) or queries (SQL). Disabled until a connector is picked. |
| **Code field** | Column name (SQL) or JSON key (API) the sync reads as each row's `code`. Required. |
| **Label FR field** | Column / key for the French label. Required. |
| **Label EN field** | Column / key for the English label. Optional. |
| **List path** *(API only)* | Dotted path to the array inside the JSON body. Supports `data.items` and `items[0]` segments. Empty when the body is already a JSON array. |
| **Parameters** | Per-list key / value pairs sent to the connector as fixed values (no placeholder substitution). The same query can power several lists by saving different values per list; defaults from the endpoint definition apply when a field is left blank. |
| **Sync now** | Calls the connector, walks the response, builds the row set, and replaces the rows in place. A translated banner reports `Synced N row(s) from connector · endpoint` on success, or the underlying error on failure. |

### From the NomaUBL database \{#nomaubl-source\}

With the **NomaUBL database** connector, the list is filled with the values found in the NomaUBL tables. The endpoint picks the column:

| Endpoint | Values |
|---|---|
| *Activity code (F564230)* | Activity codes of the processed documents. |
| *Sub-type (F564230)* | Document sub-types. |
| *Document type (F564230)* | Document types (`dct`). |
| *Company (F564230)* | Companies (`kco`). |
| *Business unit (F564230)* | Business units. |
| *Send to PA flag (F564230)* | Send-to-PA flags. |
| *Validation level (F564236)* | Severity levels of the validation findings. |

No field mapping is needed. **Sync now** only **adds** the codes the list lacks and keeps every existing code and its labels; the banner reads `N new code(s) added, M kept`. The labels of the new codes are then filled in by hand.

The sync config lives on the same list template under `sync.connector`, `sync.endpoint`, `sync.codeField`, `sync.labelFrField`, `sync.labelEnField`, `sync.listPath` and `sync.params`. List consumers (cell renderer, *Advanced Filters* dropdown, per-column filter row) never see those keys as entries — they are filtered out of `parseRefOptions`.

A *Sync now* does not auto-save; it only rebuilds the row table. Click **Save** to persist the synced rows.

---

## Ready-made lists \{#ready-made-lists\}

NomaUBL ships custom lists that the default [List Views](./list-views.md) use for their value-list columns:

| List | Content |
|---|---|
| `list-activite` | Activity codes, refreshed from the NomaUBL database. |
| `list-sub-type` | Document sub-types, refreshed from the NomaUBL database. |
| `list-companies` | Companies, synced from the `getCompanies` query of the shipped [`jde-sql` connector](./sql-connectors.md#jde-sql). |
| `list-send-pa` | Destination of the invoice: `1` For the platform, `2` Not for the platform, `3` Held for review before sending. |
| `list-level` | Severity levels: Fatal, Error, Warning, Information. |
| `list-validation-sources` | Sources of the validation findings: XSD schema, EN 16931, CIUS-FR, extended CTC FR, Chorus Pro, NomaUBL rules, and the technical steps (UBL, XML, PDF, XSL transformation, validation, PA, database, processing). |
| `list-flux` | E-reporting direction: `1` Inbound (purchases), `2` Outbound (sales). |
| `list-review` | Review flag: `Y` Reviewed, `N` Waiting. |

A built-in **`validation-rules`** list is also available to the list views: the rules of the [Schematron](../references/schematrons.md) catalog, so that a rule column shows its description next to its code.

---

## Using a custom list in a grid

A custom list is wired to a grid through the [List Views](./list-views.md) editor. On the column row, set the `refList` field to the list's `name`:

```json
{
  "name": "logBusinessUnit",
  "label": "Business unit",
  "labelFr": "Unité d'activité",
  "type": "string",
  "refList": "business-units",
  "width": 150,
  "visible": true,
  "filter": true
}
```

Effects on the grid:

- **Cell renderer** — instead of the raw code, each cell shows `code — label` (FR or EN depending on the locale). Empty values stay blank.
- **Per-column filter row** — the text input is replaced by a searchable dropdown populated from the list's rows. Each entry is `code — label`.
- **Advanced Filters multi-select picker** — the list seeds the multi-select picker. Picking several entries issues an `IN (?,?,?)` clause on the server.

No code change is needed — adding a row to the list, syncing it from a connector, or renaming a label refreshes the grid on the next render.

---

## REST endpoints

The list editor and the grid consumers share the same back-end:

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/ref-lists` | Returns every defined list with its rows. The grid loads this once per session and caches the result; the editor invalidates the cache on save. |
| `GET` | `/api/ref-lists/{name}` | Returns one list with its rows + the sync config when present. |
| `PUT` | `/api/ref-lists/{name}` | Writes the list. Body: `{ name, rows: [...], sync: {...} or null }`. |
| `POST` | `/api/ref-lists/{name}/sync` | Triggers the sync. Returns the rebuilt row set on success, the underlying connector error on failure. |

---

## Tips & best practices

- **Pick a stable name.** The list's name is what column specs reference under `refList`. Renaming a list later breaks every column spec that points to it — better to delete and recreate under the new name once the column specs have been updated.
- **Keep the FR label populated.** The cell renderer falls back to the FR label when the active locale is FR; an empty FR label surfaces the raw code in the grid, which is rarely what an operator wants.
- **One connector query, many lists.** When several lists share the same back-end query (e.g. *active business units for company 00070* vs. *active business units for company 00080*), save the query once on a SQL or API connector and feed different *Parameters* per list. The endpoint defaults fill in the rest.
- **A connector sync replaces, the NomaUBL source adds.** With an API or SQL connector, a *Sync now* removes every existing row before inserting the new ones, so manual edits made between two syncs are lost. With the NomaUBL database, the sync only adds the new codes and keeps the labels typed by hand.
- **Hidden columns can still be filtered.** A column bound to a custom list can be marked `visible: false` in the spec and still surface in *Advanced Filters* — useful for technical fields like `logBusinessUnit` that operators want to filter on but not display.
