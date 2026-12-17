---
title: "Invoice detail"
description: "The NomaUBL invoice window — key figures, actions grouped by purpose (Platform, Correct, Files), the Summary with seller and buyer side by side, Lines, VAT, Notes, History and Findings tabs, the PDF beside the invoice; fix the buyer of an addressing reject, run the seller actions, step through the list."
keywords: [NomaUBL, e-invoicing, invoice detail, invoice window, summary, seller, buyer, lines, VAT, notes, history, lifecycle, findings, PDF, fix buyer, seller actions, JD Edwards, SAP, NetSuite, custom ERP]
---

# Invoice detail

A row of the [E-Invoicing](./invoices.md) list opens the invoice in its own window, over the list: what it is, where it stands and why, its key figures, the actions NomaUBL offers on it, and its tabs — **Summary**, **Lines**, **VAT**, **Notes**, **History**, **Findings** — with the readable **PDF** beside it. Everything is read from NomaUBL and from the UBL it stores, whatever the source system — JD Edwards, SAP, NetSuite or a custom ERP.

---

## At a glance

<svg viewBox="0 0 1200 400" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nlw-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nlw-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nlw-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nlw-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="360" rx="14" fill="url(#nlw-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <rect x="240" y="36" width="52" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="266.0" y="50.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">← Back</text>
  <text x="304" y="51" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Invoices  ›  Invoice 1042RI00001</text>
  <rect x="580" y="36" width="92" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="626.0" y="50.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">‹   3 / 50   ›</text>
  <text x="240" y="86" fill="#e2e8f0" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">1042RI00001</text>
  <rect x="348" y="74" width="103" height="18" rx="9.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="399.5" y="86.2" fill="#f87171" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">9904  Send failed</text>
  <text x="461" y="87" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="501" y="87" fill="#64748b" fontSize="9.5" fontFamily="ui-monospace, monospace">JDE 1042 / RI</text>
  <rect x="240" y="98" width="450" height="24" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="114" fill="#fb923c" fontSize="9" fontFamily="system-ui, sans-serif">Why: … · Expected action: …</text>
  <rect x="240" y="130" width="84" height="40" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="248" y="145" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">CUSTOMER</text>
  <text x="248" y="162" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">ACME</text>
  <rect x="330" y="130" width="84" height="40" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="338" y="145" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">ISSUED ON</text>
  <text x="338" y="162" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">15/11/2026</text>
  <rect x="420" y="130" width="84" height="40" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="428" y="145" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">EXCL. VAT</text>
  <text x="428" y="162" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">€ 1 045</text>
  <rect x="510" y="130" width="84" height="40" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="518" y="145" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">INCL. VAT</text>
  <text x="518" y="162" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">€ 1 254</text>
  <rect x="600" y="130" width="84" height="40" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="608" y="145" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">TO PAY</text>
  <text x="608" y="162" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">€ 1 254</text>
  <rect x="240" y="182" width="42" height="22" rx="5" fill="url(#nlw-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="261.0" y="196.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Edit</text>
  <rect x="288" y="182" width="42" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="309.0" y="196.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Copy</text>
  <rect x="336" y="182" width="82" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="377.0" y="196.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Platform 2 ▾</text>
  <rect x="424" y="182" width="77" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="462.5" y="196.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Correct 4 ▾</text>
  <rect x="507" y="182" width="67" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="540.5" y="196.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Files 2 ▾</text>
  <rect x="580" y="182" width="27" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="593.5" y="196.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">⋯</text>
  <text x="240" y="234" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Summary</text>
  <line x1="240" y1="242" x2="277.24" y2="242" stroke="#4a9eff" strokeWidth="2"/>
  <text x="299.24" y="234" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Lines 3</text>
  <text x="358.48" y="234" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">VAT 1</text>
  <text x="407.08000000000004" y="234" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Notes 2</text>
  <text x="466.32000000000005" y="234" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">History 6</text>
  <text x="536.2" y="234" fill="#f87171" fontSize="9.5" fontFamily="system-ui, sans-serif">Findings 2</text>
  <text x="611.4000000000001" y="234" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">PDF</text>
  <line x1="240" y1="243" x2="690" y2="243" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="256" width="222" height="74" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="274" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">SELLER</text>
  <text x="250" y="294" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Beta SARL</text>
  <text x="250" y="310" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">SIREN 123456789</text>
  <rect x="468" y="256" width="222" height="74" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="478" y="274" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">BUYER</text>
  <text x="478" y="294" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="478" y="310" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">SIREN 987654321</text>
  <rect x="710" y="74" width="250" height="290" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <rect x="720" y="82" width="98" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="769.0" y="96.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Download the PDF</text>
  <rect x="873" y="82" width="79" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="912.5" y="96.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Hide the PDF</text>
  <rect x="725" y="114" width="220" height="238" rx="4" fill="#f8fafc" fillOpacity="0.9"/>
  <rect x="740" y="132" width="150" height="6" rx="2" fill="#94a3b8"/>
  <rect x="740" y="158" width="120" height="6" rx="2" fill="#94a3b8"/>
  <rect x="740" y="184" width="90" height="6" rx="2" fill="#94a3b8"/>
  <rect x="740" y="210" width="150" height="6" rx="2" fill="#94a3b8"/>
  <rect x="740" y="236" width="120" height="6" rx="2" fill="#94a3b8"/>
  <rect x="740" y="262" width="90" height="6" rx="2" fill="#94a3b8"/>
  <rect x="740" y="288" width="150" height="6" rx="2" fill="#94a3b8"/>
  <rect x="1000" y="30" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="45" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Steps through the rows</text>
  <text x="1010" y="58" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">previous / next, arrow keys</text>
  <line x1="1000" y1="47.0" x2="698" y2="47" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlw-arrow)"/>
  <rect x="20" y="124" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="139" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Key figures</text>
  <text x="30" y="152" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">read from the UBL</text>
  <line x1="200" y1="141.0" x2="240" y2="150" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlw-arrow)"/>
  <rect x="20" y="176" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="191" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Edit · Copy · actions</text>
  <text x="30" y="204" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Platform · Correct · Files</text>
  <line x1="200" y1="193.0" x2="240" y2="193" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlw-arrow)"/>
  <rect x="20" y="228" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="243" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Tabs with their counts</text>
  <text x="30" y="256" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">history, findings: one line each</text>
  <line x1="200" y1="245.0" x2="240" y2="236" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlw-arrow)"/>
  <rect x="1000" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The PDF beside</text>
  <text x="1010" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">kept as you left it</text>
  <line x1="1000" y1="217.0" x2="960" y2="220" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlw-arrow)"/>
