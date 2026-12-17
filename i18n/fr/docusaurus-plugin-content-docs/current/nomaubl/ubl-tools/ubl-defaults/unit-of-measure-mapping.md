---
title: Mappage des unités de mesure
description: "Valeurs UBL par défaut — section Unités. Code d'unité par défaut (BT-130) et mapping source → code UN/ECE Recommendation 20."
keywords: [NomaUBL, UBL, defaults, BT-129, BT-130, unité, unité de mesure, UN/ECE, Recommendation 20, C62, KGM, MTR, LTR, HUR, mapping]
---

# Mappage des unités de mesure

La section **Unités** configure le `BT-130` — l'UBL **InvoicedQuantity/@unitCode** — au moyen d'une valeur par défaut et d'une table de correspondance source → UBL. Chaque ligne associe un code d'unité amont (quelle que soit la valeur émise par la source — `EA`, `PCS`, `KG`, `H`…) à son équivalent UN/ECE Recommendation 20.

Le mécanisme de surcharge est décrit dans la [Vue d'ensemble](./overview.md). **Unité par défaut** se règle dans les valeurs partagées seulement : sur un document, elle est affichée en lecture seule — *réglé dans les valeurs partagées seulement : un document ne peut pas le changer*. La table suit la surcharge de la section.

---

## Unité par défaut

| Champ | Description |
|---|---|
| **Unité par défaut** | Code d'unité écrit *quand la source n'en donne pas*. Choisi dans la liste *unit-codes* de **Paramètres → Données de référence**. Repli standard : `C62` (un — utilisé quand la source ne porte pas d'information d'unité). |

---

## Correspondance source → UBL

**Code source → code** — *les codes de la source traduits en codes UBL ; un code absent de la liste est gardé tel quel* — place chaque code source connu en regard du code UN/ECE qui le traduit. **+ correspondance** ajoute une ligne, la corbeille (**Retirer**) en supprime une.

| Colonne | Description |
|---|---|
| **Code externe** | Texte libre — code tel qu'il apparaît dans le XML amont (par ex. `EA`, `PCS`, `KG`, `H`, `M`). |
| **Unité** | Code UN/ECE Recommendation 20 (choisi dans la liste *unit-codes*). |

### Codes UN/ECE Recommendation 20 courants

| Code | Unité |
|---|---|
| `C62` | Un (pièce, unité) |
| `EA` | Each |
| `H87` | Pièce |
| `HUR` | Heure |
| `KGM` | Kilogramme |
| `MTR` | Mètre |
| `LTR` | Litre |
| `MTQ` | Mètre cube |
| `KMT` | Kilomètre |
| `MIN` | Minute |
| `DAY` | Jour |
| `MON` | Mois |

Ajouter les codes effectivement produits par le système amont — il n'y a aucun intérêt à recenser tous les codes UN/ECE possibles.

### Résolution de la correspondance

```
code unité source du XML
    │
    ├─ présent dans la table ? ──► code UBL de la ligne
    ├─ absent de la table ?    ──► repris tel quel
    └─ vide ou absent ?        ──► unité par défaut
```

---

## Conseils & bonnes pratiques

- **Mapper les codes effectivement émis par la source.** Une facture B2B utilise typiquement entre 5 et 10 codes d'unités (pièce, heure, kg, mètre, litre, jour, mois). Ajouter plus de lignes que la source n'en produit ne nuit pas, mais reste inutile.
- **`C62` est le seul repli sûr pour « pas d'unité ».** Quand la source omet l'unité, la Plateforme Agréée destinataire attend tout de même une valeur. `C62` (un) est le repli standard, sans contraindre le consommateur aval.
- **Les factures de services privilégient `HUR` / `DAY` / `MON` à `EA`.** Le code d'unité porte une information sémantique exploitée par les systèmes aval pour le rapprochement avec le bon de commande — préférer l'unité qui reflète réellement la facturation.
- **Ne surcharger un modèle que quand le dictionnaire d'unités diffère.** Un modèle purement marchandises et un modèle purement services peuvent légitimement porter des tables différentes ; une facture ponctuelle doit réutiliser les valeurs partagées.
