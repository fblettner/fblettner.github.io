---
title: Plugins
description: "Le code spécifique qu'une application apporte à Liberty Next — emplacement des packages de plugins, appel d'une fonction module:fonction par une étape Nomaflow python, l'action call_plugin d'un écran ou un point d'accès d'API, arguments injectés (connectors, ctx, settings, changesets, uploads, instance), interrogation des connecteurs et valeur de retour, fichiers envoyés à une fonction et fichier qu'elle renvoie ; et les pages livrées par une application, le contrat qu'elles reçoivent et ses versions."
keywords: [Liberty Next, plugins, Python, callable, module:fonction, étape python, call_plugin, connectors, RunContext, StepResult, op_kwargs, uploads, page d'application, contrat de page, sdk, useParams, useTexts]
---

# Plugins

Tout se configure dans Liberty Next, à une exception près : les **plugins**, des fonctions Python ordinaires pour ce qu'une requête ou un appel d'API ne sait pas exprimer — une transformation, un enchaînement d'appels propre à un système source, une intégration.

Une fonction de plugin se désigne par `"package.module:fonction"` depuis ces endroits :

| Appelant | Réglage |
|---|---|
| Une étape Nomaflow **`python`** | `callable` et `op_kwargs` sur l'étape — voir [Étapes](../../nomaflow/steps.md). |
| Une action d'écran **`call_plugin`** | `callable` et `param_binds` sur l'action — voir [Actions et cycle de vie](../build/screens/actions-and-lifecycle.md#types). |
| Un **point d'accès d'API** | **Servi par une fonction** : la fonction répond à la place d'un appel HTTP — voir [Points d'accès d'API](../build/api-endpoints.md#function). |
| Un **générateur** d'un connecteur API | **Créer à partir de…** dans la liste des points d'accès — voir [Points d'accès d'API](../build/api-endpoints.md#create-from). |
| Une **page** livrée par une application | Son `call(…)`, et `upload(…)` pour des fichiers — voir [plus bas](#pages). |

Les listes des éditeurs proposent les fonctions de premier niveau de `plugins/` dont le nom commence par `j_`, avec la première ligne de leur docstring ; un point d'accès ne peut désigner qu'une telle fonction. Le serveur garde la liste de ces fonctions en mémoire et ne relit un fichier de plugin que s'il a changé : un appel répond dans le temps de son propre traitement, et une fonction ajoutée ou modifiée est proposée en moins de deux secondes, sans redémarrage.

Les pages pratiques se trouvent sous [Logique → Plugins](../build/plugins/overview.md) : [Écrire un callable](../build/plugins/write-a-callable.md), [Primitives ETL](../build/plugins/etl-primitives.md), [Déployer et déboguer](../build/plugins/deploy-and-debug.md). Cette page en donne la synthèse.

---

## Emplacement \{#folder\}

Les plugins sont des packages Python placés dans le dossier `plugins/`, à côté du dossier de configuration des applications — `<LIBERTY_APPS_DIR>/../plugins/` (sous Docker, `/apps/plugins`) :

```text
apps/
├── config/            ← LIBERTY_APPS_DIR
└── plugins/
    └── billing/
        ├── __init__.py
        └── invoicing.py   ← callable = "billing.invoicing:reissue_drafts"
```

Au démarrage, le serveur place ce dossier en tête du chemin Python et journalise `liberty.plugins importable from …`. Un package installé dans l'environnement Python du serveur fonctionne aussi ; ses fonctions se désignent de la même façon.

Le module est importé à l'exécution de l'étape ou de l'action, pas à l'enregistrement de la configuration : un chemin erroné se traduit par une exécution en échec, avec l'erreur d'import.

---

## La fonction \{#function\}

```python
# plugins/billing/invoicing.py
from liberty.jobs.steps.base import StepResult

async def reissue_drafts(*, connectors, ctx, period: str, dry_run: bool = False, **_) -> StepResult:
    billing = connectors.sql("billing")
    drafts = (await billing.execute("drafts_for_period", {"PERIOD": period})).rows
    if dry_run:
        return StepResult(rows_affected=0, extras={"matched": len(drafts)})
    for d in drafts:
        await billing.execute("issue_invoice", {"INVOICE_ID": d["INVOICE_ID"]})
    return StepResult(rows_affected=len(drafts), extras={"run": ctx.run_id})
```

### Arguments reçus

| Argument | Origine |
|---|---|
| Ses propres paramètres (`period`, `dry_run`) | Les `op_kwargs` de l'étape, les `param_binds` de l'action, ou ce qu'envoie une page. Les valeurs sont converties dans le type annoté (`int`, `bool`, dates…) ; un paramètre annoté `Any` reçoit la valeur telle quelle (une liste de lignes envoyée par une page). Une valeur transmise avec une autre casse atteint le paramètre quand aucun ne porte exactement ce nom : `WHICH` — l'éditeur d'actions écrit le nom d'une liaison en capitales — atteint `which`. |
| **`connectors`** | Injecté : tous les connecteurs SQL et API. Un connecteur SQL sur plusieurs bases arrive placé sur l'environnement du moment — le pool choisi sur la page, ou celui de la tâche et de son étape ; un pool qui n'appartient pas au connecteur le laisse sur sa base principale. Voir [Un connecteur sur plusieurs bases](../connectors.md#pool-follows). |
| **`ctx`** | Injecté pour une étape : le contexte de l'exécution — `run_id`, `job_id`, `trigger`, `prev_rows_affected`, `parent_chain`. |
| **`settings`** | Injecté : la configuration en cours. |
| **`changesets`** | Injecté pour une étape : le stockage des paquets de modifications. |
| **`uploads`** | Injecté pour un appel qui envoie des fichiers : une entrée par fichier — voir [Fichiers reçus et renvoyés par une fonction](#files). |
| **`instance`** | Injecté : l'installation elle-même. `await instance.notify(subject=…, recipients=[…], body=…, link=…, channels=["portal", "email"], attachments=[(name, bytes)])` prévient des personnes comme le fait une règle de notification — destinataires écrits `user:<nom>`, `role:<nom>` ou `email:<adresse>` — et renvoie qui a été atteint ; `await instance.people()` donne les utilisateurs actifs (nom, nom complet, rôles, présence d'une adresse e-mail) et les rôles, pour une liste de choix. Modifier par ce biais la clé de licence ou le secret d'un pool est réservé à un superutilisateur. |

Un argument injecté n'est transmis que si la fonction le déclare nommément ou accepte `**kwargs`.

**Ce que remet le serveur n'appartient jamais à l'appelant.** `connectors`, `ctx`, `settings`, `changesets`, `instance`, `uploads`, `app_state` — et `connector` pour un point d'accès servi par une fonction — fournis par un appelant sont refusés (400, quelle que soit la casse), que l'appel les remette ou non : dans les `op_kwargs` d'une étape, les liaisons d'une action, ce qu'une page envoie à `/api/plugins/run`, `/upload` ou `/file`, un outil de l'assistant. Un appelant ne remplace jamais le registre des connecteurs, l'exécution ni les fichiers reçus. Un paramètre qui ne fait que porter ce nom et qui est annoté comme une valeur simple — `instance: str`, une instance JD Edwards — reste un argument propre à la fonction, fourni par l'appelant comme un autre, et le serveur ne lui remet rien.

**Une fonction dirigée vers un autre connecteur.** La permission `plugin:` couvre ce que fait la fonction sur son propre connecteur. Quand un appelant lui en désigne un autre — un paramètre nommé `connector` ou terminé par `_connector`, ou tout paramètre dont la valeur par défaut est le nom d'un connecteur, réglé sur une autre valeur —, l'appelant doit aussi avoir accès à ce connecteur : l'une de ses requêtes ou l'un de ses points d'accès, par son nom, un motif ou une entrée de menu. Sinon l'appel est refusé (403, *Missing permission: the connector …*). Un superutilisateur peut la diriger où il veut ; l'exécution d'une tâche n'est pas contrôlée.

### Interroger les connecteurs

| Appel | Résultat |
|---|---|
| `await connectors.sql("billing").execute("nom_requete", {"PARAM": valeur})` | Un résultat avec `.rows` (liste de dictionnaires) et `.rowcount`. Exécute la requête nommée avec ses jetons et les règles du dictionnaire ; `user="…"` fixe le nom écrit par `LOGIN` / `{{LOGIN}}` (`ANONYMOUS` à défaut). |
| `await connectors.api("crm").call("nom_endpoint", {"param": valeur})` | La réponse de l'endpoint. |

### Valeur de retour

| Retour | Enregistré comme |
|---|---|
| `None` | Rien. |
| `int` | Le nombre de lignes traitées. |
| `dict` | Des détails conservés avec l'étape (pas un nombre de lignes). |
| `StepResult(rows_affected=…, extras={…})` | Les deux. |

Depuis une action d'écran, la valeur de retour est conservée dans le contexte de la chaîne quand `bind_result` est activé, pour les étapes suivantes.

### Synchrone ou asynchrone

Une fonction `async def` est attendue ; une fonction `def` ordinaire s'exécute dans un thread. Un thread ne peut pas être interrompu : l'annulation marque l'exécution comme annulée, mais la fonction continue jusqu'à son terme — un traitement long s'écrit donc de préférence en `async`. Une exception fait échouer l'étape (et déclenche ses nouvelles tentatives) ; `StepFailed` donne un message plus clair. Les messages journalisés via `register_namespace` apparaissent dans le journal de l'exécution — voir [Écrire un callable](../build/plugins/write-a-callable.md).

---

## Fichiers reçus et renvoyés par une fonction \{#files\}

Une page remet des fichiers à une fonction de son application, et une fonction renvoie un fichier, par deux routes soumises au même contrôle que `POST /api/plugins/run` : la permission `plugin:<fonction>`, la licence, la liste des fonctions connues.

### Fichiers envoyés à une fonction \{#files-in\}

`POST /api/plugins/upload` reçoit un formulaire : `callable`, les fichiers (`files`), `params` (les autres arguments, en objet JSON) et `paths` (le chemin de chaque fichier dans le dossier déposé, dans l'ordre des fichiers). Chaque fichier est d'abord écrit dans un dossier temporaire — dans la limite de **Plus gros fichier envoyé (Mo)** par fichier, 1024 par défaut, dans [Liberty Next → Administrer → App → Affichage](../build/settings-app.md#display) —, puis la fonction s'exécute avec ses paramètres et `uploads`, une entrée par fichier :

| Clé | Contenu |
|---|---|
| `name` | Le nom du fichier. |
| `rel` | Son chemin dans le dossier envoyé (`invoices/2026/a.pdf`), à défaut son nom. Un chemin qui tente de sortir de son dossier (`..`, un lecteur, une racine) est ramené au seul nom. |
| `path` | L'emplacement de sa copie temporaire sur le disque du serveur. |
| `size` | Sa taille en octets. |
| `content_type` | Le type indiqué par le navigateur. |

Le dossier temporaire est supprimé après l'appel : la fonction déplace ou copie ce qu'elle conserve. Sa réponse est celle de `/run`.

```python
import shutil
from pathlib import Path

INBOUND = Path("/data/inbound")

async def j_deposit(*, uploads=None, **_) -> dict:
    for u in uploads or []:
        dest = INBOUND / u["rel"]
        dest.parent.mkdir(parents=True, exist_ok=True)
        shutil.move(u["path"], dest)
    return {"saved": len(uploads or [])}
```

Un autre système dépose un fichier de la même façon, avec un jeton d'API transmis en `Authorization: Bearer …` :

```bash
curl -H "Authorization: Bearer <jeton>" -F callable=billing.inbound:j_deposit -F files=@invoice.xml https://srv-a/api/plugins/upload
```

### Fichier renvoyé par une fonction \{#files-out\}

`POST /api/plugins/file` avec `{ callable, params, inline }` exécute la fonction, qui renvoie le fichier à transmettre : `{ path, filename, media_type?, delete_after? }` — un fichier sur le disque du serveur, désigné par un `path` **absolu** **et** son `filename`. Une réponse avec un chemin relatif, ou avec un `path` seul (un emplacement propre à la fonction : un dossier qu'elle a créé, un nom dans un espace), ne désigne aucun fichier. Le chemin est suivi jusqu'à sa cible, qui doit être un fichier ordinaire et jamais l'un des fichiers propres à l'installation : les dossiers de configuration (ceux des applications, des connecteurs et des comptes), les plugins, le dossier où s'exécute le serveur, le code du framework, `/proc`, `/sys`, `/dev` — sauf un fichier du dossier temporaire du serveur (une archive zip produite pour la réponse). Il part en téléchargement, ou avec `inline` pour être affiché dans la page ; son nom est `filename`, à défaut celui du fichier ; son type `media_type`, à défaut celui que donne son nom ; `delete_after` le supprime après envoi (une archive zip produite pour cette réponse). Il est transmis de façon que le navigateur ne l'exécute jamais comme une page du site. Une fonction qui ne désigne aucun fichier obtient une erreur 404, *no file to send*.

Depuis une page : `sdk.upload`, `sdk.fetchFile` et `sdk.downloadFile`, avec la zone de dépôt et la visionneuse de fichiers — voir [Composants des pages → Fichiers](./page-kit.md#files).

---

## Les pages d'une application \{#pages\}

Un écran configuré, c'est une grille et une fiche. Ce qui n'est ni l'une ni l'autre — une structure à parcourir, un parcours guidé — une application le livre sous forme de **page** : un module JavaScript compilé par page, dans son dossier de plugins.

```text
plugins/
└── crm/
    └── pages/
        ├── pipeline.tsx    ← la source : TypeScript et JSX
        └── pipeline.js     ← le module compilé, qui s'ouvre sur /app/crm/pipeline
```

L'application compile chaque `<page>.tsx` en `<page>.js` (esbuild, le JSX transformé en appels à `h`, que la page prend dans le React du framework) : rien n'est importé à l'exécution.

- Une entrée de menu de type `page` dont la cible est `/app/<app>/<page>` l'ouvre dans un onglet — voir [Types d'éléments](../build/menus/item-types.md#app-page).
- La permission est `page:<app>:<page>`, demandée aussi à l'entrée de menu ; l'éditeur de rôles la connaît.
- L'export par défaut du module est une fonction qui reçoit ce dont sont faites les pages du framework — React, les composants partagés, la grille partagée (recherche, filtres, tri, regroupement, colonnes, export, vues enregistrées), le client d'API, le thème, la langue de l'interface — et renvoie le composant à afficher. La page n'importe rien : elle a donc l'apparence du reste de l'application. Les composants sont décrits dans [Composants des pages](./page-kit.md).
- La grille partagée (`Grid`) reçoit les colonnes et les lignes de la page. Avec une fonction `detail`, une ligne peut être dépliée : chaque ligne reçoit un chevron, et ce que renvoie la fonction s'affiche sous la ligne — les dépendances d'un objet, une liste imbriquée.
- `call('module:j_fonction', { … })` exécute une fonction de l'application et renvoie sa réponse ; l'appelant doit détenir `plugin:<cette référence>`.
- **Une fonction qui ne fait que lire** est déclarée par son module, à côté du code : `READ_ONLY = frozenset({"j_review", "j_export"})`. La **Lecture** accordée par un rôle sur l'entrée de menu de la page — ou sur un écran dont les actions appellent cette fonction — la donne alors ; toute autre fonction demande **Lecture et modification**. Les fonctions d'une page sont relevées dans la page compilée, par leur nom écrit en entier (`'review:j_review'`) : un nom construit à l'exécution n'est pas vu. Un oubli de déclaration provoque un refus, jamais un droit de trop — voir [Rôles → Une page livrée par une application](../build/secure/roles-and-permissions.md#pages).
- La page s'exécute dans la session de l'utilisateur : elle ne lit que ce que les permissions de celui-ci autorisent l'API à renvoyer.

### Ce que reçoit la page \{#page-contract\}

L'objet que reçoit la page est un contrat : un champ s'y ajoute, il n'est jamais renommé ni retiré, et sa `version` augmente dès qu'une page pourrait voir la différence. Une page qui s'appuie sur un champ récent vérifie d'abord `version` et le signale.

| Champ | Fournit | Version |
|---|---|---|
| `version`, `app`, `page` | La version du contrat, l'application et la page affichée. | 1 |
| `React`, `styled`, `theme`, `ui`, `icon` | Le React du framework, ses composants stylés, les jetons du thème (ils suivent le mode sombre / clair), les composants partagés (`PageLayout`, `Card`, `Button`, `Input`, `SearchSelect`, `Tag`, `Banner`, `Modal`…), une icône de menu par son nom. | 1 |
| `api`, `call` | Le client d'API, dans la session de l'utilisateur ; `call` exécute une fonction de l'application. | 1 |
| `useLang`, `useUser`, `useOpen` | Des hooks : la langue de l'interface (la page livre ses propres textes), l'utilisateur connecté, une fonction qui ouvre une route de l'application dans son onglet. | 1 |
| `useCan` | Hook : une fonction qui indique si l'utilisateur détient une permission (`job:<id>`, `plugin:…`) — pour n'afficher un bouton qu'à qui peut s'en servir. Le serveur a le dernier mot. | 1 |
| `Grid` | La grille partagée. | 2 |
| `Grid` avec `detail` | Une ligne de la grille se déplie. | 3 |
| `useAssistantContext(titre, faits)` | Indique à l'[assistant](../ai-assistant.md#context) ce que l'utilisateur a sous les yeux. | 4 |
| `Diagram` | Un schéma mis en page par le serveur, puis dessiné — voir [plus bas](#page-diagram). | 5 |
| `download(path, name, body)` | Remet à l'utilisateur un fichier produit par une route du serveur — voir [plus bas](#page-download). | 6 |
| `callKept(fn, params, refresh?)` | Exécute une fonction et obtient sa **réponse conservée**, avec le moment où elle a été calculée — voir [plus bas](#page-kept). | 7 |
| `Record` | La fiche d'un écran, ouverte depuis la page — voir [plus bas](#page-record). | 8 |
| `Import`, `workbook(name, sheets)` | La boîte d'import des écrans, ouverte depuis la page ; un fichier Excel de plusieurs feuilles remis à l'utilisateur — voir [plus bas](#page-import). | 9 |
| `Grid` avec `toolbarEnd`, `noExport` | Des boutons en fin de barre d'outils de la grille, après *Exporter* ; pas d'export propre à la grille, quand la page fournit le sien. | 9 |
| `pool()` | L'environnement choisi pour l'application — voir [plus bas](#page-pool). | 10 |

#### Versions 11 à 20 \{#page-contract-recent\}

| Champ | Fournit | Version |
|---|---|---|
| `useParams()` | Les valeurs du lien de la page, un onglet par jeu de valeurs — voir [plus bas](#page-params). | 11 |
| `Chart`, `Kpi`, `Pivot`, `Markdown` | Un graphique, une carte chiffrée avec son évolution, le tableau croisé de l'Explorateur, un texte Markdown — voir [Composants des pages](./page-kit.md#views). | 12 |
| `usePeriod(own?, basis?)`, `useTitle(title)`, `useDirtyGuard(dirty)`, `useBack()`, `useOpen` avec `{ inline }` | La période de la page conservée par utilisateur, le nom de son onglet, la protection des modifications non enregistrées, une page ouverte par-dessus une autre — voir [plus bas](#page-tab). | 12 |
| `Grid` avec `selection` | Les lignes cochées par l'utilisateur : une case par ligne et une dans l'en-tête. | 12 |
| `Screen` | Un écran du framework affiché dans la page — voir [Composants des pages](./page-kit.md#screen). | 13 |
| `Screen` avec `light` | L'écran affiché de façon épurée : une ligne de barre d'outils, les outils de la grille derrière **⋯**. | 14 |
| `CodeEditor` | L'éditeur de code de Liberty — voir [Composants des pages](./page-kit.md#codeeditor). | 15 |
| `useTexts(section)` | Les textes de la page, tirés des fichiers de langue de son application — voir [plus bas](#page-texts). | 16 |
| `CodeEditor` avec `caretRef` | Le curseur de l'éditeur, pour la liste d'insertion de noms. | 17 |
| `CodeEditor` avec `original` | Deux textes comparés côte à côte. | 18 |
| `PdfView`, `parseRegions` | Un PDF dessiné avec les zones tracées par un serveur ; avec `ui.DocDesigner` et `ui.BlockTree`, un concepteur de documents — voir [Composants des pages](./page-kit.md#designer). | 19 |
| `upload`, `fetchFile`, `downloadFile`, `fileKind`, `sizeText` | Des fichiers envoyés à une fonction et un fichier qu'elle renvoie ; avec `ui.DropZone`, `ui.pickFiles` et `ui.FileViewer` — voir [Fichiers reçus et renvoyés par une fonction](#files). | 20 |

#### Versions 21 à 25 \{#page-contract-latest\}

| Champ | Fournit | Version |
|---|---|---|
| `rights(screen)` | Les droits de l'utilisateur connecté dans l'application, tels qu'un de ses écrans les lit — voir [plus bas](#page-rights). | 21 |
| `Kpi` avec `small` | Une carte chiffrée compacte, pour une rangée de cartes — voir les [Composants des pages](./page-kit.md#figures). | 22 |
| `askAssistant(question, { send })` | Une question posée à l'assistant depuis la page — voir [plus bas](#page-assistant). | 23 |
| `useOpen()` avec `{ replace: true }` | Une route ouverte à la place de la page, son onglet fermé — voir [plus bas](#page-tab). | 24 |
| `Diagram` avec `lines="picked"`, le `weight` d'une ligne, la carte d'un hôte | Le schéma d'une grande plateforme, lisible d'un coup d'œil — voir [plus bas](#page-diagram-large). | 25 |

Les composants partagés de `ui` (`StageStrip`, `NavList`, `Stats`, `TickCards`, `EnvironmentsEditor`…) s'ajoutent sans version propre : une page vérifie la présence d'un composant récent (`ui.TickCards`) avant de s'en servir.

#### Une page ouverte sur un objet \{#page-params\}

Les valeurs du lien d'une page lui parviennent : `/app/billing/invoice?doc=9012&kco=00001` donne `sdk.useParams()` → `{ doc: '9012', kco: '00001' }`. Chaque jeu de valeurs ouvre son propre onglet, intitulé d'après elles jusqu'à ce que la page le nomme (`useTitle`).

- **Depuis la ligne d'un écran.** Un écran dont la **Route de page** (`row_click_route`) vaut `/app/billing/invoice?doc={DOC}&kco={KCO}` ouvre la page sur la ligne cliquée. Qui peut lire l'écran peut ouvrir cette page : la lecture de l'écran donne aussi la permission de la page. Ce que la page lit par ses fonctions reste soumis à leur propre droit (`plugin:<fonction>`).
- **Depuis une entrée de menu.** Les **Valeurs fixes** (`params`) d'une entrée de type page deviennent les valeurs de son lien (`/app/billing/operations?view=jobs`) : plusieurs entrées partagent une même page, chacune l'ouvrant sur l'une de ses parties, chaque onglet porte le libellé de son entrée, et seule l'entrée ouverte est mise en évidence dans le menu — voir [Types d'éléments](../build/menus/item-types.md#app-page).
- **Comme accueil de l'application.** Une entrée de type page peut être la **Page d'accueil** de l'application (**Page d'accueil** aussi sur un connecteur API — dans les réglages du connecteur, voir [Faire d'un connecteur une application](../build/menus/make-connector-an-app.md)) : l'application s'ouvre sur cette page.

#### Ses textes \{#page-texts\}

`const t = sdk.useTexts('invoice')` remet à la page la section `[invoice]` des textes de son application — `plugins/<app>/locales/<code>.toml` — dans la langue choisie, chaque texte absent étant repris de l'anglais. La page est redessinée quand le lecteur change de langue. Le remplissage des variables comme `{n}` revient à la page.

```toml
# plugins/billing/locales/fr.toml
[invoice]
title = "Facture"
resend = "Renvoyer {n} facture(s)"
```

Une installation peut reformuler ces textes, ou ajouter une langue, dans son propre dossier `locales` — voir [Internationalisation → Les textes d'une application](./i18n.md#applications). Une page ne s'ouvre qu'une fois les textes de l'installation lus (cinq secondes au plus) : elle ne s'affiche jamais d'abord sans eux.

#### Son onglet \{#page-tab\}

| Hook | Effet |
|---|---|
| `useTitle(title)` | Nomme l'onglet d'après ce que la page affiche (une facture par son numéro) plutôt que d'après son entrée de menu ou les valeurs de son lien ; une page ouverte par-dessus une autre se nomme dans le fil d'Ariane. |
| `usePeriod(own?, basis?)` | La période de la page telle que l'utilisateur l'a laissée, conservée par utilisateur sur le serveur — elle le suit sur un autre navigateur. Sans choix de sa part : le réglage **S'ouvre sur** de l'entrée de menu de la page, à défaut la **Période par défaut (tableaux de bord)** de l'application, à défaut `own`. Renvoie `{ ready, preset, range, basis, set, setBasis }` : attendre `ready` avant de lire les chiffres. |
| `useDirtyGuard(dirty)` | La page contient des modifications non enregistrées : fermer son onglet, changer de langue ou d'environnement, ou recharger le navigateur demande d'abord confirmation, et l'onglet est signalé. |
| `useOpen()` avec `{ inline: true }` | Ouvre une page d'application **par-dessus** celle-ci, dans le même onglet, comme la navigation sur place d'un écran : la page d'origine reste telle qu'elle a été laissée, le fil d'Ariane permet d'y revenir. Sans `inline`, c'est le réglage **Les navigations s'ouvrent dans l'onglet courant** des [réglages de l'application](../build/settings-app.md#display) qui décide. |
| `useOpen()` avec `{ replace: true }` | Ouvre la route **à la place** de cette page, comme le bouton **Retour** : l'onglet de la page est fermé — pour une page ouverte par-dessus une autre, c'est cette navigation qui est refermée — puis la route s'ouvre. Une page de saisie enregistrée affiche ainsi ce qu'elle a créé (la page du nouvel enregistrement) au lieu de rester ouverte dans un onglet à part. |
| `useBack()` | Ferme une page ouverte par-dessus une autre et réaffiche celle-ci (après une suppression) ; `null` sur la page propre de l'onglet. |

#### L'assistant sur une page \{#page-assistant\}

`useAssistantContext('Cross Reference', { object: 'P4210', form: 'W4210A' })` transmet un titre et quelques faits en peu de mots — l'objet ouvert, l'onglet, un filtre, jamais de lignes. Les faits vides sont ignorés, les longs tronqués, 20 au plus. Le chat les affiche dans sa pastille habituelle, les joint à chaque question tant que cette page est à l'écran, et propose les questions de départ que l'application prévoit pour la page — déclarées comme celles d'un écran, sous le nom de la page (Liberty Next → Logique → IA, *Questions de départ par écran*, ou `[ai.<app>.screens.<page>]`).

`askAssistant('Pourquoi la facture 9012 a-t-elle été refusée ?')` ouvre le chat et envoie la question dans une nouvelle conversation — celle en cours reste dans l'historique du chat —, avec ce que la page a transmis à l'assistant, comme pour toute question. Avec `{ send: false }`, la question est placée dans la zone de saisie du chat, à compléter par l'utilisateur. La fonction renvoie `false` pour une question vide. Le bouton n'est à montrer qu'à qui peut utiliser le chat — `useCan()('ai:chat')` — ; sur une installation dont l'assistant est désactivé, le chat l'indique. Un écran offre le même bouton sans code : l'action *Demander à l'assistant* (`ask_assistant`).

#### Les droits de l'utilisateur dans l'application \{#page-rights\}

Une application qui gère ses propres droits — les actions qu'un utilisateur peut mener sur son serveur — les communique à ses écrans par une fonction (`rights_from`) ; `await rights('invoices')` donne à la page la même réponse : les clés accordées à l'utilisateur connecté (`['invoice.create', 'invoice.resend']`), lues comme les lit cet écran et gardées une minute sur le serveur, ou `null` quand elles n'ont pas pu être lues — rien de ce qui demande un droit n'est alors à proposer. Le serveur reste juge au moment où l'action s'exécute.

#### Un schéma \{#page-diagram\}

Pour représenter une plateforme ou un système, la fonction de l'application construit le modèle — des **groupes** (un niveau, dessiné en colonne, ou un hôte, dessiné en cadre dans son niveau), des **nœuds** (une carte dans un groupe : un type, un libellé, une seconde ligne, un état `ok` / `warn` / `down` / `unknown`, déclaré ou non, quelques badges) et des **liens** (d'une carte ou d'un cadre vers un autre, avec un libellé et l'*indice* sur lequel chacun repose) — puis le renvoie mis en page par `liberty.diagram.lay_out`, côté serveur. La page le dessine avec `<Diagram layout={answer.diagram} picked={id} onPick={(node) => …} words={{ ok, warn, down, unknown, undeclared }} />`, dans un conteneur qui a une hauteur : les niveaux en colonnes, une carte par élément avec son état, un contour en pointillés pour ce qui n'est pas déclaré, les liens sur leurs tracés, une légende, le zoom. Les mêmes coordonnées donnent l'image d'un rapport PDF : `liberty.diagram.render_svg` la dessine en couleurs d'impression, l'état sous forme de repère et de mot, chaque texte tronqué à la place disponible. Dans le PDF, une image placée sur une page en paysage occupe seule cette page : le titre écrit juste au-dessus l'y accompagne avec son numéro — la table des matières renvoie bien à cette page —, et le chapitre suivant commence sur une nouvelle page en portrait.

##### Une grande plateforme \{#page-diagram-large\}

Des dizaines de serveurs et des centaines de lignes masquent les cartes. Trois moyens gardent un tel schéma lisible :

- **Le volume d'une ligne.** Un lien peut porter un `weight` — des appels, des sessions. Sa ligne est alors d'autant plus épaisse que sa part dans la plus grande ligne du même indice est élevée, et pâle sous le cinquième de celle-ci ; au-delà de 15 lignes, seules les 8 plus grandes de chaque indice gardent leur libellé, les autres l'affichent quand l'une de leurs cartes est choisie. La page et le PDF les dessinent de la même façon (`liberty.diagram.line_styles`). Sans poids, toutes les lignes sont dessinées à l'identique.
- **Une carte par hôte.** `liberty.diagram.by_host(model)` donne le même schéma où chaque hôte devient une carte : ses cartes comptées par type (`1 application · 5 web`, avec les mots fournis par `kinds` dans le modèle), le pire de leurs états, et `members`, les cartes qu'elle remplace. Les lignes suivent : celles qui relient les deux mêmes hôtes sur le même indice n'en font plus qu'une, de poids égal à leur somme, avec pour libellé le total mis en forme par `totals` (`{n} calls`). `keep_open` désigne les hôtes qui restent dessinés en cadre.
- **Les lignes de la carte choisie.** `<Diagram lines="picked" … />` ne dessine aucune ligne tant qu'aucune carte n'est choisie, puis celles de la carte choisie.

#### Un fichier pour l'utilisateur \{#page-download\}

`download('/api/reports/<scope>/<id>/run', 'report.pdf', { format: 'pdf', params })` demande un fichier à une route du serveur — un rapport en PDF, un export — et l'enregistre sur le poste de l'utilisateur : avec un corps, la route est appelée en `POST`, sans corps en `GET`. Le fichier prend le nom donné par le serveur, à défaut celui passé en paramètre. Un refus revient sous la forme du message du serveur, que la page affiche. Les pages des applications l'utilisent pour leurs documents — le rapport de la plateforme, l'estimation OCI, le rapport hebdomadaire de montée de version.

#### Une réponse conservée \{#page-kept\}

Certaines pages lisent toute une plateforme, ou chaque utilisateur et chaque règle, avant de pouvoir s'afficher — et ce qu'elles montrent change quand une collecte s'exécute, pas pendant qu'on les regarde. Leur fonction peut alors être interrogée pour sa **réponse conservée** : `callKept('review:j_review', { … })` renvoie aussitôt ce que la fonction a répondu la dernière fois, avec `at` (le moment du calcul), `by` (un utilisateur, ou `job`), `ms` (la durée du calcul) et `fresh` (calculée par cet appel même). La page affiche ce moment : un chiffre ancien n'est jamais pris pour l'état présent. Sans réponse conservée, la fonction s'exécute, et sa réponse est conservée puis renvoyée.

`callKept(fn, params, true)` est la relecture que l'utilisateur demande depuis la page (un bouton *Relire*) : la fonction s'exécute aussitôt, quelle que soit sa durée, et sa réponse remplace la réponse conservée pour tout le monde.

- Une réponse est conservée par fonction, paramètres **et périmètre de données** : ce qu'a calculé un utilisateur doté d'un [périmètre de données](../build/secure/roles-and-permissions.md#data-scope) n'est jamais remis à un autre périmètre. La réponse d'une tâche — calculée sans périmètre — va aux utilisateurs qui n'en ont pas.
- Elle est aussi conservée par **environnement**, quand l'application s'appuie sur plusieurs bases : ce qui a été lu sur une base n'est jamais présenté pour une autre ; sans environnement choisi, la réponse est celle de la base principale.
- La permission `plugin:<référence>` est vérifiée avant toute lecture d'une réponse conservée.
- Seule une réponse qui est un objet est conservée.
- Une tâche prépare la réponse, pour que la première personne qui ouvre la page après la collecte de la nuit n'attende pas : l'étape `liberty.kept:j_keep` — voir [Étapes → Préparer une réponse conservée](../../nomaflow/steps.md#kept).
- Hors d'une page, `POST /api/plugins/run` accepte `kept: "use"` ou `kept: "refresh"` dans son corps, avec le même comportement.

#### L'environnement choisi \{#page-pool\}

Quand l'application s'appuie sur plusieurs bases, la page lit celle choisie sous la liste des applications, comme les écrans : les fonctions qu'elle appelle reçoivent leurs connecteurs placés sur cette base, et une page ouverte redémarre quand une autre base est choisie — voir [Un connecteur sur plusieurs bases](../connectors.md#pool-follows). `pool()` renvoie le nom de l'environnement choisi, `''` quand aucun ne l'est (la base principale des connecteurs). Le serveur en tient compte de lui-même : la page n'en a besoin que pour séparer ce qu'elle garde dans le navigateur, une lecture par environnement.

Une requête peut désigner un autre environnement que celui choisi : `api.get(path, { pool: 'jde_prod' })`, `api.post(path, body, { pool })` — `''` ou `null` pour la base principale des connecteurs. La cloche de Liberty lit ainsi les avis de chaque application, chacune dans l'environnement choisi pour elle.

#### La fiche d'un écran \{#page-record\}

`<Record app="crm" screen="customers" mode="add" values={{ COUNTRY: 'FR' }} onClose={…} onSaved={…} />` ajoute ou modifie un enregistrement par la fiche de l'écran — ses champs, ses règles par valeur, ses lookups, ses valeurs par défaut, son enregistrement et ses hooks — sans envoyer l'utilisateur sur l'écran. En `mode="add"`, la fiche s'ouvre sur `values` ; en `mode="edit"`, `values` porte les valeurs de clé de l'enregistrement : celui-ci est lu par l'écran puis ouvert (sans correspondance, la fiche s'ouvre sur `values`). Les valeurs se donnent par nom de colonne. L'entrée de menu de la page indique l'écran dans **Écrans utilisés par la page**, pour que ses utilisateurs reçoivent ce dont la fiche a besoin — voir [Une page livrée par une application](../build/menus/item-types.md#app-page).

#### L'import des écrans, un classeur \{#page-import\}

`<Import screens={[{ app: 'crm', screen: 'customers' }]} onClose={…} onSaved={(n) => …} />` ouvre depuis la page la [boîte d'import](../cookbook/bulk-import.md) des écrans de données : mêmes modes, même contrôle par les règles puis par la base, chaque ligne enregistrée par son écran. Pour un écran, la première feuille du fichier est lue ; pour plusieurs, un classeur avec une feuille par écran, retrouvée par son nom `sheet` (à défaut, l'identifiant de l'écran). `onSaved` reçoit le nombre de lignes enregistrées.

`workbook('customers-FR', [{ name: 'Customers', rows, columns }])` remet à l'utilisateur un fichier Excel de plusieurs feuilles ; `columns` donne les en-têtes dans l'ordre (par défaut, les clés des lignes). Une feuille qui porte le nom `sheet` d'un écran de `Import`, avec les noms de colonnes de l'écran en en-têtes, est exactement ce que cet import relit — un export à corriger puis à recharger.

---

## Sa carte et sa page dans la Vue d'ensemble \{#catalog\}

Une application se présente dans **Liberty Next → Vue d'ensemble** — sa carte sous *Applications disponibles* et [sa page](../studio.md#app-page) — par un catalogue livré avec son code, si bien qu'une application non installée a elle aussi sa page : `plugins/<app>/catalog/catalog.toml`, ses images dans le même dossier.

```toml
# plugins/billing/catalog/catalog.toml
pitch = "Invoices issued and followed, inside Liberty."
description = "A paragraph: what it is for, who uses it."
points = ["Invoices drafted, checked and sent", "Payments matched every night"]
needs = ["Its own PostgreSQL database, created at install", "Optional: an SMTP server, to send invoices by e-mail"]
liberty = "7.0.107"        # la plus ancienne version de Liberty Next sur laquelle elle fonctionne (facultatif)
installing = ""            # ce que fait l'installation, quand elle fait plus que d'habitude (facultatif)

[l.fr]
pitch = "Des factures émises et suivies, dans Liberty."
points = ["Factures préparées, contrôlées et envoyées", "Paiements rapprochés chaque nuit"]

[[pictures]]
file = "invoices.png"
caption = "Invoices: the list and the invoice open"
l = { fr = { caption = "Factures : la liste et la facture ouverte" } }
```

| Clé | Ce qu'affiche la page |
|---|---|
| `label` | Le nom de l'application, quand la livraison n'en donne pas. |
| `pitch` | Une ligne sur son usage — sur sa carte et en tête de sa page. |
| `description`, `points` | Un paragraphe, puis ce qu'elle apporte, en une courte liste. |
| `needs` | Ce qu'il lui faut en dehors de Liberty — ses bases, ses serveurs, ce qui est facultatif. La licence et la version de Liberty sont vérifiées par la page elle-même. |
| `liberty` | La plus ancienne version de Liberty Next sur laquelle elle fonctionne, comparée à celle en service. |
| `installing` | Ce que fait l'installation, quand elle va au-delà de l'ajout de sa configuration et de l'exécution de ses tâches d'installation (fichiers d'exemple, données de référence). |
| `pictures` | `file` (png, jpg ou webp, dans le dossier du catalogue) et `caption` ; la première sert de couverture à la carte. Seules les images listées sont servies. |
| `l.<lang>` | Les textes dans une autre langue, comme dans les autres fichiers de l'application ; un texte omis reprend celui de la première langue. |

Les chiffres — écrans, pages, entrées de menu, tableaux de bord, modèles de l'Explorateur, tâches, rôles prédéfinis, procédures de l'assistant, interfaces, connecteurs — ne se saisissent jamais : ils sont comptés dans la livraison. Une application sans catalogue a quand même sa carte et sa page, avec une couverture dessinée dans une couleur du thème.

---

## Tests \{#testing\}

Un plugin est du Python ordinaire : il se teste avec pytest, en passant des `connectors` et un `ctx` factices en arguments.

```python
from unittest.mock import AsyncMock, MagicMock
from billing.invoicing import reissue_drafts

async def test_dry_run_counts_only():
    billing = MagicMock(execute=AsyncMock(return_value=MagicMock(rows=[{"INVOICE_ID": 1}, {"INVOICE_ID": 2}])))
    connectors = MagicMock(sql=MagicMock(return_value=billing))
    result = await reissue_drafts(connectors=connectors, ctx=MagicMock(run_id="r1"), period="2026-05", dry_run=True)
    assert result.extras == {"matched": 2}
```

---

## Bonnes pratiques

- **Une fonction par étape.** Des fonctions courtes se suivent plus facilement dans l'historique des exécutions.
- **Annoter les paramètres** (`period: str`, `apps_id: int`) : les valeurs venues de l'interface sont converties, et une valeur erronée échoue clairement.
- **Appeler des requêtes nommées** par `connectors.sql(...)` plutôt que du SQL brut : la requête reste visible dans les Paramètres, et ses jetons comme les règles du dictionnaire s'appliquent.
- **Laisser remonter les exceptions.** Un `try / except: pass` transforme un échec en exécution réussie qui n'a rien fait.
- **Ranger les plugins avec la configuration des applications**, sous gestion de versions, pour qu'ils suivent les mêmes déploiements.

---

## Pour aller plus loin

- [Logique → Plugins](../build/plugins/overview.md) — les pages pas à pas.
- [Étapes](../../nomaflow/steps.md) — l'étape `python`.
- [Actions et cycle de vie](../build/screens/actions-and-lifecycle.md) — `call_plugin` depuis un écran.
