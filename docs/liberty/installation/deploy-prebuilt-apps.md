---
title: Licensed apps
description: "Install Nomasx-1 and Nomajde on Liberty Next: the licence key, the apps wheel, the application databases created by the installation jobs, the per-entity merge that keeps your changes on every upgrade, and the first connection to the source system."
keywords: [Liberty Next, licensed apps, Nomasx-1, Nomajde, Nomaflow, wheel, liberty apps, install-apps.sh, licence, deploy-databases, import reference, override, merge, --force-config]
---

# Licensed apps

Nomasx-1, Nomajde and their Nomaflow jobs are delivered as one Python wheel, `liberty_apps-<version>-py3-none-any.whl`, and unlocked by a licence key. The framework runs without them; adding them takes one command.

---

## 1 — The licence key \{#set-the-license-key\}

Sign in as a superuser and open **Liberty Next → Administer → App → License**. Paste the key you were delivered and save: the key is encrypted with the install's master key and the licensed connectors appear at once, without a restart.

Without a key, the apps install but their licensed connectors stay hidden. `liberty-license status` (in the container: `docker exec -u liberty liberty-next liberty-license status`) shows what the key covers and when it expires — see [Licence key](../framework/build/secure/license-key.md). A key covers one application, another, or all of them: an application it does not cover is not offered — no menu, no pages, no jobs — even though the wheel installs it (see [What a key covers](../framework/build/secure/license-key.md#coverage)).

---

## 2 — Install the apps \{#install\}

On a Docker install, from `release/`:

```bash
./liberty apps ./liberty_apps-7.0.58-py3-none-any.whl     # or an https:// URL
```

The command:

1. prints the **merge plan** — what will be added, refreshed, kept or removed in the configuration (see [below](#merge));
2. unpacks the wheel into `release/apps/` (`config/`, `plugins/`, `data/`) with the Liberty Next image already on the host — the host needs no Python;
3. adds the apps folder to the recorded compose files and restarts the stack; the folder is mounted on `/apps`, and what the **Liberty Next** pages save for the apps is written there;
4. runs the **installation jobs** in order:
   - `deploy-databases` — creates the `nomasx1` and `nomajde` roles and databases on the bundled PostgreSQL, then the Nomasx-1 schema;
   - `nomasx1-import-reference` — loads the reference data (Segregation of Duties baseline, settings, lists);
5. applies the pending schema migrations.

To install the apps together with the stack: `./liberty install full --apps ./liberty_apps-….whl`.

On a Python install, the same steps are a few commands — see [Python server](./python-server.md#apps).

| Option | Effect |
|---|---|
| `--dry-run` | Prints the merge plan and stops: nothing is written. |
| `--force-config` | Also refreshes the vendor entities you changed without marking them as yours, and gives the delivered menus the wheel's order (see below). |
| `--any-framework` | Installs the apps even on a Liberty Next older than the wheel needs (see below). |

### The Liberty Next version the apps need \{#framework-version\}

Each apps wheel needs a minimum Liberty Next version, given in its release notes (*Needs liberty-next 7.0.104*). Before writing anything, the installer compares it with the Liberty Next it runs with — on Docker, the image of the stack — and stops when that one is older: the apps' menus would open pages that this framework does not have. The message names both versions and what to do:

```text
error: liberty-apps 0.1.50 needs liberty-next 7.0.104 or later; this one is 7.0.101. Upgrade the framework first …
```

Upgrade the framework first — `./liberty upgrade` on Docker, `liberty-ops upgrade` on a Python install — then install the apps. `./liberty upgrade --apps <wheel>` and `liberty-ops upgrade --apps <wheel>` do both in that order.

`--any-framework` installs anyway, with a warning instead of the error. Every way in accepts it: `./liberty apps`, `./install-apps.sh` and `./liberty upgrade --apps` on Docker, `liberty-ops upgrade --apps` and `liberty-apps install` on a Python install.

When the Liberty Next image cannot be found or pulled, `./install-apps.sh` unpacks the wheel with a plain Python image instead. The check then uses the image tag the installation runs (`LIBERTY_IMAGE_TAG`) when it names a version, such as `7.0.104`; with `latest`, the version is not checked.

---

## 3 — Connect the source system \{#source\}

The apps read their data from your source system through a pool. Open **Liberty Next → Administer → Pools**, fill in the pool the apps expect (`jdedwards` for JD Edwards EnterpriseOne) with a read-only account, test it, then run **`nomasx1-roles`** to create the auditor and administrator roles, and the collection — `nomasx1-collect-all` — from **Nomaflow** or from *Nomasx-1 → Jobs*. The jobs and their parameters are on [Nomaflow → Bundled jobs](../nomaflow/bundled-jobs.md).

Nomajde also reaches JD Edwards through its AIS server and its Server Manager console. Each one is a pool of kind *HTTP server* — `jde_ais` and `jde_server_manager` —, set in the same **Liberty Next → Administer → Pools**: the address with its account, the password, the TLS check (and, for each call made as the signed-in user, the signing key). The connectors name these pools and hold no address and no account. The pools can instead be filled from the environment variables `JDE_AIS_URL` / `JDE_SM_URL` — the address with its account, `https://JDE@ais-host:7077/jderest/v2` — and `JDE_AIS_VERIFY_SSL` / `JDE_SM_VERIFY_SSL` (`true` by default), in `.env` or `secrets.env`. See [An HTTP server](../framework/connectors.md#pool-http).

---

## Upgrading the apps — your changes are kept \{#merge\}

A new wheel brings new screens, menu items, dictionary entries, queries and dashboards, while you may have changed some of the delivered ones. The installer compares three versions of every entity — what was delivered last time, what is on the server now, what the new wheel brings — and decides entity by entity:

| Entity | What happens |
|---|---|
| New in the wheel | Added. |
| Delivered, never changed on the server | Refreshed with the new version. |
| Changed on the server | **Kept**, and listed at the end for review. |
| Marked `override = true` (the *Override* switch of the entity's General tab) | Always kept. |
| Created on the server | Always kept. |
| Withdrawn by the vendor | Removed only if it was never changed. |
| An application removed here, or an optional one never added | Left out, configuration and jobs alike — see [below](#add-remove). |
| Pools and every `ENC:` secret | Always taken from your configuration. |
| A value set on the server where the wheel ships a variable (`${JDE_AIS_VERIFY_SSL:-true}`) | Always yours — a TLS check switched off stays off. |
| The **Server** an API connector names | Always yours, like the pools. |
| `theme.toml` | Always yours. |
| `notifications.toml` | Merged rule by rule and source by source, as the other entities; an application's notice source comes and goes with the application. |

**The Nomaflow jobs** are merged job by job. The product's part of a delivered job — its steps, description, tags, the parameters it offers — is refreshed; what you set on it is kept: its schedules, timezone, presets, alerts, retry, log level, timeout and the values of its parameters. Your own jobs stay. A delivered job whose steps you changed is kept as it is and listed at the end; a job marked `override = true` in `jobs.toml` is always kept as saved.

What was delivered is recorded under `config/.bundled/`, so the next upgrade knows "never changed" from "changed". The entities kept because they were changed locally are listed at the end of the run: mark them `override = true` to keep them for good, or install again with `--force-config` to take the vendor version.

### The order of the menus \{#menu-order\}

The entries of a delivered menu are merged one by one, and so is their order:

| On the server | After the upgrade |
|---|---|
| Nobody moved an entry — the entries delivered last time are still in their delivered order | The menu takes the new wheel's order: a new entry appears where the vendor placed it, and an order the vendor changed is applied. The entries you created stay right after the entry they followed. |
| Entries were moved | Your order is kept. Only the new entries are placed: each one in its folder, right after the entry it follows in the wheel — else right after its folder, else at the end of the menu. |
| No record of the previous delivery | Nothing says whether entries were moved: your order is kept, and the new entries are placed as above. |
| Installed with `--force-config` | The menu takes the wheel's order, even where entries were moved. |

The report printed at the end names the menus whose entries took the wheel's order — `⇅ <menu>: its entries take the shipment's order`.

The apps upgrade together with the framework with `./liberty upgrade --apps <wheel>` — see [Upgrade and rollback](./upgrading.md#apps).

---

## Add or remove an application \{#add-remove\}

The wheel delivers every application, but an installation does not have to hold them all.

- An application the delivery declares **optional** is left out of a new installation. The sales demo (`nomademo`) is one: an installation gets it only when it is added.
- An application can be **removed** from an installation: its configuration goes, its data stays.

Both are done from **Liberty Next → Overview**, by a superuser: a card's **…** → **Remove the application…** (or **Remove…** on the application's page), and **Install** on the page of an application listed under *Available applications* — that page also says what the application brings, what it needs and what it holds —, each after a window that says what comes or goes — see [An application's page](../framework/studio.md#app-page) and [Add or remove an application](../framework/studio.md#add-remove). The work is done by two framework jobs, listed under **Framework** on the Nomaflow Jobs page and run only by a superuser (no role gives them):

| Job | What it does |
|---|---|
| *Add an application* (`liberty-app-add`) | Takes the application from the last delivery — no wheel needed —, writes what the configuration lacks (menu, screens, models, dictionary, connector and pool, roles, jobs; each file kept in the configuration history first), reloads, checks that its database answers, then runs its install jobs one after the other. The database itself must exist. |
| *Remove an application* (`liberty-app-remove`) | Takes out its menu, screens, models, dictionary, connectors, the pools nothing else uses, roles and jobs (each file kept in its history first), then reloads. Its data stays: the run's log says where, and lists the users' roles that still name it. Refused for an application another one uses (the log says which). |

The choice is recorded in the installation's configuration folder, in a file the upgrades never touch: the next upgrades keep an added application up to date, and leave out one removed here — configuration and jobs alike. An installation that already had an optional application keeps it, up to date, until it is removed.

An application the licence key does not cover is listed *Not in your licence*, with **Ask Nomana** in place of **Install**: added, it would stay hidden — see [What a key covers](../framework/build/secure/license-key.md#coverage).

---

## Check the installation \{#verify\}

| Check | Where |
|---|---|
| Apps version | `./liberty status` → `apps bundle` |
| Licence | **Liberty Next → Administer → App → License** |
| Apps in the switcher | Nomasx-1 and Nomajde appear at the top of the sidebar |
| Installation jobs | The Nomaflow run history: `deploy-databases` and `nomasx1-import-reference` succeeded |
| Schema up to date | `./liberty status` → `migrations: up to date` |

---

## A second Nomasx-1 side by side \{#second-instance\}

One Nomasx-1 analyses several source systems: each one is a line of **Settings → Global → Applications** (see [Applications](../nomasx1/settings/global/applications.md)), and its collections are run per application. A source system reached through several databases (production, test) is one connector with [several databases](../framework/connectors.md#multi-pool), picked under the application list.

---

## Wheel or packages? \{#packages\}

| Channel | Carries | Owned by |
|---|---|---|
| The apps wheel (this page) | The whole product: every configuration file, the Python code, the reference data. | The vendor — one per release. |
| The **Packages** screen | A selection of screens, menu items or dashboards with what they depend on. | You — to move your own changes from test to production. See [Packages](../framework/build/packages.md). |

Both use the same per-entity merge, so a wheel upgrade and a package import never overwrite each other's changes.

---

## Common problems \{#pitfalls\}

| Symptom | Fix |
|---|---|
| The licensed apps are missing from the switcher | Check the licence in **Liberty Next → Administer → App → License**; `./liberty doctor` checks that the apps folder is in the recorded compose files. |
| After a manual `docker compose -f … up -d` the install looks empty | The apps folder was left out. Run `./liberty apps <wheel>` again (it changes nothing else) — then keep to `./liberty` commands. |
| `deploy-databases` fails with *permission denied* | The `default` pool needs a role allowed to create roles and databases. On the full layout it is the bundled `liberty` superuser. |
| A new vendor screen did not appear | It was kept because you changed it locally: see the list printed at the end, or install again with `--force-config`. |
| The wheel URL cannot be downloaded | Download it first and pass the local file. |
| *liberty-apps … needs liberty-next … or later* | The framework is older than the wheel needs: upgrade it first, then install the apps — see [The Liberty Next version the apps need](#framework-version). |
