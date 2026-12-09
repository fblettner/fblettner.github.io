---
title: Invoicing from Liberty
description: "NomaUBL in Liberty — invoicing from Liberty: a new invoice started blank or from a template, its lines from the items, its customer from the address book, its company and document type picked in lists, the Integration section (transaction type, business unit, revenue account), ERP invoices with the ERP's tax code and account on each line, Send to the ERP when saved, the number given by the ERP at save, supplier invoices entered by hand, and invoice templates. Liberty only."
keywords: [NomaUBL, Liberty, invoicing, invoice editor, new invoice, invoice templates, items, address book, customer, supplier invoice, voucher, transaction type, business unit, revenue account, tax code, G/L account, ERP invoice, send to the ERP, ERP number, numbering, whole-invoice discount, JD Edwards, SAP, NetSuite, custom ERP]
---

# Invoicing from Liberty

Liberty's invoice editor makes the invoices that come from no other system: **customer invoices** created in Liberty and **supplier invoices** entered by hand. A line starts with an **item**, the customer or the supplier comes from the **address book**, a **template** fills what repeats, and an invoice an ERP integration takes is **sent to the ERP when it is saved** — with the ERP's tax code and account on each line and, when the ERP numbers its invoices, the ERP's number. Start: **Daily → E-Invoicing → New invoice**; templates: **Setup → Integrations → Invoice templates**.

