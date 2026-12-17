---
title: Synthèse de la facturation
description: "Le tableau de bord Synthèse de la facturation de NomaUBL : les factures de la période en montants (montant net et TVA nets des avoirs, factures et avoirs, taux de transmission ou d'acceptation) comparées à la période précédente, douze mois de montants selon le devenir des factures, ce qui demande une décision, la répartition par type d'opération et par société, et la situation de chaque société en e-reporting — en ventes ou en achats, chaque chiffre ouvrant les factures qu'il compte."
keywords: [NomaUBL, synthèse, synthèse de la facturation, tableau de bord, montant net, TVA, avoirs, taux de transmission, taux d'acceptation, période précédente, e-reporting, ventes, achats, erreurs revues, export Excel, export PDF, JD Edwards, SAP, NetSuite, ERP personnalisé]
---

# Synthèse de la facturation

La **Synthèse de la facturation** est le tableau de bord de la comptabilité et du service client : les factures de la période **en montants**, ce qu'elles sont devenues, ce qui **demande encore une décision**, et la situation de chaque société en e-reporting. Chaque chiffre est comparé à la période précédente et ouvre les factures qu'il compte. NomaUBL calcule les chiffres à partir de sa propre base : le tableau de bord se lit de la même façon quel que soit le système source (JD Edwards, SAP, NetSuite ou un ERP personnalisé).

Accès : **Au quotidien → Synthèse de la facturation**, première entrée du menu. Les files de travail quotidiennes se trouvent sur [Exploitation](./dashboard.md), l'analyse étape par étape sur [Statistiques](./statistics.md), la santé du serveur sur le [Tableau de bord IT](./tech-dashboard.md).

---

## Vue d'ensemble

<svg viewBox="0 0 1200 410" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nld-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nld-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nld-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nld-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="376" rx="14" fill="url(#nld-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Synthèse de la facturation</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Les factures de la période en montants — chaque chiffre ouvre ses factures.</text>
  <text x="240" y="90" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PÉRIODE</text>
  <rect x="240" y="96" width="170" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="110.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">1 – 31 déc. · Date d'émission ▾</text>
  <text x="422" y="90" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SENS</text>
  <rect x="422" y="95" width="108" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="423" y="96" width="52" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="449.0" y="110.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Ventes</text>
  <line x1="476" y1="100" x2="476" y2="114" stroke="#334155" strokeWidth="1"/>
  <text x="503.0" y="110.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Achats</text>
  <text x="572" y="90" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ERREURS REVUES</text>
  <rect x="572" y="95" width="123" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="573" y="96" width="57" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="601.5" y="110.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Exclues</text>
  <line x1="631" y1="100" x2="631" y2="114" stroke="#334155" strokeWidth="1"/>
  <text x="663.0" y="110.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Comptées</text>
  <rect x="740" y="96" width="47" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="763.5" y="110.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Excel</text>
  <rect x="793" y="96" width="37" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="811.5" y="110.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">PDF</text>
  <rect x="836" y="96" width="27" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="849.5" y="110.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">↻</text>
  <text x="960" y="111" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">Mis à jour à 09:30</text>
  <rect x="240.0" y="128" width="172.5" height="74" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252.0" y="146" fill="#64748b" fontSize="8.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MONTANT NET HT</text>
  <text x="252.0" y="172" fill="#e2e8f0" fontSize="17" fontWeight="700" fontFamily="system-ui, sans-serif">€ 248 310</text>
  <text x="400.5" y="172" fill="#4ade80" fontSize="9.5" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">▲ 6 %</text>
  <text x="252.0" y="192" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">précédent : …</text>
  <rect x="422.5" y="128" width="172.5" height="74" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="434.5" y="146" fill="#64748b" fontSize="8.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TVA</text>
  <text x="434.5" y="172" fill="#e2e8f0" fontSize="17" fontWeight="700" fontFamily="system-ui, sans-serif">€ 49 662</text>
  <text x="583.0" y="172" fill="#4ade80" fontSize="9.5" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">▲ 6 %</text>
  <text x="434.5" y="192" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">précédent : …</text>
  <rect x="605.0" y="128" width="172.5" height="74" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="617.0" y="146" fill="#64748b" fontSize="8.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FACTURES ET AVOIRS</text>
  <text x="617.0" y="172" fill="#e2e8f0" fontSize="17" fontWeight="700" fontFamily="system-ui, sans-serif">412</text>
  <text x="765.5" y="172" fill="#f87171" fontSize="9.5" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">▼ 3 %</text>
  <text x="617.0" y="192" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">précédent : …</text>
  <rect x="787.5" y="128" width="172.5" height="74" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="799.5" y="146" fill="#64748b" fontSize="7.4" fontFamily="system-ui, sans-serif">TAUX DE TRANSMISSION / D'ACCEPTATION</text>
  <text x="799.5" y="172" fill="#e2e8f0" fontSize="17" fontWeight="700" fontFamily="system-ui, sans-serif">97 %</text>
  <text x="948.0" y="172" fill="#4ade80" fontSize="9.5" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">+1 pt</text>
  <text x="799.5" y="192" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">précédent : …</text>
  <rect x="240" y="214" width="430" height="166" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="232" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Montant HT par mois</text>
  <rect x="266.0" y="302.6" width="42.7" height="47.4" fill="#4ade80" fillOpacity="0.85"/>
  <rect x="266.0" y="283.6" width="42.7" height="19.0" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="266.0" y="276.0" width="42.7" height="7.6" fill="#fb923c" fillOpacity="0.85"/>
  <rect x="266.0" y="274.1" width="42.7" height="1.9" fill="#f87171" fillOpacity="0.85"/>
  <text x="287.3333333333333" y="361" fill="#64748b" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">07</text>
  <rect x="332.7" y="293.1" width="42.7" height="56.9" fill="#4ade80" fillOpacity="0.85"/>
  <rect x="332.7" y="276.0" width="42.7" height="17.1" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="332.7" y="270.3" width="42.7" height="5.7" fill="#fb923c" fillOpacity="0.85"/>
  <rect x="332.7" y="266.5" width="42.7" height="3.8" fill="#f87171" fillOpacity="0.85"/>
  <text x="354.0" y="361" fill="#64748b" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">08</text>
  <rect x="399.3" y="283.6" width="42.7" height="66.4" fill="#4ade80" fillOpacity="0.85"/>
  <rect x="399.3" y="272.2" width="42.7" height="11.4" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="399.3" y="262.7" width="42.7" height="9.5" fill="#fb923c" fillOpacity="0.85"/>
  <rect x="399.3" y="259.9" width="42.7" height="2.8" fill="#f87171" fillOpacity="0.85"/>
  <text x="420.6666666666667" y="361" fill="#64748b" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">09</text>
  <rect x="466.0" y="297.8" width="42.7" height="52.2" fill="#4ade80" fillOpacity="0.85"/>
  <rect x="466.0" y="269.4" width="42.7" height="28.5" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="466.0" y="264.6" width="42.7" height="4.7" fill="#fb923c" fillOpacity="0.85"/>
  <rect x="466.0" y="262.7" width="42.7" height="1.9" fill="#f87171" fillOpacity="0.85"/>
  <text x="487.3333333333333" y="361" fill="#64748b" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">10</text>
  <rect x="532.7" y="274.1" width="42.7" height="75.9" fill="#4ade80" fillOpacity="0.85"/>
  <rect x="532.7" y="264.6" width="42.7" height="9.5" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="532.7" y="258.9" width="42.7" height="5.7" fill="#fb923c" fillOpacity="0.85"/>
  <rect x="532.7" y="258.0" width="42.7" height="0.9" fill="#f87171" fillOpacity="0.85"/>
  <text x="554.0000000000001" y="361" fill="#64748b" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">11</text>
  <rect x="599.3" y="312.1" width="42.7" height="37.9" fill="#4ade80" fillOpacity="0.85"/>
  <rect x="599.3" y="278.9" width="42.7" height="33.2" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="599.3" y="267.5" width="42.7" height="11.4" fill="#fb923c" fillOpacity="0.85"/>
  <rect x="599.3" y="261.8" width="42.7" height="5.7" fill="#f87171" fillOpacity="0.85"/>
  <text x="620.6666666666667" y="361" fill="#64748b" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">12</text>
  <rect x="682" y="214" width="278" height="166" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="694" y="232" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Ce qui demande une décision</text>
  <circle cx="700" cy="254" r="3.5" fill="#4a9eff"/>
  <text x="710" y="258" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Refusée</text>
  <text x="710" y="271" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">Décision à prendre avec le client</text>
  <text x="948" y="258" fill="#cbd5e1" fontSize="9.5" textAnchor="end" fontFamily="system-ui, sans-serif">€ 12 410</text>
  <circle cx="700" cy="292" r="3.5" fill="#4a9eff"/>
  <text x="710" y="296" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">En litige</text>
  <text x="710" y="309" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">Décision à prendre avec le client</text>
  <text x="948" y="296" fill="#cbd5e1" fontSize="9.5" textAnchor="end" fontFamily="system-ui, sans-serif">€ 8 205</text>
  <circle cx="700" cy="330" r="3.5" fill="#4a9eff"/>
  <text x="710" y="334" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Suspendue</text>
  <text x="710" y="347" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">Décision à prendre avec le client</text>
  <text x="948" y="334" fill="#cbd5e1" fontSize="9.5" textAnchor="end" fontFamily="system-ui, sans-serif">€ 3 120</text>
  <rect x="20" y="82" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="97" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Période et sa date</text>
  <text x="30" y="110" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">émission, mise à jour, archivage</text>
  <line x1="200" y1="99.0" x2="240" y2="106" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nld-arrow)"/>
  <rect x="20" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Comparaison</text>
  <text x="30" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">avec la période précédente</text>
  <line x1="200" y1="167.0" x2="380" y2="186" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nld-arrow)"/>
  <rect x="20" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une barre ouvre</text>
  <text x="30" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">les factures de son mois</text>
  <line x1="200" y1="307.0" x2="340" y2="310" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nld-arrow)"/>
  <rect x="1000" y="110" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="125" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Exports</text>
  <text x="1010" y="138" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Excel, PDF, actualiser</text>
  <line x1="1000" y1="127.0" x2="882" y2="118" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nld-arrow)"/>
  <rect x="1000" y="50" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="65" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Sens · erreurs revues</text>
  <text x="1010" y="78" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">pour toutes les cartes</text>
  <line x1="1000" y1="67.0" x2="720" y2="95" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nld-arrow)"/>
  <rect x="1000" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une ligne ouvre</text>
  <text x="1010" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">les factures de son statut</text>
  <line x1="1000" y1="307.0" x2="960" y2="300" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nld-arrow)"/>
