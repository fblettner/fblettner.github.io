---
title: Dépannage
description: "Corriger les exécutions Nomaflow : une exécution en échec, une étape qui fait autre chose que prévu, une exécution bloquée, une annulation qui n'arrête pas une étape Python, une planification qui ne se déclenche pas, une tâche absente de la liste, un journal vide."
keywords: [Nomaflow, dépannage, exécution en échec, délai, annulation, planification, MISSED, journal, Liberty Next]
---

# Dépannage

Partir du détail de l'exécution : la colonne **Erreur** de l'étape en échec, puis le **Journal**. Relancer avec **Exécuter avec des paramètres** en `DEBUG` pour voir le SQL de chaque requête.

---

## Une exécution est en FAILED \{#failed\}

| Erreur dans la ligne de l'étape | Cause habituelle |
|---|---|
| *step timed out after N s* | L'étape a dépassé son `timeout_seconds` (3 600 par défaut). L'augmenter dans `jobs.toml`, ou découper le traitement. |
| *→ 404*, *→ 500* (étape http) | L'URL appelée a répondu avec ce code. |
| Une erreur de base de données | Identifiants faux, table absente, contrainte. Tester le pool dans **Liberty Next → Administrer → Pools** et la requête dans la page du connecteur. |
| *cannot import module …* / *has no attribute …* (étape python) | Le plugin n'est pas là où l'indique `callable`, ou le serveur n'a pas été redémarré après une modification — voir [Déployer et déboguer](../../framework/build/plugins/deploy-and-debug.md). |
| *period … is closed* (file_load) | La requête de refus de l'étape a volontairement rejeté le chargement. |
| *control total mismatch …* (file_load) | Le total chargé diffère du total attendu ; rien n'a été écrit. |

Quand l'assistant est actif, **Demander à l'assistant** sur l'exécution, ou sur l'étape en échec, lui transmet la tâche, l'exécution et l'erreur — voir [La page Détail de l'exécution](./history.md#detail).

Après correction, ne relancer que l'étape en échec : **Exécuter avec des paramètres**, décocher les étapes déjà réussies, **Run**.

---

## Une étape a réussi mais n'a pas fait ce qu'il fallait \{#wrong-result\}

Regarder les **Lignes affectées** et le détail de l'étape, puis relancer en `DEBUG` : le journal affiche chaque requête avec ses valeurs. Pour un `file_load`, comparer *read / inserted / rejected* et télécharger les lignes rejetées.

---

## Une exécution reste RUNNING \{#hangs\}

Une étape attend quelque chose de lent — une table verrouillée, une API distante, une longue synchronisation. Chaque étape s'arrête à son `timeout_seconds`, la tâche au sien (4 heures par défaut). **Annuler** sur la ligne de la tâche l'arrête plus tôt.

---

## Annuler n'arrête pas mon étape \{#cancellation-doesnt-stop-my-step\}

Les étapes SQL, HTTP, de chargement de fichier et les fonctions Python `async` s'arrêtent aussitôt. Une fonction Python écrite avec `def` s'exécute dans un thread de travail qui ne peut pas être interrompu : l'exécution affiche **CANCELED**, mais la fonction continue jusqu'à son retour. Écrire les fonctions longues en `async` — voir [Écrire un callable](../../framework/build/plugins/write-a-callable.md).

---

## La planification ne se déclenche pas \{#schedule\}

| Vérification | Correction |
|---|---|
| La ligne de la tâche affiche son horaire barré, ou *Lancée à la main seulement* | Cocher **Active** sur la planification, ou en ajouter une — voir [Planifier une tâche](../jobs/schedules.md#schedule-a-job). |
| Le jour est faux | Le planificateur numérote les jours de la semaine à partir de 0 = lundi. Écrire `mon-fri`, pas `1-5` — voir [Planifications](../jobs/schedules.md#cron). |
| L'aperçu **Prochaines exécutions** n'est pas celui attendu | Corriger le cron ou le fuseau horaire. |
| Le serveur était arrêté à ce moment-là | L'exécution est enregistrée **MISSED** ; la lancer à la main. |
| L'exécution est enregistrée **CANCELED**, *not run (the schedule …)* | La tâche attend l'approbation d'un superutilisateur — voir ci-dessous. |

---

## La tâche ne s'exécute pas : en attente d'approbation \{#awaiting\}

La ligne de la tâche affiche *En attente d'approbation* et **Exécuter** est désactivé : l'une de ses étapes qui atteignent le serveur — une fonction, un fichier ou un dossier du serveur, l'un des pools propres à Liberty — a été modifiée par un utilisateur qui n'est pas superutilisateur. Un lancement à la main reçoit une réponse 409 qui nomme les étapes ; un déclenchement planifié est consigné **CANCELED** avec la raison. Un superutilisateur ouvre la tâche, examine les étapes et clique sur **Approuver** — voir [Créer une tâche](../jobs/create.md#approval).

---

## La tâche n'apparaît pas dans la liste \{#missing\}

`jobs.toml` a été modifié à la main et n'est plus valide : le journal du serveur indique l'erreur. Une clé absente du schéma est refusée — vérifier l'orthographe avec [Étapes](../steps.md) et [Créer une tâche](../jobs/create.md#toml-only). Après correction du fichier, recharger la configuration (**Recharger la config** en haut des pages d'édition de Liberty Next), puis **Recharger** dans la page des Tâches.

---

## Le journal est vide \{#empty-log\}

Le niveau de journal de l'exécution est `WARNING`, ou un plugin Python écrit dans un espace de noms non enregistré — voir [Étapes Python personnalisées](../custom-python.md#logging).

---

## 403 sur la page des Tâches \{#forbidden\}

Les pages Tâches, Planning et Exécutions demandent *Suivre les tâches* (`nomaflow:view`) ; créer ou modifier une tâche demande *Créer et modifier les tâches* (`nomaflow:edit`) ; les politiques de rétention et de planifications manquées restent aux superutilisateurs. **Exécuter avec des paramètres** reçoit une réponse 403 pour qui ne détient que `job:<id>` dès qu'il change la façon dont la tâche s'exécute — les arguments d'une étape, les étapes exécutées, le niveau de journal : seuls les paramètres que la tâche déclare pour l'utilisateur, et ses fichiers, lui reviennent. Voir [Administration](../administration.md#permissions).
