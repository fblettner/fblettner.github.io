---
title: "Invoice actions"
description: "The NomaUBL invoice action windows — set a status on the platform (sent as a CDAR lifecycle message: 212 Encaissée on an issued invoice, the buyer's statuses on a received one) or in NomaUBL's database, enter a payment received, email the PDF, create, edit or copy an invoice in the editor (Extensions section included), confirm a resend."
keywords: [NomaUBL, e-invoicing, set status, CDAR, lifecycle status, 212 Encaissée, payment received, buyer status, AFNOR reasons, email, invoice editor, create invoice, edit invoice, extensions, resend, JD Edwards, SAP, NetSuite, custom ERP]
---

# Invoice actions

The windows below open from the [invoice window](./invoice-detail.md) — its **Platform**, **Correct** and **Files** menus, **Edit** and **Copy** — and from **New invoice** on the [E-Invoicing](./invoices.md) list. Each waits for NomaUBL's answer: a refusal is said in the window, with everything typed kept.

---

## Set a status \{#set-status\}

**Platform → Set a status** moves the invoice to a chosen status, on the platform or in NomaUBL's database. Each target is offered only when the user's NomaUBL role grants it: `invoice.status.pa` for the platform, `invoice.status.db` for the database.

<svg viewBox="0 0 1200 430" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="sst-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="sst-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="sst-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="sst-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="300" y="20" width="600" height="380" rx="14" fill="url(#sst-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="320" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Set a status</text>
  <line x1="300" y1="62" x2="900" y2="62" stroke="#1f2937" strokeWidth="1"/>
  <text x="320" y="82" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">WHERE</text>
  <rect x="320" y="90" width="249" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="321" y="91" width="106" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="374.0" y="105.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">On the platform</text>
  <line x1="428" y1="95" x2="428" y2="109" stroke="#334155" strokeWidth="1"/>
  <text x="498.5" y="105.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">In NomaUBL's database</text>
  <text x="320" y="130" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Sent to the platform as a CDAR message: the buyer's status on this received invoice.</text>
  <text x="320" y="146" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">STATUS</text>
  <rect x="320" y="152" width="560" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="330" y="167.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">207 – Disputed   ▾</text>
  <text x="320" y="192" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">COMMENT TO THE SELLER</text>
  <rect x="320" y="198" width="560" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="330" y="213.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">Optional</text>
  <text x="320" y="238" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">REJECTION REASON</text>
  <rect x="320" y="244" width="274.0" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="330" y="259.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">QTE_ERR – Invoiced quantity incorrect   ▾</text>
  <text x="606.0" y="238" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">REASON, AS SENT</text>
  <rect x="606.0" y="244" width="274.0" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="616.0" y="259.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Invoiced quantity incorrect</text>
  <text x="320" y="284" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">EXPECTED ACTION</text>
  <rect x="320" y="290" width="560" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="330" y="305.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">(none)   ▾</text>
  <text x="320" y="336" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">NomaUBL builds it, checks it, keeps it under Statuses sent and sends it at once.</text>
  <line x1="300" y1="352" x2="900" y2="352" stroke="#1f2937" strokeWidth="1"/>
  <rect x="746" y="366" width="134" height="22" rx="5" fill="url(#sst-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="813.0" y="380.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Send to the platform</text>
  <rect x="683" y="366" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="710.5" y="380.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Cancel</text>
  <rect x="20" y="82" width="240" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="97" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Where</text>
  <text x="30" y="110" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">platform: CDAR · database: history</text>
  <line x1="260" y1="99.0" x2="320" y2="102" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#sst-arrow)"/>
  <rect x="20" y="150" width="240" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The statuses that may go</text>
  <text x="30" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">issued: 212 · received: 204 to 211</text>
  <line x1="260" y1="167.0" x2="320" y2="162" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#sst-arrow)"/>
  <rect x="20" y="236" width="240" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="251" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Reason from the status's list</text>
  <text x="30" y="264" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">AFNOR list · required for 206 to 210</text>
  <line x1="260" y1="253.0" x2="320" y2="256" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#sst-arrow)"/>
  <rect x="940" y="192" width="240" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="950" y="207" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Comment to the seller</text>
  <text x="950" y="220" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">received invoices only</text>
  <line x1="940" y1="209.0" x2="880" y2="210" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#sst-arrow)"/>
  <rect x="940" y="282" width="240" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="950" y="297" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Expected action</text>
  <text x="950" y="310" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">what the seller should do</text>
  <line x1="940" y1="299.0" x2="880" y2="302" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#sst-arrow)"/>
  <rect x="940" y="362" width="240" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="950" y="377" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Sent at once</text>
  <text x="950" y="390" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">then listed under Statuses sent</text>
  <line x1="940" y1="379.0" x2="880" y2="377" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#sst-arrow)"/>
</svg>

### On the platform \{#set-status-platform\}

A status set on the platform goes as a **lifecycle status message (CDAR)**: NomaUBL builds it, checks it against the AFNOR rules, keeps it under **Daily → Statuses sent** and sends it at once. The statuses offered follow the invoice's direction:

