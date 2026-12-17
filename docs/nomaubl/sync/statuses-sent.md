---
title: Statuses sent
description: "NomaUBL Daily → Statuses sent: every lifecycle status NomaUBL sends to the Plateforme Agréée as CDAR — 212 Encaissée per payment received, 211 Paiement transmis per supplier payment, the buyer's statuses on received invoices — with its state, the amount per VAT rate, the AFNOR checks, Send, Build again, Check with the platform and the acknowledgement job; the payments read from JD Edwards or any ERP by the Payments received (212) job."
keywords: [NomaUBL, statuses sent, CDAR, lifecycle status, 212 Encaissée, payment received, 211 Paiement transmis, supplier payment, buyer status, 204, 205, 206, 207, 208, 210, acknowledgement, cdar-import, cdar-status, Payments received (212), Status acknowledgements, AFNOR, F564263, JD Edwards, SAP, NetSuite, custom ERP]
---

# Statuses sent

**Daily → Statuses sent** lists every **lifecycle status NomaUBL sends to the platform** as a status message (CDAR): **212 Encaissée** for each payment received on an issued invoice, **211 Paiement transmis** for each payment made to a supplier, and the **buyer's statuses** set on received invoices (204 to 211). Each line is one message, with its invoice, its payment, its state and the last word of the checks or of the platform; from the list a message is sent, built again after a fix, checked with the platform or downloaded.

Sending a status never changes the invoice's status in NomaUBL: the invoice moves when the platform returns its own status, through the [status retrieval](./retrieve-statuses.md).

---

## At a glance

