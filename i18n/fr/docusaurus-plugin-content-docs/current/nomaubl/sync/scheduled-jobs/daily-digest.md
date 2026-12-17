---
title: Synthèse quotidienne
description: "NomaUBL Synchronisation → Tâches planifiées → Synthèse : un e-mail récurrent des erreurs d'intégration, de toutes les factures archivées, d'une analyse ou d'un tableau de bord enregistré de l'Explorateur, ou de la Synthèse de facturation ou des Statistiques — chaque synthèse avec son heure, sa fenêtre, ses destinataires, ses gravités et ses filtres sur colonnes, essayée sans envoi ou envoyée aussitôt."
keywords: [NomaUBL, synthèse quotidienne, rapport quotidien, erreurs d'intégration, e-mail, pièce jointe Excel, PDF, récurrent, planificateur, fenêtre, gravités, filtres sur colonnes, synthèse de facturation, statistiques, Explorateur, société, activité, centre de coûts, JD Edwards, SAP, NetSuite, ERP spécifique]
---

# Synthèse quotidienne

Une tâche **Synthèse** envoie, à heure fixe, un e-mail de ce qui s'est passé sur les derniers jours : les erreurs d'intégration avec la liste complète des événements en pièce jointe Excel, toutes les factures archivées, une analyse ou un tableau de bord enregistré de l'[Explorateur](../../application/explorer.md), ou les chiffres de la [Synthèse de facturation](../../application/billing-overview.md) ou des [Statistiques](../../application/statistics.md). Plutôt que de demander à une équipe d'ouvrir NomaUBL chaque matin, la synthèse dépose la sélection du jour dans sa boîte de réception. Plusieurs synthèses peuvent coexister pour que chaque équipe reçoive sa propre vue des mêmes données — la comptabilité pour la société `00001`, l'exploitation pour l'activité `Centrale`, l'astreinte pour tout ce qui est de gravité `FATAL`.

Accès : **Synchronisation → Tâches planifiées**, **Changer ses réglages** sur une tâche de nature *Synthèse*, ou **Nouvelle tâche → Synthèse** pour en créer une. **Enregistrer et appliquer** recharge aussitôt les planifications, sans redémarrage du serveur.

La synthèse fonctionne de la même façon quel que soit le système source — JD Edwards, SAP, NetSuite ou un ERP spécifique : les erreurs viennent de la chaîne de validation et sont enregistrées dans `F564236`.

---

## Vue d'ensemble

<svg viewBox="0 0 1320 480" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="dgs-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="dgs-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="dgs-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="dgs-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="392" rx="14" fill="url(#dgs-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Synthèse · ops-digest</text>
  <text x="240" y="78" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DESCRIPTION</text>
  <rect x="240" y="84" width="520" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="98.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Erreurs d'intégration de la nuit</text>
  <text x="240" y="126" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RAPPORT</text>
  <rect x="240" y="132" width="250" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="146.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Erreurs d'intégration ▾</text>
  <text x="240" y="174" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ADRESSES E-MAIL</text>
  <rect x="240" y="180" width="520" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="194.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">ops@example.com; it@example.com</text>
  <text x="240" y="222" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">OBJET</text>
  <rect x="240" y="228" width="520" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="242.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">NomaUBL daily digest — &#123;date&#125;</text>
  <text x="240" y="270" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">GRAVITÉS</text>
  <rect x="240" y="279" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M242.5,284.5 L244.8,286.8 L248.8,282" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="257" y="288" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">FATAL</text>
  <rect x="299.6" y="279" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M302.1,284.5 L304.40000000000003,286.8 L308.40000000000003,282" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="316.6" y="288" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">ERROR</text>
  <rect x="359.20000000000005" y="279" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="376.20000000000005" y="288" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">WARNING</text>
  <rect x="429.44000000000005" y="279" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="446.44000000000005" y="288" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">INFO</text>
  <text x="240" y="316" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FILTRES SUR COLONNES</text>
  <rect x="240" y="322" width="150" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="336.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">KCO</text>
  <rect x="398" y="322" width="120" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="408" y="336.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">00001</text>
  <rect x="530" y="322" width="128" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="594.0" y="336.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Ajouter un filtre</text>
  <line x1="776" y1="70" x2="776" y2="350" stroke="#1f2937" strokeWidth="1"/>
  <rect x="790" y="77" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M792.5,82.5 L794.8,84.8 L798.8,80" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="807" y="86" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Active</text>
  <rect x="790" y="99" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M792.5,104.5 L794.8,106.8 L798.8,102" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="807" y="108" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Envoyée même quand il n'y a rien</text>
  <text x="790" y="136" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">QUAND</text>
  <text x="790" y="158" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Chaque jour à</text>
  <rect x="970" y="145" width="70" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="980" y="159.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">06:00</text>
  <text x="790" y="184" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Seulement le jour du mois</text>
  <rect x="970" y="171" width="40" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="980" y="185.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">—</text>
  <text x="790" y="210" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Rapport sur les</text>
  <rect x="970" y="197" width="40" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="980" y="211.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">2</text>
  <text x="1016" y="210" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">derniers jours</text>
  <rect x="790" y="228" width="270" height="60" rx="10" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="802" y="248" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Chaque jour à 06:00, « Erreurs d'intégration »</text>
  <text x="802" y="262" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">sur les 2 dernier(s) jour(s) est envoyé à</text>
  <text x="802" y="276" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">ops@example.com; it@example.com.</text>
  <line x1="240" y1="362" x2="1080" y2="362" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="374" width="72" height="22" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="276.0" y="388.5" fill="#f87171" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Supprimer</text>
  <rect x="320" y="374" width="173" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="406.5" y="388.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Essayer (rien n'est envoyé)</text>
  <rect x="501" y="374" width="122" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="562.0" y="388.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Envoyer maintenant</text>
  <rect x="830" y="374" width="80" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="870.0" y="388.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Annuler</text>
  <rect x="920" y="374" width="160" height="22" rx="5" fill="url(#dgs-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1000.0" y="388.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Enregistrer et appliquer</text>
  <rect x="20" y="120" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Rapport</text>
  <text x="30" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">erreurs, factures, Explorateur…</text>
  <line x1="200" y1="137.0" x2="240" y2="143" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgs-arrow)"/>
  <rect x="20" y="190" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="205" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Destinataires</text>
  <text x="30" y="218" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">séparés par , ou ;</text>
  <line x1="200" y1="207.0" x2="240" y2="191" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgs-arrow)"/>
  <rect x="20" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Gravités · filtres</text>
  <text x="30" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">rapport des erreurs</text>
  <line x1="200" y1="307.0" x2="240" y2="300" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgs-arrow)"/>
  <rect x="1120" y="90" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="105" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Active</text>
  <text x="1130" y="118" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">et envoi même vide</text>
  <line x1="1120" y1="107.0" x2="850" y2="96" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgs-arrow)"/>
  <rect x="1120" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Quand</text>
  <text x="1130" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">chaque jour ou mois · fenêtre</text>
  <line x1="1120" y1="177.0" x2="1040" y2="158" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgs-arrow)"/>
  <rect x="1120" y="240" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="255" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">La phrase</text>
  <text x="1130" y="268" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ce que fera la tâche</text>
  <line x1="1120" y1="257.0" x2="1060" y2="258" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgs-arrow)"/>
  <rect x="20" y="430" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="445" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Essayer · Envoyer</text>
  <text x="30" y="458" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">la synthèse enregistrée</text>
  <line x1="200" y1="447.0" x2="420" y2="397" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgs-arrow)"/>
