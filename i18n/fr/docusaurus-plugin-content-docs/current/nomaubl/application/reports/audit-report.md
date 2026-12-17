---
title: Rapport d'audit
description: "Auditer la facturation électronique d'une période à partir des tables NomaUBL — synthèse comparée à la période précédente, volumes, situation par statut, reste à traiter, cycle de vie et délais, erreurs et leur traitement, exploitation et contrôles de cohérence — en PDF ou en Markdown, en français ou en anglais."
keywords: [NomaUBL, rapport d'audit, audit facturation électronique, rapport de période, indicateurs, taux de dépôt, validation du premier coup, rejets, refus, reste à traiter, délais, contrôles de cohérence, contrôles d'intégrité, PDF, Markdown, JD Edwards, SAP, NetSuite, ERP personnalisé]
---

# Rapport d'audit

Le **Rapport d'audit** mesure le déroulement de la facturation électronique sur une période : combien de factures ont été traitées, déposées, approuvées, rejetées ou refusées, ce qui attend encore une action, la durée de chaque étape, les erreurs rencontrées et leur traitement. Les chiffres viennent **uniquement des tables NomaUBL** au moment de la génération ; la plateforme n'est pas interrogée.

Le rapport reste court quel que soit le volume — il ne liste aucune facture — et peut donc être transmis tel quel à une direction financière, à un auditeur ou à un comité de pilotage. Il s'applique à tout système source (JD Edwards, SAP, NetSuite ou ERP personnalisé).

