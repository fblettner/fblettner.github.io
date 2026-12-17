---
title: Mappage des codes devise
description: "Valeurs UBL par défaut — section Devise. Devise par défaut (BT-5) et mapping source → code devise ISO 4217."
keywords: [NomaUBL, UBL, defaults, BT-5, devise, ISO 4217, EUR, USD, GBP, CHF, mapping, DocumentCurrencyCode]
---

# Mappage des codes devise

La section **Devise** configure le `BT-5` — l'UBL **DocumentCurrencyCode** — au moyen d'une valeur par défaut et d'une table de correspondance source → UBL. Chaque ligne associe un code devise amont à son équivalent ISO 4217.

Le mécanisme de surcharge est décrit dans la [Vue d'ensemble](./overview.md). **Devise par défaut** se règle dans les valeurs partagées seulement : sur un document, elle est affichée en lecture seule — *réglé dans les valeurs partagées seulement : un document ne peut pas le changer*. La table suit la surcharge de la section.

---

## Devise par défaut

| Champ | Description |
|---|---|
| **Devise par défaut** | Code devise écrit *quand la source n'en donne pas*. Choisi dans la liste *currency-codes* de **Paramètres → Données de référence** (ISO 4217). Défaut français standard : `EUR`. |

---

## Correspondance source → UBL

**Code source → code** — *les codes de la source traduits en codes UBL ; un code absent de la liste est gardé tel quel* — place chaque code source connu en regard du code ISO 4217 qui le traduit. **+ correspondance** ajoute une ligne, la corbeille (**Retirer**) en supprime une.

| Colonne | Description |
|---|---|
| **Code externe** | Texte libre — code tel qu'il apparaît dans le XML amont (par ex. `EU` depuis une sortie BIP JDE, `EURO`, `€`). |
| **Devise** | Code ISO 4217 sur trois lettres (choisi dans la liste *currency-codes*). |

### Résolution de la correspondance

```
code devise source du XML
    │
    ├─ présent dans la table ? ──► code ISO 4217 de la ligne
    ├─ absent de la table ?    ──► repris tel quel
    └─ vide ou absent ?        ──► devise par défaut
```

---

## Conseils & bonnes pratiques

- **Seules les installations multi-devises ont besoin d'entrées ici.** Un déploiement mono-devise peut laisser la table vide et s'appuyer sur la valeur par défaut — chaque ligne se résout à cette valeur.
- **La plupart des systèmes amont émettent déjà de l'ISO 4217.** La table de correspondance est surtout utile pour les systèmes hérités où la devise est codée sur deux lettres ou via un code propre (`EU` au lieu de `EUR`, `US` au lieu de `USD`, etc.).
- **La devise par défaut doit correspondre à la devise de facturation du vendeur.** Un vendeur français a `EUR` par défaut ; changer la valeur par défaut pour une seule facture en devise étrangère est rarement le bon réflexe — il vaut mieux s'assurer que le XML source porte la devise explicite.
- **Ajouter les codes dans la liste de référence, pas ici.** Les codes cibles manquants s'ajoutent à la liste *currency-codes* de **Paramètres → Données de référence** ; la liste déroulante les propose à la prochaine ouverture de la page.
