---
title: Allowances / Charges
description: "NomaUBL UBL Defaults — Allowances / charges section: default reason code picked from the UNTDID 5189 (allowances) and 7161 (charges) lists, default reason text, and mapping of source codes to UBL codes, for document and line allowances and charges, and rules carrying source lines (freight, fees) as document-level charges or allowances."
keywords: [NomaUBL, UBL, defaults, allowances, charges, reason code, UNTDID 5189, UNTDID 7161, BT-97, BT-98, BT-104, BT-105, ChargeIndicator, JD Edwards, SAP, NetSuite, custom ERP]
---

# Allowances / Charges

The **Allowances / charges** section sets how NomaUBL fills the **reason code** and the **reason text** of the allowances and charges, at document level (BG-20 / BG-21) and at line level (BG-27 / BG-28): source codes converted to the UNTDID 5189 / 7161 codes, a default code when the source has none, and the label of the list when the source gives no text. It works the same whatever the source system — JD Edwards, SAP, NetSuite or a custom ERP.

The override mechanism (shared defaults, or an override for one document) is described in the [Overview](./overview.md).

---

## Two blocks

| Block | Direction | Code / text |
|---|---|---|
| **Allowance (ChargeIndicator = false)** | Money off | BT-98 / BT-140 (code), BT-97 / BT-139 (text) |
| **Charge (ChargeIndicator = true)** | Money on | BT-105 / BT-145 (code), BT-104 / BT-144 (text) |

Each block has the same fields:

| Field | Description |
|---|---|
| **BT-98 / BT-140 Reason code** (allowance), **BT-105 / BT-145 Reason code** (charge) | Default code, picked from the list — allowance reasons (UNTDID 5189) or charge reasons (UNTDID 7161), shown with their label. Used when the source gives no code. Picking a code fills the reason with its label, unless a text was already typed. |
| **BT-97 / BT-139 Reason** (allowance), **BT-104 / BT-144 Reason** (charge) | Default text, used with the default code (or when there is no code at all). |
| **Source code → code** | Table **External code** → **Reason code**: converts a code of the source system into a code of the list (**+ mapping** adds a row). A source code absent from the table goes through unchanged. |

The two lists are delivered with NomaUBL in French and English (*list-allowance-reasons*, *list-charge-reasons*) and appear in the *Custom data* area of **Settings**.

---

## How the code and the text are chosen \{#how-the-code-and-the-text-are-chosen\}

For each allowance or charge, at document level or line level:

| | Rule |
|---|---|
| **Code** | No code in the source → the default code. Otherwise the source code, converted by the mapping when it is listed there. |
| **Text** | 1. The source text. 2. Otherwise the default text, when the code is the default code or there is no code. 3. Otherwise the label of the code in the list (French label). |

