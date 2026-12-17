---
title: Statistiques
description: "Le tableau de bord Statistiques de NomaUBL : où en sont les factures de la période selon cinq étapes, comment elles ont circulé sur la période, depuis combien de temps les factures ouvertes attendent, les statuts et les motifs les plus fréquents, les répartitions par type d'opération et par code d'activité, et un tableau détaillé par activité, statut et motif — comparés à la période précédente, avec exports Excel et PDF."
keywords: [NomaUBL, statistiques, statistiques des statuts, étapes, évolution, temps d'attente, motifs, tableau croisé, code d'activité, type d'opération, période précédente, export Excel, export PDF, ventes, achats, JD Edwards, SAP, NetSuite, ERP personnalisé]
---

# Statistiques

Le tableau de bord **Statistiques** répond à trois questions sur les factures de la période : **où en sont-elles**, **comment ont-elles circulé**, et **depuis combien de temps les factures ouvertes attendent-elles**. Chaque indicateur est comparé à la période précédente ; les étapes, les statuts et les barres ouvrent les factures qu'ils comptent. Il se termine par un tableau détaillé par code d'activité, statut et motif. NomaUBL compte les chiffres dans sa propre base, quel que soit le système source (JD Edwards, SAP, NetSuite ou un ERP personnalisé).

Accès : **Au quotidien → Statistiques**, après [Exploitation](./dashboard.md).

---

## Vue d'ensemble

<svg viewBox="0 0 1200 452" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nsta-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nsta-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nsta-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nsta-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="418" rx="14" fill="url(#nsta-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Statistiques</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Où en sont les factures de la période, comment elles ont circulé et depuis combien de temps les ouvertes attendent.</text>
  <text x="240" y="84" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PÉRIODE</text>
  <rect x="240" y="90" width="200" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="104.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">1 janv. – 17 déc. · Document date ▾</text>
  <text x="456" y="84" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SENS</text>
  <rect x="456" y="90" width="110" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="457" y="91" width="53" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="483.5" y="104.5" fill="#4a9eff" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Ventes</text>
  <line x1="511" y1="95" x2="511" y2="107" stroke="#334155" strokeWidth="1"/>
  <text x="538.5" y="104.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Achats</text>
  <text x="604" y="84" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ERREURS REVUES</text>
  <rect x="604" y="90" width="127" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="605" y="91" width="59" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="634.5" y="104.5" fill="#4a9eff" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Exclues</text>
  <line x1="665" y1="95" x2="665" y2="107" stroke="#334155" strokeWidth="1"/>
  <text x="698.0" y="104.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Comptées</text>
  <rect x="780" y="90" width="47" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="803.5" y="104.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Excel</text>
  <rect x="833" y="90" width="37" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="851.5" y="104.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">PDF</text>
  <rect x="876" y="90" width="27" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="889.5" y="104.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">↻</text>
  <rect x="240" y="126" width="174" height="70" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="144" fill="#64748b" fontSize="8.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FACTURES</text>
  <text x="252" y="170" fill="#e2e8f0" fontSize="17" fontWeight="700" fontFamily="system-ui, sans-serif">236</text>
  <text x="402" y="170" fill="#4ade80" fontSize="9.5" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">▲ 4 %</text>
  <text x="252" y="186" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">1 894 601 € HT</text>
  <rect x="422" y="126" width="174" height="70" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="434" y="144" fill="#64748b" fontSize="8.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ARRIVÉES À LA PLATEFORME</text>
  <text x="434" y="170" fill="#e2e8f0" fontSize="17" fontWeight="700" fontFamily="system-ui, sans-serif">71 %</text>
  <text x="584" y="170" fill="#4ade80" fontSize="9.5" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">+2,1 pts</text>
  <text x="434" y="186" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">88 terminées · 49 sur la plateforme</text>
  <rect x="604" y="126" width="174" height="70" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="616" y="144" fill="#64748b" fontSize="8.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">À TRAITER</text>
  <text x="616" y="170" fill="#e2e8f0" fontSize="17" fontWeight="700" fontFamily="system-ui, sans-serif">54</text>
  <text x="766" y="170" fill="#4ade80" fontSize="9.5" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">▼ 8 %</text>
  <text x="616" y="186" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">34 à corriger · 20 décision à prendre</text>
  <rect x="786" y="126" width="174" height="70" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="798" y="144" fill="#64748b" fontSize="8.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">OUVERTES DEPUIS PLUS DE 7 JOURS</text>
  <text x="798" y="170" fill="#e2e8f0" fontSize="17" fontWeight="700" fontFamily="system-ui, sans-serif">38</text>
  <text x="798" y="186" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">sur 148 factures encore ouvertes</text>
  <rect x="240" y="210" width="720" height="74" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="228" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Où en sont les factures</text>
  <text x="250" y="241" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Par étape de leur vie — une étape ouvre ses factures</text>
  <rect x="250.0" y="252" width="98.8" height="8" rx="2" fill="#f87171" fillOpacity="0.85"/>
  <rect x="250" y="267" width="8" height="8" rx="2" fill="#f87171"/>
  <text x="262" y="275" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">À corriger · 34</text>
  <rect x="350.8" y="252" width="57.3" height="8" rx="2" fill="#fb923c" fillOpacity="0.85"/>
  <rect x="390" y="267" width="8" height="8" rx="2" fill="#fb923c"/>
  <text x="402" y="275" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Décision à prendre · 20</text>
  <rect x="410.2" y="252" width="131.5" height="8" rx="2" fill="#94a3b8" fillOpacity="0.85"/>
  <rect x="530" y="267" width="8" height="8" rx="2" fill="#94a3b8"/>
  <text x="542" y="275" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">En traitement · 45</text>
  <rect x="543.6" y="252" width="143.3" height="8" rx="2" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="670" y="267" width="8" height="8" rx="2" fill="#4a9eff"/>
  <text x="682" y="275" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Sur la plateforme · 49</text>
  <rect x="689.0" y="252" width="259.0" height="8" rx="2" fill="#4ade80" fillOpacity="0.85"/>
  <rect x="810" y="267" width="8" height="8" rx="2" fill="#4ade80"/>
  <text x="822" y="275" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Terminées · 88</text>
  <rect x="240" y="296" width="720" height="112" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="314" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Détail par activité, statut et motif</text>
  <text x="250" y="334" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">REGROUPER PAR</text>
  <rect x="250" y="340" width="93" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="296.5" y="352.2" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Code d'activité</text>
  <rect x="349" y="340" width="48" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="373.0" y="352.2" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Statut</text>
  <rect x="403" y="340" width="68" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="437.0" y="352.2" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Code motif</text>
  <text x="495" y="334" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MESURE</text>
  <rect x="495" y="340" width="58" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="524.0" y="352.2" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Factures</text>
  <rect x="559" y="340" width="68" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="593.0" y="352.2" fill="#94a3b8" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Montant HT</text>
  <text x="250" y="376" fill="#64748b" fontSize="8.3" fontFamily="system-ui, sans-serif">CODE D'ACTIVITÉ › STATUT › MOTIF</text>
  <text x="690" y="376" fill="#64748b" fontSize="8.3" textAnchor="end" fontFamily="system-ui, sans-serif">B2B</text>
  <text x="756" y="376" fill="#64748b" fontSize="8.3" textAnchor="end" fontFamily="system-ui, sans-serif">B2BINT</text>
  <text x="822" y="376" fill="#64748b" fontSize="8.3" textAnchor="end" fontFamily="system-ui, sans-serif">B2C</text>
  <text x="888" y="376" fill="#64748b" fontSize="8.3" textAnchor="end" fontFamily="system-ui, sans-serif">TOTAL</text>
  <text x="250" y="394" fill="#cbd5e1" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Magasins</text>
  <text x="690" y="394" fill="#cbd5e1" fontSize="8.6" textAnchor="end" fontFamily="system-ui, sans-serif">187 · 99 %</text>
  <text x="756" y="394" fill="#cbd5e1" fontSize="8.6" textAnchor="end" fontFamily="system-ui, sans-serif">27 · 100 %</text>
  <text x="822" y="394" fill="#cbd5e1" fontSize="8.6" textAnchor="end" fontFamily="system-ui, sans-serif">12 · 100 %</text>
  <text x="888" y="394" fill="#cbd5e1" fontSize="8.6" textAnchor="end" fontFamily="system-ui, sans-serif">235</text>
  <text x="240" y="424" fill="#94a3b8" fontSize="8.6" fontFamily="system-ui, sans-serif">Aussi : étapes sur la période · factures ouvertes par attente · statuts · motifs les plus fréquents · par type d'opération · par code d'activité</text>
  <rect x="20" y="84" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="99" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Période et sa date</text>
  <text x="30" y="112" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">document, activité, archivage</text>
  <line x1="200" y1="101.0" x2="240" y2="101" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nsta-arrow)"/>
  <rect x="20" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Comparés</text>
  <text x="30" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">période précédente ; taux en points</text>
  <line x1="200" y1="167.0" x2="240" y2="160" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nsta-arrow)"/>
  <rect x="20" y="236" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="251" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Cinq étapes</text>
  <text x="30" y="264" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">une étape ouvre ses factures</text>
  <line x1="200" y1="253.0" x2="260" y2="256" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nsta-arrow)"/>
  <rect x="1000" y="84" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="99" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Exports</text>
  <text x="1010" y="112" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Excel, PDF, relecture</text>
  <line x1="1000" y1="101.0" x2="903" y2="101" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nsta-arrow)"/>
  <rect x="1000" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Plus de 7 jours</text>
  <text x="1010" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">parmi les factures ouvertes</text>
  <line x1="1000" y1="167.0" x2="960" y2="160" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nsta-arrow)"/>
  <rect x="1000" y="320" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="335" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Regroupement · mesure</text>
  <text x="1010" y="348" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">nombre ou montant HT</text>
  <line x1="1000" y1="337.0" x2="820" y2="350" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nsta-arrow)"/>
