---
title: Synchronisation et tâches dans Liberty
description: "NomaUBL dans Liberty — le dossier Synchronisation : l'écran Tâches planifiées (liste en direct, lancement, pause, exécutions et leurs lignes, éditeur de chaque tâche), l'import plateforme, la récupération des statuts et les tâches de NomaUBL exécutées par Nomaflow, les écrans Intégrité des statuts et Ordre du cycle de vie, et Documents à traiter avec les dossiers surveillés."
keywords: [NomaUBL, Liberty, tâches planifiées, Nomaflow, import plateforme, récupération des statuts, lancer une tâche de NomaUBL, synchronisation des utilisateurs, corpus de démonstration, intégrité des statuts, ordre du cycle de vie, documents à traiter, dossiers surveillés, BI Publisher, JD Edwards, SAP, NetSuite, ERP spécifique]
---

# Synchronisation et tâches dans Liberty

Le dossier **Synchronisation** de l'application NomaUBL dans Liberty réunit ce que NomaUBL exécute selon sa propre planification et ce qu'un administrateur lance à la main : les tâches planifiées, l'import plateforme, la récupération des statuts, les deux contrôles de statuts et les documents en attente de traitement. NomaUBL garde la logique — ce que fait une tâche, comment une facture est importée, comment un statut est contrôlé — et ses propres pages la documentent ; cette page décrit ce que Liberty ajoute ou fait autrement.

