---
title: Entry forms
description: "NomaUBL entry forms: simpler invoice editors defined in Settings — per section and field shown, read-only or hidden, default values, required fields, rule-set warning — granted per role, with a picker in the invoice editor."
keywords: [NomaUBL, entry forms, invoice editor, simple form, required fields, default values, hidden fields, roles, rule set, EN 16931, promotion, JD Edwards, SAP, NetSuite, custom ERP]
---

# Entry forms

An **entry form** is a simpler version of the [invoice editor](../application/invoice-actions.md#create-invoice): for each section and field, it decides whether the field is shown, read-only or hidden, gives a default value and makes a field required. Forms are granted per role, so a customer-service team can enter invoices on a short form while accountants keep the complete editor.

Access: **Setup → Administration → Settings → Views & UI**, where each form is listed as *Entry form : name* (badge `form`); **+ New** on the Settings home creates one. The section and field names are those of the invoice editor.

---

## At a glance

<svg viewBox="0 0 1200 524" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nlef-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nlef-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nlef-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nlef-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="18" width="760" height="478" rx="14" fill="url(#nlef-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Settings</text>
  <rect x="240" y="62" width="78" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="279.0" y="76.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">← Settings</text>
  <text x="330" y="77" fill="#94a3b8" fontSize="10.5" fontFamily="system-ui, sans-serif">Views &amp; UI</text>
  <text x="394.8" y="77" fill="#64748b" fontSize="10.5" fontFamily="system-ui, sans-serif">›</text>
  <text x="406.8" y="77" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Entry form : easy-invoice</text>
  <rect x="905" y="62" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="932.5" y="76.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Remove</text>
  <rect x="853" y="62" width="44" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="875.0" y="76.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Copy</text>
  <text x="240" y="110" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Given per role (Roles → Access). A hidden field keeps its value.</text>
  <rect x="880" y="96" width="80" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="920.0" y="110.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Preview</text>
  <text x="240" y="136" fill="#94a3b8" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">LABEL (ENGLISH)</text>
  <rect x="240" y="142" width="340" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="156.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Easy Invoice</text>
  <text x="600" y="136" fill="#94a3b8" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">LABEL (FRENCH)</text>
  <rect x="600" y="142" width="360" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="610" y="156.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Facture simplifiée</text>
  <rect x="240" y="178" width="720" height="32" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="198" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">▸</text>
  <text x="268" y="198" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Document Keys</text>
  <rect x="840" y="185" width="110" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="895.0" y="197.2" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Always shown</text>
  <rect x="240" y="214" width="720" height="32" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="234" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">▸</text>
  <text x="268" y="234" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Invoice Header</text>
  <text x="420" y="234" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">14 / 14 fields</text>
  <rect x="840" y="221" width="110" height="18" rx="9.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="895.0" y="233.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Shown</text>
  <rect x="240" y="250" width="720" height="32" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="270" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">▾</text>
  <text x="268" y="270" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Customer</text>
  <text x="420" y="270" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">13 / 15 fields</text>
  <rect x="840" y="257" width="110" height="18" rx="9.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="895.0" y="269.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Shown</text>
  <text x="284" y="300" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Customer name</text>
  <rect x="520" y="288" width="96" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="568.0" y="299.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Shown</text>
  <rect x="640" y="291" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M642.5,296.5 L644.8,298.8 L648.8,294" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="657" y="300" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Required</text>
  <rect x="760" y="286" width="180" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="770" y="299.5" fill="#475569" fontSize="8.5" fontFamily="system-ui, sans-serif">Default value</text>
  <text x="284" y="324" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Customer SIREN</text>
  <rect x="520" y="312" width="96" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="568.0" y="323.2" fill="#fb923c" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Read-only</text>
  <rect x="640" y="315" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="657" y="324" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Required</text>
  <rect x="760" y="310" width="180" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="770" y="323.5" fill="#475569" fontSize="8.5" fontFamily="system-ui, sans-serif">Default value</text>
  <rect x="240" y="340" width="720" height="32" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="360" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">▸</text>
  <text x="268" y="360" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Payment</text>
  <text x="420" y="360" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">6 / 6 fields</text>
  <rect x="840" y="347" width="110" height="18" rx="9.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="895.0" y="359.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Shown</text>
  <rect x="240" y="376" width="720" height="32" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="396" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">▸</text>
  <text x="268" y="396" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Notes</text>
  <rect x="840" y="383" width="110" height="18" rx="9.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="895.0" y="395.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Shown</text>
  <rect x="240" y="412" width="720" height="32" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="432" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">▸</text>
  <text x="268" y="432" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Extensions</text>
  <text x="420" y="432" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">· new</text>
  <rect x="840" y="419" width="110" height="18" rx="9.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="895.0" y="431.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Shown</text>
  <rect x="240" y="448" width="720" height="32" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="468" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">▸</text>
  <text x="268" y="468" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Invoice Lines</text>
  <text x="420" y="468" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">14 / 14 fields</text>
  <rect x="840" y="455" width="110" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="895.0" y="467.2" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Always shown</text>
  <rect x="20" y="96" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Given per role</text>
  <text x="30" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Roles → Access</text>
  <line x1="200" y1="113.0" x2="240" y2="107" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlef-arrow)"/>
  <rect x="20" y="145" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="160" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Labels EN / FR</text>
  <text x="30" y="173" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the form's name</text>
  <line x1="200" y1="162.0" x2="240" y2="153" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlef-arrow)"/>
  <rect x="20" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A field</text>
  <text x="30" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">shown, read-only or hidden</text>
  <line x1="200" y1="307.0" x2="284" y2="300" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlef-arrow)"/>
  <rect x="1000" y="96" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Preview</text>
  <text x="1010" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the invoice editor with it</text>
  <line x1="1000" y1="113.0" x2="960" y2="107" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlef-arrow)"/>
  <rect x="1000" y="220" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="235" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A section</text>
  <text x="1010" y="248" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">shown, fields shown / total</text>
  <line x1="1000" y1="237.0" x2="950" y2="230" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlef-arrow)"/>
  <rect x="1000" y="380" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="395" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Never mentioned</text>
  <text x="1010" y="408" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">marked new</text>
  <line x1="1000" y1="397.0" x2="490" y2="428" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlef-arrow)"/>
