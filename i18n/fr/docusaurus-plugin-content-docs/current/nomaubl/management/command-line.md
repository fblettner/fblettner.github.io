---
title: Ligne de commande
description: "Interface en ligne de commande de NomaUBL — contrôle de service via nomaubl.sh, modes directs du JAR (install, serve, xml, ubl, fetch-import, fetch-status, fetch-single, fetch-all, extract) avec chaque argument et option détaillé."
keywords: [NomaUBL, ligne de commande, CLI, nomaubl.sh, java -jar, install, serve, xml, ubl, fetch-import, fetch-status, fetch-single, fetch-all, extract, ordonnanceur, JD Edwards, SAP, NetSuite, ERP personnalisé]
---

# Ligne de commande

NomaUBL fournit une **interface en ligne de commande** complète qui reproduit toutes les actions opérationnelles disponibles dans l'interface web — installer un environnement, démarrer le serveur HTTP, lancer un traitement XML ou UBL, interroger la Plateforme Agréée, extraire depuis JD Edwards. La CLI est le mode recommandé pour les **installations système**, les **intégrations cron / ordonnanceur**, les **pipelines CI** et tout **environnement headless** sans accès web.

La CLI fonctionne quel que soit le système source — JD Edwards, SAP, NetSuite ou ERP personnalisé — sauf pour quelques sous-commandes spécifiques à JD Edwards (`extract`, sources `bip` / `ftp` de `fetch-single` / `fetch-all`).

---

## Deux modes d'invocation

NomaUBL propose deux couches équivalentes — un **wrapper de contrôle de service** (`nomaubl.sh`) et les **modes directs du JAR** (`java -jar nomaubl.jar -…`). Le wrapper résout le fichier de configuration depuis un *nom d'environnement* court et ajoute les opérations `start` / `stop` / `restart` / `status` / `log` au-dessus du JAR.

<svg viewBox="0 0 1000 320" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="cli-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#4a9eff"/></marker>
    <marker id="cli-arrow-dim" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="cli-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.18"/><stop offset="100%" stopColor="#4a9eff" stopOpacity="0.04"/></linearGradient>
    <linearGradient id="cli-g-blue-strong" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.28"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.08"/></linearGradient>
    <linearGradient id="cli-g-slate" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#94a3b8" stopOpacity="0.14"/><stop offset="100%" stopColor="#64748b" stopOpacity="0.04"/></linearGradient>
  </defs>
  <rect x="40" y="20" width="200" height="60" rx="10" fill="url(#cli-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="140" y="44" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">👤 Opérateur</text>
  <text x="140" y="64" fill="currentColor" fontSize="11" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">cron · CI · interactif</text>
  <rect x="320" y="120" width="280" height="160" rx="14" fill="url(#cli-g-blue-strong)" stroke="#4a9eff" strokeWidth="2"/>
  <text x="460" y="150" fill="#4a9eff" fontSize="14" fontWeight="800" textAnchor="middle" fontFamily="ui-monospace, monospace">🛠 nomaubl.sh</text>
  <text x="460" y="172" fill="currentColor" fontSize="11" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.85">wrapper par environnement</text>
  <line x1="345" y1="190" x2="575" y2="190" stroke="#4a9eff" strokeOpacity="0.3" strokeWidth="1"/>
  <text x="460" y="210" fill="currentColor" fontSize="11" fontWeight="600" textAnchor="middle" fontFamily="ui-monospace, monospace">start · stop · restart</text>
  <text x="460" y="228" fill="currentColor" fontSize="11" fontWeight="600" textAnchor="middle" fontFamily="ui-monospace, monospace">status · log</text>
  <text x="460" y="252" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.7">+ formes courtes des modes JAR</text>
  <rect x="680" y="20" width="280" height="280" rx="14" fill="url(#cli-g-blue)" stroke="#4a9eff" strokeWidth="1.5"/>
  <text x="820" y="50" fill="#4a9eff" fontSize="14" fontWeight="800" textAnchor="middle" fontFamily="ui-monospace, monospace">☕ java -jar nomaubl.jar</text>
  <text x="820" y="72" fill="currentColor" fontSize="11" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.85">modes directs — arguments complets</text>
  <line x1="705" y1="92" x2="935" y2="92" stroke="#4a9eff" strokeOpacity="0.3" strokeWidth="1"/>
  <text x="820" y="116" fill="currentColor" fontSize="11" fontWeight="600" textAnchor="middle" fontFamily="ui-monospace, monospace">-install · -serve</text>
  <text x="820" y="135" fill="currentColor" fontSize="11" fontWeight="600" textAnchor="middle" fontFamily="ui-monospace, monospace">-process</text>
  <text x="820" y="154" fill="currentColor" fontSize="11" fontWeight="600" textAnchor="middle" fontFamily="ui-monospace, monospace">-fetch-import · -fetch-status</text>
  <text x="820" y="173" fill="currentColor" fontSize="11" fontWeight="600" textAnchor="middle" fontFamily="ui-monospace, monospace">-fetch-single · -fetch-all</text>
  <text x="820" y="192" fill="currentColor" fontSize="11" fontWeight="600" textAnchor="middle" fontFamily="ui-monospace, monospace">-extract</text>
  <path d="M 140 80 L 140 200 L 320 200" stroke="#4a9eff" strokeWidth="1.5" fill="none" markerEnd="url(#cli-arrow)"/>
  <line x1="600" y1="200" x2="680" y2="200" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#cli-arrow)"/>
  <text x="640" y="190" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="ui-monospace, monospace">résout config</text>
  <path d="M 240 50 L 680 50" stroke="#94a3b8" strokeWidth="1.2" strokeDasharray="5 4" fill="none" markerEnd="url(#cli-arrow-dim)"/>
  <text x="460" y="42" fill="#94a3b8" fontSize="9" fontWeight="600" textAnchor="middle" fontFamily="ui-monospace, monospace">direct</text>
</svg>

| Couche | Quand l'utiliser |
|---|---|
| **`nomaubl.sh`** *(wrapper)* | Exploitation au quotidien sur un serveur hébergeant un ou plusieurs environnements. Gère un fichier PID par instance, prend le **nom d'environnement** au lieu du chemin de configuration complet, propose `start` / `stop` / `restart` / `status` / `log`. |
| **`java -jar nomaubl.jar`** *(direct)* | Déploiement de NomaUBL en conteneur, intégration à un pipeline CI, ou tout contexte qui gère déjà le cycle de vie du processus. Prend le **chemin absolu** vers `config.json`. |

Le wrapper résout sa configuration depuis `<script_dir>/<env>/config/config.json` — autrement dit, le JAR se trouve à côté d'un ou plusieurs répertoires d'environnement, chacun avec un `config/config.json`.

---

## Contrôle de service avec `nomaubl.sh`

Disposer le JAR et un environnement par instance de service, puis piloter chaque instance via son nom court :

<div style={{border: '1px solid rgba(255,255,255,0.1)', borderRadius: '10px', padding: '16px', margin: '20px 0', background: 'rgba(255,255,255,0.02)', fontFamily: 'monospace', fontSize: '12px', lineHeight: '1.7'}}>
  <div style={{opacity: 0.6, marginBottom: '6px'}}>/opt/nomaubl/</div>
  <div style={{paddingLeft: '14px', borderLeft: '1px solid rgba(255,255,255,0.08)', marginLeft: '6px'}}>
    <div>📦 <b>nomaubl.jar</b></div>
    <div>🛠 <b>nomaubl.sh</b></div>
    <div>📂 fonts/ &nbsp;<span style={{opacity: 0.5}}>· partagé</span></div>
    <div>📂 images/ &nbsp;<span style={{opacity: 0.5}}>· partagé</span></div>
    <div>📂 demo/ &nbsp;<span style={{opacity: 0.5, color: '#4a9eff'}}>· environnement</span></div>
    <div style={{paddingLeft: '20px', opacity: 0.85}}>📂 config/ → config.json, xdo.cfg, …</div>
    <div style={{paddingLeft: '20px', opacity: 0.85}}>📂 input/, process/, ubl/, single/, …</div>
    <div>📂 uat/ &nbsp;<span style={{opacity: 0.5, color: '#4a9eff'}}>· environnement</span></div>
    <div>📂 prod/ &nbsp;<span style={{opacity: 0.5, color: '#4a9eff'}}>· environnement</span></div>
  </div>
</div>

