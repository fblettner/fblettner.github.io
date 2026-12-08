---
title: Référence de l'API REST
description: "La carte de l'API REST de Liberty Next par domaine — santé, connexion, connecteurs et données, écrans, tableaux de bord, menus, rapports, notifications, vues enregistrées, tâches Nomaflow, packages de modifications, accès et configuration — avec la règle d'accès de chaque famille. Les formes exactes des requêtes et réponses sont dans les pages OpenAPI intégrées."
keywords: [Liberty Next, API REST, OpenAPI, endpoints, auth, jeton d'API, token:api, sql, écrans, tableaux de bord, tâches, changesets, accès, configuration, bases de données, interfaces, environnements, applications, fichiers de plugin, structure de table, Socket.IO]
---

# Référence de l'API REST

Cette page présente les points d'accès par domaine. Les formes exactes des requêtes et des réponses se trouvent dans les pages OpenAPI du serveur : **`/docs`** (Swagger UI), **`/redoc`** et **`/openapi.json`** — ce dernier sert à générer des clients typés. Les deux premières s'ouvrent depuis le menu Liberty, dans un nouvel onglet : **Liberty Next → Documenter → Référence de l'API (à essayer)** et **Référence de l'API (à lire)**.

---

## Conventions \{#conventions\}

- **Authentification** — `Authorization: Bearer <jeton d'accès>` à chaque appel, sauf `/health`, `/ready`, `/info`, `/api/theme`, `/api/locales`, `POST /auth/login`, `POST /auth/refresh` et le couple OIDC. Un autre système qui appelle les routes `/api/…` envoie à la place un jeton d'API personnel — voir [Un jeton pour un autre système](../framework/build/secure/sign-in.md#api-token).
- **Règles d'accès** — les points d'accès aux données vérifient la permission de ce qu'ils exécutent (`sql:<connecteur>:<requête>`, `api:<connecteur>:<endpoint>`), et les lectures et écritures SQL appliquent le [périmètre de données](../framework/build/secure/roles-and-permissions.md#data-scope) de l'appelant. Tout ce qui se trouve sous **`/admin/`** est réservé aux superutilisateurs, sauf les routes qui servent à construire les applications, qu'un développeur (`liberty:develop`) peut aussi utiliser — la référence développeur indique `liberty:develop` sur chacune d'elles —, et celles ouvertes à une permission propre (les tests, les tâches). Un appelant ne fournit jamais ce que le serveur remet à la fonction d'une application (`connectors`, `ctx`, `settings`, `uploads`…) : un tel paramètre est refusé en `400`.
- **Langue** — `X-Liberty-Lang: fr` (sinon `Accept-Language`) choisit la langue des libellés des écrans, du dictionnaire et des menus.
- **Pool** — `X-Liberty-Pool: <pool>` désigne l'environnement de l'appel : un connecteur sur plusieurs bases s'exécute sur celle-ci quand elle fait partie de ses bases — ses requêtes, les fonctions de `/api/plugins/run`, le Data Explorer, les rapports —, et un connecteur API à un serveur par environnement appelle le serveur de cet environnement. Sans l'en-tête, chaque connecteur lit sa base principale. Voir [Un connecteur sur plusieurs bases](../framework/connectors.md#multi-pool).
- **Erreurs** — un corps JSON `{"detail": …}` avec un code non 2xx. Une erreur de base de données donne aux utilisateurs ordinaires le message du pilote et un `error_id` ; l'instruction elle-même ne leur est jamais renvoyée.
- **Identifiant de requête** — chaque réponse porte `X-Request-ID` ; les lignes du journal du serveur pour cette requête portent le même identifiant.

---

## Santé \{#health\}

| Méthode | Chemin | Description |
|---|---|---|
| `GET` | `/health` | Sonde de vie : `{"status": "ok", "version"}`. |
| `GET` | `/ready` | Disponibilité : `200` quand la base du framework répond, `503` sinon. |
| `GET` | `/info` | Version, compteurs et indicateurs ; noms et détails pour un appelant connecté. |

Voir [Points de santé](../monitoring/health-endpoints.md).

---

## Connexion et profil \{#auth\}

| Méthode | Chemin | Description |
|---|---|---|
| `POST` | `/auth/login` | `{username, password}` → jetons d'accès et de rafraîchissement. `429` après trop d'échecs. |
| `POST` | `/auth/refresh` | Un jeton de rafraîchissement → une nouvelle paire. Le jeton présenté est consommé : conserver le nouveau. |
| `GET` | `/auth/me` | L'identité du jeton : rôles, permissions, attributs, périmètre de données — et `implied`, ce que donnent les droits sur les menus, pour qu'un bouton affiché ou masqué par une page corresponde à la décision du serveur. |
| `GET` / `PATCH` | `/auth/profile` | Le profil de l'utilisateur connecté. |
| `POST` | `/auth/change-password` | Changer son propre mot de passe (utilisateurs locaux). |
| `POST` | `/auth/tokens` | Crée un jeton d'accès personnel (`{days, use}`, 90 jours par défaut) → `{token, expires_at, days}`. `use = "mcp"` (par défaut) : pour le point d'accès MCP, demande `mcp:use`. `use = "api"` : pour un autre système qui appelle les routes `/api/…` au nom du compte, jamais en superutilisateur — demande `token:api`, plafonné par **Jeton d'API le plus long (jours)**. |
| `GET` | `/auth/mcp/extension` | L'extension Claude Desktop (un fichier `.mcpb` au nom de l'instance) avec l'adresse du serveur déjà renseignée. Demande `mcp:use`. |
| `GET` / `POST` | `/.well-known/oauth-protected-resource`, `/.well-known/oauth-authorization-server`, `/oauth/register`, `/oauth/token` | La connexion d'un client MCP : découverte, enregistrement du client, échange du code et renouvellement. La page d'autorisation est `/oauth/authorize`. |
| `GET` | `/oauth/grants` | Les clients que l'appelant a connectés par authentification : nom, connexion, dernier usage, fin de l'accès — jamais un jeton. `?everyone=1` pour un superutilisateur. |
| `DELETE` | `/oauth/grants/{id}` | Met fin à l'accès d'un client, refusé dès son appel suivant. |
| `GET` | `/auth/oidc/login`, `/auth/oidc/callback` | Connexion OpenID Connect. |

Voir [Se connecter](../framework/build/secure/sign-in.md).

---

## Connecteurs et données \{#data\}

| Méthode | Chemin | Description |
|---|---|---|
| `GET` | `/api/connectors`, `/api/connectors/{connector}` | Les connecteurs et leurs requêtes / endpoints. |
| `GET` | `/api/sql/{connector}/{query}` | Exécute une requête de lecture ; les paramètres de l'URL s'y lient, avec filtres, pagination et tri. Avec `?_stream=1`, les lignes sont renvoyées en NDJSON au fil de l'envoi par la base ; si le client se déconnecte — requête annulée, onglet fermé —, la requête est annulée dans la base. |
| `POST` | `/api/sql/{connector}/{query}` | Exécute une requête d'écriture avec un corps JSON. |
| `GET` | `/api/sql/{connector}/_schemas`, `/_schema` | Schémas et tables de la base du connecteur. |
| `POST` | `/api/sql/{connector}/_import` | Importe des lignes (l'import Excel de la grille). |
| `POST` | `/api/http/{connector}/{endpoint}` | Appelle un endpoint d'un connecteur API. |
| `GET` | `/api/actions`, `/api/actions/{action_id}` | Les services (Logique → Services). |
| `POST` | `/api/plugins/upload` | Remet des fichiers à une fonction d'application (multipart : `callable`, `files`, `params`, `paths` pour un dossier déposé) : chaque fichier est d'abord écrit dans un dossier temporaire — au plus **Plus gros fichier envoyé (Mo)** chacun, réglages de l'App —, la fonction reçoit `uploads` (nom, chemin dans le dossier envoyé, emplacement sur le disque, taille, type), le dossier est supprimé après l'appel. Même règle que `run` : `plugin:<fonction>`, la licence. |
| `POST` | `/api/plugins/file` | Le fichier que désigne une fonction (`{callable, params, inline}`), envoyé en téléchargement ou, avec `inline`, pour être affiché — jamais exécuté comme une page du site. Seule une réponse qui désigne un `path` absolu et son `filename` est un fichier ; jamais l'un des fichiers propres à l'installation (sa configuration, ses plugins, son code, `/proc`…) — voir [Fichier renvoyé par une fonction](../framework/apps/plugins.md#files-out). |
| `GET` / `POST` | `/api/plugins/callables`, `/api/plugins/run` | Les fonctions de plugin appelables depuis les écrans : `callables` donne à un développeur ou à un superutilisateur toutes les fonctions qu'offre la licence, avec le dossier des plugins ; aux autres, seulement les fonctions qu'ils peuvent exécuter (`plugin:<fonction>`, y compris par l'entrée de menu d'une page), sans le dossier. Une fonction dirigée vers un autre connecteur que le sien demande à l'appelant l'accès à ce connecteur (`403` sinon). `kept: "use"` dans le corps de `run` renvoie aussitôt la [réponse conservée](../framework/apps/plugins.md#page-kept) de la fonction, `kept: "refresh"` la recalcule et la conserve — une réponse par environnement désigné par `X-Liberty-Pool`. Une fonction d'une application que la licence ne couvre pas est refusée. |

---

## Écrans, tableaux de bord, menus \{#screens\}

| Méthode | Chemin | Description |
|---|---|---|
| `GET` | `/api/screens`, `/api/screens/{app}`, `/api/screens/{app}/{screen_id}` | Définitions des écrans, traduites. |
| `POST` | `/api/screens/{app}/{screen_id}/export` | Export Excel de la vue courante de l'écran. |
| `GET` | `/api/screens/{app}/{screen_id}/rights` | Les droits de l'appelant dans l'application de l'écran, tels que sa fonction les donne (`{granted: [clé, …]}`, `null` quand ils n'ont pas pu être lus) ; `404` pour un écran qui n'en désigne pas. |
| `GET` | `/api/dashboards`, `/api/dashboards/{dashboard_id}` | Les tableaux de bord et leurs widgets. |
| `GET` | `/api/charts`, `/api/charts/{chart_id}` | Les graphiques enregistrés. |
| `GET` | `/api/menus`, `/api/menus/{app}` | Les arborescences de menus, réduites à ce que l'appelant peut ouvrir. |
| `GET` | `/api/theme` | Habillage et valeurs par défaut de l'interface (public). |
| `GET` | `/api/locales` | Les langues que détient l'installation et leurs textes — celles qu'elle ajoute et celles des applications (public). |
| `GET` | `/api/pages`, `/api/pages/{app}/{page}` | Les pages livrées par une application, et le module d'une page — chacune demande `page:<app>:<page>`. |
| `GET` / `PUT` / `DELETE` | `/api/views/{kind}` | Les vues de grille enregistrées. |

---

## Rapports, notifications, licence \{#other\}

| Méthode | Chemin | Description |
|---|---|---|
| `GET` | `/api/reports`, `/api/reports/{scope}/{report_id}` | Les rapports et leurs paramètres. |
| `POST` | `/api/reports/{scope}/{report_id}/run` | Exécute un rapport (PDF ou Markdown). Le refus propre au rapport — aucune application choisie, une valeur qu'il ne peut pas utiliser — est renvoyé en `422`, avec sa phrase dans `detail`. |
| `GET` | `/api/notifications` (`?unread=1`), `/api/notifications/unread_count` | Les notifications de l'appelant. |
| `POST` | `/api/notifications/read` | Marque des notifications comme lues (`{ids}`, ou toutes). |
| `GET` | `/api/notifications/sources`, `/api/notifications/sources/{app}?limit=&before=` | Les applications dont la cloche liste les propres notifications, selon ce que l'appelant peut lire ; les notifications d'une application, lues au nom de l'appelant dans l'environnement désigné par `X-Liberty-Pool` — voir [Notifications](../nomaflow/notifications.md#sources). |
| `POST` | `/api/notifications/sources/{app}/read` (`{id}`), `/api/notifications/sources/{app}/read_all` | Marque comme lue une notification d'une application, ou toutes. |
| `POST` | `/api/notify/fire` | Déclenche une règle de notification de type action (utilisé par l'action d'écran `send_notification`) — pour qui peut lire un écran dont les actions envoient cette règle ; un superutilisateur peut déclencher n'importe laquelle. |
| `GET` | `/api/license` | Si les applications sous licence fonctionnent et, sinon, pourquoi — pour tous ; le nom et l'adresse e-mail du titulaire, l'offre, les applications couvertes et l'expiration pour un superutilisateur — voir [Ce que couvre une clé](../framework/build/secure/license-key.md#coverage). |

---

## Assistant IA \{#ai\}

| Méthode | Chemin | Description |
|---|---|---|
| `GET` | `/ai/tools` | Le catalogue d'outils de l'assistant. |
| `POST` | `/ai/chat` | Envoie la conversation (`{messages, model?}`) ; la réponse revient en flux. Demande `ai:chat`. |
| `POST` | `/ai/attachments` | Un fichier joint à une question. |
| `POST` | `/ai/screen-write`, `/ai/screen-write-many`, `/ai/screen-action`, `/ai/job-run`, `/ai/api-run`, `/ai/app-tool` | Applique une carte du panneau : un enregistrement écrit par son écran (un ou plusieurs), une action, une tâche lancée, un point d'accès API qui modifie des données, un outil d'application qui modifie quelque chose. Demande `ai:write` et la permission de ce qui est exécuté. |
| — | `/mcp` | Le point d'accès MCP : les outils de l'assistant pour un client externe, avec `Authorization: Bearer <jeton d'accès personnel>`. Voir [Connecter Claude (MCP)](../framework/mcp.md). |
| `POST` | `/mcp/files?job=<id>&filename=<nom>` | Un fichier envoyé par l'extension Claude Desktop pour une tâche qui en charge un : il arrive dans la zone de dépôt de la tâche, rien ne s'exécute. Jeton d'accès personnel ; demande `ai:write`, `job:<id>` et **Autoriser les modifications en MCP**. |
| `GET` | `/admin/ai-usage` | L'usage de l'assistant sur une période (`days`, `username`, `channel`, `failed`, `limit`). Superutilisateurs. Voir [Usage de l'IA](../monitoring/ai-usage.md). |

---

## Administration \{#admin-config\}

| Famille | Chemins | Description |
|---|---|---|
| Accès | `/admin/access/users`, `/admin/access/users/{username}` (+ `/password` ; `PATCH` `is_active` désactive ou réactive, `DELETE` supprime), `/admin/access/users/{username}/duplicate` (`POST`), `/admin/access/check` (`GET` : ce qu'une personne peut utiliser dans une application, entrée par entrée), `/admin/access/roles`, `/admin/access/roles/{name}`, `/admin/access/menu-rules`, `/admin/access/role-templates`, `/admin/access/user-accounts` | Utilisateurs (création, modification, attributs, mot de passe), rôles (permissions, périmètre de données), ce que donne chaque entrée de menu en lecture et en modification, les rôles prédéfinis livrés par les applications, et les comptes qu'un utilisateur peut avoir sur les serveurs qu'appellent les applications — voir [Utilisateurs](../framework/build/secure/users.md#accounts). |
| Configuration | `/admin/config/{section}/parsed` (`GET` / `PUT`) pour `connectors`, `dictionary`, `menus`, `screens`, `charts`, `dashboards`, `actions`, `notifications`, `theme`, `jobs`, `app`, `reports`, `explorer` ; `/admin/config/pools` | Lire et enregistrer un fichier de configuration en JSON ; un enregistrement est validé, puis appliqué. |
| Outils de configuration | `/admin/config/connectors/{connector}/test-sql`, `/admin/config/api/test`, `/admin/config/api/date-format` (`POST` : le format de date que détecte la fonction d'un connecteur API — [Les dates envoyées au serveur](../framework/connectors.md#api-dates)), `/admin/config/api/export` (`POST`, étapes `options`, `build` et — expérimental — `check`, `deliver` : [Exporter vers un autre outil](../framework/build/api-endpoints.md#export)), `/admin/config/rename`, `/admin/config/move`, `/admin/config/clone-app`, `/admin/config/delete-app`, `/admin/config/integrity`, `/admin/config/schema` | Tests, renommages et déplacements entre fichiers, contrôle d'intégrité, schémas JSON — leurs libellés et leurs aides dans la langue de la requête (`X-Liberty-Lang`). |
| Studio, services, tests | `/admin/studio/overview`, `/admin/studio/map`, `/admin/studio/services`, `/admin/studio/run` et `/admin/studio/expose` (`POST`) — la [Vue d'ensemble et le Studio](../framework/studio.md), les [Services](../framework/build/services.md). `/admin/tests` (`GET`), `/admin/tests/{suite}` (`GET` / `PUT` / `DELETE`), `/admin/tests/{suite}/run`, `/admin/tests/try` et `/admin/tests/starter` (`POST`), `/admin/test-results` — les [tests](../framework/build/tests.md), ouverts aux détenteurs de `tests:view` / `tests:run` / `tests:edit` et à un développeur ; chaque appel d'un test demande la permission `api:` de son point d'accès. `/admin/config/api/generate` (`POST`) — [Créer à partir de…](../framework/build/api-endpoints.md#create-from) ; `/admin/config/pools/test` (`POST`) — **Tester la connexion** d'un pool. |

### Historique, packages et serveur \{#admin-ops\}

| Famille | Chemins | Description |
|---|---|---|
| Historique | `/admin/config/versions…`, `/admin/config/screen-versions…`, `/admin/upgrades`, `/admin/upgrades/{id}/report`, `/admin/release-notes` | Versions de configuration, historique et rapports de mise à jour, notes de version. |
| Rechargement | `POST /admin/reload` | Relit tous les fichiers de configuration. |
| Packages | `/admin/find-dependencies`, `/admin/build-package`, `/admin/import-package`, `/admin/clone-with-deps`, `/admin/delete-with-deps` | Packages, clonage et suppression tenant compte des dépendances. |
| Packages de modifications | `/admin/changesets…` | Voir [Paquets de modifications](../nomaflow/change-packages.md#api-contract). |
| Notifications | `POST /admin/notify/test` | Envoie un test par les canaux. |
| Journal du serveur | `/admin/logs` (`GET`), `/admin/logs/export`, `/admin/logs/download`, `/admin/logs/levels` (`GET` / `POST`) | Rechercher, exporter et télécharger le journal du serveur ; le niveau de chaque module. Voir [Journal du serveur](../monitoring/server-log.md). |
| Rétention | `/admin/retention` (`GET`), `/admin/retention/{store}/run` (`POST`, `dry_run=true` par défaut) | La politique et la taille de chaque stockage ; aperçu ou purge de l'un d'eux. Voir [Rétention](../monitoring/retention.md). |

### Bases de données, tables et interfaces \{#admin-data\}

| Famille | Chemins | Description |
|---|---|---|
| Pools | `/admin/config/pools/create-database` (`POST` `{admin_pool, database, owner, password, readonly?, readonly_password?}`) ; `/admin/config/pools/{pool}/create-database` (`POST` `{admin_pool, readonly?, readonly_password?}`) | Crée, sur le serveur PostgreSQL de `admin_pool`, le compte propriétaire, la base et, en option, un compte en lecture seule → `{steps, pool}` : ce qui a été fait, et le pool qui atteint la nouvelle base (mot de passe chiffré), que l'éditeur ajoute puis enregistre. Cet appel n'enregistre rien. Le second crée sur le même serveur la base et le compte que nomme l'URL d'un pool enregistré, avec son mot de passe → `{steps}` ; ce qui existe est conservé et le pool reste inchangé. Voir [Connecteurs](../framework/connectors.md#pool-database). |
| Tables | `/admin/config/tables/plan`, `/admin/config/tables/apply`, `/admin/config/tables/read`, `/admin/config/tables/load` (`POST`) ; `/admin/config/tables/owned?connector=` (`GET`) | La structure déclarée d'une table, sur la base du connecteur désignée par `pool` (sa base principale par défaut) : ce que son application changerait (`{statements, refused, kept}`, en lecture seule), son application en une transaction, la lecture d'une table existante sous forme de déclaration, le chargement d'un fichier xlsx / csv (multipart : `connector`, `table`, `schema`, `pool`, `replace`, `sheet`, `file` ; toutes les lignes ou aucune) ; les tables que l'application propriétaire de la base du connecteur déclare dans ses modèles. Voir [La structure d'une table](../framework/table-structure.md). |
| Interfaces | `/admin/config/interfaces/parsed` (`GET` / `PUT`) ; `/admin/interfaces/preview` (`POST` `{interface, id?}` — `id` pour une interface enregistrée), `/admin/interfaces/source-columns` (`POST` `{interface}`), `/admin/interfaces/run` (`POST` `{id, full?}`) ; `/admin/interfaces/pools`, `/admin/interfaces/tables?pool=&schema=`, `/admin/interfaces/columns?pool=&table=&app=`, `/admin/interfaces/usages`, `/admin/interfaces/marks` (`GET`) | Lecture et enregistrement des interfaces — un enregistrement qui retire une interface exécutée par une tâche est refusé (`409`, tâches citées), de même que le mode *Suppression et recréation* sur une table propre à Liberty ou à une application (`422`) ; aperçu des lignes transformées sans écriture (un delta enregistré comme sa prochaine exécution), colonnes de la source, exécution d'une interface enregistrée — `full` lit toutes les lignes d'un delta — (`{read, written, mode, target, seconds}`, avec `load` et `since` pour un delta, `deleted` / `flagged` pour les lignes absentes de la source, `calls` et `capped` pour une source API ; toutes les lignes ou aucune) ; les pools (avec leurs liens de base), schémas, tables et colonnes proposés par l'éditeur, chaque colonne avec son `label` du dictionnaire (`app` = l'application de l'interface) ; les tâches qui exécutent chaque interface (`{usages: {interface: [{id, label}]}}`) ; le repère de chaque interface en delta (`{marks: {interface: {mark, load, read, written, at}}}`). Voir [Interfaces](../framework/interfaces.md). |
| Bases de données | `/admin/databases?history_days=90` (`GET`), `/admin/databases/{pool}/backup` (`GET`), `/admin/databases/{pool}/drop` (`POST` `{confirm}`) | L'analyse des bases PostgreSQL atteintes par les pools ; un `pg_dump` de l'une d'elles (format custom ; `503` si `pg_dump` n'est pas installé à côté du serveur) ; la suppression d'une base, son nom saisi dans `confirm` (`409` pour les bases propres à Liberty). Voir [Bases de données](../monitoring/databases.md). |

### Applications et environnements \{#admin-apps\}

| Famille | Chemins | Description |
|---|---|---|
| Applications | `/admin/applications` (`GET`), `/admin/applications/{app}/catalog` (`GET`), `/admin/applications/{app}/catalog/pictures/{file}` (`GET`), `/admin/applications/new` (`POST`) | Les applications installées et celles qui peuvent être ajoutées, chacune avec son état (`installed`, `ready`, `unlicensed`), ce que dit son catalogue sur sa carte, ses chiffres et ce qu'implique son retrait ou son ajout (`{installed, addable}`) ; la page d'une application, dans la langue de la requête — voir [La page d'une application](../framework/studio.md#app-page) ; une image listée par son catalogue (png, jpg, webp) ; la création de la base d'une nouvelle application — son pool, son connecteur SQL et son menu — suivie d'un rechargement (`409` quand l'identifiant est pris). |
| Environnements | `/admin/environments` (`GET`), `/admin/environments/{app}` (`GET` / `PUT`), `/admin/environments/{app}/{name}` (`DELETE`, `drop_pools`) | Pour chaque application qui décrit ses environnements : ce qui compose un environnement et ceux déjà mis en place ; l'ajout ou la modification de l'un d'eux — ses pools écrits et liés aux connecteurs de l'application, secrets chiffrés, un mot de passe ou une clé laissés vides conservés — ; le détachement de l'un d'eux (jamais le premier), ses pools supprimés sur demande. |

---

## Tâches Nomaflow \{#jobs\}

| Méthode | Chemin | Description |
|---|---|---|
| `GET` | `/admin/jobs` | Les tâches avec leur état, prochaine et dernière exécution. |
| `POST` | `/admin/jobs/{job_id}/run` | Exécuter maintenant. Corps (facultatif) : `{params, op_kwargs, step_enabled, log_level}` → `{job_id, run_id, triggered_by, status: "queued"}`. Les valeurs particulières — les arguments d'une étape, les étapes activées ou non, le niveau de journal, un paramètre non déclaré, un chemin de fichier — sont réservées à un superutilisateur ou à un détenteur de `nomaflow:edit` ; avec `job:<id>` seul, uniquement les paramètres déclarés de la tâche et ses fichiers envoyés (`403` sinon). `409` tant que la tâche attend une approbation. |
| `GET` | `/admin/jobs/approvals` (`?job=`) | Les tâches dont les étapes qui atteignent le serveur attendent l'approbation d'un superutilisateur : l'auteur de la modification, le `digest` à approuver, chaque étape avec sa fonction et ses arguments ou ses dossiers. Superutilisateurs. |
| `POST` | `/admin/jobs/{job_id}/approve` | `{digest}` : approuve ces étapes telles qu'affichées (`409` si elles ont changé depuis). Superutilisateurs. Voir [Créer une tâche](../nomaflow/jobs/create.md#approval). |
| `POST` | `/admin/jobs/{job_id}/upload` | Envoie un fichier pour une étape `file_load` (multipart `file`). |
| `GET` | `/admin/jobs/runs/{run_id}` | Détail d'une exécution : étapes, journal, valeurs particulières. |
| `POST` | `/admin/jobs/runs/{run_id}/cancel` | Annule une exécution en cours. |
| `GET` | `/admin/jobs/runs/{run_id}/files/{name}` | Télécharge un fichier de l'exécution (lignes rejetées). |
| `GET` | `/admin/jobs/cron-preview?schedule=…&timezone=…&count=5` | Les prochaines exécutions d'un cron. |
| `GET` | `/admin/jobs/callables` | Les fonctions Python disponibles pour les étapes `python`. |
| `GET` | `/admin/jobs/interfaces` | Les interfaces qu'une étape `interface` peut exécuter : `{interfaces: {id: {label, source, target}}}`, le libellé dans la langue de `X-Liberty-Lang`. Ouvert aux détenteurs de `nomaflow:edit`. |
| `GET` / `POST` | `/admin/jobs/retention`, `/admin/jobs/retention/sweep` | État de la rétention ; nettoyage immédiat. |
| `GET` / `POST` | `/admin/jobs/missed`, `/admin/jobs/missed/check` | État des planifications manquées ; contrôle immédiat. |
| `POST` | `/admin/jobs/{job_id}/enabled` | `{enabled}` : désactive ou réactive toutes les planifications de la tâche. `422` quand la réactivation laisserait vide un paramètre obligatoire. |

Les pages, la liste et `/admin/jobs/{id}/definition` donnent les tâches telles que le fichier les écrit : une référence `${VAR}` n'est jamais transmise avec sa valeur. Les tâches elles-mêmes se modifient par `/admin/config/jobs/parsed` (`nomaflow:edit` ; une nouvelle référence `${VAR}` est réservée à un superutilisateur) ; un enregistrement dont les tâches modifiées contiennent une planification active laissant vide un paramètre obligatoire est refusé en `422`, avec la tâche, la planification et le paramètre nommés — voir [Planifications](../nomaflow/jobs/schedules.md#required).

---

## Socket.IO \{#socketio\}

`/socket.io` transporte les mises à jour en direct, authentifiées avec le même jeton lors de la poignée de main : changements d'état des exécutions et étapes Nomaflow (`job_run.state`, `step_run.state`), nouvelles notifications pour la cloche, verrous d'enregistrement, et instantanés et journal de la page Surveillance.
