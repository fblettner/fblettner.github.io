---
title: E-Invoicing
description: "Liste quotidienne des factures NomaUBL — une période sur la date de mise à jour, d'émission ou d'archivage, le sens, les étapes, les filtres avancés, une pagination assurée par NomaUBL ; renvoi, retraitement ou marquage d'une sélection ; les règles de tout renvoi et de tout retraitement."
keywords: [NomaUBL, e-invoicing, factures, liste, filtre, période, sens, étapes, statut, renvoi, retraitement, marquer revue, actions de sélection, RFE, Réforme de la Facturation Électronique, JD Edwards, SAP, NetSuite, ERP spécifique]
---

# E-Invoicing

**Au quotidien → E-Invoicing** présente les factures que NomaUBL détient, émises et reçues, avec leur statut. C'est la page principale de NomaUBL pour la *Réforme de la Facturation Électronique* (RFE) : filtrer par période, par sens et par étape, ouvrir une facture, agir sur une facture ou sur une sélection — la renvoyer à la Plateforme Agréée, la retraiter, la marquer revue.

La page fonctionne quel que soit le système source — JD Edwards, SAP, NetSuite ou ERP spécifique. Toutes les factures présentées ici ont été enregistrées dans la base de NomaUBL après passage dans la chaîne de traitement. NomaUBL filtre, trie et compte ; une ligne ouvre la [fenêtre de facture](./invoice-detail.md).

---

## Vue d'ensemble