</svg>

---

## Champs de la synthèse

L'éditeur se lit comme une phrase : à gauche, le rapport, ses destinataires et son e-mail ; sur le côté, l'activation, l'heure et la fenêtre ; en dessous, la phrase qui résume le tout — *Chaque jour à 06:00, « Erreurs d'intégration » sur les 2 dernier(s) jour(s) est envoyé à ops@example.com.*

### Rapport et destinataires

| Champ | Défaut | Rôle |
|---|---|---|
| **Nom** | — | Saisi à la création de la synthèse (**Nouvelle tâche**) : lettres, chiffres, `-` et `_`. |
| **Description** | vide | Texte libre, affiché dans l'éditeur. |
| **Rapport** | Erreurs d'intégration | Ce que la synthèse rapporte. **Erreurs d'intégration** reprend les événements en échec des [Événements d'intégration](../../application/diagnostics/integration-errors.md). **Toutes les factures archivées** rapporte chaque facture archivée de la fenêtre, le classeur portant les colonnes d'[E-Documents](../../application/edocuments.md) — un extrait quotidien de l'archive. **Une analyse enregistrée (Explorateur)** et **Un tableau de bord (Explorateur)** envoient une analyse ou un tableau de bord complet. **Synthèse de facturation** et **Statistiques** envoient les chiffres d'un [tableau de bord métier](#business-dashboards). |
| **Analyse** / **Tableau de bord** | — | Avec un rapport de l'Explorateur : l'analyse ou le tableau de bord à envoyer. Il est calculé sur la fenêtre — sa propre période est remplacée — et joint à l'e-mail. |
| **Pièce jointe** | Excel | Avec un rapport de l'Explorateur ou un tableau de bord métier : **Excel** ou **PDF**, produit sur le serveur au moment de l'envoi. |
| **Adresses e-mail** | — | Une ou plusieurs adresses, séparées par `,` ou `;`. Chaque adresse reçoit le même e-mail ; créer une autre synthèse pour une autre sélection. |
| **Objet** | `NomaUBL daily digest — {date}` | `{date}` est remplacé par le jour de l'envoi. |
| **Texte** | vide | Une introduction placée au-dessus des chiffres de l'e-mail. |

### Gravités et filtres sur colonnes

Avec le rapport **Erreurs d'intégration**, **Gravités** coche `FATAL`, `ERROR`, `WARNING` et / ou `INFO` ; aucune cochée : toutes les gravités.

| Gravité | Usage |
|---|---|
| `FATAL` | Uniquement les arrêts critiques de la chaîne — en général l'astreinte. |
| `ERROR` | Le lot de production habituel — échecs Schematron, rejets de la plateforme. |
| `WARNING` | Anomalies de moindre gravité qui ne bloquent pas l'envoi. |
| `INFO` | Détaillé — synthèses de diagnostic pendant un incident. |

Avec **Erreurs d'intégration** ou **Toutes les factures archivées**, les **Filtres sur colonnes** restreignent les lignes : chaque filtre est une colonne et une valeur (**+ Ajouter un filtre**), une égalité ; ensemble, tous s'appliquent. Une colonne ne figure qu'une fois.

| Colonne | Exemple de valeur | Usage courant |
|---|---|---|
| **Société** (`KCO`) | `00001` | Une synthèse par société sur une installation multi-sociétés. |
| **Code activité** | `Magasins`, `Centrale` | Une synthèse par activité. |
| **Source** | `EN16931`, `CIUSFR`, `XSD`, `UBL`, `INTEG` | Les contrôles UBL à l'équipe des modèles, les erreurs d'intégration à l'exploitation. |
| **Règle** | `BR-CL-23`, `UBL_CREATION` | Suivre une règle précise en échec. |
| **Centre de coûts** | `100` | Une diffusion par centre de coûts. |

### Quand

| Champ | Défaut | Rôle |
|---|---|---|
| **Active** | cochée | Décochée, la synthèse est conservée mais n'est pas envoyée — utile pendant une fenêtre de maintenance. |
| **Envoyée même quand il n'y a rien** | cochée | Cochée, une fenêtre vide envoie tout de même un court e-mail (sans pièce jointe) : savoir que la synthèse s'est exécutée sans échec est déjà une information. Masquée pour les tableaux de bord métier, toujours envoyés. |
| **Chaque jour à** | `06:00` | Heure de l'envoi, à l'heure du serveur, saisie d'un bloc. |
| **Seulement le jour du mois** | vide | De `1` à `28`, la synthèse n'est envoyée que ce jour du mois — `1` avec *Le mois dernier* envoie la synthèse du mois précédent le 1er. Vide : chaque jour. **Envoyer maintenant** n'en tient pas compte. |
| **Rapport sur les … derniers jours** | `2` | La fenêtre : `1` = aujourd'hui, `2` = hier et aujourd'hui, `7` = la dernière semaine. |

### Tableaux de bord métier \{#business-dashboards\}

Avec **Synthèse de facturation** ou **Statistiques**, la synthèse envoie les chiffres de la page [Synthèse de facturation](../../application/billing-overview.md) ou [Statistiques](../../application/statistics.md) ; gravités et filtres sur colonnes sont masqués.

| Champ | Défaut | Rôle |
|---|---|---|
| **Période** | Le mois dernier | **Le mois dernier** (du 1er au dernier jour du mois précédent), **Le mois en cours** (du 1er du mois à aujourd'hui) ou **Les jours en arrière**. Comparée à la période précédente de même nature, comme sur la page. |
| **Factures** | Ventes | **Ventes** ou **Achats**. |
| **Comme un rôle le voit** | Tout (sans restriction) | Le rapport montre ce que voit un utilisateur de ce rôle : ses sociétés et ses [filtres de lignes](../../configuration/security/roles.md). Le rôle doit donner accès à la page ; sinon l'exécution échoue avec un message qui nomme le rôle. Une synthèse par rôle envoie à chaque groupe de destinataires son propre périmètre. |
| **Pièce jointe** | Excel | **PDF** — chiffres, graphiques et tableaux de la page dans la mise en page du rapport d'audit — ou **Excel** — une feuille par tableau. |

La pièce jointe reprend les sections de la page : pour la Synthèse de facturation, les chiffres clés avec la période précédente, le montant facturé par mois, ce qui attend une décision, par société, par type de transaction et, pour les ventes, l'e-reporting ; pour les Statistiques, les chiffres clés, les étapes, la tendance, le temps d'attente, les statuts et le détail par activité, statut et motif. Elle est en français, sauf si l'instance est en anglais. L'e-mail indique la période et que le rapport est joint.

### Essayer et envoyer maintenant \{#try\}

**Essayer (rien n'est envoyé)** exécute la synthèse **telle qu'enregistrée** sans l'envoyer : à qui elle partirait, son objet, son texte et sa pièce jointe (nom et taille) — ou bien que rien ne serait envoyé. **Envoyer maintenant** l'envoie aussitôt à ses destinataires, après confirmation, quelle que soit l'heure prévue ; la fenêtre et les filtres sont ceux enregistrés. Les deux partent de la synthèse enregistrée : enregistrer d'abord.

---

## L'e-mail envoyé

Le corps reprend le texte saisi dans la synthèse, puis la période et les compteurs :

```text title="Corps de l'e-mail de la synthèse"
Subject: NomaUBL daily digest — 2026-06-02

Period: 2026-06-01 → 2026-06-02 (2 days)

Events recorded: 7
Invoices affected: 3
  • FATAL   : 1
  • ERROR   : 6

Full event list attached (.xlsx).

— NomaUBL 2026-06-02 06:00
```

Pour les erreurs d'intégration et les factures archivées, ces lignes restent en anglais, telles que le serveur les écrit. La pièce jointe (`nomaubl-digest-<date>.xlsx`) contient chaque événement de chaque facture concernée, avec les colonnes des [Événements d'intégration](../../application/diagnostics/integration-errors.md) par facture.

Quand la fenêtre ne contient **aucune erreur**, la synthèse envoie un court message *No integration errors recorded in this window*, sans pièce jointe — sauf si *Envoyée même quand il n'y a rien* est décochée : rien n'est alors envoyé.

---

## Exécution

Chaque synthèse active est une tâche du planificateur, déclenchée une fois par jour à son heure (heure du serveur) et listée dans les [Tâches planifiées](./overview.md) avec sa dernière et sa prochaine exécution.

| État | Effet |
|---|---|
| **Active** cochée | À son heure, la synthèse rassemble les lignes de sa fenêtre, produit la pièce jointe et envoie l'e-mail. L'exécution et son bilan sont conservés dans l'[historique](./overview.md#runs) de la tâche. |
| **Active** décochée | La synthèse reste listée à l'état **Inactive** ; rien n'est envoyé. |
| Échec SMTP | L'exécution se termine en erreur, visible dans l'historique et dans [Diagnostic → Échecs](../../application/diagnostics/failures.md). **Envoyer maintenant** la renvoie une fois la cause corrigée. |

La synthèse utilise les réglages SMTP de [Système → Global](../../configuration/system/global.md) — le même SMTP que les [règles de notification](../../management/notification-rules.md). Les vérifier avant de mettre en place une synthèse.

---

## Conseils et bonnes pratiques

- **Une synthèse par équipe, pas par destinataire.** Une seule synthèse adressée à trois personnes s'entretient plus facilement que trois synthèses d'une adresse chacune — les sélections suivent en général les équipes.
- **Garder une fenêtre courte.** Les `2` jours par défaut (hier et aujourd'hui) conviennent le plus souvent. Une fenêtre de `7` jours fait relire les mêmes erreurs chaque matin et noie le signal.
- **Décocher *Active* pendant une maintenance.** Suspendre une synthèse pendant une interruption prévue évite d'inonder les destinataires d'erreurs attendues. La réactiver ensuite.
- **Essayer, puis envoyer maintenant.** Après création ou modification, *Essayer (rien n'est envoyé)* montre l'e-mail tel qu'il partirait ; *Envoyer maintenant* confirme la remise avant la prochaine exécution planifiée.
- **Répartir par gravité.** Une synthèse `FATAL` pour l'astreinte et une synthèse `ERROR` pour l'équipe de production : l'astreinte n'est pas noyée sous les anomalies Schematron.

---

## Dépannage

| Symptôme | Cause probable | Correction |
|---|---|---|
| La dernière exécution de la synthèse est en erreur. | Refus SMTP (authentification, relais refusé, adresse rejetée). | Ouvrir l'[historique](./overview.md#runs) de la tâche et lire l'erreur. Corriger les réglages [Global → SMTP](../../configuration/system/global.md), puis *Envoyer maintenant*. |
| L'e-mail est arrivé sans pièce jointe. | Les filtres ne retiennent rien dans la fenêtre. | Assouplir un filtre (par exemple retirer le code activité) ou élargir la fenêtre ; *Essayer (rien n'est envoyé)* pour vérifier. |
| La pièce jointe contient des erreurs plus anciennes que la fenêtre. | La fenêtre sélectionne les **factures** qui ont au moins une erreur dans la période, puis exporte **toutes** les erreurs de ces factures — comme les [Événements d'intégration par facture](../../application/diagnostics/integration-errors.md). C'est voulu. | Pour un export strictement limité à la fenêtre, exporter les événements depuis Événements d'intégration. |
| Deux destinataires reçoivent la même synthèse deux fois. | Deux synthèses ont des listes de destinataires qui se recoupent. | Revoir les synthèses dans les Tâches planifiées ; les fusionner. |
| La synthèse part à une heure inattendue. | L'heure est celle du serveur. | Régler *Chaque jour à* à l'heure du serveur. |

---

## Pour aller plus loin

- [Événements d'intégration](../../application/diagnostics/integration-errors.md) — l'écran que résume la synthèse ; mêmes données, analyse interactive.
- [Règles de notification](../../management/notification-rules.md) — un e-mail par facture concernée ; utile quand la réactivité compte plus que le récapitulatif quotidien.
- [Système → Global → SMTP](../../configuration/system/global.md) — le SMTP sortant utilisé par la synthèse.
- [Tâches planifiées](./overview.md) — l'état de la synthèse, sa dernière exécution et son historique.