Accès : **Rapports → Rapport d'audit**.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 476" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="rpa-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="rpa-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="rpa-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="rpa-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="426" rx="14" fill="url(#rpa-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <rect x="240" y="80" width="720" height="162" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Rapport d'audit</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Une période auditée depuis les tables de NomaUBL : indicateurs, volumes, statuts, erreurs.</text>
  <text x="252" y="100" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">RÉGLAGES</text>
  <rect x="837" y="88" width="111" height="22" rx="5" fill="url(#rpa-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="892.5" y="102.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Faire le rapport</text>
  <line x1="240" y1="112" x2="960" y2="112" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="132" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PÉRIODE</text>
  <rect x="252" y="138" width="130" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="262" y="152.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Mois dernier ▾</text>
  <text x="400" y="132" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DATE</text>
  <rect x="400" y="137" width="258" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="401" y="138" width="132" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="467.0" y="152.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Date de facture (BT-2)</text>
  <line x1="534" y1="142" x2="534" y2="156" stroke="#334155" strokeWidth="1"/>
  <text x="596.0" y="152.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Dernière mise à jour</text>
  <text x="672" y="132" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SENS</text>
  <rect x="672" y="137" width="172" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="673" y="138" width="62" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="704.0" y="152.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Les deux</text>
  <line x1="736" y1="142" x2="736" y2="156" stroke="#334155" strokeWidth="1"/>
  <text x="763.0" y="152.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Émises</text>
  <line x1="790" y1="142" x2="790" y2="156" stroke="#334155" strokeWidth="1"/>
  <text x="817.0" y="152.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Reçues</text>
  <text x="858" y="132" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SOCIÉTÉ</text>
  <rect x="858" y="138" width="90" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="868" y="152.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Toutes les sociétés ▾</text>
  <text x="252" y="182" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LANGUE</text>
  <rect x="252" y="187" width="123" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="253" y="188" width="62" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="284.0" y="202.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Français</text>
  <line x1="316" y1="192" x2="316" y2="206" stroke="#334155" strokeWidth="1"/>
  <text x="345.5" y="202.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">English</text>
  <text x="395" y="182" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FORMAT</text>
  <rect x="395" y="187" width="103" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="396" y="188" width="37" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="414.5" y="202.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">PDF</text>
  <line x1="434" y1="192" x2="434" y2="206" stroke="#334155" strokeWidth="1"/>
  <text x="466.0" y="202.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Markdown</text>
  <rect x="252" y="219" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="269" y="228" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Exécuter aussi les contrôles d'intégrité avec JD Edwards (plus long)</text>
  <text x="240" y="264" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">SECTIONS</text>
  <text x="240" y="282" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">8 sur 8 cochées   Toutes   Aucune</text>
  <rect x="240.0" y="292" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="250.0" y="300" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M252.5,305.5 L254.8,307.8 L258.8,303" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="267.0" y="309" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Synthèse</text>
  <text x="267.0" y="324" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Indicateurs comparés à la période précédente</text>
  <rect x="482.7" y="292" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="492.66666666666663" y="300" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M495.16666666666663,305.5 L497.46666666666664,307.8 L501.46666666666664,303" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="509.66666666666663" y="309" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Volumes</text>
  <text x="509.66666666666663" y="324" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Par activité, société, document, type</text>
  <rect x="725.3" y="292" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="735.3333333333333" y="300" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M737.8333333333333,305.5 L740.1333333333332,307.8 L744.1333333333332,303" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="752.3333333333333" y="309" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Situation par statut</text>
  <text x="752.3333333333333" y="324" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Statut courant à la génération</text>
  <rect x="240.0" y="340" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="250.0" y="348" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M252.5,353.5 L254.8,355.8 L258.8,351" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="267.0" y="357" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Reste à traiter, toutes périodes</text>
  <text x="267.0" y="372" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Ce qui reste à traiter</text>
  <rect x="482.7" y="340" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="492.66666666666663" y="348" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M495.16666666666663,353.5 L497.46666666666664,355.8 L501.46666666666664,351" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="509.66666666666663" y="357" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Cycle de vie et délais</text>
  <text x="509.66666666666663" y="372" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Étapes atteintes et délais</text>
  <rect x="725.3" y="340" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="735.3333333333333" y="348" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M737.8333333333333,353.5 L740.1333333333332,355.8 L744.1333333333332,351" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="752.3333333333333" y="357" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Erreurs et traitement</text>
  <text x="752.3333333333333" y="372" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Constats, rejets, échecs</text>
  <rect x="240.0" y="388" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="250.0" y="396" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M252.5,401.5 L254.8,403.8 L258.8,399" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="267.0" y="405" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Exploitation sur la période</text>
  <text x="267.0" y="420" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Tâches, fichiers, notifications, e-reporting</text>
  <rect x="482.7" y="388" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="492.66666666666663" y="396" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M495.16666666666663,401.5 L497.46666666666664,403.8 L501.46666666666664,399" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="509.66666666666663" y="405" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Contrôles de cohérence</text>
  <text x="509.66666666666663" y="420" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Entre les tables, en option JD Edwards</text>
  <rect x="20" y="90" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="105" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Réglages</text>
  <text x="30" y="118" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ce que couvre le rapport</text>
  <line x1="200" y1="107.0" x2="240" y2="100" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rpa-arrow)"/>
  <rect x="20" y="210" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="225" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Langue et format</text>
  <text x="30" y="238" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">PDF, ou Markdown lu ici</text>
  <line x1="200" y1="227.0" x2="252" y2="199" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rpa-arrow)"/>
  <rect x="20" y="304" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="319" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Sections en cartes</text>
  <text x="30" y="332" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Toutes / Aucune, une ligne chacune</text>
  <line x1="200" y1="321.0" x2="240" y2="324" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rpa-arrow)"/>
  <rect x="1000" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Faire le rapport</text>
  <text x="1010" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">suivi étape par étape</text>
  <line x1="1000" y1="97.0" x2="948" y2="99" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rpa-arrow)"/>
  <rect x="1000" y="218" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="233" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Option</text>
  <text x="1010" y="246" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">affichée si sa section est cochée</text>
  <line x1="1000" y1="235.0" x2="948" y2="224" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rpa-arrow)"/>
</svg>

La page présente les **Réglages**, avec **Faire le rapport**, puis les **Sections**.

