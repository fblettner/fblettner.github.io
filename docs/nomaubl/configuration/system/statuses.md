---
title: Statuses
description: "Define the invoice lifecycle statuses NomaUBL recognises: regulatory code, internal Tag, bilingual labels, the event name expected by the Plateforme Agréée, the Retrieved from the platform flag, and the Groups that drive the dashboard counters and SQL filters. A grid with filters, a form per status, the groups as coloured tags; the same screen for the e-reporting status catalogue."
keywords: [NomaUBL, statuses, invoice lifecycle, e-invoicing, e-reporting, Plateforme Agréée, status code, status groups, InvoiceStatusCatalog, polling, dashboard, JD Edwards, SAP, NetSuite]
---

# Statuses

The **Status catalogue** defines the **lifecycle statuses** an invoice can take in NomaUBL — codes such as `200` *Deposited*, `205` *Payment received*, `9906` *In progress*. The same codes appear in **E-Invoicing → Actions**, in the **invoice detail modal** and in every dashboard widget.

Each row binds a regulatory code to:

- the **internal Tag** by which NomaUBL's code names it;
- the **bilingual labels** displayed in the UI;
- the **Platform code** sent to the Plateforme Agréée API;
- **Retrieved from the platform**, whether the status is read back from the platform;
- the **Groups** that map the status to dashboard counters and SQL filters.

The page applies to documents from any source system — JD Edwards, SAP, NetSuite or a custom ERP — once the source is mapped to UBL.

---

## Opening the setting \{#opening\}

- Access: **Setup → Administration → Settings → E-invoicing → Status catalogue**; the statuses of the e-reports are under **E-reporting → E-reporting status catalogue**, on the same screen.
- The grid lists every status declared, one line per status: **Code**, **Tag**, **French label**, **English label**, **Platform code**, **Retrieved from the platform** and the **Groups** as coloured tags. **Advanced filters** and the column filters narrow it; **+ Add row** adds a status, **Bulk edit** changes several lines at once, and a line opens its form (*Status*), where the groups are ticked.

---

## At a glance