<svg viewBox="0 0 1200 398" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nli-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nli-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nli-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nli-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="344" rx="14" fill="url(#nli-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Factures</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Les factures que NomaUBL détient, émises et reçues, avec leur statut.</text>
  <rect x="240" y="80" width="178" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="94.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">3 nov. – 2 déc. · Mise à jour ▾</text>
  <rect x="426" y="80" width="130" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="436" y="94.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Émises (ventes) ▾</text>
  <rect x="570" y="86" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M572.5,91.5 L574.8,93.8 L578.8,89" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="587" y="95" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Exclure les erreurs revues</text>
  <rect x="240" y="112" width="98" height="20" rx="10.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="289.0" y="125.2" fill="#f87171" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">À corriger  3  ▾</text>
  <rect x="346" y="112" width="138" height="20" rx="10.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="415.0" y="125.2" fill="#fb923c" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Décision à prendre  1  ▾</text>
  <rect x="492" y="112" width="113" height="20" rx="10.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="548.5" y="125.2" fill="#94a3b8" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">En traitement  2  ▾</text>
  <rect x="613" y="112" width="138" height="20" rx="10.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="682.0" y="125.2" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Sur la plateforme  14  ▾</text>
  <rect x="759" y="112" width="98" height="20" rx="10.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="808.0" y="125.2" fill="#4ade80" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Terminées  96  ▾</text>
  <rect x="240" y="142" width="102" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="291.0" y="156.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Nouvelle facture</text>
  <rect x="350" y="142" width="140" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="360" y="156.5" fill="#475569" fontSize="9" fontFamily="system-ui, sans-serif">Rechercher…</text>
  <rect x="498" y="142" width="72" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="534.0" y="156.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">▶ Exécuter</text>
  <text x="600" y="157" fill="#4a9eff" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">2 sélectionnée(s)</text>
  <rect x="690" y="142" width="62" height="22" rx="5" fill="url(#nli-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="721.0" y="156.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Renvoyer</text>
  <rect x="758" y="142" width="92" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="804.0" y="156.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Marquer revues</text>
  <rect x="856" y="142" width="67" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="889.5" y="156.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Retraiter</text>
  <rect x="240" y="176" width="720" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="193.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif"></text>
  <text x="274" y="193.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DOC</text>
  <text x="334" y="193.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DCT</text>
  <text x="414" y="193.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SOCIÉTÉ</text>
  <text x="478" y="193.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NUMÉRO UBL</text>
  <text x="588" y="193.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TIERS</text>
  <text x="698" y="193.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TOTAL TTC</text>
  <text x="778" y="193.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">STATUT</text>
  <rect x="240" y="208" width="720" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">☑</text>
  <text x="274" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1042</text>
  <text x="334" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">RI · Facture</text>
  <text x="414" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="478" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">1042RI00001</text>
  <text x="588" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="698" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1 254,00</text>
  <rect x="778" y="213.0" width="113" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="834.5" y="224.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">9904 · Échec d'envoi</text>
  <rect x="240" y="238" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">☑</text>
  <text x="274" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1041</text>
  <text x="334" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">RI · Facture</text>
  <text x="414" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="478" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">1041RI00001</text>
  <text x="588" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Beta SARL</text>
  <text x="698" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">980,40</text>
  <rect x="778" y="243.0" width="141" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="848.5" y="254.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">9905 · Validation en échec</text>
  <rect x="240" y="268" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="284.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">☐</text>
  <text x="274" y="284.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1040</text>
  <text x="334" y="284.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">RM · Avoir</text>
  <text x="414" y="284.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="478" y="284.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">1040RM00001</text>
  <text x="588" y="284.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="698" y="284.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">120,00</text>
  <rect x="778" y="273.0" width="79" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="817.5" y="284.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">210 · Refusée</text>
  <rect x="240" y="298" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="314.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">☐</text>
  <text x="274" y="314.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1039</text>
  <text x="334" y="314.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">RI · Facture</text>
  <text x="414" y="314.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="478" y="314.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">1039RI00001</text>
  <text x="588" y="314.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Beta SARL</text>
  <text x="698" y="314.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">3 600,00</text>
  <rect x="778" y="303.0" width="79" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="817.5" y="314.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">200 · Déposée</text>
  <text x="240" y="344" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">Lignes par page 50 · 500 premières sur 1 284 — le pager demande la suite à NomaUBL</text>
  <rect x="20" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Période et sa date</text>
  <text x="30" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">mise à jour, émission, archivage</text>
  <line x1="200" y1="97.0" x2="240" y2="91" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nli-arrow)"/>
  <rect x="20" y="128" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="143" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Étapes</text>
  <text x="30" y="156" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un clic filtre · ▾ des statuts</text>
  <line x1="200" y1="145.0" x2="240" y2="122" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nli-arrow)"/>
  <rect x="20" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Cocher des factures</text>
  <text x="30" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">pour les boutons du haut</text>
  <line x1="200" y1="247.0" x2="250" y2="230" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nli-arrow)"/>
  <rect x="20" y="320" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="335" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une ligne ouvre</text>
  <text x="30" y="348" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">la fenêtre de la facture</text>
  <line x1="200" y1="337.0" x2="310" y2="296" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nli-arrow)"/>
  <rect x="1000" y="30" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="45" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Sens</text>
  <text x="1010" y="58" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">émises, reçues ou les deux</text>
  <line x1="1000" y1="47.0" x2="510" y2="80" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nli-arrow)"/>
  <rect x="1000" y="142" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="157" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Actions de sélection</text>
  <text x="1010" y="170" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">si NomaUBL les accepte</text>
  <line x1="1000" y1="159.0" x2="956" y2="153" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nli-arrow)"/>
  <rect x="1000" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Statut en couleur</text>
  <text x="1010" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">selon les groupes NomaUBL</text>
  <line x1="1000" y1="267.0" x2="860" y2="238" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nli-arrow)"/>
</svg>

---

## Barre d'outils

