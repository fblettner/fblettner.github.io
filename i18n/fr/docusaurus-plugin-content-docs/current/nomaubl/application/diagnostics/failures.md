---
title: Échecs
description: "L'écran Échecs du diagnostic de NomaUBL présente tous les échecs de la période sous une même forme — constats de validation, rejets de la plateforme, échecs d'envoi et d'import, échecs de traitement par fichier, exécutions de tâches en échec —, non résolus seulement par défaut, regroupés par jour, chacun ouvrant le détail de l'erreur et menant à la facture, au journal du fichier, à l'exécution de la tâche ou aux événements de la règle."
keywords: [NomaUBL, échecs, diagnostic, erreurs de validation, rejet PA, échec d'envoi, échec d'import, échec de traitement, échec de tâche, non résolus, dépannage, JD Edwards, SAP, NetSuite, ERP personnalisé]
---

# Échecs

L'écran **Échecs** du [Diagnostic](./overview.md) répond à une question : *qu'est-ce qui a échoué, et est-ce encore ouvert ?* Il lit les tables où les échecs sont enregistrés — constats de validation, événements du cycle de vie aux statuts d'erreur, lignes par fichier du journal de traitement, exécutions des tâches — et les présente **dans une seule liste, avec les mêmes colonnes**, du plus récent au plus ancien.

Accès : **IT → Diagnostic → Échecs**. L'écran s'ouvre sur les 30 derniers jours.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 418" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="dgf-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="dgf-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="dgf-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="dgf-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="378" rx="14" fill="url(#dgf-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Échecs</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Tous les échecs de la période dans une seule liste, quelle que soit leur origine : validation, rejet, envoi, traitement, tâche.</text>
  <rect x="240" y="80" width="128" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="94.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">30 derniers jours ▾</text>
  <rect x="380" y="86" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M382.5,91.5 L384.8,93.8 L388.8,89" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="397" y="95" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Non résolus seulement</text>
  <rect x="240" y="114" width="53" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="266.5" y="126.2" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Tous 50</text>
  <rect x="299" y="114" width="83" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="340.5" y="126.2" fill="#94a3b8" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Validation 38</text>
  <rect x="388" y="114" width="58" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="417.0" y="126.2" fill="#94a3b8" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Échec 10</text>
  <rect x="452" y="114" width="53" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="478.5" y="126.2" fill="#94a3b8" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Rejet 2</text>
  <rect x="240" y="142" width="300" height="236" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="160" fill="#94a3b8" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Hier</text>
  <text x="528" y="160" fill="#64748b" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">13</text>
  <rect x="248" y="168" width="284" height="38" rx="7" fill="rgba(74,158,255,0.08)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="256" y="179" width="72" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="292.0" y="190.2" fill="#f87171" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Rejet</text>
  <text x="338" y="184" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">FA-2026-00123</text>
  <text x="338" y="198" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Hier, 10:21 · invoices</text>
  <rect x="248" y="212" width="284" height="38" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="256" y="223" width="72" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="292.0" y="234.2" fill="#fb923c" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Échec</text>
  <text x="338" y="228" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">FA-2026-00118</text>
  <text x="338" y="242" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Hier, 10:21 · invoices</text>
  <rect x="248" y="256" width="284" height="38" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="256" y="267" width="72" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="292.0" y="278.2" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Validation</text>
  <text x="338" y="272" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">FA-2026-00117</text>
  <text x="338" y="286" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Hier, 10:20 · credit_notes</text>
  <rect x="248" y="300" width="284" height="38" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="256" y="311" width="72" height="16" rx="8.0" fill="rgba(168,85,247,0.18)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="292.0" y="322.2" fill="#c084fc" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Tâche</text>
  <text x="338" y="316" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">Récupération des statuts</text>
  <text x="338" y="330" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Hier, 06:00</text>
  <rect x="550" y="142" width="410" height="236" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="562" y="162" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="ui-monospace, monospace">FA-2026-00123</text>
  <rect x="562" y="170" width="40" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="582.0" y="181.2" fill="#f87171" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Rejet</text>
  <rect x="606" y="170" width="49" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="630.5" y="181.2" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Rejetée</text>
  <rect x="562" y="194" width="107" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="615.5" y="208.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Ouvrir la facture</text>
  <rect x="675" y="194" width="132" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="741.0" y="208.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Demander à l'assistant</text>
  <rect x="562" y="226" width="92.0" height="38" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="570" y="240" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DOC</text>
  <text x="570" y="256" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">1042</text>
  <rect x="660.0" y="226" width="92.0" height="38" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="668.0" y="240" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SOCIÉTÉ</text>
  <text x="668.0" y="256" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">00001</text>
  <rect x="758.0" y="226" width="92.0" height="38" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="766.0" y="240" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MODÈLE</text>
  <text x="766.0" y="256" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">invoices</text>
  <rect x="856.0" y="226" width="92.0" height="38" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="864.0" y="240" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NIVEAU</text>
  <text x="864.0" y="256" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Erreur</text>
  <text x="562" y="284" fill="#4a9eff" fontSize="8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">MESSAGE</text>
  <text x="562" y="298" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">REJ_SEMAN — adresse électronique de l'acheteur inconnue de l'annuaire</text>
  <rect x="20" y="74" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="89" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Période, non résolus</text>
  <text x="30" y="102" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">écarte ce qui a été repris</text>
  <line x1="200" y1="91.0" x2="240" y2="91" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgf-arrow)"/>
  <rect x="20" y="130" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="145" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une pastille par type</text>
  <text x="30" y="158" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">avec son nombre</text>
  <line x1="200" y1="147.0" x2="240" y2="123" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgf-arrow)"/>
  <rect x="20" y="190" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="205" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Regroupés par jour</text>
  <text x="30" y="218" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">les plus récents d'abord</text>
  <line x1="200" y1="207.0" x2="248" y2="160" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgf-arrow)"/>
  <rect x="1000" y="180" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="195" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Les suites</text>
  <text x="1010" y="208" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">facture, journal, exécution, règle</text>
  <line x1="1000" y1="197.0" x2="807" y2="205" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgf-arrow)"/>
  <rect x="1000" y="280" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="295" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">L'échec</text>
  <text x="1010" y="308" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">message, niveau, règle</text>
  <line x1="1000" y1="297.0" x2="948" y2="294" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgf-arrow)"/>
