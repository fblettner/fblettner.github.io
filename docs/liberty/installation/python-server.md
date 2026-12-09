---
title: Python server
description: "Install Liberty Next without Docker: a service user with a login profile, pipx install from PyPI, secrets in an environment file, PostgreSQL bootstrap with liberty-admin init-db, the licensed apps, a systemd unit, and liberty-ops for status, backups and upgrades."
keywords: [Liberty Next, pipx, PyPI, Python, RHEL, bash_profile, login profile, systemd, liberty-ops, liberty-admin, init-db, run-install-jobs, LIBERTY_APPS_DIR, LIBERTY_MASTER_KEY, LIBERTY_JWT_SECRET, PostgreSQL]
---

# Python server

For hosts where Docker is not an option, Liberty Next installs from PyPI as a Python application. The web application is included in the package: there is nothing to build. You bring the PostgreSQL server; `liberty-ops` then does what `./liberty` does on Docker — status, checks, backups, upgrades.

---

## At a glance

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
  <text x="530.0" y="100.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">pipx · user liberty</text>
  <rect x="660" y="60" width="280" height="56" rx="8" fill="rgba(255,159,10,0.10)" stroke="rgba(255,159,10,0.50)" strokeWidth="1.2"/>
  <text x="800.0" y="85.0" fill="#fb923c" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Environment file</text>
  <text x="800.0" y="100.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">LIBERTY_MASTER_KEY · LIBERTY_APPS_DIR…</text>
  <line x1="400" y1="88" x2="440" y2="88" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#dgp-flow)"/>
  <line x1="660" y1="88" x2="620" y2="88" stroke="#64748b" strokeWidth="1.4" strokeDasharray="4 3" markerEnd="url(#dgp-flow)"/>
  <rect x="240" y="170" width="220" height="60" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="350.0" y="197.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">/var/lib/liberty-next/config</text>
  <text x="350.0" y="212.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">app.toml · auth.toml</text>
  <rect x="480" y="170" width="220" height="60" rx="8" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="590.0" y="197.0" fill="#4a9eff" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">…/apps/config</text>
  <text x="590.0" y="212.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">connectors, screens…</text>
  <rect x="720" y="170" width="220" height="60" rx="8" fill="rgba(168,85,247,0.10)" stroke="rgba(168,85,247,0.50)" strokeWidth="1.2"/>
  <text x="830.0" y="197.0" fill="#c084fc" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Database</text>
  <text x="830.0" y="212.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">SQLite or PostgreSQL</text>
  <line x1="530" y1="116" x2="350" y2="170" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#dgp-flow)"/>
  <line x1="530" y1="116" x2="590" y2="170" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#dgp-flow)"/>
  <line x1="530" y1="116" x2="830" y2="170" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#dgp-flow)"/>
  <rect x="480" y="260" width="220" height="50" rx="8" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="590.0" y="282.0" fill="#4a9eff" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">…/apps/plugins</text>
  <text x="590.0" y="297.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Python packages</text>
  <rect x="720" y="260" width="220" height="50" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="830.0" y="282.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">liberty-ops</text>
  <text x="830.0" y="297.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">start · stop · logs · doctor</text>
  <rect x="10" y="60" width="200" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="20" y="75" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Service</text>
  <text x="20" y="88" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">restarts on failure</text>
  <line x1="210" y1="77.0" x2="240" y2="88" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgp-arrow)"/>
  <rect x="1000" y="60" width="190" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="75" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Secrets</text>
  <text x="1010" y="88" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">in the environment</text>
  <line x1="1000" y1="77.0" x2="940" y2="88" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgp-arrow)"/>
  <rect x="1000" y="270" width="190" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="285" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Day to day</text>
  <text x="1010" y="298" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">liberty-ops</text>
  <line x1="1000" y1="287.0" x2="940" y2="285" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgp-arrow)"/>
</svg>

---

## Before you start \{#prerequisites\}