| Contrôle | Description |
|---|---|
| **Période** | Le sélecteur de période, **Mois dernier** par défaut. Comparée à la période précédente de même nature : un mois au mois précédent, d'autres dates au même nombre de jours juste avant. |
| **Date** | **Date de facture (BT-2)** *(par défaut)* — une facture appartient à la période par sa date de facture — ou **Dernière mise à jour**. Statuts et montants sont toujours ceux du jour de génération. |
| **Sens** | **Les deux** *(par défaut)*, **Émises** ou **Reçues**. |
| **Société** | **Toutes les sociétés** *(par défaut)*, ou une société. |
| **Langue** | **Français** ou **English** ; par défaut, la langue de l'interface. |
| **Format** | **PDF** *(par défaut)* ou **Markdown**. |
| **Sections** | Une carte par section avec une ligne sur son contenu, toutes cochées par défaut ; l'en-tête indique le nombre (`8 sur 8 cochées`) et les liens **Toutes** / **Aucune**. Au moins une section est requise. |
| **Exécuter aussi les contrôles d'intégrité avec JD Edwards (plus long)** | Visible tant que *Contrôles de cohérence* est cochée. Exécute sur la période les contrôles paramétrés dans [Rapports d'intégrité](../../configuration/system/integrity-reports.md) et ajoute leur nombre d'écarts. Chaque contrôle interroge le système source. |
| **Faire le rapport** | Lance la génération **en arrière-plan dans NomaUBL** et la suit : la page nomme l'étape en cours (`étape — faites / total`). À la fin, le fichier est téléchargé — *Télécharger à nouveau* le garde à portée de main — et NomaUBL en garde une copie dans son dossier de rapports (`<appHome>/<env>/reports/nomaubl-audit-<date>-<heure>.pdf` ou `.md`). Un rapport Markdown s'affiche aussi dans la page. |

---

## Sections

### Périmètre

Environnement, période et période de comparaison, date de référence, sociétés, direction, date de génération et auteur, version, et les tables lues : en-tête de facture (statut et montants), archive, ventilation de TVA, cycle de vie, contrôles de validation.

### Synthèse

Les chiffres clés de la période, à côté de la période précédente et de l'écart :

| Indicateur | Signification |
|---|---|
| **Factures traitées** | Factures de la période, quel que soit leur statut. |
| **Hors envoi plateforme** | Factures dont le type de flux est réglé pour ne pas être envoyé (B2C, international… selon les [types de document](../../configuration/system/document-types.md)). |
| **Déposées sur la plateforme** | Factures dont le statut courant vient de la plateforme (`200` et suivants). Le **taux de dépôt** se calcule sur les factures **à envoyer**. |
| **Déposées mais non transmises** | `200` avec le motif `NON_TRANSMISE` : le destinataire n'est inscrit auprès d'aucune plateforme ; la facture est à remettre par un autre canal. |
| **Approuvées / complétées / payées**, **Refusées (`210`)**, **Rejetées (`213`)** | Issues de la période. |
| **À corriger et renvoyer** | `213`, `9905`, `9907`. |
| **Réponse à l'acheteur attendue** | `207`, `208`, `210`. |
| **En erreur aujourd'hui**, **En attente de la plateforme (`9906`)**, **Exclues par règle (`9914`)**, **Factures reçues** | États à la date de génération. |
| **Montants HT et TTC déposés** | Totaux BT-109 et BT-112 des factures déposées. |
| **Validées du premier coup** | Part des factures validées sans contrôle bloquant à leur premier traitement, d'après le cycle de vie. |
| **Part en statut terminal** | Parmi les factures à envoyer. |
| **Délais** | Création → dépôt et dépôt → premier statut acheteur, médiane et 90e centile. |
| **Tentatives d'envoi, renvois, taux d'échec d'envoi** | Chaque envoi se termine par un échec (`9904`) ou une prise en compte (`9906`) ; le taux d'échec mesure la disponibilité de la plateforme (HTTP 429, 503…). Les renvois comprennent les relances automatiques. |

