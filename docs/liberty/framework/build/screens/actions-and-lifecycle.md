---
title: Actions and lifecycle
description: "The Actions tab of a Liberty Next screen — dialog hooks (on_load / on_save / on_cancel), toolbar buttons, actions on several ticked rows, row hooks (on_insert / on_update / on_delete / on_duplicate), the row menu and its bar on the hovered row, the action types (download a file, open a record form, follow a long job, ask the assistant about a row…) with their param_binds, prompts, chains, texts in the other languages, who is offered an action (permissions, the rights the application grants), and services."
keywords: [Liberty Next, actions, on_load, on_save, on_cancel, on_insert, on_update, on_delete, on_duplicate, selection_actions, visible_when, right, rights_from, run_query, call_api, call_plugin, call_action, navigate, download, follow, notify, ask_assistant, chain, param_binds, prompt_fields]
---

# Actions and lifecycle

A screen with a grid and a dialog covers the standard read and write flow. **Actions** and **lifecycle hooks** add everything else: run a query from a button, open another view from a row, call an API or a plugin after a save, refresh the grid after a delete.

They are set on the **Actions** stage of the [Screen Designer](./overview.md#designer), in its two sections **Actions** and **Row menu**, with the same action shapes everywhere. **Actions** lists the hooks, the toolbar buttons and the actions on several rows as folded groups, each with its count; a group opens on its actions, one per line (id, type, label, number of steps), with **Add action** below. **Row menu** lists the entries of the row's context menu the same way.

---

## Where actions fire \{#groups\}

<svg viewBox="0 0 1320 663" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="acl-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="acl-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="acl-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="acl-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="627" rx="14" fill="url(#acl-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="238" y="46" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">Screen Designer ·</text>
  <text x="349.1008" y="46" fill="#94a3b8" fontSize="11" fontFamily="ui-monospace, monospace">[screens.crm.customers]</text>
  <rect x="1017" y="32" width="64" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1049.0" y="46.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">✕ Cancel</text>
  <rect x="987" y="32" width="24" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="999.0" y="46.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⤡</text>
  <line x1="220" y1="64" x2="1100" y2="64" stroke="#1f2937" strokeWidth="1"/>
  <rect x="238.0" y="78" width="129.0" height="56" rx="8" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <rect x="246.0" y="86" width="14" height="14" rx="3" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="266.0" y="97" fill="#4a9eff" fontSize="7.6" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">WHAT IT IS</text>
  <text x="246.0" y="113" fill="#e2e8f0" fontSize="8.8" fontFamily="system-ui, sans-serif">Customers</text>
  <line x1="367.0" y1="106.0" x2="380.0" y2="106.0" stroke="#475569" strokeWidth="1.3" markerEnd="url(#acl-flow)"/>
  <rect x="381.0" y="78" width="129.0" height="56" rx="8" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <rect x="389.0" y="86" width="14" height="14" rx="3" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="409.0" y="97" fill="#4a9eff" fontSize="7.6" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DATA</text>
  <text x="389.0" y="113" fill="#e2e8f0" fontSize="8.8" fontFamily="system-ui, sans-serif">customers_get</text>
  <text x="389.0" y="125" fill="#94a3b8" fontSize="7.6" fontFamily="system-ui, sans-serif">3 save query(ies)</text>
  <line x1="510.0" y1="106.0" x2="523.0" y2="106.0" stroke="#475569" strokeWidth="1.3" markerEnd="url(#acl-flow)"/>
  <rect x="524.0" y="78" width="129.0" height="56" rx="8" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <rect x="532.0" y="86" width="14" height="14" rx="3" fill="rgba(50,215,75,0.10)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="552.0" y="97" fill="#4ade80" fontSize="7.6" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">GRID</text>
  <text x="532.0" y="113" fill="#e2e8f0" fontSize="8.8" fontFamily="system-ui, sans-serif">6 column(s)</text>
  <text x="532.0" y="125" fill="#94a3b8" fontSize="7.6" fontFamily="system-ui, sans-serif">3 filter(s) · 1 view(s)</text>
  <line x1="653.0" y1="106.0" x2="666.0" y2="106.0" stroke="#475569" strokeWidth="1.3" markerEnd="url(#acl-flow)"/>
  <rect x="667.0" y="78" width="129.0" height="56" rx="8" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <rect x="675.0" y="86" width="14" height="14" rx="3" fill="rgba(50,215,75,0.10)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="695.0" y="97" fill="#4ade80" fontSize="7.6" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RECORD FORM</text>
  <text x="675.0" y="113" fill="#e2e8f0" fontSize="8.8" fontFamily="system-ui, sans-serif">2 tab(s)</text>
  <text x="675.0" y="125" fill="#94a3b8" fontSize="7.6" fontFamily="system-ui, sans-serif">8 field(s)</text>
  <line x1="796.0" y1="106.0" x2="809.0" y2="106.0" stroke="#475569" strokeWidth="1.3" markerEnd="url(#acl-flow)"/>
  <rect x="810.0" y="78" width="129.0" height="56" rx="8" fill="rgba(168,85,247,0.12)" stroke="#c084fc" strokeWidth="1.2"/>
  <rect x="818.0" y="86" width="14" height="14" rx="3" fill="rgba(168,85,247,0.12)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="838.0" y="97" fill="#c084fc" fontSize="7.6" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ACTIONS</text>
  <text x="818.0" y="113" fill="#e2e8f0" fontSize="8.8" fontFamily="system-ui, sans-serif">1 toolbar action(s)</text>
  <text x="818.0" y="125" fill="#94a3b8" fontSize="7.6" fontFamily="system-ui, sans-serif">2 in the row menu · 1 on s…</text>
  <line x1="939.0" y1="106.0" x2="952.0" y2="106.0" stroke="#475569" strokeWidth="1.3" markerEnd="url(#acl-flow)"/>
  <rect x="953.0" y="78" width="129.0" height="56" rx="8" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <rect x="961.0" y="86" width="14" height="14" rx="3" fill="rgba(255,159,10,0.10)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="981.0" y="97" fill="#fb923c" fontSize="7.6" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">OUTPUT</text>
  <text x="961.0" y="113" fill="#e2e8f0" fontSize="8.8" fontFamily="system-ui, sans-serif">the grid's own export</text>
  <rect x="238" y="146" width="123" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="239" y="147" width="57" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="267.5" y="160.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Actions</text>
  <line x1="297" y1="151" x2="297" y2="163" stroke="#334155" strokeWidth="1"/>
  <text x="329.0" y="160.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Row menu</text>
  <text x="238" y="192" fill="#64748b" fontSize="8.2" fontFamily="system-ui, sans-serif">Dialog hooks — fire while the form is open (on_load / on_save / on_cancel)</text>
  <rect x="238" y="200" width="844" height="26" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="216.3" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">›</text>
  <text x="264" y="216.3" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">On load (action chain)</text>
  <text x="1070" y="216.3" fill="#94a3b8" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">0</text>
  <rect x="238" y="231" width="844" height="26" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="247.3" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">›</text>
  <text x="264" y="247.3" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">On save (action chain)</text>
  <text x="1070" y="247.3" fill="#94a3b8" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">1</text>
  <rect x="238" y="262" width="844" height="26" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="278.3" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">›</text>
  <text x="264" y="278.3" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">On cancel (action chain)</text>
  <text x="1070" y="278.3" fill="#94a3b8" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">0</text>
  <text x="238" y="309" fill="#64748b" fontSize="8.2" fontFamily="system-ui, sans-serif">Toolbar — buttons above the table (run independently, no row context)</text>
  <rect x="238" y="317" width="844" height="26" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="333.3" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">▾</text>
  <text x="264" y="333.3" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Screen actions</text>
  <text x="1070" y="333.3" fill="#94a3b8" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">1</text>
  <rect x="250" y="346" width="820" height="34" rx="6" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="262" y="367" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">▤</text>
  <text x="278" y="361" fill="#e2e8f0" fontSize="8.8" fontFamily="ui-monospace, monospace">export_selection</text>
  <text x="373.296" y="361" fill="#94a3b8" fontSize="8.2" fontFamily="system-ui, sans-serif">run_query · Export selection</text>
  <text x="278" y="374" fill="#64748b" fontSize="7.6" fontFamily="system-ui, sans-serif">1 step</text>
  <text x="1060" y="367" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">›</text>
  <rect x="250" y="386" width="79" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="289.5" y="400.5" fill="#94a3b8" fontSize="8.6" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Add action</text>
  <text x="238" y="432" fill="#64748b" fontSize="8.2" fontFamily="system-ui, sans-serif">Row hooks — fire after a row is inserted / updated / deleted</text>
  <rect x="238" y="440" width="844" height="26" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="456.3" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">›</text>
  <text x="264" y="456.3" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">On several rows (ticked)</text>
  <text x="1070" y="456.3" fill="#94a3b8" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">1</text>
  <rect x="238" y="471" width="844" height="26" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="487.3" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">›</text>
  <text x="264" y="487.3" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">On insert (row hook)</text>
  <text x="1070" y="487.3" fill="#94a3b8" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">0</text>
  <rect x="238" y="502" width="844" height="26" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="518.3" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">›</text>
  <text x="264" y="518.3" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">On update (row hook)</text>
  <text x="1070" y="518.3" fill="#94a3b8" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">0</text>
  <rect x="238" y="533" width="844" height="26" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="549.3" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">›</text>
  <text x="264" y="549.3" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">On delete (row hook)</text>
  <text x="1070" y="549.3" fill="#94a3b8" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">0</text>
  <rect x="238" y="564" width="844" height="26" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="580.3" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">›</text>
  <text x="264" y="580.3" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">On duplicate (row hook)</text>
  <text x="1070" y="580.3" fill="#94a3b8" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">0</text>
  <line x1="220" y1="605" x2="1100" y2="605" stroke="#1f2937" strokeWidth="1"/>
  <rect x="1027" y="615" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1054.5" y="629.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Save</text>
  <rect x="954" y="615" width="65" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="986.5" y="629.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">✕ Cancel</text>
  <rect x="20" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Two sections</text>
  <text x="30" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Actions · Row menu</text>
  <line x1="200" y1="157.0" x2="238" y2="157" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acl-arrow)"/>
  <rect x="20" y="227" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="242" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Dialog hooks</text>
  <text x="30" y="255" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">load · save · cancel</text>
  <line x1="200" y1="244.0" x2="238" y2="244" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acl-arrow)"/>
  <rect x="20" y="313" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="328" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Toolbar buttons</text>
  <text x="30" y="341" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">no row context</text>
  <line x1="200" y1="330.0" x2="238" y2="330" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acl-arrow)"/>
  <rect x="20" y="498" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="513" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Row hooks</text>
  <text x="30" y="526" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">after a write, grid or dialog</text>
  <line x1="200" y1="515" x2="238" y2="515" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acl-arrow)"/>
  <rect x="1120" y="227" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="242" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Count per list</text>
  <text x="1130" y="255" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a click opens the list</text>
  <line x1="1120" y1="244.0" x2="1074" y2="244" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acl-arrow)"/>
  <rect x="1120" y="346" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="361" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">One action per line</text>
  <text x="1130" y="374" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">id · type · label; › to edit</text>
  <line x1="1120" y1="363.0" x2="1064" y2="363" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acl-arrow)"/>
  <rect x="1120" y="560" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="575" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">On duplicate</text>
  <text x="1130" y="588" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">instead of on insert</text>
  <line x1="1120" y1="577" x2="1074" y2="577" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acl-arrow)"/>
  <rect x="1120" y="436" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="451" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ticked rows</text>
  <text x="1130" y="464" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a button per action</text>
  <line x1="1120" y1="453" x2="1074" y2="453" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acl-arrow)"/>
