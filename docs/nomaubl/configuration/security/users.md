---
title: Users
description: "Manage NomaUBL's accounts in Setup → Users & security → Security → Accounts: create, change, disable or delete an account, give it a role, set or reset its password, the accounts against the licence; give a Liberty Next user his account at once (Push a Liberty user) or every user through the job Liberty users to NomaUBL and its role map."
keywords: [NomaUBL, users, accounts, role assignment, password, disable, licence, single sign-on, users sync, role map, push a user, RBAC, JD Edwards, SAP, NetSuite, custom ERP]
---

# Users

NomaUBL's **accounts**: who may sign in, under which **role** (see [Roles](./roles.md)), with which password. Access: **Setup → Users & security → Security**, tab **Accounts**.

Accounts are application-wide and source-agnostic — they apply equally whether NomaUBL is plugged into JD Edwards, SAP, NetSuite or a custom ERP. The first administrator `admin` and the default roles are created by **Initialize the database** ([NomaUBL database](../database-connectors/nomaubl.md#initialize)). The users of Liberty Next get their NomaUBL account from the job [Liberty users to NomaUBL](#users-sync), or one at a time with [Push a Liberty user](#push-user).

---

## At a glance

<svg viewBox="0 0 1200 382" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nlacc-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nlacc-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nlacc-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nlacc-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="18" width="760" height="334" rx="14" fill="url(#nlacc-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Security</text>
  <rect x="240" y="62" width="120" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="241" y="63" width="66" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="274.0" y="77.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Accounts</text>
  <line x1="308" y1="67" x2="308" y2="81" stroke="#334155" strokeWidth="1"/>
  <text x="334.0" y="77.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Roles</text>
  <rect x="240" y="98" width="720" height="26" rx="6" fill="rgba(74,158,255,0.08)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="252" y="115" fill="#4a9eff" fontSize="9" fontFamily="system-ui, sans-serif">3 account(s) · 3 / 25 enabled (licence) · single sign-on: an account without a password signs in through it</text>
  <rect x="240" y="134" width="72" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="276.0" y="148.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Add row</text>
  <rect x="320" y="134" width="72" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="356.0" y="148.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Bulk edit</text>
  <rect x="400" y="134" width="128" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="464.0" y="148.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Push a Liberty user</text>
  <rect x="840" y="134" width="120" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="850" y="148.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">Search…</text>
  <rect x="240" y="170" width="720" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="187.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">USER NAME</text>
  <text x="370" y="187.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FULL NAME</text>
  <text x="530" y="187.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">E-MAIL</text>
  <text x="750" y="187.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ROLE</text>
  <text x="870" y="187.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ENABLED</text>
  <rect x="240" y="202" width="720" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="218.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">admin</text>
  <text x="370" y="218.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Administrator</text>
  <text x="530" y="218.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">admin@example.com</text>
  <text x="750" y="218.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">admin</text>
  <rect x="870" y="207.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="881.0" y="218.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="240" y="232" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="248.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">JSMITH</text>
  <text x="370" y="248.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">John Smith</text>
  <text x="530" y="248.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">j.smith@example.com</text>
  <text x="750" y="248.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">operator</text>
  <rect x="870" y="237.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="881.0" y="248.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="240" y="262" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="278.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">MDURAND</text>
  <text x="370" y="278.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Marie Durand</text>
  <text x="530" y="278.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">m.durand@example.com</text>
  <text x="750" y="278.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">viewer</text>
  <rect x="870" y="267.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="881.0" y="278.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="240" y="292" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="308.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">api-erp</text>
  <text x="370" y="308.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">ERP integration</text>
  <text x="530" y="308.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="750" y="308.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">developer</text>
  <rect x="870" y="297.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="881.0" y="308.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <text x="240" y="338" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">A row opens its form: role, full name, e-mail, password (blank keeps it), enabled, new password at the first local sign-in</text>
  <rect x="20" y="62" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="77" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Two tabs</text>
  <text x="30" y="90" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">accounts and roles</text>
  <line x1="200" y1="79.0" x2="240" y2="74" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlacc-arrow)"/>
  <rect x="20" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Accounts and licence</text>
  <text x="30" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">enabled against allowed</text>
  <line x1="200" y1="117.0" x2="240" y2="111" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlacc-arrow)"/>
  <rect x="20" y="210" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="225" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">One line per account</text>
  <text x="30" y="238" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">its NomaUBL role</text>
  <line x1="200" y1="227.0" x2="250" y2="216" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlacc-arrow)"/>
  <rect x="1000" y="60" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="75" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Push a Liberty user</text>
  <text x="1010" y="88" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">his account at once, dry run</text>
  <line x1="1000" y1="77.0" x2="528" y2="140" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlacc-arrow)"/>
  <rect x="1000" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Role</text>
  <text x="1010" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">what he sees and may do</text>
  <line x1="1000" y1="247.0" x2="820" y2="236" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlacc-arrow)"/>
  <rect x="1000" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Disabled account</text>
  <text x="1010" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">kept, cannot sign in</text>
  <line x1="1000" y1="307.0" x2="880" y2="304" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlacc-arrow)"/>
