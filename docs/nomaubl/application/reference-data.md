---
title: Reference data
description: "NomaUBL's Reference data menu: Items, Address book (as a customer, as a supplier, transaction type), Business units, Accounts and Tax codes — what the invoice editor picks from and what an invoice is posted to in the ERP; typed by hand or synced from JD Edwards by the job nomaubl-reference-sync and its interfaces, a row typed by hand kept, a row gone from the ERP flagged; one sync per environment; who may read and change them."
keywords: [NomaUBL, reference data, items, address book, customers, suppliers, business units, accounts, tax codes, transaction type, tax explanation, revenue account, nomaubl-reference-sync, interfaces, F4101, F0101, F03012, F0401, F0006, F0901, F4008, JD Edwards, SAP, NetSuite, custom ERP]
---

# Reference data

The **Reference data** menu holds what the [invoice editor](./invoicing.md) picks from and what an invoice is posted to in the ERP: **Items**, **Address book**, **Business units**, **Accounts** and **Tax codes**. Each environment keeps its own rows — test and production apart. The rows are typed by hand, or copied from JD Edwards by the job `nomaubl-reference-sync`.

The reference data are kept beside NomaUBL's own tables, in NomaUBL's database. They serve [invoicing](./invoicing.md) and the [ERP integrations](../management/erp-integrations.md); the processing of the source documents does not read them.

Each screen is a grid — filters, views, columns, export; a row opens its record form, its fields grouped in tabs. The record forms end with the tab **Origin and changes**: *Origin* (`jde` for a synced row, `manual` for a row typed here), *Gone from the ERP* (the day the ERP stopped giving it), and who changed it last, when and from where.

---

## At a glance

