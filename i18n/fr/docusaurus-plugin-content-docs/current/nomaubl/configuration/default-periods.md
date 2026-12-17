---
title: Navigation et listes
description: "Le paramètre Navigation et listes de NomaUBL (Paramétrage → Administration → Paramètres → Vues et affichage) : le cache des tableaux de bord qui conserve les documents traités par jour du tableau de bord IT, les périodes par défaut reprises dans le rapport d'implémentation, la page de démarrage, la navigation et les tailles par défaut des listes."
keywords: [NomaUBL, paramètres, navigation et listes, cache des tableaux de bord, période par défaut, page de démarrage, lignes par page, lignes chargées, rapport d'implémentation, JD Edwards, SAP, NetSuite, ERP spécifique]
---

# Navigation et listes

**Navigation et listes** fait partie des [paramètres globaux](./system/global.md). Accès : **Paramétrage → Administration → Paramètres → Vues et affichage → Navigation et listes**. Ce paramètre regroupe en cinq groupes la page de démarrage, la navigation, les périodes par défaut, les tailles par défaut des listes et le cache des tableaux de bord. Comme tout paramètre, c'est un formulaire dont les champs gardent les libellés de NomaUBL, en anglais — voir [Vue d'ensemble des paramètres](./settings-overview.md#setting-forms).

Chaque tableau de bord s'ouvre sur sa propre période — le mois en cours pour la [Synthèse](../application/billing-overview.md), les 30 derniers jours pour l'[Exploitation](../application/dashboard.md), l'année en cours pour les [Statistiques](../application/statistics.md) — et chaque liste garde le tri et les tailles de sa [vue de liste](./list-views.md).

---

## Paramètres › Navigation et listes \{#navigation-and-lists\}

### Cache des tableaux de bord \{#dashboard-cache\}

| Champ | Défaut | Description |
|---|---|---|
| **Cache (minutes)** | 60 | Durée pendant laquelle NomaUBL conserve les *documents traités par jour* du [tableau de bord IT](../application/tech-dashboard.md), les mêmes pour tous les utilisateurs : pendant ce délai, les chiffres ne sont pas recomptés. Le bouton **Rafraîchir** du tableau de bord IT les recompte aussitôt. `0` = toujours recompter. |

Le tableau de bord IT indique quand NomaUBL les a comptés.

### Périodes par défaut \{#default-periods\}

| Champ | Défaut | Description |
|---|---|---|
| **Every view** | This month | La période enregistrée pour toutes les vues. |
| **Per view** | Same as every view | Un champ par vue, pour enregistrer une autre période : *Billing overview*, *Operations dashboard*, *Statistics*, *Invoices*, *E-Documents*, *Diagnostics*, *Integration errors*, *Processing log*, *Reports › Integrity*. |

Les valeurs sont reprises, vue par vue, dans le [rapport d'implémentation](../application/reports/implementation-report.md). Elles sont enregistrées sous `defaultPeriod` et `defaultPeriod.<vue>`.

### Page de démarrage \{#start-page\}

| Champ | Défaut | Description |
|---|---|---|
| **After sign-in** | Billing overview | Une page de NomaUBL : *Billing overview*, *Operations dashboard*, *Statistics*, *IT dashboard*, *Invoices*, *E-Documents*, *E-reporting*, *VAT declaration*, *Diagnostics*, *Reports* ou *Explorer*. Enregistrée sous `startPage`. |

### Navigation \{#navigation\}

| Champ | Défaut | Description |
|---|---|---|
| **Auto collapse** | — | Replie le menu de NomaUBL sur ses icônes. Enregistré sous `navAutoCollapse`. |

### Listes \{#lists\}

| Champ | Défaut | Description |
|---|---|---|
| **Rows per page** | 50 | Lignes par page d'une liste sans valeur propre. Enregistré sous `defaultPageSize`. |
| **Rows loaded** | 100 000 | Lignes lues à chaque actualisation d'une liste sans valeur propre. Enregistré sous `defaultMaxRows`. |

Les listes des écrans prennent leur tri, leurs lignes par page et leur nombre maximal de lignes lues dans leur propre [vue de liste](./list-views.md) — *Tri et tailles*.

---

## Conseils & bonnes pratiques

- **Réduire le cache des tableaux de bord sur une instance chargée** quand l'équipe d'exploitation suit les documents traités pendant un lot ; l'augmenter quand le tableau de bord IT est ouvert par de nombreux utilisateurs.
- **Régler les tailles de chaque liste dans sa vue de liste.** C'est dans *Tri et tailles* des [vues de liste](./list-views.md) que se changent les lignes par page et le nombre maximal de lignes lues d'une liste.