</svg>

---

## Stepping through the rows \{#stepping\}

The bar above the invoice says where it stands in the list (`3 / 50`, in the list's order with its filters and sort) with previous and next; the arrow keys step too. An invoice is read after another without going back to the list. **Back** and the path return to the list as it was left. An invoice opened from another page (a dashboard, a diagnostic) shows **← Back** to that page instead.

## Header and key figures \{#header\}

The UBL number, the status tag (code and label), the customer, the JD Edwards document number and type (`JDE 1042 / RI`), and a **Reviewed** tag when customer service marked it. A banner gives **why** the invoice stands there — the reason, the expected action, the status note, NomaUBL's message. Below, the key figures read from the stored UBL: *Customer*, *Issued on*, *Due on*, *Excl. VAT*, *VAT*, *Incl. VAT*, *To pay*, *Transaction*, *Company*.

---

## Actions grouped by purpose \{#actions\}

| Button | Actions |
|---|---|
| **Edit**, **Copy** | The invoice opened in the [invoice editor](./invoice-actions.md#create-invoice) — corrected, or copied to a new invoice. *Edit* is not offered on a status the platform protects. |
| **Platform** | *Resend to the platform*, [*Set a status*](./invoice-actions.md#set-status) (on the platform or in NomaUBL's database), [*Payment received*](./invoice-actions.md#payment-received) on an issued B2B invoice already at the platform, the [seller and custom actions](#seller-actions), and [*Send to the ERP*](../management/erp-integrations.md) when an ERP integration is switched on for the invoice's direction. |
| **Correct** | *Reprocess in full* (a `9905` on a template that allows it), [*Fix the buyer*](#fix-buyer), *Validate the UBL* (XSD and Schematron on the stored UBL, nothing changed), *Mark reviewed* / *Clear the review mark*. |
| **Files** | *Download the UBL*, [*Email the PDF*](./invoice-actions.md#email). |
| **⋯** | [*Delete*](#delete), with everything NomaUBL keeps of the invoice. |

Each group lists only what NomaUBL offers on this invoice and what the user's roles allow — the application role and the NomaUBL role, action by action —, each entry with a line saying what it does; a group with nothing to offer is not drawn. The invoice's direction decides too: an issued invoice gets the seller's actions, a received one the buyer's statuses. An action that changes the invoice is confirmed first; each ends on NomaUBL's own answer, and a change reads the invoice again.

**Set a status**, **Fix the buyer** and **Email the PDF** wait for NomaUBL's answer in their dialog: a refusal is said there, with everything typed kept.

### Seller and custom actions \{#seller-actions\}

When an issued invoice is in a status that requires a follow-up by the seller, the **Platform** menu lists the recommended actions:

| Status | Suggested actions |
|---|---|
| **205** Approved | *Payment received* |
| **206** Partially approved / **207** Disputed | *Credit note*, *Corrected invoice* |
| **208** Suspended | *Send completed* |
| **210** Refused | *Cancel in accounting* |
| **213** Rejected | *Cancel in accounting*, *New invoice* |
| **9904** Send failed / **9907** PA import failed | *Resend to the platform (connector)* |

Each action is bound to *API connector* endpoints configured on the [Actions](../management/actions.md) page. An action not configured for this deployment is shown greyed, marked *(not configured)*. The **custom actions** set on the same page follow — those whose direction and statuses match the invoice —, each with its own chain of connector calls.

A click opens a confirmation that lists the calls the action makes, in order, with their parameters resolved on the invoice; a custom action's parameters can be edited there before it runs. **Run** executes the steps one after the other; the result lists each call with its outcome, and says when a failed step marked to stop skipped the remaining ones.

### Fix the buyer \{#fix-buyer\}

The most frequent PA rejections are about the **buyer's identifiers** — SIREN (BT-47), SIRET (BT-46), intra-community VAT (BT-48) and electronic address (BT-49). **Correct → Fix the buyer** opens a form pre-filled from the stored UBL, to correct just those fields without re-editing the whole invoice:

- a search line (*Company name, SIREN or SIRET…*) looks the company up at INSEE and lists its active head office (a SIREN line) and establishments (a SIRET line each); a SIREN line sets the company alone, a SIRET line the establishment too;
- **Directory**, next to the SIREN, lists the electronic addresses the PPF directory holds for that SIREN, each with its scheme and its state (*enabled* or *not reachable*); picking one fills the electronic address — it is never guessed from the SIREN;
- **Resend to the platform if the validation passes** sends the invoice again once corrected.

Only the changed identifiers are replaced inside the stored UBL — the rest of the document stays untouched — then the invoice is **revalidated on the spot**, and the dialog says the resulting status, the validation errors left and whether the resend went through, with each value changed (*from → to*). An audit event records the old and new values in the history. The action appears only while the invoice is still correctable — before the PA has taken it over, or when it was **Rejected (213) for an addressing reason**: `ADR_ERR`, `REJ_ADR` (the platform's addressing control) or `DEST_INC` (recipient unknown in the directory). In those three cases the invoice never reached the customer, which makes the resend safe; every other PA-processed status stays locked.

A repair whose validation raises no error also marks the invoice *Reviewed* in the list, and renders its readable PDF again with the corrected identifiers. An electronic address picked in the directory goes with its own scheme; one typed by hand keeps the scheme already on the document — `0225` when there is none. The correction is logged as a plain history entry (*Identifiants acheteur corrigés*), without triggering the notification rule of the current status again, and the outcome of the new validation (`9901` / `9902`) is added to the history whenever it differs from the latest event. The keys stored on the row when the document was first processed (alpha key, customer number, business unit, routing code) are kept. Format safeguards (SIREN/SIRET length and coherence, VAT shape) and the PA-protection rule apply — the same checks as the `POST /api/invoices/{doc}/{dct}/{kco}/fix-buyer` endpoint in the [API reference](/nomaubl/api-reference).

### Delete \{#delete\}

**⋯ → Delete** removes the invoice and every related record — log row (source XML, PA transaction reference, source file name), lifecycle, lines, VAT and validation — so a later run of the same document starts fresh and the [watched folders](../management/watched-folders.md) can pick its source file up again. Deletion follows the same protection as *Fix the buyer*: it is not offered once the PA has processed the invoice, except for a **213** rejection with an addressing reason.

---

## Summary tab \{#summary-groups\}

<svg viewBox="0 0 1200 408" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="ids-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="ids-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="ids-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="ids-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="338" rx="14" fill="url(#ids-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="52" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Summary</text>
  <line x1="236" y1="62" x2="285.16" y2="62" stroke="#4a9eff" strokeWidth="2"/>
  <text x="305.16" y="52" fill="#94a3b8" fontSize="10.5" fontFamily="system-ui, sans-serif">Lines</text>
  <rect x="340.56000000000006" y="41" width="20" height="15" rx="7.5" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="350.56000000000006" y="51.7" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">3</text>
  <text x="380.56000000000006" y="52" fill="#94a3b8" fontSize="10.5" fontFamily="system-ui, sans-serif">VAT</text>
  <rect x="404.20000000000005" y="41" width="20" height="15" rx="7.5" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="414.20000000000005" y="51.7" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">1</text>
  <text x="444.20000000000005" y="52" fill="#94a3b8" fontSize="10.5" fontFamily="system-ui, sans-serif">Notes</text>
  <rect x="479.6" y="41" width="20" height="15" rx="7.5" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="489.6" y="51.7" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">2</text>
  <text x="519.6" y="52" fill="#94a3b8" fontSize="10.5" fontFamily="system-ui, sans-serif">History</text>
  <rect x="566.76" y="41" width="20" height="15" rx="7.5" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="576.76" y="51.7" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">6</text>
  <text x="606.76" y="52" fill="#94a3b8" fontSize="10.5" fontFamily="system-ui, sans-serif">Findings</text>
  <rect x="659.8" y="41" width="20" height="15" rx="7.5" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="669.8" y="51.7" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">0</text>
  <text x="699.8" y="52" fill="#94a3b8" fontSize="10.5" fontFamily="system-ui, sans-serif">PDF</text>
  <line x1="236" y1="63" x2="964" y2="63" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="78" width="280" height="128" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="96" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">SELLER</text>
  <line x1="240" y1="104" x2="520" y2="104" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="124" fill="#e2e8f0" fontSize="12.5" fontWeight="700" fontFamily="system-ui, sans-serif">Gamma SAS</text>
  <text x="252" y="140" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">4 avenue des Champs</text>
  <text x="252" y="154" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">69002 Lyon · FR</text>
  <rect x="252" y="166" width="89" height="16" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="177.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">SIREN</text>
  <text x="285.8" y="177.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">123456789</text>
  <rect x="347" y="166" width="115" height="16" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="353" y="177.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">SIRET</text>
  <text x="380.8" y="177.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">12345678900011</text>
  <rect x="252" y="186" width="100" height="16" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="197.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">VAT</text>
  <text x="276.28" y="197.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">FR32123456789</text>
  <rect x="358" y="186" width="125" height="16" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="364" y="197.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Address</text>
  <text x="401.32" y="197.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">0225:123456789</text>
  <rect x="680" y="78" width="280" height="128" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="692" y="96" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">BUYER</text>
  <line x1="680" y1="104" x2="960" y2="104" stroke="#1f2937" strokeWidth="1"/>
  <text x="692" y="124" fill="#e2e8f0" fontSize="12.5" fontWeight="700" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="692" y="140" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">12 rue de la République</text>
  <text x="692" y="154" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">75001 Paris · FR</text>
  <rect x="692" y="166" width="89" height="16" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="698" y="177.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">SIREN</text>
  <text x="725.8" y="177.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">987654321</text>
  <rect x="787" y="166" width="100" height="16" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="793" y="177.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">VAT</text>
  <text x="811.28" y="177.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">FR45987654321</text>
  <rect x="692" y="186" width="125" height="16" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="698" y="197.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Address</text>
  <text x="735.32" y="197.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">0225:987654321</text>
  <rect x="584.0" y="112" width="32" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="600.0" y="123.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">B2B</text>
  <line x1="532" y1="138" x2="666" y2="138" stroke="#4a9eff" strokeWidth="2" markerEnd="url(#ids-arrow)"/>
  <text x="600.0" y="156" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="ui-monospace, monospace">0225:123456789</text>
  <text x="600.0" y="169" fill="#64748b" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">to</text>
  <text x="600.0" y="182" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="ui-monospace, monospace">0225:987654321</text>
  <rect x="240" y="218" width="354.0" height="120" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="236" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">DOCUMENT</text>
  <line x1="240" y1="244" x2="594.0" y2="244" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="262" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">Type code</text>
  <text x="360" y="262" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">380 – Commercial invoice</text>
  <text x="252" y="278" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">Profile</text>
  <text x="360" y="278" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">S1</text>
  <text x="252" y="294" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">Currency</text>
  <text x="360" y="294" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">EUR</text>
  <text x="252" y="310" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">Order</text>
  <text x="360" y="310" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">PO-2026-118</text>
  <text x="252" y="326" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">Rule set</text>
  <text x="360" y="326" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">en16931</text>
  <rect x="606.0" y="218" width="354.0" height="120" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="618.0" y="236" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">PAYMENT</text>
  <line x1="606.0" y1="244" x2="960.0" y2="244" stroke="#1f2937" strokeWidth="1"/>
  <text x="618.0" y="262" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">Means</text>
  <text x="726.0" y="262" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">30 – Credit transfer</text>
  <text x="618.0" y="278" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">IBAN</text>
  <text x="726.0" y="278" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">FR76 3000 4000 0100 …</text>
  <text x="618.0" y="294" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">BIC</text>
  <text x="726.0" y="294" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">BNPAFRPPXXX</text>
  <text x="618.0" y="310" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">Terms</text>
  <text x="726.0" y="310" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">30 days end of month</text>
  <rect x="510.0" y="366" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="520.0" y="381" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The route</text>
  <text x="520.0" y="394" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">transaction · the two addresses</text>
  <line x1="600.0" y1="366" x2="600.0" y2="188" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ids-arrow)"/>
  <rect x="20" y="34" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="49" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Tabs with their counts</text>
  <text x="30" y="62" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">findings counted in red</text>
  <line x1="200" y1="51.0" x2="240" y2="52" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ids-arrow)"/>
  <rect x="20" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Seller, as printed</text>
  <text x="30" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">name, address, then its ids</text>
  <line x1="200" y1="167.0" x2="240" y2="150" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ids-arrow)"/>
  <rect x="20" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">What the document is</text>
  <text x="30" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">type, profile, order, rule set</text>
  <line x1="200" y1="317.0" x2="240" y2="300" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ids-arrow)"/>
  <rect x="1000" y="170" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Each identifier once</text>
  <text x="1010" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">SIREN, SIRET, VAT, address</text>
  <line x1="1000" y1="187.0" x2="950" y2="178" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ids-arrow)"/>
  <rect x="1000" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">How it is paid</text>
  <text x="1010" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">means, bank, terms, other totals</text>
  <line x1="1000" y1="317.0" x2="960" y2="300" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ids-arrow)"/>
</svg>

The Summary reads as the invoice prints it:

- **Seller** and **Buyer** side by side, each with its name (and trading name when another), address and contact, then its identifiers **once each** — SIREN, SIRET, VAT number, other identifier, electronic address with its scheme (`0225:987654321`); an identifier that repeats the SIREN or the SIRET is not said again.
- Between them, **the route**: the transaction type (B2B, B2C…) and the two electronic addresses it goes from and to.
- **Delivery**, **Payee** and **Agent** cards when the invoice has them.
- **Document** — type code, profile, currency, buyer reference, order, sales order, contract, project, accounting cost, invoice period and the **Rule set** the invoice was produced under (see [Rule sets](../ubl-tools/rule-sets.md)).
- **Payment** — means, IBAN, account, BIC, payment ID, terms, and the totals the key figures do not say: the lines' sum when allowances or charges make it differ, the allowances, the charges, what was already paid.
- **Allowances and charges** — the document-level ones, each with its reason code and reason, amount, percentage and base when the invoice gives them, VAT category and rate.

---

## Lines tab

A table of the invoice lines: **Line**, **Name**, **Item**, **Description**, **Standard id**, **Quantity**, **Unit**, **Unit price**, **Allowance**, **Amount**, **VAT category**, **Rate**, the **Exemption code** when a line carries one, **Exemption**, **Order** and **Note**.

A line opens on what it says beyond its columns, when it carries any: the buyer's item id, every item classification (BT-158) with its list ID and version, the origin country, the line period, the additional item properties (BG-32), the order line reference, the document references (BT-128), the line-level allowances and charges (BG-27 / BG-28) and the price allowance (BT-147) with its gross price.

## VAT tab

The VAT breakdown carried by the UBL: **VAT category**, **Rate**, **Taxable**, **VAT**, the **Exemption code** when one applies, and **Exemption**.

## Notes tab

Document-level notes (`BT-22`), one per line, each with its **subject code** (e.g. `PMD`, `PMT`, `REG`) and its label from the *note-types* reference list, then the free text.

## History tab \{#history\}

The **lifecycle** — every status the invoice has been in, one event per line: the status tag (coloured by its group), the status label and the message returned by the platform, the date, and for a refusal the **rejection reason** and the **expected action**, plus the status note.

Events are added by the status retrieval and never modified. An administrator can **delete an event** (the ✕ on its line, after a confirmation): the invoice's status then follows the last remaining event — the clean manual fix when the platform delivered a stray status (a *Refusée* it later superseded, say). It is gated by the **Delete lifecycle event** action (`invoice.lifecycle-delete`) in the [roles](../configuration/security/roles.md).

The three refusal fields — **rejection reason**, **expected action** and **status note** — also live in the column catalog, so they can be shown as list columns from the [List Views](../configuration/list-views.md) editor when a team needs to scan or sort by refusal reason without opening each invoice.

## Findings tab

The validation findings recorded for the invoice (XSD / Schematron), one per line, with their level, rule, source, date and message. The tab's count is shown in red when there are findings. *Correct → Validate the UBL* checks the stored UBL again without changing anything.

---

## The PDF beside the invoice \{#pdf\}

**PDF**, at the end of the tabs, shows the readable PDF **beside the invoice**, each side scrolling on its own, with *Download the PDF* and *Hide the PDF*; the choice is kept in the browser for the next invoice. NomaUBL makes the PDF when it is shown. On a narrow screen the PDF comes under the tabs.

### The largest PDF \{#largest-pdf\}

The PDF reaches the page inside the server's answer, up to the size set on its endpoint: **Largest answer (MB)** of `invoice_pdf` — and of `vat_declaration_pdf` for the VAT declaration's CA3 —, on the `nomaubl` connector under **Liberty Next → Data → Connectors**: 20 MB as delivered, blank for no limit (see [The call](../../liberty/framework/build/api-endpoints.md#call)). A larger PDF is refused and the page says its size.

---

## The assistant knows the invoice \{#assistant\}

While an invoice is open, the [assistant](./ai-capabilities.md) is told what it is looking at: its number and JD Edwards keys (document, type, company), its status and why, the expected action, the customer, the dates, the amounts and the number of findings. A question about "this invoice" needs no number.

---

## Access

The invoice window is given to every e-invoicing role that reads the list, and to *Reader, every application*; a reader also runs what only reads (*Download the UBL*, *Validate the UBL*). The actions follow the operator and administrator roles, each only when the user's NomaUBL role grants its key — see [E-Invoicing › Access](./invoices.md#access).

---

## Tips & best practices

- **Step through the rows** instead of going back to the list: the arrow keys move from one invoice to the next in the list's order.
- **Leave the PDF beside the invoice** while checking a series: the choice is kept for the next invoice.
- **Read the banner first.** The reason, the expected action and NomaUBL's message usually say which menu to open: *Correct* for a validation or addressing problem, *Platform* for what the buyer asked.
