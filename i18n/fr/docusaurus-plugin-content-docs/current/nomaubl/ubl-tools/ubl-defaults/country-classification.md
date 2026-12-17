---
title: Pays & classification
description: "Valeurs par défaut UBL — section Ligne d'article. Format côté source du pays d'origine en ligne (BT-159) et repli sur le code de classification, le listID du schéma et sa version (BT-158)."
keywords: [NomaUBL, UBL, valeurs par défaut, BT-158, BT-159, pays d'origine, classification produit, schéma, listID, ISO 3166, par ligne]
---

# Pays & classification

La section **Ligne d'article** paramètre le **pays d'origine** en ligne (`BT-159`) et la **classification produit** (`BT-158`). Elle indique au moteur comment le XML source exprime le pays d'une ligne, et elle porte les valeurs de repli pour la classification (code, listID du schéma, version) quand le chemin par ligne renvoie vide.

Le mécanisme de surcharge est décrit dans la [Vue d'ensemble](./overview.md). Les champs de la section suivent une seule surcharge.

---

## Pays d'origine (BT-159)

| Champ | Description |
|---|---|
| **BT-159 Ce que donne la source** | *Le pays d'origine des lignes, tel que la source l'écrit* — **Code (ISO 3166-1)** (la source porte déjà `FR`, `DE`, …), **Nom en français** (`France`, `Allemagne`, …) ou **Nom en anglais** (`France`, `Germany`, …). La valeur est recherchée dans la [liste de référence des pays](../../configuration/reference-lists.md) et écrite dans la facture UBL sous forme de code ISO 3166-1 alpha-2. |
| **BT-159 Pays par défaut** | Le pays écrit quand celui d'une ligne est vide ou introuvable dans la liste ; *— Aucun —* n'écrit aucun pays. |

Comme la résolution s'appuie sur la liste partagée, aucune table de correspondance parallèle n'est à maintenir ici — un libellé erroné se corrige une fois dans la liste des pays, et chaque déploiement en profite.

Le chemin source par ligne se règle dans l'[Éditeur XSL](../xsl-editor.md), section *Invoice Lines*, en même temps que le chemin du code de classification.

---

## Replis de classification (BT-158)

Trois valeurs de repli prennent le relais quand le chemin de classification d'une ligne renvoie vide. Elles garantissent un groupe de classification bien formé même sur les lignes où la source ne porte pas ces informations.

| Champ | Description |
|---|---|
| **BT-158 Code par défaut** | Le code de classification produit écrit *quand une ligne n'a pas de classification*. Texte libre — doit appartenir à la liste identifiée en dessous. |
| **BT-158-1 Liste (listID)** | L'identifiant du schéma de classification (par ex. `STI`, `CPV`, `UNSPSC`, `HS`…). Apparaît en `listID="…"` sur l'élément UBL. |
| **BT-158-2 Version de la liste** | La version du schéma, quand la plateforme l'exige. Apparaît entre crochets après le listID partout où la classification est affichée (détail de la facture, PDF). |

Quand le chemin par ligne renvoie une valeur, le code propre à la ligne l'emporte et le repli ne s'applique pas.

---

## Résolution

```
ligne du XML source
    │
    ├─ Le chemin pays renvoie ? ─► lecture selon Ce que donne la source ─► ISO 3166 depuis la liste des pays
    │
    └─ Chemin pays vide ou introuvable ? ─► BT-159 Pays par défaut (aucun si vide)

ligne du XML source
    │
    ├─ Le chemin classification renvoie ? ─► code de la ligne avec son listID + version
    │
    └─ Le chemin classification vide ?    ─► Code par défaut + Liste (listID) + Version de la liste définis ici
```

Les deux résolutions ont lieu à chaque production de facture : un libellé pays corrigé ou un listID retouché s'applique dès la facture suivante, sans nouveau mapping ni nouvel enregistrement du modèle.

---

## Conseils et bonnes pratiques

- **Choisir une fois le format qui correspond au spool source.** Toutes les lignes le lisent de la même façon ; un changement de format par ligne relève d'une surcharge par document, pas d'ici.
- **Alimenter d'abord la liste de référence des pays.** Un libellé mal orthographié y provoque le même défaut de correspondance sur chaque ligne — corriger la liste règle tout en un seul point.
- **Le repli de classification est une sécurité, pas une classification par défaut de la facture.** Si la plupart des lignes portent le code, laisser vide ici — un mauvais repli se retrouve sur toutes les lignes sans classification.
- **La *BT-158-2 Version de la liste* est facultative.** Vide pour les schémas qui ne se versionnent pas (`HS`, `CN`) ; renseignée pour `UNSPSC` quand la plateforme destinataire fixe une version.
