---
title: VAT Categories
description: "UBL Defaults — VAT section. Default VAT category, zero rate, source → UBL category mapping (BT-118 / BT-151) and category and source code → VATEX exemption-code mappings (BT-121)."
keywords: [NomaUBL, UBL, defaults, BT-118, BT-121, BT-151, VAT, TVA, S, Z, E, K, G, AE, O, VATEX, exemption, category]
---

# VAT Categories

The **VAT** section configures the VAT classification carried in every line and in the document-level VAT subtotals — `BT-118` (line VAT category) / `BT-151` (item VAT category) and `BT-121` (VAT exemption reason code). It holds the categories used when no source code matches, the source code → category and → rate tables, and the two exemption-code tables.

The override mechanism is described in the [Overview](./overview.md). All the parts of this section — the rate grid included — follow one override: **Override for this file** brings the whole section into the document file, **Remove the override** deletes the whole block.

---

## Categories when no code matches

| Field | Description |
|---|---|
| **Category when the rate is above 0** | UBL VAT category written on a line whose rate is above zero, *when no source code below matches* — `S` (standard) by default. Picked from the *vat-categories* list (`S` standard, `Z` zero-rated, `E` exempt, `K` intra-community, `G` export, `AE` reverse charge, `O` not subject to VAT). |
| **Category when the rate is 0** | UBL VAT category written on a line whose rate is zero, *when no source code below matches* — `E` by default. Useful to tell a genuinely zero-rated line (`Z`) from an exempt one (`E`) when the source XML only carries the percentage. |

---

## Source code → category

**Source code → category** — *exact codes first, then the ones ending in \* (a prefix)* — maps the source's VAT category codes to the UBL VAT categories of the *vat-categories* list. **+ mapping** adds a row (category `S` to start with), the bin (**Remove**) deletes one.

| Column | Description |
|---|---|
| **External code** | Free-form text — the code that appears in the upstream XML (e.g. a JDE category, a SAP tax code, a custom alphanumeric value). |
| **Category** | UBL value picked from the *vat-categories* list (`S`, `Z`, `E`, `K`, `G`, `AE`, `O`). |

### How the category resolves

```
source XML VAT code
    │
    ├─ listed in the table?  ──► UBL category of the row
    │
    └─ not listed?           ──► rate above 0 → Category when the rate is above 0
                                 rate 0       → Category when the rate is 0
```

A source code ending in `*` covers every code starting with it — `FRND_*` matches `FRND_1`, `FRND_3`… Exact codes are tried first, whatever the order of the rows.

---

## VAT rate by source code \{#vat-rate-by-source\}

**Source code → rate (BT-152)** — *a code ending in \* is a prefix* — gives a rate to a line from the code its VAT category is read from (`TAG_LINE_VAT_CATEGORY` in the mapping): a tax zone, a tax type, or a composite code built in the mapping. It serves sources whose spool prints no rate, or a rate that must not be trusted.

| Column | Description |
|---|---|
| **External code** | The source code. A code ending in `*` covers every code starting with it; exact codes are tried first. |
| **Rate** | The rate in percent, e.g. `5.5` (a comma typed is turned into a dot). A value that is not a number is reported as a problem. |

Two choices above the table decide which rate wins when the line carries one:

| Choice | Effect |
|---|---|
| **The source's rate wins; the map fills blanks** *(default)* | The rate read from the source wins; the table fills only the lines without one. |
| **A matching map entry wins** | A matching row replaces the rate printed by the source. |

The rate found applies to the line (BT-152) and to the VAT breakdown rows built from the lines. Nothing changes in the produced invoices until the table is filled. A document can override the table like the rest of the VAT section.

Example: `FRND_3 → 5.5`, `FRND_* → 20` — the code `FRND_3` gives 5.5 %, any other `FRND_…` code 20 %.

---

## Category → exemption code (BT-121)

**Category → exemption code (BT-121)** covers the VAT exemption reason code (`VATEX-EU-79-C`, `VATEX-EU-IC`, `VATEX-FR-FRANCHISE`, etc.). Each row associates a UBL category (the first column is the VAT category, not a free-form code) with the `VATEX-*` code that explains the exemption in the UBL output.

| Column | Description |
|---|---|
| **Category** | UBL category that requires a VATEX code (typically `E`, `K`, `G`, `AE`, `O` — `S` and `Z` are not offered because standard and zero-rated categories never carry an exemption reason). |
| **VATEX** | The exemption code from the *vatex-codes* list. |

When NomaUBL emits a category needing an exemption reason, it looks up the corresponding `VATEX-*` code in this table. Without a row for a non-standard category, the receiving Plateforme Agréée typically rejects the document with a Schematron rule failure.

An exemption reason is never emitted on the taxed (`S`) and zero-rated (`Z`) categories, whatever the source carries.

### Source code → exemption code \{#vatex-by-source\}

**Source code → exemption code** — *the source's exemption codes turned into VATEX codes* — converts an exemption code read from the source — the exemption code variables of the VAT breakdown (`TAG_VAT_EXEMPTION_CODE`) or of the line (`TAG_LINE_VAT_EXEMPTION_CODE`) in the [XSL editor](../xsl-editor.md#variable-mapping) — into a `VATEX-*` code.

| Column | Description |
|---|---|
| **External code** | The exemption code as the source system writes it. |
| **VATEX** | The code from the *vatex-codes* list. |

A source code absent from the table goes through unchanged. A code read from the source takes precedence over the code of the category table above. The table is saved with the rest of the VAT section, in the shared defaults as in a document override.

---

## Tips & best practices

- **Cover every non-standard category at least once.** `S` (standard) and `Z` (zero rate) are exempt from the VATEX requirement. Every other category (`E`, `K`, `G`, `AE`, `O`) must have a VATEX row, otherwise BR-FR / BR-CO Schematron rules reject the document.
- **`AE` is the right code for reverse-charge invoicing.** Pair it with `VATEX-EU-AE` in **Category → exemption code (BT-121)**. The line's tax amount and VAT rate must be zero; the buyer accounts for the VAT.
- **`K` (intra-community) is for cross-border B2B inside the EU.** Pair it with `VATEX-EU-IC`. The seller VAT identifier (BT-31) and buyer VAT identifier (BT-48) must both be present in the UBL output.
- **`VATEX-FR-FRANCHISE` is for the French micro-entrepreneur exemption (article 293B CGI).** Use it on the `E` (exempt) category for invoices below the franchise threshold; the standard mention "TVA non applicable, art. 293 B du CGI" should also appear in the [Notes](./french-legal-notes.md) section.
- **Rely on the rate-based categories only when the source cannot distinguish.** When the upstream XML reliably emits the right category code, map it in **Source code → category** — the two categories by rate are a fallback, not a primary mechanism.
- **Add codes to the reference lists, not here.** Missing target codes go into the *vat-categories* or *vatex-codes* lists of **Settings → Reference data**; the dropdowns offer them the next time the page is opened.
