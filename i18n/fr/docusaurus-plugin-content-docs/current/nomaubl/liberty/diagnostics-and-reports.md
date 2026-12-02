---
title: Diagnostic, rapports et références dans Liberty
description: "Le diagnostic de NomaUBL dans Liberty (règles en échec, événements d'intégration et détail de l'erreur, échecs, journal de traitement, journal du serveur), les rapports (contrôles d'intégrité, audit, implémentation, technique), les écrans de documentation, l'e-reporting, la déclaration de TVA et l'e-annuaire — ce qui diffère des pages de NomaUBL."
keywords: [NomaUBL, Liberty, diagnostic, événements d'intégration, règles en échec, échecs, journal de traitement, journal du serveur, contrôles d'intégrité, rapport d'audit, e-reporting, déclaration de TVA, CA3, e-annuaire, annuaire PPF, référence des statuts, JD Edwards, SAP, NetSuite, ERP spécifique]
---

# Diagnostic, rapports et références dans Liberty

Cette page rassemble les fonctions de NomaUBL que Liberty présente sous forme de listes à consulter et de rapports à produire : le **diagnostic** et le **journal du serveur** (menu *IT*), les **rapports** (menu *Rapports*), la **documentation** (menu *Documentation*) et trois pages d'*Au quotidien* — **E-reporting**, **Déclaration de TVA** et **E-Annuaire**. NomaUBL produit chaque chiffre, chaque rapport et chaque réponse ; Liberty les présente et relie chaque ligne à sa destination.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 388" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nlg-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nlg-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nlg-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nlg-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="338" rx="14" fill="url(#nlg-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Événements d'intégration</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Constats de validation et d'intégration de la période ; un événement ouvre sa facture, ou son détail.</text>
  <rect x="240" y="80" width="117" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="94.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">30 derniers jours ▾</text>
  <rect x="371" y="86" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="388" y="95" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Non rapprochés seulement</text>
  <rect x="240" y="112" width="150" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="126.5" fill="#475569" fontSize="9" fontFamily="system-ui, sans-serif">Rechercher…</text>
  <rect x="398" y="112" width="57" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="426.5" y="126.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Filtres</text>
  <rect x="461" y="112" width="67" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="494.5" y="126.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Regrouper</text>
  <rect x="534" y="112" width="72" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="570.0" y="126.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Exporter ▾</text>
  <rect x="240" y="146" width="720" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="163.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NIVEAU</text>
  <text x="330" y="163.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LE</text>
  <text x="450" y="163.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DOC</text>
  <text x="510" y="163.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SOCIÉTÉ</text>
  <text x="580" y="163.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RÈGLE</text>
  <text x="690" y="163.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MESSAGE</text>
  <rect x="240" y="178" width="720" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <rect x="250" y="183.0" width="46" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="273.0" y="194.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Erreur</text>
  <text x="330" y="194.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">02/12 09:12</text>
  <text x="450" y="194.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1042</text>
  <text x="510" y="194.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="580" y="194.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">BR-FR-12</text>
  <text x="690" y="194.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Adresse électronique de l'acheteur absente</text>
  <rect x="240" y="208" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="250" y="213.0" width="46" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="273.0" y="224.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Avert.</text>
  <text x="330" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">02/12 08:47</text>
  <text x="450" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1041</text>
  <text x="510" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="580" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">BR-CO-15</text>
  <text x="690" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Total TVA différent de la ventilation</text>
  <rect x="240" y="238" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="250" y="243.0" width="46" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="273.0" y="254.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Erreur</text>
  <text x="330" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">01/12 18:03</text>
  <text x="450" y="254.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="510" y="254.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="580" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">JDE-LOOKUP</text>
  <text x="690" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Tiers introuvable dans le carnet d'adresses</text>
  <rect x="600" y="274" width="340" height="66" rx="8" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="612" y="292" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">DÉTAIL DE L'ERREUR</text>
  <text x="612" y="310" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Niveau · règle et ce qu'elle vérifie · où et quand</text>
  <text x="612" y="326" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Ce qui a échoué · valeurs contrôlées</text>
  <line x1="780" y1="250" x2="780" y2="272" stroke="#4a9eff" strokeWidth="1.2" strokeDasharray="3 3"/>
  <rect x="20" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Période</text>
  <text x="30" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">le menu ouvre sur 30 jours</text>
  <line x1="200" y1="97.0" x2="240" y2="91" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlg-arrow)"/>
  <rect x="20" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ligne avec facture</text>
  <text x="30" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ouvre la fenêtre de la facture</text>
  <line x1="200" y1="217.0" x2="250" y2="192" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlg-arrow)"/>
  <rect x="20" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Aucune facture</text>
  <text x="30" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ouvre le détail de l'erreur</text>
  <line x1="200" y1="317.0" x2="250" y2="252" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlg-arrow)"/>
  <rect x="1000" y="56" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="71" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Non rapprochés</text>
  <text x="1010" y="84" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">sans facture rattachée</text>
  <line x1="1000" y1="73.0" x2="372" y2="86" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlg-arrow)"/>
  <rect x="1000" y="108" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="123" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Outils de la grille</text>
  <text x="1010" y="136" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">filtrer, regrouper, exporter</text>
  <line x1="1000" y1="125.0" x2="604" y2="124" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlg-arrow)"/>
  <rect x="1000" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Détail de l'erreur</text>
  <text x="1010" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">comme la fenêtre NomaUBL</text>
  <line x1="1000" y1="307.0" x2="940" y2="298" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlg-arrow)"/>
