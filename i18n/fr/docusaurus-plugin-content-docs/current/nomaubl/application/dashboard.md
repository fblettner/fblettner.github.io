---
title: Exploitation
description: "Le tableau de bord Exploitation de NomaUBL : ce que l'équipe a à traiter sur la période, sous forme de trois files de travail (en cours, à corriger puis renvoyer pour l'informatique, une nouvelle facture à émettre pour le service client), le volume de factures, les factures bloquées depuis le plus longtemps, les derniers événements, les règles en échec, le délai aller-retour de la plateforme et la couverture e-reporting — en ventes ou en achats, chaque ligne ouvrant ses factures."
keywords: [NomaUBL, tableau de bord exploitation, files de travail, en cours, à corriger, rejetée, en litige, refusée, volume de factures, factures bloquées, derniers événements, règles en échec, aller-retour, couverture e-reporting, ventes, achats, JD Edwards, SAP, NetSuite, ERP personnalisé]
---

# Exploitation

Le tableau de bord **Exploitation** présente **ce que l'équipe a à traiter** sur la période. Son cœur, ce sont trois files de travail, chacune rattachée à l'équipe qui s'en charge : ce qui est en cours et ne demande rien, ce que l'informatique doit corriger puis renvoyer, et ce que le service client doit régler en émettant une nouvelle facture. Viennent ensuite le volume de factures, les factures bloquées depuis le plus longtemps, les derniers événements, les règles qui échouent le plus, les délais de la plateforme et la couverture e-reporting. NomaUBL compte chaque chiffre dans sa propre base, quel que soit le système source (JD Edwards, SAP, NetSuite ou un ERP personnalisé).

Accès : **Au quotidien → Exploitation**, après la [Synthèse de la facturation](./billing-overview.md). La santé technique du serveur se lit sur le [Tableau de bord IT](./tech-dashboard.md).

---

## Vue d'ensemble

