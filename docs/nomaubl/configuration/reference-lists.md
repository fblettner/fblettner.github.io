---
title: Reference Lists
description: "Catalogue of the standard French e-invoicing reference lists embedded in NomaUBL: ISO/UN/CEN code lists, Factur-X / EN 16931 business term values, and PA-side action and rejection codes."
keywords: [NomaUBL, reference lists, French e-invoicing, EN 16931, Factur-X, UNTDID, ISO 4217, ISO 3166, UN/ECE, BT-3, BT-23, BT-29, BT-118, VATEX, scheme IDs, JD Edwards, SAP, NetSuite]
---

# Reference Lists

The **Reference Lists** section gathers the **standard code lists** required by the French e-invoicing reform and by the underlying European semantic model (EN 16931 / Factur-X). Each list is a controlled vocabulary — country codes, currency codes, invoice types, VAT categories, etc. — that NomaUBL uses to validate UBL documents and populate dropdowns in the UI.

Most of these lists come from international standards (ISO, UN/CEFACT, CEN); a couple are PA-side codes specific to the French infrastructure (action codes, rejection reason codes). NomaUBL ships with a curated default content for each list; its labels can be customised (notably the bilingual FR/EN translations) and codes specific to the activity added.



This page applies to documents from any source system — JD Edwards, SAP, NetSuite, custom ERP — once the source is mapped to UBL.

---

## At a glance

<svg viewBox="0 0 1200 394" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nlvl-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nlvl-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nlvl-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nlvl-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="18" width="760" height="348" rx="14" fill="url(#nlvl-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Settings</text>
  <rect x="240" y="62" width="78" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="279.0" y="76.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">← Settings</text>
  <text x="330" y="77" fill="#94a3b8" fontSize="10.5" fontFamily="system-ui, sans-serif">Reference data</text>
  <text x="418.32" y="77" fill="#64748b" fontSize="10.5" fontFamily="system-ui, sans-serif">›</text>
  <text x="430.32" y="77" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">invoice-types</text>
  <rect x="905" y="62" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="932.5" y="76.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Remove</text>
  <rect x="853" y="62" width="44" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="875.0" y="76.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Copy</text>
  <text x="240" y="108" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Invoice Type Codes (UNTDID 1001 — BT-3)</text>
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
  <text x="310" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FRENCH LABEL</text>
  <text x="520" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ENGLISH LABEL</text>
  <text x="750" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">KIND</text>
  <text x="850" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">OFFERED</text>
  <rect x="240" y="184" width="720" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="200.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">380</text>
  <text x="310" y="200.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Facture commerciale</text>
  <text x="520" y="200.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Commercial invoice</text>
  <text x="750" y="200.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Invoice</text>
  <rect x="850" y="189.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="861.0" y="200.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="240" y="214" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="230.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">381</text>
  <text x="310" y="230.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Avoir</text>
  <text x="520" y="230.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Credit note</text>
  <text x="750" y="230.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Credit note</text>
  <rect x="850" y="219.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="861.0" y="230.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="240" y="244" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="260.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">384</text>
  <text x="310" y="260.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Facture rectificative</text>
  <text x="520" y="260.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Corrected invoice</text>
  <text x="750" y="260.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Invoice</text>
  <rect x="850" y="249.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="861.0" y="260.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="240" y="274" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="290.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">389</text>
  <text x="310" y="290.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Autofacture</text>
  <text x="520" y="290.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Self-billed invoice</text>
  <text x="750" y="290.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Invoice</text>
  <rect x="850" y="279.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="861.0" y="290.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="240" y="304" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="320.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">751</text>
  <text x="310" y="320.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Facture — informations comptables</text>
  <text x="520" y="320.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Invoice information for accounting</text>
  <text x="750" y="320.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Invoice</text>
  <rect x="850" y="309.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="861.0" y="320.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <text x="240" y="350" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">A row opens its form: code, kind, labels, offered</text>
  <rect x="20" y="120" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">One list, its codes</text>
  <text x="30" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">added, changed, deleted</text>
  <line x1="200" y1="137.0" x2="250" y2="192" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlvl-arrow)"/>
  <rect x="20" y="220" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="235" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Two labels</text>
  <text x="30" y="248" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">French and English</text>
  <line x1="200" y1="237.0" x2="340" y2="236" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlvl-arrow)"/>
  <rect x="1000" y="50" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="65" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A custom list</text>
  <text x="1010" y="78" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">new, describe, delete</text>
  <line x1="1000" y1="67.0" x2="778" y2="129" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlvl-arrow)"/>
  <rect x="1000" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Invoice types only</text>
  <text x="1010" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">kind and offered</text>
  <line x1="1000" y1="217.0" x2="820" y2="214" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlvl-arrow)"/>
  <rect x="1000" y="270" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="285" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Not offered</text>
  <text x="1010" y="298" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">kept, left out of the pickers</text>
  <line x1="1000" y1="287.0" x2="900" y2="335" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlvl-arrow)"/>
</svg>

---

## How each list is edited

Access: **Setup → Administration → Settings → Reference data**, then the list. Every reference list opens in the same **grid**; the difference is only in the codes themselves and the regulatory reference behind each.

