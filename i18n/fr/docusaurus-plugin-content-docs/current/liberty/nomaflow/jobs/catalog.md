---
title: La page des Tâches
description: "La page des Tâches de Nomaflow : recherche et filtres, les tâches groupées par application puis par catégorie avec les tâches principales en tête, chaque tâche sous son nom, quand elle se lance et ses planifications, Planifier une tâche, Exécuter et Exécuter avec des paramètres (préréglages, paramètres, plusieurs valeurs, étapes, envoi de fichiers, niveau de journal), Annuler, Cloner, Supprimer et Exporter."
keywords: [Nomaflow, tâches, catalogue, nom de tâche, catégorie, planifications, planifier un job, exécuter, run with parameters, préréglages, annuler, cloner, supprimer, export, rétention, planifications manquées, Liberty Next]
---

# La page des Tâches

La page **Tâches** présente chaque tâche de `jobs.toml`, une ligne par tâche, groupées par application puis, dans chaque application, par catégorie — chaque tâche sous son nom, avec sa dernière exécution, le moment où elle se lance et ses actions. Accès : **Exploitation → Tâches**, dans le menu Nomaflow. Les superutilisateurs la voient, ainsi que les rôles qui ont reçu *Suivre les tâches* (`nomaflow:view`) — voir [Administration](../administration.md#permissions).

---

## Vue d'ensemble

<svg viewBox="0 0 1320 452" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nfjl-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nfjl-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nfjl-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nfjl-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="408" rx="14" fill="url(#nfjl-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#4a9eff" fontSize="13" fontFamily="system-ui, sans-serif">⛓</text>
  <text x="262" y="44" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Tâches</text>
  <text x="262" y="60" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">nomaflow — tâches ETL planifiées</text>
  <line x1="220" y1="74" x2="1100" y2="74" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="88" width="111" height="22" rx="5" fill="url(#nfjl-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="295.5" y="102.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Nouvelle tâche</text>
  <rect x="359" y="88" width="78" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="398.0" y="102.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">▦ Planning</text>
  <rect x="445" y="88" width="83" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="486.5" y="102.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">↻ Recharger</text>
  <rect x="240" y="120" width="290" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="134.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">Chercher une tâche (nom, id, description, étiquette)…</text>
  <rect x="538" y="120" width="160" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="548" y="134.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Toutes les applications ▾</text>
  <rect x="706" y="120" width="110" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="716" y="134.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Tout statut ▾</text>
  <rect x="824" y="120" width="120" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="834" y="134.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Toute étiquette ▾</text>
  <text x="1080" y="135" fill="#64748b" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">24 sur 24 tâches</text>
  <rect x="240" y="156" width="840" height="26" rx="6" fill="rgba(255,255,255,0.04)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="173" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">⌄</text>
  <text x="268" y="173" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">☆</text>
  <text x="284" y="173" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Tâches principales</text>
  <text x="394.8" y="173" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">3</text>
  <rect x="240" y="182" width="840" height="20" fill="rgba(255,255,255,0.015)" stroke="#1f2937" strokeWidth="0.6"/>
  <text x="260" y="196" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">⌄</text>
  <text x="274" y="196" fill="#cbd5e1" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Travail courant</text>
  <text x="366.672" y="196" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">1</text>
  <rect x="240" y="202" width="840" height="34" fill="#0d1220" stroke="#1f2937" strokeWidth="0.6"/>
  <text x="260" y="217" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Tout collecter</text>
  <text x="260" y="229" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">nomasx1-collect-all</text>
  <text x="450" y="223" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Collect everything nomasx1 needs for one…</text>
  <rect x="698" y="211" width="49" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="722.5" y="222.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Réussie</text>
  <text x="780" y="219" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">⏱ 2 planifications</text>
  <text x="792" y="231" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">prochaine dans 9 h</text>
  <text x="950" y="223" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">▶</text>
  <text x="974" y="223" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">▦</text>
  <text x="998" y="223" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">✎</text>
  <text x="1022" y="223" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⧉</text>
  <text x="1046" y="223" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⇩</text>
  <text x="1070" y="223" fill="#f87171" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">✕</text>
  <rect x="240" y="236" width="840" height="20" fill="rgba(255,255,255,0.015)" stroke="#1f2937" strokeWidth="0.6"/>
  <text x="260" y="250" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">⌄</text>
  <text x="274" y="250" fill="#cbd5e1" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Rapports</text>
  <text x="327.15840000000003" y="250" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">2</text>
  <rect x="240" y="256" width="840" height="34" fill="#0d1220" stroke="#1f2937" strokeWidth="0.6"/>
  <text x="260" y="271" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Rapport d'audit des licences</text>
  <text x="260" y="283" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">nomasx1-report-licences</text>
  <text x="450" y="277" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Monthly licence audit report (PDF…</text>
  <text x="710" y="277" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">—</text>
  <text x="780" y="273" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">⏱ le 1 de chaque mois à 06:00</text>
  <text x="792" y="285" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">prochaine dans 3 j</text>
  <text x="950" y="277" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">▶</text>
  <text x="974" y="277" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">▦</text>
  <text x="998" y="277" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">✎</text>
  <text x="1022" y="277" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⧉</text>
  <text x="1046" y="277" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⇩</text>
  <text x="1070" y="277" fill="#f87171" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">✕</text>
  <rect x="240" y="290" width="840" height="34" fill="#0d1220" stroke="#1f2937" strokeWidth="0.6"/>
  <text x="260" y="305" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Rapport sécurité et SoD</text>
  <text x="260" y="317" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">nomasx1-report-security-sox</text>
  <text x="450" y="311" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Monthly security &amp; segregation-of-duties…</text>
  <text x="710" y="311" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">—</text>
  <text x="780" y="311" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">⏱ le 1 de chaque mois à 06:00</text>
  <line x1="792" y1="308" x2="918.04" y2="308" stroke="#64748b" strokeWidth="0.8"/>
  <text x="950" y="311" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">▶</text>
  <text x="974" y="311" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">▦</text>
  <text x="998" y="311" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">✎</text>
  <text x="1022" y="311" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⧉</text>
  <text x="1046" y="311" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⇩</text>
  <text x="1070" y="311" fill="#f87171" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">✕</text>
  <rect x="240" y="332" width="840" height="26" rx="6" fill="rgba(255,255,255,0.04)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="349" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">›</text>
  <text x="268" y="349" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">nomajde</text>
  <text x="317.2" y="349" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">15</text>
  <rect x="240" y="366" width="840" height="26" rx="6" fill="rgba(255,255,255,0.04)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="383" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">⌄</text>
  <text x="268" y="383" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Framework</text>
  <text x="328.4" y="383" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">3</text>
  <rect x="240" y="392" width="840" height="20" fill="rgba(255,255,255,0.015)" stroke="#1f2937" strokeWidth="0.6"/>
  <text x="260" y="406" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">›</text>
  <text x="274" y="406" fill="#cbd5e1" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Installation et maintenance</text>
  <text x="434.40960000000007" y="406" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">3</text>
  <rect x="20" y="156" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="171" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Tâches principales d'abord</text>
  <text x="30" y="184" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">puis un groupe par application</text>
  <line x1="200" y1="173.0" x2="240" y2="169" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfjl-arrow)"/>
  <rect x="20" y="214" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="229" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une catégorie</text>
  <text x="30" y="242" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Travail courant, Rapports…</text>
  <line x1="200" y1="231.0" x2="274" y2="192" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfjl-arrow)"/>
  <rect x="20" y="276" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="291" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Nom, identifiant dessous</text>
  <text x="30" y="304" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un clic ouvre l'éditeur</text>
  <line x1="200" y1="293.0" x2="260" y2="219" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfjl-arrow)"/>
  <rect x="20" y="385" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="400" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Repliée à l'ouverture</text>
  <text x="30" y="413" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">installation, démonstration</text>
  <line x1="200" y1="402.0" x2="274" y2="402" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfjl-arrow)"/>
  <rect x="1120" y="24" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="39" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Planning</text>
  <text x="1130" y="52" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">la vue jour par jour</text>
  <line x1="1120" y1="41.0" x2="399" y2="88" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfjl-arrow)"/>
  <rect x="1120" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Quand elle se lance</text>
  <text x="1130" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un clic ouvre ses planifications</text>
  <line x1="1120" y1="177.0" x2="860" y2="219" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfjl-arrow)"/>
  <rect x="1120" y="222" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="237" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Planifier une tâche</text>
  <text x="1130" y="250" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">nouvelle planification, tâche choisie</text>
  <line x1="1120" y1="239.0" x2="974" y2="213" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfjl-arrow)"/>
  <rect x="1120" y="347" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="362" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Barré</text>
  <text x="1130" y="375" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">aucune planification active</text>
  <line x1="1120" y1="364.0" x2="880" y2="311" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfjl-arrow)"/>