<svg viewBox="0 0 1320 400" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="sst-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="sst-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="sst-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="sst-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="346" rx="14" fill="url(#sst-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Statuses sent</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Lifecycle statuses sent to the platform as CDAR: 212 Encaissée for each payment received, the buyer's statuses on received invoices.</text>
  <rect x="240" y="82" width="162" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="321.0" y="96.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⚡ Check with the platform</text>
  <rect x="410" y="82" width="128" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="474.0" y="96.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⚡ Read payments now</text>
  <rect x="546" y="82" width="167" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="629.5" y="96.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Send · Check · Build again</text>
  <rect x="974" y="82" width="104" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="975" y="83" width="50" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1000.0" y="97.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Table</text>
  <line x1="1026" y1="87" x2="1026" y2="101" stroke="#334155" strokeWidth="1"/>
  <text x="1052.0" y="97.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Chart</text>
  <rect x="240" y="118" width="840" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="135.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif"></text>
  <text x="272" y="135.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">STATUS</text>
  <text x="422" y="135.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">INVOICE NUMBER</text>
  <text x="548" y="135.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PARTY NAME</text>
  <text x="632" y="135.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">REFERENCE</text>
  <text x="738" y="135.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PAID ON</text>
  <text x="820" y="135.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">AMOUNT</text>
  <text x="892" y="135.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">STATE</text>
  <rect x="240" y="150" width="840" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="166.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">☑</text>
  <rect x="272" y="155.0" width="94" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="319.0" y="166.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Payment received</text>
  <text x="422" y="166.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">FA-2026-00123</text>
  <text x="548" y="166.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="632" y="166.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">PAY-2026-0042</text>
  <text x="738" y="166.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">2026-10-22</text>
  <text x="820" y="166.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1 479.64</text>
  <rect x="892" y="155.0" width="41" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="912.5" y="166.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Ready</text>
  <rect x="240" y="180" width="840" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="196.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">☑</text>
  <rect x="272" y="185.0" width="94" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="319.0" y="196.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Payment received</text>
  <text x="422" y="196.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">FA-2026-00118</text>
  <text x="548" y="196.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Beta SARL</text>
  <text x="632" y="196.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">PAY-2026-0041</text>
  <text x="738" y="196.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">2026-10-21</text>
  <text x="820" y="196.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">715.00</text>
  <rect x="892" y="185.0" width="46" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="915.0" y="196.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Failed</text>
  <rect x="240" y="210" width="840" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="226.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">☑</text>
  <rect x="272" y="215.0" width="94" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="319.0" y="226.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Payment received</text>
  <text x="422" y="226.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">FA-2026-00109</text>
  <text x="548" y="226.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="632" y="226.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">PAY-2026-0040</text>
  <text x="738" y="226.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">2026-10-20</text>
  <text x="820" y="226.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">2 695.99</text>
  <rect x="892" y="215.0" width="37" height="16" rx="8.0" fill="rgba(168,85,247,0.18)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="910.5" y="226.2" fill="#c084fc" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Sent</text>
  <rect x="240" y="240" width="840" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="256.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">☐</text>
  <rect x="272" y="245.0" width="98" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="321.0" y="256.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Paiement transmis</text>
  <text x="422" y="256.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">GS-7781</text>
  <text x="548" y="256.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Gamma SAS</text>
  <text x="632" y="256.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">PAY-2026-0039</text>
  <text x="738" y="256.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">2026-10-18</text>
  <text x="820" y="256.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">506.39</text>
  <rect x="892" y="245.0" width="56" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="920.0" y="256.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Accepted</text>
  <rect x="240" y="270" width="840" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="286.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">☐</text>
  <rect x="272" y="275.0" width="94" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="319.0" y="286.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Payment received</text>
  <text x="422" y="286.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">FA-2026-00131</text>
  <text x="548" y="286.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Beta SARL</text>
  <text x="632" y="286.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">PAY-2026-0038</text>
  <text x="738" y="286.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">2026-10-18</text>
  <text x="820" y="286.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">71.98</text>
  <rect x="892" y="275.0" width="51" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="917.5" y="286.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Waiting</text>
  <rect x="240" y="300" width="840" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="316.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">☐</text>
  <rect x="272" y="305.0" width="60" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="302.0" y="316.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">En litige</text>
  <text x="422" y="316.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">GS-7790</text>
  <text x="548" y="316.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Gamma SAS</text>
  <text x="632" y="316.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="738" y="316.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="820" y="316.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="892" y="305.0" width="51" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="917.5" y="316.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Refused</text>
  <text x="240" y="346" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">A line opens its Summary and its CDAR tab · row menu: Open invoice, Send, Check with the platform, Build again, Download the CDAR</text>
  <rect x="20" y="76" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="91" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Check with the platform</text>
  <text x="30" y="104" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">every status not yet acknowledged</text>
  <line x1="200" y1="93.0" x2="240" y2="93" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#sst-arrow)"/>
  <rect x="20" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Read payments now</text>
  <text x="30" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the payments job, run at once</text>
  <line x1="200" y1="167.0" x2="410" y2="105" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#sst-arrow)"/>
  <rect x="20" y="240" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="255" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Status sent</text>
  <text x="30" y="268" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">212 · 211 · buyer statuses</text>
  <line x1="200" y1="257.0" x2="272" y2="230" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#sst-arrow)"/>
  <rect x="1120" y="76" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="91" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A selection</text>
  <text x="1130" y="104" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">send, check, build again</text>
  <line x1="1120" y1="93.0" x2="693" y2="104" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#sst-arrow)"/>
  <rect x="1120" y="170" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">State</text>
  <text x="1130" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Ready · Sent · Accepted · Refused…</text>
  <line x1="1120" y1="187.0" x2="1040" y2="165" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#sst-arrow)"/>
  <rect x="1120" y="280" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="295" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Payment</text>
  <text x="1130" y="308" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">reference, date, amount incl. VAT</text>
  <line x1="1120" y1="297.0" x2="780" y2="290" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#sst-arrow)"/>
</svg>

---

## Where the statuses come from \{#sources\}

