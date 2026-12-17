---
title: Rapports
description: "Les rapports de NomaUBL — les contrôles d'intégrité avec un système source (Intégrité → Contrôles d'intégrité), et les rapports d'audit, d'implémentation et technique produits en PDF ou Markdown (menu Rapports). Les statistiques des statuts se trouvent sur le tableau de bord Statistiques, les analyses libres dans l'Explorateur de données."
keywords: [NomaUBL, rapports, reporting, rapport d'audit, rapport d'implémentation, rapport technique, contrôles d'intégrité, statistiques, export Excel, Explorateur de données, JD Edwards, SAP, NetSuite, ERP personnalisé]
---

# Rapports

NomaUBL transforme les données de factures, d'archives, de cycle de vie et de validation en chiffres et en documents qu'une équipe peut lire, sans écrire de SQL. Le menu **Rapports** ouvre une page par rapport, chacun produit à la demande par NomaUBL : le [rapport d'audit](./audit-report.md), le [rapport d'implémentation](./implementation-report.md) et le [rapport technique](./technical-report.md). Les **Contrôles d'intégrité** — des contrôles SQL qui recensent ce qui manque ou diffère par rapport à un système source — se trouvent dans le menu **Intégrité**. Les statistiques des statuts se trouvent sur le tableau de bord [Statistiques](../statistics.md) ; les analyses libres — tout champ, tout regroupement, graphique ou tableau de bord — se construisent dans l'[Explorateur de données](../explorer.md).

---

## Vue d'ensemble

<svg viewBox="0 0 1200 450" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="rpg-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="rpg-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="rpg-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="rpg-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="400" rx="14" fill="url(#rpg-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Contrôles d'intégrité</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Ce qui manque ou diffère dans NomaUBL par rapport à JD Edwards : chaque ligne rendue est une anomalie.</text>
  <rect x="240" y="80" width="220" height="330" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="100" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">CONTRÔLES</text>
  <rect x="248" y="110" width="204" height="44" rx="7" fill="rgba(74,158,255,0.08)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="258" y="128" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="ui-monospace, monospace">missing-bip</text>
  <text x="258" y="144" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Travaux BIP non intégrés</text>
  <rect x="368" y="118" width="76" height="15" rx="7.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="406.0" y="128.7" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">peut intégrer</text>
  <rect x="248" y="160" width="204" height="44" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="258" y="178" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="ui-monospace, monospace">missing-invoices</text>
  <text x="258" y="194" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Factures absentes de NomaUBL</text>
  <rect x="248" y="210" width="204" height="44" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="258" y="228" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="ui-monospace, monospace">amount-differences</text>
  <text x="258" y="244" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">différences</text>
  <rect x="470" y="80" width="490" height="92" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="482" y="100" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="ui-monospace, monospace">missing-bip</text>
  <rect x="871" y="88" width="77" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="909.5" y="102.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Voir le SQL</text>
  <text x="482" y="118" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Travaux d'impression BIP des états fetch-invoices non intégrés</text>
  <rect x="482" y="132" width="130" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="492" y="146.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">30 derniers jours ▾</text>
  <rect x="620" y="132" width="70" height="22" rx="5" fill="url(#rpg-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="655.0" y="146.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Exécuter</text>
  <rect x="470" y="182" width="490" height="40" rx="8" fill="rgba(255,69,58,0.06)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="482" y="207" fill="#f87171" fontSize="17" fontWeight="700" fontFamily="system-ui, sans-serif">3</text>
  <text x="504" y="200" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">3 anomalie(s)</text>
  <text x="504" y="214" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">1 248 dans la source · 1 245 dans la cible · 640 ms</text>
  <rect x="812" y="232" width="148" height="22" rx="5" fill="url(#rpg-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="886.0" y="246.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Intégrer 2 sélectionné(s)</text>
  <rect x="470" y="262" width="490" height="24" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="480" y="277.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif"></text>
  <text x="506" y="277.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SOCIÉTÉ</text>
  <text x="576" y="277.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DOC</text>
  <text x="646" y="277.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DCT</text>
  <text x="696" y="277.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TRAVAIL</text>
  <text x="786" y="277.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ÉTAT</text>
  <rect x="470" y="290" width="490" height="24" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="480" y="305.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">☑</text>
  <text x="506" y="305.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="576" y="305.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">10871</text>
  <text x="646" y="305.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">RI</text>
  <text x="696" y="305.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">482211</text>
  <text x="786" y="305.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">R42565</text>
  <rect x="470" y="318" width="490" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="480" y="333.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">☑</text>
  <text x="506" y="333.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="576" y="333.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">10872</text>
  <text x="646" y="333.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">RI</text>
  <text x="696" y="333.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">482211</text>
  <text x="786" y="333.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">R42565</text>
  <rect x="470" y="346" width="490" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="480" y="361.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">☐</text>
  <text x="506" y="361.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="576" y="361.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">20114</text>
  <text x="646" y="361.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">RI</text>
  <text x="696" y="361.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">482260</text>
  <text x="786" y="361.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">R42565</text>
  <rect x="20" y="110" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="125" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Les contrôles</text>
  <text x="30" y="138" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">des réglages · peut intégrer</text>
  <line x1="200" y1="127.0" x2="248" y2="132" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rpg-arrow)"/>
  <rect x="1000" y="90" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="105" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Le SQL et sa cible</text>
  <text x="1010" y="118" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">connecteur, clés, comparaison</text>
  <line x1="1000" y1="107.0" x2="948" y2="99" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rpg-arrow)"/>
  <rect x="1000" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Période + Exécuter</text>
  <text x="1010" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">chaque ligne, une anomalie</text>
  <line x1="1000" y1="157.0" x2="692" y2="143" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rpg-arrow)"/>
  <rect x="1000" y="196" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Le résultat</text>
  <text x="1010" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">nombre, source / cible, durée</text>
  <line x1="1000" y1="213.0" x2="960" y2="202" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rpg-arrow)"/>
  <rect x="1000" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Intégrer les lignes cochées</text>
  <text x="1010" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">après confirmation</text>
  <line x1="1000" y1="267.0" x2="960" y2="243" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rpg-arrow)"/>
