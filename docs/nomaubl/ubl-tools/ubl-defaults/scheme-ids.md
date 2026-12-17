---
title: Scheme IDs
description: "UBL Defaults — Scheme IDs section. ISO 6523 / UNTDID 1153 / EAS scheme identifiers attached to SIREN, SIRET, GLN, electronic endpoint and delivery location."
keywords: [NomaUBL, UBL, defaults, scheme ID, schemeID, SIREN, SIRET, GLN, endpoint, EAS, ISO 6523, BT-29, BT-30, BT-34, BT-49, BT-71, 0002, 0009, 0088, 0225]
---

# Scheme IDs

Every party identifier in a UBL document carries a `schemeID` attribute that names the **registry** the value belongs to (ISO 6523 organisation identifiers, EAS electronic-address scheme, etc.). The **Scheme IDs** section — *the schemes of the identifiers; BT-49, the buyer's address* — pins which scheme code NomaUBL writes for each kind of identifier.

The override mechanism is described in the [Overview](./overview.md).

---

## Scheme IDs

| Field | UBL | Typical value | Registry |
|---|---|---|---|
| **BT-29 / BT-30 SIREN scheme** | BT-29 / BT-30 | `0002` | French SIREN registry (INSEE). |
| **BT-29 SIRET scheme** | BT-29 | `0009` | French SIRET registry (INSEE). |
| **BT-29 GLN scheme** | BT-29 | `0088` | GS1 Global Location Number. |
| **BT-34 Seller endpoint scheme** | BT-34 | `0225` | EAS — electronic address scheme used by the French PPF. |
| **BT-71 Delivery location scheme** | BT-71 | (varies) | Identifier scheme of the delivery location. |

Each field is a dropdown of the *scheme-ids* list of **Settings → Reference data** (see [Reference lists](../../configuration/reference-lists.md)), each code shown with its label. Pick the value that matches the registry the underlying identifier belongs to. The list also carries `9940` (Monaco VAT number), used as the scheme of a company's electronic address on the [Suppliers](./suppliers-companies.md#electronic-address) section.

---

## BT-49 — the buyer's electronic address \{#buyer-endpoint\}

The **buyer** electronic address (BT-49) is set independently of the seller's (BT-34) and can differ by transaction type. These settings are made in the shared defaults: on a document, they are shown read-only — *set in the shared defaults only: a document cannot change it*.

| Field | Description |
|---|---|
| **BT-49 Default scheme** | *The scheme of the buyer's address when no transaction type below says otherwise* — `0225` by default. |
| **No electronic address** | The box **Write the buyer's SIREN** — see [Buyer without an electronic address](#buyer-siren). |
| **By transaction type** | One line per transaction type (**+ transaction type** adds one): **Type** (B2B, B2G, B2C, B2BINT), **Scheme**, **Source tag** — the tag of the source giving the address, among `TAG_BUYER_CONTACT_EMAIL`, `TAG_CUSTOMER_ENDPOINT`, `TAG_CUSTOMER_SIRET`, `TAG_CUSTOMER_SIREN`, `TAG_BUYER_VAT`, `TAG_BUYER_REF` — and **Constant when empty**, the value written when that tag is empty. |

This lets B2C and international invoices — which have no SIRET-based electronic address — carry an email address (scheme **EM**) instead, while domestic B2B / B2G invoices keep their usual endpoint routing. Types not listed keep the default scheme and the current endpoint value. The *scheme-ids* list carries an **Email (EM)** entry for this.

### Buyer without an electronic address \{#buyer-siren\}

The box **Write the buyer's SIREN**, ticked by default, decides what happens when no address is found for the buyer — none in the source and none from the lines above:

| Box | BT-49 written |
|---|---|
| **Ticked** *(default)* | The buyer's SIREN, under the buyer's scheme. |
| **Unticked** | Nothing: the invoice is produced without a buyer electronic address and stops at validation, the address being mandatory. |

---

## Tips & best practices

- **Use `0225` for the BT-49 endpoint in France.** The Plateforme Agréée recognises `0225` as the EAS code for the French e-invoicing endpoint registry. Other values are rejected by the addressing check (REJ_ADR).
- **`0002` (SIREN) and `0009` (SIRET) are not interchangeable.** They reference different registries (entity vs establishment). Pick the one that matches the identifier length and source — never carry a 14-digit SIRET under `0002`.
- **Override per template only when a customer requires a deviating scheme.** The defaults file is correct for almost every deployment; document overrides are reserved for genuine exceptions (e.g. a single template emitting GLN-keyed identifiers).
- **Untick the SIREN fallback only when every buyer must carry a real address.** An invoice without one is then held at validation instead of being sent with the SIREN.
- **Add missing scheme codes to the reference list, not here.** If a target value does not appear in a dropdown, add it to the *scheme-ids* list of **Settings → Reference data** — that change reaches every dropdown of this section.
