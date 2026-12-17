---
title: UBL Header Defaults
description: "UBL Defaults — Header section. UBL version, customization ID (BT-24), default country (BT-40 / BT-55) and per-template date input format."
keywords: [NomaUBL, UBL, defaults, header, BT-24, BT-40, BT-55, BT-54, BT-79, CountrySubentity, region, customizationID, ublVersion, country, date format, EN 16931, extended-ctc-fr]
---

# UBL Header Defaults

The **Header** section configures the document-level identifiers carried at the top of every generated UBL document. See the [Overview](./overview.md) for how the override mechanism applies.

---

## Header fields

| Field | UBL | Description |
|---|---|---|
| **UBL version** | `cbc:UBLVersionID` | UBL specification version applied. Standard value: `2.1`. |
| **BT-24 Customization ID** | BT-24 | *The specification the invoices follow*, picked by its name, its URN after it: *EN 16931 — European base* (`urn:cen.eu:en16931:2017`), *EXTENDED-CTC-FR* (`urn:cen.eu:en16931:2017#conformant#urn.cpro.gouv.fr:1p0:extended-ctc-fr`), *Factur-X Basic*, *Factur-X Extended*, *Peppol BIS Billing 3*… — the *customization-ids* reference list. For French e-invoicing: *EXTENDED-CTC-FR*. Left empty, an invoice with an extended billing context (B3 to B8, S3 to S8, M3 to M8) carries the EXTENDED-CTC-FR identifier; an identifier set here always wins. |
| **BT-40 / BT-55 Default country** | BT-40 / BT-55 | Country code applied to seller (`BT-40`) and buyer (`BT-55`) postal addresses when the source data does not provide one. Picked from the *countries* reference list. |

These three fields are subject to the override mechanism in document mode — the shared value is said beside each one.

:::info[An identifier that is not the official one]
A customization ID set to `…urn.cpro.gouv.fr:CTC-CIUS-EXTENDED-FR:1.0` or `…urn:fnfe-mpe.fr:…` is not rejected by validation, but is not the official value: pick *EXTENDED-CTC-FR* in the list and save. The list offers only the values a specification defines, plus one still used by a stylesheet of the installation.
:::

---

## Buyer & delivery region (`cbc:CountrySubentity`)

The country **subdivision** — the buyer region (BT-54) and the deliver-to region (BT-79) — is not a default set on this section. The framework emits `cbc:CountrySubentity` on the buyer and delivery addresses **when the document XSL maps the `TAG_CUSTOMER_REGION` and `TAG_DELIVERY_REGION` variables** from the source data. Map them in the document's UBL XSL (see [XSL Editor](../xsl-editor.md)); leave them unset and no `cbc:CountrySubentity` is written — the region is omitted rather than guessed.

---

## Date format

A separate **Date format** sub-section sits below the header fields, with its **Input date format** — *how the dates of the source are written*. It controls how NomaUBL interprets dates coming from the source XML (BT-2 issue date, BT-9 due date, line period dates, etc.) before normalising them to ISO 8601 (`yyyy-MM-dd`) for the UBL output.

| Format | Example | Notes |
|---|---|---|
| `dd/MM/yyyy` | `31/12/2024` | French / European common format. |
| `dd/MM/yy` | `31/12/24` | Short year. |
| `MM/dd/yyyy` | `12/31/2024` | US format. |
| `dd-MM-yyyy` | `31-12-2024` | European with hyphens. |
| `yyyy-MM-dd` | `2024-12-31` | ISO 8601 — **no conversion**, the source value is passed through as-is. |
| `yyyyMMdd` | `20241231` | Compact, common in JDE BIP outputs. |

Pick the format that matches the source XML. If sources mix formats, use *Document Types → runtime args* to override per document type rather than juggling at this level.

---

## Tips & best practices

- **The customization ID drives Schematron selection.** Switching it from *EN 16931 — European base* to *EXTENDED-CTC-FR* (and back) selects a different rule set in [Validate only](../validate.md). Keep it aligned with what the receiving Plateforme Agréée expects.
- **The default country fills only what the source omits.** When the source XML carries a country code, the source value wins regardless of this default.
- **The date format is per file.** Set it once on the defaults file to match the upstream system's date convention.
- **Use `yyyy-MM-dd` when the source already emits ISO dates.** Selecting it skips the conversion step entirely and is the most robust choice.