:::info[Liberty only]
Items, the address book, invoice templates and the sending to an ERP belong to NomaUBL's Liberty application. NomaUBL's own editor ([Create / Edit invoice](../application/invoice-actions.md#create-invoice)) has none of them: NomaUBL stores the invoice, Liberty adds what it is made from and where it goes next.
:::

The editor itself — its sections, its entry forms, NomaUBL's own code behind it — is described in [The invoice editor](./invoices.md#editor). What the lists are made of: [Reference data](./reference-data.md). The ERP side — what an integration sends, its checks, its log: [ERP integrations](./erp-integrations.md).

---

## At a glance

<svg viewBox="0 0 1320 502" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nliv-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nliv-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nliv-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nliv-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="412" rx="14" fill="url(#nliv-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">New invoice</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Started from the template Monthly maintenance — an ERP invoice for ACME.</text>
  <rect x="240" y="84" width="170" height="36" rx="7" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="99" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Invoice Header</text>
  <text x="250" y="112" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">to fill · 2026-12-09</text>
  <rect x="240" y="125" width="170" height="36" rx="7" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="140" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Supplier</text>
  <text x="250" y="153" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Company 00001</text>
  <rect x="240" y="166" width="170" height="36" rx="7" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="181" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Customer</text>
  <text x="250" y="194" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">ACME</text>
  <rect x="240" y="207" width="170" height="36" rx="7" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="222" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Payment</text>
  <text x="250" y="235" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">30 – Credit transfer</text>
  <rect x="240" y="248" width="170" height="36" rx="7" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="250" y="263" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Invoice Lines</text>
  <text x="250" y="276" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">2 line(s) · 1,000.00</text>
  <rect x="240" y="289" width="170" height="36" rx="7" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="304" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Totals</text>
  <text x="250" y="317" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">1,200.00 EUR</text>
  <rect x="240" y="330" width="170" height="36" rx="7" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="345" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Integration</text>
  <text x="250" y="358" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">B2B · 100 · 100.7010</text>
  <rect x="420" y="84" width="660" height="164" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="430" y="104" fill="#cbd5e1" fontSize="7.5" fontWeight="700" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">#</text>
  <text x="448" y="104" fill="#cbd5e1" fontSize="7.5" fontWeight="700" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">ITEM ID</text>
  <text x="524" y="104" fill="#cbd5e1" fontSize="7.5" fontWeight="700" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">DESCRIPTION</text>
  <text x="628" y="104" fill="#cbd5e1" fontSize="7.5" fontWeight="700" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">QTY</text>
  <text x="658" y="104" fill="#cbd5e1" fontSize="7.5" fontWeight="700" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">UNIT</text>
  <text x="694" y="104" fill="#cbd5e1" fontSize="7.5" fontWeight="700" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">UNIT PRICE</text>
  <text x="752" y="104" fill="#cbd5e1" fontSize="7.5" fontWeight="700" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">TAX CODE (ERP)</text>
  <text x="844" y="104" fill="#cbd5e1" fontSize="7.5" fontWeight="700" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">VAT</text>
  <text x="896" y="104" fill="#cbd5e1" fontSize="7.5" fontWeight="700" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">ACCOUNT (ERP)</text>
  <text x="978" y="104" fill="#cbd5e1" fontSize="7.5" fontWeight="700" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">AMOUNT</text>
  <line x1="430" y1="112" x2="1070" y2="112" stroke="#1f2937" strokeWidth="1"/>
  <text x="430" y="135" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">1</text>
  <rect x="448" y="122" width="70" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="458" y="135.5" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">ITEM-001</text>
  <rect x="524" y="122" width="98" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="534" y="135.5" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Support day</text>
  <rect x="628" y="122" width="24" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="638" y="135.5" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">2</text>
  <rect x="658" y="122" width="30" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="668" y="135.5" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">C62</text>
  <rect x="694" y="122" width="52" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="704" y="135.5" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">400.00</text>
  <rect x="752" y="122" width="86" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="762" y="135.5" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">FR20</text>
  <text x="844" y="135" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">S · 20 %</text>
  <rect x="896" y="122" width="76" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="906" y="135.5" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">100.7010</text>
  <text x="1020" y="135" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">800.00</text>
  <text x="430" y="163" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">2</text>
  <rect x="448" y="150" width="70" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="458" y="163.5" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">ITEM-002</text>
  <rect x="524" y="150" width="98" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="534" y="163.5" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Travel</text>
  <rect x="628" y="150" width="24" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="638" y="163.5" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">1</text>
  <rect x="658" y="150" width="30" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="668" y="163.5" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">C62</text>
  <rect x="694" y="150" width="52" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="704" y="163.5" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">200.00</text>
  <rect x="752" y="150" width="86" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="762" y="163.5" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">FR20</text>
  <text x="844" y="163" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">S · 20 %</text>
  <rect x="896" y="150" width="76" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="906" y="163.5" fill="#475569" fontSize="8.5" fontFamily="ui-monospace, monospace">100.7010</text>
  <text x="1020" y="163" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">200.00</text>
  <rect x="430" y="182" width="82" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="471.0" y="196.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Add a line</text>
  <text x="430" y="232" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Tax code (ERP): the item's own, else the customer's · VAT: what that code gives, read-only</text>
  <text x="430" y="246" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Account (ERP): the item's revenue account; blank — the invoice's (Integration section)</text>
  <text x="430" y="218" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Item ID: picked among the items — it fills the description, unit, price and VAT, each still changeable</text>
  <line x1="240" y1="380" x2="1080" y2="380" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="407" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Total excl. VAT 1,000.00   VAT 200.00   Amount payable 1,200.00 EUR</text>
  <rect x="653.96" y="399" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M656.46,404.5 L658.76,406.8 L662.76,402" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="670.96" y="408" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Send to the ERP when saved</text>
  <rect x="812.0" y="395" width="102" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="863.0" y="409.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Save as template</text>
  <rect x="920.0" y="395" width="52" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="946.0" y="409.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Cancel</text>
  <rect x="978.0" y="395" width="102" height="22" rx="5" fill="url(#nliv-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1029.0" y="409.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save the invoice</text>
  <rect x="20" y="92" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="107" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Sections</text>
  <text x="30" y="120" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">each says what it holds</text>
  <line x1="200" y1="109.0" x2="240" y2="105" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nliv-arrow)"/>
  <rect x="20" y="340" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="355" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Integration</text>
  <text x="30" y="368" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">transaction type, unit, account</text>
  <line x1="200" y1="357.0" x2="240" y2="351" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nliv-arrow)"/>
  <rect x="1120" y="92" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="107" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Tax code (ERP)</text>
  <text x="1130" y="120" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the ERP's codes in force</text>
  <line x1="1120" y1="109.0" x2="812" y2="120" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nliv-arrow)"/>
  <rect x="1120" y="170" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Account (ERP)</text>
  <text x="1130" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the company's accounts</text>
  <line x1="1120" y1="187.0" x2="990" y2="180" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nliv-arrow)"/>
  <rect x="593.96" y="454" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="603.96" y="469" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Sent when saved</text>
  <text x="603.96" y="482" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ticked from the template</text>
  <line x1="593.96" y1="471.0" x2="659.96" y2="413" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nliv-arrow)"/>
  <rect x="813.96" y="454" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="823.96" y="469" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Save as template</text>
  <text x="823.96" y="482" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">what repeats, for next time</text>
  <line x1="813.96" y1="471.0" x2="864.0" y2="417" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nliv-arrow)"/>
