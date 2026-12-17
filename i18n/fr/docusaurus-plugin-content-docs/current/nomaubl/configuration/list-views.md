---
title: Vues de liste
description: "Modifier la spécification de colonnes par vue (libellés, format, alignement, largeur, liste blanche de filtres) pour chaque page de liste NomaUBL — Factures, Erreurs d'intégration, Journal des traitements, E-Reporting — et ajouter de nouvelles colonnes depuis le catalogue de la vue sans écrire de code."
keywords: [NomaUBL, vues de liste, spécification, catalogue de colonnes, DataTableV2, factures, erreurs d'intégration, journal de traitement, e-reporting, listviewspec, filtres avancés]
---

# Vues de liste

Le paramètre **Vues de liste** est la page de configuration des grilles construites sur la table de données partagée — factures, e-documents, e-reporting, les vues du [Diagnostic](../application/diagnostics/overview.md), les tâches planifiées et leurs exécutions, les vues de la [référence développeur](../references/developer.md) et l'aperçu d'import de la [promotion](../management/promotion.md) ; la liste complète figure sous [Vues](#view-selector). Une spec JSON par vue pilote la forme des colonnes sur chaque grille — libellés, type, format, alignement, largeur, tri par défaut et la liste blanche des filtres — modifiable ici sans toucher au code.

Un second concept vit à côté de la spec : le **catalogue de colonnes**. Chaque vue livre un catalogue de toutes les colonnes que les tables sous-jacentes peuvent produire — le catalogue est la source de vérité de ce qui est adressable, la spec en sélectionne un sous-ensemble et le présente. L'ajout d'une colonne se fait parmi les colonnes du catalogue que la liste n'affiche pas encore.

:::info[Standard et vues enregistrées]
La spécification d'une vue est la présentation **Standard** du sélecteur de vues de la liste. Par-dessus, chaque utilisateur enregistre ses propres [vues](../application/saved-views.md) — ordre, visibilité et largeur des colonnes, tri, filtres, période — parmi les colonnes que la spécification propose. La **Width** définie ici est la largeur par défaut de la colonne, celle que rétablit **Largeurs par défaut**.
:::

---

## Vue d'ensemble

<svg viewBox="0 0 1200 470" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nllv-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nllv-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nllv-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nllv-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="18" width="760" height="422" rx="14" fill="url(#nllv-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Paramètres</text>
  <rect x="240" y="62" width="89" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="284.5" y="76.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">← Paramètres</text>
  <text x="341" y="77" fill="#94a3b8" fontSize="10.5" fontFamily="system-ui, sans-serif">Vues et affichage</text>
  <text x="446.96000000000004" y="77" fill="#64748b" fontSize="10.5" fontFamily="system-ui, sans-serif">›</text>
  <text x="458.96000000000004" y="77" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Vues de liste</text>
  <rect x="899" y="62" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="929.5" y="76.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Retirer</text>
  <rect x="836" y="62" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="863.5" y="76.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Copier</text>
  <rect x="240" y="100" width="190" height="330" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="120" fill="#94a3b8" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">FACTURATION ÉLECTRONIQUE</text>
  <rect x="248" y="128" width="174" height="34" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="256" y="142" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">E-documents</text>
  <text x="256" y="155" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">19 colonnes · doc</text>
  <rect x="248" y="168" width="174" height="34" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="256" y="182" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">E-reporting</text>
  <text x="256" y="195" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">11 colonnes · rgukid</text>
  <rect x="248" y="208" width="174" height="34" rx="6" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="256" y="222" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Factures</text>
  <text x="256" y="235" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">22 colonnes · fedoc</text>
  <rect x="322" y="212" width="92" height="14" rx="7.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="368.0" y="222.2" fill="#fb923c" fontSize="7" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Présentation propre</text>
  <text x="252" y="258" fill="#94a3b8" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">DIAGNOSTIC</text>
  <rect x="248" y="266" width="174" height="34" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="256" y="280" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Échecs</text>
  <text x="256" y="293" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">11 colonnes</text>
  <rect x="248" y="306" width="174" height="34" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="256" y="320" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Journal des traitements</text>
  <text x="256" y="333" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">6 colonnes · eventDate</text>
  <text x="252" y="356" fill="#94a3b8" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">TÂCHES</text>
  <rect x="248" y="364" width="174" height="34" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="256" y="378" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Tâches planifiées</text>
  <text x="256" y="391" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">9 colonnes · kind</text>
  <text x="442" y="116" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">Factures</text>
  <rect x="737" y="102" width="223" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="848.5" y="116.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Reprendre la présentation de NomaUBL</text>
  <rect x="442" y="126" width="170" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="493.0" y="141.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Tri et tailles</text>
  <rect x="545" y="127" width="66" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="578.0" y="141.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Colonnes</text>
  <rect x="442" y="162" width="518" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="452" y="179.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">COLONNE</text>
  <text x="552" y="179.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ANGLAIS</text>
  <text x="628" y="179.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FRANÇAIS</text>
  <text x="700" y="179.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TYPE</text>
  <text x="752" y="179.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LARGEUR</text>
  <text x="810" y="179.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MASQUÉE</text>
  <text x="872" y="179.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FILTRE</text>
  <rect x="442" y="194" width="518" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="452" y="210.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">statusCode</text>
  <text x="552" y="210.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Status</text>
  <text x="628" y="210.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Statut</text>
  <text x="700" y="210.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">badge</text>
  <text x="752" y="210.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">90</text>
  <rect x="810" y="199.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="821.0" y="210.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <rect x="872" y="199.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="883.0" y="210.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="442" y="224" width="518" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="452" y="240.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">customerName</text>
  <text x="552" y="240.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Customer</text>
  <text x="628" y="240.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Client</text>
  <text x="700" y="240.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">string</text>
  <text x="752" y="240.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">180</text>
  <rect x="810" y="229.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="821.0" y="240.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <rect x="872" y="229.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="883.0" y="240.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="442" y="254" width="518" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="452" y="270.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">grossAmount</text>
  <text x="552" y="270.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Total</text>
  <text x="628" y="270.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Total TTC</text>
  <text x="700" y="270.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">amount</text>
  <text x="752" y="270.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">120</text>
  <rect x="810" y="259.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="821.0" y="270.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <rect x="872" y="259.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="883.0" y="270.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <rect x="442" y="284" width="518" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="452" y="300.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">logPaUuid</text>
  <text x="552" y="300.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">PA UUID</text>
  <text x="628" y="300.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">UUID PA</text>
  <text x="700" y="300.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">string</text>
  <text x="752" y="300.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">200</text>
  <rect x="810" y="289.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="821.0" y="300.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="872" y="289.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="883.0" y="300.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="442" y="320" width="128" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="506.0" y="334.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Ajouter une ligne</text>
  <rect x="578" y="320" width="106" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="631.0" y="334.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Modifier en lot</text>
  <rect x="692" y="320" width="122" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="753.0" y="334.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Monter / Descendre</text>
  <rect x="20" y="110" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="125" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Listes groupées</text>
  <text x="30" y="138" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">colonnes · tri par défaut</text>
  <line x1="200" y1="127.0" x2="248" y2="130" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nllv-arrow)"/>
  <rect x="20" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Présentation propre</text>
  <text x="30" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">colonnes de l'installation</text>
  <line x1="200" y1="267.0" x2="300" y2="250" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nllv-arrow)"/>
  <rect x="1000" y="90" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="105" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Retour au standard</text>
  <text x="1010" y="118" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">la présentation de NomaUBL</text>
  <line x1="1000" y1="107.0" x2="950" y2="113" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nllv-arrow)"/>
  <rect x="1000" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Deux étapes</text>
  <text x="1010" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">tri et tailles · colonnes</text>
  <line x1="1000" y1="177.0" x2="612" y2="138" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nllv-arrow)"/>
  <rect x="1000" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une ligne par colonne</text>
  <text x="1010" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">libellés, type, largeur…</text>
  <line x1="1000" y1="267.0" x2="950" y2="240" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nllv-arrow)"/>
  <rect x="1000" y="350" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="365" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ajouter, déplacer, retirer</text>
  <text x="1010" y="378" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">parmi les colonnes de NomaUBL</text>
  <line x1="1000" y1="367.0" x2="814" y2="331" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nllv-arrow)"/>