<svg viewBox="0 0 1320 470" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nlrd-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nlrd-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nlrd-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nlrd-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="376" rx="14" fill="url(#nlrd-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Address book</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">The customers an invoice is addressed to and the suppliers a received one comes from — JD Edwards' address book, synced.</text>
  <rect x="240" y="80" width="57" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="268.5" y="94.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Add row</text>
  <rect x="303" y="80" width="67" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="336.5" y="94.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Bulk edit</text>
  <rect x="376" y="80" width="47" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="399.5" y="94.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Views</text>
  <rect x="429" y="80" width="57" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="457.5" y="94.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Filters</text>
  <rect x="492" y="80" width="57" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="520.5" y="94.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Columns</text>
  <rect x="555" y="80" width="52" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="581.0" y="94.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Export</text>
  <text x="1080" y="95" fill="#64748b" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">4 rows</text>
  <rect x="240" y="114" width="520" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="131.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ACCOUNT</text>
  <text x="310" y="131.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NAME</text>
  <text x="420" y="131.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SIREN</text>
  <text x="504" y="131.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CITY</text>
  <text x="564" y="131.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CUSTOMER</text>
  <text x="622" y="131.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SUPPLIER</text>
  <text x="694" y="131.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ORIGIN</text>
  <rect x="240" y="146" width="520" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="162.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1001</text>
  <text x="310" y="162.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="420" y="162.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">123456789</text>
  <text x="504" y="162.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Lyon</text>
  <rect x="564" y="151.0" width="32" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="580.0" y="162.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Yes</text>
  <rect x="622" y="151.0" width="27" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="635.5" y="162.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">No</text>
  <text x="694" y="162.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">jde</text>
  <rect x="240" y="176" width="520" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="192.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1002</text>
  <text x="310" y="192.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Beta SARL</text>
  <text x="420" y="192.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">987654321</text>
  <text x="504" y="192.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Paris</text>
  <rect x="564" y="181.0" width="32" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="580.0" y="192.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Yes</text>
  <rect x="622" y="181.0" width="27" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="635.5" y="192.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">No</text>
  <text x="694" y="192.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">jde</text>
  <rect x="240" y="206" width="520" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="222.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">2001</text>
  <text x="310" y="222.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Gamma SAS</text>
  <text x="420" y="222.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">456789123</text>
  <text x="504" y="222.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Nantes</text>
  <rect x="564" y="211.0" width="27" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="577.5" y="222.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">No</text>
  <rect x="622" y="211.0" width="32" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="638.0" y="222.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Yes</text>
  <text x="694" y="222.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">jde</text>
  <rect x="240" y="236" width="520" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="252.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">ACME-2</text>
  <text x="310" y="252.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">ACME Services</text>
  <text x="420" y="252.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">123456789</text>
  <text x="504" y="252.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Lyon</text>
  <rect x="564" y="241.0" width="32" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="580.0" y="252.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Yes</text>
  <rect x="622" y="241.0" width="27" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="635.5" y="252.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">No</text>
  <text x="694" y="252.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">manual</text>
  <rect x="776" y="114" width="304" height="262" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="788" y="134" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">ACME — record form</text>
  <rect x="788" y="146" width="280" height="18" rx="5" fill="rgba(255,255,255,0.04)" stroke="#334155" strokeWidth="1"/>
  <text x="928.0" y="158.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Address</text>
  <rect x="788" y="167" width="280" height="18" rx="5" fill="rgba(255,255,255,0.04)" stroke="#334155" strokeWidth="1"/>
  <text x="928.0" y="179.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Address and contact</text>
  <rect x="788" y="188" width="280" height="18" rx="5" fill="rgba(255,255,255,0.04)" stroke="#334155" strokeWidth="1"/>
  <text x="928.0" y="200.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Usual terms</text>
  <rect x="788" y="209" width="280" height="18" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="928.0" y="221.5" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">As a customer</text>
  <rect x="788" y="230" width="280" height="18" rx="5" fill="rgba(255,255,255,0.04)" stroke="#334155" strokeWidth="1"/>
  <text x="928.0" y="242.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">As a supplier</text>
  <rect x="788" y="251" width="280" height="18" rx="5" fill="rgba(255,255,255,0.04)" stroke="#334155" strokeWidth="1"/>
  <text x="928.0" y="263.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Origin and changes</text>
  <text x="788" y="288" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TRANSACTION TYPE</text>
  <rect x="788" y="294" width="180" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="798" y="309.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">B2B</text>
  <text x="954" y="310" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">▾</text>
  <text x="788" y="334" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">VAT CODE</text>
  <rect x="788" y="340" width="100" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="798" y="355.5" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">FR20</text>
  <text x="902" y="334" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TAX EXPLANATION</text>
  <rect x="902" y="340" width="150" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="912" y="355.5" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">V</text>
  <rect x="20" y="82" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="97" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Typed by hand</text>
  <text x="30" y="110" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Add row — administrators</text>
  <line x1="200" y1="99.0" x2="240" y2="91" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlrd-arrow)"/>
  <rect x="20" y="170" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Account</text>
  <text x="30" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the JD Edwards address number</text>
  <line x1="200" y1="187.0" x2="250" y2="160" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlrd-arrow)"/>
  <rect x="360" y="412" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="370" y="427" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Customer / Supplier</text>
  <text x="370" y="440" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">an entry may be both</text>
  <line x1="540" y1="429.0" x2="580" y2="262" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlrd-arrow)"/>
  <rect x="580" y="412" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="590" y="427" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Origin</text>
  <text x="590" y="440" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">jde (synced) or manual (typed)</text>
  <line x1="580" y1="429.0" x2="710" y2="262" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlrd-arrow)"/>
  <rect x="1120" y="210" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="225" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">As a customer</text>
  <text x="1130" y="238" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">type, tax code and explanation</text>
  <line x1="1120" y1="227.0" x2="1068" y2="218" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlrd-arrow)"/>
  <rect x="1120" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Tax code + explanation</text>
  <text x="1130" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">what JD Edwards posts with</text>
  <line x1="1120" y1="347.0" x2="1052" y2="352" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlrd-arrow)"/>
