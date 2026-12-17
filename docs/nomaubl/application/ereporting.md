---
title: E-reporting
description: "E-reporting declarations to the Plateforme Agréée — flow 10.1 (B2B international, invoice by invoice) and flow 10.3 (B2C, aggregated) per company, period and direction, in one report or one per flow; generate, follow the platform's acknowledgement, resend, regenerate and download the XML from Daily → E-reporting."
keywords: [NomaUBL, e-reporting, B2C, B2B international, intra-EU, B2BINT, flow 10.1, flow 10.3, one report per flow, IN, RE, CO, MO, platform acknowledgement, report-status, AFNOR XP Z12-014, RFE, Réforme de la Facturation Électronique, JD Edwards, SAP, NetSuite, custom ERP, French e-invoicing reform]
---

# E-reporting

The **E-reporting** screen is the operational entry point for the **e-reporting workflow** of NomaUBL — the declaration track of the French *Réforme de la Facturation Électronique* (RFE). Where *E-Invoicing* sends a structured invoice to the recipient's Plateforme Agréée, *E-reporting* sends a **declaration** to the tax authority through the same PA — covering the transactions that do not go through the e-invoicing flow:

- **B2C transactions** — sales to private individuals.
- **B2B international transactions** — sales to, and purchases from, a company established in another EU member state or outside the EU.

For these transactions the buyer never receives a structured invoice via the PA; the seller still declares the turnover so the tax authority can compute the VAT obligation. NomaUBL groups the relevant transactions, builds the corresponding XML, checks it, submits it to the PA and follows its acknowledgement.

The page applies regardless of source system — JD Edwards, SAP, NetSuite or a custom ERP. Access: **Daily → E-reporting**.

---

## Where e-reporting fits

E-reporting is the **declaration-only** track of the French reform — the e-invoicing flow handles the structured B2B invoice, while e-reporting covers everything that does not go through that flow but still needs to be reported for VAT.

<svg viewBox="0 0 1000 360" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '28px 0', display: 'block'}}>
  <defs>
    <marker id="er-pos-arrow-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 Z" fill="#4a9eff"/>
    </marker>
    <marker id="er-pos-arrow-purple" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 Z" fill="#c084fc"/>
    </marker>
    <marker id="er-pos-arrow-slate" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/>
    </marker>
    <linearGradient id="er-pos-g-slate" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0%" stopColor="#94a3b8" stopOpacity="0.14"/>
      <stop offset="100%" stopColor="#64748b" stopOpacity="0.04"/>
    </linearGradient>
    <linearGradient id="er-pos-g-blue" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0%" stopColor="#4a9eff" stopOpacity="0.18"/>
      <stop offset="100%" stopColor="#4a9eff" stopOpacity="0.04"/>
    </linearGradient>
    <linearGradient id="er-pos-g-purple" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0%" stopColor="#c084fc" stopOpacity="0.22"/>
      <stop offset="100%" stopColor="#c084fc" stopOpacity="0.06"/>
    </linearGradient>
    <linearGradient id="er-pos-g-purple-strong" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0%" stopColor="#c084fc" stopOpacity="0.32"/>
      <stop offset="100%" stopColor="#a855f7" stopOpacity="0.12"/>
    </linearGradient>
  </defs>

  <rect x="410" y="130" width="240" height="190" rx="14" fill="#c084fc" fillOpacity="0.04" stroke="#c084fc" strokeOpacity="0.25" strokeWidth="1.3"/>
  <text x="425" y="152" fill="#c084fc" fontSize="11" fontWeight="800" letterSpacing="1.6" fontFamily="system-ui, sans-serif">📊 E-REPORTING TRACK</text>

  <rect x="40" y="160" width="140" height="70" rx="10" fill="url(#er-pos-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="110" y="188" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Sale</text>
  <text x="110" y="208" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.72">(any source system)</text>

  <rect x="220" y="160" width="140" height="70" rx="10" fill="url(#er-pos-g-slate)" stroke="#94a3b8" strokeWidth="1.3" strokeDasharray="6 3"/>
  <text x="290" y="188" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">BAR routing</text>
  <text x="290" y="208" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.72">decision</text>

  <line x1="180" y1="195" x2="220" y2="195" stroke="#94a3b8" strokeWidth="1.5" markerEnd="url(#er-pos-arrow-slate)"/>

  <rect x="430" y="30" width="200" height="60" rx="10" fill="url(#er-pos-g-blue)" stroke="#4a9eff" strokeWidth="1.5"/>
  <text x="530" y="56" fill="#4a9eff" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">📤 E-Invoicing</text>
  <text x="530" y="75" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">structured invoice via PA</text>

  <path d="M 360 175 L 395 175 L 395 60 L 430 60" stroke="#4a9eff" strokeWidth="1.5" fill="none" markerEnd="url(#er-pos-arrow-blue)"/>
  <text x="370" y="130" fill="#4a9eff" fontSize="10" fontWeight="700" fontFamily="ui-monospace, monospace">B2B / B2G</text>

  <rect x="440" y="170" width="200" height="50" rx="8" fill="url(#er-pos-g-purple-strong)" stroke="#c084fc" strokeWidth="1.5"/>
  <text x="540" y="190" fill="#c084fc" fontSize="12" fontWeight="700" textAnchor="middle" fontFamily="ui-monospace, monospace">Flux 10.1</text>
  <text x="540" y="207" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.85">B2BINT detail · per invoice</text>

  <rect x="440" y="240" width="200" height="50" rx="8" fill="url(#er-pos-g-purple-strong)" stroke="#c084fc" strokeWidth="1.5"/>
  <text x="540" y="260" fill="#c084fc" fontSize="12" fontWeight="700" textAnchor="middle" fontFamily="ui-monospace, monospace">Flux 10.3</text>
  <text x="540" y="277" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.85">B2C · aggregated</text>

  <line x1="360" y1="195" x2="440" y2="195" stroke="#c084fc" strokeWidth="1.5" markerEnd="url(#er-pos-arrow-purple)"/>
  <text x="383" y="187" fill="#c084fc" fontSize="10" fontWeight="700" fontFamily="ui-monospace, monospace">B2BINT</text>

  <path d="M 360 215 L 405 215 L 405 265 L 440 265" stroke="#c084fc" strokeWidth="1.5" fill="none" markerEnd="url(#er-pos-arrow-purple)"/>
  <text x="370" y="234" fill="#c084fc" fontSize="10" fontWeight="700" fontFamily="ui-monospace, monospace">B2C</text>

  <rect x="730" y="30" width="220" height="60" rx="10" fill="url(#er-pos-g-blue)" stroke="#4a9eff" strokeWidth="1.5"/>
  <text x="840" y="56" fill="#4a9eff" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">🏢 Buyer's PA</text>
  <text x="840" y="75" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">structured invoice received</text>

  <line x1="630" y1="60" x2="730" y2="60" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#er-pos-arrow-blue)"/>

  <rect x="730" y="200" width="220" height="60" rx="10" fill="url(#er-pos-g-purple)" stroke="#c084fc" strokeWidth="1.5"/>
  <text x="840" y="226" fill="#c084fc" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">🏛 Tax authority</text>
  <text x="840" y="245" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">aggregated declaration · via PA</text>

  <path d="M 640 195 L 690 195 L 690 230 L 730 230" stroke="#c084fc" strokeWidth="1.5" fill="none" markerEnd="url(#er-pos-arrow-purple)"/>
  <path d="M 640 265 L 690 265 L 690 230" stroke="#c084fc" strokeWidth="1.5" fill="none"/>
