---
title: Audit de la base de données
description: "Supervision → Audit de la base de données dans Nomajde : la base de JD Edwards EnterpriseOne lue en direct dans son propre dictionnaire — Oracle, SQL Server, Db2 pour Linux / UNIX / Windows ou Db2 for i (IBM i) — comme la lit un audit : l'instance et sa mémoire, ce que disent les chiffres, le stockage et les tables d'interface à purger, la répartition du temps, les sauvegardes et exports, la répartition des lectures, les requêtes les plus coûteuses avec leurs plans, les statistiques et les fenêtres de maintenance, la base dans le temps d'après les relevés et les sessions échantillonnées, et l'audit en rapport PDF et en classeur Excel — sans aucune vue des packs Diagnostics ou Tuning."
keywords: [Nomajde, JD Edwards, JDE E1, audit de la base, Oracle, relevé de la base, échantillonnage des sessions actives, Data Pump, RMAN, tables d'interface, EDSP, purge, fenêtre de maintenance, calcul des statistiques, plan d'exécution, lectures physiques, rapport PDF, classeur Excel, tablespace, NOARCHIVELOG, journaux redo, cache, analyse complète, sessions, objets invalides, index inutilisables, statistiques, control_management_pack_access, AWR, ASH, SQL Server, journal de transactions, fichiers de données, Db2, Db2 for i, IBM i, AS/400, pools de disques, ASP, journaux]
---

# Audit de la base de données

**Supervision → Audit de la base de données** lit la base de JD Edwards en direct dans son propre dictionnaire, comme la lit un audit : ce qu'est l'instance, ce que disent les chiffres, puis le détail par sujet, en cinq onglets. La page ne fait que lire. Quatre bases sont lues — **Oracle**, **SQL Server**, **Db2 pour Linux / UNIX / Windows** et **Db2 for i** (IBM i, AS/400) — avec les mêmes sections et les mêmes règles, chacune dans ses propres termes : voir [Selon la base](#databases). Sur une autre base, la page indique la base du pool JD Edwards et ne lit rien.

Sur Oracle, aucune vue AWR, ASH, ADDM ni aucune vue des conseillers n'est lue : elles appartiennent à des packs licenciés à part, et les lire compterait déjà comme une utilisation. La page ne lit que les vues propres de la base : les chiffres d'activité comptent depuis le démarrage de l'instance, et l'onglet [Dans le temps](#over-time) tient son propre historique.

**Rapport (PDF)** et **Classeur (Excel)**, à côté du bouton d'actualisation, produisent l'audit sous forme de document à lire et de classeur de travail — voir [Rapport et classeur](#report).

---

## Vue d'ensemble

<svg viewBox="0 0 1200 386" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="ndbg-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="ndbg-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="ndbg-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="ndbg-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="348" rx="14" fill="url(#ndbg-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Audit de la base de données</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">La base JD Edwards lue en direct dans son propre dictionnaire : taille, activité, ce qui coûte le plus, ce qui est cassé.</text>
  <text x="960" y="43" fill="#94a3b8" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">Mis à jour à 14:02</text>
  <rect x="838" y="28" width="24" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="850.0" y="42.5" fill="#94a3b8" fontSize="11" textAnchor="middle" fontFamily="system-ui, sans-serif">↻</text>
  <rect x="725" y="28" width="105" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="777.5" y="42.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Classeur (Excel)</text>
  <rect x="628" y="28" width="89" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="672.5" y="42.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Rapport (PDF)</text>
  <rect x="240" y="84" width="137" height="36" rx="8" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="252" y="99" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Vue d'ensemble</text>
  <text x="252" y="112" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">L'instance et ce que dise…</text>
  <rect x="385" y="84" width="137" height="36" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1.2"/>
  <text x="397" y="99" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Stockage</text>
  <text x="397" y="112" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Taille, tablespaces, les …</text>
  <rect x="530" y="84" width="137" height="36" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1.2"/>
  <text x="542" y="99" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Activité</text>
  <text x="542" y="112" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Cache et attentes, instru…</text>
  <rect x="675" y="84" width="137" height="36" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1.2"/>
  <text x="687" y="99" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Objets</text>
  <text x="687" y="112" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Objets invalides, index, …</text>
  <rect x="820" y="84" width="137" height="36" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1.2"/>
  <text x="832" y="99" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Dans le temps</text>
  <text x="832" y="112" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Chiffres par intervalle, …</text>
  <rect x="240" y="132" width="720" height="108" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="150" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">INSTANCE</text>
  <text x="252" y="170" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Oracle 19.0 · instance ORCL @ JDEDB01 · base ORCL · PDB JDEPD · mode ARCHIVELOG</text>
  <text x="252" y="186" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">control_management_pack_access NONE · cursor_sharing EXACT · pga_aggregate_limit 4 GB · sga_target 0 · streams_pool_size 0</text>
  <text x="252" y="204" fill="#4a9eff" fontSize="9" fontFamily="system-ui, sans-serif">buffer cache 6 144 Mo · shared pool 2 048 Mo · large pool 128 Mo · streams pool 64 Mo · SGA au plus 12 288 Mo</text>
  <text x="252" y="222" fill="#64748b" fontSize="8.5" fontStyle="italic" fontFamily="system-ui, sans-serif">Une base enfichable : un paramètre mémoire à 0 peut seulement dire qu'il est fixé au niveau du conteneur.</text>
  <text x="240" y="260" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">CE QUE DISENT LES CHIFFRES</text>
  <circle cx="250" cy="285.5" r="3.5" fill="#fb923c"/>
  <text x="262" y="289" fill="#64748b" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ACTIVITÉ</text>
  <text x="410" y="289" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Depuis le démarrage : 6,2 sessions actives en moyenne pour 8 processeur(s), dont 22 % du temps sur processeur…</text>
  <circle cx="250" cy="304.5" r="3.5" fill="#fb923c"/>
  <text x="262" y="308" fill="#64748b" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RÉPARTITION DES LECTURES</text>
  <text x="410" y="308" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Objets concentrant une part importante des lectures physiques : F47012 (31,2 %), F4211 (12,8 %).</text>
  <circle cx="250" cy="323.5" r="3.5" fill="#fb923c"/>
  <text x="262" y="327" fill="#64748b" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SAUVEGARDES ET EXPORTS</text>
  <text x="410" y="327" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Jobs Data Pump démarrés pendant les heures ouvrées (lundi–vendredi, 8 h–19 h) : 2 sur 9 connus.</text>
  <circle cx="250" cy="342.5" r="3.5" fill="#4a9eff"/>
  <text x="262" y="346" fill="#64748b" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">OBJETS ET STATISTIQUES</text>
  <text x="410" y="346" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Statistiques collectées automatiquement dans 7 fenêtre(s) de maintenance, 52 h par semaine au total.</text>
  <rect x="20" y="90" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="105" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Cinq onglets</text>
  <text x="30" y="118" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">chacun compte ses points à revoir</text>
  <line x1="200" y1="107.0" x2="240" y2="100" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ndbg-arrow)"/>
  <rect x="20" y="188" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="203" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">La mémoire telle qu'elle est</text>
  <text x="30" y="216" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">taille réelle des pools, PDB compris</text>
  <line x1="200" y1="205.0" x2="252" y2="200" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ndbg-arrow)"/>
  <rect x="20" y="306" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="321" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ce que disent les chiffres</text>
  <text x="30" y="334" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">orange à revoir, bleu pour info</text>
  <line x1="200" y1="323.0" x2="250" y2="286" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ndbg-arrow)"/>
  <rect x="1000" y="14" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="29" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Rapport · Classeur</text>
  <text x="1010" y="42" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">PDF à lire, tout en Excel</text>
  <line x1="1000" y1="31.0" x2="820" y2="50" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ndbg-arrow)"/>
  <rect x="1000" y="58" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="73" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Actualiser</text>
  <text x="1010" y="86" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">toutes les sections, pour tous</text>
  <line x1="1000" y1="75.0" x2="850" y2="50" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ndbg-arrow)"/>
  <rect x="1000" y="112" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="127" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Dans le temps</text>
  <text x="1010" y="140" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">relevés et échantillonnages</text>
  <line x1="1000" y1="129.0" x2="920" y2="112" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ndbg-arrow)"/>
