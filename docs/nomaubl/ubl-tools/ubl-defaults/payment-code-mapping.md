---
title: Payment Code Mapping
description: "UBL Defaults — Payment section. Default payment means code (BT-81) and source → UBL code mapping based on UNCL 4461."
keywords: [NomaUBL, UBL, defaults, BT-81, payment, payment means, UNCL 4461, 30, 49, 58, mapping, SEPA, virement]
---

# Payment Code Mapping

The **Payment** section configures `BT-81` — the UBL **PaymentMeansCode** — using a default plus a source-to-UBL code mapping. Each row of the mapping reads `<source code> → <UBL code>` and is applied to the value extracted from the source XML.

The override mechanism is described in the [Overview](./overview.md). The default and the mapping follow the section's override: a document that does not override **Payment** uses both from `ubl-defaults.xsl`.

---

## Default payment code

| Field | Description |
|---|---|
| **Default payment code** | Payment means code written *when the source gives none*. Picked from the *payment-means* list (UNCL 4461) of **Settings → Reference data**. The most common B2B default is `30` (credit transfer) or `58` (SEPA credit transfer). |

On a document that overrides the section, the shared value is said beside the field.

### UNCL 4461 codes used by the French e-invoicing reform

| Code | Meaning |
|---|---|
| **10** | Cash. |
| **20** | Cheque. |
| **30** | Credit transfer. |
| **42** | Bank credit transfer (payment to bank account). |
| **48** | Payment by card. |
| **49** | Direct debit. |
| **57** | Standing agreement (*convention permanente*). |
| **58** | SEPA credit transfer. |
| **59** | SEPA direct debit. |
| **97** | Clearing between partners (*compensation entre partenaires*). |
| **ZZZ** | Mutually defined (any payment method agreed bilaterally with no UNCL code). |

`30` and `58` are interchangeable in many B2B flows — `30` is the generic credit transfer, `58` is the SEPA-specific variant. Pick whichever the receiving Plateforme Agréée expects; for French B2B, `30` is the safer generic default.

---

## Source → UBL mapping

**Source code → code** — *the source's codes turned into UBL codes; a code not listed is kept as it is* — lists each known source code beside the UBL code it is translated to.

| Column | Description |
|---|---|
| **External code** | Free-form text — the code that appears in the upstream XML (e.g. `VIR`, `PRE`, `CHQ`). |
| **Payment code** | UNCL 4461 code, picked from the *payment-means* list (`30`, `58`, `49`, `42`…). |

**+ mapping** adds a row, the bin (**Remove**) deletes one. The lookup is by source code: a code listed twice is reported as a problem (*the second line is never used*), and so is a row with only one of its two values; nothing is saved until they are corrected.

### How the mapping resolves

```
source XML payment code
    │
    ├─ listed in the mapping? ──► UBL code of the row
    ├─ not listed?            ──► kept as it is
    └─ empty or absent?       ──► Default payment code
```

---

## Tips & best practices

- **Cover the source's full payment-code dictionary.** Every value the upstream system can emit should have a mapping row — a code not listed goes through as it is and is rejected only on the receiving side.
- **`30` (credit transfer) is the safe French default.** It is universally accepted by the Plateforme Agréée and matches the most common B2B payment flow. Reserve `58` (SEPA) for templates where SEPA-specific routing is part of the agreement.
- **Add codes to the reference list, not here.** If a UBL code does not appear in the dropdown, add it to the *payment-means* list of **Settings → Reference data** — the dropdown offers it the next time the page is opened.
- **Override per template only when payment patterns differ.** A document type that always uses direct debit (e.g. recurring billing) is a legitimate use case for a per-template override; ad-hoc one-off payments are not.
