---
title: Suppliers / Companies
description: "UBL Defaults — Suppliers section. Directory of seller (AccountingSupplierParty) records used as defaults when the source XML omits them, keyed by company code."
keywords: [NomaUBL, UBL, defaults, supplier, seller, BT-27, BT-29, BT-30, BT-31, BT-33, SIREN, SIRET, GLN, NAF, VAT, address]
---

# Suppliers / Companies

The **Suppliers** section manages a directory of **seller (AccountingSupplierParty)** records used as defaults when the source XML omits seller-side identification or address information. Each record is keyed by an internal company code that the source XML carries (typically a company / KCO identifier from JDE, a Bukrs from SAP, etc.).

The override mechanism is described in the [Overview](./overview.md). The default company and the companies follow one override; **Override for this file** starts the document's list from the shared companies.

---

## Default company

| Field | Description |
|---|---|
| **Default company** | *The company used when the source names none.* Picked among the companies below; *— no default —* leaves it empty (the source XML is then expected to carry every seller field). The default company's card is tagged *default*. |

---

## Companies

One card per company, all folded when the section opens: the card's header shows its number, code and name, its tags and a summary (*SIREN …*, the country, *IBAN set*); a click unfolds it. **Move up** / **Move down** order the cards, **Remove the company** deletes one, **+ company** adds an empty card.

The **first** card is tagged *fallback* — *the first company gives every value a company of the source does not have: order them*.

Each card holds four groups.

### Identity \{#identifiers\}

| Field | UBL | Description |
|---|---|---|
| **Code** | — | Internal company code (e.g. `00001`, the source-system's company key). Used to match against the source XML and in **Default company**. |
| **Name** | BT-27 | Legal company name. |
| **BT-29 SIREN** | BT-29 | 9-digit French entity identifier. |
| **BT-29 SIRET** | BT-29 | 14-digit French establishment identifier; it starts with the SIREN. |
| **BT-31 VAT number** | BT-31 | VAT identifier (e.g. `FR00000000000`). |
| **BT-29 GLN** | BT-29 | GS1 Global Location Number (13 digits). |
| **APE – NAF** | — | French APE / NAF activity code (`00.00X`). |
| **Capital (when no legal text)** | BT-33 | Share capital, used only when **BT-33 Legal information** is empty (see below). |
| **BT-33 Legal information** | BT-33 | Full legal text of the seller, written as is in the invoice: legal form, capital, RCS, registration number… (e.g. `SAS au capital de 50 000 EUR – RCS Paris 123 456 789`); blank: the capital and APE. |

### Legal information (BT-33) \{#legal-information\}

The seller's additional legal information (BT-33) is chosen in this order:

1. the document's own text, mapped to the *Seller additional legal information (full text)* variable (`TAG_SUPPLIER_LEGAL_FORM`) in the [XSL editor](../xsl-editor.md#variable-mapping);
2. otherwise the company's **BT-33 Legal information**;
3. otherwise, when a capital is set (the document's or the company's): `Capital <capital> Euros`, followed by ` - APE <code>` when an APE / NAF code is set;
4. otherwise no BT-33 is written.

Other environments get this behaviour after `nomaubl.sh upgrade <env>` (see [Upgrade](../../installation/upgrade.md)).

### Address

| Field | UBL | Description |
|---|---|---|
| **BT-35 Street** | BT-35 | Address line 1. |
| **BT-36 Street (2)** | BT-36 | Address line 2 (optional). |
| **BT-38 Postal code** | BT-38 | Postal code. |
| **BT-37 City** | BT-37 | City. |
| **BT-40 Country** | BT-40 | ISO 3166-1 alpha-2 country code (picked from the *countries* list). |

### Electronic address \{#electronic-address\}

| Field | UBL | Description |
|---|---|---|
| **BT-34 Electronic address** | BT-34 | The seller's electronic address; blank: the SIREN. |
| **BT-34 Scheme** | BT-34 | The scheme of that address, picked from the *scheme-ids* list. *— the general scheme —* (the default) keeps the **BT-34 Seller endpoint scheme** of the [Scheme IDs](./scheme-ids.md) section. |

A company that is not addressed under the general scheme carries its own: for a company in Monaco, for example, the scheme `9940` (Monaco VAT number) with its VAT number as electronic address. The field is also offered when a document overrides the companies, and applies once the UBL defaults are saved.

### Payment fallback

*Used when the source has no value and the payment means is 30, 42 or 58.*

| Field | UBL | Description |
|---|---|---|
| **BT-84 IBAN** | BT-84 | Payment account the buyer credits. Its check digits are verified before the save. |
| **BT-86 BIC** | BT-86 | Bank identifier of the payment account. |
| **BT-85 Account name** | BT-85 | Account holder name; blank: the company's name. |
| **BT-8 VAT point date** | BT-8 | Company default for the VAT point date code under *TVA sur les débits* — *invoice date*, *delivery date* or *paid to date*; *— from the source only —* sets none. Used whenever the source file carries no value; the source mapping keeps priority. |

The bank details are a **fallback**: when the source file carries no bank details and the payment means is a **credit transfer** (codes `30`, `42`, `58` — the only ones where the IBAN is mandatory), the invoice takes the IBAN, BIC and account name from the supplier company matched on the invoice. Other payment means and self-billed invoices are unaffected; any bank field the source provides takes precedence.

The VAT point codes and their labels live in the *vat-point-codes* list (UNTDID 2005) of **Settings → Reference data**. The readable PDF renders the VAT point in plain words — e.g. `Exigibilité TVA : Date de facture (débits)` — including when the invoice period carries no dates.

---

## How a supplier is resolved

```
source XML company / KCO code
    │
    ├─ matches a supplier card?  ────► fields filled from the card,
    │                                  source-XML values still win
    │                                  for fields the source provides
    │
    └─ no match?                  ────► fields filled from the
                                       Default company (or empty
                                       if no default is set)

a value the matched company lacks ────► taken from the first company
```

The directory is purely a **defaults** layer: any field the source XML carries explicitly takes precedence over the value stored here.

---

## Tips & best practices

- **Keep one card per legal entity.** Even when several internal company codes share a single SIREN, separate cards make it easier to track which establishment (SIRET) and which address each code maps to.
- **The country code drives the default country fallback.** When the source omits a postal address country, NomaUBL falls back to this card's **BT-40 Country** rather than to the global default in the [Header](./ubl-header-defaults.md) section. Set it to `FR` for French sellers; do not leave it blank.
- **Prefer the legal information text.** **BT-33 Legal information** is written verbatim: put the full wording there (legal form, capital with its currency, RCS). The capital and APE fields are only a fallback.
- **Override per template only when the template ships a different seller.** A subsidiary issuing invoices on its own SIREN is a legitimate override case; a one-off invoice for the main entity is not.
- **Default company is the right place to point at the most common seller.** When most invoices come from a single legal entity, set it as the default — only the exceptional records need a matching code in the source XML.