| Invoice | Statuses offered | What the window asks |
|---|---|---|
| **Issued** | **212** *Encaissée* (payment received) | **Date of payment**, **Amount received incl. VAT** (the invoice's total by default), **Payment reference** (blank = generated). Only for an issued B2B invoice already at the platform — see [Payment received](#payment-received). |
| **Received** | The buyer's statuses: **204** *In hand*, **205** *Approved*, **206** *Partially approved*, **207** *Disputed*, **208** *Suspended*, **210** *Refused*, **211** *Payment transmitted* | **Comment to the seller** (optional); a **Rejection reason** picked in the status's own AFNOR list — required for 206, 207, 208 and 210 —, its text editable in **Reason, as sent**; an **Expected action**. **211** asks the **Date of payment** and the **Amount paid incl. VAT** instead. |

The reasons offered for a status are the ones the platforms accept for it (the AFNOR list of that status): *Other* is offered only where the list allows it, never for a refusal. **Send to the platform** returns NomaUBL's answer:

- *Sent to the platform* (with the payment reference) — the message left at once;
- *Checked and recorded, not sent* — the message is kept with the reason it did not leave (the platform connector has no **Status (CDAR)** endpoint, for instance) and can be sent from *Statuses sent* later;
- otherwise what stopped it (a rule the message breaks, the platform's refusal).

The invoice's status in NomaUBL is unchanged: a line *Status sent to the platform* (`9918`) is added to its history, with the payment and the flow id, and the platform's own status comes back with the [status retrieval](../sync/retrieve-statuses.md). Once sent, the message waits for the platform's acknowledgement — accepted, or refused with its reason —, followed on *Statuses sent*.

### In NomaUBL's database \{#set-status-db\}

**In NomaUBL's database** offers every status of the *statuses* reference list. The window asks:

| Field | Description |
|---|---|
| **Status** | Code and label. |
| **Reason** | Free text, pre-filled with the status label, editable. NomaUBL notes who did it. |
| **Rejection reason** | A code from the *rejection-reason-codes* list; its text is editable in **Reason, as sent**. |
| **Expected action** | A code from the *action-codes* list; its text is editable in **Action, as sent**. |

The status is written in NomaUBL's history and its notifications are sent; nothing goes to the platform, so the local record no longer matches the PA. Reserve it for clean-up after restoring a backup or for statuses the status retrieval cannot catch.

---

## Payment received \{#payment-received\}

**Platform → Payment received** opens *Set a status* directly on **212** *Encaissée*, to send a payment received entered by hand. It is offered on an **issued B2B invoice the platform already has** — a platform status other than a rejection, or `9911` / `9913` — and to a user allowed to set a status on the platform. The window asks the date of payment, the amount received incl. VAT and an optional reference; a payment is never sent twice.

The payments recorded in the ERP are sent the same way, without opening each invoice, by NomaUBL's scheduled job *Payments received (212)* — see [Scheduled jobs](../sync/scheduled-jobs/overview.md).

---

## Email the PDF \{#email\}

**Files → Email the PDF** sends the invoice's readable PDF to a recipient typed in the window. NomaUBL renders the PDF and sends it through its own mail settings ([SMTP](../configuration/system/global.md)).

| Field | Description |
|---|---|
| **To** *(required)* | Recipient e-mail address. |
| **Cc** | Optional carbon copy. |
| **Subject** | Pre-filled with *Your invoice no. …*; editable. |
| **Message** | Pre-filled in the user's language: greeting, a line naming the invoice number and its amount incl. VAT, signature. Fully editable. |

To send an issued invoice to **its buyer** — the buyer's email, else its electronic address of scheme EM — with the sending recorded on the invoice, use **Send by email** on [E-Documents](./edocuments.md#send-by-email); the document types ticked *Email* send their validated invoices that way on their own (see [Document types](../configuration/system/document-types.md)).

---

## Create / Edit an invoice \{#create-invoice\}

The invoice editor opens from **New invoice** on the E-Invoicing list, and from **Edit** / **Copy** in the invoice window. *New invoice* first asks what the invoice starts from: blank, or one of the [invoice templates](./invoicing.md#templates). The editor needs a NomaUBL that serves its invoice logic; otherwise it says so.

The window lists its **sections on the left**, each saying in a few words what it holds and marked *to fill* when a required value is missing; one section is open at a time, the totals stay under the window. **NomaUBL's invoice logic**, loaded from the environment, does the rest: reading the UBL into the form and writing it back, the line amounts, the VAT breakdown, the totals, and what the chosen **Entry form** shows, hides, defaults or requires. The UBL saved is the one NomaUBL writes.

The sections and fields shown depend on the user's role: a role granted [entry forms](../configuration/entry-forms.md) opens the editor on its default form — some fields read-only or hidden, defaults filled in, required fields checked on save — and **Entry form** switches between its forms. Without any form, the role keeps the complete editor.

Editing an existing invoice keeps its `cbc:CustomizationID`: the form carries the value of the source UBL and writes it back verbatim — a new invoice takes `urn:cen.eu:en16931:2017`. **Copy** opens the editor filled with the copied invoice — its seller, customer, lines and notes — with an empty invoice number, saved as a new invoice. A new invoice takes its seller from the installation's [UBL defaults](../ubl-tools/ubl-defaults/suppliers-companies.md) and their default notes.

### Sections of the editor

- **Keys** — document number, type and company, for a new invoice only.
- **Invoice header** — invoice number, type, profile, issue and due dates, currency, period from / to, contract, buyer and order references, the **Despatch advice** (BT-16 — number and date), and **Preceding invoices** (BG-3, 0..n): each a number (BT-25) and an optional date (BT-26), added with **Add a preceding invoice**. On a credit note this is the reference to the corrected invoice.
- **Seller** — picked among the companies of the [UBL defaults](../ubl-tools/ubl-defaults/suppliers-companies.md); editable per invoice.
- **Customer** — **Find a company** by name, SIREN or SIRET at INSEE: the head office and each active establishment are listed. The electronic address is **not guessed** from the SIREN/SIRET: **Directory addresses** lists the addresses the PPF directory holds for the SIREN with their state; picking one fills the identifier and its scheme. **Other identifiers** (BT-46) adds any number of extra buyer identifiers, each with its scheme from the EAS list.
- **Delivery** — the document-level delivery group (BG-13): date, delivered to, location id, address. Deliveries carried by the lines stay on the lines.
- **Payment** — payment means, IBAN, BIC, mandate, terms.
- **Discounts and surcharges** — the document-level ones, one row each: discount or surcharge, **Reason code**, **Reason**, **Amount**, **On** (the base) and **%** (BT-93 / BT-94 on a discount, BT-100 / BT-101 on a surcharge), **VAT** category and **Rate %**. The amount is what counts in the totals — keep it equal to base × percentage. A **Discount on the whole document** can be given as a percentage: one discount per VAT rate, computed on the lines of that rate, that follows the lines when they change.
- **Notes** — free-text notes, each with its `BT-22` type.
- **Extensions** — the invoice's own custom fields, when its UBL carries some: see [Extensions](#extensions).
- **Integration** — the transaction type, and what the ERP posts the invoice to: see [Invoicing › The Integration section](./invoicing.md#integration).

#### Lines and totals

- **Invoice lines** — each line with its item (picked among the [items](./invoicing.md#items) or typed), name, description, quantity, unit, unit price, VAT category and rate, exemption code and reason. **Details** opens the rest of the line: the buyer's and standard item ids, every item **classification** (BT-158) — list, version and code — edited or removed one by one and added with **Add a classification**, the country of origin, the **properties** (BG-32), the line note, the order references carried by `cac:OrderLineReference` — **Customer order** (EXT-FR-FE-135, the key the PDF groups lines on), **Order number (seller)** (EXT-FR-FE-144) and **Customer line** (BT-132) —, the document references, the line's **preceding invoices** (EXT-FR-FE-136), the line delivery, and the price: **Gross unit price** (BT-148) and its **Discount** (BT-147) give the **Net unit price**, which drives the line amount, divided by the price base quantity (BT-149) so a price per 100 or 1,000 units is computed correctly.
- **VAT summary** — computed from the lines.
- **Totals** — computed.

#### Extensions \{#extensions\}

The **Extensions** section is shown when the invoice's UBL carries **custom fields in its extension block** (`ext:UBLExtensions`, outside EN 16931 — a `DeliveryMethod` written by the mapping, say): each field by its name, its value editable and saved with the invoice. A field's name cannot be changed, and fields cannot be added or removed. The entry form can hide the section or make it read-only (a custom form shows it once ticked in the [entry form](../configuration/entry-forms.md) editor). An invoice without such fields does not list the section.

### Saving

**Save the invoice** checks the input and stores the invoice through NomaUBL, which writes the UBL, validates it and submits it to the PA according to the e-invoicing settings. An invoice the platform already processed is refused (*Not saved: the platform already processed this invoice*); unlock it through *Set a status* first. The invoice gets its readable PDF when its document asks for one or, for a manual invoice, when *E-invoicing › UBL Validation › Manual / template-less invoice defaults* has *LISIBLE* set to *Yes*; on an edit or a copy, the new PDF replaces the old one. A saved copy opens as its own invoice. Closing an invoice not saved asks first.

---

## Resend confirmation

**Platform → Resend to the platform** opens a confirmation before the stored UBL is submitted to the Plateforme Agréée again, within the [resend rules](./invoices.md#resend-reprocess-rules) — the document is transmitted at once and its status moves to *Pending* (`9906`). A self-billed invoice (types 261, 389, 471, 473, 500, 501, 502) is resent through the connector's `import-selfbilled` endpoint when it defines one, as on its first send — see [Self-billed invoices](../configuration/system/einvoicing.md#self-billed-invoices-and-polling-intervals). The window then says *Sent to the platform* or the error returned by the PA, and the lifecycle shows the new submission.