Suit une décomposition où chaque niveau tombe juste : hors envoi, à envoyer, déposées (non transmises, en attente du statut suivant, en cours à la plateforme, approuvées, rejetées ou refusées), non déposées (échec de validation, d'envoi ou d'import, pas encore envoyées, autres). Puis les **constats** en clair : factures en erreur non vues, déposées non transmises, à corriger et renvoyer, en attente d'une réponse à l'acheteur, enveloppes de e-reporting en échec, reste à traiter toutes périodes, renvois, retraitements et corrections d'identifiants acheteur de la période.

### Volumes

L'évolution au sein de la période — par jour jusqu'à un mois, par semaine jusqu'à six mois, par mois au-delà — avec les factures, celles à envoyer, déposées et en erreur, et un graphique. Puis par **activité** (nombre, part, période précédente, écart, montants ; taux de dépôt et d'erreur dans un second tableau), par **société**, par **document**, par **type de flux** (avec son indicateur d'envoi) et par **catégorie et taux de TVA** (base et TVA).

### Situation à la date de génération

Le statut courant des factures de la période : code, libellé, groupes du catalogue, nombre, part, montant TTC ; la même lecture par **famille** (terminal, en cours, erreur technique, erreur métier, exclues, autres) avec un graphique en anneau ; puis les points d'attention (en attente de la plateforme depuis plus de 2 jours, déposées non transmises, en erreur et non vues).

### Reste à traiter, toutes périodes

Ce qui attend encore une action **quelle que soit sa date** : factures en erreur ou refusées non vues par le service client, en attente de la plateforme, déposées sans être transmises. Par statut avec le nombre de plus de 30 jours, le nombre déjà vu et le montant HT ; par société ; par ancienneté (30 jours ou moins, 31 à 90, 91 à 180, plus de 180) avec un graphique. La **Min invoice date** des [réglages e-invoicing](../../configuration/system/einvoicing.md) borne ces chiffres : les factures antérieures en sont exclues.

:::info[Ce que signifie « vue »]
Une facture est *vue* dès que le service client l'a marquée traitée dans la fenêtre de facture. Elle sort du reste à traiter même si son statut n'a pas changé (avoir émis hors NomaUBL, facture abandonnée, doublon…).
:::

### Cycle de vie et délais

Les factures de la période qui atteignent chaque étape pour la première fois — créées, validées, échec de validation, envoyées, déposées (premier statut de plateforme), reçues, approuvées, refusées, rejetées, payées — par intervalle avec un graphique ; les délais création → premier envoi, premier envoi → dépôt, création → dépôt, dépôt → premier statut acheteur (médiane et 90e centile, en jours calendaires) ; puis les compteurs d'actions : tentatives et échecs d'envoi, renvois, retraitements (`9912`), corrections d'identifiants acheteur.

### Erreurs et leur traitement

- **Contrôles de validation par règle** : source (CIUS-FR, EXT-CTC-FR, CPRO-B2G, XSD, règles NomaUBL…), règle, niveau, nombre de contrôles et de factures, exemple de message ; un graphique des règles les plus fréquentes et un tableau par source des contrôles bloquants et des avertissements. Les contrôles d'une facture retraitée sont ceux de son dernier traitement.
- **Rejets et refus de la plateforme et de l'acheteur** : statut, code et libellé du motif, événements, factures.
- **Échecs d'envoi et d'import** : les 30 messages les plus fréquents avec leur nombre.
- **Traitement** : factures ayant eu une erreur sur la période, résolues (statut sorti des statuts d'erreur), toujours en erreur mais vues, ouvertes depuis 7 jours ou moins, 8 à 30 jours, plus de 30 jours ; événements par statut ; renvois, retraitements et corrections.

### Exploitation sur la période

Ce que le serveur a fait, indépendamment de la date des factures : **exécutions des tâches planifiées** (exécutions, erreurs, durée moyenne et maximale, dernier résultat), **fichiers traités et factures intégrées** par document avec la période précédente, **notifications du portail** par règle, **enveloppes de e-reporting** par statut. Une enveloppe en échec est signalée : ses opérations ne sont pas déclarées tant qu'elle n'est pas corrigée et redéposée.

### Contrôles de cohérence

Chaque contrôle compte les factures qui ne respectent pas une règle, sur la période et toutes périodes confondues ; `0` signifie conforme.

| Contrôle | Ce qu'il détecte |
|---|---|
| Statut de plateforme sans identifiant de plateforme | L'identifiant manque quand le statut a été posé à la main ou par une récupération de statuts sans confirmation d'import. Non bloquant. |
| Facture envoyée sans UBL archivé | Une facture envoyée dont l'UBL n'est pas conservé. |
| En attente de la plateforme depuis plus de 2 jours | `9906` qui s'éternise. |
| Numéro de facture en double dans une société | Deux factures portant le même numéro. |
| Total TVA (BT-110) ≠ somme de la ventilation (BT-117) | En-tête comparé à la ventilation de TVA enregistrée. |
| Total HT (BT-109) ≠ somme des lignes (BT-131) | En-tête comparé aux lignes enregistrées. |
| Ventilation de TVA avec un montant mais sans taux (BT-119) | La facture est déclarée avec une TVA sans taux. |
| À corriger et renvoyer sans suite | `213`, `9905`, `9907` ni traités ni vus. |
| Réponse à l'acheteur attendue sans suite | `207`, `208`, `210` ni traités ni vus ; un avoir interne est obligatoire pour une facture refusée. |

Avec l'option d'intégrité, suivent les **contrôles d'intégrité SQL avec JDE** et leur nombre d'écarts ; le détail se trouve dans [Contrôles d'intégrité](./overview.md#integrite). L'ordre du cycle de vie et les événements de plateforme manquants localement sont couverts par le [contrôle quotidien du cycle de vie](../../sync/scheduled-jobs/lifecycle-checks.md).

---

## Mise en page du PDF

Même présentation que le [rapport d'implémentation](./implementation-report.md) : page de garde avec l'environnement, la période, la date, l'auteur et la version ; table des matières cliquable ; en-tête et pied de page ; notes de lecture encadrées ; graphiques tracés dans le PDF (barres par intervalle et par activité, anneau des familles de statut, étapes par intervalle, règles les plus fréquentes).

---

## Ligne de commande

```bash
java -jar nomaubl.jar -audit <configFile> [--from <yyyy-MM-dd> --to <yyyy-MM-dd>] \
     [--basis issue|update] [--kco a,b] [--direction I|R] [--lang fr|en] \
     [--format md|pdf] [--out <file>] [--date <label>] [--sections a,b,...] [--integrity]
```

Par défaut : le mois précédent, toutes les sections, en Markdown, en français. Voir [Ligne de commande](../../management/command-line.md#audit).

L'API produit le même rapport en arrière-plan : `POST /api/reports/audit/start` renvoie un identifiant de tâche, `GET /api/jobs/{id}` donne l'étape en cours, `GET /api/reports/audit/result/{jobId}` renvoie le fichier une seule fois.

---

## Accès

Les rôles lecteur, opérateur et administrateur de la facturation électronique, ainsi que le rôle *Lecteur – toutes applications*, produisent le rapport d'audit. Les chiffres couvrent toutes les sociétés, ou celle choisie. Voir [Rôles](../../configuration/security/roles.md).

---

## Conseils & bonnes pratiques

- **Le produire le premier jour ouvré du mois** pour le mois précédent : c'est exactement la période par défaut.
- **Lire le reste à traiter avec les constats.** La synthèse porte sur les factures de la période ; le reste à traiter montre ce que les périodes antérieures laissent encore ouvert.
- **Marquer vues les factures traitées hors NomaUBL.** Un avoir émis directement dans l'ERP ne change pas le statut de la facture d'origine ; la marquer vue garde un reste à traiter significatif.
- **Renseigner la Min invoice date après une mise en production.** Les factures de test ou de reprise antérieures sortent alors des chiffres toutes périodes.
- **La durée de chaque étape est écrite dans le journal serveur.** Sur une instance volumineuse, le [journal serveur](../diagnostics/server-log.md) montre la section qui prend du temps.
