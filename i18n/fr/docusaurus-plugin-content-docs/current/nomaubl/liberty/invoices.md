---
title: Factures et documents dans Liberty
description: "E-Invoicing et E-Documents de NomaUBL dans Liberty : la liste ouverte sur la vue de liste de NomaUBL, paginée par NomaUBL avec sa période, son sens et ses étapes, les actions sur les factures cochées suivies dans une fenêtre, la fenêtre de facture (parcours des lignes, PDF à côté, actions regroupées, historique et constats en listes) et l'éditeur de facture."
keywords: [NomaUBL, Liberty, facturation électronique, factures, E-Documents, étapes, actions de sélection, renvoi, retraitement, marquer revue, fenêtre de facture, éditeur de facture, positionner un statut, corriger le destinataire, PDF, JD Edwards, SAP, NetSuite, ERP spécifique]
---

# Factures et documents dans Liberty

**Au quotidien → E-Invoicing** présente les factures que NomaUBL détient, émises et reçues ; **Au quotidien → E-Documents** présente tous les documents archivés par NomaUBL, devenus facture ou non. Ce sont deux écrans Liberty construits sur les listes de NomaUBL : NomaUBL filtre, trie et compte, Liberty dessine la liste et ouvre une facture dans sa propre fenêtre.

La signification des colonnes, des statuts et des actions est documentée dans NomaUBL : [E-Invoicing](../application/invoices.md), [Détail d'une facture](../application/invoice-detail.md), [Actions sur une facture](../application/invoice-actions.md) et [E-Documents](../application/edocuments.md). Cette page décrit ce qui diffère dans Liberty.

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

## La liste des factures \{#list\}

L'écran s'ouvre sur **la vue de liste de NomaUBL** — la vue `invoices` réglée dans *Paramètres › List views* de NomaUBL : ses colonnes dans leur ordre, leurs titres et leurs largeurs, son tri, ses listes de valeurs affichées sous la forme `code · libellé` — et sur les factures **mises à jour dans les 30 derniers jours**. La vue est lue dans NomaUBL à l'ouverture de l'écran (et gardée cinq minutes) ; une [vue enregistrée](../../liberty/framework/saved-views.md) propre à l'utilisateur l'emporte toujours, et quand NomaUBL est injoignable, l'écran s'ouvre sur sa propre vue. Voir [Vues de liste](../configuration/list-views.md).

| En haut | Rôle |
|---|---|
| **Période** | Une seule période, portant sur la date de *Mise à jour*, d'*émission* ou d'*archivage*. |
| **Sens** | *Émises (ventes)*, *Reçues (achats)* ou *Émises et reçues*. |
| **Exclure les erreurs revues** | Écarte les erreurs déjà marquées revues, comme la liste de NomaUBL. |
| **Étapes** | *À corriger*, *Décision à prendre*, *En traitement*, *Sur la plateforme*, *Terminées* (et *Autres* quand elle contient des factures), chacune avec son nombre pour la période et le sens. Un clic filtre sur l'étape ; sa flèche permet de choisir certains de ses statuts. |
| **Filtres avancés** | Chaque colonne filtrable avec son opérateur : valeurs incluses ou exclues, vide ou non vide, contient ou égal. |

Le statut s'affiche sous forme de pastille colorée d'après les groupes de statuts de NomaUBL : rouge pour une erreur ou un refus, orange pour ce qui attend une correction, bleu pour ce qui est en cours, vert pour ce qui est approuvé ou terminé.

### Pagination par NomaUBL \{#paging\}

La liste lit **500 factures par page** et demande la suite à NomaUBL : toutes les factures restent accessibles, le total est celui que compte NomaUBL, et un tri porte sur l'ensemble des factures de NomaUBL — pas seulement sur les lignes affichées. Les outils de la grille (recherche, regroupement, colonnes, export, graphique des lignes) portent sur la page lue.

### Actions sur les factures cochées \{#selection-actions\}

Cocher des factures fait apparaître au-dessus de la liste un bouton par action, chacun comptant les factures cochées que NomaUBL accepterait :

| Bouton | Proposé pour | Déroulement |
|---|---|---|
| **Renvoyer** | Les factures que NomaUBL peut renvoyer | Après confirmation, une fenêtre suit la tâche de NomaUBL : traitées, réussies, en échec. **Annuler** arrête avant la facture suivante (celles déjà envoyées le restent) ; **Continuer en arrière-plan** laisse la tâche se poursuivre et prévient l'utilisateur à la fin. |
| **Marquer revues** | Les factures en erreur technique ou métier | Elles quittent les erreurs à traiter. Le message indique combien ont été marquées et combien sont restées telles quelles (plus en erreur). |
| **Retraiter** | Les factures déposées (200) ou en échec de validation (9905), sur un modèle qui le permet | NomaUBL régénère chacune depuis sa source archivée, validée et envoyée selon son paramétrage ; la fenêtre suit le traitement. |

La liste est relue à la fin de l'action. Ces boutons sont réservés aux rôles opérateur et administrateur, et chacun demande sa clé dans le rôle NomaUBL de l'utilisateur — `invoice.resend` pour *Renvoyer* et *Retraiter*, `invoice.review` pour *Marquer revues* (voir [Les actions suivent le rôle NomaUBL de l'utilisateur](./setup.md#nomaubl-rights)). **Nouvelle facture**, proposée seulement avec `invoice.create`, ouvre l'[éditeur de facture](#editor).

---

## La fenêtre de facture \{#invoice\}

Une ligne ouvre la facture dans sa propre fenêtre, par-dessus la liste. Documentation NomaUBL : [Détail d'une facture](../application/invoice-detail.md).

<svg viewBox="0 0 1200 400" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nlw-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nlw-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nlw-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nlw-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="360" rx="14" fill="url(#nlw-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <rect x="240" y="36" width="62" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="271.0" y="50.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">← Retour</text>
  <text x="314" y="51" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Factures  ›  Facture 1042RI00001</text>
  <rect x="580" y="36" width="92" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="626.0" y="50.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">‹   3 / 50   ›</text>
  <text x="240" y="86" fill="#e2e8f0" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">1042RI00001</text>
  <rect x="348" y="74" width="113" height="18" rx="9.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="404.5" y="86.2" fill="#f87171" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">9904  Échec d'envoi</text>
  <text x="471" y="87" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="511" y="87" fill="#64748b" fontSize="9.5" fontFamily="ui-monospace, monospace">JDE 1042 / RI</text>
  <rect x="240" y="98" width="450" height="24" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="114" fill="#fb923c" fontSize="9" fontFamily="system-ui, sans-serif">Motif : … · Action attendue : …</text>
  <rect x="240" y="130" width="84" height="40" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="248" y="145" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">CLIENT</text>
  <text x="248" y="162" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">ACME</text>
  <rect x="330" y="130" width="84" height="40" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="338" y="145" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">ÉMISE LE</text>
  <text x="338" y="162" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">15/11/2026</text>
  <rect x="420" y="130" width="84" height="40" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="428" y="145" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">HT</text>
  <text x="428" y="162" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">€ 1 045</text>
  <rect x="510" y="130" width="84" height="40" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="518" y="145" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">TTC</text>
  <text x="518" y="162" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">€ 1 254</text>
  <rect x="600" y="130" width="84" height="40" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="608" y="145" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">À PAYER</text>
  <text x="608" y="162" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">€ 1 254</text>
  <rect x="240" y="182" width="62" height="22" rx="5" fill="url(#nlw-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="271.0" y="196.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Modifier</text>
  <rect x="308" y="182" width="52" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="334.0" y="196.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Copier</text>
  <rect x="366" y="182" width="92" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="412.0" y="196.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Plateforme 2 ▾</text>
  <rect x="464" y="182" width="82" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="505.0" y="196.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Corriger 4 ▾</text>
  <rect x="552" y="182" width="82" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="593.0" y="196.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Fichiers 2 ▾</text>
  <rect x="640" y="182" width="27" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="653.5" y="196.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">⋯</text>
  <text x="240" y="234" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Résumé</text>
  <line x1="240" y1="242" x2="282.56" y2="242" stroke="#4a9eff" strokeWidth="2"/>
  <text x="304.56" y="234" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Lignes 3</text>
  <text x="369.12" y="234" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">TVA 1</text>
  <text x="417.72" y="234" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Notes 2</text>
  <text x="476.96000000000004" y="234" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Historique 6</text>
  <text x="562.8000000000001" y="234" fill="#f87171" fontSize="9.5" fontFamily="system-ui, sans-serif">Constats 2</text>
  <text x="638.0000000000001" y="234" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">PDF</text>
  <line x1="240" y1="243" x2="690" y2="243" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="256" width="222" height="74" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="274" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">VENDEUR</text>
  <text x="250" y="294" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Beta SARL</text>
  <text x="250" y="310" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">SIREN 123456789</text>
  <rect x="468" y="256" width="222" height="74" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="478" y="274" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">ACHETEUR</text>
  <text x="478" y="294" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="478" y="310" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">SIREN 987654321</text>
  <rect x="710" y="74" width="250" height="290" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <rect x="720" y="82" width="107" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="773.5" y="96.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Télécharger le PDF</text>
  <rect x="864" y="82" width="88" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="908.0" y="96.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Masquer le PDF</text>
  <rect x="725" y="114" width="220" height="238" rx="4" fill="#f8fafc" fillOpacity="0.9"/>
  <rect x="740" y="132" width="150" height="6" rx="2" fill="#94a3b8"/>
  <rect x="740" y="158" width="120" height="6" rx="2" fill="#94a3b8"/>
  <rect x="740" y="184" width="90" height="6" rx="2" fill="#94a3b8"/>
  <rect x="740" y="210" width="150" height="6" rx="2" fill="#94a3b8"/>
  <rect x="740" y="236" width="120" height="6" rx="2" fill="#94a3b8"/>
  <rect x="740" y="262" width="90" height="6" rx="2" fill="#94a3b8"/>
  <rect x="740" y="288" width="150" height="6" rx="2" fill="#94a3b8"/>
  <rect x="1000" y="30" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="45" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Parcourt les lignes</text>
  <text x="1010" y="58" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">précédente / suivante, flèches</text>
  <line x1="1000" y1="47.0" x2="698" y2="47" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlw-arrow)"/>
  <rect x="20" y="124" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="139" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Chiffres clés</text>
  <text x="30" y="152" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">lus dans l'UBL</text>
  <line x1="200" y1="141.0" x2="240" y2="150" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlw-arrow)"/>
  <rect x="20" y="176" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="191" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Modifier · Copier · actions</text>
  <text x="30" y="204" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Plateforme · Corriger · Fichiers</text>
  <line x1="200" y1="193.0" x2="240" y2="193" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlw-arrow)"/>
  <rect x="20" y="228" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="243" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Onglets et leurs comptes</text>
  <text x="30" y="256" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">historique, constats : une ligne</text>
  <line x1="200" y1="245.0" x2="240" y2="236" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlw-arrow)"/>
  <rect x="1000" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Le PDF à côté</text>
  <text x="1010" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">gardé tel que laissé</text>
  <line x1="1000" y1="217.0" x2="960" y2="220" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlw-arrow)"/>
