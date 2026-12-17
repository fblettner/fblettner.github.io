---
title: Actions
description: "NomaUBL Actions: bind the platform actions an invoice offers — Payment received, Credit note, Corrected invoice, Send completed, Cancel in accounting, New invoice, Resend to the platform — to one or more API or SQL connector calls. Per-action chain of calls with a When it fails choice, response chaining via {call.N.fieldName}, and a Scope selector that lets each company override the default e-invoicing template."
keywords: [NomaUBL, action bindings, actions, platform actions, custom actions, paymentReceived, creditNote, correctedInvoice, sendCompleted, cancelAccounting, newInvoice, resendPA, API connector, SQL connector, multi-call, response chaining, stop on failure, e-invoicing, JD Edwards, SAP, NetSuite, custom ERP]
---

# Actions

The **Actions** page is where the **platform actions** — the buttons an invoice offers depending on its status — are wired to a sequence of connector calls. *Resend to PA* on a `9904` invoice has to call the PA again, *Payment received* on a `205` may need to update the source ERP and notify the buyer, *Credit Note* on a `206` may run a SQL query that flags the rejected line. The list of actions is fixed by the French e-invoicing regulation; what runs when the user clicks them is configured here.

The page is on the same footing as [Notification Rules](./notification-rules.md): both surfaces hold a multi-call list of connector calls with the same `Description / Connector / Target / Parameters / When it fails` shape and the same `{call.N.fieldName}` response-chaining contract.

The page applies regardless of source system — JD Edwards, SAP, NetSuite or a custom ERP. The **Connector** of a call is any of NomaUBL's API or SQL connectors.

---

## Opening the editor

- Access: **Setup → Integrations → Actions**.
- The page opens on the **default scope** (`e-invoicing`), with nothing picked: pick an action on the left to see its chain of calls, or add a custom action. The *Scope* selector switches to a company's own scope (`e-invoicing-{kco}`).

---

## At a glance