</svg>

The transaction type of each invoice (its BAR routing, set by [Document Type / BAR Routing](../ubl-tools/ubl-defaults/document-type-bar-routing.md)) drives the split: `B2BINT` goes to flow 10.1, `B2C` to flow 10.3. Set it correctly upstream and the right transactions land in the right flow automatically.

---

## A report, two flows, four document types \{#envelope\}

Each report is one declaration per **company, period and direction**: one **outbound** report for the issued invoices (issuer role `SE`), and one **inbound** report for the received supplier invoices when the company declares its purchases (issuer role `BY`). The direction of each invoice is the one stored with it.

Inside a report, the French e-reporting specification defines **two flows** — 10.1 and 10.3 — and **four document types**. By default a report carries both flows; it can also carry a single one — see [One report per flow](#one-report-per-flow).

| Flow | Scope | Content shape |
|---|---|---|
| **`10.1`** | **B2B international**, invoice by invoice | One `<Invoice>` element per international B2B invoice of the period — ID, issue date, type code, currency, seller and buyer (see [Seller and buyer](#parties)), monetary totals, and one `<TaxSubTotal>` per VAT rate. Credit notes are emitted as positive-signed rows with their own type code. |
| **`10.3`** | **B2C**, aggregated | One `<Transactions>` block per *(category code, currency)*, with nested `<TaxSubTotal>` entries per rate carrying the taxable base (in source currency) and the VAT amount (always in EUR). Credit notes — UNTDID 1001 codes `261`, `381`, `396`, `502`, `503` per G1.01 — **subtract** from the aggregate, in line with G1.14 which allows negative amounts on `TT-82`, `TT-83`, `TT-87`, `TT-88`. A period dominated by credits comes through with the correct net taxable base and VAT. |

| Code | Label | Typical use |
|---|---|---|
| **`IN`** | **IN — initial** | First declaration for the period — the default. |
| **`RE`** | **RE — corrective** | Corrects a report already submitted for the same period. |
| **`CO`** | **CO — complementary** | Completes a report already submitted for the same period. |
| **`MO`** | **MO — modification** | Adjusts a report already submitted without replacing it. |

Reports follow the **frequency** set for the company — `MONTHLY` (calendar month, default), `DECADAL` (1-10, 11-20, 21-end of month) or `WEEKLY` (ISO Monday → Sunday) — in the [E-reporting settings](../configuration/system/ereporting.md).

### Transaction category codes (flow 10.3) \{#category-codes\}

The `<Transactions>` block of flow 10.3 carries a `<CategoryCode>` (TT-81) that classifies the operation against the four codes accepted by the specification:

| Code | Meaning | Typical use |
|---|---|---|
| **`TLB1`** | Taxable goods deliveries | Sales of goods subject to French VAT. |
| **`TPS1`** | Taxable services | Service supplies subject to French VAT. |
| **`TNT1`** | Non-taxable | Operations outside the scope of French VAT — intra-EU distance sales, services covered by Article 259 B CGI, exports. |
| **`TMA1`** | Margin regime | Operations under the VAT-on-margin regime (Articles 266 e, 268, 297 A CGI). |

NomaUBL takes the category from the invoice:

1. A VAT line that already carries one of the four codes keeps it.
2. A line without VAT is `TNT1`.
3. A taxed line follows the invoice's **business process type** (BT-23, see [Business Process Type](../ubl-tools/ubl-defaults/business-process-type.md)): `B1` to `B8` (goods) give `TLB1`; `S…` (services), `M…` (mixed) or no type give `TPS1`. A hotel stay, a meal or a green fee is therefore declared as a service.

:::info[VAT amounts are always in EUR]
Every `<TaxAmount>` and `<TaxTotal>` element produced by NomaUBL is forced to euros, regardless of the source invoice's currency. The `<TaxableAmount>` keeps the source invoice's original currency so the underlying operation amount stays auditable.
:::

### Seller and buyer (flow 10.1) \{#parties\}

Each invoice of flow 10.1 names its seller and its buyer, each with its legal identifier and its **country**:

| Direction | Seller | Buyer |
|---|---|---|
| **Outbound (sales)** | The company — the issuer SIREN of the [E-reporting settings](../configuration/system/ereporting.md). | The customer of the invoice. |
| **Inbound (purchases)** | The supplier of the invoice. | The company. |

The counterparty (customer or supplier) is identified by its **legal identifier**, not by its electronic address:

- an electronic address that is itself a legal identifier is used — a French address (scheme `0225`) or a SIRET (`0009`) gives the SIREN under scheme `0002`;
- otherwise the invoice's registration number or VAT number, by **country**: a company in **France** by its SIREN (`0002`, its FR VAT number derived from it); a company in **another EU country** by its VAT number (`0223`); a company **anywhere else** — Monaco, the United Kingdom, Switzerland… — by its identifier outside the EU (`0227`). A Monaco company has an FR VAT number with no SIREN in it: no SIREN is derived from it.

An invoice whose counterparty has no usable identifier (blank, `0`, an e-mail address) is **named in the log** of the run, so the customer or supplier record can be completed at the source: on a sale the buyer is left out of the report, on a purchase the seller is written without identifier. The validation then reports the missing party on that invoice rather than a scheme error on the whole report.

---

## Lifecycle statuses \{#lifecycle-statuses\}

E-reporting reports go through a **dedicated lifecycle** distinct from the invoice statuses. NomaUBL writes one of these codes on each transition between *generation* and the *platform's acknowledgement (or rejection)*:

<div style={{display: 'flex', flexWrap: 'wrap', gap: '8px', alignItems: 'center', margin: '18px 0', padding: '14px 16px', borderRadius: '10px', border: '1px solid rgba(255,255,255,0.08)', background: 'rgba(255,255,255,0.02)', fontSize: '11px'}}>
  <span style={{fontSize: '10px', opacity: 0.7, marginRight: '4px', textTransform: 'uppercase', letterSpacing: '0.06em', fontWeight: 700}}>Happy path</span>
  <span style={{padding: '3px 9px', borderRadius: '999px', border: '1.5px solid rgba(148,163,184,0.55)', background: 'rgba(148,163,184,0.12)', color: '#cbd5e1', fontWeight: 600}}>9950 Report created</span>
  <span style={{opacity: 0.5}}>→</span>
  <span style={{padding: '3px 9px', borderRadius: '999px', border: '1.5px solid rgba(0,122,255,0.55)', background: 'rgba(0,122,255,0.1)', color: '#60a5fa', fontWeight: 600}}>9952 Sent to PA</span>
  <span style={{opacity: 0.5}}>→</span>
  <span style={{padding: '3px 9px', borderRadius: '999px', border: '1.5px solid rgba(0,122,255,0.55)', background: 'rgba(0,122,255,0.1)', color: '#60a5fa', fontWeight: 600}}>9953 Pending</span>
  <span style={{opacity: 0.5}}>→</span>
  <span style={{padding: '3px 9px', borderRadius: '999px', border: '1.5px solid rgba(50,215,75,0.55)', background: 'rgba(50,215,75,0.12)', color: '#4ade80', fontWeight: 600}}>9955 Deposited ✓</span>
  <span style={{flex: '1 1 100%', height: '4px'}} />
  <span style={{fontSize: '10px', opacity: 0.7, marginRight: '4px', textTransform: 'uppercase', letterSpacing: '0.06em', fontWeight: 700}}>Failure / variants</span>
  <span style={{padding: '3px 9px', borderRadius: '999px', border: '1.5px solid rgba(148,163,184,0.55)', background: 'rgba(148,163,184,0.12)', color: '#cbd5e1', fontWeight: 600}}>9951 PA submission skipped</span>
  <span style={{opacity: 0.5}}>·</span>
  <span style={{padding: '3px 9px', borderRadius: '999px', border: '1.5px solid rgba(255,159,10,0.55)', background: 'rgba(255,159,10,0.12)', color: '#fb923c', fontWeight: 600}}>9954 Send failed</span>
  <span style={{opacity: 0.5}}>·</span>
  <span style={{padding: '3px 9px', borderRadius: '999px', border: '1.5px solid rgba(255,159,10,0.55)', background: 'rgba(255,159,10,0.12)', color: '#fb923c', fontWeight: 600}}>9956 PA import failed</span>
  <span style={{opacity: 0.5}}>·</span>
  <span style={{padding: '3px 9px', borderRadius: '999px', border: '1.5px solid rgba(255,69,58,0.55)', background: 'rgba(255,69,58,0.12)', color: '#f87171', fontWeight: 600}}>9957 Rejected by PA ✗</span>
</div>

| Code | Label | Meaning |
|---|---|---|
| **`9950`** | Report created | Report XML built and stored; no submission attempt yet. |
| **`9951`** | Generated, PA submission skipped | Report generated; the company's e-reporting settings do not send it to the PA. The XML is available for download but never reaches the PA. |
| **`9952`** | Sent to PA | Report deposited at the PA; awaiting its acknowledgement. |
| **`9953`** | Pending PA processing | The PA has the report and is still processing it. |
| **`9954`** | Send failed | Submission to the PA failed at the network or HTTP level — typically transient. **Resend to the platform** can recover. |
| **`9955`** | Deposited | The PA accepted and registered the report — terminal success. |
| **`9956`** | PA import failed | The PA refused the report after the deposit; the status message gives the platform's reason. |
| **`9957`** | Rejected by PA | The PA rejected the report on a validation rule — terminal failure. The next attempt requires a corrected report. |
| **`9958`** | Validation failed | Report failed the **pre-send validation** (PPF schema + Annexe 7 rules) — it is never sent to the PA, the detailed findings are recorded, and its invoices stay available. The next run rebuilds the same period once the cause is fixed. |
| **`9959`** | Cancelled — regenerated | Report cancelled by **Regenerate** — kept for audit while its invoices are freed and a replacement report is built for the same period. |

Codes `9950` – `9954` are *transient* (the report is still moving). `9955` – `9957` are *terminal* (no further automatic transition). `9958` is a recoverable pre-send failure — see [Validation before sending](#validation-before-sending) — and `9959` is an audit record left behind by [Regenerate](#regenerate-a-report).

### The platform's acknowledgement \{#acknowledgement\}

When a report is deposited, NomaUBL keeps the **platform flow id** the PA returns; it is shown on the report's *Platform* tab. A report at **Sent to PA** (`9952`) or **Pending PA processing** (`9953`) is then asked to the platform through the `report-status` endpoint of the platform connector used by e-reporting (see [E-reporting settings](../configuration/system/ereporting.md)):

| Platform answer | Report status |
|---|---|
| Accepted | **Deposited** (`9955`). |
| Refused | **PA import failed** (`9956`), with the platform's reason as status message. |
| Still processing | **Pending PA processing** (`9953`). |

A call that fails or a platform status the endpoint does not map leaves the report as it is, and says so. The question is asked:

- by the scheduled job **E-reporting acknowledgements**, listed in **Sync → Scheduled jobs** with its interval in minutes (`0` = off), *Run now* and pause — see [Scheduled jobs](../sync/scheduled-jobs/overview.md);
- from the command line, `nomaubl.sh ereporting-status <env>` — see [Command line](../management/command-line.md);
- on demand, with **Check status** — on the toolbar for every report waiting for the platform, or in a report's row menu for that one.

The answer gives the count of reports checked, deposited, refused and still pending, and the errors. A report without a platform flow id cannot be checked: the answer says so.

### Validation before sending \{#validation-before-sending\}

Every generated report is checked **before** it is sent — against the official PPF schema and the Annexe 7 rules — exactly like a B2B invoice. A report that doesn't conform is written with status **`9958` — Validation failed**, carries the detailed findings, and is **never sent** to the PA. Its invoices stay available, so once the cause is fixed the next run rebuilds the same period on its own — nothing to unlock by hand.

### Regenerate a report \{#regenerate-a-report\}

A report that was **not accepted** — created, send failed, import failed, rejected or validation failed — can be rebuilt with **Regenerate**. The current report is cancelled (status **`9959` — Cancelled — regenerated**, kept for audit), its invoices become selectable again, and a fresh report is built for the **same period** and the **same flows** — including any late arrivals — then validated and submitted according to the settings. A cancelled report cannot be resent. A report already at the PA (sent, pending or deposited) can't be regenerated.

### One report per flow \{#one-report-per-flow\}

Some platforms refuse a declaration that mixes B2C and B2B international. For them, set **B2C and B2B international** to **One report per flow** in the company's [E-reporting settings](../configuration/system/ereporting.md): every run, scheduled or manual, then makes **two reports** for the same period — one B2C, one B2B international. Left at *One report for both*, a run makes a single report carrying both flows.

The **Flows** of each report — *B2C + B2B international*, *B2C* or *B2B international* — are shown in the list and in its window; **Regenerate** keeps them.

---

## At a glance

<svg viewBox="0 0 1200 486" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="erl-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="erl-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="erl-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="erl-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="446" rx="14" fill="url(#erl-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">E-reporting</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">The e-reports declared to the platform (flows 10.1 and 10.3): their status, history and invoices.</text>
  <rect x="240" y="82" width="72" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="276.0" y="96.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Generate…</text>
  <rect x="318" y="82" width="156" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="396.0" y="96.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Next period of a company</text>
  <rect x="480" y="82" width="89" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="524.5" y="96.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Check status</text>
  <rect x="575" y="82" width="216" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="585" y="96.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">Search…</text>
  <rect x="799" y="81" width="161" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="800" y="82" width="55" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="827.5" y="96.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Reader</text>
  <line x1="856" y1="86" x2="856" y2="100" stroke="#334155" strokeWidth="1"/>
  <text x="882.0" y="96.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Table</text>
  <line x1="908" y1="86" x2="908" y2="100" stroke="#334155" strokeWidth="1"/>
  <text x="934.0" y="96.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Chart</text>
  <rect x="240" y="116" width="48" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="264.0" y="128.2" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">All 19</text>
  <rect x="294" y="116" width="78" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="333.0" y="128.2" fill="#94a3b8" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Deposited 13</text>
  <rect x="378" y="116" width="108" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="432.0" y="128.2" fill="#94a3b8" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">PA import failed 2</text>
  <rect x="492" y="116" width="98" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="541.0" y="128.2" fill="#94a3b8" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Rejected by PA 3</text>
  <rect x="596" y="116" width="113" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="652.5" y="128.2" fill="#94a3b8" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Validation failed 1</text>
  <rect x="240" y="146" width="272" height="300" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="164" fill="#94a3b8" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">00001</text>
  <text x="500" y="164" fill="#64748b" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">3</text>
  <rect x="248" y="172" width="256" height="40" rx="7" fill="rgba(74,158,255,0.08)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="256" y="183" width="58" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="285.0" y="194.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Deposited</text>
  <text x="344" y="189" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Nov 1, 2026 – Nov 30, 2026</text>
  <text x="344" y="203" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">19 · Outbound (sales) · IN — initial</text>
  <rect x="248" y="218" width="256" height="40" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="256" y="229" width="58" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="285.0" y="240.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Deposited</text>
  <text x="344" y="235" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Oct 1, 2026 – Oct 31, 2026</text>
  <text x="344" y="249" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">17 · Outbound (sales) · IN — initial</text>
  <rect x="248" y="264" width="256" height="40" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="256" y="275" width="62" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="287.0" y="286.2" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Sent to PA</text>
  <text x="344" y="281" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Nov 1, 2026 – Nov 30, 2026</text>
  <text x="344" y="295" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">21 · Inbound (purchases) · IN — initial</text>
  <text x="252" y="326" fill="#94a3b8" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">00040</text>
  <text x="500" y="326" fill="#64748b" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">4</text>
  <rect x="248" y="334" width="256" height="40" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="256" y="345" width="80" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="296.0" y="356.2" fill="#f87171" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Rejected by PA</text>
  <text x="352" y="351" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Aug 1, 2026 – Aug 31, 2026</text>
  <text x="352" y="365" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">8 · Outbound (sales) · IN — initial</text>
  <rect x="522" y="146" width="438" height="300" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="534" y="166" fill="#e2e8f0" fontSize="9.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NOV 1, 2026 – NOV 30, 2026</text>
  <rect x="534" y="176" width="58" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="563.0" y="187.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Deposited</text>
  <rect x="596" y="176" width="89" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="640.5" y="187.2" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Outbound (sales)</text>
  <rect x="689" y="176" width="71" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="724.5" y="187.2" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">IN — initial</text>
  <rect x="764" y="176" width="121" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="824.5" y="187.2" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">B2C + B2B international</text>
  <rect x="534" y="202" width="89" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="578.5" y="216.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Download XML</text>
  <rect x="629" y="202" width="145" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="701.5" y="216.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Resend to the platform</text>
  <rect x="534" y="234" width="99.0" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="542" y="249" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">REPORT</text>
  <text x="542" y="266" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">19</text>
  <rect x="639.0" y="234" width="99.0" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="647.0" y="249" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">COMPANY</text>
  <text x="647.0" y="266" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">00001</text>
  <rect x="744.0" y="234" width="99.0" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="752.0" y="249" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">INVOICES</text>
  <text x="752.0" y="266" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">142</text>
  <rect x="849.0" y="234" width="99.0" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="857.0" y="249" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ISSUER</text>
  <text x="857.0" y="266" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">123456789</text>
  <text x="534" y="292" fill="#4a9eff" fontSize="8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">STATUS MESSAGE</text>
  <text x="534" y="306" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Deposited</text>
  <text x="534" y="326" fill="#4a9eff" fontSize="8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">PLATFORM</text>
  <text x="534" y="340" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Platform flow id  ·  a1b2c3d4-…-f9e8</text>
  <text x="534" y="360" fill="#4a9eff" fontSize="8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">HISTORY</text>
  <rect x="534" y="368" width="80" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="574.0" y="379.2" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Report created</text>
  <rect x="618" y="368" width="62" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="649.0" y="379.2" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Sent to PA</text>
  <rect x="684" y="368" width="112" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="740.0" y="379.2" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Pending PA processing</text>
  <rect x="800" y="368" width="58" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="829.0" y="379.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Deposited</text>
  <text x="534" y="404" fill="#4a9eff" fontSize="8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">SUMS PER TRANSACTION TYPE</text>
  <text x="534" y="418" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">B2C · EUR · 120 invoices  |  B2B international · EUR · 22 invoices</text>
  <text x="534" y="436" fill="#4a9eff" fontSize="8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">INVOICES  —  a row opens the invoice</text>
  <rect x="20" y="70" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="85" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Actions</text>
  <text x="30" y="98" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">generate · next period · status</text>
  <line x1="200" y1="87.0" x2="240" y2="93" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erl-arrow)"/>
  <rect x="20" y="118" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="133" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Status chips</text>
  <text x="30" y="146" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">count per status</text>
  <line x1="200" y1="135.0" x2="240" y2="125" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erl-arrow)"/>
  <rect x="20" y="170" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Grouped by company</text>
  <text x="30" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">period · report · direction · type</text>
  <line x1="200" y1="187.0" x2="248" y2="162" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erl-arrow)"/>
  <rect x="20" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A report picked</text>
  <text x="30" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">read on the right</text>
  <line x1="200" y1="247.0" x2="248" y2="196" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erl-arrow)"/>
  <rect x="1000" y="70" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="85" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Reader or table</text>
  <text x="1010" y="98" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">same reports, two layouts</text>
  <line x1="1000" y1="87.0" x2="859" y2="93" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erl-arrow)"/>
  <rect x="1000" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Flows</text>
  <text x="1010" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">both, B2C or B2B international</text>
  <line x1="1000" y1="167.0" x2="885" y2="184" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erl-arrow)"/>
  <rect x="1000" y="205" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="220" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Row actions</text>
  <text x="1010" y="233" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">XML · resend · check · regenerate</text>
  <line x1="1000" y1="222.0" x2="774" y2="213" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erl-arrow)"/>
  <rect x="1000" y="320" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="335" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Platform flow id</text>
  <text x="1010" y="348" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">kept at the deposit</text>
  <line x1="1000" y1="337.0" x2="948" y2="336" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erl-arrow)"/>
  <rect x="1000" y="390" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="405" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The report's tabs</text>
  <text x="1010" y="418" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">history · sums · invoices</text>
  <line x1="1000" y1="407.0" x2="948" y2="404" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erl-arrow)"/>
