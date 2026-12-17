---
title: E-Documents
description: "Browse every document captured in the NomaUBL archive — not only those that became invoices — with the archived source XML and the generated UBL; from a row, change the transaction type, look up or set the platform UUID, send the invoice to its buyer by email, edit the UBL, download the converted file or extract and process it again; query the same archive over REST."
keywords: [NomaUBL, e-documents, archive, documents, source XML, generated UBL, transaction type, PA UUID, platform UUID, send by email, list-documents, REST API, JD Edwards, SAP, NetSuite, custom ERP]
---

# E-Documents

**Daily → E-Documents** lists **every document captured in the archive** — not only the ones that became invoices. A spool that failed early, or a document type that never produces an invoice, is still here. It is the archive browser next to the [E-Invoicing](./invoices.md) list, which shows only invoices.

Each row is a document as it was received; open it to see the **archived source XML** and, when the document became an invoice, the **generated UBL**. Its menu acts on the stored document: transaction type, platform UUID, email to the buyer, UBL, converted file, a new run.

---

## At a glance

<svg viewBox="0 0 1200 442" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="edl-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="edl-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="edl-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="edl-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="388" rx="14" fill="url(#edl-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Documents</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Every document NomaUBL archived, turned into an invoice or not, the most recent first.</text>
  <rect x="240" y="80" width="206" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="94.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Nov 1 – Nov 30, 2026 · Archived ▾</text>
  <rect x="240" y="112" width="720" height="22" rx="5" fill="rgba(255,255,255,0.04)" stroke="#334155" strokeWidth="1"/>
  <text x="600.0" y="126.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">›  Advanced filters</text>
  <rect x="240" y="144" width="200" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="158.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">Search…</text>
  <rect x="450" y="144" width="50" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="475.0" y="158.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">▶ Run</text>
  <text x="960" y="159" fill="#64748b" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">first 500 of 12 480</text>
  <rect x="240" y="176" width="720" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="193.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif"></text>
  <text x="272" y="193.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DOC</text>
  <text x="324" y="193.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DCT</text>
  <text x="396" y="193.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">COMPANY</text>
  <text x="456" y="193.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ACTIVITY</text>
  <text x="522" y="193.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SEND TO PA</text>
  <text x="642" y="193.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">AMOUNT</text>
  <text x="704" y="193.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PA UUID</text>
  <text x="788" y="193.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">STATUS</text>
  <rect x="240" y="208" width="720" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">⋮</text>
  <text x="272" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1042</text>
  <text x="324" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">RI · Invoice</text>
  <text x="396" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="456" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Stores</text>
  <text x="522" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1 · For the platform</text>
  <text x="642" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1 254,00</text>
  <text x="704" y="224.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="788" y="213.0" width="103" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="839.5" y="224.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">9904 · Send failed</text>
  <rect x="240" y="238" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">⋮</text>
  <text x="272" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1041</text>
  <text x="324" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">RI · Invoice</text>
  <text x="396" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="456" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Central</text>
  <text x="522" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1 · For the platform</text>
  <text x="642" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">980,40</text>
  <text x="704" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">4f2c…a91e</text>
  <rect x="788" y="243.0" width="84" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="830.0" y="254.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">205 · Approved</text>
  <rect x="240" y="268" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="284.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">⋮</text>
  <text x="272" y="284.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1040</text>
  <text x="324" y="284.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">RM · Credit note</text>
  <text x="396" y="284.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="456" y="284.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Stores</text>
  <text x="522" y="284.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1 · For the platform</text>
  <text x="642" y="284.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">120,00</text>
  <text x="704" y="284.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">9b07…33c2</text>
  <rect x="788" y="273.0" width="89" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="832.5" y="284.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">200 · Deposited</text>
  <rect x="240" y="298" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="314.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">⋮</text>
  <text x="272" y="314.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1039</text>
  <text x="324" y="314.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">RI · Invoice</text>
  <text x="396" y="314.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="456" y="314.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Stores</text>
  <text x="522" y="314.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">2 · Not for the platform</text>
  <text x="642" y="314.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">3 600,00</text>
  <text x="704" y="314.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="788" y="303.0" width="151" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="863.5" y="314.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">9901 · Validation successful</text>
  <rect x="260" y="228" width="230" height="164" rx="8" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <text x="272" y="248" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Change the transaction type</text>
  <rect x="264" y="255" width="222" height="21" rx="5" fill="rgba(74,158,255,0.14)"/>
  <text x="272" y="270" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Look up the PA UUID</text>
  <text x="272" y="292" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Set the PA UUID…</text>
  <text x="272" y="314" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Send by email</text>
  <text x="272" y="336" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Edit the UBL</text>
  <text x="272" y="358" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Download the converted file</text>
  <text x="272" y="380" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Extract and process again</text>
  <rect x="20" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">One period</text>
  <text x="30" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">archive date or document date</text>
  <line x1="200" y1="97.0" x2="240" y2="91" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edl-arrow)"/>
  <rect x="20" y="196" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">⋮ or right-click</text>
  <text x="30" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the row's menu</text>
  <line x1="200" y1="213.0" x2="252" y2="218" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edl-arrow)"/>
  <rect x="20" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Platform UUID</text>
  <text x="30" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">looked up or typed by hand</text>
  <line x1="200" y1="317.0" x2="260" y2="287" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edl-arrow)"/>
  <rect x="20" y="360" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="375" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Send by email</text>
  <text x="30" y="388" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">to the buyer, with its PDF</text>
  <line x1="200" y1="377.0" x2="260" y2="309" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edl-arrow)"/>
  <rect x="1000" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Counted by NomaUBL</text>
  <text x="1010" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">500 a page, the total said</text>
  <line x1="1000" y1="157.0" x2="960" y2="156" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edl-arrow)"/>
  <rect x="1000" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A row opens its form</text>
  <text x="1010" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Summary · Source XML · UBL</text>
  <line x1="1000" y1="267.0" x2="780" y2="225" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edl-arrow)"/>
  <rect x="1000" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Status in colour</text>
  <text x="1010" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">from NomaUBL's groups</text>
  <line x1="1000" y1="347.0" x2="860" y2="287" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edl-arrow)"/>