</svg>

### Parcourir les lignes \{#stepping\}

La barre au-dessus de la facture indique sa position dans la liste (`3 / 50`, dans l'ordre de la liste avec ses filtres et son tri), avec les boutons précédente et suivante ; les touches fléchées font de même. Les factures se lisent l'une après l'autre sans revenir à la liste. **Retour** et le fil d'Ariane ramènent à la liste telle qu'elle a été laissée.

### En-tête et chiffres clés

Le numéro UBL, la pastille de statut (code et libellé), le client, le numéro et le type du document JD Edwards, et une pastille *Revue* quand le service client l'a marquée. Un bandeau donne **le motif** de ce statut — la raison, l'action attendue, le message de NomaUBL. En dessous, les chiffres clés lus dans l'UBL enregistré : *Client*, *Émise le*, *Échéance*, *HT*, *TVA*, *TTC*, *À payer*, *Transaction*, *Société*.

### Actions regroupées par usage \{#actions\}

| Bouton | Actions |
|---|---|
| **Modifier**, **Copier** | La facture ouverte dans l'[éditeur de facture](#editor) — corrigée, ou copiée vers une nouvelle facture. *Modifier* n'est pas proposé sur un statut que la plateforme protège. |
| **Plateforme** | *Renvoyer à la plateforme*, *Positionner un statut* (sur la plateforme ou dans la base de NomaUBL), et les actions vendeur et personnalisées de NomaUBL (une action non configurée dans NomaUBL apparaît grisée). |
| **Corriger** | *Retraiter en totalité*, *Corriger le destinataire*, *Valider l'UBL*, *Marquer revue* / *Retirer la marque de revue*. |
| **Fichiers** | *Télécharger l'UBL*, *Envoyer le PDF*. |
| **⋯** | *Supprimer*, avec tout ce que NomaUBL garde de la facture (administrateur). |

Chaque groupe ne présente que ce que NomaUBL propose sur cette facture et ce que les rôles de l'utilisateur autorisent — son rôle Liberty et son rôle NomaUBL, action par action —, chaque entrée accompagnée d'une ligne qui dit ce qu'elle fait. Une action qui modifie la facture demande d'abord une confirmation ; chacune se termine sur la réponse de NomaUBL, et une modification relit la facture.

- **Positionner un statut**, **Corriger le destinataire** et **Envoyer le PDF** attendent la réponse de NomaUBL dans leur boîte de dialogue : un refus s'y affiche, et tout ce qui a été saisi est conservé. *Positionner un statut* permet de reformuler le motif et l'action attendue avant l'envoi. *Corriger le destinataire* recherche l'entreprise à l'INSEE et propose les adresses électroniques que l'annuaire PPF détient pour son SIREN ; il indique ensuite le statut obtenu, les erreurs de validation restantes et si le renvoi a abouti.
- **Les actions vendeur et personnalisées de NomaUBL** demandent une confirmation qui liste les appels qu'elles effectuent ; le résultat donne chaque appel avec son issue.

### Onglets et PDF \{#tabs\}

*Résumé* (document, vendeur, acheteur, livraison, bénéficiaire, mandataire, paiement, remises et majorations, totaux — chacun sur une carte), *Lignes*, *TVA*, *Notes*, *Historique* et *Constats*, chaque onglet avec son nombre — celui des constats en rouge. *Historique* présente les événements du cycle de vie, un par ligne, chacun avec sa pastille de statut, son motif de refus et son action attendue ; un administrateur peut supprimer un événement (le statut de la facture suit alors le dernier événement restant). *Constats* présente les constats de validation avec leur niveau, leur règle et leur source.

**PDF** affiche le PDF lisible **à côté de la facture**, chaque partie défilant séparément, avec *Télécharger le PDF* et *Masquer le PDF* ; ce choix est conservé dans le navigateur pour la facture suivante. Sur un écran étroit, le PDF s'affiche sous les onglets.

### Le PDF le plus gros \{#largest-pdf\}

Le PDF arrive dans la page à l'intérieur de la réponse de Liberty, dans la limite fixée sur son point d'accès : **Réponse la plus grosse (Mo)** de `invoice_pdf` — et de `vat_declaration_pdf` pour la CA3 de la déclaration de TVA —, sous **Liberty Next → Données → Connecteurs → nomaubl** : 20 Mo à la livraison, vide pour aucune limite (voir [L'appel](../../liberty/framework/build/api-endpoints.md#call)). Au-delà, la page indique la taille du PDF et invite à l'ouvrir dans NomaUBL.

### L'assistant connaît la facture \{#assistant\}

Tant qu'une facture est ouverte, l'[assistant](./overview.md#assistant) de Liberty sait ce qu'il regarde : son numéro et ses clés JD Edwards (document, type, société), son statut et son motif, l'action attendue, le client, les dates, les montants et le nombre de constats. Une question sur « cette facture » n'a donc pas besoin de numéro.

---

## L'éditeur de facture \{#editor\}

*Nouvelle facture* sur la liste, *Modifier* et *Copier* sur une facture ouvrent l'éditeur de facture. Il demande un NomaUBL qui sert sa logique de facture ; sinon, il l'indique.

Liberty dessine la fenêtre : les sections à gauche, chacune résumée en quelques mots et marquée *à saisir* quand une valeur obligatoire manque, une seule section ouverte à la fois, les totaux sous la fenêtre. **Le code de NomaUBL**, chargé depuis l'environnement, fait le reste : lecture de l'UBL dans le formulaire et écriture en retour, montants des lignes, ventilation de la TVA, totaux, et ce que le *Formulaire* choisi affiche, masque, préremplit ou rend obligatoire. L'UBL enregistré est donc celui qu'écrirait l'éditeur de NomaUBL.

Les sections sont celles de NomaUBL : les clés (numéro, type et société du document — pour une nouvelle facture uniquement), l'en-tête, le vendeur (issu des [valeurs UBL par défaut](../ubl-tools/ubl-defaults/overview.md) de l'installation), le client (une société recherchée par nom, SIREN ou SIRET, et les adresses électroniques de l'annuaire), la livraison, le paiement, les remises et majorations, les notes, les lignes et leurs détails, le récapitulatif de TVA et les totaux. Une **remise sur tout le document** peut être saisie en pourcentage : une remise par taux de TVA, calculée sur les lignes de ce taux et qui suit leurs modifications.

**Enregistrer la facture** l'enregistre par NomaUBL, qui refuse une facture déjà traitée par la plateforme. L'éditeur est réservé aux rôles opérateur et administrateur.

Ce que Liberty ajoute à l'éditeur — une nouvelle facture créée vierge ou à partir d'un modèle, des lignes qui partent des articles, le client ou le fournisseur pris dans le carnet d'adresses, la section *Intégration*, les codes fiscaux et comptes de l'ERP sur les lignes, l'envoi à l'ERP à l'enregistrement, le numéro de l'ERP et la saisie des factures fournisseurs — est décrit dans [Facturer depuis Liberty](./invoicing.md).

---

## E-Documents \{#e-documents\}

L'archive, documentée dans NomaUBL : [E-Documents](../application/edocuments.md). L'écran s'ouvre sur la vue de liste de NomaUBL (`documents`, lue comme pour les factures), avec une seule période en haut, portant sur la date d'archivage ou la date du document. NomaUBL filtre, trie et compte (*500 premières sur 12 480*) ; chaque filtre a son opérateur, ainsi que *vide* / *non vide*.

Une ligne ouvre la fiche du document : **Résumé** (les champs de NomaUBL, le statut en pastille colorée), **XML source** et **UBL**, chacun affiché comme du code avec *Copier* et *Télécharger*. Le menu de la ligne propose, à qui peut l'exécuter :

| Entrée | Effet |
|---|---|
| **Changer le type de transaction** | Le type de transaction choisi dans la liste de NomaUBL ; le statut et la plateforme ne changent pas. Demande `invoice.edit-ubl` dans le rôle NomaUBL de l'utilisateur. |
| **Modifier l'UBL** | L'UBL en texte, enregistré par NomaUBL, qui le valide à nouveau : le statut et chaque constat de validation restent affichés après la fermeture de la fiche. Refusé pour une facture déjà traitée par la plateforme. Demande `invoice.edit-ubl`, comme la modification de l'onglet *UBL*. |
| **Télécharger le fichier converti** | Le fichier dans lequel le modèle convertit l'UBL (CII…). |
| **Extraire et traiter à nouveau** | Après confirmation, le document est extrait dans le dossier d'entrée de son modèle et traité à nouveau, en remplaçant ce que NomaUBL détient pour lui. Un avertissement de NomaUBL — un document déjà traité est ignoré — s'affiche comme un avertissement. |

---

## Accès

| Rôle | E-Invoicing | E-Documents |
|---|---|---|
| Lecteur de la facturation électronique | La liste, la fenêtre de facture, le PDF | La liste, la fiche, *Télécharger le fichier converti* |
| Opérateur de la facturation électronique | + les actions, les actions de sélection, l'éditeur de facture | comme le lecteur |
| Administrateur de la facturation électronique | + *Supprimer*, la suppression d'un événement de l'historique | + toutes les entrées du menu de la ligne |

Voir [Rôles](./setup.md#roles). Chaque action n'est proposée que si le rôle NomaUBL de l'utilisateur accorde aussi sa clé, et NomaUBL la contrôle à nouveau de son côté — voir [Les actions suivent le rôle NomaUBL de l'utilisateur](./setup.md#nomaubl-rights).

---

## Conseils & bonnes pratiques

- **Filtrer par étape, puis cocher.** Un clic sur une étape restreint la liste aux factures qui demandent la même action ; *Renvoyer* ou *Marquer revues* traite ensuite toute la sélection.
- **Parcourir les lignes** plutôt que revenir à la liste : les touches fléchées passent d'une facture à la suivante dans l'ordre de la liste.
- **Laisser le PDF à côté de la facture** pour contrôler une série : le choix est conservé pour la facture suivante.