<svg viewBox="0 0 1200 446" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nops-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nops-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nops-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nops-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="412" rx="14" fill="url(#nops-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Exploitation</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Ce que l'équipe a à traiter sur la période : les files de travail, le volume, ce qui est bloqué, les règles en échec.</text>
  <text x="240" y="84" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PÉRIODE</text>
  <rect x="240" y="90" width="196" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="104.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">18 nov. – 17 déc. · Update date ▾</text>
  <text x="452" y="84" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SENS</text>
  <rect x="452" y="90" width="110" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="453" y="91" width="53" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="479.5" y="104.5" fill="#4a9eff" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Ventes</text>
  <line x1="507" y1="95" x2="507" y2="107" stroke="#334155" strokeWidth="1"/>
  <text x="534.5" y="104.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Achats</text>
  <text x="600" y="84" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ERREURS REVUES</text>
  <rect x="600" y="90" width="127" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="601" y="91" width="59" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="630.5" y="104.5" fill="#4a9eff" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Exclues</text>
  <line x1="661" y1="95" x2="661" y2="107" stroke="#334155" strokeWidth="1"/>
  <text x="694.0" y="104.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Comptées</text>
  <text x="752" y="84" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RÈGLES EN ÉCHEC</text>
  <rect x="752" y="90" width="166" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="753" y="91" width="43" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="774.5" y="104.5" fill="#4a9eff" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Tous</text>
  <line x1="797" y1="95" x2="797" y2="107" stroke="#334155" strokeWidth="1"/>
  <text x="816.5" y="104.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">UBL</text>
  <line x1="836" y1="95" x2="836" y2="107" stroke="#334155" strokeWidth="1"/>
  <text x="877.0" y="104.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Intégration</text>
  <rect x="640" y="122" width="47" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="663.5" y="136.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Excel</text>
  <rect x="693" y="122" width="37" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="711.5" y="136.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">PDF</text>
  <rect x="736" y="122" width="27" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="749.5" y="136.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">↻</text>
  <text x="960" y="137" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">Mis à jour à 09:30</text>
  <rect x="240" y="156" width="232" height="128" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="174" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">En cours</text>
  <text x="250" y="187" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Suivi automatique, rien à faire</text>
  <text x="462" y="182" fill="#4a9eff" fontSize="17" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">25</text>
  <text x="250" y="212" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">Créées, en attente d'envoi</text>
  <text x="462" y="212" fill="#e2e8f0" fontSize="8.8" textAnchor="end" fontFamily="system-ui, sans-serif">11</text>
  <line x1="250" y1="220" x2="462" y2="220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="234" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">Envoyées à la plateforme</text>
  <text x="462" y="234" fill="#e2e8f0" fontSize="8.8" textAnchor="end" fontFamily="system-ui, sans-serif">0</text>
  <line x1="250" y1="242" x2="462" y2="242" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="256" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">En transmission au client</text>
  <text x="462" y="256" fill="#e2e8f0" fontSize="8.8" textAnchor="end" fontFamily="system-ui, sans-serif">14</text>
  <line x1="250" y1="264" x2="462" y2="264" stroke="#1f2937" strokeWidth="1"/>
  <rect x="480" y="156" width="232" height="128" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="490" y="174" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">À corriger puis renvoyer</text>
  <text x="490" y="187" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">À traiter par l'informatique</text>
  <text x="702" y="182" fill="#f87171" fontSize="17" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">17</text>
  <text x="490" y="212" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">Rejetée</text>
  <rect x="532.496" y="201" width="31" height="14" rx="7.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="547.996" y="211.2" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">213</text>
  <text x="702" y="212" fill="#e2e8f0" fontSize="8.8" textAnchor="end" fontFamily="system-ui, sans-serif">3</text>
  <line x1="490" y1="220" x2="702" y2="220" stroke="#1f2937" strokeWidth="1"/>
  <text x="490" y="234" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">Échec de validation</text>
  <rect x="591.6320000000001" y="223" width="35" height="14" rx="7.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="609.1320000000001" y="233.2" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">9905</text>
  <text x="702" y="234" fill="#e2e8f0" fontSize="8.8" textAnchor="end" fontFamily="system-ui, sans-serif">11</text>
  <line x1="490" y1="242" x2="702" y2="242" stroke="#1f2937" strokeWidth="1"/>
  <text x="490" y="256" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">Échec d'envoi</text>
  <rect x="562.064" y="245" width="35" height="14" rx="7.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="579.564" y="255.2" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">9904</text>
  <text x="702" y="256" fill="#e2e8f0" fontSize="8.8" textAnchor="end" fontFamily="system-ui, sans-serif">1</text>
  <line x1="490" y1="264" x2="702" y2="264" stroke="#1f2937" strokeWidth="1"/>
  <rect x="720" y="156" width="232" height="128" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="730" y="174" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une nouvelle facture doit être émise</text>
  <text x="730" y="187" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">À traiter par le service client</text>
  <text x="942" y="182" fill="#fb923c" fontSize="17" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">2</text>
  <text x="730" y="212" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">En litige</text>
  <rect x="782.352" y="201" width="31" height="14" rx="7.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="797.852" y="211.2" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">207</text>
  <text x="942" y="212" fill="#e2e8f0" fontSize="8.8" textAnchor="end" fontFamily="system-ui, sans-serif">1</text>
  <line x1="730" y1="220" x2="942" y2="220" stroke="#1f2937" strokeWidth="1"/>
  <text x="730" y="234" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">Suspendue</text>
  <rect x="782.352" y="223" width="31" height="14" rx="7.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="797.852" y="233.2" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">208</text>
  <text x="942" y="234" fill="#e2e8f0" fontSize="8.8" textAnchor="end" fontFamily="system-ui, sans-serif">0</text>
  <line x1="730" y1="242" x2="942" y2="242" stroke="#1f2937" strokeWidth="1"/>
  <text x="730" y="256" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">Refusée</text>
  <rect x="772.496" y="245" width="31" height="14" rx="7.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="787.996" y="255.2" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">210</text>
  <text x="942" y="256" fill="#e2e8f0" fontSize="8.8" textAnchor="end" fontFamily="system-ui, sans-serif">1</text>
  <line x1="730" y1="264" x2="942" y2="264" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="296" width="352" height="100" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="314" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Bloquées depuis le plus longtemps</text>
  <text x="250" y="327" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Les plus anciennes d'abord — une ligne ouvre la facture</text>
  <text x="250" y="348" fill="#cbd5e1" fontSize="9.2" fontWeight="700" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="250" y="359" fill="#94a3b8" fontSize="8.3" fontFamily="system-ui, sans-serif">facture 1007 RI · Échec de validation</text>
  <text x="582" y="352" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">il y a 12 jours</text>
  <text x="250" y="372" fill="#cbd5e1" fontSize="9.2" fontWeight="700" fontFamily="system-ui, sans-serif">Beta SARL</text>
  <text x="250" y="383" fill="#94a3b8" fontSize="8.3" fontFamily="system-ui, sans-serif">facture 5005 RI · Rejetée</text>
  <text x="582" y="376" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">il y a 9 jours</text>
  <rect x="608" y="296" width="352" height="100" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="618" y="314" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Règles en échec</text>
  <text x="618" y="327" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Sur la période — une ligne ouvre ses diagnostics</text>
  <text x="618" y="352" fill="#cbd5e1" fontSize="9.2" fontFamily="ui-monospace, monospace">BR-FR-10_BT-30</text>
  <text x="950" y="352" fill="#e2e8f0" fontSize="9.5" textAnchor="end" fontFamily="system-ui, sans-serif">8</text>
  <line x1="618" y1="360" x2="950" y2="360" stroke="#1f2937" strokeWidth="1"/>
  <text x="618" y="374" fill="#cbd5e1" fontSize="9.2" fontFamily="ui-monospace, monospace">BR-CO-09</text>
  <text x="950" y="374" fill="#e2e8f0" fontSize="9.5" textAnchor="end" fontFamily="system-ui, sans-serif">6</text>
  <line x1="618" y1="382" x2="950" y2="382" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="418" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Puis : Volume de factures · Derniers événements · Délai aller-retour plateforme · Couverture e-reporting</text>
  <rect x="20" y="84" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="99" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Période et sa date</text>
  <text x="30" y="112" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">mise à jour, émission, archivage</text>
  <line x1="200" y1="101.0" x2="240" y2="101" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nops-arrow)"/>
  <rect x="20" y="196" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Trois files de travail</text>
  <text x="30" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">une ligne ouvre ses factures</text>
  <line x1="200" y1="213.0" x2="250" y2="216" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nops-arrow)"/>
  <rect x="20" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une ligne ouvre</text>
  <text x="30" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">la facture elle-même</text>
  <line x1="200" y1="347.0" x2="250" y2="348" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nops-arrow)"/>
  <rect x="1000" y="84" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="99" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Règles en échec</text>
  <text x="1010" y="112" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">règles UBL ou d'intégration</text>
  <line x1="1000" y1="101.0" x2="918" y2="101" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nops-arrow)"/>
  <rect x="1000" y="130" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="145" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Exports</text>
  <text x="1010" y="158" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Excel, PDF, relecture</text>
  <line x1="1000" y1="147.0" x2="763" y2="133" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nops-arrow)"/>
  <rect x="1000" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une règle ouvre</text>
  <text x="1010" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ses événements d'intégration</text>
  <line x1="1000" y1="347.0" x2="960" y2="338" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nops-arrow)"/>
