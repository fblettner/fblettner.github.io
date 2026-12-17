---
title: Currency Code Mapping
description: "UBL Defaults — Currency section. Default currency (BT-5) and source → ISO 4217 currency code mapping."
keywords: [NomaUBL, UBL, defaults, BT-5, currency, ISO 4217, EUR, USD, GBP, CHF, mapping, DocumentCurrencyCode]
---

# Currency Code Mapping

The **Currency** section configures `BT-5` — the UBL **DocumentCurrencyCode** — using a default plus a source-to-UBL code mapping. Each row maps an upstream currency code to its ISO 4217 equivalent.

The override mechanism is described in the [Overview](./overview.md). **Default currency** is set in the shared defaults only: on a document it is shown read-only — *set in the shared defaults only: a document cannot change it*. The mapping follows the section's override.

---

## Default currency

| Field | Description |
|---|---|
| **Default currency** | Currency code written *when the source gives none*. Picked from the *currency-codes* list of **Settings → Reference data** (ISO 4217). Standard French default: `EUR`. |

---

## Source → UBL mapping

**Source code → code** — *the source's codes turned into UBL codes; a code not listed is kept as it is* — lists each known source code beside the ISO 4217 code it is translated to. **+ mapping** adds a row, the bin (**Remove**) deletes one.

| Column | Description |
|---|---|
| **External code** | Free-form text — the code that appears in the upstream XML (e.g. `EU` from a JDE BIP report, `EURO`, `€`). |
| **Currency** | ISO 4217 three-letter code (picked from the *currency-codes* list). |

### How the mapping resolves

```
source XML currency code
    │
    ├─ listed in the mapping? ──► ISO 4217 code of the row
    ├─ not listed?            ──► kept as it is
    └─ empty or absent?       ──► Default currency
```

---

## Tips & best practices

- **Only multi-currency installations need entries here.** A single-currency deployment can leave the mapping empty and rely on the default — every line resolves to that value.
- **Most upstream systems already emit ISO 4217.** The mapping is most useful for legacy systems where currency is encoded as a 2-letter or system-specific code (`EU` instead of `EUR`, `US` instead of `USD`, etc.).
- **The default currency should match the seller's billing currency.** A French seller defaults to `EUR`; switching the default for a single foreign-currency invoice is rarely the right pattern — prefer to ensure the source XML carries the explicit currency.
- **Add codes to the reference list, not here.** Missing target codes go into the *currency-codes* list of **Settings → Reference data**; the dropdown offers them the next time the page is opened.