</svg>

---

## Les cinq onglets \{#tabs\}

Chaque onglet indique, à côté de sa description, combien de ses points sont à revoir.

| Onglet | Sections |
|---|---|
| **Vue d'ensemble** | **Instance** et **Ce que disent les chiffres**. |
| **Stockage** | **Volumétrie**, **Tablespaces**, **Tables les plus volumineuses**, **Tables d'interface et de journalisation**. |
| **Activité** | **Activité**, **Où le temps a été attendu**, **Sessions**, **Fichiers redo**, **Sauvegardes et exports**, **Répartition des lectures**, **Requêtes SQL les plus coûteuses**. |
| **Objets** | **Objets et statistiques**. |
| **Dans le temps** | Les chiffres par intervalle conservés par les relevés, le rythme de remplissage des tablespaces, les sessions actives échantillonnées — voir [Dans le temps](#over-time). |

### Vue d'ensemble \{#overview\}

**Instance** donne la version, l'instance et son serveur, la base (avec sa base enfichable s'il y en a une), le mode d'archivage, la plateforme et les paramètres qui comptent (`control_management_pack_access`, `cursor_sharing`, `db_block_size`, `open_cursors`, `pga_aggregate_limit`, `db_cache_size`, `shared_pool_size`, `streams_pool_size`, `processes`, `sga_target`, `undo_retention`…). En dessous figure la mémoire réellement allouée : **buffer cache**, **shared pool**, **large pool**, **streams pool** et **SGA au plus**, en Mo. Dans une base enfichable, un paramètre mémoire à 0 peut seulement signifier qu'il est fixé au niveau du conteneur : les tailles affichées sont les tailles réelles, et la page le précise.

