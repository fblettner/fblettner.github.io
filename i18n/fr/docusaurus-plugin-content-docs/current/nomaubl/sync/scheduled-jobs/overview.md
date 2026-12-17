---
title: Tâches planifiées
description: "L'écran Tâches planifiées de NomaUBL — toutes les tâches que le serveur exécute selon un calendrier (import plateforme et récupération des statuts, cycle d'e-reporting et ses accusés de réception, règlements transmis en 212, accusés de réception des statuts, factures reçues, lots, synthèses, renvois automatiques, contrôles du cycle de vie, rétention, rapport d'utilisation), en direct, groupées par nature, avec lancement immédiat, historique des exécutions, pause / reprise et l'éditeur de chaque tâche — ainsi que les tâches Nomaflow qui pilotent NomaUBL."
keywords: [NomaUBL, tâches planifiées, planificateur, lots, relevés, import plateforme, récupération des statuts, accusés de réception e-reporting, paiements encaissés, 212 Encaissée, accusés de réception des statuts, CDAR, synthèse quotidienne, renvoi automatique, contrôle du cycle de vie, purge de rétention, lancer maintenant, historique des exécutions, pause, Nomaflow, BI Publisher, dossiers surveillés, JD Edwards, SAP, NetSuite, ERP spécifique]
---

# Tâches planifiées

**Synchronisation → Tâches planifiées** liste **toutes les tâches que le serveur NomaUBL exécute selon un calendrier**, une ligne par tâche, relue toutes les dix secondes : les relevés de la plateforme (import, récupération des statuts, factures reçues), le cycle d'e-reporting et ses accusés de réception, les règlements transmis sous forme de statuts et leurs accusés de réception, les lots de documents, les synthèses, les renvois automatiques, les contrôles du cycle de vie, la purge de rétention et le rapport d'utilisation. Chaque ligne indique quand la tâche s'exécute, son état et sa prochaine exécution ; depuis la même ligne, une tâche se lance aussitôt, montre ses exécutions, se met en pause ou s'ouvre dans son éditeur.

La carte *Planificateur* du [Tableau de bord IT](../../application/tech-dashboard.md) compte les mêmes tâches. Les tâches de NomaUBL peuvent aussi être lancées et planifiées comme [tâches Nomaflow](#nomaflow-jobs).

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
  <text x="890" y="189" fill="#94a3b8" fontSize="11" fontFamily="system-ui, sans-serif">▶  ↺  ⏸  ⚙</text>
  <line x1="240" y1="202" x2="960" y2="202" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="217" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Récupération des statuts</text>
  <text x="254" y="229" fill="#64748b" fontSize="8.5" fontFamily="ui-monospace, monospace">status</text>
  <text x="480" y="223" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="600" y="211" width="56" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="628.0" y="222.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">En pause</text>
  <text x="690" y="223" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">toutes les 15 min</text>
  <text x="820" y="223" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="890" y="223" fill="#94a3b8" fontSize="11" fontFamily="system-ui, sans-serif">▶  ↺  ⏵  ⚙</text>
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
  <text x="890" y="291" fill="#94a3b8" fontSize="11" fontFamily="system-ui, sans-serif">▶  ↺  ⏸  ⚙</text>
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
  <text x="890" y="359" fill="#94a3b8" fontSize="11" fontFamily="system-ui, sans-serif">▶  ↺  ⏸  ⚙</text>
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
  <line x1="1000" y1="99.0" x2="961" y2="96" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nljobs-arrow)"/>
  <rect x="1000" y="164" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="179" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">État</text>
  <text x="1010" y="192" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Active · En pause · En cours · Inactive</text>
  <line x1="1000" y1="181.0" x2="648" y2="185" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nljobs-arrow)"/>
  <rect x="1000" y="254" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="269" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Boutons de la ligne</text>
  <text x="1010" y="282" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">lancer · historique · pause · réglages</text>
  <line x1="1000" y1="271.0" x2="920" y2="185" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nljobs-arrow)"/>
</svg>

---

## Les tâches

