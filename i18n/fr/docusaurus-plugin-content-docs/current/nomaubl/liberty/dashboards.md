---
title: Tableaux de bord et Explorateur de données dans Liberty
description: "Les tableaux de bord de NomaUBL dans Liberty — Synthèse de la facturation, Exploitation, Statistiques et le tableau de bord IT avec ses reprises — et l'Explorateur de données, qui analyse les factures de NomaUBL à côté du carnet d'adresses, des comptes clients et des comptes fournisseurs de JD Edwards. Ce qui diffère des pages de NomaUBL."
keywords: [NomaUBL, Liberty, tableaux de bord, synthèse de la facturation, exploitation, statistiques, tableau de bord IT, reprises, planificateur, suspendre les relèves, recalculer, taux d'erreur, taux de relance, tout renvoyer, tout retraiter, Explorateur de données, JD Edwards, comptes clients, comptes fournisseurs, SAP, NetSuite, ERP spécifique]
---

# Tableaux de bord et Explorateur de données dans Liberty

Les quatre tableaux de bord de NomaUBL se trouvent sous **Au quotidien** (*Synthèse de la facturation*, *Exploitation*, *Statistiques*) et sous **IT** (*Tableau de bord IT*). Ils présentent les chiffres de NomaUBL — mêmes formules et mêmes libellés que ses propres pages — sous forme de tableaux de bord Liberty. L'**Explorateur de données**, également sous *Au quotidien*, est propre à Liberty : il analyse les tables de NomaUBL à côté des données de JD Edwards.

La signification de chaque chiffre est documentée dans les pages NomaUBL citées ci-dessous ; cette page décrit ce que Liberty fait autrement.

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
  <text x="799.5" y="146" fill="#64748b" fontSize="8.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TAUX DE TRANSMISSION</text>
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
  <text x="710" y="334" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Rejetée</text>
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

## Ce que partagent tous les tableaux de bord \{#common\}

- **Une barre de filtres** en haut : la *Période* et la date sur laquelle elle porte, puis les choix propres au tableau de bord — *Sens* (*Ventes* / *Achats*) et *Erreurs revues* (*Exclues* / *Comptées*). Toutes les cartes les suivent.
- **Chaque chiffre est comparé à la période précédente** de même durée ; l'écart est en vert ou en rouge selon qu'il est favorable ou non.
- **Chaque chiffre, barre ou ligne ouvre ce qu'il compte** : la liste [E-Invoicing](./invoices.md) sur la même période, le même sens et les mêmes statuts — ou directement la facture quand la ligne en désigne une.
- **Excel** et **PDF** exportent le tableau de bord tel qu'il est affiché ; **↻** le relit, et l'heure de la lecture est affichée à côté.
- **Les indicateurs sont de petites cartes**, dans un bandeau à leur hauteur naturelle — ceux de la Synthèse de la facturation, des Statistiques et les cartes de reprise du tableau de bord IT.
- **Chaque tableau de bord s'ouvre sur sa propre période** : le mois en cours pour la *Synthèse de la facturation*, les 30 derniers jours pour *Exploitation*, l'année en cours pour *Statistiques*.
- **Chaque tableau de bord lit l'environnement NomaUBL choisi par l'utilisateur** — voir [Plusieurs environnements](./setup.md#environments).

---

## Synthèse de la facturation \{#billing-overview\}

La page d'accueil de l'application. Documentation NomaUBL : [Synthèse](../application/billing-overview.md).

| Carte | Dans Liberty |
|---|---|
| **Montant net HT**, **TVA**, **Factures et avoirs**, **Taux de transmission / d'acceptation** | Comparés à la période précédente. Le montant net et le nombre de factures ouvrent les factures de la période. |
| **Montant HT par mois** | Douze mois empilés selon ce que sont devenues les factures ; une barre ouvre les factures de son mois. |
| **Ce qui demande une décision** | Une ligne par statut avec son montant et son nombre ; une ligne ouvre les factures dans ce statut. |
| **Par type d'opération** | Le B2B national passe par la plateforme ; le B2B international et le B2C sont déclarés en e-reporting. |
| **Par société** | Une barre par société ; une barre ouvre les factures de cette société sur la période. |
| **E-reporting** | La situation de chaque société. |

La période porte sur la *Date d'émission*, la *Date de mise à jour* ou la *Date d'archivage*.

---

## Exploitation \{#operations\}

Ce que l'équipe a à traiter sur la période. Documentation NomaUBL : [Exploitation](../application/dashboard.md).

| Carte | Dans Liberty |
|---|---|
| **En cours**, **À corriger puis renvoyer**, **Une nouvelle facture doit être émise** | Les trois files de travail de NomaUBL ; une ligne ouvre les factures de ses statuts. |
| **Volume de factures** | Par jour, semaine ou mois sur la période ; une barre ouvre ses factures. |
| **Bloquées depuis le plus longtemps**, **Derniers événements** | Une ligne ouvre sa facture. |
| **Règles en échec** | Une ligne ouvre les [événements d'intégration](./diagnostics-and-reports.md#diagnostics) de cette règle sur la période. Le filtre *Règles en échec* retient les règles *UBL* ou les règles d'*Intégration*. |
| **Délai aller-retour plateforme** | Une barre ouvre les factures de son statut. |
| **Couverture e-reporting** | Par société ; quand les e-reportings de NomaUBL ne peuvent pas être lus, la carte l'indique. |

---

## Statistiques \{#statistics\}

Où en sont les factures de la période, comment elles ont circulé et depuis combien de temps les factures ouvertes attendent. Documentation NomaUBL : [Statistiques](../application/statistics.md).

Les indicateurs (*Factures*, *Arrivées à la plateforme*, *À traiter*, *Ouvertes depuis plus de 7 jours*), *Où en sont les factures*, *Factures par étape sur la période*, *Factures ouvertes par attente*, *Statuts*, *Motifs les plus fréquents*, *Par type d'opération* et *Par code d'activité* reprennent la page de NomaUBL ; les étapes, les statuts et les tranches ouvrent leurs factures. L'évolution d'un taux s'exprime en points.

Le tableau croisé de NomaUBL devient **Détail par activité, statut et motif**, dessiné avec le tableau croisé de l'Explorateur de Liberty.

---

## Tableau de bord IT \{#it-dashboard\}

Santé de l'exploitation, ce que l'IT a à faire, les traitements et ce qui est en cours d'exécution. Documentation NomaUBL : [Tableau de bord IT](../application/tech-dashboard.md). Il n'a pas de période et se relit toutes les 30 secondes (*En direct*) ; il est réservé au rôle administrateur.

**Recalculer**, dans la barre du tableau de bord, fait recompter à NomaUBL les chiffres qu'il conserve un moment — les documents traités par jour — ; un message indique l'heure du nouveau calcul. La relecture toutes les 30 secondes continue comme avant.

### Santé et activité

*Application*, *Base de données*, *Disque*, *Mémoire* et *Planificateur*, chacun sur une carte colorée selon son état ; *Mémoire* ajoute les chiffres du ramasse-miettes (*GC : 68 passages, 0,3 s de pause (moy. 4 ms)*). Puis *Documents traités par jour*, *Temps de traitement par modèle*, *Traitements en cours*, *Événements de traitement en direct*, *Planificateur*, *Sessions actives*, *Erreurs récentes*, *Système*, *Contrôle de la configuration*, *Dossiers* et *Tables de la base*.

| Carte | Dans Liberty |
|---|---|
| **Planificateur** | Combien de tâches de NomaUBL sont actives (*4 actives sur 6* : l'import, la récupération des statuts, l'e-reporting et chaque lot), la fenêtre silencieuse (*(en cours)* tant qu'elle dure) et la prochaine tâche avec son heure. **Suspendre les relèves** met en attente l'import plateforme et la récupération des statuts — ceux qui sont actifs — jusqu'au redémarrage de NomaUBL, sans toucher à leurs réglages ; **Reprendre les relèves** lève cette attente ; **Tâches planifiées** ouvre [la liste](./sync-and-jobs.md#scheduled-jobs). |
| **Taux d'erreur · 14 j** | Les erreurs de validation du jour, colorées par rapport aux 13 jours précédents, comme dans NomaUBL : rouge à plus de 20 % au-dessus de leur moyenne par jour, orange à 20 % près, vert à plus de 20 % en dessous ; en dessous, le total sur 14 jours et la moyenne par jour. |
| **Taux de relance · 14 j** | Les relances (9904 / 9907) rapportées aux factures envoyées, colorées selon les seuils de NomaUBL : orange dès 3 %, rouge dès 10 %. |
| **Configuration** | Les erreurs et avertissements du contrôle de configuration de NomaUBL. |

- **Traitements en cours** — chaque processus en cours avec un bouton **Arrêter** : après confirmation, le processus et ses propres sous-processus sont arrêtés ; les factures en cours restent dans leur état et les fichiers d'entrée sont conservés.
- **Événements de traitement en direct** — relus toutes les 5 secondes.
- **Erreurs récentes** — chaque ligne mène à sa place : la facture qu'elle désigne ; le [journal de traitement](./diagnostics-and-reports.md#diagnostics) pour une erreur d'exécution ; sinon les événements d'intégration de son document ou de sa règle.

### Reprises \{#recoveries\}

Les quatre cartes « à faire » portent les reprises en masse de NomaUBL. Chacune n'est proposée que si elle a quelque chose à traiter, avec le nombre dans son bouton :

| Carte | Bouton | Ce que fait NomaUBL |
|---|---|---|
| **Échec d'envoi (9904)** | **Tout renvoyer (n)** | Renvoie à la plateforme toutes les factures en *Échec d'envoi*, à raison d'un appel toutes les 100 ms. |
| **En attente de revue** | **Tout envoyer (n)** | Envoie à la plateforme les factures retenues pour revue. |
| **À retraiter** | **Tout retraiter (n)** | Régénère à partir de leur source archivée les factures déposées (200) non transmises, sur un modèle qui le permet — sans envoi, le statut conservé. |
| **À retraiter entièrement** | **Tout retraiter (n)** | Retraite en totalité les factures en échec de validation (9905) : enrichissement rafraîchi, UBL régénéré, validé et envoyé selon le paramétrage. |

**Ouvrir les factures**, sur *Échec d'envoi*, *À retraiter* et *À retraiter entièrement*, ouvre la liste [E-Invoicing](./invoices.md) sur leur statut (9904, 200, 9905).

Chaque bouton de reprise demande une confirmation qui rappelle le nombre de factures, puis une fenêtre **suit la tâche de NomaUBL** : traitées, réussies, en échec, à mesure qu'elle avance. **Annuler** arrête un renvoi avant la facture suivante (les factures déjà envoyées le restent) ; **Continuer en arrière-plan** ferme la fenêtre pendant que la tâche se poursuit, signalée sur sa carte, et l'utilisateur est prévenu à la fin.

---

## Explorateur de données \{#data-explorer\}

L'[Explorateur](../../liberty/framework/explorer/overview.md) de Liberty sur les données de NomaUBL, sous **Au quotidien → Explorateur de données**, modèle **Facturation électronique (NomaUBL et JD Edwards)**. Contrairement à l'[Explorateur](../application/explorer.md) de NomaUBL, il lit les tables de NomaUBL **sur place** — en lecture seule, sans passer par l'API — et place à côté les données de JD Edwards : par exemple les factures déposées sur la plateforme mais toujours ouvertes dans JD Edwards, ou les rejets par catégorie de client.

| Entité | Contenu |
|---|---|
| **Factures** | Une ligne par facture : statut, sens, dates, tiers, montants. Les autres entités s'y rattachent. |
| **Documents (archive)** | La source archivée de chaque facture : fichier, activité, routage, indicateur d'envoi, transaction plateforme. |
| **Évènements du cycle de vie**, **Contrôles de validation** | Chaque statut par lequel une facture est passée ; les constats de validation et d'intégration. |
| **Lignes de facture**, **Ventilation de la TVA** | Les lignes quand NomaUBL les conserve ; les sous-totaux de TVA. |
| **Notifications** | Ce que les règles de notification de NomaUBL ont enregistré par facture et par destinataire. |
| **Tiers**, **Créances clients**, **Dettes fournisseurs (JD Edwards)** | Le client ou le fournisseur dans le carnet d'adresses de JD Edwards, le compte client et le compte fournisseur de la facture. |

Le modèle est livré avec huit analyses — *Factures du mois*, *Factures par statut et par mois*, *Déposées mais non payées*, *Statut de facturation électronique et paiement*, *Rejets par motif et catégorie de client*, *TVA par taux et par mois*, *Jours entre émission et dépôt*, *Contrôles par règle* — et le tableau de bord **Vue d'ensemble de la facturation électronique** qui les rassemble.

Le modèle est attribué aux rôles lecteur, opérateur et administrateur. Sa base se configure une fois — voir [La base de l'Explorateur de données](./setup.md#explorer-database). Quand la base de NomaUBL ne peut pas atteindre celle de JD Edwards, les tâches nomaflow **Copier les tables JD Edwards pour l'Explorateur** et sa variante *en entier* recopient le carnet d'adresses, les comptes clients et les comptes fournisseurs de JD Edwards à côté des tables de NomaUBL ; leur mise en place est décrite sur la même page.


Le modèle est livré pour JD Edwards. Avec une autre application source (SAP, NetSuite, un ERP spécifique), ses tables s'ajoutent au modèle par un connecteur, dans l'[éditeur de modèle](../../liberty/framework/explorer/model.md) de Liberty, et se relient aux factures de la même façon.

---

## Conseils & bonnes pratiques

- **Partir de la Synthèse, agir depuis la liste.** Un chiffre ouvre exactement les factures qu'il compte, prêtes pour les [actions de sélection](./invoices.md#selection-actions).
- **Laisser une longue reprise se poursuivre en arrière-plan.** La carte indique qu'elle est en cours.
- **Réserver l'Explorateur de données aux questions qui croisent NomaUBL et JD Edwards**, comme les factures acceptées mais impayées ; les tableaux de bord suffisent pour les chiffres du quotidien.
