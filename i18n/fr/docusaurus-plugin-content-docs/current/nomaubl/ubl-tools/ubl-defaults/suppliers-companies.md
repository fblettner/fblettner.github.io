---
title: Sociétés fournisseurs
description: "Valeurs UBL par défaut — section Fournisseurs. Annuaire des sociétés vendeur (AccountingSupplierParty) utilisé comme valeurs par défaut quand le XML source les omet, indexé par code société."
keywords: [NomaUBL, UBL, defaults, supplier, fournisseur, vendeur, BT-27, BT-29, BT-30, BT-31, BT-33, SIREN, SIRET, GLN, NAF, TVA, adresse]
---

# Sociétés fournisseurs

La section **Fournisseurs** gère un annuaire de **sociétés vendeur (AccountingSupplierParty)** utilisé comme valeurs par défaut quand le XML source omet l'identification ou l'adresse côté vendeur. Chaque enregistrement est indexé par un code société interne porté par le XML source (typiquement un code société / KCO depuis JDE, un Bukrs depuis SAP, etc.).

Le mécanisme de surcharge est décrit dans la [Vue d'ensemble](./overview.md). La société par défaut et les sociétés suivent une seule surcharge ; **Surcharger pour ce fichier** initialise la liste du document avec les sociétés partagées.

---

## Société par défaut

| Champ | Description |
|---|---|
| **Société par défaut** | *La société utilisée quand la source n'en nomme aucune.* Choisie parmi les sociétés ci-dessous ; *— pas de valeur par défaut —* la laisse vide (le XML source doit alors porter tous les champs vendeur). La carte de la société par défaut porte l'étiquette *par défaut*. |

---

## Sociétés

Une carte par société, toutes repliées à l'ouverture de la section : l'en-tête de la carte affiche son numéro, son code et son nom, ses étiquettes et un résumé (*SIREN …*, le pays, *IBAN renseigné*) ; un clic la déplie. **Monter** / **Descendre** ordonnent les cartes, **Retirer la société** en supprime une, **+ société** ajoute une carte vide.

La **première** carte porte l'étiquette *repli* — *la première société donne toute valeur qu'une société de la source n'a pas : ordonnez-les*.

Chaque carte comporte quatre groupes.

### Identité \{#identifiers\}

| Champ | UBL | Description |
|---|---|---|
| **Code** | — | Code société interne (par ex. `00001`, la clé société du système source). Sert au rapprochement avec le XML source et dans **Société par défaut**. |
| **Nom** | BT-27 | Raison sociale. |
| **BT-29 SIREN** | BT-29 | Identifiant d'entreprise français à 9 chiffres. |
| **BT-29 SIRET** | BT-29 | Identifiant d'établissement français à 14 chiffres ; il commence par le SIREN. |
| **BT-31 N° de TVA** | BT-31 | Numéro de TVA intracommunautaire (par ex. `FR00000000000`). |
| **BT-29 GLN** | BT-29 | Global Location Number GS1 (13 chiffres). |
| **APE – NAF** | — | Code d'activité APE / NAF (`00.00X`). |
| **Capital (sans texte légal)** | BT-33 | Capital social, utilisé seulement quand **BT-33 Informations légales** est vide (voir ci-dessous). |
| **BT-33 Informations légales** | BT-33 | Texte légal complet du vendeur, repris tel quel dans la facture : forme juridique, capital, RCS, numéro d'immatriculation… (par ex. `SAS au capital de 50 000 EUR – RCS Paris 123 456 789`) ; vide : le capital et l'APE. |

### Informations légales (BT-33) \{#legal-information\}

Les informations juridiques complémentaires du vendeur (BT-33) sont retenues dans cet ordre :

1. le texte propre au document, mappé sur la variable *Seller additional legal information (full text)* (`TAG_SUPPLIER_LEGAL_FORM`) dans l'[Éditeur XSL](../xsl-editor.md#variable-mapping) ;
2. à défaut, les **BT-33 Informations légales** de la société ;
3. à défaut, quand un capital est renseigné (celui du document ou de la société) : `Capital <capital> Euros`, suivi de ` - APE <code>` si un code APE / NAF est renseigné ;
4. sinon, aucun BT-33 n'est écrit.

Les autres environnements appliquent ce fonctionnement après `nomaubl.sh upgrade <env>` (voir [Mise à niveau](../../installation/upgrade.md)).

### Adresse

| Champ | UBL | Description |
|---|---|---|
| **BT-35 Rue** | BT-35 | Adresse, ligne 1. |
| **BT-36 Rue (2)** | BT-36 | Adresse, ligne 2 (facultative). |
| **BT-38 Code postal** | BT-38 | Code postal. |
| **BT-37 Ville** | BT-37 | Localité. |
| **BT-40 Pays** | BT-40 | Code pays ISO 3166-1 alpha-2 (choisi dans la liste *countries*). |

### Adresse électronique \{#electronic-address\}

| Champ | UBL | Description |
|---|---|---|
| **BT-34 Adresse électronique** | BT-34 | Adresse électronique du vendeur ; vide : le SIREN. |
| **BT-34 Schéma** | BT-34 | Schéma de cette adresse, choisi dans la liste *scheme-ids*. *— le schéma général —* (par défaut) reprend le **BT-34 Schéma de l'adresse du vendeur** de la section [Schémas d'identifiants](./scheme-ids.md). |

