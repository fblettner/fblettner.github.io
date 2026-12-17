---
title: Catégories de TVA
description: "Valeurs UBL par défaut — section TVA. Catégorie TVA par défaut, taux zéro, mapping source → catégorie UBL (BT-118 / BT-151) et mappings catégorie et code source → code d'exonération VATEX (BT-121)."
keywords: [NomaUBL, UBL, defaults, BT-118, BT-121, BT-151, TVA, S, Z, E, K, G, AE, O, VATEX, exonération, catégorie]
---

# Catégories de TVA

La section **TVA** configure la classification TVA portée sur chaque ligne et sur les sous-totaux TVA au niveau document — `BT-118` (catégorie TVA de ligne) / `BT-151` (catégorie TVA de l'article facturé) et `BT-121` (code motif d'exonération). Elle réunit les catégories appliquées quand aucun code source ne correspond, les tables code source → catégorie et → taux, et les deux tables de codes d'exonération.

Le mécanisme de surcharge est décrit dans la [Vue d'ensemble](./overview.md). Toutes les parties de cette section — table des taux comprise — suivent une seule surcharge : **Surcharger pour ce fichier** reporte toute la section dans le fichier du document, **Retirer la surcharge** supprime tout le bloc.

---

## Catégories quand aucun code ne correspond

| Champ | Description |
|---|---|
| **Catégorie quand le taux est supérieur à 0** | Catégorie de TVA UBL écrite sur une ligne dont le taux est positif, *quand aucun code source ci-dessous ne correspond* — `S` (taux normal) par défaut. Choisie dans la liste *vat-categories* (`S` taux normal, `Z` taux zéro, `E` exonéré, `K` intracommunautaire, `G` export, `AE` autoliquidation, `O` hors champ de la TVA). |
| **Catégorie quand le taux est 0** | Catégorie de TVA UBL écrite sur une ligne à taux nul, *quand aucun code source ci-dessous ne correspond* — `E` par défaut. Permet de distinguer une ligne réellement à taux zéro (`Z`) d'une ligne exonérée (`E`) quand le XML source ne donne que le pourcentage. |

---

## Code source → catégorie

**Code source → catégorie** — *les codes exacts d'abord, puis ceux qui finissent par \* (un préfixe)* — fait correspondre les codes de catégorie TVA de la source aux catégories UBL de la liste *vat-categories*. **+ correspondance** ajoute une ligne (catégorie `S` au départ), la corbeille (**Retirer**) en supprime une.

| Colonne | Description |
|---|---|
| **Code externe** | Texte libre — code tel qu'il apparaît dans le XML amont (par ex. une catégorie JDE, un code taxe SAP, une valeur alphanumérique propre). |
| **Catégorie** | Valeur UBL choisie dans la liste *vat-categories* (`S`, `Z`, `E`, `K`, `G`, `AE`, `O`). |

### Résolution de la catégorie

```
code TVA source du XML
    │
    ├─ présent dans la table ? ──► catégorie UBL de la ligne
    │
    └─ absent de la table ?    ──► taux positif → Catégorie quand le taux est supérieur à 0
                                   taux nul     → Catégorie quand le taux est 0
```

Un code source terminé par `*` couvre tous les codes qui commencent ainsi — `FRND_*` couvre `FRND_1`, `FRND_3`… Les codes exacts passent d'abord, quel que soit l'ordre des lignes.

---

## Taux de TVA par code source \{#vat-rate-by-source\}

**Code source → taux (BT-152)** — *un code qui finit par \* est un préfixe* — attribue un taux à une ligne à partir du code dont sa catégorie TVA est tirée (`TAG_LINE_VAT_CATEGORY` dans le mapping) : une zone fiscale, un type de taxe ou un code composé dans le mapping. Elle sert les sources dont le spool n'imprime pas de taux, ou un taux auquel il ne faut pas se fier.

| Colonne | Description |
|---|---|
| **Code externe** | Le code source. Un code terminé par `*` couvre tous les codes qui commencent ainsi ; les codes exacts passent d'abord. |
| **Taux** | Le taux en pourcentage, par exemple `5.5` (une virgule saisie devient un point). Une valeur non numérique est signalée comme problème. |

Deux choix, au-dessus de la table, décident du taux retenu quand la ligne en porte déjà un :

| Choix | Effet |
|---|---|
| **Le taux de la source l'emporte ; la table complète les vides** *(par défaut)* | Le taux lu dans la source l'emporte ; la table ne renseigne que les lignes qui n'en ont pas. |
| **Une entrée de la table l'emporte** | Une ligne de la table qui correspond remplace le taux imprimé par la source. |

Le taux trouvé s'applique à la ligne (BT-152) et aux lignes de ventilation de TVA construites à partir des lignes. Rien ne change dans les factures produites tant que la table est vide. Un document peut remplacer la table comme le reste de la section TVA.

Exemple : `FRND_3 → 5.5`, `FRND_* → 20` — le code `FRND_3` donne 5,5 %, tout autre code `FRND_…` donne 20 %.

---

## Catégorie → code d'exonération (BT-121)

**Catégorie → code d'exonération (BT-121)** couvre le code motif d'exonération de TVA (`VATEX-EU-79-C`, `VATEX-EU-IC`, `VATEX-FR-FRANCHISE`, etc.). Chaque ligne associe une catégorie UBL (la première colonne est ici la catégorie TVA, et non un code libre) au code `VATEX-*` qui explicite l'exonération dans le document UBL.

| Colonne | Description |
|---|---|
| **Catégorie** | Catégorie UBL qui demande un code VATEX (typiquement `E`, `K`, `G`, `AE`, `O` — `S` et `Z` ne sont pas proposées, les catégories taux normal et taux zéro ne portant jamais de motif d'exonération). |
| **VATEX** | Code d'exonération issu de la liste *vatex-codes*. |

Quand NomaUBL émet une catégorie qui demande un motif d'exonération, le code `VATEX-*` correspondant est recherché dans cette table. Sans ligne pour une catégorie non standard, la Plateforme Agréée destinataire rejette en général le document sur une règle Schematron.

Aucun motif d'exonération n'est émis sur les catégories taxée (`S`) et à taux zéro (`Z`), quoi que porte la source.

### Code source → code d'exonération \{#vatex-by-source\}

**Code source → code d'exonération** — *les codes d'exonération de la source traduits en codes VATEX* — convertit un code d'exonération lu dans la source — variables de code d'exonération du récapitulatif de TVA (`TAG_VAT_EXEMPTION_CODE`) ou de la ligne (`TAG_LINE_VAT_EXEMPTION_CODE`) dans l'[Éditeur XSL](../xsl-editor.md#variable-mapping) — en code `VATEX-*`.

| Colonne | Description |
|---|---|
| **Code externe** | Le code d'exonération tel que l'écrit le système source. |
| **VATEX** | Le code issu de la liste *vatex-codes*. |

Un code source absent de la table est repris tel quel. Un code lu dans la source l'emporte sur celui de la table par catégorie ci-dessus. La table est enregistrée avec le reste de la section TVA, dans les valeurs partagées comme dans une surcharge de document.

---

## Conseils & bonnes pratiques

- **Couvrir au moins une fois chaque catégorie non standard.** `S` (standard) et `Z` (taux zéro) sont dispensées de l'exigence VATEX. Toutes les autres catégories (`E`, `K`, `G`, `AE`, `O`) doivent disposer d'une ligne VATEX, sous peine d'un rejet par les règles Schematron BR-FR / BR-CO.
- **`AE` est la catégorie correcte pour la facturation en autoliquidation.** À associer à `VATEX-EU-AE` dans **Catégorie → code d'exonération (BT-121)**. Le montant de taxe et le taux de TVA de la ligne doivent être nuls ; l'acheteur déclare la TVA.
- **`K` (intracommunautaire) couvre le B2B transfrontalier au sein de l'UE.** À associer à `VATEX-EU-IC`. Les identifiants à la TVA du vendeur (BT-31) et de l'acheteur (BT-48) doivent tous deux figurer dans le document UBL.
- **`VATEX-FR-FRANCHISE` cible la franchise micro-entrepreneur (article 293 B CGI).** À utiliser sur la catégorie `E` (exonérée) pour les factures sous le seuil de franchise ; la mention « TVA non applicable, art. 293 B du CGI » doit également figurer dans la section [Mentions](./french-legal-notes.md).
- **Ne compter sur les catégories par taux que si la source ne distingue pas les cas.** Quand le XML amont émet le bon code de catégorie, le faire correspondre dans **Code source → catégorie** — les deux catégories par taux sont un repli, pas le mécanisme principal.
- **Ajouter les codes dans les listes de référence, pas ici.** Les codes cibles manquants s'ajoutent aux listes *vat-categories* ou *vatex-codes* de **Paramètres → Données de référence** ; les listes déroulantes les proposent à la prochaine ouverture de la page.