</svg>

---

## La barre de filtres \{#header\}

La Synthèse de la facturation, [Exploitation](./dashboard.md) et [Statistiques](./statistics.md) partagent la même barre ; toutes les cartes la suivent.

| Contrôle | Par défaut | Description |
|---|---|---|
| **Période** | Le mois en cours | Périodes prédéfinies et calendrier, avec la date sur laquelle porte la période : *Issue date* (date d'émission), *Update date* (date de mise à jour) ou *Archive date* (date d'archivage). |
| **Sens** | Ventes | *Ventes* (factures émises) ou *Achats* (factures reçues). |
| **Erreurs revues** | Exclues | *Exclues* masque les factures déjà revues par le service client qui restent dans un statut en erreur ; *Comptées* les conserve. Les factures revues dans tout autre statut sont toujours comptées. |
| **Excel**, **PDF** | — | Exportent le tableau de bord tel qu'il est affiché. |
| **↻** | — | Relit le tableau de bord ; l'heure de la lecture s'affiche à côté (*Mis à jour à 09:30*). |

- **Chaque tableau de bord s'ouvre sur sa propre période** : le mois en cours ici, les 30 derniers jours sur Exploitation, l'année en cours sur Statistiques.
- **Un chiffre, une barre ou une ligne ouvre ce qu'il compte** : la liste [E-Invoicing](./invoices.md) sur la même période, la même date et les mêmes statuts — ou directement la facture quand la ligne en désigne une. La liste reprend alors les choix du tableau de bord.
- **Le tableau de bord lit l'environnement NomaUBL choisi** pour l'application, au nom de l'utilisateur connecté : les sociétés et les filtres de lignes de son [rôle](../configuration/security/roles.md) NomaUBL s'appliquent à chaque chiffre.