</svg>

---

## Contrôles d'intégrité \{#integrite\}

Accès : **Intégrité → Contrôles d'intégrité**. La page présente à gauche les contrôles SQL définis dans [Rapports d'intégrité](../../configuration/system/integrity-reports.md) — chacun avec son nom, sa description (ou son mode : *manquants dans la cible*, *en trop dans la cible*, *différences*, *requête directe*) et **peut intégrer** quand il porte une action. Choisir un contrôle, une période (les 30 derniers jours par défaut) puis **Exécuter** :

- Un bandeau donne le résultat — **Aucune anomalie**, ou le nombre d'anomalies, avec le nombre de lignes dans la source et dans la cible et la durée (*tronqué au plafond de lignes* quand le résultat a été coupé).
- **Voir le SQL** déplie le contrôle : son connecteur, ses colonnes clés, son mode, sa cible et ce qui est comparé, puis les requêtes.
- Chaque ligne du résultat est une anomalie, dans la grille (recherche, filtres, colonnes, export).

Un contrôle qui peut intégrer permet de cocher des lignes puis **Intégrer n sélectionné(s)** : après confirmation, les travaux BI Publisher cochés sont extraits et traités comme un traitement normal — validation, stockage et envoi selon le paramétrage du modèle —, la page indique combien ont été intégrés ou sont en échec, puis exécute de nouveau le contrôle. Le paramétrage est décrit dans [Rapports d'intégrité](../../configuration/system/integrity-reports.md#rapports-integrite).

---

## Rapports d'audit, d'implémentation et technique

Ces trois pages produisent un document, en PDF ou en Markdown, et non une grille :

| Page | Document | Documentation |
|---|---|---|
| **Rapport d'audit** | L'activité d'une période — volumes, situation, reste à traiter, cycle de vie, erreurs, exploitation et contrôles de cohérence — pour une revue interne ou un auditeur. | [Rapport d'audit](./audit-report.md) |
| **Rapport d'implémentation** | La documentation de l'instance telle qu'elle fonctionne — architecture, règles intégrées, documents et correspondances UBL, réglages de plateforme, exploitation, sécurité — pour un dossier de passation ou un état des lieux avant mise à jour. | [Rapport d'implémentation](./implementation-report.md) |
| **Rapport technique** | La documentation développeur de la version — modèle de données, flux, référence de configuration, modèle de statuts, API — identique sur toutes les instances. | [Rapport technique](./technical-report.md) |

Les trois sont aussi disponibles en [ligne de commande](../../management/command-line.md#report), pour les planifier ou les conserver avec une version.

---

## Accès \{#access\}

Les rôles lecteur, opérateur et administrateur de la facturation électronique produisent le rapport d'audit. Les contrôles d'intégrité, le rapport d'implémentation et le rapport technique sont réservés à l'administrateur. Exécuter un contrôle d'intégrité ne fait que lire ; intégrer ses lignes est une modification. Voir [Rôles](../../configuration/security/roles.md).

---

## Conseils & bonnes pratiques

- **Lancer les contrôles d'intégrité après chaque traitement de nuit.** Un résultat vide signifie que NomaUBL détient tout ce que le système source a facturé. Commencer par une période courte : les anomalies reviennent plus vite et les lignes à intégrer se vérifient plus facilement.
- **Lire les statistiques des statuts sur le tableau de bord [Statistiques](../statistics.md).** Il contient le tableau détaillé par activité, statut et motif, comparé à la période précédente.
- **Construire les extractions récurrentes dans l'[Explorateur de données](../explorer.md).** Une analyse enregistrée conserve ses champs, ses filtres et sa vue, et peut entrer dans un tableau de bord.
- **Conserver les rapports avec la version.** Les rapports d'implémentation et technique décrivent l'instance et la version telles qu'elles sont ; les produire après une mise à jour et les classer avec les documents de passation.