| Need | Detail |
|---|---|
| Python 3.12 or later | `python3 --version`. On RHEL, Rocky or Alma: `dnf install python3.12 python3.12-pip pango` (pango draws the PDF reports). |
| pipx | `apt install pipx` (Debian, Ubuntu), `brew install pipx` (macOS); on RHEL `python3.12 -m pip install pipx`, as root (it lands in `/usr/local/bin`). |
| PostgreSQL 13 or later | Needed for the licensed apps and the Nomaflow jobs. A local server, a managed service or an existing server — with a role allowed to create roles and databases. Without licensed apps, SQLite is enough for a trial. |
| The apps wheel *(licensed only)* | `liberty_apps-<version>-py3-none-any.whl`, same version as the framework. |
| systemd *(recommended)* | To run the server unattended; `liberty-ops start / stop / logs` drive it. |
| Users' browsers | Chrome or Edge 125, Safari 18 or later — see [The users' browsers](./overview.md#browsers). |

The steps go in this order: the service user comes first, because the package is installed as that user; the server runs under systemd before the licensed apps are added, because their pools are set in the browser.

---

## 1 — Create the system user and the secrets \{#secrets\}

```bash
sudo useradd --system --create-home --shell /usr/sbin/nologin liberty
sudo install -d -m 0750 -o liberty -g liberty /etc/liberty /var/lib/liberty-next
openssl rand -base64 48 | tr -d '\n=+/'     # run twice: one value per secret
```

Only these two folders are created by hand: the tools create the others, owned by `liberty`.

```bash title="/etc/liberty/secrets.env  (mode 0640, owner root:liberty)"
LIBERTY_MASTER_KEY=<first random value>
LIBERTY_JWT_SECRET=<second random value>

POSTGRES_USER=liberty
POSTGRES_PASSWORD=<password of the liberty role>
POSTGRES_HOST=db.example.com
POSTGRES_PORT=5432
POSTGRES_DB=liberty

LIBERTY_APPS_DIR=/var/lib/liberty-next/apps/config

# optional
LIBERTY_AUTH_BACKEND=db
LIBERTY_LICENSE_KEY=<the licence key>
```

| Variable | Role |
|---|---|
| `LIBERTY_MASTER_KEY` | Encrypts every `ENC:` value of the configuration. Generate it once and never change it — see [Architecture](./architecture.md#secrets). |
| `LIBERTY_JWT_SECRET` | Signs the sessions. At least 32 characters. |
| `POSTGRES_*` | Read once by `init-db` to write the `default` pool, with its password encrypted by the master key. |
| `LIBERTY_APPS_DIR` | The folder of the configuration files (connectors, screens, menus…). The licensed apps' code goes next to it, in `../plugins`. `app.toml` and `auth.toml` stay in `config/` under the working directory, `/var/lib/liberty-next` — see [Architecture](./architecture.md#configuration). |
| `LIBERTY_AUTH_BACKEND` | `db`: the accounts are kept in the database rather than in `auth.toml`. **Liberty Next → Administer → App** shows the backend in force and keeps it on save. |
| `LIBERTY_LICENSE_KEY` | The licence key, instead of pasting it in **Administer → App → License**. |

The server reads these values — and `ANTHROPIC_API_KEY` for the AI assistant — from its environment, or from the file a `NAME_FILE` variable points at. A value set in `app.toml` wins over the environment.

### A login profile for the `liberty` user \{#login-profile\}

Every command of this page runs **as `liberty`, with the secrets loaded, from the working directory**. The user's shell is `nologin`, and `sudo` drops `/usr/local/bin` and `~/.local/bin` from the `PATH` on RHEL: a login profile sets all three once.

```bash title="/home/liberty/.bash_profile  (owner root:liberty, mode 0644)"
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

The file belongs to root: `liberty` reads it and cannot change it. Then open a session as `liberty`:

```bash
sudo su -s /bin/bash - liberty          # every liberty-* and pipx command is typed as it is
exit                                    # back to your own account, for systemctl
```

A single command, without opening a session: `sudo su -s /bin/bash - liberty -c '<command>'`.

---

## 2 — Install the package \{#install\}

In the `liberty` session:

```bash
pipx install 'liberty-next[all]'
```

The package goes into the user's home (`~/.local/bin`), where the systemd unit finds it. It holds the web interface of its version: nothing to build.

`[all]` adds the optional parts: PDF reports, the LDAP job step and the schema migrations of the licensed apps. The drivers of PostgreSQL, Oracle and SQLite are always there; a pool on another database needs its own extra, added to the same install:

| Pools on | Install | Also needed on the server |
|---|---|---|
| SQL Server | `pipx install 'liberty-next[all,mssql]'` | Nothing. |
| Db2 (Linux, UNIX, Windows) | `pipx install 'liberty-next[all,db2]'` | Nothing — but IBM publishes no driver for arm64 Linux. |
| Db2 for i (IBM i, AS/400) | `pipx install 'liberty-next[all,ibmi]'` | unixODBC and IBM's *IBM i Access ODBC Driver* (IBM's download, under its own licence). |

On an existing install, add the packages the extra brings to the same environment, without changing the framework's version: `pipx inject liberty-next pymssql` (SQL Server), `ibm_db_sa` (Db2), `sqlalchemy-ibmi pyodbc` (Db2 for i); then restart the server. A pool whose driver is missing says which extra to install — see [SQL Server, Db2 and IBM i](../framework/connectors.md#pool-sql-server-db2).

pipx puts these commands on the `PATH`:

| Command | Use |
|---|---|
| `liberty-next` | Starts the server (web application and API on the same port). |
| `liberty-ops` | Operations: status, doctor, backup, restore, upgrade, rollback — see [Operations](./operations.md#liberty-ops). |
| `liberty-admin` | Database bootstrap, users and roles, schema migrations — see [CLI](../references/cli.md). |
| `liberty-license` | Checks a licence key. |
| `liberty-crypto` | Encrypts a value into an `ENC:` string. |

---

## 3 — Prepare PostgreSQL \{#postgres\}

Once, with a PostgreSQL superuser:

```sql
CREATE ROLE liberty LOGIN PASSWORD '<password of the liberty role>' CREATEROLE CREATEDB;
CREATE DATABASE liberty OWNER liberty;
```

`CREATEROLE` and `CREATEDB` let the licensed apps' installation create their own roles and databases (`nomasx1`, `nomajde`).

Then, in the `liberty` session, create the framework tables and the first user:

```bash
liberty-admin init-db
```

`init-db` creates `connectors.toml` in `$LIBERTY_APPS_DIR` when it is not there yet and writes the `default` pool into it (`seeded [pools.default]`), creates the framework tables and the `admin` superuser, and prints its password once. It needs no licensed app. Run again, it changes nothing. To choose the password yourself: `liberty-admin init-db --password-env ADMIN_PASSWORD`.

---

## 4 — Run under systemd \{#systemd\}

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

Adjust `ExecStart` to the path `which liberty-next` gives in the `liberty` session. With PostgreSQL on the same host, name its unit as it is installed — `postgresql-16.service` for the PostgreSQL packages on RHEL — in `After=` and in a `Requires=` line. Then, from your own account:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now liberty-next
sudo su -s /bin/bash - liberty -c 'liberty-ops status'
```

`liberty-ops` drives the unit named `liberty-next`; set `LIBERTY_SERVICE` if yours has another name.

The server listens on `http://<host>:8000/` (the port of **Liberty Next → Administer → App**). Sign in as **`admin`**: with no licensed app installed yet, the superuser lands in the Liberty Next workspace (Overview, Build, Administer…), where the licence, the pools and the access are set. Paste the licence key in **Liberty Next → Administer → App → License**, unless `LIBERTY_LICENSE_KEY` holds it. For HTTPS, put the reverse proxy of your choice in front and forward WebSocket traffic (`/socket.io`) as well.

---

## 5 — Add the licensed apps *(licensed only)* \{#apps\}

In the `liberty` session:

```bash
pipx inject --include-apps liberty-next ./liberty_apps-<version>-py3-none-any.whl
liberty-apps install --target "$LIBERTY_APPS_DIR"
exit
sudo systemctl restart liberty-next
sudo su -s /bin/bash - liberty -c 'liberty-admin run-install-jobs'
```

1. `pipx inject --include-apps` adds the apps package to the same environment as the framework, with its `liberty-apps` command (without `--include-apps`, the package is there but not the command).
2. `liberty-apps install` writes the configuration files into `$LIBERTY_APPS_DIR` and the Python code into `../plugins` next to it, and keeps the `default` pool `init-db` wrote. On an existing folder it merges entity by entity and keeps your changes — see [Licensed apps](./deploy-prebuilt-apps.md#merge).
3. The restart loads the applications.
4. `run-install-jobs` runs the installation jobs in order: `deploy-databases` (application roles and databases, then the Nomasx-1 schema) and `nomasx1-import-reference` (reference data). A job already completed is skipped; `--force` runs everything again.

Then set the pools of the source systems in **Liberty Next → Administer → Pools** — the JD Edwards database, its AIS and Server Manager servers… — and **Test connection** on each.

---

## Day to day \{#day-to-day\}

| Task | Command |
|---|---|
| Health, versions, pending migrations | `liberty-ops status` |
| Find what is wrong | `liberty-ops doctor` |
| Start, stop, restart, follow the log | `liberty-ops start` · `stop` · `restart` · `logs -f` |
| Back up | `liberty-ops backup --keep 30` |
| Upgrade | `liberty-ops upgrade` — see [Upgrade and rollback](./upgrading.md#python) |
| New admin password | `liberty-admin set-password admin` (prints a random one) |

Run them in the `liberty` session — see [A login profile](#login-profile). The full list is on [Operations](./operations.md#liberty-ops).
