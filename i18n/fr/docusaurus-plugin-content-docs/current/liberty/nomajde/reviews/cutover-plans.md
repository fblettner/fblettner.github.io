---
title: Plans de bascule
description: "Revues → Plans de bascule dans Nomajde : le démarrage d'une montée de version Tools, d'une montée de version applicative ou d'un projet de mise en œuvre JD Edwards EnterpriseOne, tâche par tâche — trois modèles prêts à l'emploi, planifiés, répétés sur un environnement inférieur et exécutés en direct — les personnes du projet et qui est prévenu, le runbook Excel suivi par les équipes puis réimporté, un plan déplacé d'une installation à l'autre, et la tâche Plans de bascule d'exemple."
keywords: [Nomajde, JD Edwards, JDE E1, plan de bascule, bascule, montée de version Tools, montée de version applicative, projet de mise en œuvre, reprise de données, arrêté, répétition, go / no-go, hypercare, runbook, runbook Excel, ressources, référent, contributeurs, exporter un plan]
---

# Plans de bascule

**Revues → Plans de bascule** prépare et suit le démarrage d'un changement JD Edwards EnterpriseOne : une **montée de version Tools**, une **montée de version applicative** ou un **projet de mise en œuvre**. Nomajde fournit un modèle pour chacun : un plan créé depuis ce modèle contient d'emblée toutes les phases, sections et tâches qu'une telle bascule demande habituellement — en anglais et en français, avec une équipe et une durée par tâche —, puis il est adapté au projet, répété sur un environnement inférieur et exécuté en direct la nuit de la bascule.

