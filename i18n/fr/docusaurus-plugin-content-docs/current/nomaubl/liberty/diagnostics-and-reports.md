---
title: Diagnostic, rapports et références dans Liberty
description: "Le diagnostic de NomaUBL dans Liberty (règles en échec, événements d'intégration par événement ou par facture avec le détail de l'erreur, échecs, journal de traitement par exécution ou à plat, menu de chaque ligne pour suivre l'erreur et interroger l'assistant, pagination de NomaUBL, journal des envois vers l'ERP, journal du serveur), les rapports (contrôles d'intégrité, audit, implémentation, technique), les écrans de documentation, l'e-reporting, la déclaration de TVA et l'e-annuaire — ce qui diffère des pages de NomaUBL."
keywords: [NomaUBL, Liberty, diagnostic, événements d'intégration, journal des intégrations, ERP, règles en échec, échecs, journal de traitement, journal du serveur, contrôles d'intégrité, rapport d'audit, e-reporting, déclaration de TVA, CA3, Excel du comptable, e-annuaire, annuaire PPF, assistant, référence des statuts, JD Edwards, SAP, NetSuite, ERP spécifique]
---

# Diagnostic, rapports et références dans Liberty

Cette page rassemble les fonctions de NomaUBL que Liberty présente sous forme de listes à consulter et de rapports à produire : le **diagnostic** et le **journal du serveur** (menu *IT*), les **rapports** (menu *Rapports*), la **documentation** (menu *Documentation*) et trois pages d'*Au quotidien* — **E-reporting**, **Déclaration de TVA** et **E-Annuaire**. NomaUBL produit chaque chiffre, chaque rapport et chaque réponse ; Liberty les présente et relie chaque ligne à sa destination.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 462" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nlg-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nlg-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nlg-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nlg-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="416" rx="14" fill="url(#nlg-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Événements d'intégration</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Constats de validation et d'intégration de la période ; un événement ouvre sa facture, ou son détail.</text>
  <rect x="240" y="80" width="117" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="94.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">30 derniers jours ▾</text>
  <rect x="365" y="79" width="162" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="366" y="80" width="42" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="387.0" y="94.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Tous</text>
  <line x1="409" y1="84" x2="409" y2="98" stroke="#334155" strokeWidth="1"/>
  <text x="428.5" y="94.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">UBL</text>
  <line x1="448" y1="84" x2="448" y2="98" stroke="#334155" strokeWidth="1"/>
  <text x="487.5" y="94.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Intégration</text>
  <rect x="543" y="86" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="560" y="95" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Non rapprochés seulement</text>
  <rect x="240" y="111" width="153" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="241" y="112" width="72" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="277.0" y="126.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Événements</text>
  <line x1="314" y1="116" x2="314" y2="130" stroke="#334155" strokeWidth="1"/>
  <text x="353.5" y="126.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Par facture</text>
  <rect x="401" y="112" width="130" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="411" y="126.5" fill="#475569" fontSize="9" fontFamily="system-ui, sans-serif">Rechercher…</text>
  <rect x="539" y="112" width="57" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="567.5" y="126.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Filtres</text>
  <rect x="602" y="112" width="57" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="630.5" y="126.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Grouper</text>
  <rect x="665" y="112" width="72" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="701.0" y="126.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Exporter ▾</text>
  <rect x="240" y="146" width="720" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="163.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NIVEAU</text>
  <text x="330" y="163.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LE</text>
  <text x="440" y="163.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DOC</text>
  <text x="500" y="163.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SOCIÉTÉ</text>
  <text x="570" y="163.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RÈGLE</text>
  <text x="680" y="163.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MESSAGE</text>
  <rect x="240" y="178" width="720" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <rect x="250" y="183.0" width="46" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="273.0" y="194.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Erreur</text>
  <text x="330" y="194.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">02/12 09:12</text>
  <text x="440" y="194.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1042</text>
  <text x="500" y="194.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="570" y="194.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">BR-FR-12</text>
  <text x="680" y="194.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Adresse électronique de l'acheteur absente</text>
  <rect x="240" y="208" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="250" y="213.0" width="46" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="273.0" y="224.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Avert.</text>
  <text x="330" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">02/12 08:47</text>
  <text x="440" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1041</text>
  <text x="500" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="570" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">BR-CO-15</text>
  <text x="680" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Total TVA différent de la ventilation</text>
  <rect x="240" y="238" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="250" y="243.0" width="46" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="273.0" y="254.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Erreur</text>
  <text x="330" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">01/12 18:03</text>
  <text x="440" y="254.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="500" y="254.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="570" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">JDE-LOOKUP</text>
  <text x="680" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Tiers introuvable dans le carnet d'adresses</text>
  <rect x="520" y="196" width="250" height="126" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="534" y="218" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Ouvrir la facture</text>
  <text x="534" y="240" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Ouvrir le détail de l'erreur</text>
  <text x="534" y="262" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Journal de traitement de ce fichier</text>
  <text x="534" y="284" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Seulement cette règle</text>
  <line x1="528" y1="291" x2="762" y2="291" stroke="#1f2937" strokeWidth="1"/>
  <text x="534" y="306" fill="#a78bfa" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Demander à l'assistant</text>
  <rect x="600" y="332" width="340" height="66" rx="8" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="612" y="350" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">DÉTAIL DE L'ERREUR</text>
  <text x="612" y="368" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Niveau · règle et ce qu'elle vérifie · où et quand</text>
  <text x="612" y="384" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Ce qui a échoué · valeurs contrôlées</text>
  <text x="240" y="422" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Lignes par page 50 · 1–50 sur 12 480 — lues page par page et triées par NomaUBL</text>
  <rect x="20" y="130" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="145" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Deux vues</text>
  <text x="30" y="158" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">chaque événement, ou par facture</text>
  <line x1="200" y1="147.0" x2="238" y2="123" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlg-arrow)"/>
  <rect x="20" y="240" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="255" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Menu de la ligne</text>
  <text x="30" y="268" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">suivre l'erreur</text>
  <line x1="200" y1="257.0" x2="520" y2="236" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlg-arrow)"/>
  <rect x="20" y="402" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="417" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Pagination</text>
  <text x="30" y="430" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">celle de NomaUBL, sans plafond</text>
  <line x1="200" y1="419.0" x2="236" y2="418" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlg-arrow)"/>
  <rect x="1000" y="20" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="35" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Catégorie</text>
  <text x="1010" y="48" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">tous, UBL ou intégration</text>
  <line x1="1000" y1="37.0" x2="527" y2="84" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlg-arrow)"/>
  <rect x="1000" y="66" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="81" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Non rapprochés</text>
  <text x="1010" y="94" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">sans facture rattachée</text>
  <line x1="1000" y1="83.0" x2="689" y2="95" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlg-arrow)"/>
  <rect x="1000" y="112" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="127" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Outils de la grille</text>
  <text x="1010" y="140" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">filtrer, regrouper, exporter</text>
  <line x1="1000" y1="129.0" x2="739" y2="124" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlg-arrow)"/>
  <rect x="1000" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Demander à l'assistant</text>
  <text x="1010" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">la question cite la ligne</text>
  <line x1="1000" y1="267.0" x2="770" y2="302" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlg-arrow)"/>
  <rect x="1000" y="342" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="357" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Détail de l'erreur</text>
  <text x="1010" y="370" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">comme la fenêtre NomaUBL</text>
  <line x1="1000" y1="359.0" x2="940" y2="362" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlg-arrow)"/>
