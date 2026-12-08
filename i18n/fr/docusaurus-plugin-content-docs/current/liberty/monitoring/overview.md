---
title: Surveillance — vue d'ensemble
description: "Surveiller un serveur Liberty Next en fonctionnement : la page Surveillance pour les superutilisateurs et les développeurs (sessions, verrous d'enregistrement, pools de base, runtime, journal en direct), les points de santé pour les sondes, et les commandes status et doctor."
keywords: [Liberty Next, surveillance, tableau de bord technique, utilisateurs connectés, verrous d'enregistrement, pools, journal, health, ready, info]
---

# Surveillance — vue d'ensemble

| Outil | Affiche | Pour |
|---|---|---|
| **La page Surveillance** | Ce qui se passe maintenant : utilisateurs connectés, verrous d'enregistrement, pools de base, runtime, journal en direct. | Les superutilisateurs et les développeurs (en lecture), depuis **Liberty Next → Exploiter → Surveillance**. Voir [La page Surveillance](./dashboard.md). |
| **Journal du serveur**, **Usage de l'IA** et **Rétention** | Toutes les lignes écrites par le serveur, avec recherche ; qui utilise l'assistant IA, avec ses jetons et ses appels d'outils ; ce que le serveur conserve et la place occupée. | Les trois autres vues de la page Surveillance : l'usage de l'IA pour les superutilisateurs ; le journal du serveur et la rétention aussi pour les développeurs, en lecture (export, niveau, purge : superutilisateur). Voir [Journal du serveur](./server-log.md), [Usage de l'IA](./ai-usage.md) et [Rétention](./retention.md). |
| **Bases de données** | Taille, croissance, vacuum et connexions des bases PostgreSQL des pools ; sauvegarde ou suppression de chacune. | Les superutilisateurs ; les développeurs en lisent la liste et les chiffres. Depuis **Liberty Next → Exploiter → Bases de données**. Voir [Bases de données](./databases.md). |
| **Points de santé** | `/health` (le processus fonctionne), `/ready` (la base du framework répond), `/info` (version et compteurs). | Répartiteurs de charge, contrôles de santé des conteneurs, sondes externes. Voir [Points de santé](./health-endpoints.md). |
| **`./liberty status` / `doctor`** | Versions, santé, migrations en attente, problèmes de configuration. | Les administrateurs sur le serveur. Voir [Exploitation](../installation/operations.md). |

---

## Que regarder \{#when\}

| Situation | Premier contrôle |
|---|---|
| Les utilisateurs trouvent l'application lente | **Database pools** : toutes les connexions *In use*, ou *Overflow* supérieur à 0. |
| Une erreur sur un écran | Le [journal du serveur](./server-log.md), en cherchant l'identifiant de requête donné par le message de l'utilisateur. |
| Le disque se remplit | La [rétention](./retention.md) : la taille de chaque stockage, puis **Aperçu** et **Purger**. |
| La base grossit ou ralentit | [Bases de données](./databases.md#findings) : autovacuum en retard, transaction restée ouverte. |
| Un enregistrement ne peut pas être sauvegardé | **Record locks** : quelqu'un d'autre l'a peut-être ouvert. |
| Le serveur semble bloqué | `/ready`, puis `./liberty status`. |
| Une tâche planifiée ne s'est pas exécutée | L'[historique des exécutions](../nomaflow/runs/history.md) Nomaflow — une exécution **MISSED** l'enregistre. |
| L'assistant IA coûte plus que prévu, ou répond mal | L'[usage de l'IA](./ai-usage.md) : les jetons par utilisateur et par modèle, les outils en échec. |

---

## Ce qu'elle n'affiche pas \{#limits\}

La page Surveillance est une vue en direct tenue en mémoire par le serveur : un redémarrage la vide. Pour l'historique — temps de réponse, charge de la base, ressources des conteneurs — utiliser les outils prévus pour cela (un APM, les statistiques propres à la base, `docker stats`). Le journal du serveur va sur la sortie standard : `log_format = "json"` dans `[app]` facilite sa collecte, et chaque ligne porte l'identifiant de la requête.