La page est celle des plans de bascule du framework : le fonctionnement d'un plan, de ses vues et de ses exécutions est décrit dans [Plans de bascule](../../framework/cutover/overview.md). Cette page présente ce que Nomajde apporte — les trois modèles, les personnes autorisées à ouvrir la page et les plans d'exemple.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 398" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="njco-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="njco-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="njco-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="njco-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="362" rx="14" fill="url(#njco-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="44" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">Nouveau plan de bascule</text>
  <line x1="230" y1="56" x2="970" y2="56" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240.0" y="70" width="233.3" height="212" rx="9" fill="rgba(168,85,247,0.12)" stroke="#c084fc" strokeWidth="1.1"/>
  <text x="252.0" y="90" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Montée de version Tools</text>
  <text x="252.0" y="106" fill="#94a3b8" fontSize="8.2" fontFamily="system-ui, sans-serif">Une nouvelle version Tools sur les serveurs :</text>
  <text x="252.0" y="117" fill="#94a3b8" fontSize="8.2" fontFamily="system-ui, sans-serif">services arrêtés, tables système et agents mis</text>
  <text x="252.0" y="128" fill="#94a3b8" fontSize="8.2" fontFamily="system-ui, sans-serif">à jour, packages reconstruits, testés.</text>
  <text x="254.0" y="143" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">• Projet</text>
  <text x="254.0" y="154" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">• Installation dans les environnements inférieurs</text>
  <text x="254.0" y="165" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">• Développements que les nouveaux Tools changent</text>
  <text x="254.0" y="176" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">• Tests et répétition</text>
  <text x="254.0" y="187" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">• Gel</text>
  <text x="254.0" y="198" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">• Serveurs</text>
  <rect x="252.0" y="256" width="51" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="277.5" y="267.2" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">5 phases</text>
  <rect x="308.0" y="256" width="55" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="335.5" y="267.2" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">44 tâches</text>
  <rect x="368.0" y="256" width="89" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="412.5" y="267.2" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">fenêtre ≈ 10 h 30</text>
  <rect x="483.3" y="70" width="233.3" height="212" rx="9" fill="#0a0e1a" stroke="#334155" strokeWidth="1.1"/>
  <text x="495.33333333333337" y="90" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Montée de version applicative</text>
  <text x="495.33333333333337" y="106" fill="#94a3b8" fontSize="8.2" fontFamily="system-ui, sans-serif">Une nouvelle version des applications : objets</text>
  <text x="495.33333333333337" y="117" fill="#94a3b8" fontSize="8.2" fontFamily="system-ui, sans-serif">spécifiques adaptés et promus, données</text>
  <text x="495.33333333333337" y="128" fill="#94a3b8" fontSize="8.2" fontFamily="system-ui, sans-serif">converties, sécurité fusionnée, recette des</text>
  <text x="495.33333333333337" y="139" fill="#94a3b8" fontSize="8.2" fontFamily="system-ui, sans-serif">utilisateurs.</text>
  <text x="497.33333333333337" y="154" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">• Projet et organisation</text>
  <text x="497.33333333333337" y="165" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">• Nouvelle infrastructure (quand la plateforme change)</text>
  <text x="497.33333333333337" y="176" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">• Logiciels et Tools</text>
  <text x="497.33333333333337" y="187" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">• Path code, adaptation et package complet</text>
  <text x="497.33333333333337" y="198" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">• Configuration préparée à l'avance</text>
  <text x="497.33333333333337" y="209" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">• Répétition</text>
  <rect x="495.33333333333337" y="256" width="51" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="520.8333333333334" y="267.2" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">6 phases</text>
  <rect x="551.3333333333334" y="256" width="55" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="578.8333333333334" y="267.2" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">77 tâches</text>
  <rect x="611.3333333333334" y="256" width="89" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="655.8333333333334" y="267.2" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">fenêtre ≈ 26 h 35</text>
  <rect x="726.7" y="70" width="233.3" height="212" rx="9" fill="#0a0e1a" stroke="#334155" strokeWidth="1.1"/>
  <text x="738.6666666666667" y="90" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Projet de mise en œuvre</text>
  <text x="738.6666666666667" y="106" fill="#94a3b8" fontSize="8.2" fontFamily="system-ui, sans-serif">Une société, un pays ou des modules qui</text>
  <text x="738.6666666666667" y="117" fill="#94a3b8" fontSize="8.2" fontFamily="system-ui, sans-serif">démarrent : données reprises à une date</text>
  <text x="738.6666666666667" y="128" fill="#94a3b8" fontSize="8.2" fontFamily="system-ui, sans-serif">d'arrêté et rapprochées, interfaces basculées,</text>
  <text x="738.6666666666667" y="139" fill="#94a3b8" fontSize="8.2" fontFamily="system-ui, sans-serif">utilisateurs ouverts.</text>
  <text x="740.6666666666667" y="154" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">• Projet et arrêté</text>
  <text x="740.6666666666667" y="165" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">• Paramétrage</text>
  <text x="740.6666666666667" y="176" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">• Sécurité et utilisateurs</text>
  <text x="740.6666666666667" y="187" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">• Interfaces</text>
  <text x="740.6666666666667" y="198" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">• Reprise des données de base</text>
  <rect x="738.6666666666667" y="256" width="51" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="764.1666666666667" y="267.2" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">3 phases</text>
  <rect x="794.6666666666667" y="256" width="60" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="824.6666666666667" y="267.2" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">119 tâches</text>
  <rect x="859.6666666666667" y="256" width="72" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="895.6666666666667" y="267.2" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">fenêtre ≈ 2 d</text>
  <text x="240" y="296" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">NOM</text>
  <rect x="240" y="302" width="260" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="316.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Montée Tools 9.2.9 — production</text>
  <text x="520" y="296" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">DÉBUT DE LA BASCULE (T0)</text>
  <rect x="520" y="302" width="200" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="530" y="316.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">2026-12-12 21:00</text>
  <text x="740" y="296" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">DOIT FINIR AVANT</text>
  <rect x="740" y="302" width="220" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="750" y="316.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">2026-12-13 11:00</text>
  <line x1="230" y1="338" x2="970" y2="338" stroke="#1f2937" strokeWidth="1"/>
  <rect x="828" y="348" width="132" height="22" rx="5" fill="url(#njco-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="894.0" y="362.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Créer depuis le modèle</text>
  <rect x="730" y="348" width="92" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="776.0" y="362.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Partir de zéro</text>
  <rect x="667" y="348" width="57" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="695.5" y="362.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Annuler</text>
  <rect x="20" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Un modèle par cas</text>
  <text x="30" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ses phases, tâches, fenêtre</text>
  <line x1="200" y1="97.0" x2="240" y2="100" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#njco-arrow)"/>
  <rect x="20" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Premières sections</text>
  <text x="30" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">les six premières, en exemple</text>
  <line x1="200" y1="217.0" x2="250" y2="200" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#njco-arrow)"/>
  <rect x="20" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Nom, T0, fin</text>
  <text x="30" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">le nom est obligatoire</text>
  <line x1="200" y1="317.0" x2="240" y2="312" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#njco-arrow)"/>
  <rect x="1000" y="120" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Longueur de la fenêtre</text>
  <text x="1010" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">les tâches de la fenêtre</text>
  <line x1="1000" y1="137.0" x2="910" y2="255" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#njco-arrow)"/>
  <rect x="1000" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Partir de zéro</text>
  <text x="1010" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">trois phases, aucune tâche</text>
  <line x1="1000" y1="317.0" x2="776.0" y2="348" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#njco-arrow)"/>
  <rect x="1000" y="360" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="375" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Créer</text>
  <text x="1010" y="388" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">le plan s'ouvre</text>
  <line x1="1000" y1="377.0" x2="894.0" y2="370" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#njco-arrow)"/>
</svg>

---

## Les trois modèles \{#templates\}

**Nouveau plan** propose les trois modèles, dans cet ordre. Chacun indique son nombre de phases, son nombre de tâches et la longueur de sa fenêtre — les tâches de la fenêtre enchaînées l'une après l'autre, comme dans un nouveau plan.

| Modèle | Pour | Phases | Tâches | Fenêtre |
|---|---|---|---|---|
| **Montée de version Tools** | Une nouvelle version Tools sur les serveurs | 5 | 44 | ≈ 10 h 30 |
| **Montée de version applicative** | Une nouvelle version des applications | 6 | 77 | ≈ 26 h 35 |
| **Projet de mise en œuvre** | Une société, un pays ou des modules qui démarrent | 3 | 119 | ≈ 2 jours |

### Montée de version Tools \{#tools\}

*Services arrêtés, tables système et agents mis à jour, packages reconstruits, testés.* Ni conversion de données ni adaptation des applications — mais les objets spécifiques touchés par une nouvelle fonction Tools ont leurs tâches.

- **Préparation** (19 tâches) : le projet quatre semaines avant (fenêtre, décideurs, prérequis de la version, communication) ; l'installation dans les environnements inférieurs trois semaines avant — console Server Manager et agents, serveur de déploiement, puis développement, recette, pristine et pré-production — ; les développements que les nouveaux Tools changent deux semaines avant ; les tests et la répétition une semaine avant, jusqu'au comité des changements et au go / no-go pour la production.
- **Gel et arrêt** (7) : bandeau aux utilisateurs, fin de la chaîne batch, jobs planifiés et interfaces suspendus, contrôle qu'aucun utilisateur n'est connecté, arrêt des serveurs, sauvegardes et instantané pour le retour arrière.
- **Montée de version Tools** (9) : tables système, installation de la version sur les serveurs d'entreprise, web, AIS et BSSV, changements d'INI, puis package complet construit, déployé, et serveurs démarrés.
- **Validation** (5) : test technique, cas de test rejoués via AIS, test des utilisateurs clés, interfaces redémarrées, go / no-go pour l'ouverture aux utilisateurs.
- **Ouverture et hypercare** (4) : ouverture le lendemain, cinq jours de surveillance, retrait de l'ancienne version Tools une fois la situation stable.

### Montée de version applicative \{#application\}

*Objets spécifiques adaptés et promus, données converties, sécurité fusionnée, recette des utilisateurs.*

- **Préparation** (38 tâches, six sections à partir de six semaines avant) : projet et organisation ; nouvelle infrastructure quand la plateforme change ; logiciels et Tools ; nouveau path code, fusion des spécifications, adaptation des objets spécifiques — recensés par l'analyse [Préparer la montée de version](../upgrade/analysis.md) — et ce qui diffère encore du pristine ([Retour au standard](./back-to-standard.md)), puis package complet ; configuration préparée à l'avance (serveurs web, AIS, services métier, SSO, DNS) ; répétition sur une pré-production rafraîchie et neutralisée, jusqu'au go / no-go pour le week-end et au comité des changements.
- **Gel et arrêt** (8) : bandeau, chaîne batch de nuit, interfaces arrêtées, sauvegarde finale des bases, go / no-go pour lancer la montée de version.
- **Montée de version des données** (6) : conversions de tables sur les données de production, fusion des tables de contrôle, changements de structure, lecture des journaux de conversion, rapprochement des nombres de lignes et des totaux clés avant et après.
- **Bascule** (9) : alias DNS, répartiteur de charge et certificats ; démarrage des services de la nouvelle plateforme, SSO / LDAP, refusion de la sécurité (une tâche de type *Job*), contrôle de la plateforme.
- **Validation** (6) : tests techniques et métier, interfaces et planificateurs redémarrés, go / no-go pour l'ouverture, mail GO aux parties prenantes.
- **Ouverture et hypercare** (10) : ouverture et validation métier le lendemain, une semaine d'hypercare, décommissionnement des anciens serveurs, passage en exploitation et clôture du projet — chaque étape de clôture étant un go / no-go.

### Projet de mise en œuvre \{#implementation\}

*Données reprises à une date d'arrêté et rapprochées, interfaces basculées, utilisateurs ouverts.* La reprise de données est détaillée **objet par objet** : chaque objet forme sa propre section, avec une tâche par étape.

- **Préparation** (67 tâches, à partir de huit semaines avant) : le projet et la date d'arrêté ; le paramétrage (sociétés, plan comptable, ICA, UDC, options de traitement, versions) ; la sécurité et les utilisateurs ; les interfaces ; la **reprise des données de base** de six objets — carnet d'adresses, fiches clients, fiches fournisseurs, articles et articles / magasin, prix et coûts, immobilisations —, chacun extrait, nettoyé, chargé, contrôlé, rapproché et validé ; la répétition : deux chargements d'essai, la répétition générale de la reprise de l'arrêté, la validation du repli, le go / no-go et le comité des changements.
- **Arrêté** (44) : les dernières transactions et la clôture de la période dans le système actuel, qui passe en lecture seule ; les **données ouvertes à l'arrêté** pour sept objets — soldes d'ouverture de la comptabilité générale, créances ouvertes, dettes ouvertes, stocks et leur valeur, commandes d'achat ouvertes, commandes de vente ouvertes, valeurs des immobilisations —, chacun extrait, chargé, contrôlé, rapproché avec les soldes du système actuel et validé ; puis l'ouverture : balance, interfaces basculées, utilisateurs activés, premières transactions, go / no-go.
- **Hypercare** (8) : les premiers jours d'assistance et de surveillance des interfaces, puis la première clôture mensuelle dans JD Edwards, l'archivage du système actuel et le report des corrections urgentes dans les path codes inférieurs.

Un plan créé depuis un modèle est autonome : ses tâches peuvent être ajoutées, modifiées, retirées, confiées à un responsable et enchaînées autrement — voir [Vues du plan](../../framework/cutover/views.md#tasks).

---

## Conduire un projet JD Edwards avec son plan \{#project\}

Au-delà de son modèle, un plan recense les personnes du projet et les détails de chaque tâche, accompagne les équipes qui travaillent dans Excel et passe d'une installation à l'autre. Sur un projet JD Edwards :

- **Les personnes du projet** — les consultants de l'intégrateur, les équipes CNC et DBA, les utilisateurs clés de chaque module, un hébergeur — sont les [ressources](../../framework/cutover/views.md#resources) du plan. **Reprendre les noms des tâches** les crée à partir des responsables cités dans les tâches ; une personne sans compte Liberty est prévenue par e-mail quand une de ses tâches peut commencer.
- **Les détails de chaque tâche** — **Application** (*JDE*, un outil tiers, *Excel*), **Entité** (*ALL*, ou une société sur un projet de mise en œuvre qui démarre société par société), le **Référent** qui la valide — un utilisateur clé pour un contrôle métier —, les **Contributeurs** aux côtés du responsable, et le **Fichier** utilisé (un classeur de paramétrage, un script) — permettent à chaque équipe de filtrer les tâches et le suivi en direct sur sa propre partie — voir [Contenu d'une tâche](../../framework/cutover/overview.md#task-fields).
- **Le runbook Excel** part aux équipes qui suivent la bascule dans Excel — celles de l'intégrateur, d'un fournisseur — et revient rempli : **Importer le runbook** montre chaque changement avant de l'appliquer — voir [Runbook Excel](../../framework/cutover/views.md#excel).
- **Un plan préparé sur une autre installation** — celle de l'intégrateur, une plateforme de test — arrive sur l'installation de production par **Exporter** puis **Importer un plan**, ses tâches remises *À faire* — voir [Déplacer un plan vers une autre installation](../../framework/cutover/overview.md#transfer).

---

## Les plans de chaque environnement \{#environment\}

Les plans suivent l'[environnement choisi](../overview.md#environment) : ceux de la production et ceux d'un environnement de test sont présentés séparément. Une répétition se lance malgré tout depuis le plan de production — le champ **Environnement** de l'exécution indique où elle a lieu (`PY920`, une pré-production) — voir [Répétitions et bascule](../../framework/cutover/runs.md#start).

---

## Plans de bascule d'exemple \{#samples\}

La tâche Nomaflow **Plans de bascule d'exemple** (`nomajde-cutover-samples`), dans la catégorie **Démonstration** de la page des tâches, crée un plan d'exemple par modèle — *Tools upgrade — sample*, *Application upgrade — sample*, *Implementation project — sample* —, chacun avec sa bascule dans deux semaines, sa préparation échue déjà faite et une répétition en cours, pour découvrir la page et l'essayer avant un vrai projet. Elle n'est pas planifiée. Relancée, elle remplace uniquement ses plans d'exemple ; les plans des vrais projets ne sont jamais touchés. Les plans sont créés pour l'environnement sur lequel la tâche s'exécute — voir [Plans d'exemple](../../framework/cutover/overview.md#samples).

---

## Accès \{#access\}

La page correspond à l'entrée **Plans de bascule** du dossier **Revues**. Dans un rôle, l'entrée (ou le dossier) en **Lecture** ouvre les plans, leurs vues, leurs exécutions et leurs ressources, télécharge le runbook Excel et exporte un plan ; en **Lecture et modification**, elle permet aussi de créer et de modifier les plans, les tâches et les ressources, d'importer un plan ou un runbook rempli, et d'exécuter les plans (voir [L'onglet Accès](../../framework/build/secure/roles-and-permissions.md#access)). Parmi les [rôles prédéfinis](../overview.md#roles), le **Responsable de bascule** et l'**Administrateur** en disposent en lecture et modification ; le **Développeur** et l'**Exploitant de la plateforme**, en lecture.

Le lancement de la tâche *Plans de bascule d'exemple* s'accorde comme pour toute autre tâche.

---

## Conseils & bonnes pratiques \{#tips\}

- Partir du modèle le plus proche du projet, puis retirer ce qui ne s'applique pas — la section *Nouvelle infrastructure* quand la plateforme ne change pas, par exemple.
- Confier chaque tâche de la fenêtre à un responsable utilisateur de Liberty : pendant la bascule, il est prévenu quand sa tâche peut commencer. Les personnes sans compte s'ajoutent en ressources avec leur e-mail.
- Répéter sur une copie rafraîchie de la production, puis reprendre les durées de la répétition dans le plan avant le go / no-go.

---

## Voir aussi

- [Plans de bascule](../../framework/cutover/overview.md) — le fonctionnement d'un plan, de sa fenêtre et de son chemin critique.
- [Répétitions et bascule](../../framework/cutover/runs.md) — une exécution suivie en direct, comparée au plan.
- [Préparer la montée de version](../upgrade/analysis.md) — ce qu'une version demande d'adapter.
- [Retour au standard](./back-to-standard.md) — ce qui diffère encore du pristine.
