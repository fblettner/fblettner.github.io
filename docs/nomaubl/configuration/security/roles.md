---
title: Roles
description: "Manage NomaUBL's roles in Setup → Users & security → Security → Roles: five stages — Access (features, pages, entry forms), Actions (only the actions ticked), Companies, Row filters, Members —, Copy, Create the standard roles (operator, developer), the predefined e-invoicing roles and Reader, every application, actions offered by the user's NomaUBL role, and the rights the server checks."
keywords: [NomaUBL, roles, permissions, RBAC, F564254, page permissions, action whitelist, row filter, settings access, read-only, companies, copy role, standard roles, predefined roles, reader, JD Edwards, SAP, NetSuite, custom ERP]
---

# Roles

NomaUBL's **roles** decide what each account sees and may do. Access: **Setup → Users & security → Security**, tab **Roles**. Each role bundles:

- the **features** and the **pages** it reaches, and the invoice **entry forms** it uses;
- the **actions** it may perform (resend, delete, push a status…);
- its **data scope** — the companies it is restricted to and optional **row filters** that narrow the rows by value;
- its **members**, the accounts holding it.

Roles are application-wide and source-agnostic — they apply equally whether NomaUBL is plugged into JD Edwards, SAP, NetSuite or a custom ERP. The default roles `admin` and `viewer` are created by **Initialize the database** ([NomaUBL database](../database-connectors/nomaubl.md#initialize)); `operator` and `developer` by [Create the standard roles](#standard-roles).

---

## At a glance

<svg viewBox="0 0 1200 560" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nlrole-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nlrole-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nlrole-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nlrole-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="18" width="760" height="514" rx="14" fill="url(#nlrole-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Security</text>
  <rect x="240" y="62" width="120" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="274.0" y="77.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Accounts</text>
  <rect x="309" y="63" width="50" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="334.0" y="77.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Roles</text>
  <rect x="240" y="98" width="162" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="321.0" y="112.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Create the standard roles</text>
  <rect x="240" y="130" width="180" height="250" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <rect x="250" y="140" width="160" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="330.0" y="154.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ New</text>
  <rect x="250" y="172" width="160" height="42" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="260" y="189" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="ui-monospace, monospace">admin</text>
  <text x="260" y="204" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Full access</text>
  <rect x="250" y="222" width="160" height="42" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="260" y="239" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="ui-monospace, monospace">developer</text>
  <text x="260" y="254" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Documents, XSL, processing</text>
  <rect x="250" y="272" width="160" height="42" rx="6" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="260" y="289" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="ui-monospace, monospace">operator</text>
  <text x="260" y="304" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Reads and acts on invoices</text>
  <rect x="250" y="322" width="160" height="42" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="260" y="339" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="ui-monospace, monospace">viewer</text>
  <text x="260" y="354" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Read-only</text>
  <rect x="432" y="130" width="528" height="380" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="446" y="152" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="ui-monospace, monospace">operator</text>
  <rect x="446.0" y="164" width="95.2" height="42" rx="7" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="454.0" y="180" fill="#4a9eff" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ACCESS</text>
  <text x="454.0" y="196" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">24 of 47 pages</text>
  <rect x="547.2" y="164" width="95.2" height="42" rx="7" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="555.2" y="180" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ACTIONS</text>
  <text x="555.2" y="196" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">15 actions</text>
  <rect x="648.4" y="164" width="95.2" height="42" rx="7" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="656.4" y="180" fill="#c084fc" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">COMPANIES</text>
  <text x="656.4" y="196" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">every company</text>
  <rect x="749.6" y="164" width="95.2" height="42" rx="7" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="757.6" y="180" fill="#fb923c" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ROW FILTERS</text>
  <text x="757.6" y="196" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">every row</text>
  <rect x="850.8" y="164" width="95.2" height="42" rx="7" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="858.8" y="180" fill="#4a9eff" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MEMBERS</text>
  <text x="858.8" y="196" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">2 account(s)</text>
  <text x="446" y="226" fill="#94a3b8" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">WHAT THE ROLE IS FOR</text>
  <rect x="446" y="232" width="500" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="456" y="246.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Reads and acts on invoices — resend, review, status, e-mail</text>
  <text x="446" y="272" fill="#94a3b8" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">FEATURES</text>
  <rect x="446.0" y="280" width="119.0" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <rect x="454.0" y="289" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="471.0" y="298" fill="#cbd5e1" fontSize="8" fontFamily="system-ui, sans-serif">Settings access</text>
  <rect x="571.0" y="280" width="119.0" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <rect x="579.0" y="289" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="596.0" y="298" fill="#cbd5e1" fontSize="8" fontFamily="system-ui, sans-serif">Read-only mode</text>
  <rect x="696.0" y="280" width="119.0" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <rect x="704.0" y="289" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="721.0" y="298" fill="#cbd5e1" fontSize="8" fontFamily="system-ui, sans-serif">MCP access</text>
  <rect x="821.0" y="280" width="119.0" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <rect x="829.0" y="289" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="846.0" y="298" fill="#cbd5e1" fontSize="8" fontFamily="system-ui, sans-serif">Act for a user</text>
  <text x="446" y="330" fill="#94a3b8" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">PAGES (NONE TICKED: EVERY PAGE)</text>
  <text x="446" y="348" fill="#4a9eff" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">NAVIGATION  ·  14 of 18 ticked  ·  All  None</text>
  <rect x="446.0" y="356" width="160.7" height="30" rx="6" fill="rgba(74,158,255,0.08)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="454.0" y="366" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M456.5,371.5 L458.8,373.8 L462.8,369" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="471.0" y="375" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Billing overview</text>
  <rect x="612.7" y="356" width="160.7" height="30" rx="6" fill="rgba(74,158,255,0.08)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="620.6666666666666" y="366" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M623.1666666666666,371.5 L625.4666666666666,373.8 L629.4666666666666,369" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="637.6666666666666" y="375" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Operations</text>
  <rect x="779.3" y="356" width="160.7" height="30" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <rect x="787.3333333333333" y="366" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="804.3333333333333" y="375" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">IT dashboard</text>
  <rect x="446.0" y="392" width="160.7" height="30" rx="6" fill="rgba(74,158,255,0.08)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="454.0" y="402" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M456.5,407.5 L458.8,409.8 L462.8,405" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="471.0" y="411" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">E-Invoicing</text>
  <rect x="612.7" y="392" width="160.7" height="30" rx="6" fill="rgba(74,158,255,0.08)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="620.6666666666666" y="402" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M623.1666666666666,407.5 L625.4666666666666,409.8 L629.4666666666666,405" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="637.6666666666666" y="411" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">E-Documents</text>
  <rect x="779.3" y="392" width="160.7" height="30" rx="6" fill="rgba(74,158,255,0.08)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="787.3333333333333" y="402" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M789.8333333333333,407.5 L792.1333333333332,409.8 L796.1333333333332,405" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="804.3333333333333" y="411" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Statuses sent</text>
  <text x="446" y="448" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">SYNC · PROCESSING · UBL · EXTRACT · MANAGEMENT · DOCUMENTATION · ENTRY FORMS …</text>
  <rect x="902" y="474" width="44" height="22" rx="5" fill="url(#nlrole-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="924.0" y="488.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save</text>
  <rect x="839" y="474" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="866.5" y="488.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Cancel</text>
  <rect x="759" y="474" width="72" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="795.0" y="488.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Duplicate</text>
  <rect x="696" y="474" width="55" height="22" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="723.5" y="488.5" fill="#f87171" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Delete</text>
  <rect x="20" y="98" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="113" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Create the standard roles</text>
  <text x="30" y="126" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">operator and developer</text>
  <line x1="200" y1="115.0" x2="240" y2="109" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlrole-arrow)"/>
  <rect x="20" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The roles</text>
  <text x="30" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">picked one opens beside</text>
  <line x1="200" y1="307.0" x2="250" y2="310" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlrole-arrow)"/>
  <rect x="20" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">+ New</text>
  <text x="30" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a role from nothing</text>
  <line x1="200" y1="167.0" x2="250" y2="151" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlrole-arrow)"/>
  <rect x="1000" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Five stages</text>
  <text x="1010" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">each says what it grants</text>
  <line x1="1000" y1="177.0" x2="950" y2="185" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlrole-arrow)"/>
  <rect x="1000" y="280" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="295" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Features</text>
  <text x="1010" y="308" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">settings, read-only, MCP, acting</text>
  <line x1="1000" y1="297.0" x2="950" y2="294" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlrole-arrow)"/>
  <rect x="1000" y="370" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="385" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Pages by menu group</text>
  <text x="1010" y="398" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">none ticked: every page</text>
  <line x1="1000" y1="387.0" x2="950" y2="380" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlrole-arrow)"/>
  <rect x="1000" y="470" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="485" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Save</text>
  <text x="1010" y="498" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">keeps what was not changed</text>
  <line x1="1000" y1="487.0" x2="940" y2="485" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlrole-arrow)"/>