</svg>

---

## Recherche et filtres \{#toolbar\}

| Élément | Usage |
|---|---|
| **Rechercher** | Trouve une tâche par son identifiant, son nom, sa description ou une étiquette. |
| **Toutes les applications**, **Tout statut**, **Toute étiquette** | Restreignent la liste. Statut : *Planifiées (une planification active)*, *Lancées à la main seulement*, *En cours*, *Dernière exécution en échec*, *En attente d'approbation*. |
| **Effacer** | Remet à zéro la recherche et les filtres. |
| *N sur M tâches* | Le nombre de tâches retenues par les filtres. |
| **Nouvelle tâche** | Ouvre l'éditeur de tâche — voir [Créer une tâche](./create.md). |
| **Planning** | Ouvre la vue jour par jour des planifications, d'où une tâche se planifie aussi — voir [Planifications](./schedules.md#schedule-view). |
| **Recharger** | Relit la liste. |

La recherche et les filtres sont conservés par le navigateur d'une visite à l'autre. Deux panneaux repliés regroupent les règles communes à toutes les tâches : **Rétention de l'historique** ([Administration](../administration.md#retention)) et **Planifications manquées** ([Planifications](./schedules.md#missed)).

---

## Groupes et catégories \{#groups\}

- **Tâches principales** vient en tête : les tâches portant l'étiquette `main`, celles que les exploitants lancent le plus souvent — la collecte d'une application, une synchronisation de nuit.
- Viennent ensuite un groupe par **application**, par ordre alphabétique : une tâche appartient à la première application que désigne son champ **Applications** — voir [Créer une tâche](./create.md#sections) — ; sans application désignée, à celle que nomment ses étiquettes ou son identifiant (`nomasx1-collect-all` → Nomasx-1) ; les autres vont dans **Framework**, en dernier.

Dans chaque groupe, les tâches sont rangées sous leur **catégorie**, dans cet ordre :

| Catégorie | Pour |
|---|---|
| **Travail courant** | Ce que les utilisateurs de l'application lancent ou planifient chaque jour — une collecte, une refusion. |
| **Chargements de données** | Le chargement de fichiers ou la copie de tables. |
| **Analyses** | Les longues lectures qui préparent une page — une analyse de montée de version, une comparaison. |
| **Rapports** | Les documents produits et envoyés. |
| **Supervision** | Les contrôles et relevés d'une plateforme, en général à intervalle court. |
| **Outils** | Les tâches lancées de temps en temps, à la main, avec des paramètres. |
| **Installation et maintenance** | Ce qu'une installation ou une mise à jour exécute une fois, et l'entretien courant. |
| **Démonstration** | Ce dont seule une plateforme de démonstration a besoin. |

Une catégorie propre à l'installation vient après celles-ci, par ordre alphabétique ; une tâche sans catégorie est rangée en dernier, sous **Autres**. Dans une catégorie, les tâches sont triées par nom. La catégorie se choisit dans l'éditeur de la tâche — voir [Créer une tâche](./create.md#sections).

Un clic sur le titre d'un groupe ou d'une catégorie replie ou déplie son contenu. **Installation et maintenance** et **Démonstration** sont repliées à l'ouverture ; une recherche ou un filtre montre ce qu'il trouve, même dans une catégorie repliée.

---

## Une ligne de tâche \{#card\}

| Élément | Signification |
|---|---|
| Nom, identifiant | Le nom de la tâche dans la langue du lecteur, son identifiant dessous — une tâche sans nom n'affiche que son identifiant. Un clic ouvre l'éditeur de la tâche. *En attente d'approbation* suit le nom quand les étapes de la tâche qui atteignent le serveur attendent un superutilisateur — voir [Créer une tâche](./create.md#approval). |
| Description | La description de la tâche, coupée à la largeur de la ligne. |
| Dernière exécution | L'état de la dernière exécution ; un clic en ouvre le détail. |
| Quand elle se lance | *Lancée à la main seulement*, sa planification unique dite en clair (*chaque jour à 02:30*), ou *N planifications* ; avec la prochaine exécution (*prochaine dans 9 h*) quand l'une d'elles est active. Barré quand la tâche a des planifications mais qu'aucune n'est active. Un clic ouvre [Planifier une tâche](./schedules.md#schedule-a-job) sur les planifications de la tâche. |

Les icônes en fin de ligne :

| Icône | Effet |
|---|---|
| **Exécuter** | Lance la tâche. Quand il y a quelque chose à choisir — paramètres, arguments d'étape, plusieurs étapes, une étape `file_load`, les environnements d'une installation qui en compte plusieurs —, la fenêtre **Exécuter avec des paramètres** s'ouvre d'abord. Pendant l'exécution, l'icône devient **Annuler**. Désactivée tant que la tâche attend une approbation. |
| **Approuver** (bouclier) | Pour un superutilisateur, sur une tâche en attente d'approbation : liste les étapes à approuver, puis les approuve — voir [Créer une tâche](./create.md#approval). |
| **Planifier une tâche** | Ouvre [Planifier une tâche](./schedules.md#schedule-a-job) sur une nouvelle planification, la tâche déjà choisie. |
| **Modifier** | Ouvre l'éditeur de la tâche. |
| **Cloner** | Demande un nouvel identifiant, crée la copie et l'ouvre dans l'éditeur. La copie n'a aucune planification : elle ne s'exécute pas en même temps que l'original tant qu'elle n'a pas reçu la sienne. |
| **Exporter** | Télécharge un ZIP contenant l'entrée `jobs.toml` de la tâche et un `MANIFEST.md`. Les connecteurs et requêtes utilisés ne sont pas inclus. |
| **Supprimer** | Retire la tâche de `jobs.toml` après confirmation — avec ses planifications. Son historique d'exécutions est conservé. |

**Exécuter** s'affiche pour qui peut lancer la tâche ; **Planifier une tâche**, **Modifier**, **Cloner** et **Supprimer** pour les rôles qui créent et modifient les tâches ; **Approuver** pour les superutilisateurs ; **Exporter** pour un développeur (`liberty:develop`) ou un superutilisateur — voir [Administration](../administration.md#permissions).

---

## Exécuter avec des paramètres \{#run-with-parameters\}

La fenêtre ne vaut que pour cette exécution — `jobs.toml` n'est pas modifié.

| Partie | Contenu |
|---|---|
| **Préréglage** | Choisir un préréglage enregistré puis **Appliquer** : la fenêtre revient d'abord aux valeurs enregistrées de la tâche, puis applique le préréglage — comme le fait l'ordonnanceur. *(choisir un préréglage…)* ramène aux valeurs enregistrées. **Enregistrer comme préréglage…** enregistre l'état courant de la fenêtre sous un nom, dans `jobs.toml`. |
| **Environnement** | Affiché quand un connecteur s'exécute sur plusieurs bases ou plusieurs serveurs, ou quand la tâche a un environnement : l'environnement de cette exécution, à la place de celui de la tâche. Vide : *celui de la tâche*, suivi de son pool, ou *celui de la page, sinon la base principale* pour une tâche qui n'en a pas. Qui peut seulement lancer la tâche (`job:<id>`) ne peut pas le changer. Voir [Créer une tâche](./create.md#environment). |
| **Paramètres partagés (toutes les étapes)** | Les paramètres partagés de la tâche, modifiables pour cette exécution. Un paramètre proposé aux utilisateurs s'affiche en liste déroulante — ses choix peuvent venir d'une requête, comme les applications de Nomasx-1 —, ou en cases à cocher précédées de **Tout** quand plusieurs valeurs sont permises. |
| **Étapes** | Une ligne par étape avec une case pour la sauter (**Toutes** / **Aucune**) ; **Modifier les paramètres** ouvre les arguments d'une étape. Une étape `file_load` reçoit un sélecteur de fichier — voir [Étapes](../steps.md#file-load). |
| **Niveau de journal** | *WARNING — avertissements et erreurs seulement*, *INFO — nombres de lignes et jalons*, *DEBUG — le SQL complet de chaque requête*. |
| **Exécuter** | Envoie les fichiers choisis, puis démarre l'exécution. |

**Plusieurs valeurs, plusieurs exécutions.** Une tâche prévue pour s'exécuter *par valeur* — par application, par société — s'exécute une fois pour chaque valeur cochée, l'une après l'autre, chacune avec une seule valeur ; une valeur en échec n'empêche pas les suivantes. **Tout** reprend toutes les valeurs proposées. Dans les [exécutions](../runs/history.md), chaque exécution indique la valeur traitée.

Qui peut seulement lancer la tâche (`job:<id>`) renseigne les paramètres qu'elle déclare pour l'utilisateur et les fichiers que prennent ses étapes ; changer les arguments d'une étape, les étapes exécutées ou le niveau de journal est refusé (403) — c'est l'affaire de qui modifie les tâches.

Usages courants : relancer seulement l'étape en échec, recharger un mois, exécuter en `DEBUG` pour voir le SQL, lancer un préréglage à la main, collecter trois applications d'un coup.

---

## Annuler \{#cancel\}

**Annuler** demande l'arrêt de l'exécution. Les étapes SQL, HTTP, de chargement de fichier et les fonctions Python `async` s'arrêtent aussitôt ; l'exécution se termine **CANCELED**. Une fonction Python synchrone ne peut pas être interrompue : l'exécution est marquée annulée et la fonction se termine d'elle-même — voir [Dépannage](../runs/troubleshoot.md#cancellation-doesnt-stop-my-step).