### Période précédente \{#previous-period\}

L'écart affiché sous chaque chiffre compare la période à celle qui la précède, choisie ainsi :

| Période | Comparée à |
|---|---|
| Commence le 1er janvier (par exemple *Cette année*) | Les mêmes dates un an plus tôt. |
| Commence le 1er d'un mois (*Ce mois-ci*, *Mois dernier*, *Ce trimestre*…) | Les mêmes dates reculées de la durée de la période en mois : *Ce mois-ci* jusqu'à aujourd'hui se compare aux mêmes jours du mois précédent, un mois entier au mois précédent, un trimestre au trimestre précédent. |
| Toute autre période (*7 derniers jours*, plage personnalisée…) | La période de même durée juste avant. |

Sur toutes les dates (sans période), rien n'est comparé. [Statistiques](./statistics.md) applique la même règle.

---

## Chiffres clés

| Carte | Valeur | Ligne de détail | Écart |
|---|---|---|---|
| **Montant net HT** | Factures moins avoirs. | `Factures … · avoirs −…` | en % |
| **TVA** | TVA des factures moins celle des avoirs. | — | en % |
| **Factures et avoirs** | Nombre de documents. | `… factures · … avoirs` | en % |
| **Taux de transmission / d'acceptation** | Ventes : la part transmise au client. Achats : la part acceptée. Calculé sur les factures destinées à la plateforme — envoyées ou retenues pour revue ; les types de document qui ne passent pas par la plateforme ne le font pas baisser. | Ventes : `… émises · … non émises`. Achats : le montant accepté. | en points |