</svg>

---

## Barre de filtres

La barre est celle de la [Synthèse de la facturation](./billing-overview.md#header) : *Période*, *Sens*, *Erreurs revues*, **Excel**, **PDF** et **↻**. Ici, la période s'ouvre sur l'**année en cours** et porte par défaut sur *Document date* (date du document) — ou sur *Activity date* (dernière mise à jour) ou *Archive date* (date d'archivage). La période précédente suit la [même règle](./billing-overview.md#previous-period).

---

## Chiffres clés

| Carte | Valeur | Écart |
|---|---|---|
| **Factures** | Nombre de factures de la période, avec leur montant HT en dessous. Ouvre ces factures. | en % |
| **Arrivées à la plateforme** | Part des factures *Sur la plateforme* ou *Terminées*, calculée sur les factures destinées à la plateforme (envoyées ou retenues pour revue), avec les deux nombres en dessous. | en points |
| **À traiter** | *À corriger* + *Décision à prendre*, avec les deux nombres en dessous. Ouvre ces factures. | en % — une baisse est favorable |
| **Ouvertes depuis plus de 7 jours** | Factures non terminées dont le dernier changement de statut date de plus de 7 jours, sur l'ensemble des factures ouvertes. | — |

---

## Étapes \{#stages\}

Chaque statut appartient à l'une des **cinq étapes**, les mêmes que le filtre par étape d'[E-Invoicing](./invoices.md) :

| Étape | Statuts |
|---|---|
| **À corriger** | Erreurs techniques : 213 Rejetée, 9904 Échec d'envoi, 9905 Échec de validation, 9907 Échec d'import par la PA, 9909 Échec d'export par la PA. |
| **Décision à prendre** | Erreurs métier : 206, 207, 208, 210, 221, 501, 600. |
| **En traitement** | Créées, envoyées ou en attente dans NomaUBL : 9900, 9901, 9902, 9903, 9906, 9912. |
| **Sur la plateforme** | En cours de transmission par la plateforme : 201, 202, 203, 204, 214, 224, 225, 226, 227, 9911, 9913. |
| **Terminées** | Statuts finaux ou approuvés : 200, 205, 209, 211, 212, 220, 228, 9908, 9914. |

Une étape **Autres** n'apparaît que si un statut hors de ces groupes a des factures. Les groupes proviennent du [modèle des statuts](../configuration/system/statuses.md).

**Où en sont les factures** affiche une barre par étape avec son nombre ; une étape ouvre [E-Invoicing](./invoices.md) sur ses statuts.

---

## Évolution et temps d'attente

| Carte | Contenu |
|---|---|
| **Factures par étape sur la période** | Barres empilées par étape, **par jour** jusqu'à 35 jours, **par semaine** jusqu'à 120 jours, **par mois** au-delà. Une barre ouvre les factures de son jour, de sa semaine ou de son mois. |
| **Factures ouvertes par attente** | Les factures non terminées, selon le nombre de jours depuis leur dernier changement de statut : `≤ 1 jour`, `2–3 jours`, `4–7 jours`, `8–30 jours`, `> 30 jours`, empilées selon les quatre étapes ouvertes. |

---

## Statuts, motifs et répartitions

| Carte | Contenu |
|---|---|
| **Statuts** | Une ligne par statut : libellé, code, nombre, part de la période et évolution depuis la précédente (`6 % · +13 vs précédente`). Une ligne ouvre les factures dans ce statut. |
| **Motifs les plus fréquents** | Les huit motifs les plus souvent enregistrés sur les factures de la période, chacun avec son statut principal. |
| **Par type d'opération** / **Par code d'activité** | Les factures par type d'opération, et pour les huit principaux codes d'activité. |

---

## Détail par activité, statut et motif \{#detail-table\}

Un tableau croisé prêt à l'emploi : lignes par **code d'activité → statut → code motif**, une colonne par **type d'opération** (`B2B`, `B2BINT`, `B2C`, `B2G`, `OUTOFSCOPE`). Chaque valeur porte sa part du niveau supérieur — un motif dans son statut, un statut dans son activité, une activité dans le total.

| Contrôle | Effet |
|---|---|
| **Regrouper par** | *Code d'activité*, *Statut*, *Code motif*, dans n'importe quelle combinaison. |
| **Mesure** | *Factures* (le nombre) ou *Montant HT*. Une poignée de factures peut porter l'essentiel des montants. |

Les lignes se déplient et se replient, avec des sous-totaux à chaque niveau et une ligne *Total*.

---

## Accès

Le tableau de bord est attribué aux rôles prédéfinis *Lecteur de la facturation électronique*, *Opérateur de la facturation électronique* et *Administrateur de la facturation électronique*, ainsi qu'à *Lecteur – toutes applications* — voir [Rôles](../configuration/security/roles.md). Les chiffres suivent les sociétés et les filtres de lignes du rôle NomaUBL de l'utilisateur. L'[assistant](./ai-capabilities.md) lit les mêmes chiffres avec son outil *chiffres de la période*.

---

## Conseils & bonnes pratiques

- **Surveiller *Ouvertes depuis plus de 7 jours*.** C'est le stock que personne ne fait avancer ; la carte des temps d'attente montre à quelle étape il est bloqué.
- **Comparer ce qui est comparable.** *Ce mois-ci* est comparé aux mêmes jours du mois précédent, *Cette année* aux mêmes dates un an plus tôt — choisir la période en conséquence avant de lire les écarts.
- **Passer le tableau détaillé en *Montant HT*** avant une réunion avec la comptabilité : le classement des activités change souvent.
- **Construire une analyse récurrente dans l'[Explorateur de données](./explorer.md)** quand une répartition manque au tableau de bord.