Accès : **Synchronisation → Tâches planifiées**, **Import plateforme**, **Récupération des statuts**, **Intégrité des statuts**, **Ordre du cycle de vie**, **Documents à traiter**.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 422" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nljobs-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nljobs-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nljobs-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nljobs-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="372" rx="14" fill="url(#nljobs-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Tâches planifiées</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Les tâches planifiées de NomaUBL : quand chacune s'exécute, son état, sa dernière et sa prochaine exécution.</text>
  <rect x="240" y="88" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M242.5,93.5 L244.8,95.8 L248.8,91" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="257" y="97" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">En direct (toutes les 10 s)</text>
  <rect x="240" y="108" width="100" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="290.0" y="122.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Nouvelle tâche</text>
  <rect x="348" y="108" width="170" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="358" y="122.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">Rechercher…</text>
  <rect x="770" y="84" width="189" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="771" y="85" width="50" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="796.0" y="99.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Liste</text>
  <line x1="822" y1="89" x2="822" y2="103" stroke="#334155" strokeWidth="1"/>
  <text x="853.5" y="99.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Tableau</text>
  <line x1="885" y1="89" x2="885" y2="103" stroke="#334155" strokeWidth="1"/>
  <text x="922.0" y="99.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Graphique</text>
  <rect x="240" y="144" width="720" height="92" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="160" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">▾ Relevé</text>
  <text x="311.04" y="160" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">2</text>
  <line x1="240" y1="168" x2="960" y2="168" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="183" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Import plateforme</text>
  <text x="254" y="195" fill="#64748b" fontSize="8.5" fontFamily="ui-monospace, monospace">import</text>
  <text x="480" y="189" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="600" y="177" width="46" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="623.0" y="188.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Active</text>
  <text x="690" y="189" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">toutes les 5 min</text>
  <text x="820" y="189" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">dans 3 min</text>
  <text x="890" y="189" fill="#94a3b8" fontSize="11" fontFamily="system-ui, sans-serif">▶  ⏸  ⚙</text>
  <line x1="240" y1="202" x2="960" y2="202" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="217" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Récupération des statuts</text>
  <text x="254" y="229" fill="#64748b" fontSize="8.5" fontFamily="ui-monospace, monospace">status</text>
  <text x="480" y="223" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="600" y="211" width="56" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="628.0" y="222.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">En pause</text>
  <text x="690" y="223" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">toutes les 15 min</text>
  <text x="820" y="223" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="890" y="223" fill="#94a3b8" fontSize="11" fontFamily="system-ui, sans-serif">▶  ⏵  ⚙</text>
  <rect x="240" y="246" width="720" height="58" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="262" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">▾ Lot</text>
  <text x="293.4" y="262" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">1</text>
  <line x1="240" y1="270" x2="960" y2="270" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="285" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Factures de la nuit</text>
  <text x="254" y="297" fill="#64748b" fontSize="8.5" fontFamily="ui-monospace, monospace">fetchAll.invoices</text>
  <text x="480" y="291" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="600" y="279" width="46" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="623.0" y="290.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Active</text>
  <text x="690" y="291" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">chaque jour à 02:00</text>
  <text x="820" y="291" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">dans 14 h</text>
  <text x="890" y="291" fill="#94a3b8" fontSize="11" fontFamily="system-ui, sans-serif">▶  ⏸  ⚙</text>
  <rect x="240" y="314" width="720" height="58" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="330" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">▾ Système</text>
  <text x="316.92" y="330" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">1</text>
  <line x1="240" y1="338" x2="960" y2="338" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="353" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Rétention</text>
  <text x="254" y="365" fill="#64748b" fontSize="8.5" fontFamily="ui-monospace, monospace">retention</text>
  <text x="480" y="359" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="600" y="347" width="46" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="623.0" y="358.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Active</text>
  <text x="690" y="359" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">une fois par jour</text>
  <text x="820" y="359" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">dans 20 h</text>
  <text x="890" y="359" fill="#94a3b8" fontSize="11" fontFamily="system-ui, sans-serif">▶  ⏸  ⚙</text>
  <rect x="20" y="82" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="97" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Liste en direct</text>
  <text x="30" y="110" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">relue toutes les 10 s</text>
  <line x1="200" y1="99.0" x2="240" y2="92" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nljobs-arrow)"/>
  <rect x="20" y="128" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="143" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Nouvelle tâche</text>
  <text x="30" y="156" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">lot, synthèse, renvoi, contrôle</text>
  <line x1="200" y1="145.0" x2="250" y2="119" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nljobs-arrow)"/>
  <rect x="20" y="194" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="209" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Groupées par nature</text>
  <text x="30" y="222" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">relevé, lot, synthèse…</text>
  <line x1="200" y1="211.0" x2="254" y2="156" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nljobs-arrow)"/>
  <rect x="20" y="284" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="299" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Nom au-dessus de l'id</text>
  <text x="30" y="312" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un clic ouvre sa fiche</text>
  <line x1="200" y1="301.0" x2="254" y2="183" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nljobs-arrow)"/>
  <rect x="1000" y="82" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="97" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Liste · Tableau · Graphique</text>
  <text x="1010" y="110" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">les mêmes lignes, trois vues</text>
  <line x1="1000" y1="99.0" x2="870" y2="96" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nljobs-arrow)"/>
  <rect x="1000" y="164" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="179" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">État</text>
  <text x="1010" y="192" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Active · En pause · En cours · Inactive</text>
  <line x1="1000" y1="181.0" x2="620" y2="185" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nljobs-arrow)"/>
  <rect x="1000" y="254" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="269" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Boutons de la ligne</text>
  <text x="1010" y="282" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">lancer · pause / reprise · réglages</text>
  <line x1="1000" y1="271.0" x2="920" y2="185" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nljobs-arrow)"/>
</svg>

---

## Tâches planifiées \{#scheduled-jobs\}