Une société qui n'est pas adressée sous le schéma général porte son propre schéma : pour une société de Monaco, par exemple, le schéma `9940` (numéro de TVA monégasque), avec son numéro de TVA comme adresse électronique. Le champ est aussi proposé quand un document surcharge les sociétés, et s'applique dès l'enregistrement des valeurs UBL par défaut.

### Paiement de repli

*Utilisé quand la source n'a pas de valeur et que le moyen de paiement est 30, 42 ou 58.*

| Champ | UBL | Description |
|---|---|---|
| **BT-84 IBAN** | BT-84 | Compte de paiement crédité par l'acheteur. Sa clé est vérifiée avant l'enregistrement. |
| **BT-86 BIC** | BT-86 | Identifiant bancaire du compte de paiement. |
| **BT-85 Titulaire du compte** | BT-85 | Titulaire du compte ; vide : le nom de la société. |
| **BT-8 Date d'exigibilité de la TVA** | BT-8 | Code d'exigibilité de la TVA par défaut de la société, sous *TVA sur les débits* — *date de facture*, *date de livraison* ou *date d'encaissement* ; *— depuis la source seulement —* n'en fixe aucun. Utilisé quand le fichier source n'en porte pas ; le mappage source reste prioritaire. |

Les coordonnées bancaires sont des valeurs de **repli** : quand le fichier source ne porte aucune coordonnée bancaire et que le moyen de paiement est un **virement** (codes `30`, `42`, `58` — les seuls où l'IBAN est obligatoire), la facture reprend l'IBAN, le BIC et le titulaire de la société émettrice rapprochée. Les autres moyens de paiement et l'autofacturation ne sont pas concernés ; toute coordonnée bancaire fournie par la source reste prioritaire.

Les codes d'exigibilité et leurs libellés se trouvent dans la liste *vat-point-codes* (UNTDID 2005) de **Paramètres → Données de référence**. Le PDF lisible affiche l'exigibilité en clair — par ex. `Exigibilité TVA : Date de facture (débits)` — y compris quand la période de facturation ne porte pas de dates.

---

## Résolution d'une société vendeur

```
code société / KCO du XML source
    │
    ├─ correspond à une carte ?  ────► champs renseignés depuis la carte,
    │                                  les valeurs du XML source l'emportent
    │                                  sur les champs qu'il porte explicitement
    │
    └─ aucune correspondance ?    ────► champs renseignés depuis la
                                       société par défaut (ou vides
                                       si aucune n'est définie)

valeur absente de la société retenue ──► reprise de la première société
```

L'annuaire est uniquement une couche de **valeurs par défaut** : tout champ porté explicitement par le XML source l'emporte sur la valeur stockée ici.

---

## Conseils & bonnes pratiques

- **Une carte par entité juridique.** Même quand plusieurs codes société internes partagent un même SIREN, des cartes distinctes facilitent le suivi de l'établissement (SIRET) et de l'adresse rattachés à chaque code.
- **Le code pays alimente le repli pays.** Quand la source omet le pays d'une adresse postale, NomaUBL retombe sur le **BT-40 Pays** de cette carte plutôt que sur le défaut global de la section [En-tête](./ubl-header-defaults.md). Renseigner `FR` pour les vendeurs français ; ne pas laisser vide.
- **Privilégier le texte légal.** **BT-33 Informations légales** est repris tel quel : y placer la formulation complète (forme juridique, capital avec sa devise, RCS). Les champs Capital et APE ne servent que de repli.
- **Ne surcharger un modèle que s'il porte un vendeur différent.** Une filiale qui émet ses factures sous son propre SIREN est un cas légitime de surcharge ; une facture ponctuelle de l'entité principale, non.
- **Société par défaut désigne la société émettrice la plus fréquente.** Quand la majorité des factures provient d'une seule entité juridique, la choisir comme société par défaut — seuls les enregistrements exceptionnels demandent alors un code de correspondance dans le XML source.
