---
title: Tâches
description: "Le dossier Tâches du menu de Nomajde : refusionner la sécurité JD Edwards, rafraîchir le dictionnaire de données des modèles de l'explorateur, vérifier les serveurs JD Edwards, conserver les chiffres de la plateforme, surveiller les instances et les redémarrer sur demande, envoyer par e-mail la synthèse de la plateforme et le rapport hebdomadaire de montée de version, comparer un path code au standard — à la demande, avec un journal en direct ; les tâches AIS qui lancent un état ou exportent une table depuis Nomaflow, et l'exemple qui copie une table JD Edwards dans une base Liberty."
keywords: [Nomajde, tâches, refusionner la sécurité, paquet de changements, rôles, dictionnaire de données, explorateur, rafraîchissement, JD Edwards, Server Manager, contrôle de santé, instances, redémarrage, relevé de la plateforme, capacité, synthèse de la plateforme, rapport hebdomadaire, montée de version, PDF, retour au standard, AIS, état, UBE, export, xlsx]
---

# Tâches

Le dossier **Tâches**, en bas du menu de Nomajde, lance à la demande les tâches de maintenance de JD Edwards sans ouvrir Nomaflow. Chaque entrée ouvre la page de la tâche : ses paramètres, **Lancer**, le journal suivi en direct, les exécutions précédentes avec leur auteur. Voir [Lancer une tâche depuis le menu d'une application](../nomaflow/jobs/run-from-menu.md).

---

## Sur la page Tâches \{#names\}

Dans **Nomaflow → Tâches**, les tâches de Nomajde sont rangées dans l'application *nomajde* par catégorie, chacune sous son nom, avec son identifiant en dessous — voir [La page des Tâches](../nomaflow/jobs/catalog.md).

| Catégorie | Nom | Identifiant |
|---|---|---|
| Travail courant | Refusionner la sécurité (paquet de changements) | `nomajde-remerge-security` |
| Analyses | Montée de version 1 — charger la liste d'objets d'Oracle | `nomajde-upgrade-load-release` |
| Analyses | Montée de version 2 — analyser un path code | `nomajde-upgrade-collect` |
| Analyses | Comparer avec le standard | `nomajde-standard-compare` |
| Rapports | Rapport de synthèse de la plateforme | `nomajde-report-platform` |
| Rapports | Rapport hebdomadaire de montée de version | `nomajde-report-upgrade` |
| Supervision | Contrôler les serveurs JDE | `nomajde-jde-health` |
| Supervision | Relevé de la plateforme | `nomajde-platform-snapshot` |
| Supervision | Lecture de la plateforme (réponses conservées) | `nomajde-platform-reading` |
| Supervision | Relevé de la base de données | `nomajde-db-snapshot` |
| Supervision | Échantillonnage des sessions actives de la base | `nomajde-db-sampling` |
| Supervision | Surveiller les instances | `nomajde-instances-watch` |
| Outils | Refusionner la sécurité (tous les rôles) | `nomajde-remerge-security-all` |
| Outils | Lancer un état JDE | `nomajde-ais-report` |
| Outils | Exporter une table JDE | `nomajde-ais-export` |
| Outils | Lancer les tests | `nomajde-jde-tests` |
| Outils | Copier une table JDE | `nomajde-copy-table` |
| Installation et maintenance | Rafraîchir le dictionnaire de données | `nomajde-dictionary-refresh` |
| Démonstration | Plans de bascule d'exemple | `nomajde-cutover-samples` |

Les tâches planifiées sont livrées avec une planification chacune, au nom de la tâche et désactivée : l'activer dans **Nomaflow → Tâches** une fois les prérequis de la tâche en place — voir [Planifications](../nomaflow/jobs/schedules.md).

## Plusieurs JD Edwards \{#environments\}

Avec plusieurs JD Edwards derrière le connecteur, une tâche travaille sur un seul environnement : l'**Environnement** de la tâche, à défaut celui choisi sur la page d'où elle a été lancée — une exécution planifiée sans l'un ni l'autre lit la base principale. Ce qu'elle conserve l'est pour cet environnement : contrôles de santé, chiffres de la plateforme, instances redémarrées, taille des serveurs, analyse de montée de version, comparaison avec le standard (voir [Ce que Nomajde conserve par environnement](./overview.md#environment-kept)). Pour suivre deux JD Edwards, donner à la tâche une planification par environnement plutôt que d'en faire une copie.

*Lecture de la plateforme (réponses conservées)* n'en a pas besoin : une seule exécution conserve une lecture pour chaque base du connecteur JD Edwards — un environnement illisible est signalé dans l'exécution, et les autres sont conservés.

---

## Refusionner la sécurité (paquet de changements) \{#remerge\}

Refusionne la sécurité JD Edwards — Security Workbench, sécurité UDO, filtrage des menus — des rôles parents touchés par le paquet de changements actif, une fois par parent. À lancer après l'application d'un paquet qui modifie des rôles ou des relations de rôles. Détails : [`nomajde-remerge-security`](../nomaflow/bundled-jobs.md#nomajde-remerge-security).

## Refusionner la sécurité (tous les rôles) \{#remerge-all\}

Refusionne la sécurité de tous les rôles parents actifs, indépendamment du paquet de changements — après un import en masse, ou pour rattraper une refusion oubliée. Sur une instance volumineuse, l'opération prend plusieurs minutes. Détails : [`nomajde-remerge-security-all`](../nomaflow/bundled-jobs.md#nomajde-remerge-security-all).

## Rafraîchir le dictionnaire de données \{#dictionary\}

Crée les entrées de dictionnaire qui manquent aux modèles de l'[explorateur de données](./data-explorer.md), à partir du dictionnaire de données JD Edwards (F9200 / F9202 / F9210 : description, type, décimales, liste UDC), une analyse par table. Les libellés apparaissent aussitôt, sans redémarrage.

| Paramètre | Rôle |
|---|---|
| **Modèle Explorateur (vide = tous les modèles)** | L'un des modèles de Nomajde, ou vide pour tous. |

Le journal liste, par modèle, les tables analysées et les entrées créées.

## Contrôler les serveurs JDE \{#jde-health\}

Lance immédiatement le contrôle de santé des serveurs JD Edwards au travers de Server Manager, sans attendre la planification toutes les cinq minutes, et enregistre le résultat affiché dans [Supervision → Contrôle de santé JDE](./monitoring/jde-servers.md). L'exécution échoue dès qu'une instance n'a pas réussi ses contrôles. Détails : [`nomajde-jde-health`](../nomaflow/bundled-jobs.md#nomajde-jde-health).

## Relevé de la plateforme \{#platform-snapshot\}

Conserve les chiffres du moment de la plateforme, pour en suivre l'évolution dans l'onglet **Capacité** de la [synthèse de la plateforme](./synthesis.md) : utilisateurs connectés, sessions, instances démarrées, temps de réponse et dépassements de délai des fonctions métier, requêtes en attente, processeur (celui du serveur le plus chargé, et celui de chaque serveur sous son nom) et mémoire utilisés par les serveurs d'entreprise et leurs kernels, heap Java des instances web et AIS (utilisé et maximum), cache, sessions, sessions bloquées, charge et taille de la base, traitements batch du jour — en erreur et en attente compris. Une ligne par chiffre dans la base de Nomajde, conservée **400 jours**.

Toutes les heures à la livraison, **désactivée** tant qu'elle n'est pas activée. Une source qui ne répond pas laisse ses chiffres hors du relevé et est nommée dans l'exécution ; l'exécution n'échoue que si rien n'a pu être lu. Lecture seule sur JD Edwards.

## Lecture de la plateforme (`nomajde-platform-reading`) \{#platform-reading\}

Lit la plateforme à l'avance — l'architecture (en anglais et en français), les serveurs, la performance, les principales sections de l'audit de la base (instance, volumétrie, tablespaces, activité, sessions, fichiers redo, objets), la capacité et son historique, la taille des serveurs et les améliorations proposées — et conserve les réponses. La [synthèse de la plateforme](./synthesis.md) et ses pages s'ouvrent alors aussitôt sur cette lecture, avec son heure ; leur bouton d'actualisation lit toujours en direct et la remplace pour tous les utilisateurs.

Chaque jour à 06:00 à la livraison, **désactivée** tant que sa planification n'est pas activée. Une partie en échec n'arrête pas les autres. Avec plusieurs JD Edwards, une seule exécution conserve une lecture pour chaque base du connecteur JD Edwards. Lecture seule sur JD Edwards. Elle figure dans le dossier Tâches du menu de Nomajde sous le nom **Lecture de la plateforme (réponses conservées)**, accessible au rôle prédéfini **Exploitant de la plateforme** ; sa planification s'active depuis **Nomaflow → Tâches**. Détails : [`nomajde-platform-reading`](../nomaflow/bundled-jobs.md#nomajde-platform-reading).

## Relevé de la base de données \{#db-snapshot\}

Conserve les compteurs du moment de la base de JD Edwards — la répartition de son temps, chaque attente non inactive, ses lectures et ses commits, ses processeurs, la place de chaque tablespace, les requêtes au travail, et les lectures physiques de chaque table JD Edwards (ses index et LOB comptés avec elle, avec une empreinte de son stockage qui détecte un compteur reparti à zéro). L'onglet **Dans le temps** de l'[Audit de la base de données](./monitoring/database-audit.md#over-time) distingue alors un quart d'heure chargé de la nuit et indique à quel rythme se remplit chaque tablespace ; la [synthèse de la plateforme](./synthesis.md#reads) indique la répartition des lectures. Oracle seulement, à partir des vues propres de la base : aucun pack Diagnostics. Conservé **35 jours** dans la base de Nomajde.

Toutes les 15 minutes à la livraison, **désactivée** tant que sa planification n'est pas activée. Lecture seule sur JD Edwards. Elle figure dans le dossier Tâches du menu de Nomajde sous le nom **Relevé de la base de données**.

## Échantillonnage des sessions actives de la base \{#db-sampling\}

Observe les sessions actives de la base de JD Edwards toutes les quelques secondes pendant un temps donné — l'heure chargée — : qui (programme, module, machine, utilisateur), sur un processeur ou en attente de quoi, quelle requête, bloquée par quelle session, sur quel objet. C'est ce que fait l'Active Session History d'Oracle, en lisant directement les sessions : aucun pack Diagnostics. Un échantillonnage est résumé dans l'onglet [Dans le temps](./monitoring/database-audit.md#over-time) de l'Audit de la base de données, d'où il peut aussi être lancé pour 15 minutes à 2 heures, et arrêté — il s'arrête alors à son prochain échantillon, en gardant ce qui a été échantillonné. Conservé **30 jours** dans la base de Nomajde.

| Paramètre | Défaut | Rôle |
|---|---|---|
| **Pendant combien de temps (minutes)** | `60` | 15, 30, 60, 120 ou 240. |
| **Un échantillon toutes les (secondes)** | `5` | 5, 10 ou 30. |

En semaine à 09:30 à la livraison (*Weekdays at the busy hour*), **désactivée** tant que sa planification n'est pas activée : la caler sur l'heure chargée de la plateforme. Oracle seulement ; lecture seule sur JD Edwards. Elle figure dans le dossier Tâches du menu de Nomajde sous le nom **Échantillonnage des sessions actives de la base**.

## Surveiller les instances \{#instances-watch\}

Surveille les instances JD Edwards au travers de Server Manager — chaque serveur d'entreprise, serveur HTML et serveur AIS — toutes les **15 minutes** à la livraison, **désactivée** tant qu'elle n'est pas activée. Tout passe par l'API REST de Server Manager : rien n'est installé sur les serveurs JD Edwards.

### Ce qui est vérifié \{#instances-watch-checks\}

Pour chaque instance : son état et, pour une instance démarrée, les contrôles de santé de la console elle-même (le port, la connexion, une application, un état…). Une instance est **saine**, **en échec** (un contrôle a échoué, avec le message de la console), **arrêtée**, ou **non contrôlée** (sa santé n'a pas pu être lue). Ce qui ne va pas est conservé 90 jours dans la base de Nomajde, et **l'exécution échoue** s'il reste un problème à la fin — le message nomme chaque instance et la raison —, si bien que l'alerte de la tâche part.

Le contrôle d'un serveur d'entreprise par la console lance un état à chaque fois : garder une planification raisonnable.

### Redémarrer et démarrer : deux questions \{#instances-watch-cure\}

La tâche peut aussi corriger. Deux questions au lancement, toutes deux à **no** à la livraison :

| Question | Avec **yes** |
|---|---|
| **Redémarrer une instance dont les contrôles de santé échouent** | Une instance en échec est arrêtée, Server Manager est interrogé jusqu'à ce qu'il la dise arrêtée, puis elle est démarrée et interrogée jusqu'à ce qu'elle fonctionne. Une instance qui ne s'arrête pas n'est pas redémarrée. |
| **Démarrer une instance trouvée arrêtée** | Une instance arrêtée est démarrée — laisser **no** quand des instances sont arrêtées volontairement. |

Chaque attente dure au plus cinq minutes. Le même redémarrage est l'action de ligne **Redémarrer cette instance** de l'écran *Instances JDE* — voir [Server Manager](./monitoring/server-manager.md).

### Garde-fous \{#instances-watch-guards\}

Un redémarrage n'est jamais répété en boucle :

- **une instance au plus par exécution**, les serveurs d'entreprise d'abord ; les autres attendent l'exécution suivante, et l'exécution l'indique ;
- une instance redémarrée ou démarrée — ou dont le redémarrage a échoué — **il y a moins d'une heure** n'est pas redémarrée une seconde fois : le redémarrage ne l'a pas réparée, l'exécution échoue et indique qu'une intervention humaine est nécessaire.

### Contrôles de santé pris en compte \{#instances-watch-checks-that-count\}

**Contrôles de santé pris en compte (vide : tous — ex. Login, Port Test, BSFN)** nomme les contrôles à suivre, séparés par des virgules. Écarter un contrôle qui échoue pour une raison qu'un redémarrage ne corrige pas — un certificat, un serveur d'états non installé : sans cela, il marquerait l'instance en échec à chaque exécution.

---

## Documents par e-mail \{#reports\}

Deux tâches produisent un document PDF — en français ou en anglais — et l'envoient par e-mail en pièce jointe. Toutes deux sont **désactivées** à la livraison : les activer une fois les paramètres d'envoi des e-mails en place, ou les lancer à la main. Les mêmes documents s'obtiennent depuis un bouton de leur page et depuis la page **Rapports**.

### Rapport de synthèse de la plateforme \{#report-platform\}

La synthèse de la plateforme sous forme de document : ce qui ralentit la plateforme et ce qu'il faut faire — les causes établies par des règles écrites, la plus lourde d'abord, et le plan d'actions avec ses responsables — puis l'architecture sur une page à l'italienne avec la taille de chaque serveur, la capacité, ce qui peut être amélioré et, sur demande, la cible sur Oracle Cloud Infrastructure avec son estimation (voir [Cible OCI](./monitoring/oci-target.md)) ; enfin, ce que la lecture n'a pu voir. Une source qui n'a pas répondu est indiquée dans le document. Mensuel à la livraison (le 1er à 07:00), envoyé avec le fichier en pièce jointe aux utilisateurs du rôle **Exploitant de la plateforme**. Le même document est **Obtenir le rapport (PDF)** sur la page [Synthèse de la plateforme](./synthesis.md#report).

| Paramètre | Défaut | Rôle |
|---|---|---|
| **Langue** | `fr` | `fr` ou `en`. |
| **Nom du client sur la couverture** | vide | Inscrit sur la couverture. |
| **Avec l'estimation OCI** | `no` | `yes` ajoute la cible OCI et son estimation. |

### Rapport hebdomadaire de montée de version \{#report-upgrade\}

Pas la liste des objets : **ce qui a bougé dans la semaine, et la suite** — voir [Rapport hebdomadaire](./upgrade/analysis.md#weekly-report). La tâche conserve d'abord les chiffres de la semaine, pour que chaque rapport dise ce qui a bougé depuis le précédent, puis produit le document et l'envoie aux utilisateurs du rôle **Développeur**. Chaque lundi à 07:00 à la livraison. Le même document est **Rapport hebdomadaire (PDF)** sur [Préparer la montée de version](./upgrade/analysis.md).

| Paramètre | Défaut | Rôle |
|---|---|---|
| **Langue** | `fr` | `fr` ou `en`. |
| **Path code (vide : celui analysé en dernier)** | vide | L'analyse de montée de version lue par le rapport. |
| **Nom du client sur la couverture** | vide | Inscrit sur la couverture. |

---

## Montée de version et tests \{#upgrade-tests\}

Les deux tâches de l'analyse de montée de version se lancent depuis la page **Préparer la montée de version**, avec **Charger la liste d'Oracle** et **Lancer l'analyse** — voir [Préparer la montée de version](./upgrade/analysis.md#steps). L'analyse trouve d'elle-même où se trouvent les objets centraux du path code — JD Edwards l'indique — et, quand Nomasx-1 collecte plusieurs JD Edwards, celui qu'il collecte dans la même base ; les deux paramètres correspondants restent disponibles pour une installation où ces réponses seraient fausses. **Tests → Lancer les tests** se trouve dans le dossier Tests du menu — voir [Tests de non-régression](./tests.md#job).

## Comparer avec le standard \{#standard-compare\}

Compare chaque objet standard qu'un path code tient pour modifié, et chaque copie d'un objet standard, à l'objet d'Oracle d'un autre path code — `PS920`, les objets d'Oracle tels que livrés, ou un autre —, enregistrement par enregistrement, et conserve le verdict de chacun : ceux qui sont identiques et peuvent revenir au standard, ceux qui diffèrent et dans quelle mesure. Le résultat se lit sur [Retour au standard](reviews/back-to-standard.md), dont le bouton **Comparer à nouveau** ouvre cette tâche avec ses valeurs déjà renseignées.

| Paramètre | Défaut | Rôle |
|---|---|---|
| **Path code à examiner** | `PD920` | Le path code dont les objets modifiés et les copies sont comparés. |
| **Path code de comparaison (PS920 : les objets d'Oracle tels que livrés — ou un autre)** | `PS920` | La référence. |
| **Connecteur de ce path code, s'il n'est pas installé dans la base examinée** | vide | Un connecteur SQL de l'installation, quand le path code de référence se trouve dans une autre base — voir [Un pristine dans une autre base](reviews/back-to-standard.md#pristine-elsewhere). Vide : la base examinée. |

Pas de planification : la lancer au besoin, avant une montée de version par exemple. Lecture seule sur JD Edwards ; comparer à nouveau un path code remplace ce qui était conservé pour lui dans cet environnement.

---

## Tâches AIS de JD Edwards \{#ais\}

Deux tâches accèdent à JD Edwards au travers de son serveur AIS (connecteur `ais_connection`). Absentes du menu de Nomajde, elles se lancent depuis **Nomaflow → Tâches** avec **Exécuter avec des paramètres**, ou se copient dans une tâche dédiée avec des paramètres fixes et une planification.

| Tâche | Rôle | Paramètres demandés au lancement |
|---|---|---|
| [`nomajde-ais-report`](../nomaflow/bundled-jobs.md#nomajde-ais-report) | Lance un état JD Edwards (UBE) et attend sa fin ; l'exécution échoue si l'état se termine en erreur ou reste en cours au-delà du délai. | **État**, **Version** (`XJDE0001` par défaut), **File d'attente**, **Options de traitement (JSON)**. |
| [`nomajde-ais-export`](../nomaflow/bundled-jobs.md#nomajde-ais-export) | Exporte une table ou une vue métier dans un fichier xlsx de l'exécution, avec les titres de colonnes d'AIS en en-tête ; le fichier est envoyé à la personne qui a lancé l'exécution et reste téléchargeable depuis le détail de l'exécution. | **Table** ou **Vue métier**, **Colonnes**, **Conditions (JSON)**, **Lignes max** (`5000` par défaut). |

Les mêmes appels AIS — et quelques autres : comptage de lignes, appel d'une fonction métier, exécution d'une orchestration, démarrage ou arrêt du planificateur — sont disponibles comme étapes Python d'une tâche et comme actions d'écran : voir [les étapes AIS](../nomaflow/bundled-jobs.md#ais-steps). Deux d'entre elles gardent plusieurs formulaires ouverts dans une seule session JD Edwards — un enchaînement de formulaires, une ligne d'une grille : voir [Plusieurs formulaires dans une session](./ais/services.md#flow).

---

## Copier une table JDE \{#copy-table\}

*Copier une table JDE* (`nomajde-copy-table`, dans **Outils**) est un exemple, absent du menu de Nomajde : la tâche copie une table JD Edwards dans une base Liberty, pour une table dont un rapport ou un écran a besoin côté Liberty — une table spécifique `F55…`, par exemple. Les pages et les écrans de Nomajde lisent JD Edwards en direct et n'ont besoin d'aucune copie.

Pour s'en servir, la **Cloner** dans **Nomaflow → Tâches**, puis, dans l'étape `copy` du clone :

- indiquer la table **source**, avec son schéma tel que le pool JD Edwards le nomme — `#SCHEMA.DTA#` pour les données métier, `#SCHEMA.CTL#` pour les tables de contrôle… ;
- indiquer le connecteur, le schéma et la table **cible**.

Chaque exécution remplace la cible par une copie complète ; une exécution en échec laisse la copie précédente en place. La source est lue dans l'environnement de la tâche — son **Environnement**, à défaut celui choisi sur la page d'où elle a été lancée —, si bien que `#SCHEMA.DTA#` désigne la bibliothèque propre à cet environnement. Livrée sans planification. Détails : [`nomajde-copy-table`](../nomaflow/bundled-jobs.md#nomajde-copy-table).

---

## Qui peut les lancer \{#access\}

Une entrée s'affiche pour qui peut lancer la tâche : un rôle qui place l'entrée — ou son dossier — en **Lecture et modification**, ou qui détient la permission `job:<id>` (type de règle **Tâche** dans son onglet [**Autres accès**](../framework/build/secure/roles-and-permissions.md#other)). La seule **Lecture** ne l'affiche jamais : lire ne lance rien. Chaque personne autorisée voit toutes les exécutions de la tâche, pas seulement les siennes. À la livraison, le rôle **Exploitant de la plateforme** lance *Relevé de la plateforme*, *Lecture de la plateforme*, *Relevé de la base de données*, *Échantillonnage des sessions actives de la base* — et peut arrêter un échantillonnage depuis l'Audit de la base de données — ainsi que *Rapport de synthèse de la plateforme* ; le **Lecteur** ne lance que les deux rapports ; *Surveiller les instances*, qui peut redémarrer ou démarrer une instance, revient à l'**Administrateur** ; le rôle **Développeur** lance *Rapport hebdomadaire de montée de version* et *Comparer avec le standard* ; l'**Administrateur** les lance toutes — voir [Rôles prédéfinis](./overview.md#roles).
