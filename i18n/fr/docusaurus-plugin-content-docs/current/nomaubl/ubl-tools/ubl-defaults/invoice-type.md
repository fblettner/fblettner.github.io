---
title: Type de facture
description: "Valeurs UBL par défaut — section Type de facture. Code de type de facture UBL par défaut (BT-3) et sélection par règles s'appuyant sur le XML source."
keywords: [NomaUBL, UBL, defaults, BT-3, type de facture, code type, 380, 381, 384, 389, règles, AND, OR, conditions]
---

# Type de facture

La section **Type de facture** configure le `BT-3` — l'UBL **InvoiceTypeCode** — au moyen d'une valeur par défaut et d'une liste ordonnée de règles conditionnelles. La première règle vérifiée donne le type ; si aucune ne l'est, la valeur de la source s'applique quand elle en a une, sinon la valeur par défaut.

Le mécanisme de surcharge est décrit dans la [Vue d'ensemble](./overview.md).

---

## Type de facture par défaut

| Champ | Description |
|---|---|
| **Code de type par défaut** | Code de type de facture utilisé quand aucune règle n'est vérifiée et que la source n'en donne pas. Choisi parmi les codes actifs de la liste *invoice-types* de **Paramètres → Données de référence** (voir [Listes de référence](../../configuration/reference-lists.md)). Valeur B2B la plus courante : `380` (facture commerciale). |

### Codes UNTDID 1001 utilisés par la réforme française

| Code | Libellé |
|---|---|
| **380** | Facture commerciale. |
| **381** | Avoir. |
| **384** | Facture rectificative. |
| **386** | Facture d'acompte. |
| **389** | Facture auto-facturée. |
| **261** | Avoir auto-facturé. |
| **262** | Avoir pour Remise Globale. |
| **393** | Facture affacturée. |
| **396** | Avoir affacturé. |
| **471** | Facture rectificative auto-facturée. |
| **472** | Facture rectificative affacturée. |
| **473** | Facture rectificative auto-facturée affacturée. |
| **500** | Facture d'acompte auto-facturée. |
| **501** | Facture auto-facturée affacturée. |
| **502** | Avoir auto-facturé affacturé. |
| **503** | Avoir de facture d'acompte. |

---

## Sélection par règles \{#rules\}

Sous la valeur par défaut, **Règles** — *la première règle vérifiée donne le type ; aucune : la valeur de la source, sinon la valeur par défaut* — est une table de décision évaluée sur les données source, en général les variables `TAG_*` déjà mappées dans l'[Éditeur XSL](../xsl-editor.md).

Chaque règle occupe une ligne numérotée :

| Élément | Description |
|---|---|
| **si** … | La première condition : un **champ** (nom de variable `TAG_*`, par ex. `TAG_TOTAL_HT`), un **opérateur** et, pour *égal à*, *différent de*, *contient* et *ne contient pas*, une **valeur**. **+ condition** ajoute une condition, **×** la retire. |
| **et** / **ou** | Affiché devant chaque condition suivante ; un clic fait basculer la règle entre *toutes les conditions* (**et**) et *l'une des conditions* (**ou**). |
| **alors** | Le résultat — un code de type de facture, parmi les codes actifs de la liste *invoice-types*. |
| Flèches, corbeille | **Monter** / **Descendre** déplacent la règle ; **Retirer la règle** la supprime. **+ règle** en ajoute une à la fin. |

La dernière ligne, **sinon**, indique ce qui s'applique quand aucune règle n'est vérifiée — *la valeur de la source quand elle en a une, sinon le type par défaut* ; sans aucune règle, elle affiche *aucune règle : toujours*.

### Opérateurs

Les opérateurs s'affichent dans la langue de l'interface ; les codes entre parenthèses sont ceux qu'enregistre la feuille de style.

| Opérateur | Signification | Valeur requise |
|---|---|---|
| `> 0` (`gt0`) | Numérique : strictement positif | non |
| `< 0` (`lt0`) | Numérique : strictement négatif | non |
| `≥ 0` (`ge0`) | Numérique : positif ou nul | non |
| `≤ 0` (`le0`) | Numérique : négatif ou nul | non |
| **égal à** (`eq`) | Égalité texte / numérique | oui |
| **différent de** (`ne`) | Inégalité texte / numérique | oui |
| **n'est pas vide** (`not-empty`) | Champ présent et non vide | non |
| **est vide** (`empty`) | Champ absent ou vide | non |
| **contient** (`contains`) | Le champ contient la valeur | oui |
| **ne contient pas** (`not-contains`) | Le champ ne contient pas la valeur | oui |

### Ordre d'évaluation

Les règles sont évaluées **de haut en bas** et la première règle vérifiée l'emporte. L'ordre compte donc : placer les cas les plus spécifiques en premier ; le nouvel ordre est enregistré avec le reste de la section. Une règle sans résultat, ou dont une condition n'a pas de champ, est signalée comme problème et rien n'est enregistré avant sa correction.

Quand le XSL du document mappe le code de type de la source (`TAG_INVOICE_TYPE_CODE`) et que la source en porte un, ce code est écrit tel quel.

---

## Conseils & bonnes pratiques

- **Schéma courant : séparer factures et avoirs par signe du total.** Une règle `TAG_TOTAL_HT < 0 → 381` couplée à un défaut `380` suffit pour la plupart des facturations B2B — les totaux négatifs deviennent des avoirs.
- **Privilégier *égal à* sur le type de document de la source quand il est disponible.** Si le XML source porte `TAG_DOCUMENT_TYPE` = `RI` pour les factures et `RM` pour les avoirs, deux règles *égal à* produisent un mapping sans ambiguïté qui ne s'appuie sur aucune heuristique numérique.
- **Les règles évaluent les valeurs source, pas la sortie UBL.** Les variables `TAG_*` font référence à celles définies dans le XSLT actif (voir l'[Éditeur XSL](../xsl-editor.md)). Utiliser des noms qui y existent ; les noms inexistants sont traités silencieusement comme vides.
- **Ajouter les codes dans la liste de référence, pas ici.** Si `380` / `381` / `384` / `389` ne suffisent pas (par ex. un code de type personnalisé), ajouter le code à la liste *invoice-types* de **Paramètres → Données de référence** — la valeur par défaut et le résultat des règles le proposent aussitôt.