</svg>

---

## Creating a form

**+ New**, entry form, asks for a name; the form is stored as `entry-form-<name>` and starts from NomaUBL's complete definition — every section and field shown. **Copy**, in the bar of a form, duplicates it; **Remove** deletes it. A line above the form recalls that it is *given per role (Roles → Access)* and that *a hidden field keeps its value*.

| Field | Description |
|---|---|
| **Label (English)** · **Label (French)** | Name shown in the editor's picker, in the user's language (English when no French label). |
| **Preview** | Opens the invoice editor with the form. |

---

## Sections and fields \{#fields\}

One line per section of the invoice editor — header, supplier, customer, delivery, payment, allowances and charges, notes, extensions, lines… —, with *shown / total fields*; a section unfolds to its fields, with a **Shown** box to hide the whole section, **Folded when the editor opens**, and **Show all** / **Hide all**. *Document Keys* and *Invoice Lines* are **Always shown**; *VAT Summary* and *Totals* are computed. The **Extensions** section lists the custom fields an invoice carries in its extension block (outside EN 16931): the form may show them, make them read-only or hide them.

| Column | Description |
|---|---|
| **In the form** | **Shown**, **Read-only** (greyed, no input) or **Hidden**. A hidden field keeps its value and is saved with the invoice, so a simple form never loses data from a rich invoice. |
| **Required** | The save is refused while the field is empty — *Required: …* — on single-value fields; a line field is required on every line. |
| **Default value** | Value of a new invoice (and of each new line for line fields). A list field takes a value of its list; a date takes `today`, `today+N`, `today-N` or a date. |

A section or field the form never mentioned shows a **new** tag; it stays unmentioned until it is shown. A save without a change writes nothing.

### Warnings \{#warnings\}

- Under a field: *Required, but the user cannot fill it and it has no default.* — required, not shown, without default.
- At the top: *Required by the rule set …, but not editable in this form and without a value: Section › Field, … Show the field or give it a default, or the invoice fails validation.* The check uses the default [rule set](../ubl-tools/xsl-editor.md): every business term it requires must be shown, or have a value.

---

## In the invoice editor \{#in-the-editor\}

- The editor opens on the role's default form. With several forms granted, a picker in its header switches form; what was typed is kept, and only empty fields take the new form's defaults.
- Defaults apply to a new invoice and to each new line. Opening an existing invoice (edit, copy) keeps its values.
- The required check adds to the XSD and Schematron validation; it does not replace it. A form is a convenience of the editor, not a security rule: the server stores the hidden fields like any other.

---

## Access \{#access\}

In [Roles](./security/roles.md#entry-forms), stage **Access**, **Entry forms** lists the forms to tick, and **Entry form opened first** picks the one the editor opens on. A role without any form ticked keeps the complete editor.

Forms move between environments by [promotion](../management/promotion.md) (kind *Entry form*); the role grants stay with the roles of each environment.

---

## Tips & best practices

- **Start from the fields the team actually types.** Hide the rest rather than removing it: hidden values stay on the invoice.
- **Give constant values a default and lock them.** A currency, a payment means or a profile shown read-only with a default avoids typing errors.
- **Clear every rule-set warning before granting the form.** A required term the user cannot fill produces invoices that fail validation.
- **Use Preview after each change.** It shows the editor exactly as the role will see it.