<svg viewBox="0 0 1200 394" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nlsc-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nlsc-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nlsc-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nlsc-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="18" width="760" height="348" rx="14" fill="url(#nlsc-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Settings</text>
  <rect x="240" y="62" width="78" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="279.0" y="76.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">← Settings</text>
  <text x="330" y="77" fill="#94a3b8" fontSize="10.5" fontFamily="system-ui, sans-serif">E-invoicing</text>
  <text x="400.68" y="77" fill="#64748b" fontSize="10.5" fontFamily="system-ui, sans-serif">›</text>
  <text x="412.68" y="77" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Status catalogue</text>
  <rect x="905" y="62" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="932.5" y="76.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Remove</text>
  <rect x="853" y="62" width="44" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="875.0" y="76.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Copy</text>
  <text x="240" y="108" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Invoice status codes, labels, groups and platform codes</text>
  <rect x="240" y="118" width="111" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="295.5" y="132.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Advanced filters</text>
  <rect x="359" y="118" width="72" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="395.0" y="132.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Add row</text>
  <rect x="439" y="118" width="72" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="475.0" y="132.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Bulk edit</text>
  <rect x="240" y="152" width="720" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CODE</text>
  <text x="296" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TAG</text>
  <text x="460" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FRENCH LABEL</text>
  <text x="564" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ENGLISH LABEL</text>
  <text x="672" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PLATFORM CODE</text>
  <text x="754" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RETRIEVED</text>
  <text x="818" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">GROUPS</text>
  <rect x="240" y="184" width="720" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="200.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">205</text>
  <text x="296" y="200.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">STATUS_APPROVED</text>
  <text x="460" y="200.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Approuvée</text>
  <text x="564" y="200.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Approved</text>
  <text x="672" y="200.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="754" y="189.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="765.0" y="200.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="818" y="189.0" width="56" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="846.0" y="200.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Terminal</text>
  <rect x="240" y="214" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="230.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">207</text>
  <text x="296" y="230.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">STATUS_DISPUTED</text>
  <text x="460" y="230.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">En litige</text>
  <text x="564" y="230.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Disputed</text>
  <text x="672" y="230.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="754" y="219.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="765.0" y="230.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="818" y="219.0" width="94" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="865.0" y="230.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Error · business</text>
  <rect x="240" y="244" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="260.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">212</text>
  <text x="296" y="260.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">STATUS_PAYMENT_RECEIPT</text>
  <text x="460" y="260.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Encaissée</text>
  <text x="564" y="260.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Payment received</text>
  <text x="672" y="260.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="754" y="249.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="765.0" y="260.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="818" y="249.0" width="56" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="846.0" y="260.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Terminal</text>
  <rect x="240" y="274" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="290.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">213</text>
  <text x="296" y="290.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">STATUS_REJECTED</text>
  <text x="460" y="290.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Rejetée</text>
  <text x="564" y="290.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Rejected</text>
  <text x="672" y="290.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="754" y="279.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="765.0" y="290.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="818" y="279.0" width="98" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="867.0" y="290.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Error · technical</text>
  <rect x="240" y="304" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="320.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">9903</text>
  <text x="296" y="320.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">STATUS_SENT_TO_PA</text>
  <text x="460" y="320.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Envoi à la PA</text>
  <text x="564" y="320.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Sent to PA</text>
  <text x="672" y="320.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="754" y="309.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="765.0" y="320.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <rect x="818" y="309.0" width="60" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="848.0" y="320.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">In flight</text>
  <text x="240" y="350" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">A row opens its form: the groups ticked as coloured tags</text>
  <rect x="20" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Find a status</text>
  <text x="30" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">filters on every column</text>
  <line x1="200" y1="117.0" x2="240" y2="129" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlsc-arrow)"/>
  <rect x="20" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Tag</text>
  <text x="30" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">never changed: the code names it</text>
  <line x1="200" y1="217.0" x2="300" y2="206" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlsc-arrow)"/>
  <rect x="1000" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Add row</text>
  <text x="1010" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a status of your own</text>
  <line x1="1000" y1="117.0" x2="431" y2="129" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlsc-arrow)"/>
  <rect x="1000" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Retrieved</text>
  <text x="1010" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">read from the platform</text>
  <line x1="1000" y1="217.0" x2="776" y2="214" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlsc-arrow)"/>
  <rect x="1000" y="270" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="285" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Groups</text>
  <text x="1010" y="298" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">counters and funnel stages</text>
  <line x1="1000" y1="287.0" x2="880" y2="266" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlsc-arrow)"/>
</svg>

---

## Per-row fields

