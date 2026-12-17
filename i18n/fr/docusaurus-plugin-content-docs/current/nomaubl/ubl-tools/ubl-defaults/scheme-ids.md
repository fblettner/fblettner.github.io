---
title: Identifiants de schéma
description: "Valeurs UBL par défaut — section Schémas d'identifiants. Identifiants de schéma ISO 6523 / UNTDID 1153 / EAS rattachés au SIREN, SIRET, GLN, à l'adresse électronique et au lieu de livraison."
keywords: [NomaUBL, UBL, defaults, schéma, schemeID, SIREN, SIRET, GLN, endpoint, EAS, ISO 6523, BT-29, BT-30, BT-34, BT-49, BT-71, 0002, 0009, 0088, 0225]
---

# Identifiants de schéma

Tout identifiant de partie dans un document UBL porte un attribut `schemeID` qui nomme le **référentiel** auquel la valeur appartient (identifiants d'organisation ISO 6523, schéma d'adresse électronique EAS, etc.). La section **Schémas d'identifiants** — *les schémas des identifiants ; BT-49, l'adresse de l'acheteur* — fixe le code de schéma écrit par NomaUBL pour chaque type d'identifiant.

Le mécanisme de surcharge est décrit dans la [Vue d'ensemble](./overview.md).

---

## Schémas des identifiants

| Champ | UBL | Valeur typique | Référentiel |
|---|---|---|---|
| **BT-29 / BT-30 Schéma du SIREN** | BT-29 / BT-30 | `0002` | Référentiel SIREN (INSEE). |
| **BT-29 Schéma du SIRET** | BT-29 | `0009` | Référentiel SIRET (INSEE). |
| **BT-29 Schéma du GLN** | BT-29 | `0088` | Global Location Number GS1. |
| **BT-34 Schéma de l'adresse du vendeur** | BT-34 | `0225` | EAS — schéma d'adresse électronique utilisé par le PPF. |
| **BT-71 Schéma du lieu de livraison** | BT-71 | (variable) | Référentiel du lieu de livraison. |

Chaque champ est une liste déroulante alimentée par la liste *scheme-ids* de **Paramètres → Données de référence** (voir [Listes de référence](../../configuration/reference-lists.md)) ; chaque code y figure avec son libellé. Choisir la valeur du référentiel auquel l'identifiant appartient. La liste comporte aussi `9940` (numéro de TVA monégasque), utilisé comme schéma de l'adresse électronique d'une société dans la section [Fournisseurs](./suppliers-companies.md#electronic-address).

---

## BT-49 — l'adresse électronique de l'acheteur \{#buyer-endpoint\}

L'adresse électronique de l'**acheteur** (BT-49) se règle indépendamment de celle du vendeur (BT-34) et peut varier selon le type de transaction. Ces réglages se font dans les valeurs partagées : sur un document, ils sont affichés en lecture seule — *réglé dans les valeurs partagées seulement : un document ne peut pas le changer*.

| Champ | Description |
|---|---|
| **BT-49 Schéma par défaut** | *Le schéma de l'adresse de l'acheteur quand aucun type de transaction ci-dessous n'en dit autrement* — `0225` par défaut. |
| **Sans adresse électronique** | La case à cocher **Écrire le SIREN de l'acheteur** — voir [Acheteur sans adresse électronique](#buyer-siren). |
| **Par type de transaction** | Une ligne par type de transaction (**+ type de transaction** en ajoute une) : **Type** (B2B, B2G, B2C, B2BINT), **Schéma**, **Balise source** — la balise de la source qui donne l'adresse, parmi `TAG_BUYER_CONTACT_EMAIL`, `TAG_CUSTOMER_ENDPOINT`, `TAG_CUSTOMER_SIRET`, `TAG_CUSTOMER_SIREN`, `TAG_BUYER_VAT`, `TAG_BUYER_REF` — et **Constante si vide**, la valeur écrite quand cette balise est vide. |

Les factures B2C et internationales — qui n'ont pas d'adresse électronique fondée sur le SIRET — peuvent ainsi porter une adresse e-mail (schéma **EM**), tandis que les factures B2B / B2G nationales gardent leur adressage habituel. Les types absents de la grille conservent le schéma par défaut et la valeur d'adresse courante. La liste *scheme-ids* comporte une entrée **Email (EM)** à cet effet.

### Acheteur sans adresse électronique \{#buyer-siren\}

La case **Écrire le SIREN de l'acheteur**, cochée par défaut, règle le cas où aucune adresse n'est trouvée pour l'acheteur — ni dans la source, ni par les lignes ci-dessus :

| Case | BT-49 écrit |
|---|---|
| **Cochée** *(par défaut)* | Le SIREN de l'acheteur, sous le schéma de l'acheteur. |
| **Décochée** | Rien : la facture est produite sans adresse électronique de l'acheteur et s'arrête à la validation, l'adresse étant obligatoire. |

---

## Conseils & bonnes pratiques

- **Utiliser `0225` pour l'adresse BT-49 en France.** La Plateforme Agréée reconnaît `0225` comme code EAS de l'annuaire d'adresses électroniques français. Toute autre valeur est rejetée par le contrôle d'adressage (REJ_ADR).
- **`0002` (SIREN) et `0009` (SIRET) ne sont pas interchangeables.** Ils renvoient à des référentiels différents (entité juridique ou établissement). Choisir celui qui correspond à la longueur et à la source de l'identifiant — un SIRET de 14 chiffres ne s'écrit jamais sous `0002`.
- **Ne surcharger un modèle que pour un schéma réellement différent.** Les valeurs partagées conviennent à la quasi-totalité des déploiements ; les surcharges de document sont réservées aux vraies exceptions (par exemple un modèle qui émet des identifiants GLN).
- **Ne décocher le repli sur le SIREN que si chaque acheteur doit porter une véritable adresse.** Une facture sans adresse est alors bloquée à la validation au lieu de partir avec le SIREN.
- **Ajouter les codes manquants dans la liste de référence, pas ici.** Une valeur absente d'une liste déroulante s'ajoute à la liste *scheme-ids* de **Paramètres → Données de référence** ; l'ajout se répercute sur toutes les listes déroulantes de cette section.
