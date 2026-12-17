---
title: Type de document (routage BAR)
description: "Valeurs UBL par défaut — section Type de document. Classification BAR (B2B / B2G / B2BINT / B2C / OUTOFSCOPE / ARCHIVEONLY / DOCUMENT) utilisée pour aiguiller le document au sein de la Plateforme Agréée."
keywords: [NomaUBL, UBL, defaults, BAR, routage, B2B, B2G, B2BINT, B2C, OUTOFSCOPE, ARCHIVEONLY, DOCUMENT, mapping]
---

# Type de document (routage BAR)

La section **Type de document** configure la classification **BAR** — un indicateur interne NomaUBL qui détermine vers quel canal aval la Plateforme Agréée doit aiguiller le document. La valeur est tirée d'une énumération figée ; les listes déroulantes affichent chaque valeur avec sa signification (*B2B – entre entreprises*, *B2G – vers le secteur public (Chorus Pro)*…) :

| Valeur | Signification |
|---|---|
| `B2B` | Facture business-to-business standard. Routée par le flux de facturation électronique. |
| `B2G` | Facture business-to-government (acheteur public, pipeline Chorus Pro). |
| `B2BINT` | B2B international — partenaire hors France / hors UE. |
| `B2C` | Business-to-consumer. Routé uniquement par le flux d'e-reporting — pas de dépôt PA. |
| `OUTOFSCOPE` | Document hors périmètre de la réforme (par ex. facturation interne). |
| `ARCHIVEONLY` | Archivé, non transmis. |
| `DOCUMENT` | Document générique (hors facture) acheminé pour référence. |

Le mécanisme de surcharge est décrit dans la [Vue d'ensemble](./overview.md). La valeur par défaut et la table suivent la surcharge de la section.

---

## Type de document par défaut

| Champ | Description |
|---|---|
| **Type de document par défaut** | Valeur BAR utilisée quand la source n'en donne pas — *B2G envoie au secteur public (Chorus Pro) au lieu de la plateforme*. Choisie dans l'énumération ci-dessus. La grande majorité des installations conservent `B2B` par défaut. |

Sur un document qui surcharge la section, la valeur partagée est rappelée à côté du champ.

---

## Correspondance source → BAR

**Code source → code** — *les codes de la source traduits en codes UBL ; un code absent de la liste est gardé tel quel* — place chaque classification source connue en regard de la valeur BAR correspondante. **+ correspondance** ajoute une ligne, la corbeille (**Retirer**) en supprime une.

| Colonne | Description |
|---|---|
| **Code externe** | Texte libre — code tel qu'il apparaît dans le XML amont (par ex. une catégorie client JDE, un rôle partenaire SAP, un indicateur de routage propre). |
| **Type de document** | L'une des sept valeurs ci-dessus. |

La table de correspondance est le seul mécanisme permettant de séparer un flux B2B / B2G / B2C produit par un même modèle — aucun éditeur de règles conditionnelles n'est proposé sur cette section.

### Résolution de la correspondance

```
code de routage source du XML
    │
    ├─ présent dans la table ? ──► valeur BAR de la ligne
    ├─ absent de la table ?    ──► repris tel quel
    └─ vide ou absent ?        ──► type de document par défaut
```

---

## Conseils & bonnes pratiques

- **BAR et le [Cadre de facturation](./business-process-type.md) (BT-23) sont orthogonaux — à tenir cohérents sans les confondre.** BAR porte le *canal* (B2B / B2G / B2C) ; le BT-23 porte la *nature de la facture* (biens / services / mixte) et le stade du cycle de vie. Un document `B2G` requiert tout de même un code Cadre (`B1` / `S1` / `M1`, ou `S3` en sous-traitance) ; un Cadre `B1` requiert tout de même un BAR (typiquement `B2B`).
- **`B2C` n'est pas transmis à la PA.** Il est seulement déclaré dans le flux d'e-reporting. À utiliser pour les factures destinées à un particulier — jamais pour des partenaires B2B non encore soumis à la réforme.
- **Réserver `ARCHIVEONLY` aux exclusions légitimes.** Archiver sans transmettre court-circuite le canal réglementaire. Cas valides : documents internes, tests, corrections ponctuelles.
- **Un spool qui mélange B2B et B2C** peut être résolu par cette table quand le XML source porte un classifieur clair. Sinon, les réglages des [Types de document](../../configuration/system/document-types.md) permettent de surcharger par type de document.