</svg>

---

## Vues \{#view-selector\}

Accès : **Paramétrage → Administration → Paramètres → Vues et affichage → Vues de liste** — c'est aussi l'étape *List Views* de la [Base NomaUBL](./database-connectors/nomaubl.md). Les listes sont présentées à gauche, groupées selon la partie de l'application qui affiche la grille, chacune avec son nombre de colonnes et son tri par défaut ; celles qui ont une présentation propre portent la marque **Présentation propre**. La liste choisie s'ouvre à côté, en deux étapes : **Tri et tailles** et **Colonnes**.

| Groupe | Liste | Grille pilotée | Propriété |
|---|---|---|---|
| **E-invoicing** | **E-Documents** | Liste [E-Documents](../application/edocuments.md) | `view.documents` |
| | **E-Reporting** | [E-Reporting](../application/ereporting.md) | `view.ereporting` |
| | **Invoices** | Liste [E-Invoicing](../application/invoices.md) | `view.invoices` |
| **Diagnostics** | **Failures** | Vue [Anomalies](../application/diagnostics/failures.md) du Diagnostic | `view.errors` |
| | **Integration Errors** | Vue [Erreurs d'intégration](../application/diagnostics/integration-errors.md) du Diagnostic | `view.integrationErrors` |
| | **Processing Log** | Vue [Journal des traitements](../application/diagnostics/processing-log.md) du Diagnostic | `view.processingLog` |
| | **Server Log** | Vue [Journal serveur](../application/diagnostics/server-log.md) du Diagnostic | `view.serverLog` |
| **Jobs** | **Job Runs** | Historique des exécutions d'une tâche planifiée | `view.jobRuns` |
| | **Scheduled Jobs** | Grille des [Tâches planifiées](../sync/scheduled-jobs/overview.md) | `view.scheduledJobs` |
| **Documentation & administration** | **API Operations** | Vue *API* de la [référence développeur](../references/developer.md#api) | `view.apiOperations` |
| | **Configuration Keys** | Vue *Configuration* de la [référence développeur](../references/developer.md#configuration) | `view.configKeys` |
| | **Data Dictionary** | Grille des colonnes de la vue *Tables* de la [référence développeur](../references/developer.md#tables) | `view.dataDictionary` |
| | **Promotion Plan** | Aperçu d'import de la [promotion](../management/promotion.md) | `view.promotionPlan` |
| | **Schematron Rules** | Grille des règles de la page [Schematrons](../references/schematrons.md) | `view.schematronRules` |

### Listes de valeurs par défaut \{#value-lists\}

Dès l'installation, les vues **Invoices**, **E-Documents**, **Integration Errors** et **E-Reporting** affichent les libellés de leurs colonnes codées — types de document, sociétés, codes activité, catégories de traitement, suivi, types de facture, pays, codes motif — choisis dans des [listes de référence](./reference-lists.md) ou des [listes personnalisées](./custom-lists.md#ready-made-lists) dans leurs filtres, avec les mêmes noms de colonnes d'une page à l'autre (*Party Number*, *Party Name*). E-Documents dispose en plus des colonnes statut, type de document, motif, date d'échéance, numéro UBL et modèle, avec leurs filtres. Une instance qui a enregistré ses vues de liste les conserve.

Les **exports Excel / CSV** de ces grilles écrivent une telle colonne sous la forme `code — libellé`, comme à l'écran.

La liste choisie pour une colonne codée des vues **Invoices**, **E-Documents** et **Integration Errors** donne aussi ses libellés à ce champ dans l'[Explorateur](../application/explorer.md).

**Présentation propre** signale une liste dont la présentation est enregistrée sur `db-nomaubl` (`view.<nom>`) ; les autres suivent la présentation livrée par NomaUBL. **Reprendre la présentation de NomaUBL** supprime la présentation propre de la liste : la grille revient à la présentation standard.

---

## Colonnes \{#column-rows\}

L'étape **Colonnes** présente les colonnes de la liste dans une grille, une ligne par colonne, dans leur ordre à l'écran :

| Colonne | Description |
|---|---|
| **Colonne** | L'une des colonnes que NomaUBL propose pour cette liste. Choisie à l'ajout, puis verrouillée. |
| **Libellé anglais** · **Libellé français** | Les libellés de l'en-tête de la grille, le français quand l'interface est en français. Vides : les libellés de NomaUBL. |
| **Type** · **Format** | Type (`string`, `number`, `date`, `datetime`) et rendu facultatif (`date`, `datetime`, `amount`, `percent`, `badge`). Vide : le type de NomaUBL. |
| **Alignement** | Vide : selon le type. |
| **Largeur** | En pixels ; vide s'ajuste au contenu. C'est la largeur par défaut de la colonne, celle que rétablit **Réinitialiser les largeurs**. |
| **Masquée** | La colonne est dans la liste mais masquée (toujours interrogeable). |
| **Filtre** | Proposée dans les [filtres avancés](#advanced-filters-panel) de la liste, relue sur le serveur. |
| **Retour à la ligne** | Les valeurs longues passent sur plusieurs lignes. |
| **Liste de valeurs** | Une [liste de référence](./reference-lists.md) ou une [liste personnalisée](./custom-lists.md) : chaque code s'affiche avec son libellé et ses codes sont proposés dans le filtre. |

Les lignes se modifient une à une dans leur fiche, ou toutes ensemble avec **Modifier en lot** ; le menu d'une ligne la monte, la descend ou la retire. **+ Ajouter une ligne** ajoute l'une des colonnes que NomaUBL propose pour la liste et qu'elle n'affiche pas encore — ses libellés et son type sont ceux de NomaUBL s'ils restent vides. Une modification part de la colonne telle qu'elle est enregistrée : les champs non modifiés gardent leur valeur.

Les colonnes que NomaUBL propose pour une liste viennent du serveur et ne se modifient pas ici. Ajouter une colonne réellement nouvelle (que le serveur ne sait pas lire) demande une évolution de NomaUBL.

---

## Tri et tailles \{#defaults-row\}

L'étape **Tri et tailles** porte les réglages de la liste hors de ses colonnes :

| Champ | Description |
|---|---|
| **Trié par** · **Ordre** | La colonne sur laquelle la liste est triée à l'ouverture, en ordre croissant ou décroissant. |
| **Lignes par page** | Taille de page initiale de la grille. Enregistrée sous `defaultPageSize`. |
| **Lignes lues au plus** | Ce que le serveur envoie au plus par lecture ; la grille filtre, trie et pagine dedans. Enregistrée sous `maxRows`. |

Quand la limite est atteinte lors d'une exécution, la barre d'outils affiche un avis `X / Y lignes` à côté du bouton Exécuter — une invitation à restreindre la période ou les *filtres avancés*. L'avis est informatif ; la page continue de fonctionner.

---

## Panneau Filtres avancés \{#advanced-filters-panel\}

La liste blanche `filter: true` de la spec alimente une seconde IHM sur la page destination : le panneau **Filtres avancés** — pliable, indexé par nom de colonne de spec, avec un sélecteur d'opérateur par colonne (`contains`, `equals`, `≠`, `<`, `≤`, `>`, `≥`, `between`, `empty`, `not empty`). Le panneau émet un état brouillon ; un bouton **Exécuter** explicite le valide en `appliedFilters` — taper ne sature pas le back-end.

La liste d'opérateurs proposée par colonne dépend du comportement de filtre de l'entrée du catalogue :

| `filterKind` du catalogue | Opérateurs proposés |
|---|---|
| `exact` | `equals`, `≠`, `empty`, `not empty`. |
| `LIKE` | `contains`, `equals`, `≠`, `empty`, `not empty`. |
| `inList` | *inclure* (`=`), *exclure* (`≠`), *est vide* (`∅`), *n'est pas vide* (`≠∅`) — choix multiple pour inclure et exclure. |
| `between` | `<`, `≤`, `>`, `≥`, `between`. S'applique aux colonnes numériques et de date. |

Marquer une colonne **Filtre** = désactivé dans la spec la laisse visible dans la grille mais retire sa pastille du panneau — utile pour les champs en lecture seule que l'opérateur n'a pas besoin d'interroger.

### Colonnes refList — picker multi-sélection

Une colonne peut être rattachée à une liste de référence — soit un catalogue réglementaire de [Listes de référence](./reference-lists.md) (statuts, devises, codes pays, …), soit une liste définie par l'opérateur dans [Listes personnalisées](./custom-lists.md). Renseigner `refList: <nom-de-liste>` sur la spec de colonne suffit : renderer de cellule, dropdown de filtre par colonne et picker multi-sélection des *Filtres avancés* s'activent automatiquement.

Quand le catalogue ou la spec déclare une colonne comme liste de référence (`refList: …`) — le picker *statuses* sur Factures, *eReporting statuses* sur E-Reporting, n'importe quelle liste personnalisée — le panneau Filtres avancés et la ligne de filtre par colonne rendent tous les deux un **picker multi-sélection** au lieu d'un dropdown simple. Chaque ligne du picker est une bascule (`code — libellé`), le déclencheur affiche `N sélectionné(s)` au-delà du plafond inline, et un bouton `✕` à droite réinitialise la sélection en un clic sans ouvrir le popover.

La sélection multi-sélection est encodée en chaîne jointe par virgule dans `OpFilter.a` (par ex. `200,210,9907`) ; côté serveur, le flag `filterInList` du catalogue la décompose en clause `IN (?,?,?,?,?)` — choisir trois statuts renvoie bien l'union, pas un `LIKE` sur la chaîne jointe.

Un **bouton d'opérateur** précède la sélection, dans le panneau comme dans la ligne de filtre par colonne : *inclure* (`=`, par défaut) produit la clause `IN` ci-dessus ; *exclure* (`≠`) produit un `NOT IN` qui conserve les lignes sans valeur (`col IS NULL OR col NOT IN (…)`) ; *est vide* (`∅`) et *n'est pas vide* (`≠∅`) masquent la sélection. *inclure* sans aucune valeur choisie ne filtre rien. Une vue enregistrée conserve l'opérateur avec les valeurs ; une vue qui ne contient que les valeurs est lue comme *inclure*.

L'opérateur `between` sur une colonne date / nombre / texte élargit la colonne pour accueillir les deux champs opérandes (`BETWEEN_COL_WIDTH = 340px`) afin que les deux inputs s'affichent côte à côte sans être tronqués. Revenir à un opérateur à opérande unique remet la colonne à sa largeur de spec au rendu suivant.

---

## Référence du schéma

Le fichier de spec ressemble à ceci (extrait) :

```json
{
  "name": "view.invoices",
  "defaultSort": [{"column": "creationDate", "direction": "desc"}],
  "columns": [
    {
      "name": "statusCode",
      "label": "Status",
      "labelFr": "Statut",
      "type": "string",
      "format": "badge",
      "align": "left",
      "width": 90,
      "visible": true,
      "filter": true
    },
    {
      "name": "customerName",
      "label": "Customer",
      "labelFr": "Client",
      "type": "string",
      "width": 180,
      "visible": true,
      "filter": true
    }
  ]
}
```

Le `name` se joint à l'entrée de catalogue qui a la clé correspondante ; tout le reste de la ligne est de la présentation. Un enregistrement écrit la même forme sous `db-nomaubl.view.<nom>` ; **Reprendre la présentation de NomaUBL** la supprime.

---

## Conseils & bonnes pratiques

- **Partir du défaut embarqué.** Chaque vue livre un défaut soigné ; ne modifier que quand un besoin spécifique apparaît. *Présentation propre* indique les listes qui s'écartent de la configuration livrée.
- **Utiliser le catalogue avant de demander une modification de code.** Quand la colonne souhaitée est déjà dans le catalogue (par ex. `logBusinessUnit`, `logDueDate`), **+ Ajouter une ligne** de l'étape Colonnes règle le sujet en quelques clics. Une modification de code n'est nécessaire que quand la colonne est absente du catalogue.
- **Garder la liste blanche de filtres courte.** Marquer toutes les colonnes `filter: true` encombre le panneau Filtres avancés — limiter la liste aux colonnes que les opérateurs interrogent réellement.
- **Définir une largeur pour les colonnes qui en ont besoin.** Les badges de statut, les dates, les codes ont des largeurs naturelles ; les longues chaînes restent sans largeur pour prendre l'espace restant. `width` est aussi le `min-width` CSS de la colonne — une valeur trop grande écrase le reste de la grille.
- **Caché ≠ retiré.** *Masquée* garde la colonne interrogeable par le panneau Filtres avancés. À utiliser pour les champs techniques que l'opérateur filtre sans avoir besoin de les lire.