<svg viewBox="0 0 1200 450" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="actl-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="actl-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="actl-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="actl-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="420" rx="14" fill="url(#actl-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Actions</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">The buttons an invoice offers, each a chain of calls to a connector.</text>
  <rect x="916" y="34" width="44" height="22" rx="5" fill="url(#actl-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="938.0" y="48.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save</text>
  <rect x="847" y="34" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="877.5" y="48.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Discard</text>
  <text x="240" y="101" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Scope</text>
  <rect x="286" y="88" width="280" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="296" y="102.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Default — every company (e-invoicing)  ▾</text>
  <rect x="240" y="122" width="230" height="300" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="140" fill="#cbd5e1" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Platform actions</text>
  <text x="460" y="140" fill="#64748b" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">2 / 7</text>
  <rect x="248" y="150" width="214" height="38" rx="7" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="166" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Payment received</text>
  <text x="258" y="179" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">offered on 205</text>
  <rect x="390" y="161" width="58" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="419.0" y="172.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">1 call(s)</text>
  <rect x="248" y="194" width="214" height="38" rx="7" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="210" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Credit note</text>
  <text x="258" y="223" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">offered on 206 / 207</text>
  <rect x="390" y="205" width="58" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="419.0" y="216.2" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">not bound</text>
  <rect x="248" y="238" width="214" height="38" rx="7" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="258" y="254" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Send completed</text>
  <text x="258" y="267" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">offered on 208</text>
  <rect x="390" y="249" width="58" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="419.0" y="260.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">2 call(s)</text>
  <rect x="248" y="282" width="214" height="38" rx="7" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="298" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Cancel in accounting</text>
  <text x="258" y="311" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">offered on 210 / 213</text>
  <rect x="390" y="293" width="58" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="419.0" y="304.2" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">not bound</text>
  <text x="250" y="338" fill="#cbd5e1" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Custom actions</text>
  <rect x="248" y="348" width="214" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="355.0" y="362.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Custom action</text>
  <rect x="482" y="122" width="478" height="300" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="496" y="142" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">Send completed</text>
  <text x="496" y="156" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">offered on an invoice in 208 · the calls run in order</text>
  <rect x="890" y="132" width="56" height="22" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="918.0" y="146.5" fill="#f87171" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Unbind</text>
  <rect x="496" y="172" width="130" height="34" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="561.0" y="193.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">the user's click</text>
  <line x1="626" y1="189" x2="640" y2="189" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#actl-flow)"/>
  <rect x="642" y="172" width="116" height="34" rx="8" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="700.0" y="186.0" fill="#4a9eff" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Call 1</text>
  <text x="700.0" y="201.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">erp-api · completeSale</text>
  <line x1="758" y1="189" x2="772" y2="189" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#actl-flow)"/>
  <rect x="774" y="172" width="112" height="34" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="830.0" y="186.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Call 2</text>
  <text x="830.0" y="201.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">db-erp · markSent</text>
  <rect x="892" y="178" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="919.5" y="192.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ call</text>
  <text x="496" y="241" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Connector</text>
  <rect x="622" y="228" width="200" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="632" y="242.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">erp-api  ▾</text>
  <text x="496" y="271" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Endpoint</text>
  <rect x="622" y="258" width="200" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="632" y="272.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">completeSale  ▾</text>
  <text x="496" y="301" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Parameters</text>
  <rect x="622" y="288" width="90" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="632" y="302.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">invoiceId</text>
  <rect x="718" y="288" width="104" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="728" y="302.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">&#123;&#123;fedoc&#125;&#125;</text>
  <rect x="828" y="288" width="30" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="843.0" y="302.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">&#123; &#125;</text>
  <rect x="622" y="318" width="90" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="632" y="332.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">uuid</text>
  <rect x="718" y="318" width="104" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="728" y="332.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">&#123;call.1.uuid&#125;</text>
  <text x="496" y="365" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">When it fails</text>
  <rect x="622" y="352" width="238" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="623" y="353" width="92" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="669.0" y="366.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Stop the chain</text>
  <line x1="716" y1="357" x2="716" y2="369" stroke="#334155" strokeWidth="1"/>
  <text x="788.0" y="366.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Go on with the next call</text>
  <rect x="20" y="88" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="103" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Scope</text>
  <text x="30" y="116" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">default or a company's own</text>
  <line x1="200" y1="105.0" x2="286" y2="100" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#actl-arrow)"/>
  <rect x="20" y="170" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">NomaUBL's seven actions</text>
  <text x="30" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">bound or not, statuses offered</text>
  <line x1="200" y1="187.0" x2="240" y2="182" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#actl-arrow)"/>
  <rect x="20" y="370" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="385" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Custom actions</text>
  <text x="30" y="398" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">buttons of the installation</text>
  <line x1="200" y1="387.0" x2="248" y2="359" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#actl-arrow)"/>
  <rect x="1000" y="172" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="187" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The chain</text>
  <text x="1010" y="200" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the click, then each call</text>
  <line x1="1000" y1="189.0" x2="832" y2="172" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#actl-arrow)"/>
  <rect x="1000" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Invoice fields, answers</text>
  <text x="1010" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">&#123; &#125; inserts · &#123;call.N.field&#125;</text>
  <line x1="1000" y1="267.0" x2="858" y2="297" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#actl-arrow)"/>
  <rect x="1000" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">When it fails</text>
  <text x="1010" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">stop, or go on</text>
  <line x1="1000" y1="347.0" x2="861" y2="363" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#actl-arrow)"/>
</svg>

---

## Scope selector

**Scope**, at the top of the page, picks **which template** the bindings are saved against — *a company's scope replaces the default for its invoices*:

| Scope | Template | Effect |
|---|---|---|
| **Default — every company (e-invoicing)** | `e-invoicing` | The fallback bindings every company inherits. Edit here when the same call sequence applies platform-wide. |
| **Company 00001 (e-invoicing-00001)** | `e-invoicing-00001` | A company's own scope, listed for every `e-invoicing-{kco}` template that exists. The runtime resolver looks up the company's template first and falls back to the default — a binding present in both is overridden by the company's. |

A company's own scope is created from the e-invoicing settings (*A company's own settings*). **Save**, in the page header, writes back to the **selected scope only**; switching scope or leaving the page with unsaved changes asks first, and the page says *changed, not saved* meanwhile.

---

## The action list

The left column lists the **Platform actions** — NomaUBL's seven, each with the statuses it is offered on and how many calls it holds (*not bound*, *n call(s)*, or *a call is incomplete*) — and the **Custom actions** below them (**+ Custom action**).

The picked action is drawn **as its chain** — *the user's click*, then each call in the order it runs, each named by its description or `connector · endpoint`, *unconfigured call* while nothing is set —, the picked call edited below it. **+ call** adds a call; a call is moved up or down, or removed. **Unbind** removes every call of a platform action: the button is no longer offered on the invoices.

### Regulatory action IDs

NomaUBL's seven platform actions — the buttons the invoice window offers according to the invoice's status. An action without a binding is not offered.