</svg>

---

## The roles \{#roles-list\}

The roles are listed on the left, each with its name and what it is for; the one picked opens beside the list. **+ New** starts a role from nothing — its **Role** name is then free, locked once created.

- **Copy**, in a role's row menu, asks **The new role's name** and, if wanted, **What it is for (blank: the role's own, marked a copy)**, then creates the role with the same grants — pages, features, actions, companies, row filters, entry forms. Pages and actions NomaUBL no longer knows are left out, and the answer names them; a role whose pages have all been retired is not copied, since without a page it would reach them all.
- **Create the standard roles**, above the list, creates `operator` and `developer` where the environment lacks them — see [The standard roles](#standard-roles).
- **Delete**, at the bottom of the role, removes it after a confirmation — see [Delete a role](#delete-a-role).

A role opens in **five stages**, each saying what it grants: *Access* (*n of m pages*), *Actions* (*every action* or their number), *Companies*, *Row filters* (*every row* when none) and *Members* (*n account(s)*). **Save** writes the role, **Cancel** drops the changes, **Duplicate** starts a new role from it. A save starts from the role as it stands: what was not changed — pages, actions, companies, row filters — is kept.

---

## Stage — Access

**Role**, **What the role is for**, then what the role reaches: its features, its pages, its entry forms.

### Features \{#features\}

Four cards to tick, each with what it does:

| Feature | Help text | Effect |
|---|---|---|
| **Settings access** | *Can open the Settings page (template / connector editing)* | Lets the role change NomaUBL's settings, accounts and roles — checked by the server ([Rights checked by the server](#server-checks)). |
| **Read-only mode** | *No edit / delete / resend actions, even on permitted pages* | Members can browse but every write action is disabled — overrides the *Actions* stage entirely. |
| **MCP access** | *Can connect Claude (Desktop, Code) to this instance under their account* | Lets the user's Claude client call the instance — see [Claude (MCP)](../../application/claude-mcp.md). No role has it by default. |
| **Act for a user** | *An application signed in with this role may open a named user's notification inbox with a signed token* | For the account an application calls NomaUBL's API with: it may name, on any call, the user it calls for, through a short-lived token signed with the secret shared with NomaUBL (*Acting user secret*, [Global settings](../system/global.md#authentication)). The call then runs with that user's rights — his pages, companies, row filters and actions —, as his own session would, and reads his own notification inbox; a change made this way is logged with both names. A refused token is answered *forbidden* (HTTP 403). No role has it by default; the account of the screens needs it — see [Every call as the signed-in user](../../installation/application.md#acting-user). |

### Pages \{#allowed-pages\}

**Pages (none ticked: every page)** shows one group per menu group — *Navigation*, *Sync*, *Processing*, *UBL*, *Extract*, *Management*, *Documentation* —, each page a card with what it gives (*The invoice list: detail, lifecycle, PDF and UBL, and the actions on an invoice.*). Each group says how many pages are ticked (*6 of 18 ticked*) and offers **All** / **None**.

#### Pages by group \{#allowed-pages-groups\}

| Group | Pages (id) |
|---|---|
| **Navigation** | Billing overview (`synthese`), Operations (`dashboard`), Statistics (`statistics`), IT dashboard (`techdashboard`), E-Invoicing (`invoices`), E-Documents (`edocuments`), E-Reporting (`ereporting`), Statuses sent (`cdarstatuses`), E-Directory (`edirectory`), VAT declaration (`vatdeclaration`), Reports (`reports`), Explorer (`explorer`), Notifications (`notifications`), then the five views of **Diagnostics**: Integration errors (`integrationerrors`), Processing log (`processinglog`), Failures (`errors`), Server log (`serverlog`), AI usage (`aiusage`). |
| **Sync** | Fetch Input (`fetchinput`), Fetch Import (`import`), Fetch Statuses (`retrievestatuses`), Scheduled Jobs (`scheduledjobs`). |
| **Processing** | Process Document (`process`), Extract & Process (`extractandprocess`), Process API (`processapi`). |
| **UBL** | UBL Validation (`validate`), XSL Editor (`xsleditor`), XML Viewer (`xmlviewer`), UBL Defaults (`ubldefaults`). |
| **Extract** | Extract from Archive (`extract`), Extract FTP (`extractftp`), Extract from BIP (`extractbip`, *JD Edwards-specific*). |
| **Management** | Documents (`documents`), PDF Templates (`pdftemplates`), Actions (`actions`), Notification Rules (`notificationrules`), Watched Folders (`watchfolders`), File Versions (`fileversions`), Promotion (`promotion`). |
| **Documentation** | Release Notes (`releasenotes`), Upgrade History (`upgradehistory`), Status Reference (`statusreference`), Reason Codes (`reasoncodes`), UBL Reference (`ublreference`), Business Rules (`businessrules`, which also opens Schematrons), Developer (`xref`), API Reference (`apireference`). |

#### Hints and rules \{#allowed-pages-rules\}

- **Diagnostics** is one page with five views: each view is a grant of its own, and the menu shows *Diagnostics* as soon as one of them is granted. See [Diagnostics](../../application/diagnostics/overview.md).
- **Statuses sent** lists the statuses sent to the platform as lifecycle status flows (CDAR); the upgrade gives it to every role that has E-Reporting. Sending and checking them also takes the *Run batch jobs* action (`integration.run`).
- **Scheduled Jobs** covers every job — polls, batch jobs, daily digests, auto-retries, lifecycle checks, retention. Running, pausing or saving a job also requires the *Run batch jobs* action (`integration.run`). See [Scheduled jobs](../../sync/scheduled-jobs/overview.md).
- **Watched Folders** grants the configuration of the folders; their schedule is on *Scheduled Jobs*.
- **Promotion** also requires the *Settings access* feature. See [Promotion](../../management/promotion.md).
- **Developer** opens the [Developer reference](../../references/developer.md): tables, configuration keys, flows, impact, API.
- **Billing overview** and **Statistics** are pages of their own, checked by the server and by the tools of the AI assistant.
- **Business Rules** also opens [Schematrons](../../references/schematrons.md).

Rules:

- **None ticked = every page.** An unfiltered role sees everything.
- The `admin` role created at initialisation receives every page listed above. On an existing installation, **Initialize the database** adds the pages the `admin` role lacks; a page can also be ticked by hand.

### Entry forms \{#entry-forms\}

When at least one [entry form](../entry-forms.md) exists, **Entry forms** lists them to tick, and **Entry form opened first** picks the form the invoice editor opens on. A role without any form keeps the complete editor.

---

## Stage — Actions

What the role may **do** on the pages it reaches.

- **Only the actions ticked** off *(default)*: the role may perform every action its pages allow.
- **Only the actions ticked** on: **Actions allowed** shows the actions grouped by view, each with what it does; only those ticked are allowed. None ticked has the effect of *Read-only mode*.

*Read-only mode*, under Access, blocks every action whatever is ticked here.

### Action catalog \{#action-catalog\}

| Group | Action | Key | Effect |
|---|---|---|---|
| **Invoices** | Create | `invoice.create` | The *New invoice* button of the [E-Invoicing](../../application/invoices.md) list. |
| **Invoices** | Edit | `invoice.edit` | Update invoice fields from the invoice window or the invoice editor. |
| **Invoices** | Edit UBL / change type | `invoice.edit-ubl` | Change the transaction type of an invoice or edit its stored UBL as text, from the UBL tab of the [document window](../../application/edocuments.md#ubl-tab-actions); look up or set an invoice's platform UUID. A role restricted to a list of actions does not have it until it is ticked. |
| **Invoices** | Mark reviewed | `invoice.review` | Mark invoices in error as reviewed by customer service, or clear the mark — [invoice list and window](../../application/invoices.md#mark-reviewed). |
| **Invoices** | Delete | `invoice.delete` | Hard-delete an invoice and all its child records. |
| **Invoices** | Delete lifecycle event | `invoice.lifecycle-delete` | Remove a single status event from an invoice history; the header realigns on the last remaining event. |
| **Invoices** | Resend to PA | `invoice.resend` | Submit / re-submit an invoice (or a bulk batch) to the PA. |
| **Invoices** | Push status (PA) | `invoice.status.pa` | Send a status to the platform as a lifecycle status flow (CDAR): *Payment received* (212 Encaissée) on an issued invoice, the buyer's statuses on a received one (the *Set a status* window, platform target). |
| **Invoices** | Push status (DB) | `invoice.status.db` | Directly update a status in the database, bypassing the PA — the break-fix path used when the PA round-trip is broken. |
| **Invoices** | Validate UBL | `invoice.validate` | Run XSD + Schematron validation against the stored UBL. |
| **Invoices** | Download UBL | `invoice.download` | Read the raw UBL XML — the *Download UBL* button and the `/xml` route. |
| **Invoices** | Preset actions | `invoice.preset-action` | Use the per-status preset buttons (Resend on 9904, …) of the seller actions. |
| **Invoices** | Custom actions | `invoice.custom-action` | Use the custom buttons defined in [Actions](../../management/actions.md). |
| **Invoices** | Email PDF | `invoice.email` | Send the rendered PDF by e-mail, and *Send by email* an issued invoice to its buyer with its readable PDF (invoice window, E-Documents). |
| **Lists** | Share views | `listview.share` | Share one's [saved views](../../application/saved-views.md) with every user. Saving private views needs no grant. |
| **E-Reporting** | Generate batch | `ereporting.generate` | Build a new e-report from the *Generate* dialog. |
| **E-Reporting** | Resend batch | `ereporting.resend` | Re-submit an existing e-report to the platform. |
| **Integration ops** | Run batch jobs | `integration.run` | Run the import, the status retrieval and the other jobs by hand; send and check the statuses sent; the platform UUID check; the processing routes (process, validate, BI Publisher extraction…). |

:::info
The invoice window renders parties, lines, VAT summary and notes from the stored UBL, which is **read-open** (still subject to row filters and page visibility). Only the explicit *Download UBL* is gated by `invoice.download` — view-only roles can therefore read the invoice without the right to extract the raw XML.
:::

### Actions follow the user's NomaUBL role \{#nomaubl-rights\}

The screens ask NomaUBL, as the signed-in user, which actions his NomaUBL role grants, and keep the answer a minute. On the **E-Invoicing**, **E-Documents** (and a document's UBL), **E-reporting**, **Statuses sent** and **Scheduled jobs** screens, under **Integrity**, and in the invoice window, an action is offered only when both allow it: the menu entry his role opens, and his NomaUBL role through the action's key. *New invoice* appears only with `invoice.create`.

A read-only NomaUBL role grants no action; a NomaUBL without sign-in grants them all. When NomaUBL cannot answer, these actions are hidden.

---

## Stage — Companies

**Companies (none: every company)**: the company codes (`KCO`) the role is restricted to.

- **None = every company.** Leaving the list empty gives the role every company of the database.
- Picking even one company restricts the role to the companies picked.

---

## Stage — Row filters \{#row-filters\}

A finer restriction: on a field, the role is limited to one or more **exact values** — typically an external customer who sees only the invoices issued to its own alpha key (`UHALKY`). Each filter is a line of its own, added, changed or removed through its form:

| Field | Description |
|---|---|
| **Filtered on** | The field: first the keys of every table (*Document number*, *Document type*, *Company*), then NomaUBL's columns, each named with its scope — the document (F564230, every linked table), the invoice (F564231), the validation findings (F564236), the processing log, e-reporting. |
| **Values (any of them passes)** | One or more values; a row passes when it holds any of them. |

### Combination rules

| Pattern | Combined as |
|---|---|
| Several **values** on the **same field** | `OR` — the role sees rows that match **any** of the values. |
| Several **filters** on different fields | `AND` — the role sees only rows that match **every** filter. |
| **Companies** + row filters | `AND` — both must be satisfied. |

### Where row filters apply

A row filter is **not** a screen hint — it is enforced everywhere a forbidden row could otherwise leak:

- **Every list that has the field**, under the name that list gives it (customer, activity code, job, UBL number, status…). A list without the field ignores the filter: a role restricted to the `FATAL` severity keeps its invoices, documents and dashboards and sees only the fatal findings.
- The **dashboards** — Billing overview, Operations, Statistics, status counts — and the **E-Documents** window, which opens under the same rules as its list.
- **Per-row routes** — lifecycle, lines, XML download, PDF render, status push, delete, resend, e-mail.
- The **rendered PDF** — a forbidden row cannot even be turned into a PDF.

Forbidden rows return the same **"not found"** answer as genuinely missing data, so a call cannot be used to probe for invoices a role should not know exist.

---

## Stage — Members

The accounts holding the role: **User name**, **Full name**, **Enabled**. Read only — an account's role is changed in [Users](./users.md).

---

## The standard roles \{#standard-roles\}

NomaUBL ships two roles, `admin` and `viewer`. **Create the standard roles** adds `operator` and `developer` where the environment picked lacks them, with a dry run if wanted (*Only say what it would do*); the [users sync](./users.md#users-sync) does the same before giving them to users. A role that exists is never changed, `admin` and `viewer` included.

| NomaUBL role | Mirrors | Gives |
|---|---|---|
| `operator` | *E-invoicing operator* | The dashboards, the invoices, the e-documents, e-reporting, the VAT declaration, the e-directory, the notifications, the audit report, the diagnostics and the e-invoicing documentation; every invoice action but deleting an invoice, deleting a lifecycle event and editing the raw UBL. No settings. |
| `developer` | *E-invoicing developer* | The documents, the XSL editor, the UBL defaults, the PDF templates, processing and extraction, the e-documents, the diagnostics and the documentation, with the action `integration.run` that NomaUBL asks on its processing routes (process, validate, BI Publisher extraction…). No invoice action, no settings. |

Both cover every company. Their definitions are parameters of the users sync job (`define_role_operator`, `define_role_developer`; a `define_role_<name>` defines a role of your own), changed in **Nomaflow → Jobs → Liberty users to NomaUBL**. A `developer` role created earlier in an environment keeps what it had: add `integration.run` to it by hand.

---

## Predefined roles \{#predefined-roles\}

The menus, screens and pages are given by the roles of Liberty Next. Four predefined roles come with NomaUBL, and one reads every application; add them under **Liberty Next → Administer → Access → Roles → Add a predefined role…** (see [Predefined roles](../../../liberty/framework/build/secure/roles-and-permissions.md#predefined)), then give them to the users.

| Role | What it gives | NomaUBL role (role map) |
|---|---|---|
| **E-invoicing reader** | The overviews, the invoices and the documents, an invoice whole, the VAT declaration, e-reporting, the statuses sent, the audit report, the e-directory, the Data Explorer, the notifications (read and marked read, in the bell too), the release notes and the e-invoicing references; the reference data and the invoice templates, read only. Changes nothing; not the IT dashboard. | `viewer` |
| **E-invoicing operator** | What the reader reads, and the actions on an invoice or a selection: resend, reprocess, review, status, fix the buyer, e-mail, NomaUBL's actions; the statuses sent; invoices made from the reference data, his own invoice templates, invoices sent to the ERP. | `operator` |
| **E-invoicing administrator** | Everything NomaUBL's menu offers: the IT dashboard and its recoveries, the jobs, the setup editors, the settings, the security and the users sync, deleting an invoice; the invoice editor, the reference data, the invoice templates and the ERP integrations, changed. | `admin` |
| **E-invoicing developer** | How documents become invoices: the Document editor, the XSL editor, the UBL defaults, PDF to XML, the PDF templates, the *Processing* pages to try them, the e-documents, the diagnostics and the documentation. Not *Actions*, *File versions*, *Promotion*, *Security* nor *Settings*. | `developer` |
| **Reader, every application** | Every screen, page and dashboard of every application and the Data Explorer, read; the reports run. Changes nothing: no status asked of the platform, no job run but the reports. | `viewer` (its default role) |

A role given a page **in read** gets what only reads on it — the converted UBL, a platform UUID looked up, an e-report's XML, a file version's download, the audit report's file, an integrity check's run, the previews, a sign-in test, one's own notifications —, and nothing that changes. A user sees a menu entry when his role opens it; an action is offered when his NomaUBL role grants it too ([above](#nomaubl-rights)). The [users sync](./users.md#users-sync) gives each user the NomaUBL role that matches his roles.

---

## Rights checked by the server \{#server-checks\}

The grants are not only a matter of what the screens show: the server checks them on every change, whatever the client that sends it. With sign-in off, nothing is checked.

### Accounts, roles and database

Creating, changing or deleting a [user account](./users.md) or a role, and running **Initialize the database**, need the *Settings access* feature. Each user still saves their own full name and email from their profile window.

A role created with a page or an action NomaUBL does not know is refused (HTTP 400), the unknown ids named in the answer. A role changed later keeps any id it holds, so an older role stays editable.

### Invoices and documents \{#invoice-checks\}

Each action on an invoice or a document checks its key from the [action catalog](#action-catalog) **before** the invoice is looked up: a user without the right gets the same refusal whether the invoice exists or not. A refusal carries the code `forbidden` and the key of the missing right.

- **Saving an invoice** needs *Edit* (`invoice.edit`) for an existing invoice, which must also be visible to the role, and *Create* (`invoice.create`) or *Edit* for a new one. A read-only account cannot save an invoice.
- **Downloading the converted file** of a document needs *Download UBL* (`invoice.download`).
- A role without a list of actions (such as `admin`) may do every action; a role restricted to a list must include the actions its users need.

### A user's effective rights \{#auth-me\}

`GET /api/auth/me` answers the user of the request — with his role, pages, companies and the actions he may really do — and `via`, the application account the call came through when an application acts for him (blank for a direct call). It is how the screens offer each user only the actions his role grants. See the [API reference](/nomaubl/api-reference/).

### Settings

Changing settings needs the *Settings access* feature, or the page that edits that kind of settings:

| Settings | Page that also allows the change |
|---|---|
| Document settings | *Documents* or *Process Document* |
| PDF templates, and the default PDF template | *PDF Templates* |
| Notification rules | *Notification Rules* |
| Daily digests, auto-retries, lifecycle checks, batch jobs | *Scheduled Jobs* |
| Watched folders | *Watched Folders* |
| Action bindings and custom actions | *Actions* |
| Everything else | — (*Settings access* only) |

Trying a notification rule or a digest really sends it: it needs *Notification Rules* (a rule) or *Scheduled Jobs* (a digest), or the *Settings access*. What a save may contain is described in [Checks on save](../settings-overview.md#save-checks).

### Server files

The screens reach only the environment's own folders and the folders its settings name; a hidden file (a name starting with a dot, such as the master key) and any path containing `..` are refused. Reading stays open to every signed-in user within those folders; with *Settings access*, any folder of the server can still be browsed to pick one in a settings editor. Writing takes only stylesheets and data files — `xml`, `xsl`, `xslt`, `sch`, `json`, `txt`, `csv` — and needs the *Settings access* or the page that does it:

| Operation | Page that allows it |
|---|---|
| Save a stylesheet or an XML file | *XSL Editor*, *XML Viewer* or *UBL Defaults* |
| Copy a file (*New Transform*) | *XSL Editor* |
| Upload a file to process | *Process Document* or *UBL Validation* |
| Upload or restore a version, export or import a package | *File Versions* |

---

---

## How grants are stored

Every grant is one row in `F564254`. The shape:

```text
F564254
  PMROLE       — role name (FK to F564251.RLNAME)
  PMCRAPPID    — grant type: 'page' / 'company' / 'feature' / 'action'
                              / 'row-filter'
  PMCRAPPVAL   — grant value, encoded per type:
                   page             → page id          (e.g. 'invoices')
                   company          → KCO code         (e.g. '00001')
                   feature          → flag             ('settings', 'readonly', 'actions-whitelist')
                   action           → action key       (e.g. 'invoice.delete')
                   row-filter       → 'column=value'   (e.g. 'UHALKY=123456')
  PMENABL      — '1' enabled / '0' disabled (used during dialect-specific bootstrapping)
```

Row-filter grants are stored as flat `column=value` strings — one row per `(column, value)` pair. The *Row filters* stage shows them one filter per field, its values together.

Adding a future permission dimension becomes an INSERT in this same table — no DDL change required.

Running *Initialize the database* again is harmless: after `F564254` was dropped, it re-seeds the default `admin` and `viewer` grants without touching the role rows. The initialisation log gives the number of grants inserted.

---

## Delete a role \{#delete-a-role\}

**Delete**, at the bottom of a role, asks for a confirmation, then removes the role and every grant row in `F564254` keyed by it. The accounts that held it keep their account but lose every permission until they are given another role: check its *Members* stage first.

---

## Access

**Setup → Users & security → Security** and *Create the standard roles* are given by the *E-invoicing administrator* role. On NomaUBL's side, creating, changing and deleting roles needs the *Settings access* feature: the calls of the Security page are always made as the application's account, which holds it.

---

## Tips & best practices

- **Create one role per profile, not per individual.** `operator`, `auditor`, `customer_<name>` are simpler to maintain than per-user roles.
- **Keep the predefined roles close to the role map.** A user's NomaUBL role then follows the role given to him, and the actions offered match the menu he sees.
- **Grant *Settings access* sparingly** — to a small administration group.
- **Pair *Read-only mode* with *Only the actions ticked* off** for audit accounts — both layers reinforce each other.
- **Use the companies to keep companies apart.** Leaving the list empty gives the role every company.
- **Row filters first, actions second** when scoping an external user. The row filter hides what the user should not see; the actions control what he can do with what he sees.
- **A role sees the Operations dashboard as a whole or not at all.** To keep a team on business figures only, grant the Billing overview and Statistics without Operations.
- **Copy rather than rebuild.** Starting from an existing role with one or two grants changed is faster — and closer to the source role's intent.
- **Re-run *Initialize the database*** if the default `admin` or `viewer` grants are missing — it re-seeds them without touching the other roles.