**Synchronisation → Tâches planifiées** présente le planificateur de NomaUBL, une ligne par tâche, relue toutes les dix secondes (*En direct (toutes les 10 s)*, coché à l'ouverture). C'est la liste de la page [Tâches planifiées](../sync/scheduled-jobs/overview.md) de NomaUBL, sous forme d'écran Liberty qui s'ouvre sur la vue de liste de NomaUBL (`scheduledJobs`, comme pour les [factures](./invoices.md#list)) :

- les tâches sont **groupées par nature** — *Relevé*, *Lot*, *Synthèse*, *Reprise*, *Contrôle*, *Système* — et triées par nom, chaque ligne affichant le nom au-dessus de l'identifiant ;
- les mêmes lignes s'affichent en **Liste**, en **Tableau** (trié, filtré, exporté comme toute grille) ou en **Graphique** ;
- quand le planificateur de NomaUBL est arrêté, l'écran l'indique au-dessus de la liste : aucune tâche ne démarre.

| Colonne | Contenu |
|---|---|
| **Tâche** | Les tâches propres à NomaUBL sous leur nom (*Import plateforme*, *Récupération des statuts*, *E-reporting*, *Factures reçues*, *Rétention*, *Rapport d'utilisation*), les autres sous le nom donné dans NomaUBL |
| **Dernière erreur** | L'erreur de la dernière exécution, vide si elle s'est bien terminée |
| **État** | *Active*, *En pause*, *En cours* ou *Inactive*, en couleur |
| **Quand** | *toutes les 5 min*, *chaque jour à 02:00*, ou *une fois par jour* pour la rétention et le rapport d'utilisation |
| **Prochaine exécution** | Date et heure du prochain démarrage |
| **Dernière exécution**, **Durée (s)**, **Source** | Dans la vue Tableau et dans la fiche de la tâche |

### Boutons de la ligne \{#row-buttons\}

Chaque ligne commence par ses boutons. *Lancer maintenant*, la mise en pause et la reprise demandent `integration.run` dans le rôle NomaUBL de l'utilisateur (voir [Les actions suivent le rôle NomaUBL de l'utilisateur](./setup.md#nomaubl-rights)) :

| Bouton | Effet |
|---|---|
| **Lancer maintenant** | Demande *Lancer … maintenant, hors de sa planification ?*, puis fait démarrer la tâche par NomaUBL. Masqué pendant l'exécution. |
| **Mettre en pause jusqu'au redémarrage de NomaUBL** | Suspend la tâche sans toucher à ses réglages. Proposé sur une tâche active. |
| **Reprendre** | Lève la pause. |
| **Changer ses réglages** | Ouvre l'éditeur de la tâche (ci-dessous). |

### Exécutions et lignes \{#runs\}

Un clic sur une ligne ouvre la fiche de la tâche : l'onglet **Tâche** (nature, planification, état, dernière et prochaine exécution, durée, dernière erreur) et l'onglet **Exécutions** — les **cinquante dernières exécutions**, chacune avec sa date, son événement (*Début*, *Fin*, *Erreur*), sa durée et son message. Une exécution s'ouvre sur les **Lignes** qu'elle a écrites sur ce serveur (niveau, module, message, filtrables et exportables), son bilan figurant sur l'onglet **Exécution** — les mêmes lignes que la fenêtre d'exécution de NomaUBL.

### Éditeur d'une tâche \{#job-editor\}

**Changer ses réglages** ouvre la tâche dans un éditeur qui se lit comme une phrase :

- à gauche, **ce que fait la tâche** — description, statuts, rapport, options d'exécution selon sa nature ;
- à droite, **Active**, **Quand** (une heure saisie d'un bloc, `03:00`, ou un intervalle en minutes) et **À quel rythme** (pause entre deux envois, nombre en parallèle) ;
- en dessous, une phrase qui résume le tout, par exemple *Chaque jour à 03:00, les factures en 9904 (toutes dates) sont renvoyées, 4 à la fois.*

| Nature | Contenu de l'éditeur |
|---|---|
| Tâches propres à NomaUBL (relevés, rétention, rapport d'utilisation) | Intervalles, plage de silence, jours de rétention — *Compter ce qui serait supprimé* compte ce que la purge retirerait avec les jours enregistrés ; le rapport d'utilisation explique ce qu'il envoie et propose *Montrer les données envoyées* |
| **Lot** | Libellé, intervalle ou heure quotidienne, **Source** (*BI Publisher (JD Edwards)*, *Le dossier du modèle*, *Les dossiers surveillés*), modèle de document, mode et options ; **Exécuter sur chaque serveur** quand plusieurs serveurs partagent une même base |
| **Synthèse** | Rapport (erreurs d'intégration, toutes les factures archivées, une analyse ou un tableau de bord enregistré de l'Explorateur, la synthèse de facturation, les statistiques), période, destinataires, gravités, filtres sur colonnes, objet et texte ; **Essayer (rien n'est envoyé)** et **Envoyer maintenant** utilisent la synthèse enregistrée |
| **Renvoi automatique** | **Statuts renvoyés** — erreurs techniques uniquement, jamais 9905 —, jours en arrière, pause entre deux envois, nombre en parallèle |
| **Contrôle du cycle de vie** | Intégrité avec la plateforme, ordre du cycle de vie, *Enregistrer / nettoyer ce qui est trouvé*, *Envoyer les notifications* |

**Enregistrer et appliquer** écrit la tâche là où l'écrit la page de NomaUBL, puis recharge les planifications de NomaUBL ; **Supprimer** retire un lot, une synthèse, un renvoi ou un contrôle. Le sens de chaque champ est celui des pages de NomaUBL : [lots](../sync/scheduled-jobs/overview.md), [synthèses quotidiennes](../sync/scheduled-jobs/daily-digest.md), [renvois automatiques](../sync/scheduled-jobs/auto-retry.md), [contrôles du cycle de vie](../sync/scheduled-jobs/lifecycle-checks.md).

**Nouvelle tâche** demande la nature — *Lot*, *Synthèse*, *Renvoi automatique*, *Contrôle du cycle de vie* — et un nom, puis ouvre l'éditeur sur les valeurs par défaut de NomaUBL. Une tâche inactive peut être enregistrée incomplète (une synthèse sans destinataire, un lot sans déclencheur ni modèle) et complétée plus tard.

---

## Tâches exécutées par Nomaflow \{#nomaflow-jobs\}

L'application NomaUBL livre des tâches Nomaflow qui pilotent NomaUBL depuis Liberty. Elles se lancent à la main, se planifient et se consultent comme toute tâche : voir [Lancer une tâche depuis le menu d'une application](../../liberty/nomaflow/jobs/run-from-menu.md), [Planifications](../../liberty/nomaflow/jobs/schedules.md) et [Historique des exécutions](../../liberty/nomaflow/runs/history.md). Chacune s'exécute sur l'environnement NomaUBL choisi pour la tâche (voir [Mise en place](./setup.md)).

| Tâche | Rôle |
|---|---|
| **Import plateforme** (`nomaubl-platform-import`) | Lance l'[import](../sync/import.md) de NomaUBL — le devenir des factures envoyées et en attente (9906) — et le suit jusqu'à la fin |
| **Récupération des statuts** (`nomaubl-status-retrieval`) | Lance la [récupération des statuts](../sync/retrieve-statuses.md) de NomaUBL — les événements de la plateforme depuis la dernière récupération — et la suit jusqu'à la fin |
| **Lancer une tâche de NomaUBL** (`nomaubl-run-job`) | Fait exécuter tout de suite une tâche planifiée de NomaUBL et attend sa fin |
| **Copier les tables JD Edwards pour l'Explorateur** (`nomaubl-jde-copy`, `nomaubl-jde-copy-full`) | Alimente l'explorateur de données quand la base de NomaUBL n'accède pas à celle de JD Edwards — voir [La base de l'Explorateur de données](./setup.md#explorer-database) |
| **Utilisateurs Liberty vers NomaUBL** (`nomaubl-users-sync`) | Donne aux utilisateurs de Liberty leur compte NomaUBL, avec le rôle qui correspond à leurs rôles Liberty — voir [Les comptes NomaUBL des utilisateurs de Liberty](./setup.md#users-sync) |
| **Articles et carnet d'adresses depuis JD Edwards** (`nomaubl-reference-sync`) | Alimente les données de référence de la facturation depuis JD Edwards — articles, carnet d'adresses, centres de coûts, comptes, codes TVA — ; sa planification *Every night* (02:30) est désactivée à la livraison — voir [Synchronisées depuis JD Edwards](./reference-data.md#sync) |
| **Créer les tables de nomaubl** (`nomaubl-init-db`) | Crée ou complète les tables de la facturation et ajoute ce qui est livré — à lancer une fois après chaque mise à jour — voir [Les tables de la facturation](./setup.md#invoicing-tables) |
| **Corpus de démonstration NomaUBL** (`nomaubl-demo-data`) | Remplit une instance de démonstration de factures fictives, ou la réinitialise — voir [Corpus de démonstration](#demo-corpus) |

Les entrées **Synchronisation → Import plateforme**, **Synchronisation → Récupération des statuts**, **Paramétrage → Utilisateurs et sécurité → Utilisateurs Liberty vers NomaUBL** et **Paramétrage → Administration → Corpus de démonstration** ouvrent la page de la tâche : lancement, planifications et dernières exécutions. Une exécution lancée à la main agit dans NomaUBL au nom de l'utilisateur qui l'a lancée — celle d'un administrateur ou d'un super-utilisateur, au nom du compte de Liberty (voir [Les appels faits au nom du compte de Liberty](./setup.md#as-liberty)) ; une exécution planifiée, au nom du compte de Liberty.

### Ce que garde une exécution \{#run-outcome\}

L'exécution est démarrée dans NomaUBL et suivie jusqu'à ce que NomaUBL la termine ; une exécution déjà en cours dans NomaUBL est attendue, jamais relancée. L'historique garde son bilan : nombre de lignes de journal, d'erreurs et d'avertissements, et les derniers messages de NomaUBL (ses erreurs s'il y en a). **L'exécution échoue quand NomaUBL la termine en erreur** : l'[alerte](../../liberty/nomaflow/notifications.md#job-alerts) de la tâche part alors. Si NomaUBL travaille encore au-delà de l'attente prévue (60 minutes pour l'import et la récupération, 120 pour une tâche de NomaUBL), l'étape cesse d'attendre et échoue ; NomaUBL poursuit son traitement.

### Lancer une tâche de NomaUBL \{#run-nomaubl-job\}

Son paramètre **Tâche de NomaUBL** est une liste lue dans NomaUBL — chaque tâche sous sa nature puis son nom : relevés, lots, synthèses, renvois, contrôles, rétention. L'exécution suit celle que nomme NomaUBL et garde son résumé d'une ligne (`Processed 3/3 document(s)`) à côté des compteurs du journal ; elle échoue avec l'erreur propre à l'exécution. NomaUBL exécute la tâche hors planification : sa pause et la plage de silence ne s'appliquent pas.

Pour planifier les tâches de NomaUBL depuis Liberty, ajouter **une planification par tâche de NomaUBL**, chacune désignant sa tâche. Le contenu d'une tâche reste défini dans NomaUBL (**Changer ses réglages** ci-dessus).

:::warning[Un seul déclencheur par tâche]
Une tâche de NomaUBL planifiée depuis Nomaflow ne doit pas avoir de déclencheur propre dans NomaUBL (ni intervalle, ni heure quotidienne, ou *Active* décoché) : sinon elle s'exécute deux fois.
:::

### Corpus de démonstration \{#demo-corpus\}

**Paramétrage → Administration → Corpus de démonstration** lance la tâche **Corpus de démonstration NomaUBL** sur une instance NomaUBL de **démonstration**, comme le fait *Paramètres › Global* dans NomaUBL — voir [Corpus de démonstration](../installation/demo-corpus.md). **Lancer** demande :

| Paramètre | À la livraison | Effet |
|---|---|---|
| **Remplir le corpus de démonstration, ou le réinitialiser (retire ce que la démo a fait)** | `fill` | `fill` produit des factures fictives par les vrais traitements de NomaUBL ; `reset` retire toutes les factures, enveloppes, notifications, fichiers et documents produits par la démo sur l'instance — sans retour possible. |
| **Factures (remplir)** | 300 | Le nombre de factures. |
| **Mois, jusqu'à ce mois-ci (remplir)** | 6 | Le nombre de mois couverts. |
| **Graine : même graine, même corpus (remplir)** | 2026 | La même graine donne les mêmes factures. |
| **Sources : parmi ubl, jde, pdf, recv (remplir)** | `ubl,jde,pdf,recv` | Les types de source d'où viennent les factures. |
| **Environnement (vide : le principal)** | — | L'environnement NomaUBL rempli ou réinitialisé. |

L'exécution refuse, sans rien lancer, quand l'instance n'est pas une instance de démonstration ou n'écrit pas dans sa base (*Update DB*). Sinon, elle suit la tâche de fond de NomaUBL jusqu'au bout, en inscrit l'avancement et le résultat dans le journal de l'exécution, et échoue quand la tâche de NomaUBL échoue. Elle agit toujours au nom du compte de Liberty et est réservée au rôle *Administrateur de la facturation électronique*.

---

## Intégrité des statuts \{#status-integrity\}

**Synchronisation → Intégrité des statuts** compare les événements de statut de la plateforme à ceux de NomaUBL sur une période, comme le [contrôle d'intégrité](../sync/retrieve-statuses.md#integrity-checks) de NomaUBL, puis enregistre les manquants.

1. **Contrôler…** demande **Du** (une semaine en arrière par défaut), **Au** (aujourd'hui) et une **Société** (vide : toutes), attend NomaUBL et affiche ses chiffres dans un message.
2. Les événements sont listés : numéro de facture, DOC, DCT, société, code plateforme, statut, date et **État** en couleur.
3. Cocher les événements manquants, puis **Enregistrer** (*Enregistrer les événements manquants*), avec ou sans **Envoyer les notifications**, après confirmation.

L'enregistrement ne demande pas de période : les jours portés par les événements cochés sont couverts. Chaque événement est enregistré au titre de sa société — une société dotée de son propre connecteur de statuts est lue par ce connecteur ; des événements de plusieurs sociétés sont enregistrés société après société. Une ligne ouvre sa facture.

| État | Signification |
|---|---|
| **Manquant** | Présent à la plateforme, absent de NomaUBL : peut être enregistré |
| **Enregistré** | Enregistré par la dernière exécution |
| **Remplacé** | Un événement plus récent le couvre déjà |
| **Facture introuvable** | Aucune facture de NomaUBL ne correspond à l'événement |
| **Code inconnu** | Le code de la plateforme est absent du catalogue des statuts |

---

## Ordre du cycle de vie \{#lifecycle-order\}

**Synchronisation → Ordre du cycle de vie** recherche les événements de statut dans le désordre ou en contradiction avec la facture. **Contrôler** lance le contrôle de NomaUBL et affiche ses chiffres ; chaque anomalie présente DOC, DCT, société, **Étape**, **Trouvé**, **Attendu** et son **État** (*Mal placé*, *Dans le désordre*, *Invalide*, *En-tête décalé* ; après nettoyage *Retiré*, *Remis en ordre*, *Réaligné*). Cocher les anomalies, puis **Nettoyer** (*Nettoyer … événement(s) du cycle de vie de leurs factures ?*). Une ligne ouvre sa facture. Ce que vérifie le contrôle : [Ordre du cycle de vie](../sync/retrieve-statuses.md#integrity-checks).

---

## Documents à traiter \{#documents-to-process\}

**Synchronisation → Documents à traiter** traite ce qui attend dans NomaUBL — la page [Récupération des entrées](../sync/fetch-input.md) de NomaUBL — sous forme d'étapes : **Depuis**, **Modèle**, **Documents**, **Options**, **Résultat**, avec **Traiter … sélectionné(s)** au bout du bandeau. La première étape propose quatre sources sous forme de cartes :

| Source | Ce qui est listé |
|---|---|
| **Le dossier du modèle** | Les fichiers en attente dans le dossier d'entrée du modèle choisi |
| **Tâches BI Publisher** | Les tâches BI Publisher de JD Edwards pas encore prises (*Jours en arrière*, *Lister*) ; *le modèle de chaque tâche* oriente chaque tâche selon son rapport, comme le planificateur de NomaUBL |
| **Dossiers surveillés** | Les dossiers que surveille NomaUBL : ce qui y est nouveau, listé ou traité tout de suite (ci-dessous) |
| **Reçues de la plateforme** | **Récupérer les factures reçues** télécharge les factures reçues par la plateforme et les traite |

L'étape **Options** regroupe **Mode** (*Auto*, *Single*, *Burst*, *UBL*), **Envoyer à la plateforme** (*selon les paramètres*, *non*, *oui*), pour BI Publisher la **Langue** et **Extraire** (*entrée*, *sortie*, *les deux*), et les cases à cocher **Remplacer l'existant**, **Durées** et, sur un modèle UBL, **Valider seulement**. **Traiter … sélectionné(s)** demande confirmation ; NomaUBL répond quand tous les documents sont traités. L'étape **Résultat** indique *n traité(s), n en échec sur n* et une ligne par document (OK / KO, statut) ; une ligne se déplie sur son journal ou ses anomalies de validation.

:::info[Spécifique à JDE]
La source BI Publisher lit les tables BI Publisher de JD Edwards ; après traitement, NomaUBL marque chaque tâche comme prise dans JD Edwards, selon ses paramètres.
:::

### Dossiers surveillés \{#watched-folders\}

Avec la source **Dossiers surveillés**, l'étape **Passage** parcourt les dossiers tels qu'enregistrés — les [dossiers surveillés](../management/watched-folders.md) de NomaUBL :

- **Dossier** : *Tous les dossiers* ou l'un d'eux (`#1 – /data/in/invoices → invoices`) ;
- **Depuis (facultatif)** : une date (`aaaa-MM-jj`) qui élargit la fenêtre de chaque dossier pour ce passage ; vide, chaque dossier garde sa propre fenêtre ;
- **Jusqu'au (facultatif)** : une date (`aaaa-MM-jj`) : seuls les fichiers jusqu'à ce jour sont pris — un rattrapage ; la date du dernier passage du dossier ne change pas ;
- **Un fichier (facultatif)** : un nom de fichier ou un motif (`INV_2026*.pdf`) conforme à celui du dossier : seul ce fichier est pris — de nouveau si le remplacement s'applique ;
- **Remplacement** : *Selon chaque dossier*, *Remplacer* ou *Ne pas remplacer* — les factures déjà traitées sont remplacées ou non, au-dessus du réglage de chaque dossier, pour ce seul passage : le choix n'est jamais enregistré ;
- **Essai à blanc** liste ce qui serait pris sans rien traiter ; **Parcourir et traiter** demande confirmation, puis traite ce qui est nouveau.

*Jusqu'au*, *Un fichier* et *Remplacement* demandent NomaUBL 2026.12.09.1 ; un NomaUBL plus ancien les ignore. Le résultat donne une ligne par dossier — **Trouvés**, **Nouveaux**, **Déjà pris**, **Traités**, **En échec**, **Erreur** — et le journal NomaUBL du passage. **Définir les dossiers** ouvre [Paramètres → Dossiers surveillés](./settings-and-security.md#watched-folders).

---

## Accès

Le dossier **Synchronisation** est réservé au rôle *Administrateur de la facturation électronique*. Chaque appel est fait au nom de l'utilisateur connecté : NomaUBL applique en plus ses propres droits — les actions des *Tâches planifiées* demandent `integration.run` dans son rôle NomaUBL ; les appels d'un administrateur passent par le compte de Liberty. Chaque exécution et chaque modification sont inscrites au journal de Liberty avec leur auteur ; le journal de NomaUBL cite l'utilisateur et le compte de Liberty par lequel il est passé.

---

## Conseils & bonnes pratiques

- **Planifier à un seul endroit.** Une tâche est déclenchée soit par le planificateur de NomaUBL, soit par Nomaflow, jamais par les deux.
- **Passer par Nomaflow pour les alertes.** Une exécution Nomaflow échoue quand NomaUBL termine en erreur : l'alerte parvient à l'équipe sans surveillance de l'écran des tâches planifiées.
- **Commencer par un essai à blanc.** Sur les dossiers surveillés, l'essai à blanc montre ce qu'un passage prendrait avant tout traitement.
- **Rattraper sans déplacer le repère.** *Jusqu'au* et *Un fichier* reprennent une période ou un fichier sans toucher à la date du dernier passage des dossiers ni à leur réglage.
- **Enregistrer après contrôle.** Sur Intégrité des statuts, n'enregistrer les événements *Manquant* qu'une fois la période contrôlée validée ; cocher *Envoyer les notifications* quand les règles de notification doivent se déclencher pour eux.
