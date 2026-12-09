---
title: Serveur Python
description: "Installer Liberty Next sans Docker : utilisateur de service et profil de connexion, installation pipx depuis PyPI, secrets dans un fichier d'environnement, initialisation de PostgreSQL avec liberty-admin init-db, applications sous licence, unité systemd, et liberty-ops pour l'état, les sauvegardes et les mises à jour."
keywords: [Liberty Next, pipx, PyPI, Python, RHEL, bash_profile, profil de connexion, systemd, liberty-ops, liberty-admin, init-db, run-install-jobs, LIBERTY_APPS_DIR, LIBERTY_MASTER_KEY, LIBERTY_JWT_SECRET, PostgreSQL]
---

# Serveur Python

Pour les hôtes où Docker n'est pas possible, Liberty Next s'installe depuis PyPI comme une application Python. L'application web est incluse dans le paquet : rien à compiler. Le serveur PostgreSQL est le vôtre ; `liberty-ops` fait ensuite ce que fait `./liberty` avec Docker — état, contrôles, sauvegardes, mises à jour.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 350" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="dgp-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="dgp-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="dgp-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="dgp-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="30" width="760" height="300" rx="14" fill="url(#dgp-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <rect x="240" y="60" width="160" height="56" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="320.0" y="85.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">systemd</text>
  <text x="320.0" y="100.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">liberty-next.service</text>
  <rect x="440" y="60" width="180" height="56" rx="8" fill="rgba(50,215,75,0.10)" stroke="rgba(50,215,75,0.50)" strokeWidth="1.2"/>
  <text x="530.0" y="85.0" fill="#4ade80" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">liberty-next</text>
  <text x="530.0" y="100.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">pipx · utilisateur liberty</text>
  <rect x="660" y="60" width="280" height="56" rx="8" fill="rgba(255,159,10,0.10)" stroke="rgba(255,159,10,0.50)" strokeWidth="1.2"/>
  <text x="800.0" y="85.0" fill="#fb923c" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Fichier d'environnement</text>
  <text x="800.0" y="100.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">LIBERTY_MASTER_KEY · LIBERTY_APPS_DIR…</text>
  <line x1="400" y1="88" x2="440" y2="88" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#dgp-flow)"/>
  <line x1="660" y1="88" x2="620" y2="88" stroke="#64748b" strokeWidth="1.4" strokeDasharray="4 3" markerEnd="url(#dgp-flow)"/>
  <rect x="240" y="170" width="220" height="60" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="350.0" y="197.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">/var/lib/liberty-next/config</text>
  <text x="350.0" y="212.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">app.toml · auth.toml</text>
  <rect x="480" y="170" width="220" height="60" rx="8" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="590.0" y="197.0" fill="#4a9eff" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">…/apps/config</text>
  <text x="590.0" y="212.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">connecteurs, écrans…</text>
  <rect x="720" y="170" width="220" height="60" rx="8" fill="rgba(168,85,247,0.10)" stroke="rgba(168,85,247,0.50)" strokeWidth="1.2"/>
  <text x="830.0" y="197.0" fill="#c084fc" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Base de données</text>
  <text x="830.0" y="212.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">SQLite ou PostgreSQL</text>
  <line x1="530" y1="116" x2="350" y2="170" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#dgp-flow)"/>
  <line x1="530" y1="116" x2="590" y2="170" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#dgp-flow)"/>
  <line x1="530" y1="116" x2="830" y2="170" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#dgp-flow)"/>
  <rect x="480" y="260" width="220" height="50" rx="8" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="590.0" y="282.0" fill="#4a9eff" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">…/apps/plugins</text>
  <text x="590.0" y="297.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">packages Python</text>
  <rect x="720" y="260" width="220" height="50" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="830.0" y="282.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">liberty-ops</text>
  <text x="830.0" y="297.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">start · stop · logs · doctor</text>
  <rect x="10" y="60" width="200" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="20" y="75" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Service</text>
  <text x="20" y="88" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">redémarre en cas d'échec</text>
  <line x1="210" y1="77.0" x2="240" y2="88" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgp-arrow)"/>
  <rect x="1000" y="60" width="190" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="75" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Secrets</text>
  <text x="1010" y="88" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">dans l'environnement</text>
  <line x1="1000" y1="77.0" x2="940" y2="88" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgp-arrow)"/>
  <rect x="1000" y="270" width="190" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="285" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Au quotidien</text>
  <text x="1010" y="298" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">liberty-ops</text>
  <line x1="1000" y1="287.0" x2="940" y2="285" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgp-arrow)"/>