| Source | Statuses | How |
|---|---|---|
| **Payments received** | 212 *Encaissée* | Read from the ERP by the job [Payments received (212)](#payments), one message per payment of an issued B2B invoice. |
| **Supplier payments** | 211 *Paiement transmis* | Read by the same job when a *Supplier payments query* is set: one message on the received invoice the payment settles, found by the supplier's invoice number and SIREN. |
| **A payment entered by hand** | 212 *Encaissée* | **Payment received** (menu *Platform* of the invoice) on an issued B2B invoice already at the platform (date, amount incl. VAT, optional reference) — see [Invoice actions](../application/invoice-actions.md). Sent at once. |
| **A status set on a received invoice** | 204 *Prise en charge*, 205 *Approuvée*, 206 *Approuvée partiellement*, 207 *En litige*, 208 *Suspendue*, 210 *Refusée*, 211 *Paiement transmis* | **Set a status** (menu *Platform*) with the platform as target: a reason from the status's AFNOR list (required for 206, 207, 208 and 210), the action expected from the supplier, a comment, and for 211 the date and amount paid — see [Invoice actions](../application/invoice-actions.md). Sent at once. |
| **Another application** | The same buyer statuses | An approval or payables application sends a buyer status through the API, naming the received invoice by its number and its supplier's SIREN, SIRET or VAT number — see the [API reference](/nomaubl/api-reference) (`POST /api/cdar/buyer-status`). |

Each message is built as CDAR — the amount split per VAT rate of the invoice — and **checked against the XSD and the AFNOR rules** before it is sent; the [Schematrons](../references/schematrons.md) page lists those rules with the others. A payment is never sent twice.

### The payments job \{#payments\}

The scheduled job **Payments received (212)** (`cdar-payments`) reads the payments, builds and checks their messages, then sends the ready ones. Its interval is set in its editor on [Scheduled jobs](./scheduled-jobs/overview.md#polls) (`0` = off); **Read payments now** on this page runs it at once and waits for its end.

What it reads is set in the e-invoicing settings, tab *Status* — see [E-Invoicing](../configuration/system/einvoicing.md):

| Setting | What it does |
|---|---|
| **Payments source** | The SQL connector that returns the payments, e.g. `jde-sql`. None: no payment is read. |
| **Payments query** | The query of that connector, picked among its queries; `getPayments` by default. It returns the columns `DOC`, `DCT`, `KCO`, `PAYMENT_ID`, `PAYMENT_DATE`, `AMOUNT` (incl. VAT, in the invoice's currency), `CURRENCY`. |
| **Invoices** | **Every B2B invoice**, or **VAT due on payment only** (where 212 is mandatory). |
| **Days read back** | The payments of the last N days (`30` by default); one already sent is never sent again. |
| **Supplier payments query** | Optional: the query of the payments made to suppliers, e.g. `getSupplierPayments`, sent as 211 *Paiement transmis*. |

A payment whose invoice NomaUBL does not hold, a received invoice, an invoice that is not B2B, or — with *VAT due on payment only* — an invoice whose VAT is not due on payment is left out. A payment whose invoice is not yet at the platform is kept as **Waiting** and built again on the next run. Voided receipts are not read.

:::info[JDE-specific]
The `jde-sql` connector comes with the queries *Payments received* (`getPayments`: the receipts of F03B14, dated by the receipt date of F03B13) and *Supplier payments* (`getSupplierPayments`: F0414 per payment and supplier invoice). Another ERP — SAP, NetSuite, a custom ERP — is read through its own SQL connector and a query returning the same columns.
:::

---

## The list \{#list\}

The latest messages come first, up to 2 000 — the screen says so when NomaUBL holds more. The same rows are offered as a **Table** (sorted, filtered, grouped, exported) or a **Chart**.

| Column | What it shows |
|---|---|
| **Status** | The status sent: *Encaissée*, *Paiement transmis*, a buyer status. |
| **Invoice number**, **Party name**, **Company** | The invoice the status is about. |
| **Reference**, **Paid on**, **Amount**, **Currency** | The payment (a buyer status other than 211 has none). |
| **State** | Where the message stands — see [States](#states). |
| **Status message** | The findings of the checks, the reason of a refusal or the platform's answer. |
| **Updated** | When the message last changed. |

### States \{#states\}

| State | Meaning |
|---|---|
| **Waiting** | The invoice is not at the platform yet: the message is built again on the next run of the job. |
| **Invalid** | The message failed the checks (XSD or AFNOR rules): the findings say why. Fix the invoice, then **Build again**. |
| **Ready** | Checked, not sent yet. Without a `cdar-import` endpoint on the platform connector, the messages stay here. |
| **Sent** | Deposited at the platform; its acknowledgement is awaited. |
| **Accepted** | The platform accepted it. |
| **Refused** | The platform refused it, with its reason. Fix, then **Build again**: the message is sent under a new id. |
| **Failed** | The send failed; it is tried again by the next run, or by **Send**. |

### A message \{#message\}

A click on a line opens the message: the **Summary** tab (state, updated, invoice, party, company, status, reference, paid on, amount, currency, message id, platform flow id, status message) and the **CDAR** tab — the amount **Per VAT rate**, the **Findings** one per line, and the **CDAR** as built.

---

## Actions \{#actions\}

| Action | Where | Effect |
|---|---|---|
| **Check with the platform** | Toolbar | Asks the platform what became of every message sent and not yet acknowledged. A user limited to some companies picks the messages instead. |
| **Read payments now** | Toolbar | Runs the job *Payments received (212)* at once and waits for its end; the answer gives its outcome. |
| **Send** | Line or selection | Sends the messages that are **Ready** or **Failed** — after a confirmation for a selection (*Send N status(es) to the platform now?*). |
| **Check with the platform** | Line or selection | Asks the acknowledgement of the messages **Sent**. |
| **Build again** | Line or selection | Builds and checks again a message not sent or refused — after a fix of the invoice, or once the invoice is at the platform. |
| **Download the CDAR** | Line | Downloads the message as built, named by its message id. |
| **Open invoice** | Line | Opens the invoice. |

Each answer is said in one line: how many were sent, checked, accepted, refused, or what stopped them.

---

## The platform's acknowledgement \{#acknowledgement\}

A message sent waits for the platform's acknowledgement. The scheduled job **Status acknowledgements (CDAR)** (`cdar-status`) asks the platform, through the `cdar-status` endpoint of the company's e-invoicing connector, what became of every message **Sent** — its interval in its editor on [Scheduled jobs](./scheduled-jobs/overview.md#polls), `0` = off. An accepted message becomes **Accepted**; a refused one **Refused**, with the platform's reason; a pending one stays **Sent**.

A status sent also adds the line *Status sent to the platform* (`9918`) to the invoice's history, with the payment and the flow id.

---

## Setup \{#setup\}

1. Add the `cdar-import` endpoint (the deposit of a status message) and the `cdar-status` endpoint (the same flow lookup as `report-status`) to the platform connector — see [API connectors](../configuration/api-connectors.md).
2. Pick the **Payments source** and its queries in the e-invoicing settings, tab *Status*.
3. Give the jobs *Payments received (212)* and *Status acknowledgements (CDAR)* an interval on [Scheduled jobs](./scheduled-jobs/overview.md). From a cron, the same runs are `nomaubl.sh cdar-payments <env>` and `nomaubl.sh cdar-status <env>` — see [Command line](../management/command-line.md#cdar).

---

## Access

**Daily → Statuses sent** is read by the *E-invoicing reader*, *E-invoicing operator* and *E-invoicing administrator* roles. Each call is made as the signed-in user: NomaUBL shows him only the invoices he may see, and **Send**, **Check with the platform**, **Build again** and **Read payments now** need the **integration-run** action in his NomaUBL [role](../configuration/security/roles.md). A buyer status set on an invoice needs the right to send a status to the platform. Every change is logged with who made it.

---

## Tips & best practices

- **Start without sending.** Before adding the `cdar-import` endpoint, let the job build the messages: they stay **Ready** and show what would be sent, with their findings.
- **Read the Invalid ones first.** Their findings name the field of the invoice to fix; **Build again** then checks the message anew.
- **Leave Waiting alone.** A payment whose invoice is not yet at the platform is taken again by every run until the invoice gets there.
- **Check before chasing a status.** *Check with the platform* tells whether a message was accepted before the platform's own 212 comes back through the status retrieval.