The direction comes from the *Charge indicator* of the mapping: the charge block applies to charges, the allowance block to allowances. The mapping of the allowances and charges themselves — document-level section *Document Allowances/Charges* and line-level section *Line Allowances/Charges* — is described on the [XSL editor](../xsl-editor.md#variable-mapping) page.

---

## Lines carried as a document charge or allowance \{#lines-as-document-charges\}

Some source lines are not invoice lines for the standard: a freight line, a handling fee, a discount printed as a line. **Rules on the lines**, under **Lines carried as a document charge or allowance**, name them; a matching line leaves the invoice lines and becomes a document-level charge (BG-21) or allowance (BG-20).

<svg viewBox="0 0 1200 390" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="lac-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="lac-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="lac-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="lac-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="354" rx="14" fill="url(#lac-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">LINES CARRIED AS A DOCUMENT CHARGE OR ALLOWANCE</text>
  <line x1="220" y1="58" x2="980" y2="58" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="80" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Rules on the lines</text>
  <text x="240" y="95" fill="#94a3b8" fontSize="8.8" fontFamily="system-ui, sans-serif">a line that matches leaves the invoice lines and is added up per reason code and VAT rate; the first rule that matches wins</text>
  <rect x="240" y="108" width="720" height="92" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="128" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">1</text>
  <text x="252" y="148" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">↑</text>
  <text x="262" y="148" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">↓</text>
  <text x="282" y="128" fill="#94a3b8" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">when</text>
  <rect x="312" y="116" width="100" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="322" y="130.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">ItemType</text>
  <rect x="418" y="116" width="86" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="428" y="130.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">equals ▾</text>
  <rect x="510" y="116" width="56" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="520" y="130.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">FRT</text>
  <text x="574" y="131" fill="#64748b" fontSize="12" fontFamily="system-ui, sans-serif">×</text>
  <text x="282" y="156" fill="#4a9eff" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">and</text>
  <rect x="312" y="144" width="100" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="322" y="158.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">Amount</text>
  <rect x="418" y="144" width="86" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="428" y="158.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">&gt; 0 ▾</text>
  <text x="574" y="159" fill="#64748b" fontSize="12" fontFamily="system-ui, sans-serif">×</text>
  <text x="312" y="186" fill="#4a9eff" fontSize="9" fontFamily="system-ui, sans-serif">+ condition</text>
  <text x="630" y="128" fill="#94a3b8" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">then</text>
  <rect x="666" y="115" width="126" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="667" y="116" width="53" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="693.5" y="129.5" fill="#4a9eff" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Charge</text>
  <line x1="721" y1="120" x2="721" y2="132" stroke="#334155" strokeWidth="1"/>
  <text x="756.5" y="129.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Allowance</text>
  <rect x="666" y="144" width="240" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="676" y="158.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">FC – Freight service ▾</text>
  <text x="946" y="130" fill="#f87171" fontSize="10" fontFamily="system-ui, sans-serif">🗑</text>
  <rect x="240" y="208" width="720" height="94" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="228" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">2</text>
  <text x="252" y="248" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">↑</text>
  <text x="262" y="248" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">↓</text>
  <text x="282" y="228" fill="#94a3b8" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">when</text>
  <rect x="312" y="216" width="100" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="322" y="230.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">LineType</text>
  <rect x="418" y="216" width="86" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="428" y="230.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">equals ▾</text>
  <rect x="510" y="216" width="56" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="520" y="230.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">DISC</text>
  <text x="574" y="231" fill="#64748b" fontSize="12" fontFamily="system-ui, sans-serif">×</text>
  <text x="312" y="258" fill="#4a9eff" fontSize="9" fontFamily="system-ui, sans-serif">+ condition</text>
  <text x="630" y="228" fill="#94a3b8" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">then</text>
  <rect x="666" y="215" width="126" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="693.5" y="229.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Charge</text>
  <rect x="722" y="216" width="69" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="756.5" y="229.5" fill="#4a9eff" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Allowance</text>
  <rect x="666" y="244" width="240" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="676" y="258.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Reason code from a field of the line… ▾</text>
  <rect x="666" y="272" width="120" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="676" y="286.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">ReasonCode</text>
  <text x="946" y="230" fill="#f87171" fontSize="10" fontFamily="system-ui, sans-serif">🗑</text>
  <rect x="240" y="310" width="720" height="30" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="329" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">—</text>
  <text x="282" y="329" fill="#94a3b8" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">otherwise</text>
  <text x="630" y="329" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">the line stays an invoice line</text>
  <text x="240" y="362" fill="#4a9eff" fontSize="9.5" fontFamily="system-ui, sans-serif">+ rule</text>
  <rect x="20" y="108" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="123" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Conditions on the line</text>
  <text x="30" y="136" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">field, operator, value</text>
  <line x1="200" y1="125.0" x2="312" y2="119" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lac-arrow)"/>
  <rect x="20" y="228" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="243" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Move up / Move down</text>
  <text x="30" y="256" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the first rule that matches wins</text>
  <line x1="200" y1="245.0" x2="254" y2="244" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lac-arrow)"/>
  <rect x="20" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">and / or</text>
  <text x="30" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a click switches them</text>
  <line x1="200" y1="167.0" x2="282" y2="152" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lac-arrow)"/>
  <rect x="20" y="312" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="327" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">otherwise</text>
  <text x="30" y="340" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">no rule matches</text>
  <line x1="200" y1="329.0" x2="280" y2="325" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lac-arrow)"/>
  <rect x="1000" y="108" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="123" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Charge or allowance</text>
  <text x="1010" y="136" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">document level, BG-21 / BG-20</text>
  <line x1="1000" y1="125.0" x2="780" y2="119" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lac-arrow)"/>
  <rect x="1000" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Reason code</text>
  <text x="1010" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">from the list, a field, or default</text>
  <line x1="1000" y1="177.0" x2="906" y2="155" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lac-arrow)"/>
  <rect x="1000" y="262" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="277" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Field of the line</text>
  <text x="1010" y="290" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the code is read from it</text>
  <line x1="1000" y1="279.0" x2="786" y2="278" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lac-arrow)"/>
</svg>

### Rules

Each rule is one numbered row, read like the [Invoice type](./invoice-type.md#rules) rules:

| Part | Description |
|---|---|
| **when** / **and** / **or** | The conditions: a **Field of the line** — the name of an element of the source line, found in the line or below it —, an operator and, when the operator takes one, a value. The operators are `> 0`, `< 0`, `≥ 0`, `≤ 0`, *equals*, *differs from*, *is not empty*, *is empty*, *contains*, *does not contain*. **+ condition** adds one; a click on **and** / **or** switches between all conditions and any condition. |
| **then** — kind | **Charge** or **Allowance**. |
| **then** — reason code | A code of the list (charge reasons UNTDID 7161, allowance reasons UNTDID 5189), **Reason code from a field of the line…** followed by the name of that field, or, left empty, **The default reason code** — the default code of the block above. |

Rules are read from top to bottom and the first match wins: **Move up** / **Move down** reorder them, **+ rule** adds one, **Remove the rule** deletes one. The last row, **otherwise**, reads *the line stays an invoice line*; with no rule, every source line stays an invoice line.

### What the invoice receives

- The matching lines leave the invoice lines.
- Their amounts are added up per kind, reason code, VAT category and VAT rate — the line's rate, or the document's when the line has none. Each group gives one document-level charge or allowance, with the absolute amount; a group that adds up to zero gives nothing.
- A code read from a field goes through the **Source code → code** table of its block, like any source code; the reason text follows the rules of [How the code and the text are chosen](#how-the-code-and-the-text-are-chosen).
- The totals follow: sum of the lines (BT-106), allowances (BT-107), charges (BT-108) and the totals computed from them.
- The source file and the readable PDF are unchanged.
- When every line of an invoice matches — an invoice made only of freight, for instance — its lines stay invoice lines and no document charge or allowance is made: a UBL invoice needs at least one line. An invoice that also has other lines is handled as above.

The rules set in the shared defaults apply to every document; a document can override them with the rest of the section.

---

## Tips & best practices

- **Map the source codes rather than the texts.** A source system usually carries its own discount or fee codes: one mapping line per code gives a valid UNTDID code and, through the list, a readable reason.
- **Set a default code for each direction in use.** Without a code or a text, an allowance or charge fails the EN 16931 rules on reasons.
- **Keep the default text consistent with the default code.** The text is used with that code only; for any other code the label of the list applies.
- **Carry freight and fee lines with a rule** rather than altering the source: the source and the PDF keep the line, the UBL carries a document charge with the right reason code.
- **A per-document override is rarely necessary.** Reserve it for a document whose source uses its own codes.
