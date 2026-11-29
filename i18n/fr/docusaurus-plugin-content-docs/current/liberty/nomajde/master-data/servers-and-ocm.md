---
title: Serveurs et OCM
description: "Données JD Edwards → Serveurs et OCM dans Nomajde : quatre écrans en lecture seule sur ce que JD Edwards EnterpriseOne connaît de sa propre plateforme — les serveurs et leurs détails (path codes, chemins partagés, packages), les sources de données et l'Object Configuration Manager (OCM) —, lus dans les tables système de l'environnement choisi, sur Oracle, SQL Server et Db2."
keywords: [Nomajde, JD Edwards, JDE E1, CNC, serveurs, F9650, F9651, sources de données, F98611, OCM, Object Configuration Manager, F986101, path code, environnement, source de données, exploitant de la plateforme]
---

# Serveurs et OCM

**Données JD Edwards → Serveurs et OCM** regroupe quatre écrans sur ce que JD Edwards EnterpriseOne connaît de sa propre plateforme : **Serveurs** — les machines et le rôle de chacune —, **Détails des serveurs** — ce que porte chaque serveur : path codes, chemins partagés, packages —, **Sources de données** — le serveur, la base et le propriétaire de chaque source de données — et **Configuration des objets (OCM)** — la source de données qu'un environnement utilise pour une table, un état ou une fonction. Les questions qu'un administrateur CNC traite d'ordinaire dans plusieurs applications JD Edwards trouvent ici leur réponse dans quatre grilles.

