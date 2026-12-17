---
title: French Legal Notes
description: "UBL Defaults — Notes section. Document-level legal notes (BT-22) carrying mandatory French wording — payment delay, recovery fee, general terms — with note-type prefix."
keywords: [NomaUBL, UBL, defaults, BT-22, notes, French, mention légale, payment delay, recovery fee, general terms, note types, prefix]
---

# French Legal Notes

The **Notes** section manages the document-level legal notes (`BT-22`) that NomaUBL adds to every generated UBL document. Each note is composed of a **type prefix** (UNTDID 4451 / a NomaUBL extension code) followed by free-form text. The Plateforme Agréée and downstream consumers use the prefix to dispatch the note to the right field of their own systems.

The override mechanism is described in the [Overview](./overview.md). The whole list of notes follows one override.

---

## Notes editor

Each note is one line with two fields:

| Field | Description |
|---|---|
| Type | Note type code picked from the *note-types* list (*— pick a type —* until one is chosen) — populates the `BT-22` prefix (e.g. `#PMD#` for payment delay, `#PMT#` for payment terms, `#REG#` for the general regulatory note, `#ABL#` for billing reference, `#AAI#` for additional invoice information). |
| Text | Free-form note body. May span several lines. The full UBL note is rendered as `#TYPE#<text>`. |

The bin (**Remove**) deletes the note; **+ note** appends an empty one. A note without a type is reported as a problem and nothing is saved until it is corrected.

### Standard note types (note-types reference list)

| Prefix | Common use |
|---|---|
| `REG` | Generic regulatory mention (e.g. *« TVA non applicable, art. 293 B du CGI »* for the franchise exemption). |
| `ABL` | Billing reference / period reference. |
| `AAI` | Additional invoice information. |
| `PMD` | Payment delay / penalty mention. |
| `PMT` | Payment terms description. |
| `AAB` | Additional billing reference. |
| `TXD` | Tax notice (additional VAT-related disclosures). |

The full prefix list lives in the *note-types* list of **Settings → Reference data** (see [Reference lists](../../configuration/reference-lists.md)). Add a new entry there to offer new prefixes in the dropdown.

---

## Notes per company \{#per-company\}

A selector above the notes picks whose notes are shown:

- **All companies (the general notes)** — used by every company without its own set.
- One entry per [supplier company](./suppliers-companies.md), *code – name*; a company that has its own set is followed by *· own notes*.

With a company selected, the section says *This company uses these notes instead of the general ones.* or *This company uses the general notes, shown below.* (then greyed out and read-only).

| Button | Effect |
|---|---|
| **Set notes for this company** | Copies the general notes into a set of the company's own, to edit. |
| **Back to the general notes** | Deletes the company's set; the company uses the general notes again. |

A company's set **replaces** the general notes as a whole for its invoices; every other company keeps the general notes. The same selector works in a document's override (**Override for this file** first): a document can then hold its own general notes and its own sets per company.

Other environments get the notes per company after `nomaubl.sh upgrade <env>`; a document stylesheet that has not been upgraded keeps the general notes.

---

## Mandatory French notes (typical setup)

| Type | Required text | When |
|---|---|---|
| `PMD` | *Tout retard de paiement entraînera des pénalités calculées au taux légal en vigueur, conformément à l'article L. 441-10 du Code de commerce.* | Every B2B French invoice. |
| `PMD` | *Indemnité forfaitaire pour frais de recouvrement de 40 € (article D. 441-5 du Code de commerce).* | Every B2B French invoice. |
| `REG` | *TVA non applicable, art. 293 B du CGI* | Micro-entrepreneur invoices below the franchise threshold (paired with VAT category `E` and `VATEX-FR-FRANCHISE`). |
| `PMT` | Cash-discount (escompte) wording when applicable. | Invoices offering an early-payment discount. |

These notes are **statutory** under the French Commercial and Tax codes — they must appear on the printed and electronic invoice. NomaUBL emits them verbatim into the BT-22 field.

---

## Tips & best practices

- **Treat the defaults as the regulatory baseline.** The two `PMD` notes (payment penalty + recovery fee) are statutory for every B2B French invoice. Configure them once in the defaults file; document overrides should only deviate when the wording differs (e.g. a customer contractual clause).
- **Keep the wording verbatim.** The Code de commerce wording is referenced in audit and litigation. Paraphrasing it weakens the legal value of the invoice. Copy from the official text.
- **`REG` is the right type for the franchise exemption mention.** Pair it with a VAT setup (category `E`, VATEX `VATEX-FR-FRANCHISE`) on the [VAT](./vat-categories.md) section. Without the textual mention, BR-FR rules reject the invoice.
- **Override per template only when the wording legitimately differs.** A template that emits invoices to a foreign-buyer subsidiary may need an English translation; a template that emits domestic invoices should use the defaults.
- **The reference list governs the dropdown.** Custom prefixes are added to the *note-types* list of **Settings → Reference data**; the dropdown offers them the next time the page is opened.
