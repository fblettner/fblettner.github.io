---
title: Country & Classification
description: "UBL Defaults — Item line section. Sets the source-side format for the line country of origin (BT-159) and the fallback classification code, scheme listID and version (BT-158)."
keywords: [NomaUBL, UBL, defaults, BT-158, BT-159, country of origin, commodity classification, scheme, listID, ISO 3166, per-line]
---

# Country & Classification

The **Item line** section configures the line-level **country of origin** (`BT-159`) and **commodity classification** (`BT-158`). It tells the framework how the source XML expresses the country of a line, and it holds the fallback classification metadata (code, scheme listID, version) used when the per-line path is empty.

The override mechanism is described in the [Overview](./overview.md). The section's fields follow one override.

---

## Country of origin (BT-159)

| Field | Description |
|---|---|
| **BT-159 What the source gives** | *The country of origin of the lines, as the source writes it* — **Code (ISO 3166-1)** (the source already carries `FR`, `DE`, …), **French name** (`France`, `Allemagne`, …) or **English name** (`France`, `Germany`, …). The value is resolved against the [countries reference list](../../configuration/reference-lists.md) and written as the ISO 3166-1 alpha-2 code in the UBL invoice. |
| **BT-159 Default country** | The country written when a line's country is empty or not found in the list; *— None —* writes no country. |

Because the resolution runs against the shared list, no parallel mapping table has to be maintained here — if a label is wrong, correct it once in the countries reference list and every deployment picks it up.

The per-line source path itself is mapped in the [XSL editor](../xsl-editor.md) *Invoice Lines* section, alongside the classification code path.

---

## Classification fallbacks (BT-158)

Three fallback fields kick in when a line's per-line classification path returns empty. They keep the classification group well-formed even on lines where the source doesn't carry the metadata.

| Field | Description |
|---|---|
| **BT-158 Default code** | The commodity classification code written *when a line has no classification*. Free text — must belong to the list identified below. |
| **BT-158-1 List (listID)** | The identifier of the classification scheme (e.g. `STI`, `CPV`, `UNSPSC`, `HS`…). Appears as `listID="…"` on the UBL element. |
| **BT-158-2 List version** | The version of the scheme, when the platform requires it. Appears in brackets after the listID wherever the classification is shown (invoice detail, PDF). |

When the per-line path resolves to a value, the line's own code takes precedence and the fallback stays out of the way.

---

## How resolution runs

```
source XML line
    │
    ├─ Country path resolves? ─► read as set in What the source gives ─► ISO 3166 from the countries list
    │
    └─ Country path empty or not found? ─► BT-159 Default country (none when blank)

source XML line
    │
    ├─ Classification path resolves? ─► emit line code with the line's listID + version
    │
    └─ Classification path empty?    ─► emit the Default code + List (listID) + List version defined here
```

Both resolutions happen each time an invoice is produced, so a corrected country label or a fixed listID takes effect on the very next invoice — no re-map, no template re-save.

---

## Tips & best practices

- **Pick the format that matches the source spool once.** Every line reads it the same way; a per-line format switch belongs in a per-document override, not here.
- **Populate the countries reference list first.** A misspelled label there gives the same missed match on every line — correcting the reference list is a single-point fix.
- **The classification fallback is a safety net, not a default classification for the invoice.** If most lines carry the code, keep it empty here — a wrong fallback pollutes every line that doesn't map.
- **The *BT-158-2 List version* field is optional.** Leave it empty for schemes that don't version (`HS`, `CN`); set it for `UNSPSC` when the receiving platform pins a version.
