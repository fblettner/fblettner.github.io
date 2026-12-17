---
title: Document Type (BAR Routing)
description: "UBL Defaults — Document type section. BAR routing classification (B2B / B2G / B2BINT / B2C / OUTOFSCOPE / ARCHIVEONLY / DOCUMENT) used to dispatch the document inside the Plateforme Agréée."
keywords: [NomaUBL, UBL, defaults, BAR, routing, B2B, B2G, B2BINT, B2C, OUTOFSCOPE, ARCHIVEONLY, DOCUMENT, mapping]
---

# Document Type (BAR Routing)

The **Document type** section configures the **BAR routing** classification — a NomaUBL-internal flag that tells the Plateforme Agréée which downstream pipeline the document belongs to. The value derives from a fixed enumeration, each value shown with its meaning in the dropdowns (*B2B – between companies*, *B2G – to the public sector (Chorus Pro)*…):

| Value | Meaning |
|---|---|
| `B2B` | Standard business-to-business invoice. Routed through the e-invoicing flow. |
| `B2G` | Business-to-government invoice (public buyer, Chorus Pro pipeline). |
| `B2BINT` | International B2B — partner is outside France / EU. |
| `B2C` | Business-to-consumer. Routed through the e-reporting flow only — no PA delivery. |
| `OUTOFSCOPE` | Document outside the e-invoicing reform scope (e.g. internal billing). |
| `ARCHIVEONLY` | Stored in the archive, not transmitted. |
| `DOCUMENT` | Generic document (non-invoice) routed for reference. |

The override mechanism is described in the [Overview](./overview.md). The default and the mapping follow the section's override.

---

## Default document type

| Field | Description |
|---|---|
| **Default document type** | BAR value used when the source gives none — *B2G sends to the public sector (Chorus Pro) instead of the platform*. Picked from the fixed enumeration above. The vast majority of installations default to `B2B`. |

On a document that overrides the section, the shared value is said beside the field.

---

## Source → BAR mapping

**Source code → code** — *the source's codes turned into UBL codes; a code not listed is kept as it is* — lists each known source classification beside the BAR value it resolves to. **+ mapping** adds a row, the bin (**Remove**) deletes one.

| Column | Description |
|---|---|
| **External code** | Free-form text — the code that appears in the upstream XML (e.g. a JDE customer category, a SAP partner role, a custom routing flag). |
| **Document type** | One of the seven fixed values above. |

The mapping is the only mechanism for splitting a B2B / B2G / B2C stream emitted by the same template — there is no conditional rule editor on this section.

### How the mapping resolves

```
source XML routing code
    │
    ├─ listed in the mapping? ──► BAR value of the row
    ├─ not listed?            ──► kept as it is
    └─ empty or absent?       ──► Default document type
```

---

## Tips & best practices

- **BAR and the [Cadre de facturation](./business-process-type.md) (BT-23) are orthogonal — keep them in sync without conflating them.** BAR carries the *channel* (B2B / B2G / B2C); BT-23 carries the *invoice nature* (goods / services / mixed) and lifecycle stage. A `B2G` document still needs a Cadre code (`B1` / `S1` / `M1`, or `S3` for subcontracting); a `B1` Cadre still needs a BAR (typically `B2B`).
- **`B2C` does not transmit to the PA.** It is registered in the e-reporting flow only. Use it for invoices to private individuals — never for B2B partners not yet subject to the reform.
- **Use `ARCHIVEONLY` for legitimate carve-outs only.** Archiving without transmitting bypasses the regulatory channel. Reserve it for internal documents, test runs or one-off corrections.
- **A spool that mixes B2B and B2C** can resolve via this mapping when the source XML carries a clear classifier. If it does not, the [Document types](../../configuration/system/document-types.md) settings are the right place to override per document type.