</svg>

---

## Diagnostic \{#diagnostics\}

**IT → Diagnostic** regroupe quatre écrans. Chacun s'ouvre sur sa propre période (les 30 derniers jours, les 7 derniers pour le journal de traitement) et dispose des outils de la grille — recherche, filtres, regroupement, colonnes, export. Documentation NomaUBL : [Diagnostic](../application/diagnostics/overview.md).

| Écran | Dans Liberty |
|---|---|
| **Règles en échec** | Les règles en échec sur la période, les plus fréquentes d'abord, présentées en liste de lecture regroupée par source — chacune avec ses occurrences, ses factures, ses nombres par niveau et *Ce que vérifie la règle*. L'onglet *Ses événements* donne les événements de la règle. Voir [Erreurs d'intégration](../application/diagnostics/integration-errors.md). |
| **Événements d'intégration** | Les constats de validation et d'intégration, les plus récents d'abord ; *Non rapprochés seulement* ne garde que les événements sans facture. Un événement qui désigne sa facture ouvre la [fenêtre de facture](./invoices.md#invoice) ; un événement qui n'en désigne aucune ouvre son **Détail de l'erreur** — le niveau, la règle et ce qu'elle vérifie, l'endroit et le moment, le document dans la mesure où il est connu, ce qui a échoué et les valeurs contrôlées. |
| **Échecs** | Tous les échecs dans une seule liste, quelle que soit leur origine — *Validation*, *Rejet*, *Échec*, *Traitement*, *Tâche* —, présentés en liste de lecture regroupée par jour ; *Non résolus seulement* écarte ceux qui sont résolus. Leur menu ouvre la facture. Voir [Échecs](../application/diagnostics/failures.md). |
| **Journal de traitement** | Chaque exécution avec son fichier, son mode, son modèle, son flux, sa durée, son statut et son nombre d'étapes ; *Exécutions* affiche les *Traitements*, les *Tâches planifiées* ou *Toutes*. Voir [Journal de traitement](../application/diagnostics/processing-log.md). |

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

- **Versions → Notes de version** — ce que chaque version de NomaUBL a apporté. **Mises à jour** — chaque installation et mise à jour avec son rapport : avertissements, ce qui est à corriger à la main, changements de la base, paramètres ajoutés, fichiers rafraîchis ou installés, XSL fusionnées, sauvegarde. Voir [Notes de version](../release-notes.md) et [Mise à jour](../installation/upgrade.md).
- **Facturation électronique** — *Référence des statuts*, *Codes motifs*, *Référence UBL*, *Règles métier*, *Repères des règles de gestion*, *Jeux de règles*, *Schematrons* : chacun présenté en liste de lecture — regroupée par phase, catégorie ou famille, quelques pastilles pour la restreindre, l'entrée choisie lue à côté. *Jeux de règles* s'ouvre sur les champs UBL exigés par un jeu, *Schematrons* sur les contrôles d'un pack.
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
- *Exclure refusées et rejetées* et *Exclure les factures non parvenues à la plateforme* restreignent les chiffres.
- **Excel** fournit la déclaration et ses factures sur deux feuilles ; **PDF** est celui de NomaUBL.

---

## E-Annuaire \{#e-directory\}

**Au quotidien → E-Annuaire** recherche une entreprise par raison sociale, SIREN ou SIRET : les entreprises connues de l'INSEE, avec leurs établissements, et les adresses électroniques que l'annuaire PPF détient pour chaque SIREN. Une entreprise ouverte affiche aussi ses participants Peppol. Ouverte depuis l'acheteur d'une facture, la page lance aussitôt la recherche. Consultation uniquement. Documentation NomaUBL : [E-Directory](../application/edirectory.md).

---

## Accès

Les rôles lecteur, opérateur et administrateur voient le diagnostic, le rapport d'audit, l'e-reporting, la déclaration de TVA, l'e-annuaire, les notes de version et la documentation de la facturation électronique. La génération, le renvoi et la régénération d'un e-reporting, les contrôles d'intégrité, les autres rapports, le journal du serveur, les mises à jour et la documentation développeur sont réservés à l'administrateur. Le rôle développeur voit le diagnostic et la documentation — voir [Rôles](./setup.md#roles).

---

## Conseils & bonnes pratiques

- **Partir des règles en échec.** La règle la plus fréquente d'abord, puis *Ses événements*, puis la facture.
- **Consulter le détail de l'erreur d'un événement non rapproché** avant de chercher dans les journaux de NomaUBL : il indique ce qui a échoué et les valeurs contrôlées.
- **Exécuter d'abord un contrôle d'intégrité sur une période courte** : les anomalies reviennent plus vite et les lignes à intégrer se vérifient plus facilement.