**Ce que disent les chiffres** regroupe les constats de toutes les sections, ceux à revoir en premier — voir [Ce que disent les chiffres](#findings).

### Stockage \{#storage\}

**Volumétrie** selon ce que contient chaque propriétaire — données métier, tables de contrôle, objets centraux, système, bibliothèque d'objets, dictionnaire de données, Oracle, autres — ; **Tablespaces**, avec ce qu'ils utilisent et ce qu'ils peuvent atteindre ; **Tables les plus volumineuses**, index et LOB compris, avec leur description issue de l'Object Librarian — lu par le lien de base de données du pool quand l'Object Librarian se trouve dans une autre base. Si le compte ne peut pas le lire, les tailles s'affichent sans les descriptions, et *Ce que disent les chiffres* indique la table sur laquelle accorder le droit.

**Tables d'interface et de journalisation** (Oracle) liste les tables EDI (F47…), les fichiers Z des interfaces et les journaux de traitements et d'utilisation (F986110, F986110R, F98911), les plus volumineuses d'abord : la table, sa description, sa nature (**EDI**, **Interface (fichier Z)**, **Journal**), sa taille, ses lignes, et les lignes **Insérées** et **Supprimées** depuis le dernier calcul de ses statistiques. **Compter** lit une table en entier — ce qui peut prendre du temps sur une grosse table — et donne ses lignes **traitées** et **non traitées** selon son indicateur de traitement (`EDSP` ; le statut du traitement pour F986110), avec la date **Plus ancienne** et **Plus récente**. Une table où des lignes sont insérées sans qu'aucune ne soit supprimée n'est jamais purgée : *Ce que disent les chiffres* la nomme.

### Activité \{#activity\}

**Activité** réunit cinq chiffres sur une même bande — taux de succès du cache, analyses complètes, exécutions, validations, tris sur disque — et, sur Oracle, la répartition du temps de la base depuis son démarrage : les **sessions au travail en moyenne** rapportées aux processeurs, la part **de leur temps sur un processeur**, les **processeurs utilisés par la base** et les **processeurs du serveur occupés**, avec la part en attente des disques. **Où le temps a été attendu** donne pour chaque attente son total, son nombre et sa durée unitaire (**ms chacune**) : une lecture lente et un excès de lectures rapides n'appellent pas la même action.

**Sessions** regroupe les sessions par programme — noyaux JDE, traitements JDE, serveurs web / AIS, clients de développement JDE, outils, et les sessions de la lecture elle-même (*Liberty (cette lecture)*), qui ne sont jamais comptées comme un outil. **Fichiers redo** présente les groupes et leurs bascules heure par heure.

**Sauvegardes et exports** (Oracle) liste les **jobs Data Pump** — leur début (la création de leur table maître), leur état, leurs sessions et la taille de leur table maître, puis les sessions de ceux en cours —, les **sauvegardes RMAN des 30 derniers jours** et les **jobs du planificateur qui lancent un export ou une sauvegarde**. Un export lancé par cron sur le serveur n'est pas visible. Les heures sont celles du serveur de base de données.

**Répartition des lectures** (Oracle) donne, sous **Lectures physiques**, **Lectures logiques** et **Attentes de verrous de ligne**, les tables et index des propriétaires JDE les plus sollicités depuis le démarrage de l'instance — un index ou un LOB sous sa table, décrit d'après l'Object Librarian, avec sa part du total de la base (**% du total**). Le compteur d'une table repart à zéro quand elle est vidée (truncate) ou reconstruite : une table d'interface vidée par son traitement batch peut afficher moins qu'elle n'a lu. Une fois la tâche [Relevé de la base de données](../jobs.md#db-snapshot) planifiée, la [synthèse de la plateforme](../synthesis.md#report) indique la répartition des lectures sur les relevés conservés, intervalle par intervalle.

**Requêtes SQL les plus coûteuses** donne le coût de chaque requête par exécution (**ms par exécution**, **Lectures logiques par exécution**, **Lectures physiques par exécution**, **Lignes par exécution**), le nombre de **Plans** utilisés, sa **Dernière exécution** et les tables JDE qu'elle cite. Un clic l'ouvre : son texte complet, chaque plan avec son coût par exécution (un clic en affiche un), les lignes du plan — chaque index avec sa table, la taille et la description de chaque objet, ses **Conditions**, la lecture complète d'un gros objet signalée — et les tables qu'elle lit, telles que l'optimiseur les connaît, avec les statistiques périmées ou absentes signalées. Un plan sorti de la shared pool est indiqué comme tel.

### Objets \{#objects\}

**Objets et statistiques** présente les objets invalides, les index inutilisables, les tables aux statistiques **Verrouillées**, le **Job automatique des statistiques** avec ses **Derniers calculs**, et les plus grandes tables JDE aux statistiques périmées ou absentes, décrites d'après l'Object Librarian. Sur Oracle, la section indique aussi quand les statistiques sont calculées :

- les préférences du calcul sur une ligne — la part de lignes modifiées qui rend une table périmée, ce qui est calculé, le calcul en parallèle ou non ;
- **les fenêtres de maintenance** : **Fenêtre**, **Jours**, **Ouvre à**, **Pour**, **Prochaine**, et si chacune **Calcule les statistiques** — les heures sont celles de la base : une fenêtre garde le fuseau horaire du planificateur et peut donc s'ouvrir le matin à l'heure du serveur ;
- **les calculs automatiques des 30 derniers jours**, chacun dans sa fenêtre : sa durée (**Minutes**), la part **De la fenêtre** utilisée, un calcul interrompu par la fin de sa fenêtre étant signalé ;
- **les tables JDE que le dernier calcul automatique n'a pas terminées**.

---

## Ce que disent les chiffres \{#findings\}

| Signalé | Signification |
|---|---|
| Un tablespace au-delà de 85 % | De ce qu'il peut atteindre. |
| NOARCHIVELOG | Pas de restauration à un instant donné. |
| Fichiers redo à un seul membre, ou qui basculent trop souvent | Un fichier perdu est un groupe perdu ; les fichiers sont sous-dimensionnés pour l'activité. |
| Cache trop court, analyses complètes | Le cache est court pour ce qui est lu ; les requêtes ne sont pas partagées. |
| Outils connectés à la base | Des sessions d'autres programmes que JD Edwards (les clients de développement JD Edwards et les sessions de la lecture elle-même ne sont pas des outils). |
| Objets invalides, index inutilisables, statistiques jamais calculées, périmées ou verrouillées | Sur les propriétaires JD Edwards. |
| `control_management_pack_access` | Si les fonctions des packs Diagnostics / Tuning peuvent être utilisées — une exposition de licence s'ils ne sont pas détenus. |
| Tables sans description | Le compte ne peut pas lire la table de l'Object Librarian : les plus grosses tables s'affichent sans leur description, et la ligne donne le `GRANT SELECT` à exécuter. |

Sur Oracle, l'activité et les statistiques ajoutent leurs propres règles :

| Signalé | Signification |
|---|---|
| Répartition du temps | Les sessions au travail en moyenne rapportées aux processeurs, et la part sur un processeur. |
| Lectures monobloc lentes, ou rapides mais trop nombreuses | Un stockage lent ; ou trop de lectures — requêtes, index et statistiques à examiner. |
| Commits lents à écrire leur redo | Disques des fichiers redo lents, ou commits trop fréquents. |
| Data Pump en attente du streams pool | La taille réelle du pool, à fixer au niveau du conteneur dans une base enfichable. |
| Sessions retenues par la limite de la PGA, PGA au-delà de sa cible, Resource Manager | Avec `pga_aggregate_limit` et le pic de la PGA, la cible, le plan de ressources en vigueur. |
| Sauvegardes ou exports parmi les principales attentes | Leur planification par rapport aux heures ouvrées. |
| Un objet concentrant une forte part des lectures, des attentes de verrous de ligne | Les tables sur lesquelles agir — F0002 (Next Numbers) est le cas classique pour les verrous. |
| Une requête exécutée avec plusieurs plans | Un changement de plan peut expliquer un ralentissement. |
| Jobs Data Pump en cours, abandonnés, ou démarrés pendant les heures ouvrées | Du lundi au vendredi, de 8 h à 19 h, à l'heure du serveur de base de données ; un job abandonné conserve sa table maître. |
| Aucune sauvegarde RMAN visible, sauvegardes pendant les heures ouvrées | Dans une base enfichable, le conteneur les enregistre : à vérifier avec le DBA. |
| Tables d'interface ou de journalisation jamais purgées | Lignes insérées, aucune supprimée depuis le calcul de leurs statistiques. |
| Job des statistiques désactivé, aucun calcul depuis une semaine, un calcul non abouti | Les statistiques ne sont alors plus tenues à jour. |
| Calculs interrompus par leur fenêtre, un calcul proche de l'être, tables laissées par le dernier passage | La fenêtre est trop courte pour le volume. |
| Fenêtre sans calcul, fenêtres ouvertes pendant les heures ouvrées, heures par semaine | Quand le calcul entre en concurrence avec les utilisateurs. |
| Calcul limité aux objets d'Oracle, STALE_PERCENT différent de 10 | Les tables JDE jamais traitées ; une table périmée plus tard ou plus tôt qu'avec la valeur d'Oracle. |
| Tables JDE périmées alors que le dernier calcul s'est terminé | Elles évoluent plus vite que la fréquence des fenêtres : un calcul après leur traitement batch. |

Ce sont les règles d'Oracle ; les autres bases appliquent les mêmes dans leurs propres termes, avec quelques règles qui leur sont propres — voir [Selon la base](#databases).

---

## Dans le temps \{#over-time\}

L'onglet **Dans le temps** (Oracle seulement) présente ce que deux tâches conservent dans la base de Nomajde — le [Relevé de la base de données](../jobs.md#db-snapshot), toutes les 15 minutes, et l'[Échantillonnage des sessions actives de la base](../jobs.md#db-sampling) — sans aucune vue du pack Diagnostics.

<svg viewBox="0 0 1200 496" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="ndbh-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="ndbh-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="ndbh-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="ndbh-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="460" rx="14" fill="url(#ndbh-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">LA BASE DANS LE TEMPS</text>
  <text x="960" y="46" fill="#64748b" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">672 relevés</text>
  <rect x="240" y="58" width="251" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="268.5" y="73.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">1 jour</text>
  <line x1="297" y1="63" x2="297" y2="77" stroke="#334155" strokeWidth="1"/>
  <text x="328.5" y="73.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">3 jours</text>
  <rect x="361" y="59" width="61" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="391.5" y="73.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">7 jours</text>
  <line x1="423" y1="63" x2="423" y2="77" stroke="#334155" strokeWidth="1"/>
  <text x="457.0" y="73.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">14 jours</text>
  <circle cx="250" cy="102.5" r="3.5" fill="#fb923c"/>
  <text x="262" y="106" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Intervalle le plus chargé, à partir du 15/12 10:15 : 7,8 sessions actives en moyenne pour 8 processeur(s), dont 24 % sur processeur…</text>
  <circle cx="250" cy="121.5" r="3.5" fill="#fb923c"/>
  <text x="262" y="125" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Le tablespace PRODDTAT croît de 1 850 Mo par jour : saturation prévue dans environ 41 jours à ce rythme.</text>
  <rect x="240" y="138" width="720" height="86" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <rect x="241.5" y="215.7" width="9.9" height="4.3" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="241.5" y="205.7" width="9.9" height="10.0" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="254.4" y="216.6" width="9.9" height="3.4" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="254.4" y="208.7" width="9.9" height="7.9" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="267.2" y="216.1" width="9.9" height="3.9" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="267.2" y="206.8" width="9.9" height="9.2" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="280.1" y="215.2" width="9.9" height="4.8" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="280.1" y="203.9" width="9.9" height="11.3" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="292.9" y="214.0" width="9.9" height="6.0" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="292.9" y="200.0" width="9.9" height="14.0" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="305.8" y="211.5" width="9.9" height="8.5" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="305.8" y="191.8" width="9.9" height="19.8" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="318.6" y="211.0" width="9.9" height="9.0" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="318.6" y="190.2" width="9.9" height="20.9" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="331.5" y="209.4" width="9.9" height="10.6" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="331.5" y="184.7" width="9.9" height="24.7" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="344.4" y="207.8" width="9.9" height="12.2" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="344.4" y="179.2" width="9.9" height="28.6" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="357.2" y="206.2" width="9.9" height="13.8" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="357.2" y="174.0" width="9.9" height="32.2" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="370.1" y="203.7" width="9.9" height="16.3" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="370.1" y="165.8" width="9.9" height="38.0" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="382.9" y="203.6" width="9.9" height="16.4" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="382.9" y="165.5" width="9.9" height="38.2" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="395.8" y="202.8" width="9.9" height="17.2" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="395.8" y="162.5" width="9.9" height="40.2" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="408.6" y="202.2" width="9.9" height="17.8" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="408.6" y="160.7" width="9.9" height="41.5" fill="#fb923c" fillOpacity="0.95"/>
  <rect x="421.5" y="202.0" width="9.9" height="18.0" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="421.5" y="160.1" width="9.9" height="41.9" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="434.4" y="201.1" width="9.9" height="18.9" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="434.4" y="157.1" width="9.9" height="44.0" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="447.2" y="202.8" width="9.9" height="17.2" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="447.2" y="162.5" width="9.9" height="40.2" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="460.1" y="203.6" width="9.9" height="16.4" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="460.1" y="165.5" width="9.9" height="38.2" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="472.9" y="204.8" width="9.9" height="15.2" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="472.9" y="169.4" width="9.9" height="35.5" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="485.8" y="206.2" width="9.9" height="13.8" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="485.8" y="174.0" width="9.9" height="32.2" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="498.6" y="206.7" width="9.9" height="13.3" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="498.6" y="175.6" width="9.9" height="31.1" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="511.5" y="209.4" width="9.9" height="10.6" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="511.5" y="184.7" width="9.9" height="24.7" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="524.4" y="211.0" width="9.9" height="9.0" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="524.4" y="190.2" width="9.9" height="20.9" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="537.2" y="212.6" width="9.9" height="7.4" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="537.2" y="195.4" width="9.9" height="17.3" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="550.1" y="214.0" width="9.9" height="6.0" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="550.1" y="200.0" width="9.9" height="14.0" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="562.9" y="214.1" width="9.9" height="5.9" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="562.9" y="200.3" width="9.9" height="13.8" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="575.8" y="216.1" width="9.9" height="3.9" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="575.8" y="206.8" width="9.9" height="9.2" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="588.6" y="216.6" width="9.9" height="3.4" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="588.6" y="208.7" width="9.9" height="7.9" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="601.5" y="216.8" width="9.9" height="3.2" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="601.5" y="209.3" width="9.9" height="7.5" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="614.4" y="216.6" width="9.9" height="3.4" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="614.4" y="208.7" width="9.9" height="7.9" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="627.2" y="215.0" width="9.9" height="5.0" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="627.2" y="203.3" width="9.9" height="11.7" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="640.1" y="215.2" width="9.9" height="4.8" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="640.1" y="203.9" width="9.9" height="11.3" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="652.9" y="214.0" width="9.9" height="6.0" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="652.9" y="200.0" width="9.9" height="14.0" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="665.8" y="212.6" width="9.9" height="7.4" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="665.8" y="195.4" width="9.9" height="17.3" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="678.6" y="211.0" width="9.9" height="9.0" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="678.6" y="190.2" width="9.9" height="20.9" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="691.5" y="208.3" width="9.9" height="11.7" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="691.5" y="181.1" width="9.9" height="27.2" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="704.4" y="207.8" width="9.9" height="12.2" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="704.4" y="179.2" width="9.9" height="28.6" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="717.2" y="206.2" width="9.9" height="13.8" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="717.2" y="174.0" width="9.9" height="32.2" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="730.1" y="204.8" width="9.9" height="15.2" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="730.1" y="169.4" width="9.9" height="35.5" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="742.9" y="203.6" width="9.9" height="16.4" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="742.9" y="165.5" width="9.9" height="38.2" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="755.8" y="201.7" width="9.9" height="18.3" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="755.8" y="159.0" width="9.9" height="42.7" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="768.6" y="202.2" width="9.9" height="17.8" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="768.6" y="160.7" width="9.9" height="41.5" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="781.5" y="202.0" width="9.9" height="18.0" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="781.5" y="160.1" width="9.9" height="41.9" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="794.4" y="202.2" width="9.9" height="17.8" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="794.4" y="160.7" width="9.9" height="41.5" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="807.2" y="202.8" width="9.9" height="17.2" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="807.2" y="162.5" width="9.9" height="40.2" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="820.1" y="202.6" width="9.9" height="17.4" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="820.1" y="161.9" width="9.9" height="40.7" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="832.9" y="204.8" width="9.9" height="15.2" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="832.9" y="169.4" width="9.9" height="35.5" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="845.8" y="206.2" width="9.9" height="13.8" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="845.8" y="174.0" width="9.9" height="32.2" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="858.6" y="207.8" width="9.9" height="12.2" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="858.6" y="179.2" width="9.9" height="28.6" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="871.5" y="209.4" width="9.9" height="10.6" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="871.5" y="184.7" width="9.9" height="24.7" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="884.4" y="210.0" width="9.9" height="10.0" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="884.4" y="186.6" width="9.9" height="23.4" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="897.2" y="212.6" width="9.9" height="7.4" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="897.2" y="195.4" width="9.9" height="17.3" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="910.1" y="214.0" width="9.9" height="6.0" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="910.1" y="200.0" width="9.9" height="14.0" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="922.9" y="215.2" width="9.9" height="4.8" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="922.9" y="203.9" width="9.9" height="11.3" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="935.8" y="216.1" width="9.9" height="3.9" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="935.8" y="206.8" width="9.9" height="9.2" fill="#fb923c" fillOpacity="0.7"/>
  <rect x="948.6" y="215.5" width="9.9" height="4.5" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="948.6" y="205.1" width="9.9" height="10.4" fill="#fb923c" fillOpacity="0.7"/>
  <line x1="240" y1="148.5" x2="960" y2="148.5" stroke="#94a3b8" strokeWidth="1" strokeDasharray="4 3"/>
  <text x="954" y="144.47058823529412" fill="#94a3b8" fontSize="8" textAnchor="end" fontFamily="system-ui, sans-serif">8 processeurs</text>
  <text x="240" y="238" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">sessions au travail par intervalle : sur un processeur (bleu), en attente (orange) ; pointillé : les processeurs — choisir un intervalle</text>
  <text x="240" y="260" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Les intervalles les plus chargés</text>
  <rect x="240" y="266" width="720" height="24" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="281.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">QUAND</text>
  <text x="370" y="281.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SESSIONS AU TRAVAIL</text>
  <text x="490" y="281.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SUR UN PROCESSEUR</text>
  <text x="600" y="281.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PREMIÈRE ATTENTE (MS CHACUNE)</text>
  <text x="830" y="281.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LECTURES PHYSIQUES / S</text>
  <rect x="240" y="294" width="720" height="22" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="308.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">15/12 10:15 → 10:30</text>
  <text x="370" y="308.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">7,8</text>
  <text x="490" y="308.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">24 %</text>
  <text x="600" y="308.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">db file sequential read (0,4 ms)</text>
  <text x="830" y="308.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">18 420</text>
  <rect x="240" y="320" width="720" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="334.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">15/12 10:30 → 10:45</text>
  <text x="370" y="334.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">7,1</text>
  <text x="490" y="334.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">27 %</text>
  <text x="600" y="334.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">db file sequential read (0,4 ms)</text>
  <text x="830" y="334.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">16 980</text>
  <line x1="240" y1="354" x2="960" y2="354" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="370" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">QUI TRAVAILLAIT : LES SESSIONS ACTIVES ÉCHANTILLONNÉES</text>
  <text x="240" y="392" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Échantillonner maintenant pendant</text>
  <rect x="416.32000000000005" y="379" width="52" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="442.32000000000005" y="393.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">15 min</text>
  <rect x="474.32000000000005" y="379" width="52" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="500.32000000000005" y="393.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">30 min</text>
  <rect x="532.32" y="379" width="37" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="550.82" y="393.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">1 h</text>
  <rect x="575.32" y="379" width="37" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="593.82" y="393.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">2 h</text>
  <rect x="240" y="408" width="183" height="22" rx="5" fill="url(#ndbh-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="331.5" y="422.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">● 16/12 09:30 · 412 échantillons</text>
  <rect x="440" y="408" width="173" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="526.5" y="422.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">15/12 09:30 · 720 échantillons</text>
  <text x="240" y="448" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Échantillonnage en cours jusqu'à 10:30 — relu toutes les 15 secondes.</text>
  <rect x="900" y="436" width="60" height="22" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="930.0" y="450.5" fill="#f87171" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Arrêter</text>
  <text x="240" y="468" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">Ce que faisaient les sessions actives · Les requêtes au travail · Qui a envoyé le travail · Les objets attendus · Les sessions qui en ont bloqué d'autres</text>
  <rect x="20" y="50" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="65" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">La période</text>
  <text x="30" y="78" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">1 à 14 jours de relevés</text>
  <line x1="200" y1="67.0" x2="240" y2="70" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ndbh-arrow)"/>
  <rect x="20" y="168" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="183" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Choisir un intervalle</text>
  <text x="30" y="196" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ouvre ses attentes et requêtes</text>
  <line x1="200" y1="185.0" x2="407.1428571428571" y2="178" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ndbh-arrow)"/>
  <rect x="20" y="376" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="391" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Échantillonner</text>
  <text x="30" y="404" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">la tâche, de 15 min à 2 h</text>
  <line x1="200" y1="393.0" x2="416.32000000000005" y2="390" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ndbh-arrow)"/>
  <rect x="1000" y="50" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="65" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Constats de la période</text>
  <text x="1010" y="78" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">intervalle chargé, rythme</text>
  <line x1="1000" y1="67.0" x2="860" y2="112" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ndbh-arrow)"/>
  <rect x="1000" y="280" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="295" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Intervalles chargés</text>
  <text x="1010" y="308" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un clic ouvre l'intervalle</text>
  <line x1="1000" y1="297.0" x2="860" y2="300" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ndbh-arrow)"/>
  <rect x="1000" y="430" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="445" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Arrêter</text>
  <text x="1010" y="458" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">s'arrête à l'échantillon suivant</text>
  <line x1="1000" y1="447.0" x2="960" y2="447" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ndbh-arrow)"/>