</svg>

---

## Barre de filtres

La barre est celle de la [Synthèse de la facturation](./billing-overview.md#header) — *Période*, *Sens*, *Erreurs revues*, **Excel**, **PDF**, **↻** — à deux différences près :

| Contrôle | Par défaut | Description |
|---|---|---|
| **Période** | Les 30 derniers jours | Portée par défaut sur *Update date* (le dernier changement de la facture) ; *Issue date* ou *Archive date* au choix. |
| **Règles en échec** | Tous | Restreint la carte *Règles en échec* aux règles *UBL* (Schematron et XSD) ou aux règles d'*Intégration* (erreurs de cycle de vie et d'exécution). |

### Erreurs revues \{#exclude-reviewed\}

**Erreurs revues** sur *Exclues* masque les factures que le service client a déjà revues (*Revue* dans [E-Invoicing](./invoices.md)) mais qui restent dans un statut en erreur — les groupes d'erreurs techniques et métier du [modèle des statuts](../configuration/system/statuses.md). Les files ne montrent alors que ce qui reste à traiter.

- Les factures revues dans tout autre statut restent comptées : les totaux restent le nombre réel de factures.
- Une ligne ouverte depuis une file transmet ce choix à la liste [E-Invoicing](./invoices.md) : les deux comptes concordent.

