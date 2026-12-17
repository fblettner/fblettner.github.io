---
title: Unit of Measure Mapping
description: "UBL Defaults — Units section. Default unit code (BT-130) and source → UN/ECE Recommendation 20 unit code mapping."
keywords: [NomaUBL, UBL, defaults, BT-129, BT-130, unit, unit of measure, UN/ECE, Recommendation 20, C62, KGM, MTR, LTR, HUR, mapping]
---

# Unit of Measure Mapping

The **Units** section configures `BT-130` — the UBL **InvoicedQuantity/@unitCode** — using a default plus a source-to-UBL code mapping. Each row maps an upstream unit code (whatever the source emits — `EA`, `PCS`, `KG`, `H`…) to its UN/ECE Recommendation 20 equivalent.

The override mechanism is described in the [Overview](./overview.md). **Default unit** is set in the shared defaults only: on a document it is shown read-only — *set in the shared defaults only: a document cannot change it*. The mapping follows the section's override.

---

## Default unit code

| Field | Description |
|---|---|
| **Default unit** | Unit code written *when the source gives none*. Picked from the *unit-codes* list of **Settings → Reference data**. Standard fallback: `C62` (one — used when the source carries no unit information). |

---

## Source → UBL mapping

**Source code → code** — *the source's codes turned into UBL codes; a code not listed is kept as it is* — lists each known source code beside the UN/ECE code it is translated to. **+ mapping** adds a row, the bin (**Remove**) deletes one.

| Column | Description |
|---|---|
| **External code** | Free-form text — the code that appears in the upstream XML (e.g. `EA`, `PCS`, `KG`, `H`, `M`). |
| **Unit** | UN/ECE Recommendation 20 code (picked from the *unit-codes* list). |

### Common UN/ECE Recommendation 20 codes

| Code | Unit |
|---|---|
| `C62` | One (each, piece) |
| `EA` | Each |
| `H87` | Piece |
| `HUR` | Hour |
| `KGM` | Kilogram |
| `MTR` | Metre |
| `LTR` | Litre |
| `MTQ` | Cubic metre |
| `KMT` | Kilometre |
| `MIN` | Minute |
| `DAY` | Day |
| `MON` | Month |

Add the codes the upstream system actually produces — there is no benefit to listing every possible UN/ECE value.

### How the mapping resolves

```
source XML unit code
    │
    ├─ listed in the mapping? ──► UBL code of the row
    ├─ not listed?            ──► kept as it is
    └─ empty or absent?       ──► Default unit
```

---

## Tips & best practices

- **Map the unit codes actually emitted by the source.** A B2B invoice typically uses 5 to 10 unit codes (each, piece, hour, kg, m, l, day, month). Adding more rows than the source produces does no harm but is unnecessary.
- **`C62` is the only safe default for "no unit".** When the source omits a unit, the receiving Plateforme Agréée still expects a value. `C62` (one) is the canonical fallback that does not constrain the downstream consumer.
- **Service-only invoices favour `HUR` / `DAY` / `MON` over `EA`.** The unit code carries semantic information that downstream systems use for purchase-order matching — pick the unit that reflects what is actually billed.
- **Override per template only when the unit dictionary differs.** A goods-only template and a service-only template may legitimately ship different mappings; an ad-hoc invoice should reuse the defaults.