| Nature | Tâches | Déclencheur réglé dans |
|---|---|---|
| **Relevé** | *Import plateforme* (factures en attente de la plateforme, statut `9906`), *Récupération des statuts* (événements du cycle de vie), *E-reporting* (production et dépôt des e-reportings échus), *Accusés de réception e-reporting* (sort des e-reportings déposés), *Paiements encaissés (212)* (règlements lus dans l'ERP et transmis sous forme de statuts — voir [Statuts transmis](../statuses-sent.md)), *Accusés de réception des statuts (CDAR)* (sort des statuts transmis), *Factures reçues* (factures fournisseur reçues sur la plateforme). | L'éditeur de la tâche : un intervalle en minutes, plus la plage de silence pour l'import et la récupération des statuts. |
| **Lot** | Lots de documents : depuis BI Publisher de JD Edwards, depuis le dossier du modèle ou depuis les [dossiers surveillés](../../management/watched-folders.md). | L'éditeur de la tâche : un intervalle ou une heure quotidienne, et l'exécution décrite plus bas. |
| **Synthèse** | [Synthèses](./daily-digest.md) — un e-mail des erreurs, des factures ou d'un rapport. | L'éditeur de la synthèse. |
| **Reprise** | [Renvois automatiques](./auto-retry.md) — les factures d'un statut d'erreur renvoyées chaque jour. | L'éditeur du renvoi. |
| **Contrôle** | [Contrôles du cycle de vie](./lifecycle-checks.md) — intégrité et ordre des statuts, chaque jour. | L'éditeur du contrôle. |
| **Système** | *Rétention* — la purge quotidienne des tables (voir [Purge de rétention](#retention)) — et *Rapport d'utilisation* (voir [Rapport d'utilisation de la licence](#usage-report)). | L'éditeur de la tâche ; durée de conservation par table. |

Les tâches arrêtées figurent aussi dans la liste, à l'état **Inactive**, pour être activées depuis l'écran.

---

## La liste \{#list\}

- Les tâches sont **groupées par nature** — *Relevé*, *Lot*, *Synthèse*, *Reprise*, *Contrôle*, *Système* — et triées par nom, chaque ligne affichant son nom au-dessus de son identifiant (`import`, `cdar-payments`, `fetchAll.<libellé>`…).
- **En direct (toutes les 10 s)**, coché à l'ouverture, relit la liste toutes les dix secondes.
- Les mêmes lignes s'affichent en **Liste**, en **Tableau** (trié, filtré, exporté comme toute grille) ou en **Graphique**.
- Quand le planificateur de NomaUBL est arrêté, l'écran l'indique au-dessus de la liste : aucune tâche ne démarre.

| Colonne | Contenu |
|---|---|
| **Tâche** | Le nom de la tâche ; les tâches propres à NomaUBL sous leur nom (*Import plateforme*, *Récupération des statuts*, *E-reporting*, *Accusés de réception e-reporting*, *Paiements encaissés (212)*, *Accusés de réception des statuts (CDAR)*, *Factures reçues*, *Rétention*, *Rapport d'utilisation*), les autres sous le nom qui leur a été donné. |
| **Dernière erreur** | L'erreur de la dernière exécution, vide si elle s'est bien terminée. |
| **État** | **Active**, **En pause**, **En cours** ou **Inactive**, en couleur. |
| **Quand** | *toutes les 5 min*, *chaque jour à 02:00*, ou *une fois par jour* pour la rétention et le rapport d'utilisation. |
| **Prochaine exécution** | Date et heure du prochain démarrage. |
| **Dernière exécution**, **Durée (s)**, **Source** | Dans la vue Tableau et dans la fiche de la tâche. |

**Nouvelle tâche** crée un lot, une synthèse, un renvoi ou un contrôle — voir [Nouvelle tâche](#new-job).

### Boutons de la ligne \{#row-buttons\}

Chaque ligne se termine par ses boutons. *Lancer maintenant*, la mise en pause et la reprise demandent l'action **integration-run** dans le rôle NomaUBL de l'utilisateur :

| Bouton | Effet |
|---|---|
| **Lancer maintenant** | Demande *Lancer … maintenant, hors de sa planification ?*, puis fait démarrer la tâche par NomaUBL. La pause et la plage de silence ne s'appliquent pas à cette exécution ; une tâche déjà en cours n'est pas relancée — le bouton est masqué pendant l'exécution. L'exécution est enregistrée comme une exécution planifiée. |
| **Historique des exécutions** | Affiche les exécutions de la tâche à la place de la liste (ci-dessous) ; **Retour** ramène à la liste. |
| **Mettre en pause jusqu'au redémarrage de NomaUBL** | Suspend la tâche : ses déclenchements sont ignorés, ses réglages restent inchangés. Proposé sur une tâche active. Une pause prend fin au redémarrage du serveur : elle ne peut donc pas être oubliée indéfiniment. |
| **Reprendre** | Lève la pause. |
| **Changer ses réglages** | Ouvre l'[éditeur](#job-editor) de la tâche. |

### Exécutions et lignes \{#runs\}

Un clic sur une ligne ouvre la fiche de la tâche : l'onglet **Tâche** (nature, planification, état, dernière et prochaine exécution, durée, source, dernière erreur) et l'onglet **Exécutions**. **Historique des exécutions** ouvre directement les mêmes exécutions.

Ce sont les **cinquante dernières** exécutions de la tâche, de la plus récente à la plus ancienne : chacune avec sa date (**Le**), son **Événement** (*Début*, *Fin*, *Erreur*), sa durée et son **Message** — le bilan d'une ligne de l'exécution. Chaque exécution d'une tâche planifiée — déclenchée par son calendrier, par *Lancer maintenant*, par une tâche Nomaflow ou par l'[option de ligne de commande](../../management/command-line.md#job-runs) correspondante — écrit une ligne de début et une ligne de fin ou d'erreur.

Une exécution s'ouvre sur les **Lignes** qu'elle a écrites sur ce serveur (heure, gravité, module, message — filtrables et exportables comme toute grille), documents d'un lot compris, avec son état (en cours, réussie, en échec) et son bilan sur l'onglet **Exécution**. L'identifiant d'exécution figure aussi dans les lignes du journal du serveur de cette exécution, ce qui permet de rapprocher les deux dans le [Journal du serveur](../../application/diagnostics/server-log.md). Les exécutions en échec apparaissent dans [Diagnostic → Échecs](../../application/diagnostics/failures.md).

---

## Plusieurs serveurs \{#several-servers\}

Quand plusieurs serveurs partagent la base de l'environnement et que **Run the jobs on one server only** est activé ([Global → Several servers](../../configuration/system/global.md#several-servers)), un seul serveur exécute les tâches planifiées ; les autres attendent, sauf les lots réglés sur **Exécuter sur chaque serveur**. Si le serveur qui exécute les tâches s'arrête, un autre prend le relais en moins de deux minutes. Avec le [hub](../../installation/hub.md#one-server), **Exécuter les traitements ici** les déplace vers le serveur choisi.

---

## L'éditeur \{#job-editor\}

**Changer ses réglages** ouvre la tâche dans un éditeur qui se lit comme une phrase :

- à gauche, **ce que fait la tâche** — sa description, ses statuts, son rapport ou son exécution, selon sa nature ;
- sur le côté, **Active**, **Quand** (une heure saisie d'un bloc, `03:00`, ou un intervalle en minutes) et **À quel rythme** (pause entre deux envois, nombre simultané) ;
- en dessous, une phrase qui résume le tout, par exemple *Chaque jour à 03:00, les factures en 9904 (toutes dates) sont renvoyées, 4 à la fois.*

**Enregistrer et appliquer** enregistre la tâche et **recharge aussitôt les planifications de NomaUBL** — une heure ou un intervalle modifié n'attend pas le redémarrage du serveur ; les pauses sont conservées. **Annuler** demande confirmation si quelque chose a changé. **Supprimer** retire un lot, une synthèse, un renvoi ou un contrôle.

### Relevés \{#polls\}

| Tâche | Champs |
|---|---|
| **Import plateforme** | **Intervalle (minutes)** — entre deux relevés de ce que sont devenues les factures envoyées (`9906`) ; `0` = arrêté. **Silence à partir de (HH:mm)** / **Silence jusqu'à (HH:mm)** — voir ci-dessous. |
| **Récupération des statuts** | **Intervalle (minutes)** — entre deux récupérations des statuts du cycle de vie auprès de la plateforme ; `0` = arrêté. **Silence à partir de** / **Silence jusqu'à**. |
| **E-reporting** | **Intervalle (minutes)** — entre deux cycles d'e-reporting (les e-reportings échus produits et transmis) ; `0` = arrêté. |
| **Accusés de réception e-reporting** | **Intervalle (minutes)** — entre deux interrogations de la plateforme sur les e-reportings envoyés et pas encore acquittés ; `0` = arrêté. Voir [E-reporting](../../application/ereporting.md). |
| **Paiements encaissés (212)** | **Intervalle (minutes)** — entre deux lectures des règlements : reçus, transmis en 212 *Encaissée*, et, s'ils sont paramétrés, payés aux fournisseurs, transmis en 211 *Paiement transmis* ; `0` = arrêté. Voir [Statuts transmis](../statuses-sent.md#payments). |
| **Accusés de réception des statuts (CDAR)** | **Intervalle (minutes)** — entre deux interrogations de la plateforme sur les statuts transmis et pas encore acquittés ; `0` = arrêté. Voir [Statuts transmis](../statuses-sent.md#acknowledgement). |
| **Factures reçues** | **Intervalle (minutes)** — entre deux récupérations des factures fournisseur reçues sur la plateforme ; `0` = arrêté. |

La **plage de silence** est une plage horaire quotidienne pendant laquelle l'import plateforme et la récupération des statuts ne s'exécutent pas — à placer sur une campagne d'envoi, pour que les relevés par facture ne s'accumulent pas pendant que la plateforme intègre le lot. Elle peut passer minuit ; les deux champs vides, il n'y a pas de plage de silence. Les mêmes champs figurent dans [Job defaults](../../configuration/system/global.md#quiet-window).

### Lots de documents \{#batch-jobs\}

| Champ | Description |
|---|---|
| **Libellé** | Nom affiché dans la liste (par ex. `Factures de la nuit`). |
| **Source** | **BI Publisher (JD Edwards)**, **Le dossier du modèle** (les fichiers en attente dans le dossier d'entrée du modèle — un [dossier surveillé](../../management/watched-folders.md#input-folder-mode) qui pointe sur ce dossier fait de même) ou **Les dossiers surveillés** (le passage des [dossiers surveillés](../../management/watched-folders.md)). |
| **Dossier** *(dossiers surveillés)* | **Tous les dossiers** ou l'un d'eux. |
| **Modèle de document** | Le modèle appliqué — sa propre source distingue un document XML d'un document UBL. |
| **Mode** *(modèle XML)* | `AUTO` laisse NomaUBL décider ; `SINGLE` et `BURST` imposent la stratégie de sortie ; `UBL` ne produit que l'UBL. |
| **Extraire** *(BI Publisher)* | **XML d'entrée**, **Fichiers de sortie** ou **Les deux**. |
| **Langue** *(BI Publisher)* | Une langue BI Publisher, par ex. `FR` ; vide = toutes. |
| **Transmettre à la plateforme** *(modèle UBL)* | **Selon les réglages** (le type de document décide), **Oui** ou **Non**. |
| **Remplacer l'existant** | Coché : les documents déjà présents dans NomaUBL sont retraités (écrasés) ; décoché : ils sont ignorés. |
| **Non transmis à la plateforme** *(modèle XML)* | Coché : la tâche n'envoie jamais à la plateforme — elle ne produit que l'UBL / le PDF. |
| **Valider seulement** *(modèle UBL)* | Coché : l'UBL est validé, pas envoyé. |
| **Toutes les … minutes** / **Ou chaque jour à** | Le déclencheur : un intervalle (`0` = arrêté), ou une heure quotidienne à la place. Ni l'un ni l'autre : le lot ne s'exécute que lancé à la main. |
| **Exécuter sur chaque serveur** | Coché : avec [plusieurs serveurs sur une même base](#several-servers), ce lot s'exécute sur chacun d'eux (dossiers propres à chaque serveur) et pas seulement sur celui qui exécute les tâches. |

:::info[Spécifique à JDE]
La source BI Publisher lit la file BI Publisher de JD Edwards ; *Extraire* et *Langue* ne s'appliquent qu'à elle.
:::

### Synthèses, renvois automatiques, contrôles du cycle de vie

Chaque nature a son propre formulaire : voir [Synthèse quotidienne](./daily-digest.md), [Renvoi automatique](./auto-retry.md) et [Contrôles du cycle de vie](./lifecycle-checks.md).

### Purge de rétention \{#retention\}

La purge de rétention quotidienne limite les tables que rien d'autre ne limite. Elle s'exécute toutes les 24 heures, la première fois cinq minutes après le démarrage du serveur.

| Champ | Défaut | Table |
|---|---|---|
| **Journal de traitement (jours)** | `0` | Lignes de début, de fin et d'erreur de chaque fichier dans le journal d'exécution (`F564237`). Valeur conseillée `180`. |
| **Durées des étapes (jours)** | `0` | Lignes de durée par étape écrites par le profil de débogage (`F564237`). Valeur conseillée `30`. |
| **Exécutions des tâches (jours)** | `0` | Lignes d'exécution des tâches planifiées (`F564237`). Valeur conseillée `90`. |
| **Erreurs de validation des factures terminées (jours)** | `0` | Erreurs (`F564236`) des factures dans un statut final. Valeur conseillée `365`. |
| **Notifications (jours)** | `90` | Notifications de la boîte de réception (`F564253`). Vide = 90 jours ; `0` = conservation illimitée. |

Vide ou `0` conserve une table sans limite. La purge est donc **arrêtée par défaut, sauf pour les notifications**, qui gardent leurs 90 jours : une mise à jour ne supprime rien d'elle-même. **Compter ce qui serait supprimé** indique ce que chaque table perdrait avec les durées **enregistrées** — enregistrer d'abord, puis compter. Les mêmes valeurs figurent dans [Job defaults → Retention](../../configuration/system/global.md#retention) ; la ligne de commande propose `java -jar nomaubl.jar -purge <configFile> [--dry-run]`.

### Rapport d'utilisation de la licence \{#usage-report\}

Une fois par jour — la première fois dix minutes après le démarrage du serveur — le serveur envoie à l'outil de licence, avec la clé de licence : le nombre de factures par mois (émises et reçues), le nombre de comptes actifs, le nom de l'environnement, la version et une empreinte qui distingue deux installations. Aucun contenu de facture, aucun nom d'utilisateur.

La tâche n'a aucun réglage : **Montrer les données envoyées** affiche les données exactes du prochain envoi. L'historique des exécutions montre ce que chaque envoi contenait et la réponse reçue ; un envoi en échec est l'erreur de l'exécution. **Lancer maintenant** et la mise en pause fonctionnent comme pour les autres tâches. Sans clé de licence, la tâche est **Inactive**.

---

## Nouvelle tâche \{#new-job\}

**Nouvelle tâche** demande le **Type** et un **Nom** :

| Type | Crée |
|---|---|
| **Lot** | Des documents de BI Publisher, d'un dossier ou des dossiers surveillés. Le nom est le libellé affiché dans la liste ; la tâche reste inactive tant qu'elle n'a pas de déclencheur. |
| **Synthèse** | Un e-mail des erreurs, des factures ou d'un rapport. |
| **Renvoi automatique** | Les factures d'un statut renvoyées. |
| **Contrôle du cycle de vie** | L'intégrité et l'ordre des statuts. |

Le nom d'une synthèse, d'un renvoi ou d'un contrôle se compose de lettres, de chiffres, de `-` et de `_` : il devient le nom du fichier de NomaUBL. **Créer** ouvre la nouvelle tâche dans son éditeur, sur les valeurs par défaut de NomaUBL. Une tâche inactive peut être enregistrée incomplète (une synthèse sans destinataire, un lot sans déclencheur ni modèle) et complétée plus tard.

---

## Tâches exécutées par Nomaflow \{#nomaflow-jobs\}

L'application NomaUBL livre des tâches Nomaflow qui pilotent NomaUBL. Elles se lancent à la main, se planifient et se consultent comme toute tâche de Liberty Next : voir [Lancer une tâche depuis le menu d'une application](../../../liberty/nomaflow/jobs/run-from-menu.md), [Planifications](../../../liberty/nomaflow/jobs/schedules.md) et [Historique des exécutions](../../../liberty/nomaflow/runs/history.md). Chacune s'exécute sur l'environnement NomaUBL choisi pour la tâche (voir [Plusieurs environnements](../../installation/application.md#environments)).

| Tâche | Rôle |
|---|---|
| **Import plateforme** (`nomaubl-platform-import`) | Lance l'[import plateforme](../import.md) de NomaUBL — le sort des factures envoyées et en attente (`9906`) — et le suit jusqu'à la fin. |
| **Récupération des statuts** (`nomaubl-status-retrieval`) | Lance la [récupération des statuts](../retrieve-statuses.md) de NomaUBL — les événements de la plateforme depuis la dernière récupération — et la suit jusqu'à la fin. |
| **Lancer une tâche de NomaUBL** (`nomaubl-run-job`) | Fait exécuter tout de suite une tâche planifiée de NomaUBL et attend sa fin — voir [plus bas](#run-nomaubl-job). |
| **Copier les tables JD Edwards pour l'Explorateur** (`nomaubl-jde-copy`, `nomaubl-jde-copy-full`) | Alimente l'explorateur de données quand la base de NomaUBL n'accède pas à celle de JD Edwards — voir [La base de l'Explorateur de données](../../installation/application.md#explorer-database). |
| **Utilisateurs Liberty vers NomaUBL** (`nomaubl-users-sync`) | Donne aux utilisateurs leur compte NomaUBL, avec le rôle qui correspond à leurs rôles — voir [Utilisateurs](../../configuration/security/users.md). |
| **Articles et carnet d'adresses depuis JD Edwards** (`nomaubl-reference-sync`) | Alimente les données de référence de la facturation depuis JD Edwards — voir [Données de référence](../../application/reference-data.md). |
| **Créer les tables de nomaubl** (`nomaubl-init-db`) | Crée ou complète les tables de la facturation — voir [Les tables de la facturation](../../installation/application.md#invoicing-tables). |
| **Corpus de démonstration NomaUBL** (`nomaubl-demo-data`) | Remplit une instance de démonstration de factures fictives, ou la réinitialise — voir [Corpus de démonstration](../../installation/demo-corpus.md#from-the-menu). |

**Synchronisation → Import plateforme** et **Synchronisation → Récupération des statuts** ouvrent la page de leur tâche : lancement, planifications et dernières exécutions. Une exécution lancée à la main agit dans NomaUBL au nom de l'utilisateur qui l'a lancée ; une exécution planifiée, au nom du compte de l'application (voir [Les appels faits au nom du compte de l'application](../../installation/application.md#as-liberty)).

### Ce que garde une exécution \{#run-outcome\}

L'exécution est démarrée dans NomaUBL et suivie jusqu'à ce que NomaUBL la termine ; une exécution déjà en cours dans NomaUBL est attendue, jamais relancée. L'historique garde son bilan : nombre de lignes de journal, d'erreurs et d'avertissements, et les derniers messages de NomaUBL (ses erreurs s'il y en a). **L'exécution échoue quand NomaUBL la termine en erreur** : l'[alerte](../../../liberty/nomaflow/notifications.md#job-alerts) de la tâche part alors. Si NomaUBL travaille encore au-delà de l'attente prévue (60 minutes pour l'import et la récupération, 120 pour une tâche de NomaUBL), l'étape cesse d'attendre et échoue ; NomaUBL poursuit son traitement.

### Lancer une tâche de NomaUBL \{#run-nomaubl-job\}

Son paramètre **Tâche de NomaUBL** est une liste lue dans NomaUBL — chaque tâche sous sa nature puis son nom : relevés, lots, synthèses, renvois, contrôles, rétention. L'exécution suit celle que nomme NomaUBL et garde son résumé d'une ligne (`Processed 3/3 document(s)`) à côté des compteurs du journal ; elle échoue avec l'erreur propre à l'exécution. NomaUBL exécute la tâche hors planification : sa pause et la plage de silence ne s'appliquent pas.

Pour planifier les tâches de NomaUBL avec Nomaflow, ajouter **une planification par tâche de NomaUBL**, chacune désignant sa tâche. Le contenu d'une tâche reste défini dans son [éditeur](#job-editor).

:::warning[Un seul déclencheur par tâche]
Une tâche de NomaUBL planifiée depuis Nomaflow ne doit pas avoir de déclencheur propre (ni intervalle, ni heure quotidienne, ou *Active* décoché) : sinon elle s'exécute deux fois.
:::

---

## Accès

**Synchronisation → Tâches planifiées** est réservé au rôle *Administrateur de la facturation électronique*. Chaque appel est fait au nom de l'utilisateur connecté : NomaUBL applique en plus ses propres droits — *Lancer maintenant*, la mise en pause, la reprise, *Enregistrer et appliquer* et *Supprimer* demandent l'action **integration-run** dans son [rôle](../../configuration/security/roles.md) NomaUBL. Chaque exécution et chaque modification sont journalisées avec leur auteur.

---

## Conseils & bonnes pratiques

- **Planifier à un seul endroit.** Une tâche est déclenchée soit par le planificateur de NomaUBL, soit par une planification Nomaflow, jamais par les deux.
- **Passer par les tâches Nomaflow pour les alertes.** Une exécution Nomaflow échoue quand NomaUBL termine en erreur : l'alerte parvient à l'équipe sans qu'il faille surveiller l'écran.
- **Lire la colonne État avant une campagne.** Mettre en pause la récupération des statuts ou poser une plage de silence, envoyer, puis reprendre.
- **Tester un nouveau lot avec Lancer maintenant** avant de lui donner un déclencheur.
- **Ouvrir l'historique d'une tâche en échec** avant son éditeur : le message de chaque exécution nomme souvent la cause.
- **Activer la rétention progressivement** — partir des durées conseillées, *Compter ce qui serait supprimé*, puis enregistrer.
