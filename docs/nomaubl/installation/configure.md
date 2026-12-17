---
title: Configure
description: "After the install, every connector, scheduler interval and operational setting is configured from Setup → Administration → Settings and the Scheduled jobs page — not by hand-editing config files. Start the service, install the NomaUBL application, then walk through the settings, whatever the source system (JD Edwards, SAP, NetSuite, custom ERP)."
keywords: [NomaUBL, configure, post-install, Settings, Setup, database connectors, API connectors, FTP connectors, system parameters, JD Edwards, SAP, NetSuite, custom ERP]
---

# Configure

NomaUBL's post-install configuration is **all done from the screens**. Every database connection, API endpoint, FTP server and global parameter has its own entry under **Setup → Administration → Settings**, and every job interval its editor under **Sync → Scheduled jobs** — there's no need to edit `config.json` by hand for any of it.

The flow is:

1. The `install` step ([Install and layout](./install-and-layout.md)) writes a starter `config.json` with empty connector slots.
2. You start the service via the wrapper — `./nomaubl.sh start <env>` on Linux / macOS, `nomaubl.cmd start <env>` on Windows. See [Service supervision](./service-and-systemd.md). The service boots even with empty credentials.
3. You install the NomaUBL application in Liberty Next and connect it to the environment — see [Install the application](./application.md).
4. You open **Setup → Administration → Settings** and configure each connector in its entry. The page lists NomaUBL's settings grouped by area; its search finds a setting, or a field it holds.

This page is the **transition map** from install to the existing Configuration section. Every link below goes to a screen you'll walk through to get the service operational.

---

## What gets configured from where

| Concern | Settings entry | What you set |
|---|---|---|
| **NomaUBL's own database** (the F564* tables — invoices, lifecycle, auth, notifications). | *Platform* › **NomaUBL database** — see [NomaUBL database](../configuration/database-connectors/nomaubl.md) | JDBC URL, credentials, schema, table catalogue, one-click *Initialize* to bootstrap the schema. Supports Oracle and PostgreSQL. |
| **JD Edwards source database** (BIP / archive reads — JDE installs only). | *Platform* › **JD Edwards database** — see [JD Edwards database](../configuration/database-connectors/jdedwards.md) | JDBC URL, credentials, BIP table names. Skip for non-JDE installs. |
| **Plateforme Agréée** (REST API) + any other API the install talks to. | *API connectors* — see [API Connectors](../configuration/api-connectors.md) | Base URL, auth (OAuth2 / Bearer / Basic / API key), endpoints catalogue with built-in test runner. |
| **FTP / SFTP source** (when extracting spool files over FTP). | *FTP connectors* — see [FTP Connectors](../configuration/ftp-connectors.md) | Host, port, credentials, base directory. |
| **Custom SQL reads** (non-JDE source ERPs — SAP, NetSuite, custom). | *SQL connectors* — see [SQL Connectors](../configuration/sql-connectors.md) | Per-query SQL with bind parameters. |
| **System parameters** — application home, batch directories, SMTP, AI assistant, licence, sign-in. | *Platform* › **Directories & environment**, **Processing**, **Server log**, **PDF rendering**, **Email**, **AI assistant**, **License**; *Security* › **Authentication**; *Jobs & inbound* › **Job defaults** — see [Global](../configuration/system/global.md) | One entry per block of the global settings. |
| **Job intervals** (platform import, status retrieval, e-reporting and status acknowledgements, payments…). | **Sync → Scheduled jobs** — see [Scheduled Jobs](../sync/scheduled-jobs/overview.md) | Each job's interval in its editor; `0` switches it off. |
| **E-invoicing settings** (PA template choice, validation, send mode). | *E-invoicing* › **E-invoicing** — see [E-invoicing](../configuration/system/einvoicing.md) | Per-environment defaults. |
| **E-reporting settings**. | *E-reporting* › **E-reporting** — see [E-reporting](../configuration/system/ereporting.md) | Same shape. |
| **E-directory** (PPF + INSEE search). | *E-invoicing* › **Directory lookup** — see [E-directory](../configuration/system/edirectory.md) | Endpoint / credentials. |
| **Print queue extraction** (BIP report filters that drive `-fetch-all bip` runs). | *Jobs & inbound* › **JD Edwards print queue (BIP)** — see [Fetch invoices](../configuration/system/fetch-invoices.md) | Per-report filters. |
| **Document types** and **statuses**. | *E-invoicing* › **Document types**, **Status catalogue** — see [Document types](../configuration/system/document-types.md) / [Statuses](../configuration/system/statuses.md) | Catalogue editors. |
| **Reference lists, custom lists, list views**. | *Reference data*, *Custom data*, *Views & UI* › **List views** — see [Reference lists](../configuration/reference-lists.md) and the sibling pages. | Per-list editors. |
| **Users and roles**. | **Setup → Users & security → Security** — see [Users](../configuration/security/users.md) / [Roles](../configuration/security/roles.md) | Identity + authorization. |