</svg>

---

## Les types d'échec

| Type | Lu dans | *Concerne* affiche |
|---|---|---|
| **Validation** | Les constats de validation de la facture (XSD, Schematron, règles maison). | Numéro de facture |
| **Rejet** | Les événements du cycle de vie dans un statut du groupe *errorBusiness* — par défaut refusée, en litige, suspendue, approuvée partiellement, erreur de routage. | Numéro de facture |
| **Échec** | Les événements du cycle de vie dans un statut du groupe *errorTech* — par défaut rejetée (`213`), échec d'envoi, échec de validation, échec d'import. | Numéro de facture |
| **Traitement** | Les lignes par fichier du journal de traitement terminées en erreur. | Nom du fichier |
| **Tâche** | Les exécutions en échec d'une [tâche planifiée](../../sync/scheduled-jobs/overview.md). | Nom de la tâche |

Les groupes de statuts proviennent du [catalogue des statuts](../../configuration/system/statuses.md) : un statut ajouté à *errorTech* ou *errorBusiness* apparaît ici sans autre réglage.

---

## Lire les échecs \{#reader\}

L'écran s'ouvre en vue **Lecture** : les échecs regroupés par **jour**, du plus récent au plus ancien ; des pastilles les comptent par **type** (et selon qu'ils sont résolus, quand *Non résolus seulement* est désactivé). Chaque carte indique ce que concerne l'échec, sa date et son document. L'échec choisi se lit à droite — son type, le statut de la facture, ses informations clés et son message —, avec les actions de la ligne au-dessus.

La vue **Tableau** présente les mêmes échecs en grille :

| Colonne | Description |
|---|---|
| **Le** | Date et heure du constat ou de l'événement. |
| **Type** | L'un des cinq types ci-dessus. |
| **Concerne** | Numéro de facture, nom de fichier ou nom de tâche. |
| **DOC** / **DCT** / **Société** / **Numéro de facture** | La facture, pour les types liés à une facture. |
| **Fichier** | Le fichier, pour un échec de traitement. |
| **Tâche** | La tâche, pour l'échec d'une tâche. |
| **Modèle** | Le document auquel appartient l'échec. |
| **Statut** | Statut actuel de la facture. |
| **Niveau** | Gravité du constat ou de l'événement. |
| **Règle** | Identifiant de la règle de validation, s'il y en a une. |
| **Message** | Le message d'erreur. |
| **Résolu** | Si l'échec a été résolu depuis. |

Un échec ouvre son **Détail de l'erreur** — tous les champs ci-dessus dans une même fiche. Le menu de la ligne mène à la suite : *Ouvrir la facture*, *Journal de traitement de ce fichier*, *Son exécution dans les tâches planifiées*, *Les événements de cette règle*, *Demander à l'assistant* — voir [Suivre une erreur](./overview.md#diagnostics-menu).

---

## Non résolus seulement \{#unresolved\}

**Non résolus seulement**, en haut de l'écran, est activé par défaut. Il écarte les échecs que la facture, le fichier ou la tâche ont depuis dépassés : la facture a quitté les statuts d'erreur ou a évolué depuis le statut de l'événement, ou une exécution réussie plus récente existe pour le fichier ou la tâche.

Les échecs sont lus page par page et restent du plus récent au plus ancien — voir [Pagination de NomaUBL](./overview.md#diagnostics-paging).

---

## Accès

Les rôles lecteur, opérateur et administrateur de la facturation électronique, ainsi que le rôle développeur, consultent les échecs. Voir [Rôles](../../configuration/security/roles.md).

---

## Conseils & bonnes pratiques

- **Le consulter chaque matin avec Non résolus seulement activé.** Ce qui reste demande une intervention.
- **Désactiver Non résolus seulement pour auditer une période.** Les échecs résolus montrent la fréquence de retour d'une règle ou d'une panne de plateforme.
- **Suivre le menu de la ligne.** La fenêtre de la facture porte la correction (modifier, corriger l'acheteur, renvoyer, retraiter) ; le journal de traitement explique l'échec d'un fichier ; l'exécution de la tâche montre ce qu'elle a écrit.