| Column | Example | Description |
|---|---|---|
| **Code** | `200` | Regulatory status code stored in the database (`tableHeader`). The canonical identifier of the status across NomaUBL. |
| **Tag** *(read-only)* | `STATUS_DEPOSITED` | Internal name by which NomaUBL's code names the status. Never changed. |
| **French label** | `Déposée` | Human-readable French label shown in the UI when the active locale is French. |
| **English label** | `Deposited` | Human-readable English label shown in the UI when the active locale is English. |
| **Platform code** | `fr_e_invoicing_200` | Event name sent to the Plateforme Agréée API — placed in the `names[]` payload of status calls. **Several codes, comma-separated**, may map to this one status, so a single list serves invoices whose statuses arrive from different sources (your main platform and Chorus Pro, say) without duplicating it. Each code must match what its PA expects exactly. **Left empty** on a row with *Retrieved from the platform* ticked, the status is matched on its own code — what a CDAR-based platform returns — so the shipped list works as is; such implicit codes are kept out of the `names[]` filter sent to PAs that filter server-side. |
| **Retrieved from the platform** | checkbox | When ticked, NomaUBL retrieves this status from the platform on every status retrieval. Untick to skip a status. |
| **Groups** | multi-select | Top-level counter and funnel stage the status belongs to — drives the dashboard counters and filters. See [Groups](#groups) below. |

A change starts from the status as it stands: the fields not changed keep their value. A line's menu deletes it.

The statuses 212 *Encaissée* and 211 *Paiement transmis* are also those NomaUBL **sends** to the platform as lifecycle status flows (CDAR) — see [Statuses sent](../../sync/statuses-sent.md).

---

## Groups

The Groups field exposes ten predefined values across two axes:

### Top-level — counters and SQL filters

| Value | Label | Used by |
|---|---|---|
| `inflight` | **In flight** | *Dashboard → In flight* hero card; SQL filters that count "still moving" invoices. |
| `errorTech` | **Error · Tech** | *Dashboard → Rejected — IT* hero card; surfaces technical / pipeline failures (XSL, PDF, PA HTTP, DB). |
| `errorBusiness` | **Error · Business** | *Dashboard → Rejected — Business* hero card; surfaces validation / regulation failures the buyer or PA emitted. |
| `terminal` | **Terminal** | *Dashboard → Total* drill-down for end-of-life invoices (deposited, paid, archived, refused). |

### Funnel stages — pipeline charts

| Value | Label | Used by |
|---|---|---|
| `created` | **Stage · Created** | *Pipeline funnel* — created locally but not yet sent. |
| `sent` | **Stage · Sent** | *Pipeline funnel* — sent to the PA, awaiting acknowledgement. |
| `pending` | **Stage · Pending PA** | *Pipeline funnel* — PA acknowledged, awaiting downstream processing. |
| `transmission` | **Stage · Transmission** | *Pipeline funnel* — transmitted to the buyer's PA. |
| `approved` | **Stage · Approved** | *Pipeline funnel* / *e-Reporting coverage* — accepted at every step. |
| `rejected` | **Stage · Rejected** | *Pipeline funnel* / *e-Reporting coverage* — rejected at any step. |

A status declares **as many groups as it needs** — typically one top-level value plus one stage. The chip palette in the row header mirrors the palette in the multi-select picker so the assignment can be checked at a glance.

The `/api/status-codes/groups` endpoint serves the merged map, and the React `statusGroupsStore` caches it once at app boot. Adding a new PA status code becomes a one-line edit in the template — no Java change needed.

---

## How the fields are wired together

- **Code** is the source of truth in the database (`tableHeader`).
- **Tag** is what NomaUBL's code names the status by. It is read only.
- **French label / English label** drive the screen text. Both should be filled — when a label is empty the UI falls back to the Code.
- **Platform code** is the contract with the Plateforme Agréée. If the platform renames an event, only the platform code needs to change — the Tag stays stable.
- **Retrieved from the platform** controls the status retrieval. Statuses set only locally (e.g. internal validation results) usually have it off.
- **Groups** flow into the dashboard counters via `/api/status-codes/groups`. A status with no group is effectively invisible to the dashboard.

---

## Tips & best practices

- **Keep Codes aligned with the regulation.** They are the lingua franca between NomaUBL, the PA and downstream tooling — do not invent custom codes.
- **Treat the Tag as a stable internal contract.** It is read only on purpose: NomaUBL's code names the status by it.
- **Match PA Codes exactly to your PA's catalog.** A typo in `fr_e_invoicing_xxx` produces silent integration failures (the PA rejects unknown event names).
- **Tick *Retrieved from the platform* only on statuses the platform actually emits.** Polling for unsupported statuses wastes API calls and pollutes logs with empty results.
- **Assign at least one top-level group to every active status.** Otherwise the *In flight / Rejected — IT / Rejected — Business* hero cards on the dashboard will undercount.
- **A status can sit in two top-level groups.** A locally-rejected validation that the PA never sees can be both `errorTech` and `terminal` — the dashboard will count it once per axis.
- **Use the filters.** Filtering on a partial label or platform code is faster than scrolling through the full list, especially after a regulation update that adds five or six new codes.
- **Bilingual labels are not optional.** Both *French label* and *English label* should be filled — the UI falls back to the Code when the active locale's label is empty, which is unhelpful.