| Action ID | Label | Triggered on status |
|---|---|---|
| `paymentReceived` | **Payment received** | `205` (the regulatory status for *Encaissement constaté*). |
| `creditNote` | **Credit note** | `206` / `207` (rejected by the buyer, reissue as a credit note). |
| `correctedInvoice` | **Corrected invoice** | `206` / `207` (reissue with corrections instead of a credit note). |
| `sendCompleted` | **Send completed** | `208` (suspended-by-buyer, mark the in-progress flow as resolved). |
| `cancelAccounting` | **Cancel in accounting** | `210` / `213` (litigation, reverse the accounting entry). |
| `newInvoice` | **New invoice** | `213` (litigation closed, issue a fresh invoice for the same delivery). |
| `resendPA` | **Resend to the platform (connector)** | `9904` / `9907` (PA technical rejection, resubmit the same UBL). |

Each action is bound at most once **per scope**.

### Calls list

The picked call is edited below the chain:

| Field | Description |
|---|---|
| **Description** | Short label for this call (e.g. *Update CRM customer status*), shown on the chain and in the run's log. |
| **Connector** | One of NomaUBL's API or SQL connectors. |
| **Endpoint** / **Query** | The connector's endpoint (API) or query (SQL). Changing it keeps the values already typed. |
| **Parameters** | The target's own parameters, filled with their defaults, one row each; **+ parameter** adds one the target does not declare. Values can mix free text and placeholders; **`{ }`** puts an invoice's field where the cursor is. |
| **When it fails** | *Stop the chain* halts the chain and skips every remaining call; *Go on with the next call* continues — the same continue-on-error behaviour as notification rules. |

A call without its connector or its target is marked, and **Save** refuses it.

### Placeholders — invoice values

Parameter values support placeholders that are resolved at click time from the invoice the user is acting on. Both `{field}` (single-brace, the syntax inserted by `{ }`) and the legacy `{{field}}` work — unknown tokens pass through verbatim so a typo surfaces at runtime rather than being silently emptied.

**`{ }`** beside a parameter opens a searchable list of every available placeholder; the one picked is inserted at the cursor. The list merges the 10 canonical fields below with every column of the [Invoices](../application/invoices.md) view's catalog (`{customerName}`, `{contractRef}`, `{logBusinessUnit}`, `{logPaUuid}`, …) so a call to a downstream system does not need bespoke wiring.

| Placeholder | Source |
|---|---|
| `{{fedoc}}` | Document number (`UHDOC` / `UHFEDOC`). |
| `{{fedct}}` | Document type (`UHDCT`). |
| `{{kco}}` | Company code (`UHKCO`). |
| `{{ublNumber}}` | UBL identifier of the invoice (`UHK74UBLNB`). |
| `{{statusCode}}` | Current status code (`UHK74RSCD`). |
| `{{customerName}}` | Customer name (`UHALPH`). |
| `{{totalHT}}` | Total amount before VAT. |
| `{{totalTTC}}` | Total amount including VAT. |
| `{{currency}}` | ISO 4217 currency code. |
| `{{amountDue}}` | Outstanding balance. |
| `{{invoiceType}}` | Document UBL invoice type (`380`, `381`, …). |
| `{{orderRef}}` | Customer purchase-order reference. |
| `{{contractRef}}` | Customer contract reference. |
| `{{message}}` | Full status message returned by the platform. |
| `{{reasonLabel}}` | Current rejection reason (label). |
| `{{actionLabel}}` | Current expected action (label). |
| `{{actionNote}}` | Current status note. |

Free text and placeholders can mix — `Y;reason={statusCode}` is a valid value.

### Response chaining

When the binding holds two or more calls, every call's outputs are folded back into the dispatch context under `call.N.*` keys, and subsequent calls reference them with `{call.N.fieldName}` placeholders in their parameter values.

| Field | Source — API connector call | Source — SQL connector call |
|---|---|---|
| `call.N.success` | `true` when HTTP status &lt; 400. | `true` when the statement ran without error. |
| `call.N.statusCode` | HTTP status code returned by the endpoint. | — |
| `call.N.statementType` | — | `SELECT` / `INSERT` / `UPDATE` / `DELETE` / `MERGE`. |
| `call.N.rowCount` | — | For `SELECT` — number of rows returned. |
| `call.N.updateCount` | — | For non-`SELECT` — number of rows affected. |
| `call.N.error` | Error message when `success` is `false`. | Same. |
| `call.N.<name>` | Every `endpoint.N.response.<name>` mapping the connector defines. | Every column of the **first row** of the result, by name. |