</svg>

---

## The list \{#list\}

The screen opens in the **Reader** view: the reports grouped by **company**, each card giving its status, its period, its number, its direction and its document type. Above the cards, chips count the reports per **status**, **direction** and **document type** (a value shared by every report gives no chip); a click narrows the list. A report picked is read on the right — its tags (status, direction, type, flows), its actions, its key facts (report, company, invoices, issuer, created), its status message, then the content of its tabs.

The **Table** view shows the same reports as a grid, with the usual tools — search, advanced filters, views, group, columns and export:

| Column | Description |
|---|---|
| **Report** | Report number. |
| **Company** | Company the report declares for. |
| **Direction** | *Outbound (sales)* or *Inbound (purchases)*. |
| **Document type** | `IN` / `RE` / `CO` / `MO`. |
| **Flows** | *B2C + B2B international*, *B2C* or *B2B international*. |
| **Period start** / **Period end** | The declaration period. |
| **Status** | Lifecycle status — see [Lifecycle statuses](#lifecycle-statuses). |
| **Invoices** | Number of invoices included. |
| **Created** | Generation timestamp. |
| **Issuer** | The declaring company's identifier (SIREN). |
| **Status message** | Last message — typically the platform's reason for a refusal. |

The list reads up to 1,000 reports, newest first.

### A report's window \{#report-window\}

A row opens the report's window, on five tabs:

| Tab | Content |
|---|---|
| **Report** | The fields of the list. |
| **Platform** | The **Platform flow id** of the deposit, the status and the status message. |
| **History** | Every status the report went through — step, date, status and message —, oldest first. |
| **Sums per transaction type** | The report's invoices summed per transaction type and currency: invoices, excl. VAT, VAT, incl. VAT. |
| **Invoices** | Every invoice of the report — DOC, DCT, company, issue date, party name, transaction type, excl. VAT, VAT, incl. VAT, currency. A row opens the [invoice window](./invoices.md). |

The *Invoices* tab is a snapshot: it records the invoices as they were at generation time. Edits made to those invoices afterwards do not alter the submitted report.

### A report's actions \{#row-actions\}

A row's menu, and the reader's buttons, offer what fits the report's status:

| Action | Offered | What it does |
|---|---|---|
| **Download XML** | Always | Downloads the report's XML, as sent to the platform (`ereporting-<report>.xml`). |
| **Resend to the platform** | Every report but a cancelled one | Sends the report again, after a confirmation — **exactly as an e-reporting run does**: the company's e-reporting settings, by API or SFTP, and the e-reporting statuses. Useful after a transient error (`9954`). |
| **Check status** | Sent or pending | Asks the platform what became of that report — see [The platform's acknowledgement](#acknowledgement). |
| **Regenerate** | Created, skipped, send failed, import failed, rejected or validation failed | Cancels the report and builds its period again as a new report, after a confirmation — see [Regenerate a report](#regenerate-a-report). |

---

## Generate e-reports \{#generate-dialog\}

**Generate…** on the toolbar builds and submits reports for a chosen company, direction, flows and period.

<svg viewBox="0 0 1200 310" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="erg-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="erg-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="erg-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="erg-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="300" y="20" width="600" height="270" rx="14" fill="url(#erg-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="320" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Generate e-reports</text>
  <line x1="300" y1="62" x2="900" y2="62" stroke="#1f2937" strokeWidth="1"/>
  <text x="320" y="86" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">COMPANY</text>
  <rect x="320" y="94" width="270.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="330" y="108.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">Every company ▾</text>
  <text x="610.0" y="86" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DIRECTIONS</text>
  <rect x="610.0" y="94" width="270.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="620.0" y="108.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Both directions ▾</text>
  <text x="320" y="136" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FLOWS</text>
  <rect x="320" y="144" width="270.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="330" y="158.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">B2C + B2B international ▾</text>
  <text x="610.0" y="136" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DOCUMENT TYPE</text>
  <rect x="610.0" y="144" width="270.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="620.0" y="158.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">IN — initial ▾</text>
  <text x="320" y="186" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PERIOD START</text>
  <rect x="320" y="194" width="270.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="330" y="208.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">yyyy-mm-dd</text>
  <text x="610.0" y="186" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PERIOD END</text>
  <rect x="610.0" y="194" width="270.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="620.0" y="208.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">yyyy-mm-dd</text>
  <line x1="300" y1="236" x2="900" y2="236" stroke="#1f2937" strokeWidth="1"/>
  <rect x="800" y="250" width="80" height="22" rx="5" fill="url(#erg-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="840.0" y="264.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Confirm</text>
  <rect x="714" y="250" width="78" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="753.0" y="264.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Cancel</text>
  <rect x="40" y="96" width="220" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="50" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Blank company</text>
  <text x="50" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">every company set up for e-reporting</text>
  <line x1="260" y1="113.0" x2="320" y2="104" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erg-arrow)"/>
  <rect x="40" y="146" width="220" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="50" y="161" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Flows</text>
  <text x="50" y="174" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">both, B2C only, B2B international only</text>
  <line x1="260" y1="163.0" x2="320" y2="154" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erg-arrow)"/>
  <rect x="40" y="196" width="220" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="50" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Blank period</text>
  <text x="50" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">each company's next one</text>
  <line x1="260" y1="213.0" x2="320" y2="204" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erg-arrow)"/>
  <rect x="940" y="96" width="220" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="950" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Directions</text>
  <text x="950" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">sales, purchases or both</text>
  <line x1="940" y1="113.0" x2="880.0" y2="104" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erg-arrow)"/>
  <rect x="940" y="146" width="220" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="950" y="161" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Document type</text>
  <text x="950" y="174" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">IN · RE · CO · MO</text>
  <line x1="940" y1="163.0" x2="880.0" y2="154" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erg-arrow)"/>
  <rect x="940" y="246" width="220" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="950" y="261" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Confirm</text>
  <text x="950" y="274" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">asks once more, then waits for the run</text>
  <line x1="940" y1="263.0" x2="880" y2="261" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erg-arrow)"/>
