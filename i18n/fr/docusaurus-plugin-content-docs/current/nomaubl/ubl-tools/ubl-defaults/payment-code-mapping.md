---
title: Mappage des codes paiement
description: "Valeurs UBL par défaut — section Paiement. Code de moyen de paiement par défaut (BT-81) et mapping source → UBL fondé sur UNCL 4461."
keywords: [NomaUBL, UBL, defaults, BT-81, paiement, moyen de paiement, UNCL 4461, 30, 49, 58, mapping, SEPA, virement]
---

# Mappage des codes paiement

La section **Paiement** configure le `BT-81` — l'UBL **PaymentMeansCode** — au moyen d'une valeur par défaut et d'une table de correspondance source → UBL. Chaque ligne de la table se lit `<code source> → <code UBL>` et s'applique à la valeur extraite du XML source.

Le mécanisme de surcharge est décrit dans la [Vue d'ensemble](./overview.md). La valeur par défaut et la table suivent la surcharge de la section : un document qui ne surcharge pas **Paiement** reprend les deux de `ubl-defaults.xsl`.

---

## Code de paiement par défaut

| Champ | Description |
|---|---|
| **Code de paiement par défaut** | Code de moyen de paiement écrit *quand la source n'en donne pas*. Choisi dans la liste *payment-means* (UNCL 4461) de **Paramètres → Données de référence**. Défaut B2B le plus courant : `30` (virement) ou `58` (virement SEPA). |

Sur un document qui surcharge la section, la valeur partagée est rappelée à côté du champ.

### Codes UNCL 4461 utilisés par la réforme française

| Code | Libellé |
|---|---|
| **10** | Espèces. |
| **20** | Chèque. |
| **30** | Virement. |
| **42** | Virement bancaire (paiement sur compte bancaire). |
| **48** | Paiement par carte. |
| **49** | Prélèvement. |
| **57** | Convention permanente. |
| **58** | Virement SEPA. |
| **59** | Prélèvement SEPA. |
| **97** | Compensation entre partenaires. |
| **ZZZ** | Défini mutuellement (tout moyen de paiement convenu bilatéralement, hors codes UNCL). |

`30` et `58` sont interchangeables dans la plupart des flux B2B — `30` est le virement générique, `58` la variante SEPA. Sélectionner celui qu'attend la Plateforme Agréée destinataire ; pour le B2B français, `30` reste la valeur générique la plus sûre.

---

## Correspondance source → UBL

**Code source → code** — *les codes de la source traduits en codes UBL ; un code absent de la liste est gardé tel quel* — place chaque code source connu en regard du code UBL qui le traduit.

| Colonne | Description |
|---|---|
| **Code externe** | Texte libre — code tel qu'il apparaît dans le XML amont (par ex. `VIR`, `PRE`, `CHQ`). |
| **Code de paiement** | Code UNCL 4461, choisi dans la liste *payment-means* (`30`, `58`, `49`, `42`…). |

**+ correspondance** ajoute une ligne, la corbeille (**Retirer**) en supprime une. La recherche se fait par code source : un code présent deux fois est signalé comme problème (*la seconde ligne n'est jamais utilisée*), de même qu'une ligne à qui il manque l'une de ses deux valeurs ; rien n'est enregistré avant leur correction.

### Résolution de la correspondance

```
code paiement source du XML
    │
    ├─ présent dans la table ? ──► code UBL de la ligne
    ├─ absent de la table ?    ──► repris tel quel
    └─ vide ou absent ?        ──► code de paiement par défaut
```

---

## Conseils & bonnes pratiques

- **Couvrir l'ensemble du dictionnaire des codes paiement de la source.** Chaque valeur possible de l'amont doit avoir sa ligne — un code absent de la table passe tel quel et n'est rejeté que chez le destinataire.
- **`30` (virement) est la valeur par défaut la plus sûre en France.** Universellement acceptée par la Plateforme Agréée et adaptée au flux B2B le plus courant. Réserver `58` (SEPA) aux modèles où le routage spécifique SEPA fait partie de l'accord contractuel.
- **Ajouter les codes dans la liste de référence, pas ici.** Si un code UBL est absent de la liste déroulante, l'ajouter à la liste *payment-means* de **Paramètres → Données de référence** — la liste déroulante le propose à la prochaine ouverture de la page.
- **Ne surcharger un modèle que quand le schéma de paiement diffère.** Un type de document toujours payé par prélèvement (par ex. facturation récurrente) est un cas légitime de surcharge de modèle ; un paiement ponctuel non.