</svg>

---

## Diagnostic \{#diagnostics\}

**IT → Diagnostic** regroupe quatre écrans qui suivent une erreur comme le fait NomaUBL, ainsi que le **Journal des intégrations** des factures envoyées à l'ERP. Chacun s'ouvre sur sa propre période (les 30 derniers jours, les 7 derniers pour le journal de traitement) et dispose des outils de la grille — recherche, filtres, regroupement, colonnes, export. Documentation NomaUBL : [Diagnostic](../application/diagnostics/overview.md).

| Écran | Dans Liberty |
|---|---|
| **Règles en échec** | Les règles en échec sur la période, les plus fréquentes d'abord, présentées en liste de lecture regroupée par source — chacune avec ses occurrences, ses factures, ses nombres par niveau et *Ce que vérifie la règle*. L'onglet *Ses événements* donne les événements de la règle. Voir [Erreurs d'intégration](../application/diagnostics/integration-errors.md). |
| **Événements d'intégration** | Les constats de validation et d'intégration, les plus récents d'abord ; *Non rapprochés seulement* ne garde que les événements sans facture. Deux vues : **Événements**, une ligne par événement, et **Par facture** — la vue détaillée de NomaUBL : tous les événements des factures que la période retrouve, rassemblés sous leur facture. Un clic ouvre la [fenêtre de facture](./invoices.md#invoice) de l'événement, ou son **Détail de l'erreur** quand il n'en désigne aucune. |
| **Échecs** | Tous les échecs dans une seule liste, quelle que soit leur origine — *Validation*, *Rejet*, *Échec*, *Traitement*, *Tâche* —, présentés en liste de lecture regroupée par jour ; *Non résolus seulement* écarte ceux qui sont résolus. Un clic ouvre son **Détail de l'erreur**. Voir [Échecs](../application/diagnostics/failures.md). |
| **Journal de traitement** | Deux vues : **Étapes** — chaque exécution avec son fichier, son mode, son modèle, son flux, sa durée, son statut et son nombre d'étapes — et **À plat**, chaque événement sur sa ligne avec son étape. *Exécutions* affiche les *Traitements*, les *Tâches planifiées* ou *Toutes*. Voir [Journal de traitement](../application/diagnostics/processing-log.md). |
| **Journal des intégrations** | Propre à Liberty : chaque facture envoyée à un ERP et sa réponse — *Intégrée*, *Refusée* avec le motif, *Test (non envoyée)*, *Numéro pris* —, les refus d'abord, le dernier envoi de chaque facture sauf si **Tous les envois** vaut *Y* ; **Renvoyer** sur un envoi refusé. Voir [Journal des intégrations](./erp-integrations.md#log). |

Sur *Règles en échec* et *Événements d'intégration*, la catégorie de NomaUBL figure en haut : **Tous**, **UBL** (les règles de validation) ou **Intégration** (les erreurs de traitement).

### Suivre une erreur \{#diagnostics-menu\}

Le menu d'une ligne propose les suites possibles, chaque entrée n'apparaissant que si la ligne porte ce dont elle a besoin :

| Entrée | Sur | Ouvre |
|---|---|---|
| **Ouvrir la facture** | Événements d'intégration, Échecs | La [fenêtre de facture](./invoices.md#invoice). |
| **Ouvrir le détail de l'erreur** | Événements d'intégration | La fiche de l'événement — le niveau, la règle et ce qu'elle vérifie, l'endroit et le moment, le document dans la mesure où il est connu, ce qui a échoué et les valeurs contrôlées —, qu'il désigne une facture ou non. |
| **Journal de traitement de ce fichier** | Événements d'intégration, Échecs | Le journal de traitement restreint au fichier. |
| **Son exécution dans les tâches planifiées** | Échecs | Pour l'échec d'une tâche, les lignes écrites par son exécution, comme dans les [tâches planifiées](./sync-and-jobs.md#runs). |
| **Seulement cette règle** / **Les événements de cette règle** | Événements d'intégration / Échecs | Les événements d'intégration de la règle sur la même période. |
| **Demander à l'assistant** | Les quatre écrans | L'[assistant](./overview.md#assistant) de Liberty, avec une question qui reprend les valeurs de la ligne — niveau, source, règle, message, facture, fichier —, dans la langue de l'utilisateur. |

### Pagination de NomaUBL \{#diagnostics-paging\}

Les listes n'ont pas de plafond : elles sont lues page par page avec la pagination de NomaUBL (*1–50 sur 12 480*), et un tri sur une colonne est fait par NomaUBL sur toute la période — pour les événements d'intégration et le journal à plat. Les échecs restent du plus récent au plus ancien, seul ordre que NomaUBL leur donne ; les exécutions sont appariées sur toute la période, puis triées et paginées.

### Journal du serveur \{#server-log\}

**IT → Journal du serveur** lit la fin du journal du serveur de NomaUBL — *Lire les derniers* 64 Ko à 2048 Ko —, une ligne par entrée avec sa gravité, son module et son sous-module. Il se relit toutes les 15 secondes. Voir [Journal du serveur](../application/diagnostics/server-log.md).

---

## Rapports \{#reports\}

**Rapports** ouvre une page par rapport, produit par NomaUBL. Documentation NomaUBL : [Rapports](../application/reports/overview.md).

- **Contrôles d'intégrité** — les contrôles paramétrés dans NomaUBL, chacun avec **Exécuter**, **Voir le SQL**, son connecteur, ses colonnes clés, sa cible et ce qui est comparé. Une exécution indique les anomalies trouvées et le nombre de lignes dans la source et dans la cible, chaque ligne de la grille étant une anomalie. Un contrôle qui peut intégrer prend les lignes cochées : **Intégrer n sélectionné(s)** extrait et traite ces travaux BI Publisher comme un traitement normal, après confirmation.
- **Rapport d'audit** — la *Langue*, le *Format*, la *Période*, la *Date* (date de facture ou dernière mise à jour), le *Sens* et la *Société*, les sections cochées sous forme de cartes, et *Exécuter aussi les contrôles d'intégrité avec JD Edwards*. **Faire le rapport** le lance dans NomaUBL et suit sa progression étape par étape ; le fichier est téléchargé, et NomaUBL en garde une copie dans son dossier de rapports. Un rapport Markdown se lit aussi dans la page.
- **Rapport d'implémentation** et **Rapport technique** — produits immédiatement, avec leurs options (date en couverture, clés techniques, détail de l'API, extraits de code).

---

## Documentation \{#documentation\}

Le menu **Documentation** présente ce que NomaUBL dit de lui-même.

- **Site de documentation** — ouvre cette section de docs.nomana-it.fr dans un nouvel onglet.
- **Versions → Notes de version** — ce que chaque version de NomaUBL a apporté. **Mises à jour** — chaque installation et mise à jour avec son rapport : avertissements, ce qui est à corriger à la main, changements de la base, paramètres ajoutés, fichiers rafraîchis ou installés, XSL fusionnées, sauvegarde. Voir [Notes de version](../release-notes.md) et [Mise à jour](../installation/upgrade.md).
- **Facturation électronique** — *Référence des statuts*, *Codes motif*, *Référence UBL*, *Règles de gestion*, *Repères des règles de gestion*, *Jeux de règles*, *Schematrons* : chacun présenté en liste de lecture — regroupée par phase, catégorie ou famille, quelques pastilles pour la restreindre, l'entrée choisie lue à côté. *Jeux de règles* s'ouvre sur les champs UBL exigés par un jeu, *Schematrons* sur les contrôles d'un pack.
- **Développeur** — *Tables* (avec leurs colonnes), *Clés de configuration* (filtrées par réglage et par état), *Flux* (le déroulement des traitements de NomaUBL) et *API* (les routes de NomaUBL, filtrées par groupe et par méthode, avec le droit que chacune demande).

Les pages NomaUBL correspondantes : [Référence des statuts](../references/status-reference.mdx), [Codes motifs](../references/reason-codes.mdx), [Référence UBL](../references/ubl-reference.mdx), [Règles métier](../references/business-rules.mdx), [Jeux de règles](../ubl-tools/rule-sets.md), [Schematrons](../references/schematrons.md), [Tables de la base](../references/database-tables.md), [Référence développeur](../references/developer.md).

---

## E-reporting \{#e-reporting\}

**Au quotidien → E-reporting** présente les e-reportings déclarés à la plateforme (flux 10.1 et 10.3) sous forme de liste de lecture regroupée par société, avec des pastilles sur le statut, le sens et le type de document. Un rapport s'ouvre sur ses onglets : *Rapport*, *Historique*, *Totaux par type d'opération* et *Factures* — une facture ouvre la [fenêtre de facture](./invoices.md#invoice). Documentation NomaUBL : [E-Reporting](../application/ereporting.md).

| Action | Effet |
|---|---|
| **Générer…** | La société, les flux, le type de document et la période. Société vide : toutes les sociétés paramétrées dans NomaUBL ; période vide : la prochaine période de chaque société. Les rapports sont validés et envoyés à la plateforme selon le paramétrage de NomaUBL. |
| **Période suivante d'une société** | La période que NomaUBL générerait ensuite. |
| **Télécharger le XML** | Le XML du rapport. |
| **Renvoyer à la plateforme** | Renvoie le rapport, après confirmation. |
| **Régénérer** | Annule le rapport — ses factures redeviennent disponibles — et génère sa période dans un nouveau rapport. Impossible une fois le rapport envoyé. |

---

## Déclaration de TVA \{#vat-declaration\}

**Au quotidien → Déclaration de TVA** présente les chiffres de TVA de NomaUBL pour un **mois** ou un **trimestre**, au format de la CA3, pour une société ou toutes, comparés au mois ou au trimestre précédent. Documentation NomaUBL : [Déclaration de TVA](../application/vat-declaration.md).

- Les indicateurs : *TVA collectée*, *TVA déductible*, puis *TVA à payer* ou *Crédit de TVA* (collectée − déductible).
- *Ventes (TVA collectée)* et *Achats (TVA déductible)*, chacun par zone — *France*, *Intra-UE*, *Hors UE* — et par taux ; **un taux se déplie en types d'opération, un type en factures**, chaque facture ouvrant la fenêtre de facture.
- *Exclure refusées et rejetées* et *Exclure les factures non parvenues à la plateforme* restreignent les chiffres ; sous chaque case, le texte de NomaUBL précise ce qu'elle écarte.
- Les indicateurs sont de petites cartes, dans un bandeau à leur hauteur naturelle.

| Bouton | Contenu |
|---|---|
| **Excel** | Le fichier du comptable, comme celui de NomaUBL : sur la première feuille, une ligne par zone, taux et type d'opération, un sous-total par zone, un total par sens (ventes, achats), puis la TVA nette, signée — un avoir diminue sa ligne, un crédit de TVA est négatif — ; les taux en pourcentage, les montants en nombres. La seconde feuille donne les factures, triées par sens, zone, taux, type et numéro. |
| **PDF** | La même déclaration, dans la même présentation, produite par Liberty avec la charte PDF de l'installation. |
| **CA3** | Le PDF de NomaUBL : la déclaration sur les lignes du formulaire CA3. |

Le PDF CA3 envoyé par NomaUBL est accepté jusqu'à la *Réponse la plus grosse (Mo)* de son point d'accès (20 Mo à la livraison) ; au-delà, la page invite à l'ouvrir dans NomaUBL — voir [Le PDF le plus gros](./invoices.md#largest-pdf).

---

## E-Annuaire \{#e-directory\}

**Au quotidien → E-Annuaire** recherche une entreprise par raison sociale, SIREN ou SIRET : les entreprises connues de l'INSEE, avec leurs établissements, et les adresses électroniques que l'annuaire PPF détient pour chaque SIREN. Une entreprise ouverte affiche aussi ses participants Peppol. Ouverte depuis l'acheteur d'une facture, la page lance aussitôt la recherche. Consultation uniquement. Documentation NomaUBL : [E-Directory](../application/edirectory.md).

---

## Accès

Les rôles lecteur, opérateur et administrateur voient le diagnostic, le rapport d'audit, l'e-reporting, la déclaration de TVA, l'e-annuaire, les notes de version et la documentation de la facturation électronique. La génération, le renvoi et la régénération d'un e-reporting, les contrôles d'intégrité, les autres rapports, le journal du serveur, les mises à jour et la documentation développeur sont réservés à l'administrateur. Le rôle développeur voit le diagnostic et la documentation — voir [Rôles](./setup.md#roles). *Renvoyer*, dans le journal des intégrations, est réservé à l'opérateur et à l'administrateur. *Demander à l'assistant* est proposé aux utilisateurs dont le rôle autorise la conversation.

---

## Conseils & bonnes pratiques

- **Partir des règles en échec.** La règle la plus fréquente d'abord, puis *Ses événements*, puis la facture.
- **Interroger l'assistant depuis la ligne.** La question cite déjà la règle, le message et la facture : la réponse part de l'erreur elle-même.
- **Consulter le détail de l'erreur d'un événement non rapproché** avant de chercher dans les journaux de NomaUBL : il indique ce qui a échoué et les valeurs contrôlées.
- **Exécuter d'abord un contrôle d'intégrité sur une période courte** : les anomalies reviennent plus vite et les lignes à intégrer se vérifient plus facilement.