| Column | Description |
|---|---|
| **Code** | The standard code, exactly as defined by the reference standard (e.g. `EUR`, `380`, `S`, `0088`). |
| **French label** | Label shown when the interface is in French. |
| **English label** | Label shown when the interface is in English. |
| **Kind** · **Offered** | *Invoice types only*: whether the code is an invoice or a credit note, and whether it is offered in the pickers — see [Invoice types](#invoice-types). |

**+ Add row** adds a code, **Bulk edit** changes several lines at once, a line opens its form (*Code*) and its menu deletes it. A change starts from the code as it stands: the fields not changed keep their value. The filters of the grid find a code or a label.

:::info[Custom (non-standard) lists]
The fifteen lists below are the regulated catalogs shipped with NomaUBL. Operator-defined lists — used to drive grid dropdowns and filters from outside data — live on a separate page: [Custom Lists](./custom-lists.md). Those can also be synced from an API or SQL connector instead of being edited row by row.
:::

---

## Standard lists shipped with NomaUBL

The fifteen reference lists below are built into NomaUBL and aligned with the regulation. They cover everything the French e-invoicing pipeline needs to validate UBL documents end-to-end.

| List | Standard / business term | Purpose |
|---|---|---|
| **Country Codes** | ISO 3166-1 alpha-2 | Two-letter country codes used for buyer / seller / delivery addresses. |
| **Currency Codes** | ISO 4217 — `BT-5` / `BT-6` | Document currency and accounting currency on invoices. |
| **Invoice Type Codes** | UNTDID 1001 — `BT-3` | Type of invoice document (e.g. commercial invoice, credit note, corrected invoice), each marked as an invoice or a credit note — see [below](#invoice-types). |
| **Note Type Codes** | UNTDID 4451 — `BT-22` | Qualifier of free-text notes attached to the invoice. |
| **Payment Means Codes** | UNTDID 4461 — `BT-81` | How the invoice is to be paid (transfer, direct debit, card, …). |
| **Profile IDs** | `BT-23` (*Cadre de facturation*) | Business process / invoicing framework identifier. |
| **Customization IDs** | `BT-24` | Specification identifier; it decides which Schematron flavour applies (CIUS-FR or extended CTC FR). |
| **Scheme IDs** | `BT-29` / `BT-30` / `BT-34` / `BT-49` / `BT-71` | Identifier scheme references (electronic addressing schemes, party identifier schemes). |
| **Unit of Measure Codes** | UN/ECE Recommendation 20 — `BT-130` | Quantity unit codes for invoice lines (piece, kilogram, hour, …). |
| **VAT Category Codes** | UN/ECE 5305 — `BT-118` / `BT-151` | VAT category at document and line level (standard rate, zero rated, exempt, reverse charge, …, including `L` Canary Islands IGIC and `M` Ceuta and Melilla IPSI). |
| **VATEX Exemption Reason Codes** | VATEX — `BT-121` | Codified VAT exemption reasons referenced when a line is exempt. |
| **VAT Point Date Codes** | UNTDID 2005 — `BT-8` | Whether VAT is due on the invoice date, the delivery date or the payment date. |
| **Document Reference Codes** | UNTDID 1153 — `BT-128-1` | Scheme of an invoiced object identifier (delivery note, purchase order…). |
| **Expected Action Codes** | `Y56ACTN` (*Action attendue*) | Action codes expected by the Plateforme Agréée (PA-side catalog). |
| **Rejection Reason Codes** | `Y56RSRC` (*Motif de rejet*) | Reasons returned by the PA when an invoice is rejected. |

The lists hold the complete code lists of their standard — for example 62 invoice type codes, 84 payment means codes, 30 units of measure. An upgrade **adds** the codes a list is missing and never removes or relabels a code already there, so labels adapted on an instance are kept.

### Invoice types: invoice or credit note \{#invoice-types\}

The *invoice-types* list has a **Kind** column, with *Invoice* or *Credit note* (the EN 16931 reading of each code; stored as `code = labelFr|labelEn|INVOICE` or `CREDIT`). Thirteen codes are credit notes out of the box: `81`, `83`, `261`, `262`, `296`, `308`, `381`, `396`, `420`, `458`, `502`, `503`, `532`. The type decides:

- whether the UBL is produced as a **CreditNote** document rather than an Invoice;
- how a document counts in the [Billing overview](../application/billing-overview.md) (credit notes are subtracted from the revenue);
- the **sign** of the B2C amounts in [e-reporting](../application/ereporting.md).

A code missing from the list, or listed without a type, follows the EN 16931 table.

The **Offered** column decides whether a code is offered. An unticked code stays in the list — its labels still show on existing invoices and its invoice / credit note type still applies — but it is left out of every picker: UBL defaults, invoice form, list and Explorer filters (stored as a fourth field `N`). A new installation has the 62 codes with only the **16 codes of French e-invoicing** active: `380`, `381`, `384`, `386`, `389`, `393`, `396`, `261`, `262`, `471`, `472`, `473`, `500` to `503`. An upgrade completes the type of the existing codes and never changes which ones are active.

---

## Tips & best practices

- **Stick to the standard codes.** Adding a custom code outside its referential breaks validation downstream — the PA, the receiver's PA and the PPF directory all expect the standard values.
- **Customise labels, not codes.** Translating a label to better fit your business vocabulary is safe; renaming the underlying code is not.
- **Bilingual labels are not optional.** Always fill both Label FR and Label EN — the UI falls back to the raw code when the active locale's label is empty.
- **Keep VATEX consistent with your VAT categories.** VATEX codes are only meaningful when paired with an exempting VAT category — using one without the other produces invalid invoices.
- **Action / Rejection codes are PA-defined.** If your PA renames or adds codes in its catalog, mirror the change here so the UI and the API payloads stay aligned.