Example: a *Resend to PA* binding that first re-submits the invoice to the PA via an API call, then writes an audit row in the source ERP via a SQL call, sets the SQL parameter `submission_uuid` to `{call.1.uuid}` (the `uuid` field of the API connector's response mapping). If the API call fails and *Stop the chain* is ticked, the SQL call never runs and the audit trail records `STOP · 1 remaining call(s) skipped`.

---

## Custom actions \{#custom-actions\}

The **Custom actions** are buttons of the installation's own, on the invoices they name — independent of the regulatory transitions. Use them for operator workflows that do not map to a regulatory status: push the invoice to a CRM, notify a chat channel, open a case in a ticketing tool. **+ Custom action** adds one; **Remove** deletes it with its calls.

Each custom action carries:

| Field | Description |
|---|---|
| **Button label** | What the button says on an invoice (e.g. *Push to CRM*). |
| **Id** | Letters, digits, `-` and `_`, kept stable (e.g. `pushToCrm`). |
| **Invoices** | *Issued and received* *(default)* / *Issued only (sales)* / *Received only (purchases)*. When set, the button is hidden on invoices of the other direction — so an emit-side *Sync to CRM* and a receive-side *Mark as paid* can live on the same scope. |
| **Statuses** | Optional list of status codes the button is limited to; none picked: every status. Set it so a *Create case* button only appears on rejected invoices, for example. |
| **Calls** | The same chain and call editor as the platform actions — connector, endpoint / query, parameters, *When it fails*. The same `{call.N.fieldName}` response-chaining contract applies. |

On an invoice, custom actions appear beside NomaUBL's actions, only on invoices matching their **Statuses** and **Invoices** filters. Clicking one first opens a **review window** listing every value about to be sent — resolved from the invoice, and **editable** — with **Run** and **Cancel**: adjust a value (for example the `{message}` sent to the downstream system) before it goes out, or cancel without any call being made.

---

## How a binding fires

When the user clicks an action button on an invoice:

1. The frontend resolves the per-company template first (`e-invoicing-{kco}`) and falls back to `e-invoicing` if no override exists.
2. The matching `action.N` block on that template is read; if no binding is found, the button is not offered (the click never reaches step 3).
3. The bound calls fire **in declaration order**. Each call goes through `executeConnectorAction`, which routes to `/api/connectors/{name}/call/{endpoint}` for an API connector or `/api/sql-connectors/{name}/call/{query}` for a SQL connector.
4. Outputs are folded into `call.N.*`. The next call's `{{placeholder}}` and `{call.N.…}` values are resolved against the merged context.
5. A `FAIL` on a call set to *Stop the chain* halts the chain and reports `STOP · N remaining call(s) skipped`. Otherwise the chain continues with the next call.
6. The aggregate result is shown on the invoice — *Action complete · 2 of 2 calls succeeded* on success, the failure reason on error.

The dispatch is synchronous: the result comes once every call has returned. Long-running SQL queries are bounded by the SQL connector's *Query timeout* setting; long-running HTTP calls are bounded by the API connector's *Default timeout*.

---

## Access

The predefined role *E-invoicing administrator* gives the page; *Reader, every application* opens it and changes nothing. NomaUBL applies its own rights too, each call being made as the signed-in user.

---

## Tips & best practices

- **Start at the default scope.** Configure `e-invoicing` first, override per company only when one customer needs a different connector or extra parameter. The fallback resolver keeps the picture readable.
- **One purpose per binding.** *Resend to PA* should not also update the ERP and notify finance — split into separate calls inside the same binding instead. The *Description* of each call makes the chain readable at a glance.
- **Use *Stop the chain* on the upstream call only.** A typical chain is `submit to PA · audit in ERP · notify finance`. Set *Stop the chain* on the first call only — if the PA submission fails, the audit row is meaningless. Failures on the audit step or the notification step are not reasons to skip the rest.
- **Reference earlier calls with `{call.N.fieldName}`.** A SQL audit row that needs the PA submission UUID grabs it from `{call.1.uuid}` rather than re-querying the PA. The chain stays consistent on retries.
- **Test with the same scope you will use.** A binding saved against `e-invoicing` but tested against an invoice on company `00070` runs the per-company override if one exists — switch scope first when validating.
- **Preserve `{{placeholder}}` exactness.** The placeholder names listed above are the only ones the runtime substitutes; a typo (`{{customer}}` instead of `{{customerName}}`) is left as the literal string and shipped to the connector as-is. The Test panel on the connector pages catches the mismatch.
- **Disable a binding by clearing it.** There is no enabled / disabled flag — to suspend an action, **Unbind** it (the button is no longer offered) or remove the offending call (the rest of the chain still runs).