</svg>

| Field | Description |
|---|---|
| **Company** | One company, or blank — **Every company**: every company set up for e-reporting. |
| **Directions** | **Both directions** *(default)*, **Outbound (sales)** or **Inbound (purchases)**. One report is produced per company and direction. |
| **Flows** | **B2C + B2B international** *(default)*: one report carrying both flows, or one per flow when the company's settings separate them — see [One report per flow](#one-report-per-flow). **B2C** or **B2B international**: a report of that flow only. |
| **Document type** | `IN — initial` *(default)*, `RE — corrective`, `CO — complementary` or `MO — modification`. |
| **Period start** / **Period end** | Both, or neither: blank, each company's **next period** is taken — the one after its last valid report for the direction, following the company's frequency. With a single flow picked, the period is the one still to declare for that flow. |

**Confirm** asks once more, then starts the generation **in the background** and waits for it: the message says how it ended, with the warnings and errors of the run (one line each). After three minutes the message says the generation goes on in NomaUBL: read the list again a moment later. Each report built is validated, then sent to the PA as the company's settings say; without sending, it stays at `9951` (*Generated, PA submission skipped*) and its XML can still be downloaded for offline review.

When no transmission ID is provided manually, the report is identified as **`{siren}-{flux}-{start}-{end}`**, so it stays stable across regenerations of the same period and lets the PA recognise identical retransmissions. The sender, issuer and business process blocks (TT-7 / TT-12 / TT-28 / TT-29) come from the [E-reporting settings](../configuration/system/ereporting.md) — sender (PA matricule, role `WK`), issuer (SIREN, scheme `0002` for French companies), business process (emitted on the B2B international invoices only).