---

## Files de travail

| File | Pour qui | Lignes | Clic |
|---|---|---|---|
| **En cours** | *Suivi automatique, rien à faire* | *Créées, en attente d'envoi* · *Envoyées à la plateforme* · *En attente de la plateforme* · *En transmission au client* | Les factures des statuts de la ligne. |
| **À corriger puis renvoyer** | *À traiter par l'informatique* | `213` Rejetée, `9905` Échec de validation, `9907` Échec d'import par la PA, `9904` Échec d'envoi à la PA, puis tout autre statut d'erreur technique qui a des factures. | Les factures dans ce statut. |
| **Une nouvelle facture doit être émise** | *À traiter par le service client* | `207` En litige, `208` Suspendue, `210` Refusée, puis tout autre statut d'erreur métier qui a des factures. | Les factures dans ce statut. |

Chaque file affiche son total dans son coin ; les lignes le détaillent. Une ligne ouvre [E-Invoicing](./invoices.md) sur la période et les statuts qu'elle compte.

---

## Volume de factures

Les factures de la période **par jour** — **par semaine** au-delà de deux mois, **par mois** au-delà d'environ treize mois — empilées selon leur devenir : *Approuvées*, *En cours*, *À corriger*, *Nouvelle facture à émettre*, *Autre*. Une journée calme apparaît comme une barre vide ; un pic d'erreurs se voit immédiatement. Une barre ouvre les factures de son jour, de sa semaine ou de son mois.

---

## Factures bloquées et derniers événements

| Carte | Contenu |
|---|---|
| **Bloquées depuis le plus longtemps** *(les plus anciennes d'abord)* | Les factures dont le statut n'a pas bougé depuis le plus longtemps : le client, la facture et son statut, l'ancienneté (*il y a 12 jours*). |
| **Derniers événements** | Les derniers événements du cycle de vie : le statut, le client et la facture, depuis combien de temps (*5 min*, *2 h*, *1 j*). |

Une ligne ouvre directement la facture.

---

## Règles, aller-retour et e-reporting

| Carte | Contenu |
|---|---|
| **Règles en échec** | Les règles de validation qui échouent le plus sur la période, chacune avec sa description et son nombre. Une ligne ouvre les [événements d'intégration](./diagnostics/integration-errors.md) de cette règle sur la période. |
| **Délai aller-retour plateforme** | Pour les factures envoyées à la plateforme, le nombre moyen de jours entre l'envoi et chaque statut posé par la plateforme (*200 · Déposée*, *204 · Prise en charge*…), pour les cinq plus fréquents. Une hausse révèle un ralentissement côté plateforme. Une barre ouvre les factures de son statut. |
| **Couverture e-reporting** | Le dernier rapport par société et par flux : son statut, sa période, le nombre de rapports et de factures. Quand les rapports e-reporting ne peuvent pas être lus, la carte l'indique. |

---

## Accès

Le tableau de bord est attribué aux rôles prédéfinis *Lecteur de la facturation électronique*, *Opérateur de la facturation électronique* et *Administrateur de la facturation électronique*, ainsi qu'à *Lecteur – toutes applications* — voir [Rôles](../configuration/security/roles.md). Les chiffres suivent les sociétés et les filtres de lignes du rôle NomaUBL de l'utilisateur.

---

## Conseils & bonnes pratiques

- **Lire les files par équipe.** *En cours* ne demande personne ; la file rouge revient à l'informatique, la file orange au service client — chaque équipe part de la sienne.
- **Laisser *Erreurs revues* sur *Exclues* en journée.** Les files diminuent à mesure que le service client marque les factures comme revues.
- **Les règles en échec orientent les corrections.** Une règle qui cumule des centaines d'occurrences signale le plus souvent un seul changement en amont (un champ renommé, un code TVA périmé) ; sa [règle Schematron](../references/schematrons.md) dit exactement ce qui est attendu.
- **Analyser ailleurs.** Le tableau de bord repère le problème ; la fenêtre facture d'[E-Invoicing](./invoices.md) et le [Diagnostic](./diagnostics/overview.md) l'expliquent.