| Sous-commande | Effet |
|---|---|
| **`start <env> [port]`** | Lance `java -jar nomaubl.jar -serve <env>/config/config.json <port>` en tâche de fond. Port par défaut : `8090`. Le PID est stocké dans `nomaubl-<env>.pid` ; stdout / stderr sont ajoutés à `nomaubl-<env>.log`. Refuse de démarrer si le fichier PID désigne un processus actif. |
| **`stop <env>`** | Envoie `SIGTERM` au PID enregistré ; attend jusqu'à 10 s, puis `SIGKILL` si le processus est encore actif. Nettoie le fichier PID. |
| **`restart <env> [port]`** | Raccourci : `stop` puis `start`. |
| **`status [env]`** | Avec un nom d'environnement, indique `running` (avec PID) ou `not running`. Sans argument, parcourt tous les `nomaubl-*.pid` et affiche l'état de chaque instance — et purge les PID obsolètes correspondant à des processus disparus. |
| **`log <env>`** | Suivi en continu du fichier journal (`tail -f nomaubl-<env>.log`). |
| **`hub …`** | Plusieurs environnements derrière une seule adresse — voir [`hub`](#hub). |
| **`upgrade <env>`** | Mise à jour de bout en bout d'un environnement existant vers le JAR en place. Voir [`upgrade`](#upgrade) plus bas. |
| **`backfill-vat <env> <dateDebut> <dateFin>`** | Reconstruit la table des détails TVA (`F564234`) pour chaque facture émise entre `dateDebut` et `dateFin` à partir du document UBL déjà conservé sur chaque en-tête. Voir [`backfill-vat`](#backfill-vat) plus bas. |

### Formes courtes des modes du JAR \{#short-forms\}

Au-delà du contrôle de service, le wrapper propose des **formes courtes** des modes de traitement et de synchronisation du JAR :

| Commande wrapper | Équivalent JAR |
|---|---|
| `nomaubl.sh process <env> <template> <fichier\|rép> [type] [options]` | `java -jar nomaubl.jar -process <env>/config/config.json <template> <fichier\|rép> [type] [options]` |
| `nomaubl.sh fetch-import <env>` | `java -jar nomaubl.jar -fetch-import <env>/config/config.json` |
| `nomaubl.sh fetch-status <env>` | `java -jar nomaubl.jar -fetch-status <env>/config/config.json` |
| `nomaubl.sh fetch-single <env> <template> <source> <args…> [type] [options]` | `java -jar nomaubl.jar -fetch-single …` |
| `nomaubl.sh fetch-all <env> <template> <source> [type] [options]` | `java -jar nomaubl.jar -fetch-all …` |
| `nomaubl.sh extract <env> <jobNumber> [options]` | `java -jar nomaubl.jar -extract <env>/config/config.json <jobNumber> [options]` |
| `nomaubl.sh pdf2xml <input.pdf> <output.xml> [<manifest.xml>]` | `java -jar nomaubl.jar -pdf2xml <input.pdf> <output.xml> [<manifest.xml>]` |
| `nomaubl.sh install <targetDir>` | `java -jar nomaubl.jar -install <targetDir>` |
| `nomaubl.sh reprocess <env> [--full] [--verbose]` | `java -jar nomaubl.jar -reprocess <env>/config/config.json [--full] [--verbose]` — voir [`-reprocess`](#reprocess). |
| `nomaubl.sh watch-folders <env> [--folder N] [--since <date>] [--until <date>] [--file <name>] [--replace\|--no-replace] [--dry-run] [--no-process]` | `-watch-folders` — voir [`watch-folders`](#watch-folders). |
| `nomaubl.sh fetch-received <env>` | `-fetch-received` — récupère les factures reçues des fournisseurs via la PA. |
| `nomaubl.sh send-waiting <env> [--delay <ms>] [--parallel <n>]` | `-send-waiting` — envoie à la PA toutes les factures retenues pour vérification. |
| `nomaubl.sh status-integrity <env> [--lookback <days>] [--since <ISO>] [--until <ISO>] [--company <kco>] [--apply] [--notify]` | `-status-integrity` — compare les événements de la plateforme au cycle de vie enregistré ; `--apply` ajoute ceux qui manquent. |
| `nomaubl.sh status-order-check <env> [--apply]` | `-status-order-check` — détecte les événements du cycle de vie dans le désordre ; `--apply` les remet en séquence. |
| `nomaubl.sh ereporting-status <env>` | `-ereporting-status` — demande à la plateforme le sort des e-reportings déposés — voir [plus bas](#cdar). |
| `nomaubl.sh cdar-payments <env> [--since yyyy-MM-dd] [--dry-run] [--no-send]` | `-cdar-payments` — règlements lus dans l'ERP, transmis en 212 *Encaissée* / 211 *Paiement transmis* — voir [plus bas](#cdar). |
| `nomaubl.sh cdar-status <env>` | `-cdar-status` — demande à la plateforme le sort des statuts transmis — voir [plus bas](#cdar). |
| `nomaubl.sh purge <env> [--dry-run]` | `-purge` — purge de rétention (journal de traitement, exécutions de tâches, erreurs, notifications). |
| `nomaubl.sh audit <env> [--from <yyyy-MM-dd> --to <yyyy-MM-dd>] [--format md\|pdf] [--out <file>]` | `-audit` — [rapport d'audit](../application/reports/audit-report.md) d'une période (par défaut le mois précédent). |
| `nomaubl.sh report <env> [--lang fr\|en] [--format md\|pdf] [--out <file>]` | `-report` — [rapport de mise en œuvre](../application/reports/implementation-report.md) de l'instance. |
| `nomaubl.sh techreport <env> [--lang fr\|en] [--format md\|pdf] [--out <file>]` | `-techreport` — [rapport technique](../application/reports/technical-report.md) de la version. |
| `nomaubl.sh validate-ddl <env>` | `-validate-ddl` — compare le DDL livré au schéma en place. |
| `nomaubl.sh demo <env> [--invoices N] [--months N] [--seed N] [--reset]` | `-demo` — [corpus de démonstration](../installation/demo-corpus.md), instances de démonstration uniquement. |
| `nomaubl.sh pdf-manifest <input.pdf> <output.manifest.xml>` | `-pdf-manifest` — manifeste de départ construit à partir d'un PDF JD Edwards. |

Le reste de la page détaille chacun des modes directs du JAR.

### `nomaubl.conf` — réglages du serveur à côté du wrapper \{#nomaubl-conf\}

`nomaubl.sh` lit un fichier **`nomaubl.conf`** facultatif placé dans le même dossier. Il porte les réglages propres au serveur : `nomaubl.sh` n'est ainsi jamais modifié et peut être remplacé lors d'une mise à jour (la mise à jour ne remplace pas le script : copier le nouveau `nomaubl.sh` à côté du jar).

| Variable | Défaut | Usage |
|---|---|---|
| `JAVA_OPTS` | vide | Options JVM transmises à chaque appel Java (mémoire, emplacement de la clé maître…). |
| `JAVA_COMMAND` | `java` | Exécutable Java à lancer. |
| `DEFAULT_PORT` | `8090` | Port de `start` / `restart` quand aucun n'est indiqué. |
| `ENV_HOME` | le dossier du script | Dossier qui contient les environnements, avec leurs fichiers PID et leurs journaux. Un chemin relatif part du dossier du script. |

```bash title="nomaubl.conf"
JAVA_OPTS="-Xmx4g -Dnomaubl.master.key.file=/etc/nomaubl/master.key"
DEFAULT_PORT=8090
```

Dans `JAVA_OPTS`, `%ENV%` désigne l'environnement indiqué sur la ligne de commande et `%ENV_HOME%` le dossier des environnements — une clé maître par environnement en une seule ligne :

```bash title="nomaubl.conf"
ENV_HOME="/srv/nomaubl-envs"
JAVA_OPTS="-Dnomaubl.master.key.file=%ENV_HOME%/%ENV%/.nomaubl/master.key"
```

Une commande sans environnement (`pdf2xml`, `install`…) écarte l'option qui cite `%ENV%`. `nomaubl.conf`, `ENV_HOME` et ces deux variables sont propres à `nomaubl.sh` (Linux / macOS).

### `JAVA_OPTS` — passer des options JVM via le wrapper

Les deux wrappers (`nomaubl.sh`, `nomaubl.cmd`) lisent une variable **`JAVA_OPTS`** — pour `nomaubl.sh`, la renseigner dans [`nomaubl.conf`](#nomaubl-conf) plutôt que dans le script. Tout ce qu'elle contient est transmis à chaque invocation `java -jar` du wrapper — `start`, `process`, `upgrade`, `fetch-*`, `extract`, `install`. Cela permet d'appliquer des options JVM communes au site sans toucher aux lignes de commande du wrapper.

```bash title="nomaubl.sh (en-tête du fichier)"
# Options JVM transmises à chaque invocation java. Défaut : vide.
JAVA_OPTS=""
```

```cmd title="nomaubl.cmd (en-tête du fichier)"
:: Options JVM transmises à chaque invocation java. Défaut : vide.
set "JAVA_OPTS="
```

L'usage le plus fréquent est de fixer la **clé maîtresse de chiffrement** à un emplacement fixe hors du profil utilisateur — généralement le même chemin sur tous les environnements d'un hôte :

```bash
JAVA_OPTS="-Dnomaubl.master.key.file=/etc/nomaubl/master.key"
```

Ce réglage résiste à un redémarrage utilisateur, à un changement de compte de service et à un nettoyage des `~/.nomaubl-*` ; le fichier système devient le point de référence unique quel que soit le compte OS qui exécute la JVM. La même option fonctionne sous systemd (à placer dans la ligne `Environment=` du fichier d'unité) et sous Windows NSSM (via `nssm set NomaUBL-<env> AppEnvironmentExtra`).

Autres cas courants :

| Option | Usage |
|---|---|
| `-Xmx8g` | Augmenter le tas JVM au-delà de la valeur par défaut pour les gros batchs. |
| `-Dnomaubl.debug.timing=true` | Afficher les durées par étape même quand `--no-debug` les masquerait. |
| `-Dfile.encoding=UTF-8` | Forcer UTF-8 sur les plates-formes où la valeur JVM par défaut diffère (rare, mais observé sous Windows Server). |
| `-Djava.io.tmpdir=/var/tmp/nomaubl` | Déplacer le répertoire temporaire hors de `/tmp` en cas de pression mémoire. |

`JAVA_OPTS` n'apparaît pas dans la bannière `--help` — c'est un réglage exploitation, pas une option de ligne de commande.

---

## `hub` — plusieurs environnements derrière une seule adresse \{#hub\}

`nomaubl.sh hub` présente un choix d'environnement et sert chaque environnement sous son propre chemin (`/<environnement>/`), avec un écran d'administration. Description complète : [Hub](../installation/hub.md).

| Sous-commande | Effet |
|---|---|
| **`hub start [port]`** | Démarre le hub en arrière-plan — port indiqué, sinon celui du dernier démarrage, sinon `DEFAULT_PORT`. Les environnements réglés pour démarrer avec le hub démarrent avec lui. |
| **`hub stop`** | Arrête le hub et les environnements qu'il a démarrés. |
| **`hub restart [port]`** | Arrête puis redémarre — après l'installation d'une nouvelle version. |
| **`hub status`** | Démarré ou non, PID et port. |
| **`hub token`** | Affiche un nouveau jeton d'administration ; le serveur n'en garde que l'empreinte. |
| **`hub log`** | Suit `nomaubl-hub.log`. |

Le hub lit le même `nomaubl.conf` que les autres commandes : `ENV_HOME` désigne le dossier de ses environnements, et `JAVA_OPTS` — `%ENV%` et `%ENV_HOME%` remplacés pour chaque environnement — est transmis à chaque environnement qu'il démarre. Un environnement démarré par le hub apparaît démarré dans `nomaubl.sh status`, et `nomaubl.sh start` refuse d'en lancer une seconde copie : le démarrer, l'arrêter et le mettre à jour depuis l'administration du hub.

### Plusieurs serveurs — `--every-server` \{#every-server\}

Quand **Run the jobs on one server only** est activé ([Global → Several servers](../configuration/system/global.md#several-servers)), `-fetch-import`, `-fetch-status`, `-fetch-received`, `-ereporting`, `-ereporting-status`, `-cdar-payments`, `-cdar-status`, `-watch-folders`, `-send-waiting` et `-fetch-all` ne s'exécutent que sur le serveur qui exécute les traitements ; ailleurs, ils indiquent ce serveur et s'arrêtent sans rien faire. La même ligne cron peut donc figurer sur chaque serveur. `--every-server` force l'exécution, pour des dossiers propres à chaque serveur :

```bash
./nomaubl.sh watch-folders prod --every-server
./nomaubl.sh fetch-import prod --every-server
```

`-process` n'est jamais retenu.

---

## `upgrade <env>` — faire évoluer un environnement existant \{#upgrade\}

Mise à jour de bout en bout d'un environnement existant vers le JAR en place. Remplacer `nomaubl.jar` à côté du wrapper, lancer `./nomaubl.sh upgrade <env>`, et le wrapper enchaîne toutes les étapes — cycle de vie du service, schéma de base, données de référence, XSL framework, XSL par document — puis dépose un rapport complet sous `${appHome}/upgrade-reports/`. Les mappings client et la configuration client sont conservés à l'identique tout au long du processus.

```bash
./nomaubl.sh upgrade prod                              # détection automatique de la version actuelle
./nomaubl.sh upgrade prod --from-version 2026.05.20    # forcer la version de départ manuellement
```

### `--from-version` — version de départ manuelle

Par défaut, la mise à jour lit la version installée dans la table d'historique des mises à jour et applique toutes les migrations dont la version cible est **strictement supérieure** à celle qui s'y trouve. Cela couvre tous les environnements passés par `nomaubl.sh upgrade` depuis l'ajout de cette table.

Pour les environnements **patchés à la main** par anticipation — typiquement quand un correctif a été appliqué directement chez un client entre deux livraisons officielles —, la détection automatique peut sous-estimer ce qui est réellement en place sur disque, et la mise à jour rejouerait des migrations déjà absorbées par le client. L'option `--from-version <X.Y.Z>` court-circuite la détection : seules les migrations dont la version cible est strictement supérieure à `<X.Y.Z>` sont appliquées.

```bash
./nomaubl.sh upgrade prod --from-version 2026.05.20    # ignorer tout jusqu'à 2026.05.20 inclus
```

| Détail | Contenu |
|---|---|
| **Format** | `AAAA.MM.PP` (par ex. `2026.05.20`) — la chaîne de version de la livraison sur laquelle se trouve l'installation. |
| **Comparaison** | Stricte `>` — `--from-version 2026.05.20` applique toutes les migrations dont la cible est `2026.05.21` ou ultérieure. |
| **Périmètre** | Schéma de base, données de référence et XSL framework sont filtrés par la version de départ. La XSL par document est toujours refusionnée (la fusion est ré-exécutable sans effet sur les balises client déjà appliquées). |
| **Rapport** | Le rapport de mise à jour consigne la version de départ fournie dans son en-tête, afin que les audits voient quelle version a servi de point de départ. |

<svg viewBox="0 0 1000 380" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="upg-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#4a9eff"/></marker>
    <linearGradient id="upg-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
  </defs>
  <rect x="40" y="40" width="920" height="320" rx="14" fill="url(#upg-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="60" y="68" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">./nomaubl.sh upgrade prod — les étapes dans l'ordre</text>
  <line x1="40" y1="84" x2="960" y2="84" stroke="#1f2937" strokeWidth="1"/>

  <rect x="60" y="100" width="200" height="60" rx="10" fill="rgba(255,159,10,0.08)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="160" y="124" fill="#fb923c" fontSize="10" fontWeight="700" textAnchor="middle" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">1 · ARRÊT &amp; SAUVEGARDE</text>
  <text x="160" y="140" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">SIGTERM, 10 s de délai</text>
  <text x="160" y="154" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">snapshot — 5 dernières conservées</text>

  <rect x="280" y="100" width="200" height="60" rx="10" fill="rgba(74,158,255,0.08)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="380" y="124" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">2 · BASE DE DONNÉES</text>
  <text x="380" y="140" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">application des deltas</text>
  <text x="380" y="154" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">depuis la version installée</text>

  <rect x="500" y="100" width="200" height="60" rx="10" fill="rgba(74,158,255,0.08)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="600" y="124" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">3 · DONNÉES DE RÉFÉRENCE</text>
  <text x="600" y="140" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">fusion des nouvelles entrées</text>
  <text x="600" y="154" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">conservation des surcharges client</text>

  <rect x="720" y="100" width="220" height="60" rx="10" fill="rgba(74,158,255,0.08)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="830" y="124" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">4 · XSL FRAMEWORK</text>
  <text x="830" y="140" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">rafraîchissement ubl-common</text>
  <text x="830" y="154" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Schematron, XSD</text>

  <line x1="160" y1="170" x2="160" y2="200" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#upg-arrow)"/>
  <line x1="380" y1="170" x2="380" y2="200" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#upg-arrow)"/>
  <line x1="600" y1="170" x2="600" y2="200" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#upg-arrow)"/>
  <line x1="830" y1="170" x2="830" y2="200" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#upg-arrow)"/>

  <rect x="60" y="210" width="420" height="60" rx="10" fill="rgba(192,132,252,0.08)" stroke="rgba(192,132,252,0.40)" strokeWidth="1"/>
  <text x="270" y="234" fill="#c084fc" fontSize="10" fontWeight="700" textAnchor="middle" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">5 · XSL PAR DOCUMENT — RÉÉCRITURE AVEC FUSION</text>
  <text x="270" y="250" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">valeurs TAG_* conservées · bloc NOMAUBL_OVERRIDES conservé</text>
  <text x="270" y="264" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">nouveaux TAGs ajoutés par défaut · TAGs supprimés conservés et signalés</text>

  <rect x="500" y="210" width="440" height="60" rx="10" fill="rgba(34,197,94,0.10)" stroke="rgba(34,197,94,0.40)" strokeWidth="1"/>
  <text x="720" y="234" fill="#22c55e" fontSize="10" fontWeight="700" textAnchor="middle" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">6 · RAPPORT &amp; REDÉMARRAGE</text>
  <text x="720" y="250" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">${`{appHome}`}/upgrade-reports/upgrade-AAAAMMJJ-HHmmss.md</text>
  <text x="720" y="264" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">redémarrage du service · état visible dans Historique des mises à jour</text>

  <line x1="270" y1="280" x2="270" y2="310" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#upg-arrow)"/>
  <text x="290" y="298" fill="#94a3b8" fontSize="9" fontStyle="italic" fontFamily="system-ui, sans-serif">arrêt à la première erreur — service à l'arrêt, snapshot toujours sur disque</text>
</svg>

### Le détail étape par étape

| # | Étape | Action | Ce qui reste intact |
|---|---|---|---|
| 1 | **Arrêt & sauvegarde** | Arrêt du service via `SIGTERM` (10 s de délai), copie de `config/` + `template/` + `ubl/` + `nomaubl.jar` dans `snapshots/<timestamp>/`. Les 5 dernières sauvegardes sont conservées, les plus anciennes sont supprimées. | — |
| 2 | **Base de données** | Lecture de la version installée depuis la table d'historique des mises à jour, application des deltas de schéma de toutes les versions intermédiaires (ré-exécutable sans risque — relancer la mise à jour ne refait rien la seconde fois). | Les tables d'exploitation (`F564231`, lignes de cycle de vie…) — seuls les ajouts et renommages de colonnes / index / tables s'appliquent. |
| 3 | **Données de référence** | Fusion des nouvelles entrées livrées avec le JAR dans les templates système (statuts, types de document, codes devises, codes d'action, etc.). | Toutes les entrées déjà présentes côté client, y compris celles renommées ou enrichies. |
| 4 | **XSL framework** | Rafraîchissement de `ubl-common.xsl`, des packs de règles Schematron et du jeu de XSD à la version embarquée dans le JAR. Ces fichiers ne sont pas modifiables côté client. | Le dossier `framework/` est intégralement remplacé — rien de spécifique client à cet endroit. |
| 5 | **XSL par document** | Pour chaque `template/<nom>/<nom>.xsl`, le wrapper réécrit un fichier neuf à partir du template de référence, puis ré-injecte toutes les valeurs `TAG_*` saisies par le client ainsi que le bloc `NOMAUBL_OVERRIDES_START`…`NOMAUBL_OVERRIDES_END` en fin de fichier. Les **nouveaux TAGs** introduits par la mise à jour arrivent avec leur valeur par défaut de référence — à compléter ensuite si besoin. Les **TAGs supprimés** de la référence sont conservés côté client, marqués d'un commentaire `<!-- removed in <version> -->` pour qu'ils ne passent pas inaperçus. | Valeurs `TAG_*` client · bloc de surcharges client · ressources RTF / images / xml d'exemple par document. |
| 6 | **Rapport & redémarrage** | Écriture du rapport `${appHome}/upgrade-reports/upgrade-<timestamp>.md` avec le résultat de chaque étape (TAGs ajoutés / conservés / signalés par document, changements de schéma appliqués, deltas de données de référence) et redémarrage du service via la commande `start` du wrapper. | — |

Si une étape échoue, la mise à jour s'arrête là. La sauvegarde reste sur disque : un retour arrière manuel se fait par `cp -r snapshots/<timestamp>/* env/` puis `./nomaubl.sh start <env>`. La tentative suivante reprend à l'étape échouée — les étapes déjà réussies ne sont pas rejouées.

### Paramètres → Historique des mises à jour

Chaque installation, mise à jour et migration effectuée sur l'environnement est listée sous **Paramètres → Historique des mises à jour**. Cliquer une ligne ouvre le rapport complet dans le panneau de droite — même contenu que le fichier déposé sous `${appHome}/upgrade-reports/`. La liste est en lecture seule, rien n'y est rejouable.

### Diagnostics

En cas d'incident, l'en-tête du rapport indique le **répertoire d'environnement résolu** et l'**URL JDBC** : une erreur d'hôte ou de chemin se repère immédiatement. Les échecs de connexion remontent l'intégralité de la chaîne de causes — `NoRouteToHost`, `Connection refused`, échec d'authentification, etc., au lieu d'un *connection attempt failed* peu parlant. Au démarrage, le chemin du fichier de clé maître utilisé pour déchiffrer les valeurs sensibles est tracé ; si la page de licence signale *restricted* parce que le fichier de clé a changé, le message d'erreur pointe directement sur la résolution de la clé maître.

---

## `backfill-vat <env> <dateDebut> <dateFin>` — reconstruire les détails TVA d'une période passée \{#backfill-vat\}

Reconstruit la **table des détails TVA** (`F564234`) pour chaque facture émise entre `dateDebut` et `dateFin`, à partir du document UBL déjà conservé sur l'en-tête de chaque facture. Deux cas d'usage :

- **Juste après avoir activé *Enregistrer les détails TVA*** sous *Paramètres → Connecteurs → db-nomaubl → Tables*. Seules les factures insérées à partir de ce moment-là enregistrent leurs détails dans `F564234`. La commande met à jour les périodes passées pour que la page [Déclaration de TVA](../application/vat-declaration.md) puisse les servir.
- **À chaque fois qu'une reconstruction propre est nécessaire**, par exemple après une corruption détectée sur les détails d'une période.

```bash
./nomaubl.sh backfill-vat prod 2026-04-01 2026-04-30
```

| Argument | Description |
|---|---|
| **`env`** | Nom d'environnement — le même que celui utilisé par `start`, `stop`, etc. Le wrapper résout la configuration depuis `<env>/config/config.json`. |
| **`dateDebut`** | **Date d'émission** la plus ancienne à reconstruire, au format `AAAA-MM-JJ`. Bornes incluses. |
| **`dateFin`** | **Date d'émission** la plus récente à reconstruire, au format `AAAA-MM-JJ`. Bornes incluses. |

### Ce que fait la commande

Pour chaque en-tête de facture dans la fenêtre, le wrapper relit le document UBL conservé à côté de l'en-tête et réinsère les lignes de TVA par taux dans `F564234`. La fenêtre est appliquée à la **date d'émission** de la facture — les dates passées en argument correspondent donc à celles du filtre de période de la page Déclaration de TVA.

La commande peut être **relancée sans risque sur la même période**, sans créer de doublons — les lignes de détail existantes d'une facture sont supprimées avant la reconstruction, ce qui empêche toute collision avec des données obsolètes. Les en-têtes sans document UBL sont signalés dans le récapitulatif et ignorés.

### Sortie

Un récapitulatif s'affiche sur stdout à la fin de la commande :

```text
backfill-vat — date d'émission 2026-04-01 → 2026-04-30
  factures parcourues    12 481
  reconstruites (UBL)    12 476
  ignorées (sans UBL)         5
  lignes insérées dans F564234  41 902
  durée                    18.4 s
```

Le switch *Enregistrer les détails TVA* n'a **pas** besoin d'être activé pour que `backfill-vat` fonctionne — la commande écrit toujours dans `F564234`. Le switch ne gouverne que ce qui se passe à l'insertion des nouvelles factures.

---

## `watch-folders <env>` — récupérer les dossiers surveillés \{#watch-folders\}

Lance la récupération des [dossiers surveillés](./watched-folders.md) en ligne de commande — la même exécution que le bouton *Scan and process* de l'éditeur et que le job de lot planifié avec la source *Watched folders*.

```bash
./nomaubl.sh watch-folders <env> [--folder N] [--since <date>] [--until <date>] [--file <name>] [--replace|--no-replace] [--dry-run] [--no-process]
```

| Option | Effet |
|---|---|
| **`--folder <N>`** | Seulement la ligne de dossier `N` ; sans elle, tous les dossiers configurés. |
| **`--since <date>`** | Date de début — seule, élargit la fenêtre de chaque dossier pour cette exécution (rattrapage d'historique) (`yyyy-MM-dd` ou ISO). |
| **`--until <date>`** | Date de fin — une date `yyyy-MM-dd` vaut jusqu'à la fin de la journée : `--since J --until J` prend donc une journée. |
| **`--file <name>`** | Seulement ce fichier dans chaque dossier — un nom ou un motif, sans chemin, qui correspond aussi au motif du dossier ; quelle que soit sa date, sauf si `--since` / `--until` sont précisés. |
| **`--replace`** / **`--no-replace`** | Mode remplacement pour cette exécution, à la place du réglage de chaque dossier : les fichiers déjà traités sont repris, ou écartés. `--file X --replace` retraite `X` même s'il a déjà été traité. |
| **`--dry-run`** | Liste ce qui serait converti et traité, sans rien modifier. |
| **`--no-process`** | Convertit et dépose les fichiers dans les répertoires d'entrée des modèles, sans lancer de lot. |

`--until` ou `--file` en fait une [exécution de rattrapage](./watched-folders.md#catch-up) : la date de dernier scan reste inchangée et les fichiers déjà traités restent écartés, sauf en mode remplacement. Rien de ce qui est passé en ligne de commande n'est enregistré.

```bash
# Un PDF manquant, déposé le 25 novembre, retraité même s'il a déjà été pris
./nomaubl.sh watch-folders prod --folder 1 --since 2026-11-25 --until 2026-11-25 --file 'R42565_00123.pdf' --replace
```

---

## `-help` — bannière d'aide

Affiche la bannière d'aide intégrée et termine. Reconnu sous `-help`, `--help` ou `-h`. Lancer le JAR sans argument produit le même résultat.

```bash
java -jar nomaubl.jar -help
```

---

## `-install <targetDir>` — installation d'un environnement

Provisionne un **environnement** NomaUBL sous `targetDir` et les **ressources partagées** (polices, images) un niveau au-dessus. Préserve les fichiers de configuration (`config.json`, `xdo.cfg`, `config-documents.json`, `config-lists.json`) quand ils existent déjà. Relancer l'installation sur un environnement existant est sans risque — seuls la structure de répertoires et le framework XSL embarqué sont rafraîchis.

| Argument | Description |
|---|---|
| **`targetDir`** | Chemin de l'environnement à créer. Le répertoire désigné **est** l'environnement (par ex. `/opt/nomaubl/demo`) ; son **parent** reçoit les répertoires partagés `fonts/` et `images/`. Créé s'il n'existe pas. |

**Arborescence produite**

```text
parent/                        ← partagé entre environnements
  fonts/                       ← polices copiées depuis le JAR
  images/                      ← laissé vide pour les visuels projet
targetDir/                     ← un environnement
  burst/    config/    input/
  process/  single/   subtmpl/
  template/ ubl/      xslt/    .versions/
```

**Fichiers de configuration installés sous `targetDir/config/`**

| Fichier | Source | Comportement |
|---|---|---|
| `config.json` | `config/config-template.json` (dans le JAR) | `appHome` résolu en chemin absolu du parent ; `envName` résolu au nom du répertoire `targetDir`. Tous les autres chemins conservent leurs jetons `%APP_HOME%` / `%ENV%`, résolus à l'exécution. |
| `xdo.cfg` | `config/xdo.cfg` (dans le JAR) | `%APP_HOME%` et `%ENV%` substitués par leurs valeurs absolues — Oracle XDO ne résout pas les jetons. |
| `config-documents.json` | `config/config-template-documents.json` | Copié tel quel. |
| `config-lists.json` | `config/config-template-lists.json` | Copié tel quel. |

**Exemple**

```bash
java -jar nomaubl.jar -install /opt/nomaubl/demo
# → crée /opt/nomaubl/demo (env) + /opt/nomaubl/{fonts,images} (partagé)
```

---

## `-serve <configFile> [port]` — serveur HTTP embarqué

Démarre le serveur HTTP embarqué (interface web + API REST) et l'**ordonnanceur de tâches** intégré. Le processus reste actif jusqu'à interruption ; les threads HttpServer étant des threads démon, `Thread.currentThread().join()` maintient la JVM en vie.

| Argument | Description |
|---|---|
| **`configFile`** | Chemin absolu vers `config.json`. |
| **`port`** | Port TCP (défaut `8080`). |

L'ordonnanceur exécute les tâches de la page [Tâches planifiées](../sync/scheduled-jobs/overview.md) — relevés de la plateforme, cycle d'e-reporting, règlements, lots, synthèses, renvois, contrôles du cycle de vie et purge de rétention —, chacune selon l'intervalle ou l'heure quotidienne réglés dans son éditeur.

**Exemple**

```bash
java -jar nomaubl.jar -serve /opt/nomaubl/demo/config/config.json 8090
# → serveur HTTP sur :8090 + ordonnanceur piloté par les propriétés globales
```

---

## `-process` — point d'entrée unique de traitement

Traite un (ou plusieurs) fichier source contre un document — ou appelle un connecteur SQL / REST quand le `source` du modèle vaut `Connecteur`. Le pipeline est sélectionné par la propriété `source` du modèle (`XML` pour les spools XML qui nécessitent une transformation XSL, `UBL` pour les factures UBL 2.1 déjà formées, `Connecteur` pour les appels en direct à une requête SQL ou un endpoint REST).

```text
-process <configFile> <template> <fichier|répertoire|---> [type] [--param clé=valeur …] [--verbose] [--replace] [--no-send] [--no-db] [--validate] [--send] [--no-debug]
```

| Argument | Description |
|---|---|
| **`configFile`** | Chemin absolu vers `config.json`. |
| **`template`** | Nom du document (par ex. `invoices`, `credit_notes`). La propriété `source` du modèle pilote le pipeline — voir [Documents](./documents.md). |
| **`fichier \| répertoire \| ---`** | Un fichier source ou un répertoire de fichiers source. Pour un modèle **XML**, le fichier est attendu sous `<dirInput>/<fichier>.xml` quand l'extension est omise. Pour un modèle **UBL**, le chemin peut être absolu ou relatif à `<dirInput>/ubl/`. Sur un répertoire, chaque fichier correspondant est traité par ordre alphabétique. Pour un modèle **Connecteur**, passer `---` (trois tirets) à la place du chemin — la source est le connecteur, pas un fichier. |
| **`type`** | Modèles XML uniquement — type de traitement (`AUTO` \| `SINGLE` \| `BURST` \| `UBL`). Ignoré sur les modèles UBL et Connecteur. |

**Types de traitement** *(source XML uniquement)*

| Valeur | Effet |
|---|---|
| **`AUTO`** | Résolution du type par document via la configuration *Document Types*. Défaut pour les spools qui mélangent plusieurs types de document. |
| **`SINGLE`** | Un PDF par fichier source — modèles monodocument. |
| **`BURST`** | Découpage de la source sur `burstKey`, traitement en parallèle (`numProc`). |
| **`UBL`** | UBL uniquement — produit du UBL 2.1, sans PDF. |

**Options** — sans ordre imposé, peuvent suivre le type :

| Option | Effet | S'applique à |
|---|---|---|
| `--param clé=valeur` | Transmet une valeur aux paramètres du connecteur. Répétable — une fois par paramètre déclaré. Mêmes noms que les champs du formulaire affiché sur *Traitement → Traiter un document* quand le modèle utilise un connecteur. | Connecteur |
| `--verbose` | Affiche les messages de traitement par fichier sur stdout. | tous |
| `--replace` | Purge les cinq tables UBL pour `(doc, dct, kco)` avant ré-import. | tous |
| `--no-send` | N'envoie pas à la Plateforme Agréée. | tous |
| `--no-db` | N'écrit pas en base (implique `--no-send`). | XML |
| `--no-validate` | Ne valide pas l'UBL — utilisé par la réimpression du retraitement, où la facture électronique enregistrée reste la référence. | XML |
| `--repair` | Reconstruit les tables facture (en-tête, lignes, TVA, validation) d'un document dont l'archive et l'historique de statuts sont intacts — archive et historique inchangés, aucun événement de cycle de vie, statut d'en-tête repris du dernier événement réel de l'historique, aucun envoi. Voir [Traitement de document → Réparation](../processing/document.md#reparation). | tous |
| `--input-dir <dir>` | Exécute le lot sur un autre dossier que le répertoire d'entrée du modèle — utilisé par le retraitement groupé, qui dépose les sources dans un dossier de travail. | XML |
| `--validate` | XSD + Schematron seulement — pas d'insertion BDD, pas de dépôt PA. | UBL |
| `--send` | Force le dépôt PA, en surcharge du paramètre par défaut. Une source UBL envoie le fichier ; les sources XML, PDF et connecteur envoient chaque document comme si son type de document indiquait `F`. | tous |
| `--no-debug` | Ignore les durées par étape (parse, validation, insertion en base, envoi PA) journalisées par défaut à chaque exécution. À utiliser sur les batchs nocturnes volumineux quand la surcharge par étape n'apporte rien dans les logs. | tous |

**Exemples**

```bash
# Modèle XML — spool JDE, routage AUTO
java -jar nomaubl.jar -process /opt/nomaubl/demo/config/config.json \
                      invoices INV-2026-001 AUTO --verbose --replace

# Modèle UBL — valider chaque fichier d'un répertoire, sans BDD ni PA
java -jar nomaubl.jar -process /opt/nomaubl/demo/config/config.json \
                      ubl-invoices /opt/nomaubl/demo/ubl/ --validate

# Modèle Connecteur — récupérer en-tête + lignes via une requête SQL, sans timings de debug
java -jar nomaubl.jar -process /opt/nomaubl/demo/config/config.json \
                      invoices-sql --- \
                      --param customer=00001234 --param docNumber=2026000125 \
                      --no-debug
```

---

## `-reprocess` — retraiter les factures concernées \{#reprocess\}

```bash
java -jar nomaubl.jar -reprocess <configFile> [--full] [--verbose]
```

Sans option, réimprime toutes les factures **déposées non transmises** (`200` `NON_TRANSMISE`) d'un modèle avec *Allow reprocess* — sorties régénérées depuis la source archivée, sans modification en base ni envoi. Avec **`--full`**, retraite en totalité toutes les factures **en échec de validation** (`9905`) d'un modèle avec *Allow full reprocess* : enrichissement interrogé de nouveau, UBL régénéré, validé et envoyé selon les réglages, historique conservé. Les deux modes lancent un lot par modèle — voir [Documents → Sortie](./documents.md) pour les deux réglages du modèle et les [règles de retraitement](../application/invoices.md#resend-reprocess-rules).

La sortie affiche le début (`REPROCESS ** START : N invoice(s), B batch(es), R not eligible`), chaque lot (`STAGE`, puis `DONE : X OK, Y failed`) et le résultat (`END`, `ALL`), ainsi que les seules erreurs et alertes du traitement. **`--verbose`** affiche toutes les lignes du traitement. La commande se termine avec le code `0` si aucune facture n'a échoué, `1` sinon. L'écran Retraitement de l'interface affiche toujours le journal complet en direct.

---

## `-fetch-import` et `-fetch-status` — passes de synchronisation

Deux relevés en lecture seule auprès de la Plateforme Agréée — en général confiés aux tâches *Import plateforme* et *Récupération des statuts* des [Tâches planifiées](../sync/scheduled-jobs/overview.md) plutôt que lancés à la main.

| Mode | Effet |
|---|---|
| **`-fetch-import <configFile>`** | Réinterroge la PA pour les factures en statut `9906 — Attente import PA`. Les factures qui ont été ingérées entre-temps voient leur cycle de vie progresser. |
| **`-fetch-status <configFile>`** | Récupère le cycle de vie de toutes les factures actives et ajoute les nouveaux événements (badges de statut, motifs de rejet, actions attendues) — même traitement que la tâche [Récupération des statuts](../sync/retrieve-statuses.md). |

```bash
java -jar nomaubl.jar -fetch-import /opt/nomaubl/demo/config/config.json
java -jar nomaubl.jar -fetch-status /opt/nomaubl/demo/config/config.json
```

---

## `-fetch-received` — récupérer les factures fournisseur depuis la PA

Passe côté réception : demander à la PA la liste des factures adressées à l'opérateur depuis la dernière exécution, télécharger chaque UBL non encore vu et la faire passer par le pipeline UBL existant. Équivalent de la source *Reçues de la plateforme* de [Documents à traiter](../sync/fetch-input.md).

```text
-fetch-received <configFile> [--since YYYY-MM-DD] [--verbose]
```

| Argument / option | Description |
|---|---|
| **`configFile`** | Chemin absolu vers `config.json`. |
| **`--since YYYY-MM-DD`** | Date d'émission la plus ancienne à considérer. Par défaut, l'horodatage de la dernière exécution réussie enregistré dans le modèle *global* (`lastFetchReceivedAt`). |
| **`--verbose`** | Affiche les messages par document sur stdout — pratique au premier lancement pour voir combien d'UBL ont été téléchargés et quelles décisions de déduplication ont été prises. |

Le handler appelle deux tâches du connecteur API sur le modèle PA configuré :

| Tâche | Rôle |
|---|---|
| **`fetch-received-list`** | Renvoie la liste des références de factures reçues (UUID PA + métadonnées fournisseur) depuis le curseur. |
| **`fetch-received`** | Télécharge un UBL par UUID PA. |

La déduplication est faite par UUID PA contre les lignes F564231 existantes, donc relancer l'import est sans risque — les factures déjà importées sont simplement ignorées. Le pipeline de traitement s'appuie sur le document dont la `direction = R` correspond au flux entrant (le modèle livré `received-ubl` par défaut).

Pour la planifier, donner un intervalle en minutes à la tâche *Factures reçues* des [Tâches planifiées](../sync/scheduled-jobs/overview.md) (`0` = arrêtée) — le même ordonnanceur `-serve` que pour l'import plateforme et la récupération des statuts.

```bash
# Exécution manuelle — tout récupérer depuis le dernier curseur
java -jar nomaubl.jar -fetch-received /opt/nomaubl/demo/config/config.json --verbose

# Exécution manuelle — rattrapage depuis une date donnée
java -jar nomaubl.jar -fetch-received /opt/nomaubl/demo/config/config.json \
                      --since 2026-04-01
```

---

## `-send-waiting` — envoyer à la PA les factures retenues pour revue \{#send-waiting\}

Envoie à la Plateforme Agréée toutes les factures **retenues pour revue** (type de document sur l'indicateur d'envoi `W` — *En attente*) — l'équivalent en ligne de commande du bouton **Tout envoyer** de la carte *En attente de revue* du [Tableau de bord IT](../application/tech-dashboard.md#waiting-for-review), pour planifier la libération hors du serveur web.

```bash
java -jar nomaubl.jar -send-waiting /opt/nomaubl/demo/config/config.json [--parallel N] [--delay MS]
```

| Option | Effet |
|---|---|
| **`--parallel <N>`** | Nombre de factures envoyées à la fois. Défaut : les *Bulk Send* workers de [`global → Job defaults`](../configuration/system/global.md#bulk-send) ; `1` envoie en séquentiel. |
| **`--delay <ms>`** | Pause entre deux appels par travailleur (défaut : le délai *Bulk Send*). |

Le code de sortie reflète les échecs : un ordonnanceur peut ainsi détecter une exécution qui n'a pas pleinement abouti.

---

## `-status-integrity` et `-status-order-check` — contrôles du cycle de vie \{#status-checks\}

Les deux contrôles de maintenance du cycle de vie — les mêmes réparations que les contrôles du menu [Intégrité](../sync/retrieve-statuses.md#integrity-checks) et les tâches planifiées de [contrôle du cycle de vie](../sync/scheduled-jobs/lifecycle-checks.md) — s'exécutent en CLI pour un cron hors serveur web.

```bash
# Contrôle d'intégrité — compléter les statuts PA manqués par l'interrogation
java -jar nomaubl.jar -status-integrity /opt/nomaubl/demo/config/config.json [--lookback N] [--since YYYY-MM-DD] [--until <ISO>] [--company <kco>] [--apply] [--notify]

# Contrôle d'ordre — réordonner les événements enregistrés dans le désordre
java -jar nomaubl.jar -status-order-check /opt/nomaubl/demo/config/config.json [--apply]
```

| Option | Effet |
|---|---|
| **`--lookback <N>`** | Fenêtre d'intégrité en jours (exclusive avec `--since`). |
| **`--since <YYYY-MM-DD>`** | Date de début de la fenêtre d'intégrité. |
| **`--until <ISO>`** | Fin de la fenêtre d'intégrité — date ou horodatage ; vide = maintenant. |
| **`--company <kco>`** | Limite le contrôle d'intégrité à une société : seul son connecteur de statuts est interrogé et seules ses factures sont recherchées. |
| **`--apply`** | Applique les réparations ; sans elle, rapport seul (simulation). |
| **`--notify`** | Déclenche les règles de notification sur les transitions complétées (intégrité seulement). |

Les deux réparations respectent l'ordre chronologique et peuvent être relancées sans risque : sur un cycle de vie déjà propre, elles ne changent rien. Le contrôle d'intégrité journalise sa progression (pages récupérées, événements comparés par tranche de mille, synthèse finale).

---

## `-ereporting-status`, `-cdar-payments` et `-cdar-status` — accusés de réception et règlements \{#cdar\}

Trois relevés auprès de la plateforme, exécutés par les tâches planifiées *Accusés de réception e-reporting*, *Paiements encaissés (212)* et *Accusés de réception des statuts (CDAR)* des [Tâches planifiées](../sync/scheduled-jobs/overview.md), et en ligne de commande pour un cron hors du serveur web.

```bash
# E-reportings déposés : accepté → Déposé, refusé → Échec d'import PA avec le motif de la plateforme
java -jar nomaubl.jar -ereporting-status /opt/nomaubl/demo/config/config.json

# Règlements → un 212 Encaissée par règlement reçu (et un 211 Paiement transmis par règlement fournisseur, s'il est paramétré)
java -jar nomaubl.jar -cdar-payments /opt/nomaubl/demo/config/config.json [--since yyyy-MM-dd] [--dry-run] [--no-send]

# Statuts transmis : acceptés, ou refusés avec le motif de la plateforme
java -jar nomaubl.jar -cdar-status /opt/nomaubl/demo/config/config.json
```

| Mode / option | Effet |
|---|---|
| **`-ereporting-status`** | Demande à la plateforme, par le point d'accès `report-status` du connecteur d'e-reporting, ce que sont devenus les e-reportings déposés et pas encore acquittés — voir [E-reporting](../application/ereporting.md). |
| **`-cdar-payments`** | Lit les règlements dans la source réglée dans *E-invoicing › Status* (par défaut les 30 derniers jours), construit et contrôle un message de statut (CDAR) par règlement, puis envoie ceux qui sont prêts par le point d'accès `cdar-import` — voir [Statuts transmis](../sync/statuses-sent.md). |
| **`--since <yyyy-MM-dd>`** | Les règlements à partir de cette date, au lieu du nombre de jours réglé. |
| **`--dry-run`** | Construit et contrôle les messages ; rien n'est enregistré ni envoyé. |
| **`--no-send`** | Enregistre les messages sans les envoyer. |
| **`-cdar-status`** | Demande à la plateforme, par le point d'accès `cdar-status`, ce que sont devenus les statuts transmis et pas encore acquittés : *Accepté*, ou *Refusé* avec le motif de la plateforme. |

Comme les autres relevés, les trois attendent le serveur qui exécute les tâches quand plusieurs serveurs partagent la base ([`--every-server`](#every-server)).

---

## Exécutions enregistrées dans l'historique des tâches \{#job-runs\}

Les options de tâche — `-fetch-import`, `-fetch-status`, `-fetch-received`, `-ereporting`, `-ereporting-status`, `-cdar-payments`, `-cdar-status`, `-watch-folders`, `-status-integrity`, `-status-order-check`, `-send-waiting` et `-purge` — enregistrent leur exécution dans le journal d'exécution, comme le planificateur en mode serveur : une ligne de début, puis une ligne de fin ou d'erreur avec la durée. Une interrogation lancée par un cron hors du serveur web apparaît donc dans l'historique des exécutions des [Tâches planifiées](../sync/scheduled-jobs/overview.md), sous la tâche `cli:<option>`, et une exécution en échec dans la vue [Anomalies](../application/diagnostics/failures.md) du Diagnostic.

---

## `-report` — rapport d'implémentation \{#report\}

Produit le [rapport d'implémentation](../application/reports/implementation-report.md) de l'instance — le même document que l'onglet *Rapport d'implémentation* de la page Rapports — pour une exécution par script ou pour le conserver avec une version.

```bash
java -jar nomaubl.jar -report /opt/nomaubl/demo/config/config.json [--lang fr|en] [--format md|pdf] [--out <fichier>] [--date <libellé>] [--keys] [--sections a,b,...]
```

| Option | Effet |
|---|---|
| **`--lang fr\|en`** | Langue du rapport. Par défaut `fr`. |
| **`--format md\|pdf`** | Markdown (par défaut) ou PDF. |
| **`--out <fichier>`** | Fichier produit. Par défaut `nomaubl-implementation-<langue>.md` (ou `.pdf`) dans le dossier courant. |
| **`--date <libellé>`** | Libellé imprimé en couverture (par exemple `Mise en service V2`) ; vide = date du jour. |
| **`--keys`** | Affiche la clé de configuration à côté du libellé de chaque réglage. |
| **`--sections <ids>`** | Sections séparées par des virgules : `context`, `architecture`, `guide`, `templates`, `ubl`, `platform`, `operations`, `security`, `reference`, `appendixConfig`, `appendixApi`. Par défaut : les neuf premières. |

Les secrets sont masqués, comme dans l'application.

---

## `-audit` — rapport d'audit d'une période \{#audit\}

Produit le [rapport d'audit](../application/reports/audit-report.md) d'une période — le même document que l'onglet *Rapport d'audit* de la page Rapports.

```bash
java -jar nomaubl.jar -audit /opt/nomaubl/demo/config/config.json [--from <aaaa-MM-jj> --to <aaaa-MM-jj>] [--basis issue|update] [--kco a,b] [--direction I|R] [--lang fr|en] [--format md|pdf] [--out <fichier>] [--date <libellé>] [--sections a,b,...] [--integrity]
```

| Option | Effet |
|---|---|
| **`--from` / `--to`** | La période, en dates ISO. Par défaut : le mois précédent. |
| **`--basis issue\|update`** | Date de référence : date d'émission (BT-2, par défaut) ou dernière activité. |
| **`--kco <a,b>`** | Sociétés retenues ; par défaut : toutes. |
| **`--direction I\|R`** | `I` émises, `R` reçues ; par défaut : les deux. |
| **`--lang`**, **`--format`**, **`--out`**, **`--date`** | Comme pour `-report`. Fichier par défaut : `nomaubl-audit-<langue>.md` (ou `.pdf`) dans le dossier courant. |
| **`--sections <ids>`** | Sections séparées par des virgules : `summary`, `volumes`, `status`, `backlog`, `lifecycle`, `errors`, `operations`, `checks`. Par défaut : toutes. |
| **`--integrity`** | Exécute aussi les [contrôles d'intégrité](../configuration/system/integrity-reports.md) configurés sur la période et en ajoute les résultats. |

Un cron mensuel lancé le premier jour du mois produit le rapport du mois écoulé, sans date à passer.

---

## `-techreport` — rapport technique \{#techreport\}

Produit le [rapport technique](../application/reports/technical-report.md) de la version — la documentation développeur tirée des analyses du code embarquées à la construction.

```bash
java -jar nomaubl.jar -techreport /opt/nomaubl/demo/config/config.json [--lang fr|en] [--format md|pdf] [--out <fichier>] [--date <libellé>] [--sections a,b,...] [--api-detail] [--snippets]
```

| Option | Effet |
|---|---|
| **`--lang`**, **`--format`**, **`--out`**, **`--date`** | Comme pour `-report`. Fichier par défaut : `nomaubl-technical-<langue>.md` (ou `.pdf`) dans le dossier courant. |
| **`--sections <ids>`** | Sections séparées par des virgules : `scope`, `architecture`, `data`, `flows`, `configuration`, `statuses`, `impact`, `api`, `cli`, `build`, `appendix`. Par défaut : toutes. |
| **`--api-detail`** | Détaille chaque opération de l'API (description et paramètres). |
| **`--snippets`** | Ajoute les extraits de code en annexe. |

---

## `-demo` — corpus de démonstration \{#demo\}

Remplit une instance de démonstration avec des factures fictives traitées par les vraies chaînes, puis conduit leurs cycles de vie datés, sans envoi à une plateforme. Demande **Demo instance = Y** dans les paramètres globaux — voir [Corpus de démonstration](../installation/demo-corpus.md).

```bash
java -jar nomaubl.jar -demo /opt/nomaubl/demo/config/config.json [--seed N] [--invoices 300] [--companies 5] [--customers 30] [--from aaaa-MM] [--months 6] [--sources ubl,jde,pdf,recv] [--out <dossier>] [--reset] [--no-process] [--no-lifecycle]
```

`--reset` retire tout ce que la démonstration a créé. Les options sont décrites sur la page [Corpus de démonstration](../installation/demo-corpus.md#en-ligne-de-commande).

---

## `-purge` — purge de rétention \{#purge\}

Exécute la [purge de rétention](../sync/scheduled-jobs/overview.md#retention) — la tâche que le serveur lance toutes les 24 heures — pour les sites qui la scriptent : lignes par fichier, durées des étapes et exécutions des tâches du journal des traitements, erreurs de validation des factures terminées, notifications. Le nombre de jours conservés par table vient de [`global → Job defaults → Retention`](../configuration/system/global.md#retention) ; vide ou `0` conserve tout (valeur par défaut).

```bash
java -jar nomaubl.jar -purge /opt/nomaubl/demo/config/config.json [--dry-run]
```

| Option | Effet |
|---|---|
| **`--dry-run`** | Compte les lignes qui seraient supprimées, sans rien supprimer. |

Chaque table affiche une ligne avec son nombre de lignes, puis une ligne de synthèse.

:::note[Pas de commande dans le wrapper]
`nomaubl.sh` ne propose pas de commande `report`, `audit`, `techreport`, `demo` ou `purge` : ces options se lancent avec `java -jar nomaubl.jar`, depuis le dossier de l'environnement.
:::

---

## `-fetch-single` — extraire un document, puis le traiter

Équivalent de la page *Processing → Extraction et traitement*. Extrait un document d'un canal source, dépose le fichier résultant dans `dirInput` (modèle XML) ou `<dirInput>/ubl/` (modèle UBL), puis lance immédiatement le pipeline correspondant. Le choix XML ou UBL est **déduit de la propriété `source` du modèle** — l'argument `processType` disparaît.

```text
-fetch-single <configFile> <template> <source> <sourceArgs…> [<type>] [options…]
```

| Argument | Description |
|---|---|
| **`configFile`** | Chemin absolu vers `config.json`. |
| **`template`** | Nom du document. Sa propriété `source` choisit le pipeline (XML ou UBL). |
| **`source`** | Canal d'extraction — voir le tableau ci-dessous. |
| **`sourceArgs`** | Arguments propres au canal. |
| **`type`** | Type de traitement pour les modèles XML (`AUTO` \| `SINGLE` \| `BURST` \| `UBL`). Ignoré sur les modèles UBL. |

**Canaux d'extraction**

| Source | Arguments | Description |
|---|---|---|
| **`archive <doc> <dct> <kco>`** | Numéro de document, type de document, code société. | Récupère depuis le répertoire d'archive JDE. |
| **`ftp <report> <version> <language> <job>`** | Code rapport, version, langue, numéro de job JDE. | Téléchargement par FTP / SFTP. |
| **`bip <jobNumber>`** ou **`bip <jobNumber>-<entrée>`** | Numéro de job JDE BIP, seul ou suivi du numéro de job de la définition d'état (`RJRPDJBNBR`) d'un déclenchement d'un état exécuté en sous-système. Le numéro seul reprend toutes ses entrées. | Lecture depuis la BIP Print Queue (`F95630` / `F95631`). |

**Options**

| Option | Effet |
|---|---|
| `--verbose` `--replace` `--no-send` | Identiques à `-process`. |
| `--validate` `--send` | Modèles UBL uniquement. |
| `--input` *(défaut)* `--output` `--both` | Mode d'extraction BIP — XML d'entrée, documents de sortie ou les deux. |

**Exemples**

```bash
# Modèle XML — extraction depuis l'archive, routage AUTO
java -jar nomaubl.jar -fetch-single /opt/nomaubl/demo/config/config.json \
                      invoices archive 12345 RI 00070 AUTO --verbose

# Modèle UBL — extraction d'un job BIP, validation seule
java -jar nomaubl.jar -fetch-single /opt/nomaubl/demo/config/config.json \
                      ubl-invoices bip 19 --validate
```

---

## `-fetch-all` — extraction et traitement par lots

Équivalent de [Documents à traiter](../sync/fetch-input.md). Extrait **tous** les documents à traiter d'une source, puis les traite. Le choix XML / UBL est déduit du modèle — pas d'argument `processType`. Code de retour `1` si au moins un document a échoué.

```text
-fetch-all <configFile> <template> <source> [<type>] [options…]
```

| Argument | Description |
|---|---|
| **`source`** | `directory` — parcourt `dirInput` (modèle XML) ou `dirInput/ubl` (modèle UBL) pour rechercher les fichiers prêts à traiter. <br/>`bip` — récupère tous les nouveaux jobs BIP dont le numéro est supérieur à `lastBipJobNumber` (enregistré dans le template *global* après chaque exécution réussie). |

Pour chaque job `bip`, le wrapper résout le **template par job** depuis les filtres BIP s'ils en définissent un ; sinon, utilise l'argument `template` de la CLI. Après une exécution réussie, `lastBipJobNumber` dans `config.json` prend le plus grand numéro traité — au passage suivant, seuls les nouveaux jobs sont repris. Un état exécuté en sous-système garde un seul numéro de job : ses déclenchements suivants sont récupérés par le lot planifié, pas par cette commande.

En mode `bip`, `-fetch-all` tient aussi compte du champ **Fenêtre BIP (jours)** (*Paramètres → Global → Traitement par lot*). Quand un nombre de jours y est indiqué, seuls les jobs modifiés sur cette période sont repris, en plus du suivi par `lastBipJobNumber` ; c'est utile à la première installation ou après une longue interruption, pour ne pas reparcourir tout l'historique.

**Exemples**

```bash
# Traite chaque XML en attente dans le répertoire d'entrée
java -jar nomaubl.jar -fetch-all /opt/nomaubl/demo/config/config.json \
                      invoices directory AUTO --verbose

# Récupère les nouveaux jobs BIP contre un modèle UBL (validation + envoi)
java -jar nomaubl.jar -fetch-all /opt/nomaubl/demo/config/config.json \
                      ubl-invoices bip --send
```

---

## `-extract` — extraction brute JDE BIP

Extraction bas niveau depuis la BIP Print Queue de JD Edwards (`F9563110` en-tête, `F95630` XML d'entrée, `F95631` fichiers de sortie). Même moteur que `fetch-single … bip`, mais **sans** lancer le pipeline de traitement ensuite — utile pour déposer le contenu d'un job dans un répertoire pour inspection hors ligne.

```text
-extract <configFile> <jobNumber> [--input|--output|--both] [--type <typeSortie>] [--lang <langue>] [outputDir]
```

| Argument | Description |
|---|---|
| **`jobNumber`** | Numéro de job JDE (`RJJOBNBR`), ou `<job>-<entrée>` — le numéro de job de la définition d'état (`RJRPDJBNBR`) — pour un seul déclenchement d'un état exécuté en sous-système ; le numéro seul extrait toutes ses entrées. |
| **`--input`** *(défaut)* | Extrait uniquement le XML d'entrée. |
| **`--output`** | Extrait uniquement les fichiers de sortie générés. |
| **`--both`** | Extrait l'entrée + la sortie. |
| **`--type <val>`** | Filtre les sorties par type — `XML`, `PDF`, `EXCEL`, `HTML`, `RTF`, `PPT`, `ETEXT`. |
| **`--lang <val>`** | Filtre par code langue (par ex. `FR`). |
| **`outputDir`** | Répertoire de sortie facultatif — défaut `global.dirInput`. |

**Exemple**

```bash
java -jar nomaubl.jar -extract /opt/nomaubl/demo/config/config.json 19 \
                      --both --type PDF --lang FR /tmp/jde-19/
```

---

## `-pdf2xml` — adaptateur PDF JD Edwards → XML \{#pdf2xml\}

 Convertit un **PDF** de rapport JD Edwards EnterpriseOne dans la même forme XML que JDE produit nativement quand la sortie XML est activée — un site peut donc garder JDE en mode sortie PDF et alimenter sans changement le pipeline XML → XSL → UBL existant. Contrairement aux autres modes, il ne prend aucun environnement : c'est un convertisseur fichier-à-fichier autonome.

```text
-pdf2xml <input.pdf> <output.xml> [<manifest.xml>]
```

| Argument | Description |
|---|---|
| **`input.pdf`** | Le PDF de rapport JDE à lire. |
| **`output.xml`** | Où écrire le XML extrait. |
| **`manifest.xml`** *(optionnel)* | Un échantillon XML JDE natif de la même version de rapport (programme R). Fourni, la sortie est strictement identique au XML natif de JDE ; sans lui, l'alias DD OWObject sert de préfixe d'élément. |

:::info[Spécifique à JDE]
L'adaptateur lit les métadonnées `OWObject` intégrées au PDF : le drapeau INI JDE qui désactive la compression du flux PDFlib (option Oracle « lecteurs de tags tiers ») doit donc être actif — sinon les métadonnées sont compressées et perdues. Le suffixe universel `_ID<oi>` sur chaque élément est le contrat dans les deux modes : les XSL qui ciblent ce suffixe fonctionnent avec ou sans manifest.
:::

**Exemple**

```bash
nomaubl.sh pdf2xml ./input/R42565.pdf ./output/R42565.xml
# strictement identique au XML natif de JDE, avec un manifest :
nomaubl.sh pdf2xml ./input/R42565.pdf ./output/R42565.xml ./manifests/R42565_FBL0001.xml
```

### Mode texte — tout PDF → XML à plat \{#pdf2xml-text\}

```text
-pdf2xml <input.pdf> <output.xml> --text [--config <file> --template <name>]
```

Convertit **n'importe quel PDF texte** — pas seulement JD Edwards — en XML à plat d'un [modèle à source PDF](./documents.md#extraction-pdf) : valeurs libellées, un tableau, chaque ligne imprimée. On obtient ainsi l'échantillon à charger dans l'éditeur de document et l'éditeur XSL. Avec `--config` / `--template`, les réglages d'extraction PDF du modèle s'appliquent (ancres du tableau, mise en page attendue, champs regex) ; sinon, les valeurs par défaut. Les PDF scannés sont refusés.

---

## Référence des options

Vue consolidée des options CLI — modes acceptés, effet.

| Option | Modes | Effet |
|---|---|---|
| **`--verbose`** | `xml`, `ubl`, `fetch-single`, `fetch-all` | Affiche les messages de traitement sur stdout. |
| **`--replace`** | `xml`, `ubl`, `fetch-single`, `fetch-all`, `watch-folders` | Écrase l'enregistrement existant (suppression puis insertion pour `ubl` ; respect de la sémantique `replaceDocument` pour `xml`). Pour `watch-folders` : mode remplacement pour cette exécution, à la place du réglage de chaque dossier. |
| **`--no-replace`** | `watch-folders` | Pas de mode remplacement pour cette exécution, à la place du réglage de chaque dossier. |
| **`--validate`** | `ubl`, `fetch-single`, `fetch-all` | Validation seule — pas d'insertion DB, pas d'envoi PA. Implique `--no-send`. |
| **`--send`** | `ubl`, `fetch-single`, `fetch-all` | Force l'envoi à la PA, en surcharge du paramètre par défaut. |
| **`--no-send`** | `xml`, `ubl`, `fetch-single`, `fetch-all` | N'envoie pas à la PA. |
| **`--no-db`** | `xml` | N'écrit pas en base. Implique `--no-send`. |
| **`--input`** *(défaut)* | `extract`, `fetch-single` (bip), `fetch-all` (bip) | Extraction BIP — XML d'entrée seul. |
| **`--output`** | `extract`, `fetch-single` (bip), `fetch-all` (bip) | Extraction BIP — fichiers de sortie seuls. |
| **`--both`** | `extract`, `fetch-single` (bip), `fetch-all` (bip) | Extraction BIP — entrée + sortie. |
| **`--type <t>`** | `extract` | Filtre les sorties par type — XML, PDF, EXCEL, HTML, RTF, PPT, ETEXT. |
| **`--lang <l>`** | `extract` | Filtre par code langue. |

---

## Conseils & bonnes pratiques

- **Planifier les relevés avec l'ordonnanceur intégré à `-serve` plutôt qu'avec cron.** Les intervalles réglés dans les [Tâches planifiées](../sync/scheduled-jobs/overview.md) offrent un point unique de paramétrage et résistent aux redémarrages d'environnement ; lancer les mêmes relevés par cron risque de chevaucher l'ordonnanceur en place.
- **`fetch-all` est ré-exécutable sans risque sur la source `directory`, et procède par ajout seul sur `bip`.** Une relance `directory` reprend les fichiers encore présents dans `dirInput` — typiquement aucun une fois traités et retirés. Une relance `bip` ne récupère que les jobs supérieurs à `lastBipJobNumber`, donc une exécution précédente réussie n'est jamais rejouée.
- **Utiliser `--validate` lors d'une promotion d'UBL entre environnements.** Cette option exécute XSD + Schematron sans écrire en base ni contacter la PA — un test à blanc avant de passer à l'exécution réelle.
- **Définir un lot une seule fois, sous forme de tâche Lot.** Une tâche *Lot* des [Tâches planifiées](../sync/scheduled-jobs/overview.md#batch-jobs) porte son modèle, sa source et ses options ; l'ordonnanceur l'exécute sans ligne cron par lot.
- **Réserver `-extract` à l'inspection ou à la reprise.** `fetch-single` et `fetch-all` extraient en interne ; le mode `-extract` autonome sert à déposer le contenu d'un job BIP sur disque pour analyse hors ligne ou rejeu.
- **Lancer `-install` sur un répertoire vierge et éditer `config/config.json` ensuite.** L'installeur n'écrase jamais un `config.json` existant ; un fichier obsolète issu d'une tentative précédente l'emportera silencieusement — partir d'un `targetDir` vide pour éviter toute ambiguïté.