### Next period of a company \{#next-period\}

**Next period of a company** asks for a **company**, a **direction** and the **flows**, and answers with the period NomaUBL would generate next — its dates, the frequency applied and where it comes from. With a single flow, it is the period after the last report covering that flow.

---

## Access

The e-invoicing reader, operator and administrator roles read the e-reports, their window and their XML. Generating, *Next period of a company* and **Regenerate** need NomaUBL's right `ereporting.generate`; **Resend to the platform** and **Check status** need `ereporting.resend` — the administrator role has both. See [Roles](../configuration/security/roles.md).

---

## Tips & best practices

- **Set the BAR routing first.** The list of invoices that ends up in flow 10.1 / 10.3 is driven by [Document Type / BAR Routing](../ubl-tools/ubl-defaults/document-type-bar-routing.md): `B2BINT` feeds flow 10.1 (per-invoice detail), `B2C` feeds flow 10.3 (aggregated). A misclassified invoice is missed by both — ensure every document type maps to one of `B2B`, `B2G`, `B2C`, `B2BINT`, `OUTOFSCOPE` before the first run.
- **Leave the period blank.** NomaUBL then takes each company's next period, following the frequency set for it, so the window matches the regulatory deadline; *Next period of a company* shows it beforehand.
- **Separate the flows only for a platform that asks for it.** A platform answering that it found several reports, or refusing a mixed declaration, calls for *One report per flow* on the companies concerned.
- **The platform flow id is the receipt.** It is kept at the deposit and confirmed by the platform's acknowledgement (`9955` Deposited). Use it as the proof of the declaration when responding to an audit.
- **Resend after a transient error, not after a rejection.** A `9954` (Send failed) is a network or HTTP failure — *Resend to the platform* recovers. A `9957` (Rejected by PA) or a `9956` (PA import failed) carries the platform's reason in the *Status message* — fix the upstream BAR or invoice data and **Regenerate**, do not resend as is.
- **Complete the counterparties named in the log.** An invoice whose customer or supplier has no SIREN, VAT number or foreign identifier is named in the run's log; set the identifier at the source so the next report declares it in full.
- **VAT data is read from the UBL document first.** When generating a report, NomaUBL reads the document-level `cac:TaxTotal/cac:TaxSubtotal` of each invoice's stored UBL — line-level subtotals are skipped to avoid double-counting. The VAT-summary table is used only as a fallback. If a B2C report ships with empty `<Transactions>` blocks although the invoices and their UBL documents are present, the VAT summary is most likely stale — regenerating from the UBL closes the gap.
- **Set the business process type of services.** A taxed B2C sale is declared as goods (`TLB1`) only when its business process type is `B1` to `B8`; check [Business Process Type](../ubl-tools/ubl-defaults/business-process-type.md) for the documents that sell goods.