</svg>

**La base dans le temps** lit 1, 3, 7 ou 14 jours de relevés. Ses constats désignent l'intervalle le plus chargé, un redémarrage de l'instance (l'intervalle concerné est exclu), un tablespace saturé sous 90 jours à son rythme, ainsi que l'événement, la requête et la session bloquante dominants de l'échantillonnage. Le graphique trace pour chaque intervalle les sessions au travail — sur un processeur en bleu, en attente en orange — face aux processeurs (en pointillé). **Les intervalles les plus chargés** liste les dix plus lourds avec leur première attente (ms chacune), leurs lectures physiques et leurs commits par seconde ; un clic sur un intervalle, dans le graphique ou le tableau, ouvre ses attentes et les requêtes qui y ont coûté le plus, chacune ouverte sur son texte, ses plans et ses tables tant que la shared pool les garde. **À quel rythme les tablespaces se remplissent** donne pour chaque tablespace ses Mo par jour et ses **Jours avant d'être plein**. Avec moins de deux relevés sur la période, l'onglet invite à planifier la tâche et propose **Ouvrir le job**.

**Qui travaillait : les sessions actives échantillonnées** résume un échantillonnage : minute par minute, ce que faisaient les sessions actives ; **Les requêtes au travail**, chacune avec le début de son texte, les tables JDE qu'elle cite et le module qui l'a envoyée ; **Qui a envoyé le travail** (programme, module, machine, utilisateur) ; **Les objets attendus** ; **Les sessions qui en ont bloqué d'autres**, une session bloquante elle-même au repos étant signalée comme une transaction restée ouverte. Les échantillonnages conservés figurent sous forme de boutons ; un échantillonnage en cours indique son heure de fin et se relit toutes les 15 secondes.

**Échantillonner maintenant pendant** 15 min, 30 min, 1 h ou 2 h lance aussitôt la tâche d'échantillonnage, comme une exécution de la tâche, avec son historique dans Nomaflow. **Arrêter** met fin à un échantillonnage en cours à son prochain échantillon, en gardant ce qui a été échantillonné. Lancer un échantillonnage demande le droit d'exécuter la tâche ; l'arrêter demande l'entrée de la page en **Lecture et modification** — voir [Accès](#access).

---

## Rapport et classeur \{#report\}

**Rapport (PDF)** se lit comme un audit : *Présentation du rapport* (ce qu'il couvre, comment le lire), une synthèse — la base, ce qui n'a pu être lu, les indicateurs clés, les **Points prioritaires** et les **Points à planifier et informations** —, puis un chapitre par sujet : Instance, Stockage, Activité, Répartition des lectures, Requêtes SQL les plus coûteuses, Sauvegardes et exports, Objets et statistiques, Historique. Chaque chapitre indique son objet, donne ses **Constats**, ses **Indicateurs clés** et ses tableaux : les premières lignes, des colonnes titrées avec leur unité, une ligne qui dit quoi regarder, les lignes désignées par un constat en gras. Le même document figure sur la page **Rapports** (*JD Edwards database audit*), avec en paramètres la langue, le nom du client inscrit sur la couverture et le nombre de jours d'historique lus (14 au plus).

**Classeur (Excel)** reprend les mêmes chapitres avec toutes les lignes : une feuille de synthèse avec un lien vers une feuille par chapitre, des nombres et des dates formatés, les lignes désignées par un constat sur fond orange.

Les deux lisent la base à cet instant, avec ce que les relevés et les échantillonnages des 7 derniers jours ont conservé, dans la langue de la page. L'analyse de la plateforme produit son [rapport et son classeur](./platform-analysis.md#report) de la même façon ; la [synthèse de la plateforme](../synthesis.md#report) s'appuie sur les deux.

---

## Ce que la page conserve \{#kept\}

La page s'ouvre aussitôt sur les lectures que conserve le serveur, section par section — les dernières, faites par la [tâche de lecture de la plateforme](../jobs.md#platform-reading) ou par la dernière actualisation, quel qu'en soit l'auteur — et l'en-tête indique l'heure de la plus ancienne — *Mis à jour à 14:02*, avec le jour quand la lecture date d'avant aujourd'hui : un chiffre ancien n'est jamais pris pour l'état présent. Le bouton d'actualisation (**↻**) relit toutes les sections en direct, quelle que soit la durée, et remplace les lectures conservées pour tous les utilisateurs ; l'en-tête affiche *Lecture…* jusqu'à ce que toutes les sections aient répondu. Tant qu'aucune lecture n'est conservée, la première ouverture lit en direct.

Une lecture se poursuit quand on quitte la page : une page ouverte, ou rouverte, pendant qu'elle s'exécute indique qu'elle lit, puis affiche la nouvelle réponse dès qu'elle arrive — de même que toute autre page qui affiche la même lecture. Une actualisation demandée pendant qu'une lecture est en cours attend celle-ci puis relance la demande, si bien que la réponse conservée est toujours la plus récente ; une lecture en échec est signalée, et ce qui était affiché reste en place.

Les pages de la supervision partagent leurs lectures : une fois la [synthèse de la plateforme](../synthesis.md) lue, cette page ne lit plus que les sections que la synthèse n'affiche pas, et ce qu'une page relit est à jour dans les autres.

---

## Selon la base \{#databases\}

La base lue est celle vers laquelle pointe le pool JD Edwards ; son type détermine la lecture. Les onglets et les règles restent les mêmes ; les sections et les colonnes prennent les termes de la base, dans les deux langues, sur la page comme dans le [rapport de la plateforme](../synthesis.md#report). Une section dont la base n'a pas l'équivalent l'indique (*SQL Server n'a rien de ce genre.*) ; une section en échec affiche le message de la base elle-même, et les autres sont lues malgré tout.

Le pool doit être du type de la base, et Liberty Next doit disposer du pilote de cette base — voir l'[étape Base de données](../../framework/connectors.md#pool-stages) du pool.

### Oracle \{#oracle\}

Les sections décrites plus haut, lues dans les vues `v$` et `dba_` — notamment `v$segment_statistics`, `v$sql_plan`, `v$sgainfo`, `v$session`, `dba_scheduler_windows` et les vues `dba_autotask_*` et `dba_optstat_*`. Le compte doit pouvoir les lire ; un tableau qu'il ne peut pas lire affiche *non lu (pas de droit)*.

**Tables d'interface et de journalisation**, **Sauvegardes et exports**, **Répartition des lectures**, la répartition du temps et l'onglet **Dans le temps** ne sont lus que sur Oracle : sur une autre base, ces sections indiquent qu'elle n'a rien de ce genre.

### SQL Server \{#sql-server\}

Un JD Edwards sur SQL Server occupe plusieurs bases — les données métier et les tables de contrôle dans l'une, les tables système, la carte des serveurs, l'Object Librarian et le dictionnaire de données dans une autre, les objets centraux de chaque code chemin dans la leur. Un propriétaire est donc une base **et** un schéma : les schémas du pool désignent une table d'une autre base que celle du pool sous la forme `BASE.SCHÉMA` (`JDE_PRODUCTION.PRODDTA`) ; un nom seul est un schéma de la base du pool.

| Section | Contenu |
|---|---|
| **L'instance** | Version, édition, collation, les paramètres qui comptent (`max server memory (MB)`…), et les bases JD Edwards avec leur mode de **Récupération**, leur **Compatibilité**, **Read committed snapshot**, les statistiques automatiques, **Auto shrink**, **Auto close** et la **Vérification des pages**. |
| **Taille** | Par **Base.schéma**. |
| **Fichiers de données** | À la place des tablespaces : le remplissage de chaque fichier par rapport à ce qu'il peut atteindre — sa propre limite, ou la place restante sur son volume. |
| **Les plus grosses tables** | Avec la date de leurs **Statistiques**. |
| **Journaux de transactions** | Un par base : **Récupération**, taille, **Utilisé %**, ce qu'il **Attend**, **Dernière sauvegarde du journal**, **Fichiers virtuels**. |
| **Activité** | Le cache, les **Lots compilés** à la place des analyses complètes, la durée de vie d'une page, les attentes. |
| **Les instructions les plus coûteuses** | Celles encore présentes dans le cache des plans. |
| **Objets et statistiques** | **Index désactivés**, statistiques **Jamais calculées** ou **Périmées** — SQL Server n'a pas d'objet invalide. |

Ses règles propres signalent un `max server memory` non fixé, une base JD Edwards en auto shrink, en auto close, sans mise à jour automatique des statistiques ou avec une vérification des pages autre que `CHECKSUM`, un journal de transactions plein à 80 %, un journal en récupération complète jamais sauvegardé ou pas depuis plus de 24 heures, une base en récupération SIMPLE, et un journal découpé en plus de 1 000 fichiers virtuels.

Le compte doit détenir `VIEW SERVER STATE` et être utilisateur des bases JD Edwards.

### Db2 pour Linux, UNIX et Windows \{#db2\}

Les mêmes sections, lues dans les fonctions de surveillance et le catalogue : les tablespaces, le **Journal de transactions** et les fichiers journaux archivés par heure, les pools de mémoire tampon et le cache de packages (**Hors du cache de packages** à la place des analyses complètes, **Débordements de tri** pour les tris sur disque), le temps attendu par cause, les attentes de verrou, les **Index à reconstruire**, les tables **Utilisées, jamais analysées**. Ses règles propres signalent la journalisation circulaire, les statistiques automatiques désactivées, la mémoire auto-réglée désactivée, un journal presque plein, et les interblocages ou dépassements de délai de verrou depuis l'activation de la base.

Le compte doit pouvoir exécuter les fonctions de surveillance (`SQLADM` ou `DBADM`) et lire le catalogue.

### Db2 for i (IBM i) \{#db2-for-i\}

Sur un IBM i, la base est le système : il n'y a ni instance, ni tablespace, ni journal redo, ni cache à dimensionner. Les sections gardent leur place et présentent ce que le système a à la place :

| Section | Contenu |
|---|---|
| **Le système** | Sa version et ses niveaux de PTF, les processeurs, la mémoire, le dernier IPL, les valeurs système qui comptent. |
| **Bibliothèques** | La taille par bibliothèque — les schémas du pool les désignent. |
| **Pools de disques (ASP)** | Le taux de remplissage de chaque pool de disques. |
| **Les plus gros fichiers** | Avec leurs **Lignes supprimées** et leur date de **Dernière utilisation**. |
| **Journaux** | Leurs **Récepteurs**, qui les gère, s'ils suppriment leurs récepteurs, les fichiers journalisés, et les récepteurs attachés par heure. |
| **Activité** | **Processeur utilisé**, **Travaux actifs**, **Travaux dans le système**, stockage temporaire ; les **Pools de mémoire** et leurs défauts de page à la place des attentes. |
| **Ce que les travaux exécutent maintenant** | Les instructions que les travaux actifs exécutent à cet instant. Le cache des plans ne se lit que par une procédure qui écrit un fichier, ce que cette lecture ne fait jamais. |
| **Travaux** | Les travaux actifs, par nom, adresse du client et utilisateur. |
| **Index et lignes supprimées** | **Index non valides**, fichiers **À réorganiser**, **Index conseillés par le système**. |

Ses règles propres signalent un journal qui n'est pas actif, un journal qui garde ses récepteurs en ligne, des fichiers chargés de lignes supprimées, et les index conseillés par le système. Les chiffres comptent depuis le dernier IPL.

Le compte doit pouvoir lire les services de `QSYS2` ; l'instruction exécutée par un travail et les verrous d'un autre travail demandent davantage (`*JOBCTL`, ou l'usage de fonction `QIBM_DB_SQLADM`).
---

## Accès \{#access\}

La page s'affiche pour les rôles qui détiennent son entrée de menu, qui donne les fonctions avec lesquelles elle lit — **Compter**, le détail d'une requête, l'onglet **Dans le temps** et le classeur compris. Arrêter un échantillonnage demande l'entrée en **Lecture et modification** ; en lancer un demande le droit d'exécuter la tâche *Échantillonnage des sessions actives de la base* (voir [Tâches](../jobs.md#access)). Le PDF demande le droit d'exécuter les rapports de l'application. Les rôles prédéfinis **Exploitant de la plateforme** et **Administrateur** détiennent l'ensemble ; le **Lecteur** lit la page et ses rapports sans lancer ni arrêter d'échantillonnage (voir [Rôles prédéfinis](../overview.md#roles)).

Elle lit la base par la connexion à la base de JD Edwards ; les droits nécessaires au compte sont indiqués pour chaque base sous [Selon la base](#databases).

---

## Conseils & bonnes pratiques \{#tips\}

- Lire d'abord l'onglet **Vue d'ensemble** : les lignes orange sont les points qu'un auditeur relèverait.
- Sur Oracle, vérifier `control_management_pack_access` sur chaque base de la plateforme : `NONE` met les fonctions des packs hors de portée.
- Sur SQL Server, inscrire dans les schémas du pool le `BASE.SCHÉMA` de chaque bibliothèque qui n'est pas dans la base du pool : les plus grosses tables, les index désactivés et les statistiques ne sont lus que pour les bases que le pool désigne.
- Les chiffres d'activité comptent depuis le démarrage de la base (depuis le dernier IPL sur un IBM i) : comparer deux lectures à quelques jours d'intervalle plutôt qu'une lecture juste après un redémarrage.
- Sur Oracle, planifier la tâche *Relevé de la base de données* et lancer un échantillonnage à l'heure chargée pendant une semaine avant un audit : l'onglet **Dans le temps** et le rapport indiquent alors quand la charge survient, et pas seulement son cumul depuis le démarrage.
- Avant de planifier une purge, utiliser **Compter** sur une table d'interface : les lignes déjà traitées et la date la plus ancienne indiquent ce que la purge libérerait.
- Transmettre le **Rapport (PDF)** au DBA et garder le **Classeur (Excel)** comme support de travail : le PDF montre les premières lignes, le classeur toutes.

---

## Voir aussi

- [Performance](./performance.md) — les sessions bloquées, les requêtes lentes et les attentes de la base, à côté de celles des serveurs.
- [Analyse de la plateforme](./platform-analysis.md) — les serveurs.
- [Synthèse de la plateforme](../synthesis.md) — les causes de lenteur tirées de cet audit et de l'analyse de la plateforme, avec un plan d'actions.
- [Tâches](../jobs.md#db-snapshot) — le relevé de la base et l'échantillonnage des sessions actives.