</svg>

---

## Accounts \{#accounts\}

One line per account:

| Column | Description |
|---|---|
| **User name** | Sign-in name of the account. It cannot be changed once created. |
| **Full name** | Name shown in the screens. |
| **E-mail** | Used for notifications and the password reset. An account without a local password (single sign-on only) is never sent a reset link. |
| **Role** | The NomaUBL role of the account: what it sees and may do — see [Roles](./roles.md). |
| **Enabled** | The account can sign in. A disabled account is kept, with its history, but cannot sign in. |

The line above the grid counts the accounts and, when the licence sets a limit, the enabled ones against it (*n / m enabled (licence)*); with single sign-on, it recalls that an account without a password signs in through it. Once the limit is reached, creating an account or enabling a disabled one is refused (*User limit of the licence reached…*) until an account is disabled or the licence is extended.

The grid offers **+ Add row**, **Bulk edit**, the filters, the columns and the export of every grid; a row opens its form, and its menu deletes it after a confirmation. Deleting cannot be undone: prefer disabling the account when only the access must stop.

### The account form \{#account-form\}

| Field | Description |
|---|---|
| **User name** | Sign-in name, unique. Locked once the account exists. |
| **Role** | The account's role, picked among NomaUBL's roles. |
| **Full name** · **E-mail** | Name shown in the screens; address of the account. |
| **Password (blank keeps it)** | On a new account, its first password. With single sign-on on, it may stay blank: the account then signs in through the identity provider only, has no local password and is never asked to change one. On an existing account, blank keeps the current password; a value replaces it. The password is never read back. |
| **Enabled** | Ticked: the account can sign in. |
| **Ask for a new password at the first local sign-in** | The user picks his own password at his next local sign-in. A session opened through single sign-on is never sent to the change-password screen. |

A new password, like disabling the account, removes the user's [Claude tokens](../../application/claude-mcp.md#tokens). A change starts from the account as it stands: the fields not changed keep their value.

---

## Push a Liberty user \{#push-user\}