</svg>

| Group | Lists | When they fire | `source` reads from |
|---|---|---|---|
| **Dialog hooks** | `on_load` | Once the dialog has loaded the row (edit) or seeded the defaults (add) — and again when **Duplicate** turns the record into a new one. | The form; on an existing record, its values from the start. |
| | `on_save` | After the dialog's main insert or update succeeds. | The form at save time. |
| | `on_cancel` | When the dialog is closed without saving, before it closes; an error keeps it open. | The form. |
| **Toolbar** | `actions` | Each entry is a button above the grid. | No row: the screen's parameters and filters as last run (a list picked at the top, a company); prompt values under `INPUT.<name>`. |
| **On several rows** | `selection_actions` | Each entry is a button above the grid once rows are ticked; it runs once for the ticked rows it applies to. | `SELECTION.keys`, `SELECTION.rows`, `SELECTION.count` — see [Actions on several rows](#selection); the screen's parameters as for the toolbar. |
| **Row hooks** | `on_insert`, `on_update`, `on_delete` | After the write succeeds — from the dialog or from grid editing. | The new row, or the deleted row. |
| | `on_duplicate` | When a row duplicated with the dialog's **Duplicate** is saved, instead of `on_insert`. | The new row, and the source row under `SOURCE_<column>`. |
| **Row menu** *(own section)* | `row_menu` | Each entry is a menu item on a row: right-click, or the **⋮** of the bar a hovered row shows ([The row's bar](#drill)). | The clicked row. |

**`on_load` and Duplicate.** *Duplicate* turns the record into a new one in the same form: the opening actions run again for the copy, as for a form opened to add — a value they fetch for a new record (an identifier asked of another system) is fetched again for the copy instead of being left blank. On an existing record, the actions see that record's values as soon as they run: an action that tests whether a field is empty answers *no* on a record being edited, and does not replace its key.

Hooks run their list in order and stop at the first error, unless an action has **stop_on_error** off. A toolbar or row-menu entry runs as one action: to run several steps from one button, use a `chain`.

For a left click on a row, use the **row-click** settings of the *What it is* stage (`row_click_screen` with `row_click_binds`, or `row_click_route`).

---

## Actions on several rows \{#selection\}

Some work is done on a batch: resend the rejected invoices, close several requests, export a selection. In the Actions section, the list **On several rows (ticked)** (the first under the row hooks, saved as `selection_actions`) holds those actions, with the same shapes as the toolbar's.

With one action there, the grid shows a box to tick on each row, and one in the heading that ticks every row the search and the filters leave (on every page). Once rows are ticked, the toolbar says how many (**3 selected**, **Clear** to untick them) and shows one button per action, with the number of ticked rows it applies to.

<svg viewBox="0 0 1200 372" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="acls-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="acls-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="acls-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="acls-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="326" rx="14" fill="url(#acls-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Invoices</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">The invoices sent to the platform, with their state.</text>
  <rect x="240" y="82" width="118" height="24" rx="6" fill="rgba(74,158,255,0.08)" stroke="rgba(74,158,255,0.35)" strokeWidth="1"/>
  <text x="250" y="98" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">3 selected</text>
  <text x="348" y="98" fill="#4a9eff" fontSize="9.5" textAnchor="end" fontFamily="system-ui, sans-serif">Clear</text>
  <rect x="368" y="83" width="85" height="22" rx="5" fill="url(#acls-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="410.5" y="97.5" fill="#e2e8f0" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">⚡ Resend (2)</text>
  <rect x="461" y="83" width="69" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="495.5" y="97.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Add row</text>
  <rect x="780" y="83" width="180" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="790" y="97.5" fill="#475569" fontSize="9.5" fontFamily="system-ui, sans-serif">Search…</text>
  <rect x="240" y="120" width="720" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="137.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif"></text>
  <text x="284" y="137.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">INVOICE</text>
  <text x="414" y="137.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CUSTOMER</text>
  <text x="574" y="137.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">STATUS</text>
  <text x="724" y="137.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">AMOUNT</text>
  <text x="844" y="137.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DATE</text>
  <rect x="240" y="152" width="720" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="168.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif"></text>
  <text x="284" y="168.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">INV-1042</text>
  <text x="414" y="168.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">ACME</text>
  <rect x="574" y="157.0" width="56" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="602.0" y="168.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Rejected</text>
  <text x="724" y="168.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1 250.00</text>
  <text x="844" y="168.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">24/10/2026</text>
  <rect x="240" y="182" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="198.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif"></text>
  <text x="284" y="198.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">INV-1043</text>
  <text x="414" y="198.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Beta SARL</text>
  <rect x="574" y="187.0" width="56" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="602.0" y="198.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Rejected</text>
  <text x="724" y="198.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">830.50</text>
  <text x="844" y="198.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">24/10/2026</text>
  <rect x="240" y="212" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="228.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif"></text>
  <text x="284" y="228.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">INV-1044</text>
  <text x="414" y="228.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">ACME</text>
  <rect x="574" y="217.0" width="37" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="592.5" y="228.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Sent</text>
  <text x="724" y="228.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">2 410.00</text>
  <text x="844" y="228.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">23/10/2026</text>
  <rect x="240" y="242" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="258.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif"></text>
  <text x="284" y="258.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">INV-1045</text>
  <text x="414" y="258.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Beta SARL</text>
  <rect x="574" y="247.0" width="37" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="592.5" y="258.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Sent</text>
  <text x="724" y="258.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">96.00</text>
  <text x="844" y="258.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">23/10/2026</text>
  <rect x="240" y="272" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="288.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif"></text>
  <text x="284" y="288.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">INV-1046</text>
  <text x="414" y="288.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">ACME</text>
  <rect x="574" y="277.0" width="37" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="592.5" y="288.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Paid</text>
  <text x="724" y="288.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">4 020.00</text>
  <text x="844" y="288.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">22/10/2026</text>
  <rect x="250" y="127.5" width="13" height="13" rx="3" fill="#4a9eff" stroke="#4a9eff" strokeWidth="1.4"/>
  <line x1="253.5" y1="134" x2="259.5" y2="134" stroke="#ffffff" strokeWidth="1.7"/>
  <rect x="250" y="158.5" width="13" height="13" rx="3" fill="#4a9eff" stroke="#4a9eff" strokeWidth="1.4"/>
  <path d="M253,165.3 L255.6,167.9 L260.2,162.3" fill="none" stroke="#ffffff" strokeWidth="1.7"/>
  <rect x="250" y="188.5" width="13" height="13" rx="3" fill="#4a9eff" stroke="#4a9eff" strokeWidth="1.4"/>
  <path d="M253,195.3 L255.6,197.9 L260.2,192.3" fill="none" stroke="#ffffff" strokeWidth="1.7"/>
  <rect x="250" y="218.5" width="13" height="13" rx="3" fill="#4a9eff" stroke="#4a9eff" strokeWidth="1.4"/>
  <path d="M253,225.3 L255.6,227.9 L260.2,222.3" fill="none" stroke="#ffffff" strokeWidth="1.7"/>
  <rect x="250" y="248.5" width="13" height="13" rx="3" fill="none" stroke="#475569" strokeWidth="1.4"/>
  <rect x="250" y="278.5" width="13" height="13" rx="3" fill="none" stroke="#475569" strokeWidth="1.4"/>
  <rect x="240" y="242" width="720" height="26" rx="6" fill="none" stroke="#4a9eff" strokeOpacity="0.5" strokeWidth="1"/>
  <rect x="244" y="244" width="104" height="22" rx="6" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <rect x="248" y="246" width="26" height="18" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="261" y="259" fill="#cbd5e1" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">⋮</text>
  <rect x="280" y="246" width="26" height="18" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="293" y="259" fill="#94a3b8" fontSize="10.5" textAnchor="middle" fontFamily="system-ui, sans-serif">↗</text>
  <rect x="312" y="246" width="26" height="18" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="325" y="259" fill="#94a3b8" fontSize="10.5" textAnchor="middle" fontFamily="system-ui, sans-serif">✓</text>
  <line x1="240" y1="308" x2="960" y2="308" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="326" fill="#64748b" fontSize="8.8" fontFamily="system-ui, sans-serif">Right-click a row: the same menu · a box in the heading ticks every row the search and filters leave</text>
  <rect x="20" y="84" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="99" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ticked rows</text>
  <text x="30" y="112" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">how many · Clear unticks</text>
  <line x1="200" y1="101.0" x2="240" y2="94" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acls-arrow)"/>
  <rect x="20" y="168" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="183" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A box per row</text>
  <text x="30" y="196" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the screen's key columns</text>
  <line x1="200" y1="185.0" x2="250" y2="168" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acls-arrow)"/>
  <rect x="20" y="238" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="253" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The hovered row's bar</text>
  <text x="30" y="266" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">⋮ the menu, then icon actions</text>
  <line x1="200" y1="255.0" x2="246" y2="255" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acls-arrow)"/>
  <rect x="1000" y="60" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="75" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">One button per action</text>
  <text x="1010" y="88" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">(2) = rows it applies to</text>
  <line x1="1000" y1="77.0" x2="413" y2="83" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acls-arrow)"/>
  <rect x="1000" y="180" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="195" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Offered when</text>
  <text x="1010" y="208" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">STATUS = Rejected: 2 of 3</text>
  <line x1="1000" y1="197.0" x2="600" y2="170" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acls-arrow)"/>
  <rect x="1000" y="248" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="263" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Icon actions</text>
  <text x="1010" y="276" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">only those offered on the row</text>
  <line x1="1000" y1="265.0" x2="348" y2="255" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acls-arrow)"/>