</svg>

---

## A new invoice \{#new-invoice\}

**New invoice** on **Daily → E-Invoicing** — offered when the user's NomaUBL role grants `invoice.create` — first asks **what to start from**:

| Tile | What it gives |
|---|---|
| **Blank invoice** | The entry form's defaults only. |
| **A template** | The user's own templates and the shared ones, the most used first: each says its customer (or *No customer*), its description, whose it is (*Mine*, *Mine, shared*, *By JSMITH*) and *Used N×*. The two [delivered templates](#delivered) are named in the user's language. |

*Search a template…* narrows the tiles; **Manage templates** opens [the templates' list](#template-list). One click opens the editor. Without any template, the editor opens blank at once.

Started from a template, the invoice takes the template's header, customer, lines, terms and discount, in the template's own entry form; its number and its dates are its own — the due date is the template's number of days after the issue date. It also takes the template's company and document type, what NomaUBL records it under, its transaction type, its business unit and revenue account, and whether it is [sent to the ERP](#send).

### Company and document type \{#header\}

**Company** and **Document type** are lists: NomaUBL's companies and document types — without a company list, the companies of the sellers set in the [UBL defaults](../ubl-tools/ubl-defaults/suppliers-companies.md). A code the list does not hold may still be typed. Picking the company also fills the seller with that company's seller from the UBL defaults (on a [supplier invoice](#supplier-invoices): the buyer). Both name the invoice in NomaUBL and cannot be changed once it is saved.

### Lines start with the item \{#items\}

A line's first column is the **item**, picked in the shared dropdown — a code or a few words typed, or *Open as a table* — among the active items of [Reference data → Items](./reference-data.md#items), all of them. The item fills the description, the item description, the unit, the price, the VAT and its exemption reason, the GTIN and the classification; each stays changeable. A code that is no item stays as typed.

The VAT a line takes:

1. the item's own **VAT code**, turned into the AFNOR VAT category and rate through the UBL defaults' [VAT rate by source code](../ubl-tools/ubl-defaults/vat-categories.md#vat-rate-by-source) — exact codes before wildcards; a code they do not map keeps its own rate;
2. else the **customer's tax code**, the same way;
3. else the item's own rate.

### The customer from the address book \{#customer\}

The *Customer* section offers first **A customer of the address book…** — the active entries of [Reference data → Address book](./reference-data.md#address-book) flagged *Customer*, listed with their SIREN and city. The one picked fills the buyer (name, SIREN, SIRET, VAT number, electronic address, address, contact) and the invoice's currency, payment means, payment terms, buyer reference and due date — its payment days after the issue date. Its tax code goes on the lines of items without a VAT code of their own.

The search of a company by name, SIREN or SIRET and the directory's electronic addresses stay below. The address book entry picked is kept with the invoice: it is the customer the ERP receives, never another entry of the same name.

### The whole-invoice discount \{#discount\}

In *Allowances / Charges*, **Discount on the whole document** takes a percentage: *Apply* adds one discount per VAT rate, computed on the lines of that rate and following them when they change. Each discount carries its reason — code `95` of UNCL 5189, *Discount* — as EN 16931 requires (BR-33), so the platform accepts it.

---

## The Integration section \{#integration\}

<svg viewBox="0 0 1320 426" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nlii-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nlii-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nlii-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nlii-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="336" rx="14" fill="url(#nlii-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">New invoice</text>
  <rect x="240" y="62" width="170" height="36" rx="7" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="77" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Customer</text>
  <text x="250" y="90" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">ACME</text>
  <rect x="240" y="103" width="170" height="36" rx="7" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="118" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Invoice Lines</text>
  <text x="250" y="131" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">2 line(s) · 1,000.00</text>
  <rect x="240" y="144" width="170" height="36" rx="7" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="159" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Totals</text>
  <text x="250" y="172" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">1,200.00 EUR</text>
  <rect x="240" y="185" width="170" height="36" rx="7" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="250" y="200" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Integration</text>
  <text x="250" y="213" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">B2B · 100 · 100.7010</text>
  <rect x="420" y="62" width="660" height="236" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="434" y="84" fill="#4a9eff" fontSize="9" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">TAKEN BY NOMAUBL AS</text>
  <text x="434" y="104" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TRANSACTION TYPE</text>
  <rect x="434" y="110" width="300" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="444" y="125.5" fill="#475569" fontSize="9.5" fontFamily="system-ui, sans-serif">The address book's B2B</text>
  <text x="720" y="126" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">▾</text>
  <text x="434" y="148" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">Written as the routing note (BT-22) when saved</text>
  <text x="434" y="176" fill="#4a9eff" fontSize="9" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">POSTED IN THE ERP</text>
  <text x="434" y="196" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">BUSINESS UNIT</text>
  <rect x="434" y="202" width="300" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="444" y="217.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">100 – Stores</text>
  <text x="720" y="218" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">▾</text>
  <text x="434" y="240" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">Those of the invoice's company — blank: the customer's</text>
  <text x="754" y="196" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">REVENUE ACCOUNT</text>
  <rect x="754" y="202" width="300" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="764" y="217.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">100.7010 – Sales of services</text>
  <text x="1040" y="218" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">▾</text>
  <text x="754" y="240" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">Business unit.object.subsidiary</text>
  <text x="434" y="284" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Taken from the invoice's template, changeable here; kept with the invoice and sent each time it goes to the ERP.</text>
  <line x1="240" y1="310" x2="1080" y2="310" stroke="#1f2937" strokeWidth="1"/>
  <rect x="670" y="323" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M672.5,328.5 L674.8,330.8 L678.8,326" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="687" y="332" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Send to the ERP when saved</text>
  <rect x="830.04" y="319" width="52" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="856.04" y="333.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Cancel</text>
  <rect x="888.04" y="319" width="102" height="22" rx="5" fill="url(#nlii-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="939.04" y="333.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save the invoice</text>
  <rect x="20" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Section summary</text>
  <text x="30" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">type · unit · account</text>
  <line x1="200" y1="167.0" x2="240" y2="203" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlii-arrow)"/>
  <rect x="20" y="262" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="277" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Business unit</text>
  <text x="30" y="290" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">blank: the customer's own</text>
  <line x1="200" y1="279.0" x2="440" y2="226" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlii-arrow)"/>
  <rect x="1120" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Transaction type</text>
  <text x="1130" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">blank: the address book's</text>
  <line x1="1120" y1="117.0" x2="734" y2="122" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlii-arrow)"/>
  <rect x="1120" y="196" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Revenue account</text>
  <text x="1130" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the company's accounts</text>
  <line x1="1120" y1="213.0" x2="1054" y2="214" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlii-arrow)"/>
  <rect x="520" y="378" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="530" y="393" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Only when an integration</text>
  <text x="530" y="406" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">sends this kind of invoice</text>
  <line x1="520" y1="395.0" x2="676" y2="337" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlii-arrow)"/>
</svg>

The last section of the editor says what NomaUBL takes the invoice as and what the ERP posts it to. Its line in the section list sums it up (`B2B · 100 · 100.7010`).

| Field | Shown | What it holds |
|---|---|---|
| **Transaction type** (*Taken by NomaUBL as*) | Customer invoices | B2B, B2G, B2C, B2BINT… — NomaUBL's document types. Written into the invoice as its routing note (BT-22: `#BAR#B2B`, `#ADN#B2G`) when it is saved: NomaUBL reads it to know what it sends to the platform and which checks it runs. Blank: the customer's, from the address book (the field says which), else NomaUBL's default (said too) — see [Document type (BAR routing)](../ubl-tools/ubl-defaults/document-type-bar-routing.md). |
| **Business unit** (*Posted in the ERP*) | When an integration sends this kind of invoice | Among the business units of the invoice's company. Blank: the customer's own, from the address book (on a supplier invoice: the supplier's). |
| **Revenue account** — **Expense account** on a supplier invoice | Same | Among the accounts of the invoice's company, written *business unit.object.subsidiary*. What a line without an account of its own is posted to. |

The values come from the invoice's template and stay changeable; they are kept with the invoice and sent each time it goes to the ERP. A value the lists do not hold — typed, or not synced yet — stays as it is. The section is marked *to fill* when the invoice is to be sent without a revenue account.

### The accounts of the invoice's company \{#company-accounts\}

The lists offer only what belongs to the invoice's company — on a template without a company, the company of its business unit; without either, the account field asks for the company first. When the company changes, or a value comes from elsewhere (the template, an item):

- an account of another company becomes the same object account under the invoice's business unit when the company has it (`200.7010` → `100.7010`), else it is cleared to be picked again;
- a business unit of another company is cleared: the customer's applies.

An invoice sent with an account of another company is refused before the ERP is called, naming the line — see [Checks before any Service](./erp-integrations.md#checks).

---

## ERP invoices: the lines' tax code and account \{#erp-lines\}

An **ERP invoice** — started from a template with *ERP invoices* ticked, a new invoice with *Send to the ERP when saved* ticked, or an invoice saved with ERP values and opened again — carries the ERP's values on each line, once the ERP's tax codes are known ([Reference data → Tax codes](./reference-data.md#tax-codes)):

| Column | What it holds |
|---|---|
| **Tax code (ERP)** | In place of the AFNOR *Tax* column: one of the ERP's tax codes in force (*A tax code…*). At first the item's own VAT code, else the customer's — picking the customer sets it on the lines; another is picked by hand. |
| **VAT** | The category and rate that code gives through the UBL defaults, read-only: the UBL and the ERP always agree. |
| **Account (ERP)** | The line's G/L account, among the accounts of the invoice's company. At first the item's *Revenue account (ERP)*; blank: the invoice's (shown in the empty field). |

Both are kept with the invoice and sent with it: one pay item and one G/L distribution line per invoice line — see [JD Edwards](./erp-integrations.md#jde). The lines scroll sideways in a narrow window. An invoice made for NomaUBL only keeps the AFNOR *Tax* column.

---

## Sent to the ERP when saved \{#send\}

**Send to the ERP when saved**, beside the editor's buttons, appears when an integration is switched on for this kind of invoice — issued for a customer invoice, received for a supplier invoice. It is ticked at first when the invoice's template says *ERP invoices*, unticked otherwise (a blank invoice, an invoice edited or copied).

- **Ticked**: NomaUBL stores the invoice, then it is sent to each integration switched on. A refusal shows at once — *Saved in NomaUBL, but the ERP refused it — … Correct the invoice and save again: it is sent again.* — and the editor stays open. An integration that has already integrated the invoice never sends it twice.
- **Unticked**: the invoice is saved in NomaUBL only. It goes to the ERP later from its page — see [Sending an invoice](./erp-integrations.md#sending).

Every send is in the [Integration log](./erp-integrations.md#log); what is checked before the ERP is called: [Checks before any Service](./erp-integrations.md#checks).

---

## The number given by the ERP \{#erp-number\}

When an integration switched on for the kind of invoice gives the number, a new invoice's *Document number* reads **Given by the ERP when saved** and cannot be typed. The number is taken at the save, **never before**: a number taken and not used would leave a hole in the series, which French invoicing forbids.

1. The form's own checks run first (required fields, a supplier invoice's number…).
2. Then what would refuse the invoice once numbered: the activity and type NomaUBL records it under — the template's, else NomaUBL's e-invoicing defaults; neither: refused — and, when it is sent on its save, every check of the integrations (address book, business unit, accounts, the Service's inputs, a tax code without its explanation). A refusal reads *Not saved, and no number taken from the ERP:* followed by what to correct.
3. Then the ERP's next number is taken, written into the invoice, and the invoice is stored.

If NomaUBL refuses the invoice at that point, the number stays in the form and the next save uses it; closing the editor first warns that the number would be left unused. In test mode the integration takes no number: the editor says so, the inputs are in the integration log, and the invoice is not saved. How JD Edwards numbers (by system, or by company and fiscal year): [JD Edwards](./erp-integrations.md#jde).

---

## Supplier invoices entered by hand \{#supplier-invoices\}

A supplier's invoice that did not come through the platform — on paper, as a PDF by e-mail — is entered in the same editor, started from a template whose *Integration* section says **Supplier invoices** (delivered: **Supplier invoice**, type 380, document type `PV`, due in 30 days).

| Section | On a supplier invoice |
|---|---|
| **Supplier** | *A supplier of the address book…* — the entries flagged *Supplier* (Gamma SAS): the seller, its terms and its tax code. |
| **Customer** | **Our company** — the company that received the invoice, as the UBL defaults describe it; picking the company in the header sets it too. |
| **Invoice Header** | **Supplier's invoice number** (BT-1), as the supplier wrote it — required; the ERP keeps it with the voucher. The document number is the ERP's when an integration numbers the received invoices. |
| **Invoice Lines** | The tax code is the supplier's at first; each line takes its own expense account (not the item's revenue account). |
| **Integration** | The business unit (blank: the supplier's) and the **Expense account**. |

The invoice is saved in NomaUBL **as received**, never sent to the platform, and appears in the received lists like an imported one. This needs a NomaUBL whose invoice creation takes the direction — see [The NomaUBL release it needs](./overview.md#release); an older one keeps it as issued, and the editor says so and does not send it. With *Send to the ERP when saved*, it goes to the integrations of received invoices (JD Edwards: a voucher).

A supplier invoice received from the platform goes to the ERP from its page: [A received invoice](./erp-integrations.md#send-received).

---

## Saving \{#saving\}

**Save the invoice** runs the checks, takes the ERP's number when there is one, stores the invoice through NomaUBL, then sends it when asked. The invoice is recorded in NomaUBL under its template's activity and type — a NomaUBL whose invoice creation takes them, see [The NomaUBL release it needs](./overview.md#release); a blank invoice leaves NomaUBL its own defaults.

Saving closes the editor: a new invoice shows the invoice in place of the editor's tab (*Cancel* goes back to the list the same way); an invoice edited is read again on its page; a copy opens on its own page.

---

## Invoice templates \{#templates\}

A template is an invoice without what makes one invoice: what repeats from one invoice to the next — the customer, the lines, the terms — kept to start the next one.

### Save as template \{#save-as-template\}

**Save as template**, in the footer of a new or edited invoice, asks the template's name (the customer's name proposed), then *Share this template with every user of this environment? Otherwise only you will see it.* — **Share it** or **Keep it to me**. The invoice itself is not saved by it.

### The templates' list \{#template-list\}

**Setup → Integrations → Invoice templates** lists the environment's templates: *Name*, *Description*, *Account*, *Active* (shared), *Owner*, *Times used*, *Last used*. A row opens the template in the invoice editor; **New template** opens an empty one. Each environment keeps its own templates.

### The template editor \{#template-editor\}

<svg viewBox="0 0 1320 498" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nlit-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nlit-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nlit-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nlit-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="468" rx="14" fill="url(#nlit-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Template — Monthly maintenance</text>
  <rect x="240" y="60" width="840" height="24" rx="6" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="250" y="76" fill="#4a9eff" fontSize="8.5" fontFamily="system-ui, sans-serif">A template: what you fill here is what an invoice started from it gets — the number and the dates are the invoice's own.</text>
  <rect x="240" y="94" width="840" height="62" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="112" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TEMPLATE NAME</text>
  <rect x="254" y="118" width="240" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="264" y="133.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Monthly maintenance</text>
  <text x="510" y="112" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DESCRIPTION</text>
  <rect x="510" y="118" width="250" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="520" y="133.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">ACME — monthly support</text>
  <text x="780" y="112" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SHARING</text>
  <rect x="780" y="125" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M782.5,130.5 L784.8,132.8 L788.8,128" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="797" y="134" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Shared with every user of this environment</text>
  <rect x="240" y="168" width="170" height="36" rx="7" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="183" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Invoice Header</text>
  <text x="250" y="196" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">RI / 00001</text>
  <rect x="240" y="209" width="170" height="36" rx="7" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="224" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Customer</text>
  <text x="250" y="237" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">ACME</text>
  <rect x="240" y="250" width="170" height="36" rx="7" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="265" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Invoice Lines</text>
  <text x="250" y="278" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">1 line(s) · 400.00</text>
  <rect x="240" y="291" width="170" height="36" rx="7" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="250" y="306" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Integration</text>
  <text x="250" y="319" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">STORES / FACTURE · sent to the ERP</text>
  <rect x="420" y="168" width="660" height="262" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="434" y="186" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ITS INVOICES</text>
  <rect x="434" y="192" width="218" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="435" y="193" width="107" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="488.5" y="207.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Customer invoices</text>
  <line x1="543" y1="197" x2="543" y2="211" stroke="#334155" strokeWidth="1"/>
  <text x="597.5" y="207.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Supplier invoices</text>
  <text x="434" y="240" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ACTIVITY (NOMAUBL)</text>
  <rect x="434" y="246" width="190" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="444" y="261.5" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">STORES</text>
  <text x="610" y="262" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">▾</text>
  <text x="638" y="240" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TYPE (NOMAUBL)</text>
  <rect x="638" y="246" width="190" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="648" y="261.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">FACTURE</text>
  <text x="900" y="240" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ERP</text>
  <rect x="900" y="253" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M902.5,258.5 L904.8,260.8 L908.8,256" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="917" y="262" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">ERP invoices</text>
  <text x="917" y="276" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">ERP tax codes,</text>
  <text x="917" y="287" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">sent when saved</text>
  <text x="434" y="302" fill="#4a9eff" fontSize="9" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">TAKEN BY NOMAUBL AS</text>
  <text x="434" y="318" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TRANSACTION TYPE</text>
  <rect x="434" y="324" width="190" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="444" y="339.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">B2B</text>
  <text x="610" y="340" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">▾</text>
  <text x="434" y="372" fill="#4a9eff" fontSize="9" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">POSTED IN THE ERP</text>
  <text x="434" y="388" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">BUSINESS UNIT</text>
  <rect x="434" y="394" width="190" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="444" y="409.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">100 – Stores</text>
  <text x="610" y="410" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">▾</text>
  <text x="638" y="388" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">REVENUE ACCOUNT</text>
  <rect x="638" y="394" width="240" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="648" y="409.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">100.7010 – Sales of services</text>
  <text x="864" y="410" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">▾</text>
  <line x1="240" y1="442" x2="1080" y2="442" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="463" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Total excl. VAT 400.00   VAT 80.00   Amount payable 480.00 EUR</text>
  <rect x="860" y="451" width="52" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="886.0" y="465.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Cancel</text>
  <rect x="918" y="451" width="107" height="22" rx="5" fill="url(#nlit-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="971.5" y="465.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save the template</text>
  <rect x="20" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Name, description, sharing</text>
  <text x="30" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a delivered one keeps its own</text>
  <line x1="200" y1="117.0" x2="254" y2="128" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlit-arrow)"/>
  <rect x="20" y="176" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="191" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Header</text>
  <text x="30" y="204" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">company and document type only</text>
  <line x1="200" y1="193.0" x2="240" y2="189" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlit-arrow)"/>
  <rect x="20" y="410" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="425" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Posted in the ERP</text>
  <text x="30" y="438" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">an invoice starts with them</text>
  <line x1="200" y1="427.0" x2="434" y2="406" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlit-arrow)"/>
  <rect x="1120" y="110" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="125" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Customer or supplier</text>
  <text x="1130" y="138" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">invoices it makes</text>
  <line x1="1120" y1="127.0" x2="652" y2="204" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlit-arrow)"/>
  <rect x="1120" y="180" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="195" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Recorded in NomaUBL</text>
  <text x="1130" y="208" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">activity and type</text>
  <line x1="1120" y1="197.0" x2="750" y2="246" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlit-arrow)"/>
  <rect x="1120" y="262" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="277" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">ERP invoices</text>
  <text x="1130" y="290" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">tax codes, Send ticked at first</text>
  <line x1="1120" y1="279.0" x2="1000" y2="258" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlit-arrow)"/>
  <rect x="1120" y="430" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="445" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Save the template</text>
  <text x="1130" y="458" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">nothing goes to NomaUBL</text>
  <line x1="1120" y1="447.0" x2="1040" y2="462" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlit-arrow)"/>
</svg>

The invoice editor, told it fills a template: a banner says so, a card above holds the template's **name**, **description** and **sharing**, and **Save the template** replaces *Save the invoice* — nothing is sent to NomaUBL, and the editor goes back to the list. The header asks only the company and the document type. The template's *Integration* section holds:

| Field | What it sets |
|---|---|
| **Its invoices** | *Customer invoices* (issued by our company) or *Supplier invoices* (received, entered by hand: the seller from the address book, the buyer our company). Switching moves our company to the other side. |
| **Activity (NomaUBL)** | What NomaUBL records its invoices under — NomaUBL's list of activities, or typed (10 characters at most); blank: NomaUBL's default. |
| **Type (NomaUBL)** | `FACTURE`, `AVOIR`… (20 characters at most); blank: NomaUBL's default. |
| **ERP** — *ERP invoices* | Its invoices are [ERP invoices](#erp-lines), and *Send to the ERP when saved* is ticked at first on them (unticked on one invoice to keep it). |
| **Transaction type** | What its invoices start with, changeable on each; blank: each customer's. Customer invoices only. |
| **Business unit**, **Revenue account** | What its invoices start with, each changeable on the invoice. |

### What a template keeps \{#template-content\}

| Kept | Never kept |
|---|---|
| The company and the document type, the seller or supplier, the customer and its address book entry, payment, delivery, notes, discounts and surcharges | The document number and the invoice number |
| The lines with their items, quantities, prices, VAT, ERP tax codes and accounts | The issue date (the due date is kept as a number of days after it), the invoicing period, the despatch date |
| The entry form it was filled in (else the installation's default) | The preceding invoices, the order reference, the seller's order number, the despatch reference |
| Its Integration section | Each line's own dates, order and document references, preceding invoices |

### Delivered templates \{#delivered\}

Two shared templates come with NomaUBL's Liberty application, in each environment: **Customer invoice** (type 380, due 30 days after its date) and **Supplier invoice** (type 380, document type `PV`, received, due in 30 days). They keep their name and stay shared; what they fill may be changed. The job `nomaubl-init-db` adds them where they are missing — one deleted comes back at its next run.

### Who may change a template

A template is offered to its owner and, once shared, to everyone. Only its owner renames it, shares it or deletes it; a delivered one's content may be changed by whoever may edit templates. **New template** and the editor need `invoice.create` in the user's NomaUBL role.

---

## Access

| Role | What it may do here |
|---|---|
| E-invoicing reader | The templates' list, read only. |
| E-invoicing operator | New invoices from the reference data, his own templates, sending invoices to the ERP. |
| E-invoicing administrator | Everything, the reference data included. |

The editor, *New invoice* and *New template* also need `invoice.create` in the user's NomaUBL role — see [Roles](./setup.md#roles) and [Actions follow the user's NomaUBL role](./setup.md#nomaubl-rights).

---

## Tips & best practices

- **Make a template per recurring invoice**: the customer, the lines and the Integration section set once; a new invoice is then a click and a few quantities.
- **Set the activity and type on the templates** when NomaUBL's e-invoicing template has no default activity: otherwise NomaUBL refuses the invoice, and no ERP number is taken.
- **Keep an invoice out of the ERP** by unticking *Send to the ERP when saved*; it can be sent later from its page.
- **Sync the reference data before the first invoice**: the business units, accounts and tax codes come from the ERP — see [Filled from JD Edwards](./reference-data.md#sync).