**Push a Liberty user**, above the grid, gives one user of Liberty Next his NomaUBL account at once, in the environment picked, by the rules and role map of the [users sync](#users-sync):

- **Liberty user** — the user to push;
- **Only say what it would do** — ticked, nothing is changed and the answer says what a push would do.

His account is created or brought in line; a user whose roles give no access to NomaUBL is refused, and the answer says why, in the user's language. The push always acts as the application's own account.

---

## Accounts for the users of Liberty Next \{#users-sync\}

Each call made from the screens is made as the signed-in user (see [Every call as the signed-in user](../../installation/application.md#acting-user)): each user needs an **enabled NomaUBL account**. The job **Liberty users to NomaUBL** keeps NomaUBL's accounts in step with the users of Liberty Next. **Setup → Users & security → Liberty users to NomaUBL** opens its page — run it, its schedule, its last runs; its schedule *Every night* (01:30) is off as delivered.

| What | How the job handles it |
|---|---|
| **Who** | Every active user holding a role that gives NomaUBL: one of the [predefined roles](./roles.md#predefined-roles), or any role that opens an entry of NomaUBL's menu. |
| **Account name** | His NomaUBL name under *Accounts on the applications* of his user (see [Users](../../../liberty/framework/build/secure/users.md)), else his user name — the name each call is made under. |
| **NomaUBL role** | The one the [role map](#role-map) gives for his roles; with several, the highest. A role the environment lacks is created first ([standard roles](./roles.md#standard-roles)); failing that, the user is skipped and the run log says so. |
| **Password** | None: the user signs in to Liberty Next and his calls name him. |
| **Administrators and superusers** | A holder of *E-invoicing administrator* and a superuser act as the application's account ([Calls made as the application's account](../../installation/application.md#as-liberty)) and need no NomaUBL account: none is made or changed for them, one they already have is left as it is — never disabled as a leaver —, and the run log says *acts as Liberty's account*. |
| **Leavers** | An account the job created whose user no longer has NomaUBL — disabled, removed, role taken away — is disabled, never deleted. |
| **Other accounts** | An account the job did not create — NomaUBL's own `admin`, an API account, the application's account — is never touched. |

Nothing is set user by user: what a user sees in NomaUBL — companies, pages, actions — is what his NomaUBL role gives. The run log lists, environment by environment, the accounts created, updated, disabled and skipped.

Running it asks **One Liberty user only (blank: every user)**, **Environments (blank: the main one only)** and **Dry run: only say what it would do** — a dry run changes nothing and says what a run would do. The job works on the main environment unless others are named: give each new environment its accounts with a run that names it.

### The role map \{#role-map\}

The role map and its rules are parameters of the job, changed in **Nomaflow → Jobs → Liberty users to NomaUBL** (*Shared params* — see [Create a job](../../../liberty/nomaflow/jobs/create.md#sections)):

| Parameter | As delivered | What it says |
|---|---|---|
| `role_map` | `nomaubl_viewer = viewer, nomaubl_operator = operator, nomaubl_developer = developer, nomaubl_admin = admin` | Each role of Liberty Next and the NomaUBL role it gives: reader → `viewer`, operator → `operator`, developer → `developer`, administrator → `admin`. |
| `role_order` | `viewer, operator, developer, admin` | From the lowest to the highest: the highest of a user's roles wins. |
| `default_role` | `viewer` | The NomaUBL role of a role that opens NomaUBL's menu without being in the map — *Reader, every application* among them. |
| `superuser_role` | blank | The least NomaUBL role a superuser gets. Blank: a superuser counts through his roles only. |
| `create_roles` | `yes` | Creates the [standard roles](./roles.md#standard-roles) an environment lacks; `no` never creates any. |

---

## Through the API \{#api\}

The same accounts are managed through NomaUBL's API (`/api/auth/users`, see the [API reference](/nomaubl/api-reference/)):

- **An update changes only the fields it is sent.** A role, a full name or an e-mail left out keeps its stored value.
- **`active` and `forcePasswordChange`** take a JSON boolean (`false`) or the text `"true"` / `"false"`: `"active": false` disables the account.
- **`localLogin`**, in each user's answer, says whether the account has a local password; `false` means it signs in through single sign-on only.

An application allowed to act for users — a role with **Act for a user** — may name the user it calls for on any route: the call then runs with that user's own rights. See [Roles → Act for a user](./roles.md#features).

---

## Access

**Setup → Users & security → Security**, *Push a Liberty user* and the users sync are given by the *E-invoicing administrator* role. On NomaUBL's side, creating, changing and deleting accounts needs the *Settings access* feature, checked by the server ([Rights checked by the server](./roles.md#server-checks)): the calls of the Security page are always made as the application's account, which holds it. Each user still saves his own full name and e-mail from his profile window — not his role nor his status.

---

## Tips & best practices

- **Run the users sync rather than creating accounts by hand.** A dry run first says which accounts would be created and with which role; switch the nightly schedule on once it reads right.
- **Match the user name to the corporate identifier** — the one of single sign-on —, even before single sign-on is set up.
- **Keep *Ask for a new password at the first local sign-in* ticked** on an account created with a password, so the user picks his own.
- **Disable rather than delete** when someone leaves: the history stays readable and the access stops at once.
- **Bind every account to a role.** Without a valid role, the user lands without permissions and sees an empty menu.
