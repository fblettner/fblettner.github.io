---
title: Invoice Type
description: "UBL Defaults — Invoice type section. Default UBL invoice type code (BT-3) and rule-based selection driven by source XML conditions."
keywords: [NomaUBL, UBL, defaults, BT-3, invoice type, type code, 380, 381, 384, 389, rules, AND, OR, conditions]
---

# Invoice Type

The **Invoice type** section configures `BT-3` — the UBL **InvoiceTypeCode** — using a default plus an ordered list of conditional rules. The first rule that matches gives the type; when none matches, the source's value applies when it has one, else the default.

The override mechanism is described in the [Overview](./overview.md).

---

## Default invoice type

| Field | Description |
|---|---|
| **Default type code** | The invoice type code used when no rule matches and the source gives none. Picked from the active codes of the *invoice-types* list of **Settings → Reference data** (see [Reference lists](../../configuration/reference-lists.md)). The most common B2B default is `380` (commercial invoice). |

### UNTDID 1001 codes used by the French e-invoicing reform

| Code | Meaning |
|---|---|
| **380** | Commercial invoice. |
| **381** | Credit note. |
| **384** | Corrected invoice. |
| **386** | Prepayment invoice (deposit / acompte). |
| **389** | Self-billed invoice (*auto-facture*). |
| **261** | Self-billed credit note. |
| **262** | Consolidated credit note (*remise globale*). |
| **393** | Factored invoice. |
| **396** | Factored credit note. |
| **471** | Self-billed corrected invoice. |
| **472** | Factored corrected invoice. |
| **473** | Self-billed factored corrected invoice. |
| **500** | Self-billed prepayment invoice. |
| **501** | Self-billed factored invoice. |
| **502** | Self-billed factored credit note. |
| **503** | Credit note for prepayment invoice. |

---

## Rule-based selection \{#rules\}

Below the default, **Rules** — *the first rule that matches gives the type; none: the source's value, else the default* — is a decision table evaluated against the source data, typically the `TAG_*` variables already mapped in the [XSL editor](../xsl-editor.md).

Each rule is one numbered row:

| Part | Description |
|---|---|
| **when** … | The first condition: a **field** (a `TAG_*` variable name, e.g. `TAG_TOTAL_HT`), an **operator** and, for *equals*, *differs from*, *contains* and *does not contain*, a **value**. **+ condition** adds a condition, **×** removes one. |
| **and** / **or** | Shown before every further condition; a click switches the rule between *all conditions* (**and**) and *any condition* (**or**). |
| **then** | The result — an invoice type code, among the active codes of the *invoice-types* list. |
| Arrows, bin | **Move up** / **Move down** change the rule's place; **Remove the rule** deletes it. **+ rule** adds one at the end. |

The last row, **otherwise**, says what applies when no rule matches — *the source's value when it has one, else the default type*; with no rule at all it reads *no rule: always*.

### Operators

The operators are shown in the interface language — the codes in brackets are what the stylesheet stores.

| Operator | Meaning | Value used? |
|---|---|---|
| `> 0` (`gt0`) | Numeric: greater than zero | no |
| `< 0` (`lt0`) | Numeric: less than zero | no |
| `≥ 0` (`ge0`) | Numeric: greater than or equal to zero | no |
| `≤ 0` (`le0`) | Numeric: less than or equal to zero | no |
| **equals** (`eq`) | String / numeric equality | yes |
| **differs from** (`ne`) | String / numeric inequality | yes |
| **is not empty** (`not-empty`) | Field is present and non-empty | no |
| **is empty** (`empty`) | Field is missing or empty | no |
| **contains** (`contains`) | Field contains the value | yes |
| **does not contain** (`not-contains`) | Field does not contain the value | yes |

### Evaluation order

Rules are evaluated **top to bottom** and the first rule that matches wins. Order therefore matters — put the most specific cases first; the new order is saved with the rest of the section. A rule without a result, or with a condition without a field, is listed as a problem and nothing is saved until it is corrected.

When the document's XSL maps the type code of the source (`TAG_INVOICE_TYPE_CODE`) and the source carries one, that code is written as it is.

---

## Tips & best practices

- **Common pattern: split invoices and credit notes by total sign.** A single rule `TAG_TOTAL_HT < 0 → 381` paired with default `380` is enough for most B2B billing — negative totals become credit notes.
- **Use *equals* against the source-system document type when available.** If the source XML carries `TAG_DOCUMENT_TYPE` = `RI` for invoices and `RM` for credit notes, two *equals* rules give an unambiguous mapping that does not rely on numeric heuristics.
- **Rules read source values, not UBL output.** The `TAG_*` variables refer to the variables defined in the active XSLT (see the [XSL editor](../xsl-editor.md)). Use names that exist there; names that do not are silently treated as empty.
- **Add codes to the reference list, not here.** If `380` / `381` / `384` / `389` are not enough (e.g. a customised type code), add the code to the *invoice-types* list of **Settings → Reference data** — the default and the rules' result offer it automatically.
