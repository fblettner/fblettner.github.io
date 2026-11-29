---
title: Plugins
description: "Le code spécifique qu'une application apporte à Liberty Next — emplacement des packages de plugins, appel d'une fonction module:fonction par une étape Nomaflow python, l'action call_plugin d'un écran ou un point d'accès d'API, arguments injectés (connectors, ctx, settings, changesets), interrogation des connecteurs et valeur de retour ; et les pages livrées par une application."
keywords: [Liberty Next, plugins, Python, callable, module:fonction, étape python, call_plugin, connectors, RunContext, StepResult, op_kwargs]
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
| Une **page** livrée par une application | Son `call(…)` — voir [plus bas](#pages). |

Les listes des éditeurs proposent les fonctions de premier niveau de `plugins/` dont le nom commence par `j_`, avec la première ligne de leur docstring ; un point d'accès ne peut désigner qu'une telle fonction.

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
| Ses propres paramètres (`period`, `dry_run`) | Les `op_kwargs` de l'étape, ou les `param_binds` de l'action. Les valeurs sont converties dans le type annoté (`int`, `bool`, dates…). |
| **`connectors`** | Injecté : tous les connecteurs SQL et API. Un connecteur SQL sur plusieurs bases arrive placé sur l'environnement du moment — le pool choisi sur la page, ou celui de la tâche et de son étape ; un pool qui n'appartient pas au connecteur le laisse sur sa base principale. Voir [Un connecteur sur plusieurs bases](../connectors.md#pool-follows). |
| **`ctx`** | Injecté pour une étape : le contexte de l'exécution — `run_id`, `job_id`, `trigger`, `prev_rows_affected`, `parent_chain`. |
| **`settings`** | Injecté : la configuration en cours. |
| **`changesets`** | Injecté pour une étape : le stockage des paquets de modifications. |

Un argument injecté n'est transmis que si la fonction le déclare nommément ou accepte `**kwargs` ; une valeur de même nom dans `op_kwargs` l'emporte.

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

## Les pages d'une application \{#pages\}

Un écran configuré, c'est une grille et une fiche. Ce qui n'est ni l'une ni l'autre — une structure à parcourir, un parcours guidé — une application le livre sous forme de **page** : un module JavaScript compilé par page, dans son dossier de plugins.

```text
plugins/
└── crm/
    └── pages/
        └── pipeline.js     ← s'ouvre sur /app/crm/pipeline
```

- Une entrée de menu de type `page` dont la cible est `/app/<app>/<page>` l'ouvre dans un onglet — voir [Types d'éléments](../build/menus/item-types.md#app-page).
- La permission est `page:<app>:<page>`, demandée aussi à l'entrée de menu ; l'éditeur de rôles la connaît.
- L'export par défaut du module est une fonction qui reçoit ce dont sont faites les pages du framework — React, les composants partagés, la grille partagée (recherche, filtres, tri, regroupement, colonnes, export, vues enregistrées), le client d'API, le thème, la langue de l'interface — et renvoie le composant à afficher. La page n'importe rien : elle a donc l'apparence du reste de l'application.
- La grille partagée (`Grid`) reçoit les colonnes et les lignes de la page. Avec une fonction `detail`, une ligne peut être dépliée : chaque ligne reçoit un chevron, et ce que renvoie la fonction s'affiche sous la ligne — les dépendances d'un objet, une liste imbriquée.
- `call('module:j_fonction', { … })` exécute une fonction de l'application et renvoie sa réponse ; l'appelant doit détenir `plugin:<cette référence>`.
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

#### L'assistant sur une page \{#page-assistant\}

`useAssistantContext('Cross Reference', { object: 'P4210', form: 'W4210A' })` transmet un titre et quelques faits en peu de mots — l'objet ouvert, l'onglet, un filtre, jamais de lignes. Les faits vides sont ignorés, les longs tronqués, 20 au plus. Le chat les affiche dans sa pastille habituelle, les joint à chaque question tant que cette page est à l'écran, et propose les questions de départ que l'application prévoit pour la page — déclarées comme celles d'un écran, sous le nom de la page (Liberty Next → Logique → IA, *Questions de départ par écran*, ou `[ai.<app>.screens.<page>]`).

#### Un schéma \{#page-diagram\}

Pour représenter une plateforme ou un système, la fonction de l'application construit le modèle — des **groupes** (un niveau, dessiné en colonne, ou un hôte, dessiné en cadre dans son niveau), des **nœuds** (une carte dans un groupe : un type, un libellé, une seconde ligne, un état `ok` / `warn` / `down` / `unknown`, déclaré ou non, quelques badges) et des **liens** (d'une carte ou d'un cadre vers un autre, avec un libellé et l'*indice* sur lequel chacun repose) — puis le renvoie mis en page par `liberty.diagram.lay_out`, côté serveur. La page le dessine avec `<Diagram layout={answer.diagram} picked={id} onPick={(node) => …} words={{ ok, warn, down, unknown, undeclared }} />`, dans un conteneur qui a une hauteur : les niveaux en colonnes, une carte par élément avec son état, un contour en pointillés pour ce qui n'est pas déclaré, les liens sur leurs tracés, une légende, le zoom. Les mêmes coordonnées donnent l'image d'un rapport PDF : `liberty.diagram.render_svg` la dessine en couleurs d'impression, l'état sous forme de repère et de mot, chaque texte tronqué à la place disponible. Dans le PDF, une image placée sur une page en paysage occupe seule cette page : le titre écrit juste au-dessus l'y accompagne avec son numéro — la table des matières renvoie bien à cette page —, et le chapitre suivant commence sur une nouvelle page en portrait.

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

#### La fiche d'un écran \{#page-record\}

`<Record app="crm" screen="customers" mode="add" values={{ COUNTRY: 'FR' }} onClose={…} onSaved={…} />` ajoute ou modifie un enregistrement par la fiche de l'écran — ses champs, ses règles par valeur, ses lookups, ses valeurs par défaut, son enregistrement et ses hooks — sans envoyer l'utilisateur sur l'écran. En `mode="add"`, la fiche s'ouvre sur `values` ; en `mode="edit"`, `values` porte les valeurs de clé de l'enregistrement : celui-ci est lu par l'écran puis ouvert (sans correspondance, la fiche s'ouvre sur `values`). Les valeurs se donnent par nom de colonne. L'entrée de menu de la page indique l'écran dans **Screens the page works through**, pour que ses utilisateurs reçoivent ce dont la fiche a besoin — voir [Une page livrée par une application](../build/menus/item-types.md#app-page).

#### L'import des écrans, un classeur \{#page-import\}

`<Import screens={[{ app: 'crm', screen: 'customers' }]} onClose={…} onSaved={(n) => …} />` ouvre depuis la page la [boîte d'import](../cookbook/bulk-import.md) des écrans de données : mêmes modes, même contrôle par les règles puis par la base, chaque ligne enregistrée par son écran. Pour un écran, la première feuille du fichier est lue ; pour plusieurs, un classeur avec une feuille par écran, retrouvée par son nom `sheet` (à défaut, l'identifiant de l'écran). `onSaved` reçoit le nombre de lignes enregistrées.

`workbook('customers-FR', [{ name: 'Customers', rows, columns }])` remet à l'utilisateur un fichier Excel de plusieurs feuilles ; `columns` donne les en-têtes dans l'ordre (par défaut, les clés des lignes). Une feuille qui porte le nom `sheet` d'un écran de `Import`, avec les noms de colonnes de l'écran en en-têtes, est exactement ce que cet import relit — un export à corriger puis à recharger.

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