</svg>

---

## Items \{#items\}

**Reference data → Items**: what an invoice line is picked from. A line picked with an item takes its description, unit, price, VAT and identifiers — see [Lines start with the item](./invoicing.md#items).

| Tab | Fields |
|---|---|
| **Item** | *Item* (the code, the key), *Description*, *Family*, *Active*, *Long description*. |
| **Price and VAT** | *Unit price*, *Currency*, *Unit*, *VAT code*, *VAT rate (%)*, *Exemption reason*, **Revenue account (ERP)** — the G/L account an ERP invoice's line takes at first. |
| **Identifiers** | *GTIN*, *Classification*, *Classification list*. |
| **Origin and changes** | *Origin*, *JD Edwards item number*, *Gone from the ERP*, the audit fields. |

The **VAT code** is picked among the ERP's tax codes in force ([Tax codes](#tax-codes)) — or, without an ERP, NomaUBL's AFNOR VAT categories. An item with a VAT code of its own keeps it on its lines (a reduced rate, an exempt item); an item without one takes its customer's. JD Edwards has no VAT code on the item: the sync never writes one, nor the revenue account, and keeps what is set here.

---

## Address book \{#address-book\}

**Reference data → Address book**: the customers an invoice is addressed to and the suppliers a received one comes from. One entry per JD Edwards address number (*Account*), flagged **Customer**, **Supplier** or both. The invoice editor offers the active customers on a customer invoice and the active suppliers on a [supplier invoice](./invoicing.md#supplier-invoices); a received invoice sent to the ERP finds its supplier here.

| Tab | Fields |
|---|---|
| **Address** | *Account*, *Name*, *Trading name*, *Active*, *Customer*, *Supplier*, *SIREN*, *SIRET*, *VAT number*, *Electronic address*, *Its scheme*. |
| **Address and contact** | *Street*, *Address line 2*, *Postal code*, *City*, *Country*, *Contact*, *E-mail*, *Phone*. |
| **Usual terms** | *Currency*, *Payment means*, *Payment days* (the due date, in days after the issue date), *Buyer reference*, *Business unit*, *Payment terms*. |
| **As a customer** | *Transaction type*, *VAT code*, *Tax explanation*. |
| **As a supplier** | *VAT code*, *Tax explanation*. |

### As a customer, as a supplier \{#as-customer\}

- **Transaction type** — B2B, B2G, B2C, B2BINT…, NomaUBL's document types as the installation describes them: what this customer's invoices are taken as by NomaUBL, unless the template or the invoice says another — see [The Integration section](./invoicing.md#integration). The sync never writes it: set it here.
- **VAT code** and **Tax explanation** — what JD Edwards posts the invoice with: the customer's (from its receivables setup) on an issued invoice, the supplier's (from its payables setup) on a received one, unless a line has its own code. A tax code without its explanation is refused before the ERP is called — see [Checks before any Service](../management/erp-integrations.md#checks).
- **Business unit** (*Usual terms*) — where the ERP records the invoice when the invoice sets none.

---

## Business units \{#business-units\}

**Reference data → Business units**: the business units an invoice is posted under — branch, plant, cost centre. Fields: *Business unit* (the key), *Name*, *Company*, *Business unit type*, *Active*. The invoice editor offers those of the invoice's company — see [The accounts of the invoice's company](./invoicing.md#company-accounts).

---

## Accounts \{#accounts\}

**Reference data → Accounts**: the G/L accounts an invoice's amount is distributed to — the posting accounts only. Fields: *Account* (*business unit.object.subsidiary*, the key), *Name*, *Company*, *Business unit*, *Object account*, *Detail*, *Posting edit code*, *Active*. The invoice editor reads the accounts of the invoice's company only; the screen shows up to 10,000 rows — filter on *Company* to see one company's.

---

## Tax codes \{#tax-codes\}

**Reference data → Tax codes**: the ERP's tax codes, read only — filled by the sync alone. Fields: *Tax code*, *Description*, *VAT rate (%)*, *In force from*, *In force until*, *Active*, *Gone from the ERP*, *Changed on*. One row per dated rate: the editor offers each code's row in force today.

They are what an item's *VAT code* and an [ERP invoice's lines](./invoicing.md#erp-lines) are picked in. A code becomes the UBL's VAT category and rate through the UBL defaults ([VAT rate by source code](../ubl-tools/ubl-defaults/vat-categories.md#vat-rate-by-source)), as NomaUBL converts JD Edwards' invoices.

---

## Filled from JD Edwards \{#sync\}

The job **`nomaubl-reference-sync`** — *Items and address book from JD Edwards* in **Sync → Scheduled jobs** ([Scheduled jobs](../sync/scheduled-jobs/overview.md)) — fills the five screens from JD Edwards, one step per screen: *items*, *address-book*, *business-units*, *accounts*, *tax-codes*. Its schedule *Every night* (02:30) is delivered switched off. Run `nomaubl-init-db` once first: it creates the tables — see [The invoicing tables](../installation/application.md#invoicing-tables).

Each step is an interface of **Liberty Next → Build → Interfaces** — see [Interfaces](../../liberty/framework/interfaces.md):

| Step | Interface |
|---|---|
| items | `nomaubl_items_jde` |
| address-book | `nomaubl_address_book_jde` |
| business-units | `nomaubl_business_units_jde` |
| accounts | `nomaubl_accounts_jde` |
| tax-codes | `nomaubl_tax_codes_jde` |

What the sync does:

- **Merged** on the environment and the JD Edwards key: a row it brings is added or updated (*Origin* `jde`).
- **A row typed by hand** (*Origin* `manual`) is never touched.
- **A row JD Edwards no longer gives** is never deleted — a template may still name it: *Gone from the ERP* takes the day it went, and the row leaves the editor's lists.
- **What the sync does not write is kept**: an item's VAT code and revenue account, a customer's transaction type.
- **The environment the job runs on**: the rows are written for the NomaUBL environment of the run — the job's *Environment*, or its schedule's (one schedule per environment); none named, the main environment. Run by hand, the job fills the environment picked in *Run with parameters*. The items, address book, business units, accounts and tax codes of every environment come from JD Edwards, each environment keeping its own rows.

:::info[JDE-specific]
The sources: the items (F4101) with their base price (F4106 — no branch, customer or group, in EUR, the price that expires last); the address book (F0101 entries flagged A/R or A/P) with the customer master (F03012) or the supplier master (F0401), the address (F0116), the payment terms (F0014) and the e-mail (F01151); the business units (F0006); the posting accounts (F0901); the tax rates / areas (F4008). JD Edwards' codes are not UBL's: the interfaces map the unit (UOM → UN/ECE rec. 20) and the payment instrument (→ UNCL 4461), and read the price in EUR — adjust them to the installation.
:::

Another ERP: the rows are typed by hand, or brought by an interface of the installation's own into the same screens.

---

## Who may read and change \{#rights\}

| Role | Reference data |
|---|---|
| E-invoicing reader | Reads every screen. |
| E-invoicing operator | Reads every screen; creates invoices from them. |
| E-invoicing administrator | Adds, changes and deletes rows — *Tax codes* excepted, read only for everyone. |

*Reader, every application* reads every screen too. See [Roles](../configuration/security/roles.md).

---

## Tips & best practices

- **Run the sync before the first invoice**, then switch its nightly schedule on: the editor's lists follow JD Edwards without anyone typing them.
- **Set what JD Edwards does not hold** — a customer's transaction type, an item's own VAT code or revenue account — here: the sync keeps it.
- **Type a missing entry by hand** rather than waiting for the next sync: it is kept, and the sync never overwrites it.
- **A refusal names a missing tax explanation?** Complete the customer's or supplier's tab here, or in JD Edwards' customer or supplier master before the next sync.