Au-dessus de la liste : la **période**, le **sens** et **Exclure les erreurs revues** ; puis les **étapes** avec leur nombre, et le panneau **Filtres avancés**. Vient ensuite la barre de la grille : **Nouvelle facture** (pour les rôles autorisés à créer des factures, `invoice.create` — voir [Créer / modifier une facture](./invoice-actions.md#create-invoice)), la recherche, **Exécuter**, le sélecteur de vues, **Filtres**, **Grouper**, **Colonnes** et **Exporter**.

### Période

Une seule période, portant sur une seule date — voir [Date de référence](#date-basis). La liste s'ouvre sur les factures **mises à jour dans les 30 derniers jours**. Une liste ouverte depuis un tableau de bord, un chiffre ou un détail de TVA reprend ce que ce chiffre compte — sa période et sa date, son sens, ses statuts, sa société — : le nombre affiché correspond ainsi à celui d'où l'on vient. Un lien qui ne précise aucune période présente toutes les dates.

### Date de référence \{#date-basis\}

Le sélecteur de période indique **sur quelle date porte la période**.

| Valeur | Date | Usage |
|---|---|---|
| **Mise à jour** *(par défaut)* | Dernière modification de la facture dans NomaUBL. | Exploitation au quotidien. |
| **Émission** | Celle imprimée sur la facture (BT-2 de l'UBL). | Rapprochement avec la page [Déclaration de TVA](./vat-declaration.md) ou avec un système externe indexé sur la date d'émission. |
| **Archivage** | Date à laquelle le document a été traité dans l'archive. | Rapprochement avec le [tableau de bord IT](./tech-dashboard.md) et les rapports de traitement. |

NomaUBL filtre sur une seule date à la fois : deux périodes posées ensemble (une période de mise à jour et une période d'émission, par exemple) sont refusées avec le message *garder une seule période*.

### Sens \{#direction-chip\}

Un sélecteur à côté de la période : **Émises (ventes)** *(par défaut)*, **Reçues (achats)** ou **Émises et reçues**.

| Valeur | Effet |
|---|---|
| **Émises (ventes)** | Seules les factures envoyées aux clients (`UHDRIN = '2'`). |
| **Reçues (achats)** | Seules les factures fournisseurs — récupérées depuis la PA (voir [Synchronisation → Fetch Input → PA entrante](../sync/fetch-input.md) et le document livré `received-ubl`) ou saisies à la main (voir [Factures fournisseurs saisies à la main](./invoicing.md#supplier-invoices)). |
| **Émises et reçues** | Aucun filtre de sens : les deux sont présentées. |

Le sélecteur s'appuie sur l'indicateur `UHDRIN` enregistré sur chaque ligne : un changement de *Direction* sur un modèle ne reclasse pas les lignes historiques, le résultat reste donc stable dans le temps. Sur une ligne reçue, les colonnes du tiers lisent le fournisseur (`AccountingSupplierParty`) et non le client. Le cycle de vie et les colonnes sont par ailleurs identiques ; la fenêtre de facture connaît le sens de chaque facture et ne propose que ce qui lui correspond — les actions vendeur sur une facture émise, les statuts de l'acheteur sur une facture reçue (voir [Positionner un statut](./invoice-actions.md#set-status)).

### Exclure les erreurs revues \{#exclude-reviewed\}

La case à cocher **Exclure les erreurs revues**, à côté du sens, masque les lignes déjà marquées revues qui restent dans un statut en erreur (groupes `errorTech` / `errorBusiness` du [modèle des statuts](../configuration/system/statuses.md)) : la liste ne garde que les erreurs que personne n'a encore regardées. Les lignes revues dans tout autre statut restent affichées. La case est cochée par défaut ; une liste ouverte depuis un tableau de bord ([Synthèse](./billing-overview.md), [Statistiques](./statistics.md), [Exploitation](./dashboard.md#exclude-reviewed)) reprend le choix du tableau de bord. L'endpoint `GET /api/invoices` accepte le même filtre avec `excludeReviewedErrors=true`.

### Étapes \{#status-by-stage\}

La rangée des étapes regroupe les statuts de la période dans les cinq étapes du tableau de bord [Statistiques](./statistics.md#stages) — **À corriger**, **Décision à prendre**, **En traitement**, **Sur la plateforme**, **Terminées** — plus **Autres** quand un statut hors de ces groupes a des factures. Chaque étape est une pastille avec sa couleur et son nombre pour la période, le sens et le choix *Exclure les erreurs revues*.

| Geste | Effet |
|---|---|
| Clic sur le nom de l'étape | Filtre la liste sur tous les statuts de l'étape. |
| Clic sur la flèche **▾** | Permet de choisir certains statuts de l'étape, chacun avec son nombre. |

Un clic depuis un tableau de bord (une file, une étape, un statut) ouvre la liste avec les statuts correspondants déjà choisis.

### Filtres avancés \{#advanced-filters\}

Le panneau pliable **Filtres avancés** présente chaque colonne filtrable — numéro, type et société du document, tiers, type de transaction, marque de revue, statut, type de facture, activité, code motif, indicateur d'envoi à la PA… — avec son opérateur : valeurs incluses ou exclues, vide ou non vide, contient ou égal. **Exécuter** les applique ; NomaUBL filtre et compte de son côté, le total reste donc celui de NomaUBL.

#### Filtres sur une liste \{#list-filters\}

Une colonne adossée à une liste de valeurs (statut, type de transaction, indicateur d'envoi à la PA…) accepte **plusieurs valeurs à la fois**, avec un opérateur :

| Opérateur | Lignes conservées |
|---|---|
| **inclure** *(par défaut)* | La valeur fait partie des valeurs choisies. |
| **exclure** | La valeur ne fait partie d'aucune des valeurs choisies. |
| **est vide** | Le champ n'a pas de valeur. Aucune valeur à choisir. |
| **n'est pas vide** | Le champ a une valeur, quelle qu'elle soit. Aucune valeur à choisir. |

*inclure* avec trois statuts renvoie l'union des trois ; *exclure* renvoie toutes les autres lignes. Une [vue enregistrée](./saved-views.md) conserve l'opérateur avec les valeurs.

---

## Liste des factures \{#list\}

Le tableau présente une ligne par facture, le numéro de document le plus récent en premier ; un clic sur un en-tête de colonne trie sur cette colonne.

L'écran s'ouvre sur **la vue de liste `invoices`** des [Vues de liste](../configuration/list-views.md) : ses colonnes dans leur ordre, leurs titres et leurs largeurs, son tri, ses listes de valeurs affichées sous la forme `code · libellé`. La vue est lue dans NomaUBL à l'ouverture de l'écran (et gardée cinq minutes) ; une [vue enregistrée](./saved-views.md) propre à l'utilisateur l'emporte toujours, et quand NomaUBL est injoignable, l'écran s'ouvre sur ses colonnes par défaut.

Le statut s'affiche sous forme de pastille colorée d'après les groupes de statuts de NomaUBL : rouge pour une erreur ou un refus, orange pour ce qui attend une correction, bleu pour ce qui est en cours, vert pour ce qui est approuvé ou terminé.

### Colonnes par défaut

| Colonne | Description |
|---|---|
| **DOC** / **DCT** / **Société** | Les clés de la facture : numéro, type et société du document, le type et la société avec leur libellé. |
| **Numéro UBL** | Le numéro de facture tel qu'il figure dans le document UBL généré. |
| **Date émission** | BT-2 de l'UBL. |
| **Mise à jour** | Dernière modification dans NomaUBL, avec l'heure. |
| **Code tiers** / **Tiers** | La contrepartie : le client sur une vente, le fournisseur sur un achat. |
| **Type doc.** | Le type de transaction (B2B, B2C, B2G…) avec son libellé. |
| **Total HT** / **Total TTC** | Totaux hors taxes et toutes taxes comprises. |
| **Suivi** | La marque de revue — *En attente* (en attente du service client) ou *Traité*. Elle s'allume quand la ligne demande l'attention d'un opérateur : un statut que le traitement n'a pas pu résoudre seul, une modification manuelle signalée à l'enregistrement, ou un système aval qui demande un nouveau contrôle. Elle s'allume aussi pour une facture **Déposée (200) avec le motif `NON_TRANSMISE`** : ce n'est pas une erreur, mais le destinataire n'a aucune adresse de réception active et l'opérateur doit la lui faire parvenir lui-même. Une facture **corrigée à la main** — enregistrée depuis l'éditeur de facture ou réparée par *Corriger le destinataire* — passe à *Traité* dès que la validation qui suit ne relève aucune erreur, quel que soit son statut. |
| **Statut** | Pastille de statut — code et libellé, colorée selon son groupe. |
| **Type facture** | Le code type UBL (380 facture commerciale, 381 avoir…). |
| **Pays** | Code ISO 3166 à deux lettres de la contrepartie (`FR`, `DE`, `BE`, `US`…), relevé dans l'UBL à l'insertion — pays de l'acheteur sur une vente, du fournisseur sur un achat. Il détermine le groupe de pays utilisé par la page [Déclaration de TVA](./vat-declaration.md). |
| **Code activité** | L'activité enregistrée à l'intégration (Magasins, Centrale…). |
| **Échéance** | La date d'échéance enregistrée à l'intégration. |
| **Code motif** / **Motif** / **Code action** / **Action attendue** | Le motif de refus et l'action attendue renvoyés par la plateforme, le cas échéant. |
| **Envoi PA** | Destination de la facture : *À transmettre à la PA*, *Non destinée à la PA* ou *En attente de revue avant envoi*. |

Les colonnes s'ajoutent, se retirent ou se renomment dans la vue de liste `invoices` ([Vues de liste](../configuration/list-views.md)) ; le bouton **Colonnes** de la grille les affiche ou les masque pour l'utilisateur.

### Pagination par NomaUBL \{#paging\}

La liste lit **500 factures par page** et demande la suite à NomaUBL : toutes les factures restent accessibles, le total est celui que compte NomaUBL, et un tri porte sur l'ensemble des factures de NomaUBL — pas seulement sur les lignes affichées. Les outils de la grille — recherche, regroupement, colonnes, export, graphique des lignes — portent sur la page lue.

### Ouvrir une facture

Un clic sur une ligne ouvre la [fenêtre de facture](./invoice-detail.md) par-dessus la liste, avec les boutons précédente / suivante pour parcourir les lignes dans l'ordre de la liste. **Retour** ramène à la liste telle qu'elle a été laissée.

---

## Actions sur les factures cochées \{#selection-actions\}

Cocher des factures fait apparaître au-dessus de la liste un bouton par action, chacun comptant les factures cochées que NomaUBL accepterait :

| Bouton | Proposé pour | Déroulement |
|---|---|---|
| **Renvoyer** | Les factures que NomaUBL peut renvoyer | Après confirmation, une fenêtre suit la tâche de NomaUBL : traitées, réussies, en échec. **Annuler** arrête avant la facture suivante (celles déjà envoyées le restent) ; **Continuer en arrière-plan** laisse la tâche se poursuivre et prévient l'utilisateur à la fin. |
| **Marquer revues** | Les factures en erreur technique ou métier | Elles quittent les erreurs à traiter. Le message indique combien ont été marquées et combien sont restées telles quelles (plus en erreur). |
| **Retraiter** | Les factures déposées (200) ou en échec de validation (9905), sur un modèle qui le permet | Après confirmation, le traitement de NomaUBL est suivi dans une fenêtre ; **Continuer en arrière-plan** le laisse se poursuivre. |

La liste est relue à la fin de l'action. Chaque bouton demande sa clé dans le rôle NomaUBL de l'utilisateur — `invoice.resend` pour *Renvoyer* et *Retraiter*, `invoice.review` pour *Marquer revues* — voir [Accès](#access).

### Marquer revues \{#mark-reviewed\}

Le service client marque comme **revues** les factures en erreur qu'il a prises en charge : elles sortent des comptages et des listes d'erreurs tant que *Exclure les erreurs revues* est cochée. La facture garde son statut.

- **Depuis la liste** — cocher les factures, puis **Marquer revues**. Une confirmation précise qu'elles *quittent les erreurs à traiter* ; seules les factures encore en erreur sont marquées.
- **Depuis la fenêtre de facture** — **Corriger → Marquer revue** pose la marque, **Corriger → Retirer la marque de revue** la retire et fait revenir la facture parmi les erreurs à traiter, chaque fois après confirmation. Une pastille *Revue* s'affiche à côté du numéro tant que la marque est posée.

Les deux demandent l'action *Marquer comme traitée* (`invoice.review`) dans la page [Rôles](../configuration/security/roles.md). La marque est la colonne **Suivi** (`UHALRTPSD`).

### Renvoi groupé \{#bulk-resend\}

**Renvoyer** envoie toute la sélection vers la [Plateforme Agréée](../configuration/system/einvoicing.md) en une seule action, une facture après l'autre, dans la fenêtre de progression (compteurs en direct, *Annuler*, *Continuer en arrière-plan*). Le bouton ne compte et n'envoie que les factures cochées renvoyables selon les [règles de renvoi](#resend-reprocess-rules) — ni type de document *Ne pas envoyer*, ni *Échec de validation* (`9905`), ni statut déjà traité par la plateforme. Une telle ligne reste cochable pour un retraitement ou un marquage. Le serveur applique les mêmes règles à chaque facture du lot.

### Retraiter \{#reprocess\}

**Retraiter** apparaît quand les lignes cochées comprennent des factures à retraiter. Le retraitement est une **réimpression** : pour une facture **déposée sans être transmise** par la plateforme (statut 200, motif `NON_TRANSMISE`), il régénère le PDF / XML lisible et le fichier UBL à partir de la source archivée lors du premier traitement (le XML source d'un document à source XML, le XML issu de la conversion d'un document à source PDF), dans les dossiers de sortie et d'éclatement. Rien ne change en base et l'UBL n'est pas revalidé : la facture électronique enregistrée, y compris une correction ultérieure par *Corriger le destinataire*, reste la référence, et ses résultats de validation sont conservés. La facture garde son statut, une entrée *Retraitement* est ajoutée à son historique, rien n'est renvoyé à la plateforme, et chaque facture n'est retraitée qu'une fois. Seules les factures d'un document où **Allow reprocess** est activé (un document à source XML ou PDF — voir [Documents](../management/documents.md)) sont concernées ; les autres sont ignorées dans la sélection. Le même traitement est disponible depuis le [Tableau de bord IT](tech-dashboard.md#to-reprocess) et la ligne de commande.

La sélection couvre aussi les **échecs de validation** : une facture en *Échec de validation* (`9905`) sur un modèle où **Allow full reprocess** est activé est **retraitée en totalité** — enrichissement interrogé de nouveau, UBL régénéré, validé et envoyé à la PA selon les réglages du modèle et du type de document ; l'historique est conservé et un nouveau cycle démarre. La fenêtre de facture propose le même retraitement complet par **Corriger → Retraiter en totalité** sur une `9905`.

Plusieurs factures sont retraitées en **un lot par modèle**, en arrière-plan avec son journal en direct : leurs sources sont déposées dans un dossier de travail, le réglage global *Max threads* limite le parallélisme et une facture n'est jamais traitée deux fois. Une facture seule est toujours traitée à part.

---

## Règles de renvoi et de retraitement \{#resend-reprocess-rules\}

Le serveur applique ces règles à chaque renvoi et à chaque retraitement, quel qu'en soit le point de départ : fenêtre de facture, sélection dans la liste, cartes du [Tableau de bord IT](tech-dashboard.md#send-failed), tâche de [relance automatique](../sync/scheduled-jobs/auto-retry.md), ligne de commande ou [API](/nomaubl/api-reference).

### Renvoi — l'UBL enregistré redéposé sur la PA

| Condition | Règle |
|---|---|
| **Statut** | Accepté pour tout statut interne `99xx` sauf `9905`, `9911` et `9913` : `9900`, `9901`, `9902`, `9903`, `9904`, `9906`, `9907`, `9912`… Refusé pour `9905` (*Échec de validation*) : un UBL en échec de validation n'est jamais envoyé — corriger d'abord la facture (modification, Corriger le destinataire) ou lancer un retraitement complet. Refusé pour tout statut standard de la plateforme — tout code numérique qui ne commence pas par `99` (`1`, `8`, `10`, `43`, `45`, `48`, `200`, `213`…) — ainsi que pour `9911` / `9913`, étapes déjà acceptées par la plateforme. |
| **Motif** | Non contrôlé. |
| **Type de document** | Refusé quand l'indicateur d'envoi du [type de document](../configuration/system/document-types.md) est *Ne pas envoyer* (`FEEV10` = `2`). |
| **UBL enregistré** | Refusé quand l'en-tête de la facture ne contient aucun UBL. |
| **Utilisateur** | Action *Renvoyer à la PA* (`invoice.resend`) sur la page [Rôles](../configuration/security/roles.md), et facture visible par l'utilisateur. |
| **Endpoint** | L'endpoint d'envoi du connecteur — pour une autofacture, son endpoint `import-selfbilled` quand il est défini, comme lors du premier envoi (fenêtre de facture comme renvoi groupé). |

La fenêtre de facture ne propose **Plateforme → Renvoyer à la plateforme** que si le serveur l'accepterait : utilisateur sans la permission, type de document *Ne pas envoyer*, `9905` ou statut déjà traité par la plateforme l'écartent. Un appel passé malgré tout (API, ligne de commande) se termine par *Validation failed (status 9905) — correct the invoice before resending* ou *Already processed by the PA (status …) — resend refused*.

Un renvoi groupé — **Renvoyer** sur une sélection, **Tout renvoyer** sur le tableau de bord, une tâche de relance automatique — sélectionne les factures (par statut pour le tableau de bord et la relance automatique : `9904` par défaut, ou une liste comme `9904,9907`), puis applique les mêmes règles à chaque facture.

La seule exception à cette protection est la réparation [Corriger le destinataire](./invoice-detail.md#fix-buyer) d'une facture *Rejetée* (`213`) pour un motif d'adressage (`ADR_ERR`, `REJ_ADR`, `DEST_INC`), avec son option *Renvoyer à la plateforme si la validation passe*.

### Retraitement — deux variantes, choisies d'après le statut

| Variante | Statut | Motif | Réglage du document | Renouvelable |
|---|---|---|---|---|
| **Réimpression** — PDF et XML régénérés, rien d'écrit en base, aucun envoi | `200` | `NON_TRANSMISE` (exactement) | *Allow reprocess* = `Y` | Non — une seule fois : le marqueur `9912` laissé par la première réimpression bloque la suivante. |
| **Retraitement complet** — régénération avec un nouvel appel à l'enrichissement, validation, puis envoi si les réglages le prévoient | `9905` | Non contrôlé | *Allow full reprocess* = `Y` | Oui |

Les deux variantes demandent aussi :

- que le document enregistré sur la facture (`UHTMPL`) existe toujours ;
- que ce document ait une source **XML** ou **PDF** — un document à source UBL ne se retraite pas.

L'indicateur d'envoi du type de document n'entre pas en compte : un retraitement n'envoie jamais rien de lui-même.

:::info[Tout autre statut]
Une facture hors de ces règles — une `9904` pour une réimpression, un statut standard de la plateforme pour un renvoi — ne peut évoluer que par **Positionner un statut**. Une `9905` se corrige, puis se valide de nouveau à l'enregistrement ou au retraitement complet.
:::

### Nouvelle exécution de la source \{#source-rerun\}

Une source livre souvent la même facture une seconde fois : un job JD Edwards relancé, un fichier déposé deux fois dans un dossier surveillé, une récupération qui reprend le même document. Avant de la traiter, le serveur consulte la facture déjà enregistrée sous les mêmes clés (DOC, DCT, société) :

| Facture déjà enregistrée | Effet de la nouvelle exécution |
|---|---|
| Traitée par la plateforme — tout statut standard de la plateforme, `9911`, `9913` | Ignorée. **Remplacement** = *Y – Remplacer l'existant* est refusé aussi : rien n'écrase une facture que la plateforme a traitée. |
| Envoyée, en attente de la plateforme — `9903` *Envoi à la PA*, `9906` *En attente de traitement par la PA* | Ignorée, sans nouvel envoi : la plateforme la recevrait deux fois. |
| Jamais parvenue à la plateforme — tout autre statut interne `99xx` : créée ou validée (`9900`–`9902`), `9904` *Échec d'envoi à la PA*, `9905` *Échec de validation*, `9907` *Échec d'import par la PA*… | Traitée de nouveau et envoyée selon les paramètres, quelle que soit la valeur de **Remplacement**. |
| Type de document réglé sur *Ne pas envoyer* | **Remplacement** décide : *N – Ignorer les doublons* la laisse en l'état, *Y – Remplacer l'existant* la remplace. |

Une facture ignorée est signalée à deux endroits : dans le journal de l'exécution (`document already sent, awaiting the platform — skipped, not sent again`, avec les clés) et par un avertissement sur la facture (*Document déjà envoyé, en attente de la plateforme — ignoré (renvoi : Renvoyer à la PA)*). Un vrai renvoi reste possible depuis la fenêtre de facture (**Plateforme → Renvoyer à la plateforme**), dans le respect des [règles de renvoi](#resend-reprocess-rules) ci-dessus.

:::info[Plateformes qui reçoivent une facture en deux appels]
Certaines plateformes reçoivent une facture en deux appels : le fichier est d'abord déposé, puis soumis (un endpoint enchaîné par **Then endpoint**, voir [Chaînage d'endpoints](../configuration/api-connectors.md#endpoint-chaining)). Si le second appel échoue, ou si la première réponse ne contient pas l'identifiant à transmettre, l'envoi échoue : la facture passe en `9904` *Échec d'envoi à la PA* avec la cause, et peut être renvoyée.
:::

---

## Détail et actions

- [Détail d'une facture](./invoice-detail.md) — la fenêtre ouverte par un clic sur une ligne : chiffres clés, actions regroupées par usage, onglets Résumé, Lignes, TVA, Notes, Historique, Constats et le PDF à côté.
- [Actions sur une facture](./invoice-actions.md) — *Positionner un statut* (sur la plateforme sous forme de CDAR, ou dans la base de NomaUBL), *Paiement encaissé*, *Envoyer le PDF*, l'éditeur de facture (création, modification, copie) et la confirmation de renvoi.
- [Facturation](./invoicing.md) — nouvelles factures créées à partir d'un modèle, articles, carnet d'adresses, factures fournisseurs saisies à la main, envoi à l'ERP.

---

## Accès \{#access\}

| Rôle | Ce qu'il donne sur E-Invoicing |
|---|---|
| **Lecteur de la facturation électronique** | La liste, la fenêtre de facture, le PDF, et ce qui ne fait que lire : *Télécharger l'UBL*, *Valider l'UBL*. |
| **Opérateur de la facturation électronique** | + les actions sur une facture et sur une sélection, l'éditeur de facture. |
| **Administrateur de la facturation électronique** | + *Supprimer*, et la suppression d'un événement de l'historique. |

**Lecteur – toutes applications** lit la liste et la fenêtre de facture comme le lecteur de la facturation électronique. Chaque action n'est proposée que si le rôle NomaUBL de l'utilisateur accorde aussi sa clé (`invoice.resend`, `invoice.review`, `invoice.create`, `invoice.status.pa` / `invoice.status.db`, `invoice.download`, `invoice.validate`…), et NomaUBL la contrôle à nouveau de son côté — voir [Rôles](../configuration/security/roles.md). Un utilisateur ne voit que les sociétés et les sens que son rôle NomaUBL autorise.

---

## Conseils & bonnes pratiques

- **Commencer par la période.** Les 30 derniers jours sur la date de mise à jour conviennent au contrôle du matin ; passer à la date d'*émission* pour la clôture mensuelle. Les autres filtres s'appliquent en plus.
- **Les étapes sont le filtre le plus rapide.** *À corriger* et *Décision à prendre* avec un nombre non nul sont en général le bon point de départ pour traiter les exceptions ; la flèche restreint l'étape à un seul statut. Cocher ensuite : *Renvoyer* ou *Marquer revues* traite toute la sélection.
- **Le cycle de vie (onglet Historique) est la source de vérité.** Il enregistre tous les statuts traversés, avec messages, motifs de refus et actions attendues — c'est l'endroit pour instruire un litige ou retrouver une décision côté PA.
- **Utiliser le menu Plateforme.** Les actions vendeur proposées sur `205` / `206` / `207` / `208` / `210` / `213` / `9904` / `9907` sont les étapes recommandées par la plateforme, en un clic quand le connecteur est configuré.
- **N'écrire un statut dans la base qu'en cas de besoin.** Un statut écrit dans la seule base de NomaUBL désynchronise le dossier local de la PA. À réserver aux nettoyages après restauration de sauvegarde ou aux statuts que le suivi du cycle de vie ne récupère pas.
- **Modifier, puis enregistrer** est la méthode standard pour corriger une facture : l'enregistrement réécrit l'UBL, le valide de nouveau et le redépose sur la PA selon le paramétrage.
- **Utiliser Copier pour la facturation récurrente**, ou un [modèle de facture](./invoicing.md#templates) : toutes les parties, les lignes et la TVA sont remplies ; seuls le numéro, les dates et les écarts restent à saisir.