</svg>

---

## What each row shows

The screen opens on the `documents` list view ([List Views](../configuration/list-views.md)), read as for the invoices, and on the documents **archived in the last 30 days**. One period sits at the top, on the **archive date** or the **document date**. NomaUBL filters, sorts and counts — 500 documents a page, the total said (*first 500 of 12 480*); each filter of the **Advanced filters** takes its operator, and *empty* / *not empty*.

The default columns are the archive fields: **DOC**, **DCT**, **Company**, **Activity**, **Sub-type**, **Send to PA**, **Party number**, **Amount**, **Document date**, **Archived**, **PA UUID**, **Status** (a coloured tag from NomaUBL's status groups), **Template**, **Due date**, **UBL number**, the transaction type, **Reason code**, **Reason** and **Source file**. Columns are added or removed in the `documents` list view, so the team's archive view opens on the fields it scans.

---

## Opening a document

A click on a row opens the document's form, with three tabs:

- **Summary** — the archive fields of the document: number, type and company, status, customer, UBL number, source file, archive date, invoice type, template, document date, PA UUID, amount.
- **Source XML** — the archived source, the document exactly as it was received, before any transform.
- **UBL** — present when the document became an invoice; the UBL that was produced and sent.

The source and the UBL are shown as code, with **Copy** and **Download**. A document that failed before producing UBL shows only its source — which is precisely what you need to see why.

---

## The row menu \{#ubl-tab-actions\}

The **⋮** at the start of a row, or a right-click on it, opens the document's menu. Each entry is offered to who may run it — the user's role and the key of his NomaUBL role:

| Entry | What it does | NomaUBL right |
|---|---|---|
| **Change the transaction type** | Asks the new type, picked among the [document types](../configuration/system/document-types.md) (B2B, B2C, B2G…), and writes it into the routing note of the stored UBL (`#BAR#B2C`, `#ADN#B2G` for B2G; the note is added after the type code when the UBL has none) and into the invoice header, so the lists show it at once. Only the type changes: no validation, no status change, nothing sent to the platform. | `invoice.edit-ubl` |
| **Look up the PA UUID** | See [Platform UUID](#pa-uuid). | `invoice.edit-ubl` |
| **Set the PA UUID…** | See [Platform UUID](#pa-uuid). | `invoice.edit-ubl` |
| **Send by email** | See [Send by email](#send-by-email). | `invoice.email` |
| **Edit the UBL** | Opens the stored UBL as text. Saving stores it the way the invoice editor saves an invoice: the UBL is validated again, and the resulting status and each validation finding stay on screen once the form is closed. An invoice already processed by the platform is refused (*Not saved, the platform already processed this invoice*); unlock it through *Set a status* first. | `invoice.edit-ubl` |
| **Download the converted file** | The archived UBL converted on demand by the document's [post-transform](../ubl-tools/post-transform.md) (CII…). | — |
| **Extract and process again** | Confirmed first: the archived source is extracted into the input folder of the document's template and processed again — the same pipeline as [Extract & Process](../processing/extract-and-process.md) with the *Archive* source —, replacing what NomaUBL holds for it. A warning from NomaUBL — a document already processed is ignored — is said as a warning. Handy to regenerate a document's outputs after a template or configuration change. | — |

Each entry reads the list again when it ends. A typical use of *Change the transaction type*: an invoice produced as B2B that should have been declared as B2C, corrected before it is sent.

### Platform UUID \{#pa-uuid\}

The platform's identifier of an invoice (its PA UUID) is what NomaUBL uses to act on it at the platform. When it is missing or wrong:

- **Look up the PA UUID** asks the platform for the invoice by its number, shows the UUID found and the endpoint that answered, and saves it once confirmed. It says when the invoice already holds that UUID, and when the platform does not know the invoice — nothing is changed then.
- **Set the PA UUID…** saves a UUID typed by hand (no spaces), and says the value it replaced.

The invoice's status and history are untouched. To find every sent invoice whose UUID is empty at once, use the **Integrity → Platform UUID** check — see [Lifecycle checks](../sync/scheduled-jobs/lifecycle-checks.md).

### Send by email \{#send-by-email\}

**Send by email** sends the issued invoice to **its buyer** by email with its readable PDF, through NomaUBL's own sending: the recipient is the buyer's email (BT-58), else an electronic address of scheme `EM`; an invoice with neither is not sent. It is confirmed first, and the notice names the address — and the address it really went to when NomaUBL redirects invoice emails (*Redirect invoice emails to* under *Settings › Global › SMTP*, on a test environment).

The outcome is recorded on the invoice: an invoice not meant for the platform takes the status *Sent by email* (`9915`, or *Email sending failed*, `9916`); one also sent to the platform keeps the platform's status, and the email is a history event. A new run of the source never sends an invoice already sent by email again; this entry does. The document types ticked *Email* send their validated invoices this way on their own — see [Document types](../configuration/system/document-types.md).

---

## Query it over REST

The same archive is reachable from an external application through `GET /api/list-documents` (documented in the built-in API reference), with per-document endpoints for the source XML and the generated UBL. It is the integration point for a downstream system that needs to pull an archived document without going through the UI.

---

## Access

| Role | E-Documents |
|---|---|
| **E-invoicing reader**, **E-invoicing operator** | The list, the form, *Download the converted file*. |
| **E-invoicing administrator** | + every entry of the row menu. |

**Reader, every application** reads the list and the form as the e-invoicing reader does. Only *Download the converted file* comes with the read of the screen. The other entries need the change grant: *Look up the PA UUID* and *Set the PA UUID…* are offered only to a user holding every function of their chain, saving included, so a reader never sees them; sending an email or changing the document is refused to a reader likewise. Each entry is also offered only when the user's NomaUBL role grants its key (`invoice.edit-ubl`, `invoice.email` — see [Roles](../configuration/security/roles.md#action-catalog)), and NomaUBL checks it again on its side. The page follows the same **company / role** access rules as the [E-Invoicing](./invoices.md) list — a user sees only the companies their NomaUBL role allows.

---

## Tips & best practices

- **Start here when a spool "disappeared".** If a document never reached the invoice list, E-Documents shows whether it was archived at all and lets you read its source to find the reason.
- **Look up the UUID before acting at the platform.** An invoice without its PA UUID cannot be acted on at the platform; *Look up the PA UUID* fixes one invoice, the *Platform UUID* check fixes them all.
- **Pin the columns you scan.** Set the `documents` list view once so the archive opens on the fields that matter to your team.
- **Use the REST endpoint for downstream pulls.** `/api/list-documents` gives an external system the same archive without screen-scraping.