</svg>

- **The rows an action applies to.** An action with an **Offered when** rule ([below](#offered)) counts only the ticked rows where it holds: with three rows ticked, two of them rejected, *Resend* reads **Resend (2)**. An action that applies to none of the ticked rows shows no button.
- **One run for the batch.** The action runs once, not once per row. Its steps read the ticked rows it applies to:

  | Value | What it holds |
  |---|---|
  | `SELECTION.keys` | The rows' key columns, as JSON (`[{"DOC": 1042, "DCT": "RI"}, …]`) — for a function or an endpoint that takes the batch in one call. |
  | `SELECTION.rows` | The rows themselves — the list a `loop` step runs over. |
  | `SELECTION.count` | How many rows — in a confirmation: `Resend {SELECTION.count} invoices?`. |

- **Ticks and rows read again.** A row is ticked by its key, so a sort or a filter of the grid keeps the ticks. Once the action has run, the list is read again and the ticks go.
- **Key columns needed.** The boxes need the screen's key columns (stage *Grid*, the columns marked as key): a screen without a key shows no box.

---

## Which actions a user is offered \{#offered\}

### On some rows only

Every action takes **Offered when** (saved as `visible_when`): conditions on the row, each a column equal to a value or to one of several (`STATUS` = `Rejected`, or `STATUS` in `9904`, `9907`). A row-menu entry is shown only on the rows where every condition holds — the menu of a paid invoice does not offer *Resend* —, an icon button of the [row's bar](#drill) likewise, and an [action on several rows](#selection) counts only those rows. Without a condition, the action is offered on every row. A rule the data source knows better than a list of values is best given by the source as a column of its own (`CAN_RESEND` = `Y`).

### To who may run them

A toolbar button, a row-menu entry, an action on several rows or a button of a record form's tab that calls a function of an application (`call_plugin`, `follow`) or an API endpoint (`call_api`) is shown only to a user who holds its permission — `plugin:<function>`, `api:<connector>:<endpoint>`. For a chain, a condition or a loop, every step's permission is needed. A user without it does not see the action at all, instead of a button that would only answer a refusal. On a role, the screen's menu entry given in *read and change* gives what its actions need — see [Roles and permissions](../secure/roles-and-permissions.md).

An action that [asks the assistant](#ask-assistant) needs the chat's own permission (`ai:chat`), and is offered only while the installation's assistant is on and has its key: elsewhere it is not drawn, whoever the user.

### By the rights the application grants \{#rights\}

An application that keeps its own rights — the actions a user's role allows there — tells them to the screen. The screen names the function that answers them (**Rights from**, on the *What it is* stage — see [The Screen Designer](./overview.md#from-the-application)), and each action that needs one names it in its **Right** field (`invoice.resend`):

- the action is offered only to a user the application grants that right — on the toolbar, in the row menu, on several rows or in a form tab — a superuser included: the rights are the application's;
- adding, changing and deleting a record follow the same rule with **Right to add**, **Right to change** and **Right to delete**: without the right, the grid offers no *Add*, no change, no *Delete*;
- the rights are asked again after a minute; when they cannot be read, everything that asks one is hidden;
- the assistant, running a screen's action for the user, is refused the same actions.

An action whose **Right** is blank is offered as before, and a screen without **Rights from** asks no right at all.

### In the reader's language

The label, a confirmation's question and its confirm button, a message, a question to the assistant, a follow window's title and its stop question each take a text per language (the **In the other languages** block of the action's editor), and the user reads them in his language — see [The label in other languages](#translations).


---

## Action types \{#types\}

Every action has an **id** (unique in its list, also its key in a chain's context), a **label** (button caption), its label in the other languages ([In the other languages](#translations)), **stop_on_error**, an optional **Icon** (a row action with an icon is also a one-click button of the [row's bar](#drill)), **Offered when** ([on some rows only](#offered)) and **Right** ([the rights the application grants](#rights)).

| Type | What it does | Main fields |
|---|---|---|
| **`run_query`** | Runs a query of a connector, read or write. | `connector`, `query`, `param_binds`, `bind_result` |
| **`call_api`** | Calls an endpoint of an API connector. | `connector`, `endpoint`, `param_binds`, `bind_result` |
| **`call_plugin`** | Calls a server-side Python function (`module:function`), the same entry points Nomaflow runs as steps. | `callable`, `param_binds`, `bind_result` |
| **`call_action`** | Runs a [service](#shared) by its id. | `ref`, `param_binds` |
| **`navigate`** | Opens another view: a screen (`screen`) or a query (`to`), with `param_binds` passed as its parameters — or, with **Open its form**, the screen's record form ([below](#record)). | `connector`, `screen` or `to`, `param_binds`, `inline`, `record` |
| **`open_url`** | Opens an external address — another application on the row's record. | `url`, `new_tab` |
| **`set_field`** | Writes a value into a form field. | `target`, `value` or `source` |
| **`confirm`** | Asks for confirmation; **Cancel** stops the chain. The message is filled like an `open_url` template (`{COLUMN}`, `{INPUT.x}`, built-ins), not encoded: `Reset the password of {INPUT.user} on #POOL#?`. | `message`, `confirm_label`, `cancel_label`, `message_l`, `confirm_l` |
| **`notify`** | Shows a message, filled the same way — as a passing message in its tone, or in a panel to read ([below](#notify)). | `message`, `tone` (`info` / `ok` / `warn` / `error`), `panel`, `message_l` |
| **`send_notification`** | Fires a notification rule of type *action* (e-mail, portal…). | `rule`, `param_binds` |
| **`refresh`** | Reloads the grid. | — |
| **`download`** | Hands a text to the user as a file — what an earlier step returned or a column of the row ([below](#download)). | `source`, `filename`, `content_type` |
| **`follow`** | Follows a long job an earlier step started, in a progress window ([below](#follow); on a dashboard card: [Buttons on a card](../../dashboards.md#card-actions)). | `callable`, `param_binds`, `cancel_callable`, `cancel_message`, `title`, `every_ms` |
| **`ask_assistant`** | Opens the assistant's chat on a question filled from the row ([below](#ask-assistant)). Ends the chain. | `question`, `question_l`, `send` |

`bind_result` keeps the rows (or the response) of the step in the chain's context, so that a later step reads them with `source = "<id>.first_row.<COLUMN>"`.

### Open an external address \{#open-url\}

An **`open_url`** action opens another application on the record at hand — the JD Edwards form of an address book entry, a ticket in a help desk. It can sit in a row menu, on the toolbar, in a dialog tab, behind a drill column or in a chain, and can ask for values first.

- **`url`** is a template: `{COLUMN}` takes the value of a column of the row, a field of the form, a value asked for, or a step of the chain — `{step.first_row.X}` —, encoded for an address; `#LOGIN_USER#` and the other built-ins are filled too. `https://helpdesk.example.com/tickets?customer={CUSTOMER_ID}`.
- An address that differs from one install to the next is written `#URL.NAME#` at the start: `#URL.JDE_WEB#/ShortcutLauncher?OID=P01012_W01012A&…`. Each install sets the address once, in [App → External addresses](../settings-app.md#external-urls); without it, the action opens nothing.
- **`new_tab`**: on by default. Off, an address of the application — one of its pages (`/app/<app>/<page>?…`) or a screen (`/screen/<app>/<id>?…`) — opens in place over the screen, as an in-place drill: the bar above it reads *Back · the screen › the page*, and **Back** returns to the screen as it was left (its rows, its picked record, its filters). Another address replaces the page.

Only `http://`, `https://` addresses and paths of this server are opened; anything else is refused when the configuration loads, and checked again on the filled address. A row menu whose only action is an `open_url` fires it from the row handle.

### The row's bar and drill-downs \{#drill\}

A screen with row-menu actions keeps them where the eye is. On the hovered row, a small bar appears at the visible left edge of the grid — even when a wide grid is scrolled sideways:

- **⋮** (*Row actions*) opens the whole row menu, under the button and towards the right; with a single `navigate` or `open_url` action, the bar shows a return arrow instead, which fires it at once (its tooltip is the action's label);
- then one button per row action that has an **Icon**, among those offered on that row — one click to move a line up or down, to open, to resend; the menu keeps them all.

A right-click anywhere on the row opens the same menu, kept inside the window (to the left or above when it would cross an edge). The menu's entries show their label only; a row where no action is offered says *Nothing to do on this row.* On a touch screen, without hover, only the **⋮** is shown, faint.

**Link cells.** A column's **drill** setting (Liberty Next → Screens → Screens, stage *Grid*, column, tab *Display*) names a `navigate` action of the row menu: the value shows as a link that fires it for the row — the customer code opens the customer, with no menu to open. A screen whose row menu holds a single `navigate` action does it by itself on its first key column. A wrong action name is refused when the configuration loads.

**Where the target opens.** By default, a `navigate` action opens its target in a new tab. With **Drill-downs open inside the current tab** in [Liberty Next → Administer → App](../settings-app.md#display), it opens as a panel inside the current tab, over the grid: a breadcrumb names each level, **Back** returns to the one before, and the grid behind keeps its rows and filters. A drill from the panel nests the same way. An action decides for itself with `inline = true` (panel) or `inline = false` (new tab), set in `screens.toml`.

### Open another screen's record form \{#record\}

A `navigate` action with **Open its form** (saved as `record`; a target **screen** is required) opens that screen's record form over the current screen, instead of its list: the values handed over find the record — the customer of an order, the address of a supplier — and the form opens on it, ready to edit; when none is found, it opens on a new record, the values handed over already filled. One related record is edited in one step, and the screen behind stays as it was. In the action designer: *Open its form*.

### Hand a file to the user \{#download\}

A **`download`** step (*Download a file*) hands a text to the user as a file:

| Field | Role |
|---|---|
| **Text taken from** (`source`) | Where the text is: a column of the row, a field of the form, or what an earlier step returned (`convert.first_row.xml` — a function that converts a document, an endpoint that answers an export). |
| **File name** (`filename`) | A template like a message's: `{DOC}_{DCT}.xml`, `{convert.first_row.name}`. |
| **Kind of file** (`content_type`) | The media type: `application/xml`, `text/csv`… (`text/plain` by default). |

An empty text stops the chain with an error, rather than handing over an empty file that could pass for the real one.

### Messages: their tone, or a panel to read \{#notify\}

A **`notify`** step shows its message in its tone (**Shown as**: information, success, warning, error). When a chain says several things, they are shown together in the strongest tone among them: a chain whose last step reports a warning ends on a warning, not on a success. An action that only opens a page or a screen (`navigate`, `open_url`) says nothing when the user comes back.

**Read in a panel** (`panel`) shows the text in a dialog instead of a passing message, laid out as Markdown (headings, lists, tables) and titled by the action's label — for a long answer: what a dry run would do, a check's report. The chain goes on once the panel is closed.

### Follow a long job \{#follow\}

A **`follow`** step (*Follow a job*) follows a job an earlier step started — a resend of every rejected invoice, an upgrade — until it ends. A window shows its progress: a bar, how many are processed, succeeded and failed, and the line where it stands.

| Field | Role |
|---|---|
| **State function** (`callable`) | The application's function that says where the job stands — its state (`queued`, `running`, `succeeded`, `failed`, `cancelled`) and, when it can, `total`, `processed`, `succeeded`, `failed`, a `summary` line, an `error`; read again until the job ends. |
| **Values passed** | Its arguments — the job's id from the step that started it (`start.first_row.job_id`). |
| **Stop function** (`cancel_callable`) | The function that asks the job to stop; without it, no **Cancel** button. |
| **Question before stopping** | Asked before the job is stopped (*Stop this job?* by default). |
| **Window title** | The window's title; blank: the action's label. |
| **Read every (ms)** | How often the state is read again (1,500 by default). |

**Run in background** closes the window: the job goes on, is still followed, and a message says when it ends; on a dashboard, the card that started it shows it and opens the window again ([Buttons on a card](../../dashboards.md#card-actions)). The last state is kept under the step's id (`<id>.first_row`) for the following steps; a job that failed is reported as an error.

### Ask the assistant about a row \{#ask-assistant\}

An **`ask_assistant`** step (*Ask the assistant*) opens the [assistant](../../ai-assistant.md)'s chat on a question about the record at hand — an error to understand, a conflict to explain. It sits in a row menu (usually its last entry), on the toolbar, on several rows, among a form tab's buttons or on a [dashboard card](../../dashboards.md#card-actions).

| Field | Role |
|---|---|
| **Question** (`question`) | A template filled like a message: `{COLUMN}` takes a column of the row or a field of the form, `{INPUT.x}` a value asked first, `{step.first_row.X}` what an earlier step returned, `#POOL#` and the other built-ins too — `Help me understand this error: rule {RULE}, message {MESSAGE}, document {DOC} {DCT}`. A line left empty by a missing value is dropped. |
| **Send at once** (`send`) | On by default: the question is sent as soon as the chat opens. Off: it waits in the chat's input, for the user to complete and send. |
| **In the other languages** | The question per language (`question_l`), beside the label: the user asks in his own language. |

The question opens a **new conversation** — the one under way stays in the chat's history — and travels with the page's context like any question: the screen, its filters, the row clicked. While an answer is still coming, nothing is interrupted: the question waits in the input. The step ends the chain, as an opened page does: the user's attention moves to the chat.

The entry is offered only to a user who may chat (`ai:chat`), on an installation whose assistant is on; in the [reader view](./views.md#reader), a button that asks the assistant shows its mark (✦) when it names no icon of its own. When the assistant itself runs a screen's action for the user, it skips this step: only a browser opens the chat.

### Composite types

| Type | What it does |
|---|---|
| **`chain`** | A list of steps run in order, sharing one context. |
| **`if`** | Runs `then_steps` or `else_steps` depending on a condition: a `source`, an operator (`equals`, `not_equals`, `has_rows`, `no_rows`, `truthy`, `falsy`, `greater_than`, `less_than`) and a `value`. |
| **`loop`** | Runs `steps` once per item of a list taken from the context (typically the rows of an earlier step). |
| **`return`** | Copies values of the context back into the form's fields — at the end of a chain, to show computed values. |

**Wrap in chain** puts an existing action inside a `chain`, to add steps around it.

---

## Values passed to an action \{#binds\}

`run_query`, `call_api`, `call_plugin`, `call_action`, `navigate` and `send_notification` take a list of `param_binds`: for each parameter of the target, a fixed **value**, or a **source** read at call time — a column of the row, a form field, `INPUT.<name>`, `<step>.first_row.<COLUMN>`, or a built-in such as `#LOGIN_USER#` / `#SYSDATE#` — with an optional **default**. See [Parameter binding](../queries/parameter-binding.md).

In the action editor, the list reads **Values passed**. Each line names the parameter, then **Fixed** — a value written there — or **Taken from** — picked among the record's columns, what the service received, what an earlier step returned, or the signed-in user / today —, with **a value to use when that one is empty**. Without any line: *Nothing is passed: it runs without any value.*

### Prompt before running \{#prompt\}

`run_query`, `call_api`, `call_plugin`, `call_action`, `navigate` and `chain` can open a small form **before** they run:

| Field | Role |
|---|---|
| **prompt_fields** | The inputs to ask for — each with its name, label, dictionary entry, default, required / hidden / read-only flags and conditions. |
| **prompt_title** (and its texts in the other languages) | The window's title; defaults to the action's label. |
| **prompt_cols** | Number of columns of the form (2 by default). |

A field's **Default value** may name a day relative to today: `today`, `today-7`, `today+30` — the field opens on that day (a check's first day a week back, a due date a month ahead). A tick box says **Yes** or **No** beside it, so that a question such as *Only say what it would do* reads right.

A field with a list — an enum or a lookup — that is not required offers an empty choice. **Empty choice** (`empty_label`) says what a blank means there — *Every company* —, and **Empty choice translations** (`empty_label_l`) says it in the other languages; left blank, the empty choice reads the list's own description, else *(none)*.

The values entered are available as `INPUT.<name>` to the action and to every later step of the same chain. **Cancel** stops the chain without an error.

### The label in other languages \{#translations\}

The action's editor shows the fields of its type — in two tabs, **General** and **Prompt**, when the action can ask values first. Under the texts of a tab, the **In the other languages** block gives them in each other language: one line per language, one box per text of the tab — the label, a confirmation's question and its confirm button, a message, a question to the assistant, a follow window's title and its stop question. An empty box shows, greyed, the text as written; left blank, that text is what the user reads (*Left blank, the text above is shown.*). The prompt's title is given the same way on the **Prompt** tab.

The block offers the languages of the interface, plus any the action already carries. With one other language it stays open; with several, it starts folded and its heading says how many texts are given (*3 of 8 given*) — a click opens it.

The label read by the user follows his language wherever the action shows: a row-menu entry, a toolbar or tab button, a step of a chain; the confirmation, the message or the window read in his language too. The texts are saved as before (`l`, `message_l`, `confirm_l`, `question_l`…).

<svg viewBox="0 0 1200 490" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="aclt-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="aclt-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="aclt-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="aclt-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="454" rx="14" fill="url(#aclt-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Row context menu</text>
  <rect x="936" y="32" width="24" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="948.0" y="46.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">✕</text>
  <line x1="220" y1="64" x2="980" y2="64" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="86" fill="#4a9eff" fontSize="9.5" fontFamily="ui-monospace, monospace">Row context menu</text>
  <text x="342.24" y="86" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">›  Ask the assistant</text>
  <text x="240" y="108" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TYPE</text>
  <rect x="240" y="113" width="720" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="127.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif"></text>
  <text x="250" y="127.5" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">ask_assistant</text>
  <text x="334.57" y="127.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Ask the assistant</text>
  <text x="948" y="127.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">▾</text>
  <text x="240" y="150" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ID</text>
  <rect x="240" y="155" width="354.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="169.5" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">ask</text>
  <text x="606.0" y="150" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LABEL</text>
  <rect x="606.0" y="155" width="354.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="616.0" y="169.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Ask the assistant</text>
  <text x="240" y="192" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RIGHT</text>
  <rect x="240" y="197" width="354.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="211.5" fill="#475569" fontSize="9.5" fontFamily="system-ui, sans-serif">e.g. invoice.resend</text>
  <text x="606.0" y="192" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">OFFERED WHEN</text>
  <rect x="606.0" y="197" width="354.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="616.0" y="211.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">STATUS = Rejected</text>
  <text x="240" y="234" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">QUESTION</text>
  <rect x="240" y="239" width="720" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="253.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Why was invoice &#123;DOC&#125; &#123;DCT&#125; rejected, and what should I do? Status: &#123;STATUS&#125;. Message: &#123;MESSAGE&#125;.</text>
  <text x="240" y="273" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">What the assistant is asked; a column of the row is written in braces: &#123;NAME&#125;.</text>
  <text x="240" y="288" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SEND AT ONCE</text>
  <rect x="240" y="299" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M242.5,304.5 L244.8,306.8 L248.8,302" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="257" y="308" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">enabled</text>
  <text x="240" y="326" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">Off: the question waits in the chat for the user to complete and send it.</text>
  <rect x="240" y="340" width="720" height="74" rx="8" fill="none" stroke="#334155" strokeWidth="1" strokeDasharray="4 3"/>
  <text x="252" y="357" fill="#94a3b8" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">IN THE OTHER LANGUAGES</text>
  <text x="391.7584" y="357" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Left blank, the text above is shown.</text>
  <text x="252" y="392" fill="#cbd5e1" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">French</text>
  <text x="330" y="373" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">Label</text>
  <rect x="330" y="378" width="304.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="340" y="392.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Demander à l’assistant</text>
  <text x="644.0" y="373" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">Question</text>
  <rect x="644.0" y="378" width="304.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="654.0" y="392.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Pourquoi la facture &#123;DOC&#125; &#123;DCT&#125; a-t-elle été rejetée, et que faire ?</text>
  <line x1="220" y1="428" x2="980" y2="428" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="440" width="94" height="22" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="287.0" y="454.5" fill="#f87171" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Delete action</text>
  <rect x="342" y="440" width="94" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="389.0" y="454.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Wrap in chain</text>
  <rect x="900" y="440" width="60" height="22" rx="5" fill="url(#aclt-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="930.0" y="454.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Close</text>
  <rect x="20" y="112" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="127" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Kind of step</text>
  <text x="30" y="140" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">its fields follow</text>
  <line x1="200" y1="129.0" x2="240" y2="124" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#aclt-arrow)"/>
  <rect x="20" y="196" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Right</text>
  <text x="30" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">granted by the application</text>
  <line x1="200" y1="213.0" x2="240" y2="210" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#aclt-arrow)"/>
  <rect x="20" y="280" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="295" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Question</text>
  <text x="30" y="308" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">&#123;COLUMN&#125; filled from the row</text>
  <line x1="200" y1="297.0" x2="240" y2="272" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#aclt-arrow)"/>
  <rect x="20" y="370" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="385" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">In the other languages</text>
  <text x="30" y="398" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">one line per language</text>
  <line x1="200" y1="387.0" x2="240" y2="380" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#aclt-arrow)"/>
  <rect x="1000" y="188" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="203" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Offered when</text>
  <text x="1010" y="216" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">only on some rows</text>
  <line x1="1000" y1="205.0" x2="960" y2="212" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#aclt-arrow)"/>
  <rect x="1000" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Send at once</text>
  <text x="1010" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">off: left in the chat's input</text>
  <line x1="1000" y1="307.0" x2="300" y2="304" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#aclt-arrow)"/>
  <rect x="1000" y="370" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="385" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Label and question</text>
  <text x="1010" y="398" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">blank: the text as written</text>
  <line x1="1000" y1="387.0" x2="950" y2="392" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#aclt-arrow)"/>
</svg>

---

## Services \{#shared\}

An action used by several screens is defined once as a **service**, in **Liberty Next → Logic → Services**: an id, a label, a description, declared inputs and its steps (the same action types), drawn as a flow in the service designer — see [Services](../services.md).

A screen runs it with `call_action`: `ref` names the service (the field reads *Shared action*), and its `param_binds` fill the service's `INPUT.<param>` values.

---

## Examples

### Recompute, then reload the grid

```toml
[[screens.crm.customers.actions]]
type  = "chain"
id    = "recompute"
label = "Recompute balances"
steps = [
  { type = "run_query", id = "compute", connector = "crm", query = "compute_balances" },
  { type = "refresh",   id = "reload" },
  { type = "notify",    id = "done", message = "Balances recomputed.", tone = "ok" },
]
```

### Confirm before deleting

```toml
[[screens.crm.customers.row_menu]]
type  = "chain"
id    = "delete_customer"
label = "Delete customer"
steps = [
  { type = "confirm", id = "ask", message = "Delete this customer and its deals?", confirm_label = "Delete" },
  { type = "run_query", id = "delete", connector = "crm", query = "customers_delete",
    param_binds = [{ param = "CUSTOMER_ID", source = "CUSTOMER_ID" }] },
  { type = "refresh", id = "reload" },
]
```

**Cancel** on the confirmation stops the chain: nothing is deleted.

### Resend the ticked invoices

```toml
[[screens.billing.invoices.selection_actions]]
type  = "chain"
id    = "resend"
label = "Resend"
visible_when = [{ field = "STATUS", value = "Rejected" }]
steps = [
  { type = "confirm", id = "ask", message = "Resend {SELECTION.count} invoice(s)?", confirm_label = "Resend" },
  { type = "call_plugin", id = "send", callable = "billing.send:resend",
    param_binds = [{ param = "keys", source = "SELECTION.keys" }], bind_result = true },
  { type = "follow", id = "progress", callable = "billing.send:resend_state",
    param_binds = [{ param = "job_id", source = "send.first_row.job_id" }] },
  { type = "refresh", id = "reload" },
]
```

With rows ticked, the button reads **Resend (n)**, *n* counting only the rejected ones; the function receives their keys in one call, and the window follows the resend until it ends.

### Ask the assistant about a rejected invoice

```toml
[[screens.billing.invoices.row_menu]]
type     = "ask_assistant"
id       = "ask"
label    = "Ask the assistant"
l        = { fr = "Demander à l'assistant" }
question = "Why was invoice {DOC} {DCT} rejected, and what should I do? Status: {STATUS}. Message: {MESSAGE}."
question_l = { fr = "Pourquoi la facture {DOC} {DCT} a-t-elle été rejetée, et que faire ? Statut : {STATUS}. Message : {MESSAGE}." }
visible_when = [{ field = "STATUS", value = "Rejected" }]
```

The last entry of the row menu opens the chat on a new conversation, the question already sent with the invoice's values; with `send = false`, the user completes it first.

### Open the deals of a customer

```toml
[[screens.crm.customers.row_menu]]
type        = "navigate"
id          = "view_deals"
label       = "View deals"
connector   = "crm"
screen      = "deals"
param_binds = [{ param = "CUSTOMER_ID", source = "CUSTOMER_ID" }]
```

The **deals** screen opens with its filters seeded from the binds.

### Stamp audit columns

For `CREATED_BY` / `CREATED_AT` columns, no hook is needed: the dictionary rules `LOGIN` and `SYSDATE`, or the `{{LOGIN}}` / `{{SYSTIMESTAMP}}` tokens in the insert query, fill them on the server — see [Dictionary → Rules](../../dictionary.md#rules). To log every write in a history table, set `audit_table` on the *What it is* stage.

---

## Saving

The Actions and Row menu sections edit the screen's lists; the Screen Designer's **Save** writes them with the rest of the screen and reloads the configuration — the next click runs the new version.

---

## Common pitfalls

| Mistake | Symptom | Fix |
|---|---|---|
| Two toolbar entries meant to run one after the other. | They are two separate buttons. | Put the steps in one `chain`. |
| A toolbar action reading a column of a row (`source = "CUSTOMER_ID"`). | The toolbar has no row: the value is the screen's parameter or filter of that name, as last run, else empty. | Move the action to the row menu, make it an [action on several rows](#selection), or ask for the value with a prompt (`INPUT.CUSTOMER_ID`). |
| An action on several rows on a screen without key columns. | No box to tick, no button. | Mark the key columns on the *Grid* stage. |
| A `call_plugin` button a user says he cannot see. | He lacks the function's permission: the action is not offered to him. | Give the screen's entry in read and change, or the `plugin:<function>` permission, on his role. |
| A button with a **Right** nobody sees, superusers included. | The screen's **Rights from** does not grant it (or cannot be read). | Grant the right in the application, or check the key written in **Right**. |
| *Ask the assistant* missing from the row menu. | The user lacks `ai:chat`, or the assistant is off. | Give the *AI assistant* rule on his role; turn the assistant on (Liberty Next → Administer → App → AI Assistant). |
| `confirm` placed after the delete. | The question comes once the row is gone. | `confirm` first in the chain. |
| A step reads `<id>.first_row.X` from a step without `bind_result`. | The value is empty. | Turn on `bind_result` on the step that produces the rows. |
| `value = "#LOGIN_USER#"`. | The text is written as it is. | Use `source`. |

---

## What's next

- [Nested tabs](./nested-tabs.md) — embed another screen's form or grid in a dialog tab.
- [Parameter binding](../queries/parameter-binding.md) — `param_binds`, built-ins and tokens.
- [Notifications](../../../nomaflow/notifications.md) — the rules a `send_notification` fires.