---

## The pragmatic order

When standing up a fresh environment, work the entries in this order:

1. **[NomaUBL database](../configuration/database-connectors/nomaubl.md)** — first thing to wire. *Initialize* creates every NomaUBL table and provisions the default `admin` user; without that the rest can't work.
2. **[JD Edwards database](../configuration/database-connectors/jdedwards.md)** — if your source is JDE; otherwise skip.
3. **[API connectors](../configuration/api-connectors.md)** — wire your Plateforme Agréée. Use the built-in test runner to confirm authentication works before continuing.
4. **[Email, AI assistant, Authentication](../configuration/system/global.md)** — SMTP for outbound notifications, optional AI key, the acting user secret of the [application](./application.md#acting-user).
5. **[E-invoicing](../configuration/system/einvoicing.md)** + **[E-reporting](../configuration/system/ereporting.md)** — choose the PA template + defaults.
6. **[Scheduled jobs](../sync/scheduled-jobs/overview.md)** — set the interval of each job the environment needs.
7. **[Security](../configuration/security/users.md)** — replace the default `admin` with proper named accounts.

Everything else can wait until you have a real document flowing through.

---

## What's stored on disk

`config.json`, `xdo.cfg`, `config-documents.json` and `config-lists.json` live in `<envDir>/config/` — they're the **storage** behind the settings. Every save on a settings screen writes back to one of these files; in practice you never open them in a text editor.

The two cases where direct file access is justified:

| Case | What |
|---|---|
| Promoting a fully-configured environment to a new server. | Copy the whole `<envDir>/config/` directory + the `.nomaubl-master.key` file. The next install on the target machine reuses the existing config (the installer skips them when they exist). |
| Restoring from backup. | Same — the four config files + the master key are the canonical state. Save them with the database backup. |

For **encrypted secret values** (`ENC:<…>` blobs in the saved config), the master key file at `<envDir>/.nomaubl-master.key` is what decrypts them. **Back it up alongside the configuration** — losing it means re-entering every credential by hand.

---

## When something doesn't work

Each configuration screen carries its own *Test connection* (or *Test endpoint*, *Validate schema*, depending on the connector). Use them — they're more reliable than reading the log to diagnose a JDBC URL typo or a missing OAuth scope.

For deeper diagnostics — *the service won't start*, *the scheduler doesn't tick*, *the database returns Connection refused* — see [Monitoring → Service and logs](../monitoring/service-and-logs.md) and [Management → Command Line](../management/command-line.md).

---

## What's next

- [Service and systemd](./service-and-systemd.md) — get the service running on boot.
- [Configuration → Database Connectors → NomaUBL](../configuration/database-connectors/nomaubl.md) — the first thing to wire.
- [Monitoring → Overview](../monitoring/overview.md) — what to watch once it's running.