Un écart s'affiche en vert à la hausse et en rouge à la baisse, avec la valeur précédente en dessous (`précédent : …`). Le montant net et le nombre de documents ouvrent les factures de la période.

---

## Montant HT par mois

Un histogramme empilé des **douze derniers mois**, jusqu'au mois de fin de la période, selon le devenir des factures : *Transmises / acceptées*, *En cours*, *À corriger*, *Refusées ou en litige*. Les avoirs ne sont pas comptés. Une barre ouvre les factures de son mois.

---

## Ce qui demande une décision

Les factures qui attendent quelqu'un, **toutes dates confondues**, en montants TTC — une ligne par décision, avec son montant et son nombre de factures :

| Ligne | Contenu | Suite indiquée |
|---|---|---|
| Une ligne par statut d'erreur métier (*Refusée*, *En litige*, *Suspendue*…) | Les plus gros montants d'abord. | *Décision à prendre avec le client* |
| **Rejetées par la plateforme** | Statut 213. | *À corriger puis renvoyer* |
| **À corriger avant envoi** | Les autres statuts d'erreur technique, regroupés. | *Un contrôle ou l'import par la plateforme a échoué* |

Une ligne ouvre [E-Invoicing](./invoices.md) sur ses statuts, toutes dates confondues.

---

## Par type d'opération, par société, e-reporting

| Carte | Contenu |
|---|---|
| **Par type d'opération** | Le montant HT par type : *B2B national*, *B2B international*, *B2C*, *Autre*. Le B2B national passe par la plateforme ; le B2B international et le B2C sont déclarés en [e-reporting](./ereporting.md). |
| **Par société** | Une barre par société avec son montant HT, la plus forte d'abord ; une barre ouvre les factures de cette société sur la période. |
| **E-reporting** *(ventes)* | Par société : la fin de la dernière période déclarée (ou *Aucune déclaration pour l'instant*), la prochaine période à déclarer et le statut du dernier rapport. |

---

## Accès \{#access\}

Le tableau de bord est attribué aux rôles prédéfinis *Lecteur de la facturation électronique*, *Opérateur de la facturation électronique* et *Administrateur de la facturation électronique*, ainsi qu'à *Lecteur – toutes applications* — voir [Rôles](../configuration/security/roles.md). Chaque chiffre est lu au nom de l'utilisateur connecté : les sociétés et les filtres de lignes de son rôle NomaUBL s'appliquent.

---

## Conseils & bonnes pratiques

- **Laisser *Erreurs revues* sur *Exclues* pour la revue mensuelle.** Les montants ne montrent alors que les erreurs que personne n'a encore traitées.
- **Lire la période sur la date d'émission pour rapprocher avec la comptabilité.** C'est la date imprimée sur la facture, celle sur laquelle s'appuie aussi la déclaration de TVA ; la date d'archivage correspond aux rapports de traitement.
- **Partir de *Ce qui demande une décision*.** Un clic mène aux factures concernées, toutes dates confondues, prêtes à être traitées.
- **L'envoyer par e-mail.** Un [rapport quotidien](../sync/scheduled-jobs/daily-digest.md) peut envoyer la synthèse de NomaUBL en PDF ou en Excel — par exemple le 1er du mois, celle du mois précédent, telle qu'un rôle donné la voit.