Les quatre écrans sont **en lecture seule** : rien n'est modifié dans JD Edwards. Ils lisent les tables système de l'[environnement choisi](../overview.md#environment), sur Oracle, SQL Server et Db2.

---

## Vue d'ensemble

<svg viewBox="0 0 1320 482" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="sco-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="sco-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="sco-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="sco-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="14" width="880" height="454" rx="14" fill="url(#sco-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <rect x="238" y="30" width="168" height="222" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="50" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DONNÉES JD EDWARDS</text>
  <text x="250" y="72" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">▾ Serveurs et OCM</text>
  <rect x="246" y="82" width="152" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="258" y="97" fill="#4a9eff" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Serveurs</text>
  <text x="258" y="127" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Détails des serveurs</text>
  <text x="258" y="157" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Sources de données</text>
  <text x="258" y="187" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Configuration des objets…</text>
  <text x="250" y="220" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">lecture seule · Oracle,</text>
  <text x="250" y="234" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">SQL Server et Db2</text>
  <text x="424" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Serveurs</text>
  <text x="424" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Les machines connues de JD Edwards et leur rôle.</text>
  <rect x="1024" y="36" width="58" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="1053.0" y="48.2" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">SELECT</text>
  <rect x="424" y="80" width="150" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="434" y="94.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Rechercher…</text>
  <rect x="582" y="80" width="78" height="22" rx="5" fill="url(#sco-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="621.0" y="94.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">▶ Exécuter</text>
  <rect x="1022" y="80" width="60" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1052.0" y="94.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Exporter</text>
  <rect x="956" y="80" width="60" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="986.0" y="94.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Colonnes</text>
  <rect x="895" y="80" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="922.5" y="94.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Grouper</text>
  <rect x="834" y="80" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="861.5" y="94.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Filtres</text>
  <rect x="789" y="80" width="39" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="808.5" y="94.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Vues</text>
  <rect x="424" y="114" width="658" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="434" y="131.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CLÉ MACHINE</text>
  <text x="526" y="131.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">USAGE DU SERVEUR</text>
  <text x="676" y="131.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PORT</text>
  <text x="724" y="131.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TYPE DE MACHINE</text>
  <text x="828" y="131.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">VERSION</text>
  <text x="890" y="131.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SOURCE DE DONNÉES</text>
  <rect x="424" y="146" width="658" height="24" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="434" y="161.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">JDEDEPLOY</text>
  <text x="526" y="161.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">15 · Deployment Server</text>
  <text x="676" y="161.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">0</text>
  <text x="724" y="161.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">50 · Intel NT</text>
  <text x="828" y="161.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">E920</text>
  <text x="890" y="161.5" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="424" y="174" width="658" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="434" y="189.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">JDEENT01</text>
  <text x="526" y="189.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">20 · Enterprise Server</text>
  <text x="676" y="189.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">6017</text>
  <text x="724" y="189.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">35 · Linux</text>
  <text x="828" y="189.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">E920</text>
  <text x="890" y="189.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">JDEENT01 - 920 Server Map</text>
  <rect x="424" y="202" width="658" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="434" y="217.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">JDEDB01</text>
  <text x="526" y="217.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">25 · Data Server</text>
  <text x="676" y="217.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">0</text>
  <text x="724" y="217.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">35 · Linux</text>
  <text x="828" y="217.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">E920</text>
  <text x="890" y="217.5" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="424" y="230" width="658" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="434" y="245.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">JDEWEB01</text>
  <text x="526" y="245.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">30 · JAVA Application Server</text>
  <text x="676" y="245.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">8080</text>
  <text x="724" y="245.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">35 · Linux</text>
  <text x="828" y="245.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">E920</text>
  <text x="890" y="245.5" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="424" y="268" width="658" height="186" rx="8" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="438" y="288" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Consulter · Serveurs</text>
  <rect x="438" y="298" width="61" height="22" rx="5" fill="rgba(255,255,255,0.04)" stroke="#334155" strokeWidth="1"/>
  <text x="468.5" y="312.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Général</text>
  <rect x="505" y="298" width="61" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="535.5" y="312.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Détails</text>
  <rect x="438" y="330" width="630" height="22" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="448" y="344.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TYPE DE DÉTAIL</text>
  <text x="648" y="344.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NOM</text>
  <text x="788" y="344.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PORT</text>
  <rect x="438" y="356" width="630" height="20" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="448" y="369.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">30 · Environments</text>
  <text x="648" y="369.5" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">PD920</text>
  <text x="788" y="369.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">6017</text>
  <rect x="438" y="380" width="630" height="20" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="448" y="393.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">30 · Environments</text>
  <text x="648" y="393.5" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">PY920</text>
  <text x="788" y="393.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">6017</text>
  <rect x="438" y="404" width="630" height="20" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="448" y="417.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">60 · Server Share Path</text>
  <text x="648" y="417.5" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">\E920</text>
  <text x="788" y="417.5" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">0</text>
  <text x="1068" y="444" fill="#94a3b8" fontSize="9.5" textAnchor="end" fontFamily="system-ui, sans-serif">✕ Annuler</text>
  <rect x="20" y="60" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="75" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Serveurs et OCM</text>
  <text x="30" y="88" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">quatre écrans, un dossier</text>
  <line x1="200" y1="77.0" x2="238" y2="72" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#sco-arrow)"/>
  <rect x="20" y="190" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="205" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Les machines</text>
  <text x="30" y="218" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">et le rôle de chacune</text>
  <line x1="200" y1="207.0" x2="424" y2="172" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#sco-arrow)"/>
  <rect x="20" y="338" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="353" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une ligne ouvre sa fiche</text>
  <text x="30" y="366" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Général, puis Détails</text>
  <line x1="200" y1="355.0" x2="438" y2="308" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#sco-arrow)"/>
  <rect x="1120" y="40" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="55" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Lecture seule</text>
  <text x="1130" y="68" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">rien n'est écrit dans JD Edwards</text>
  <line x1="1120" y1="57.0" x2="1082" y2="46" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#sco-arrow)"/>
  <rect x="1120" y="120" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Filtres, groupes, export</text>
  <text x="1130" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">les outils habituels</text>
  <line x1="1120" y1="137.0" x2="1056" y2="102" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#sco-arrow)"/>
  <rect x="1120" y="348" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="363" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Détails</text>
  <text x="1130" y="376" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">path codes, chemins partagés…</text>
  <line x1="1120" y1="365.0" x2="1068" y2="368" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#sco-arrow)"/>
</svg>

---

## Fonctionnement des écrans \{#grids\}

Chaque écran est une grille sur une table système de JD Edwards, chargée à l'ouverture : recherche, **Filtres avancés**, **Vues**, **Filtres**, **Grouper**, **Colonnes** et export Excel. Les filtres avancés proposent les colonnes sur lesquelles on cherche — indiquées pour chaque écran ci-dessous.

Une valeur que JD Edwards code par une UDC — usage d'un serveur, type de machine, type de source de données, type d'objet, statut — occupe deux colonnes : le code (**… (ID)**) et son libellé.

Une ligne ouvre sa **fiche**, une boîte de dialogue titrée **Consulter** suivi du nom de l'écran — *Consulter · Serveurs* —, dont l'onglet **Général** affiche toutes les colonnes de la ligne. Sur **Serveurs**, un onglet **Détails** liste les détails de la machine. La fiche sert à la lecture : elle se ferme par **Annuler**.

Les dernières colonnes de chaque table sont les colonnes d'audit de JD Edwards — **ID utilisateur**, **ID programme**, **ID poste de travail**, **Date Maj**, **Heure de dernière mise à jour** : l'auteur de la dernière modification de la ligne, le programme et le poste utilisés, la date et l'heure.

---

## Serveurs \{#servers\}

**Serveurs** liste les machines connues de JD Edwards (F9650) : serveur de déploiement, serveurs d'entreprise, serveurs de base de données, serveurs web. Une machine figure une fois par usage : un serveur à la fois serveur d'entreprise et serveur de base de données occupe deux lignes.

| Colonne | Contenu |
|---|---|
| **Clé machine** | Le nom de la machine. |
| **Usage du serveur** | Son rôle : serveur de déploiement, serveur d'entreprise, serveur de données, serveur d'applications Java… |
| **Port** | Le port de cet usage (`6017` pour un serveur d'entreprise, `0` quand l'usage n'en a pas). |
| **Description** | La description saisie dans JD Edwards. |
| **Type de machine** | La plateforme — Intel NT, Linux, AS/400… |
| **Version** | La version de JD Edwards (`E920`). |
| **Source de données**, **Type de source de données** | La source de données *server map* d'un serveur d'entreprise et son type de base. |
| **Nom logique**, **Utilisateur principal**, **Site** | Le nom logique de la machine, son utilisateur principal et son site. |
| **Serveur de déploiement**, **Serveur de déploiement principal** | Le serveur de déploiement dont elle dépend, et s'il est le serveur principal. |
| **Package**, **Date / heure du package**, **Package de mise à jour**, **Date / heure de la mise à jour**, **Date / heure de la mise à jour système** | Le package déployé sur la machine, le dernier package de mise à jour et la dernière mise à jour système. |

Filtres avancés : **Clé machine**, **Usage du serveur**, **Description**, **Type de machine**, **Version**, **Site**.

L'onglet **Détails** de la fiche liste les lignes de [Détails des serveurs](#server-details) de la machine, tous ports confondus.

---

## Détails des serveurs \{#server-details\}

**Détails des serveurs** liste ce que porte chaque serveur (F9651) : une ligne par machine, port, type de détail et nom.

| Colonne | Contenu |
|---|---|
| **Clé machine**, **Port** | La machine et le port auxquels le détail se rapporte. |
| **Type de détail** | La nature du détail : environnements, chemins d'installation, chemin partagé, statut du serveur, chemin d'installation JAS, connexion du client HTML, protocole, URL du serveur… |
| **Nom** | La valeur du détail — pour le type *Environments*, un path code ou un environnement (`PD920`, `PY920`). |
| **Nom logique** | Le nom logique de la machine. |
| **Chemin partagé** | Le chemin partagé, pour un détail qui en a un. |

Filtres avancés : **Clé machine**, **Type de détail**, **Nom**.

Un filtre sur le type de détail *Environments* répond à la question « quel serveur sert `PD920` ? » ; un regroupement par **Clé machine** donne la liste propre à chaque machine.

---

## Sources de données \{#data-sources\}

**Sources de données** indique où se trouvent les données (F98611) : pour chaque source de données, son serveur, sa base et le propriétaire de ses tables.

| Colonne | Contenu |
|---|---|
| **Source de données** | Son nom — *Business Data - PROD*, *Central Objects - PD920*, *System - 920*… |
| **Classe de données**, **Type de source de données** | Ce qu'elle contient (données métier, objets centraux, tables de contrôle…) et le type de base (Oracle, SQL Server, Db2…). |
| **Serveur**, **Base de données**, **Propriétaire** | Le serveur de base de données, la base et le propriétaire — schéma ou bibliothèque — de ses tables (`PRODDTA`, `PD920`). |
| **Nom de la DLL**, **Liste de bibliothèques**, **Bibliothèque** | Le pilote de base de données et, pour Db2 for i, la liste de bibliothèques et la bibliothèque. |
| **Identifiant de connexion (O/N)**, **Propriétaire de table (O/N)**, **Décalage décimal (O/N)**, **Dates juliennes (O/N)**, **Concurrence** | Les réglages de la source de données tels que JD Edwards les applique. |
| **Instance de base de données**, **Port du serveur**, **JDBNET**, **Unicode**, **Prise en charge des LOB** | L'instance, le port et les indicateurs de la source de données. |

Filtres avancés : **Source de données**, **Classe de données**, **Type de source de données**, **Serveur**, **Base de données**, **Propriétaire**.

---

## Configuration des objets (OCM) \{#ocm\}

**Configuration des objets (OCM)** donne la source de données qu'un environnement utilise pour un objet (F986101) : où une table est lue, où un état s'exécute, où une fonction métier est appelée — pour tous (`*PUBLIC`) ou pour un utilisateur ou un rôle.

| Colonne | Contenu |
|---|---|
| **Nom d'environnement** | L'environnement du mappage (`PD920`, `JPD920`, un environnement de déploiement…). |
| **Nom d'objet** | L'objet — table, état, fonction métier —, ou `DEFAULT` pour le mappage de tous les objets de ce type. |
| **Type d'objet** | `TBLE` pour une table, `UBE` pour un état, `BSFN` pour une fonction métier… |
| **Utilisateur / rôle** | Le destinataire du mappage : `*PUBLIC`, un rôle ou un utilisateur. |
| **Statut** | Mappage actif ou non. |
| **Source de données**, **Mode de la source de données** | La source de données utilisée, et si elle est la source principale. |
| **Application de substitution**, **Code produit** | L'application à laquelle le mappage est limité (`*ALL` pour toutes) et le code produit de l'objet. |

Filtres avancés : **Nom d'environnement**, **Nom d'objet**, **Type d'objet**, **Utilisateur / rôle**, **Statut**, **Source de données**.

L'OCM compte des milliers de lignes : partir des filtres avancés — un environnement et un objet pour savoir où une table est lue, un environnement et un utilisateur ou un rôle pour lister ce qui n'est mappé que pour eux, une source de données pour voir les objets qui pointent vers elle.

---

## Accès \{#access\}

Le dossier **Serveurs et OCM** est attribué aux rôles prédéfinis **Exploitant de la plateforme** et **Administrateur** (voir [Rôles prédéfinis](../overview.md#roles)) ; un rôle qui détient le dossier reçoit aussi les écrans qu'une version ultérieure y ajoute. La connexion utilisée pour lire JD Edwards doit pouvoir lire F9650, F9651, F98611 et F986101 dans la bibliothèque système.

---

## Conseils & bonnes pratiques \{#tips\}

- Avant une montée de version ou la création d'un environnement, exporter **Sources de données** et **Configuration des objets (OCM)** : c'est la cartographie de la plateforme telle que JD Edwards la décrit lui-même.
- Pour comprendre pourquoi un utilisateur ne voit pas les mêmes données que ses collègues, filtrer l'OCM sur l'environnement et sur cet utilisateur ou l'un de ses rôles : un mappage propre à un utilisateur ou à un rôle l'emporte sur `*PUBLIC`.
- Un mappage inactif reste dans la table : filtrer sur les mappages actifs (**Statut**) pour lire ce que JD Edwards utilise réellement.
- Avec plusieurs JD Edwards derrière le connecteur, choisir d'abord l'environnement : les quatre écrans lisent les tables système de l'environnement choisi.

---

## Voir aussi

- [Architecture](../monitoring/architecture.md) — la plateforme dessinée à partir de Server Manager et de la base.
- [Server Manager](../monitoring/server-manager.md) — les instances, lues en direct dans la console.
- [Sociétés, articles, paramétrage et OMW](./delivered-screens.md) — les autres écrans livrés sur les tables de JD Edwards.