</svg>

---

## Avant de commencer \{#prerequisites\}

| Besoin | Détail |
|---|---|
| Python 3.12 ou plus récent | `python3 --version`. Sur RHEL, Rocky ou Alma : `dnf install python3.12 python3.12-pip pango` (pango sert aux rapports PDF). |
| pipx | `apt install pipx` (Debian, Ubuntu), `brew install pipx` (macOS) ; sur RHEL, `python3.12 -m pip install pipx` en root (la commande s'installe dans `/usr/local/bin`). |
| PostgreSQL 13 ou plus récent | Nécessaire aux applications sous licence et aux tâches Nomaflow. Un serveur local, un service managé ou un serveur existant — avec un rôle autorisé à créer des rôles et des bases. Sans applications sous licence, SQLite suffit pour un essai. |
| Le wheel des applications *(sous licence)* | `liberty_apps-<version>-py3-none-any.whl`, même version que le framework. |
| systemd *(recommandé)* | Pour exécuter le serveur sans surveillance ; `liberty-ops start / stop / logs` le pilotent. |
| Navigateurs des utilisateurs | Chrome ou Edge 125, Safari 18 ou plus récent — voir [Navigateurs des utilisateurs](./overview.md#browsers). |

L'ordre des étapes compte : l'utilisateur de service vient en premier, puisque le paquet s'installe sous son compte ; le serveur s'exécute sous systemd avant l'ajout des applications sous licence, dont les pools se règlent dans le navigateur.

---

## 1 — Créer l'utilisateur système et les secrets \{#secrets\}

```bash
sudo useradd --system --create-home --shell /usr/sbin/nologin liberty
sudo install -d -m 0750 -o liberty -g liberty /etc/liberty /var/lib/liberty-next
openssl rand -base64 48 | tr -d '\n=+/'     # deux fois : une valeur par secret
```

Seuls ces deux dossiers se créent à la main : les outils créent les autres, avec `liberty` pour propriétaire.

```bash title="/etc/liberty/secrets.env  (mode 0640, propriétaire root:liberty)"
LIBERTY_MASTER_KEY=<première valeur aléatoire>
LIBERTY_JWT_SECRET=<seconde valeur aléatoire>

POSTGRES_USER=liberty
POSTGRES_PASSWORD=<mot de passe du rôle liberty>
POSTGRES_HOST=db.example.com
POSTGRES_PORT=5432
POSTGRES_DB=liberty

LIBERTY_APPS_DIR=/var/lib/liberty-next/apps/config

# facultatif
LIBERTY_AUTH_BACKEND=db
LIBERTY_LICENSE_KEY=<la clé de licence>
```

| Variable | Rôle |
|---|---|
| `LIBERTY_MASTER_KEY` | Chiffre toutes les valeurs `ENC:` de la configuration. La générer une fois et ne jamais la changer — voir [Architecture](./architecture.md#secrets). |
| `LIBERTY_JWT_SECRET` | Signe les sessions. Au moins 32 caractères. |
| `POSTGRES_*` | Lues une fois par `init-db` pour écrire le pool `default`, avec un mot de passe chiffré par la clé maître. |
| `LIBERTY_APPS_DIR` | Le dossier des fichiers de configuration (connecteurs, écrans, menus…). Le code des applications sous licence se place à côté, dans `../plugins`. `app.toml` et `auth.toml` restent dans `config/` sous le répertoire de travail, `/var/lib/liberty-next` — voir [Architecture](./architecture.md#configuration). |
| `LIBERTY_AUTH_BACKEND` | `db` : les comptes sont conservés en base plutôt que dans `auth.toml`. **Liberty Next → Administrer → App** affiche le mode en vigueur et le conserve à l'enregistrement. |
| `LIBERTY_LICENSE_KEY` | La clé de licence, au lieu de la coller dans **Administrer → App → License**. |

Le serveur lit ces valeurs — ainsi que `ANTHROPIC_API_KEY` pour l'assistant IA — dans son environnement, ou dans le fichier désigné par une variable `NOM_FILE`. Une valeur définie dans `app.toml` l'emporte sur l'environnement.

### Un profil de connexion pour l'utilisateur `liberty` \{#login-profile\}

Toutes les commandes de cette page s'exécutent **sous `liberty`, secrets chargés, depuis le répertoire de travail**. Le shell de cet utilisateur est `nologin`, et sur RHEL `sudo` retire `/usr/local/bin` et `~/.local/bin` du `PATH` : un profil de connexion règle ces trois points une fois pour toutes.

```bash title="/home/liberty/.bash_profile  (propriétaire root:liberty, mode 0644)"
set -a; . /etc/liberty/secrets.env; set +a
PATH=$HOME/.local/bin:/usr/local/bin:$PATH
cd /var/lib/liberty-next
```

```bash
sudo tee /home/liberty/.bash_profile > /dev/null <<'PROFILE'
set -a; . /etc/liberty/secrets.env; set +a
PATH=$HOME/.local/bin:/usr/local/bin:$PATH
cd /var/lib/liberty-next
PROFILE
sudo chown root:liberty /home/liberty/.bash_profile
sudo chmod 0644 /home/liberty/.bash_profile
```

Le fichier appartient à root : `liberty` le lit sans pouvoir le modifier. Ouvrir ensuite une session sous `liberty` :

```bash
sudo su -s /bin/bash - liberty          # les commandes liberty-* et pipx se tapent telles quelles
exit                                    # retour à son propre compte, pour systemctl
```

Pour une seule commande, sans ouvrir de session : `sudo su -s /bin/bash - liberty -c '<commande>'`.

---

## 2 — Installer le paquet \{#install\}

Dans la session `liberty` :

```bash
pipx install 'liberty-next[all]'
```

Le paquet s'installe dans le répertoire personnel de l'utilisateur (`~/.local/bin`), où l'unité systemd le trouve. Il contient l'interface web de sa version : rien à construire.

`[all]` ajoute les éléments facultatifs : rapports PDF, étape LDAP et migrations de schéma des applications sous licence. Les pilotes de PostgreSQL, Oracle et SQLite sont toujours présents ; un pool sur une autre base demande son propre extra, ajouté à la même installation :

| Pools sur | Installation | À prévoir aussi sur le serveur |
|---|---|---|
| SQL Server | `pipx install 'liberty-next[all,mssql]'` | Rien. |
| Db2 (Linux, UNIX, Windows) | `pipx install 'liberty-next[all,db2]'` | Rien — mais IBM ne publie aucun pilote pour Linux arm64. |
| Db2 for i (IBM i, AS/400) | `pipx install 'liberty-next[all,ibmi]'` | unixODBC et le pilote *IBM i Access ODBC Driver* d'IBM (téléchargement IBM, sous sa propre licence). |

Sur une installation existante, ajouter à l'environnement les paquets qu'apporte l'extra, sans changer la version du framework : `pipx inject liberty-next pymssql` (SQL Server), `ibm_db_sa` (Db2), `sqlalchemy-ibmi pyodbc` (Db2 for i) ; puis redémarrer le serveur. Un pool dont le pilote manque indique l'extra à installer — voir [SQL Server, Db2 et IBM i](../framework/connectors.md#pool-sql-server-db2).

pipx place ces commandes dans le `PATH` :

| Commande | Usage |
|---|---|
| `liberty-next` | Démarre le serveur (application web et API sur le même port). |
| `liberty-ops` | Exploitation : état, diagnostic, sauvegarde, restauration, mise à jour, retour arrière — voir [Exploitation](./operations.md#liberty-ops). |
| `liberty-admin` | Initialisation de la base, utilisateurs et rôles, migrations de schéma — voir [CLI](../references/cli.md). |
| `liberty-license` | Vérifie une clé de licence. |
| `liberty-crypto` | Chiffre une valeur en chaîne `ENC:`. |

---

## 3 — Préparer PostgreSQL \{#postgres\}

Une fois, avec un superutilisateur PostgreSQL :

```sql
CREATE ROLE liberty LOGIN PASSWORD '<mot de passe du rôle liberty>' CREATEROLE CREATEDB;
CREATE DATABASE liberty OWNER liberty;
```

`CREATEROLE` et `CREATEDB` permettent à l'installation des applications sous licence de créer leurs propres rôles et bases (`nomasx1`, `nomajde`).

Créer ensuite, dans la session `liberty`, les tables du framework et le premier utilisateur :

```bash
liberty-admin init-db
```

`init-db` crée `connectors.toml` dans `$LIBERTY_APPS_DIR` s'il n'existe pas encore et y écrit le pool `default` (`seeded [pools.default]`), crée les tables du framework et le superutilisateur `admin`, et affiche une seule fois son mot de passe. Aucune application sous licence n'est nécessaire à cette étape. Relancée, la commande ne change rien. Pour choisir soi-même le mot de passe : `liberty-admin init-db --password-env ADMIN_PASSWORD`.

---

## 4 — Exécuter avec systemd \{#systemd\}

```ini title="/etc/systemd/system/liberty-next.service"
[Unit]
Description=Liberty Next
After=network-online.target postgresql.service
Wants=network-online.target

[Service]
Type=simple
User=liberty
Group=liberty
WorkingDirectory=/var/lib/liberty-next
EnvironmentFile=/etc/liberty/secrets.env
ExecStart=/home/liberty/.local/bin/liberty-next
Restart=on-failure
RestartSec=5
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ReadWritePaths=/var/lib/liberty-next

[Install]
WantedBy=multi-user.target
```

Adapter `ExecStart` au chemin que donne `which liberty-next` dans la session `liberty`. Avec PostgreSQL sur le même serveur, reprendre le nom de son unité tel qu'il est installé — `postgresql-16.service` pour les paquets PostgreSQL sur RHEL — dans `After=` et dans une ligne `Requires=`. Puis, depuis son propre compte :

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now liberty-next
sudo su -s /bin/bash - liberty -c 'liberty-ops status'
```

`liberty-ops` pilote l'unité nommée `liberty-next` ; définir `LIBERTY_SERVICE` si la vôtre porte un autre nom.

Le serveur écoute sur `http://<hôte>:8000/` (le port de **Liberty Next → Administrer → App**). Se connecter en **`admin`** : tant qu'aucune application sous licence n'est installée, le superutilisateur arrive dans l'espace Liberty Next (Vue d'ensemble, Construire, Administrer…), où se règlent la licence, les pools et les accès. Coller la clé de licence dans **Liberty Next → Administrer → App → License**, sauf si `LIBERTY_LICENSE_KEY` la fournit déjà. Pour le HTTPS, placer devant un proxy inverse au choix, en relayant aussi le trafic WebSocket (`/socket.io`).

---

## 5 — Ajouter les applications sous licence *(sous licence)* \{#apps\}

Dans la session `liberty` :

```bash
pipx inject --include-apps liberty-next ./liberty_apps-<version>-py3-none-any.whl
liberty-apps install --target "$LIBERTY_APPS_DIR"
exit
sudo systemctl restart liberty-next
sudo su -s /bin/bash - liberty -c 'liberty-admin run-install-jobs'
```

1. `pipx inject --include-apps` ajoute le paquet des applications dans le même environnement que le framework, avec sa commande `liberty-apps` (sans `--include-apps`, le paquet est présent mais pas la commande).
2. `liberty-apps install` écrit les fichiers de configuration dans `$LIBERTY_APPS_DIR` et le code Python dans `../plugins` à côté, en conservant le pool `default` écrit par `init-db`. Sur un dossier existant, la fusion se fait entité par entité et conserve les modifications locales — voir [Applications sous licence](./deploy-prebuilt-apps.md#merge).
3. Le redémarrage charge les applications.
4. `run-install-jobs` lance dans l'ordre les tâches d'installation : `deploy-databases` (rôles et bases des applications, puis schéma Nomasx-1) et `nomasx1-import-reference` (données de référence). Une tâche déjà terminée est ignorée ; `--force` relance tout.

Régler ensuite les pools des systèmes sources dans **Liberty Next → Administrer → Pools** — la base JD Edwards, ses serveurs AIS et Server Manager… — et lancer **Tester la connexion** sur chacun.

---

## Au quotidien \{#day-to-day\}

| Tâche | Commande |
|---|---|
| État, versions, migrations en attente | `liberty-ops status` |
| Trouver ce qui ne va pas | `liberty-ops doctor` |
| Démarrer, arrêter, redémarrer, suivre le journal | `liberty-ops start` · `stop` · `restart` · `logs -f` |
| Sauvegarder | `liberty-ops backup --keep 30` |
| Mettre à jour | `liberty-ops upgrade` — voir [Mise à jour et retour arrière](./upgrading.md#python) |
| Nouveau mot de passe pour admin | `liberty-admin set-password admin` (en affiche un aléatoire) |

Les lancer dans la session `liberty` — voir [Un profil de connexion](#login-profile). La liste complète se trouve sur [Exploitation](./operations.md#liberty-ops).
