---
title: Mentions légales françaises
description: "Valeurs UBL par défaut — section Mentions. Notes légales au niveau document (BT-22) portant les mentions obligatoires françaises — délai de paiement, indemnité de recouvrement, conditions générales — avec préfixe de type de note."
keywords: [NomaUBL, UBL, defaults, BT-22, notes, mention légale, délai de paiement, indemnité de recouvrement, conditions générales, types de note, préfixe]
---

# Mentions légales françaises

La section **Mentions** gère les mentions légales au niveau document (`BT-22`) que NomaUBL ajoute à tout document UBL généré. Chaque note se compose d'un **préfixe de type** (UNTDID 4451 ou code d'extension NomaUBL) suivi d'un texte libre. La Plateforme Agréée et les consommateurs aval s'appuient sur le préfixe pour aiguiller la note vers le champ approprié de leurs propres systèmes.

Le mécanisme de surcharge est décrit dans la [Vue d'ensemble](./overview.md). Toute la liste des mentions suit une seule surcharge.

---

## Éditeur de mentions

Chaque mention occupe une ligne de deux champs :

| Champ | Description |
|---|---|
| Type | Code de type de note choisi dans la liste *note-types* (*— choisir un type —* tant qu'aucun n'est choisi) — alimente le préfixe du `BT-22` (par ex. `#PMD#` pour le délai de paiement, `#PMT#` pour les modalités de paiement, `#REG#` pour la mention réglementaire générale, `#ABL#` pour la référence de facturation, `#AAI#` pour les informations complémentaires). |
| Texte | Corps libre de la mention. Peut s'étendre sur plusieurs lignes. La note UBL complète est rendue sous la forme `#TYPE#<texte>`. |

La corbeille (**Retirer**) supprime la mention ; **+ mention** en ajoute une vide. Une mention sans type est signalée comme problème et rien n'est enregistré avant sa correction.

### Types de note standard (liste de référence note-types)

| Préfixe | Usage courant |
|---|---|
| `REG` | Mention réglementaire générique (par ex. *« TVA non applicable, art. 293 B du CGI »* pour la franchise). |
| `ABL` | Référence de facturation / référence de période. |
| `AAI` | Informations complémentaires sur la facture. |
| `PMD` | Mention de délai de paiement / pénalités de retard. |
| `PMT` | Description des modalités de paiement. |
| `AAB` | Référence de facturation supplémentaire. |
| `TXD` | Avis fiscal (mentions complémentaires liées à la TVA). |

La liste complète des préfixes est la liste *note-types* de **Paramètres → Données de référence** (voir [Listes de référence](../../configuration/reference-lists.md)). Ajouter un préfixe à cette liste pour qu'il apparaisse dans la liste déroulante.

---

## Mentions par société \{#per-company\}

Une liste déroulante au-dessus des mentions choisit les mentions affichées :

- **Toutes les sociétés (les mentions générales)** — utilisées par toute société sans jeu propre.
- Une entrée par [société fournisseur](./suppliers-companies.md), *code – nom* ; une société qui a son propre jeu est suivie de *· mentions propres*.

Une société sélectionnée, la section indique *Cette société utilise ces mentions à la place des mentions générales.* ou *Cette société utilise les mentions générales, ci-dessous.* (alors grisées et non modifiables).

| Bouton | Effet |
|---|---|
| **Définir des mentions pour cette société** | Copie les mentions générales dans un jeu propre à la société, à modifier. |
| **Revenir aux mentions générales** | Supprime le jeu de la société, qui reprend les mentions générales. |

Le jeu d'une société **remplace** en bloc les mentions générales pour ses factures ; toutes les autres sociétés gardent les mentions générales. Le même sélecteur fonctionne dans la surcharge d'un document (**Surcharger pour ce fichier** d'abord) : un document peut alors porter ses propres mentions générales et ses propres jeux par société.

Les autres environnements disposent des mentions par société après `nomaubl.sh upgrade <env>` ; une feuille de style de document non mise à jour conserve les mentions générales.

---

## Mentions françaises obligatoires (montage type)

| Type | Texte requis | Quand |
|---|---|---|
| `PMD` | *Tout retard de paiement entraînera des pénalités calculées au taux légal en vigueur, conformément à l'article L. 441-10 du Code de commerce.* | Sur toute facture B2B française. |
| `PMD` | *Indemnité forfaitaire pour frais de recouvrement de 40 € (article D. 441-5 du Code de commerce).* | Sur toute facture B2B française. |
| `REG` | *TVA non applicable, art. 293 B du CGI* | Factures de micro-entrepreneur sous le seuil de franchise (à associer à la catégorie TVA `E` et au code `VATEX-FR-FRANCHISE`). |
| `PMT` | Mention d'escompte quand la facture en propose un. | Factures qui proposent un escompte de paiement anticipé. |

Ces mentions sont **statutaires** au titre du Code de commerce et du Code général des impôts — elles doivent apparaître sur la facture imprimée comme sur la facture électronique. NomaUBL les émet à l'identique dans le champ BT-22.

---

## Conseils & bonnes pratiques

- **Traiter les valeurs par défaut comme le socle réglementaire.** Les deux notes `PMD` (pénalités + indemnité de recouvrement) sont statutaires pour toute facture B2B française. À configurer une fois dans les valeurs partagées ; les surcharges de document ne doivent intervenir que pour des écarts justifiés (par ex. une clause contractuelle client spécifique).
- **Reproduire les mentions à la lettre.** La rédaction du Code de commerce sert de référence en audit et en contentieux. La paraphrase affaiblit la valeur juridique de la facture. Recopier le texte officiel.
- **`REG` est le type adapté à la mention de franchise.** À associer à un montage TVA (catégorie `E`, code VATEX `VATEX-FR-FRANCHISE`) dans la section [TVA](./vat-categories.md). Sans la mention textuelle, les règles BR-FR rejettent la facture.
- **Ne surcharger un modèle que si la rédaction diffère réellement.** Un modèle qui émet des factures vers une filiale étrangère peut demander une traduction anglaise ; un modèle de factures nationales reprend les valeurs partagées.
- **La liste de référence alimente la liste déroulante.** Les préfixes personnalisés s'ajoutent à la liste *note-types* de **Paramètres → Données de référence** ; ils sont proposés à la prochaine ouverture de la page.
