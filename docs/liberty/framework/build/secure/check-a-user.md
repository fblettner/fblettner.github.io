---
title: Check a user
description: "Liberty Next → Administer → Access → Check a user: one person and one application, their menu as they will see it, each entry saying whether it works in read or in read and change, what is missing in words, and which of their roles gives it."
keywords: [Liberty Next, Access, check a user, permissions, roles, menu, works, read, read and change, missing permission, troubleshooting]
---

# Check a user

**Check a user** answers the question an administrator meets after every role change: *what can this person actually use?* Pick a person and an application: their menu shows as they will see it, each entry saying whether it works, at which level, what is missing when something is, and which of their roles gives it.

Access: **Liberty Next → Administer → Access → Check a user**, the third view of the page beside **Users** and **Roles**.

---

## At a glance

<svg viewBox="0 0 1320 470" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="acck-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="acck-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="acck-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="acck-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="428" rx="14" fill="url(#acck-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Access</text>
  <rect x="240.0" y="62" width="273.3333333333333" height="38" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="250.0" y="71" width="20" height="20" rx="5" fill="rgba(255,255,255,0.05)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="278.0" y="79" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Users</text>
  <text x="278.0" y="92" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Accounts, their roles and attributes</text>
  <rect x="523.3333333333333" y="62" width="273.3333333333333" height="38" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="533.3333333333333" y="71" width="20" height="20" rx="5" fill="rgba(255,255,255,0.05)" stroke="#a855f7" strokeWidth="1"/>
  <text x="561.3333333333333" y="79" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Roles</text>
  <text x="561.3333333333333" y="92" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">What each role may open and the data it sees</text>
  <rect x="806.6666666666666" y="62" width="273.3333333333333" height="38" rx="8" fill="rgba(168,85,247,0.10)" stroke="#4ade80" strokeWidth="1.2"/>
  <rect x="816.6666666666666" y="71" width="20" height="20" rx="5" fill="rgba(255,255,255,0.05)" stroke="#4ade80" strokeWidth="1"/>
  <text x="844.6666666666666" y="79" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Check a user</text>
  <text x="844.6666666666666" y="92" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">What a person can use, entry by entry</text>
  <text x="240" y="129" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">User</text>
  <rect x="269.28" y="114" width="170" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="279.28" y="128.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">jsmith  John Smith  ▾</text>
  <rect x="449.28" y="116" width="79" height="18" rx="9.0" fill="rgba(168,85,247,0.18)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="488.78" y="128.2" fill="#c084fc" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">sales_manager</text>
  <rect x="534.28" y="116" width="46" height="18" rx="9.0" fill="rgba(168,85,247,0.18)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="557.28" y="128.2" fill="#c084fc" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">reader</text>
  <text x="890" y="129" fill="#94a3b8" fontSize="9.5" textAnchor="end" fontFamily="system-ui, sans-serif">Application</text>
  <rect x="900" y="114" width="180" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="910" y="128.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">crm  Sales  ▾</text>
  <rect x="240" y="150" width="560" height="278" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="170" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">WHAT JOHN SMITH SEES IN SALES</text>
  <text x="420" y="170" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CAN THIS USER USE IT</text>
  <text x="640" y="170" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">GIVEN BY</text>
  <line x1="240" y1="178" x2="800" y2="178" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="199" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Sales</text>
  <text x="640" y="199" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace"></text>
  <line x1="240" y1="210" x2="800" y2="210" stroke="#1f2937" strokeWidth="1"/>
  <text x="270" y="229" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Customers</text>
  <rect x="420" y="217" width="123" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="481.5" y="228.2" fill="#4ade80" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✓ works · read and change</text>
  <text x="640" y="229" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">sales_manager</text>
  <line x1="240" y1="240" x2="800" y2="240" stroke="#1f2937" strokeWidth="1"/>
  <text x="270" y="259" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Orders</text>
  <rect x="420" y="247" width="123" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="481.5" y="258.2" fill="#4ade80" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✓ works · read and change</text>
  <text x="640" y="259" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">sales_manager</text>
  <line x1="240" y1="270" x2="800" y2="270" stroke="#1f2937" strokeWidth="1"/>
  <text x="270" y="289" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Sales overview</text>
  <rect x="420" y="277" width="144" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="492.0" y="288.2" fill="#fb923c" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">⚠ shown, cannot read Sales KPI</text>
  <text x="640" y="289" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">sales_manager</text>
  <line x1="240" y1="300" x2="800" y2="300" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="319" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Settings</text>
  <text x="640" y="319" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace"></text>
  <line x1="240" y1="330" x2="800" y2="330" stroke="#1f2937" strokeWidth="1"/>
  <rect x="241" y="330" width="558" height="30" fill="rgba(74,158,255,0.10)"/>
  <text x="270" y="349" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Sales reps</text>
  <rect x="420" y="337" width="127" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="483.5" y="348.2" fill="#4ade80" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✓ works · read, not change</text>
  <text x="640" y="349" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">reader</text>
  <line x1="240" y1="360" x2="800" y2="360" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="380" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Price lists · Jobs</text>
  <rect x="650" y="368" width="140" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="720.0" y="379.2" fill="#94a3b8" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">not in this user's menu</text>
  <rect x="812" y="150" width="268" height="278" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="826" y="174" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">Sales reps</text>
  <text x="826" y="190" fill="#64748b" fontSize="8.5" fontFamily="ui-monospace, monospace">screen · sales_reps</text>
  <rect x="826" y="198" width="127" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="889.5" y="209.2" fill="#4ade80" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✓ works · read, not change</text>
  <text x="826" y="236" fill="#4ade80" fontSize="8.5" fontFamily="system-ui, sans-serif">✓ Opens and reads</text>
  <text x="826" y="254" fill="#fb923c" fontSize="8.5" fontFamily="system-ui, sans-serif">✗ Sales reps (sales_reps_update)</text>
  <text x="826" y="272" fill="#fb923c" fontSize="8.5" fontFamily="system-ui, sans-serif">✗ Sales reps (sales_reps_insert)</text>
  <line x1="826" y1="290" x2="1066" y2="290" stroke="#1f2937" strokeWidth="1"/>
  <text x="826" y="308" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">To give more, open the role and set</text>
  <text x="826" y="322" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">the entry to Read and change:</text>
  <text x="826" y="338" fill="#4a9eff" fontSize="8.5" fontFamily="ui-monospace, monospace">reader</text>
  <rect x="20" y="106" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="121" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The person</text>
  <text x="30" y="134" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">their roles: a click opens one</text>
  <line x1="200" y1="123.0" x2="269.28" y2="125" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acck-arrow)"/>
  <rect x="20" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Their menu, as they see it</text>
  <text x="30" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">folders and entries</text>
  <line x1="200" y1="217.0" x2="282" y2="225" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acck-arrow)"/>
  <rect x="20" y="280" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="295" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Something missing</text>
  <text x="30" y="308" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">said in words</text>
  <line x1="200" y1="297.0" x2="440" y2="291" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acck-arrow)"/>
  <rect x="20" y="380" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="395" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Not in their menu</text>
  <text x="30" y="408" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">hidden entries, on one line</text>
  <line x1="200" y1="397.0" x2="262" y2="376" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acck-arrow)"/>
  <rect x="1120" y="106" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="121" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The application</text>
  <text x="1130" y="134" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">one menu at a time</text>
  <line x1="1120" y1="123.0" x2="1080" y2="125" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acck-arrow)"/>
  <rect x="1120" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Which role gives it</text>
  <text x="1130" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">read and change first</text>
  <line x1="1120" y1="217.0" x2="690" y2="255" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acck-arrow)"/>
  <rect x="1120" y="280" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="295" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">An entry explained</text>
  <text x="1130" y="308" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">what works, what does not</text>
  <line x1="1120" y1="297.0" x2="1060" y2="254" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acck-arrow)"/>
  <rect x="1120" y="360" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="375" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The role to open</text>
  <text x="1130" y="388" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">to give more</text>
  <line x1="1120" y1="377.0" x2="872" y2="336" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acck-arrow)"/>
</svg>

---

## Pick a person and an application \{#pick\}

| Field | Role |
|---|---|
| **User** | The person, picked by name or user name. Their roles show beside it, each one a link that opens the role in **Roles**; a disabled account carries *inactive*. |
| **Application** | The application whose menu is checked — one at a time. |

Until both are picked, the page says *Pick a user and an application: their menu is shown as they will see it, each entry saying whether it works and which role gives it.* For a superuser it says *A superuser: everything works.*

The answer is the server's own: the menu the person is shown when they sign in and the permissions each entry needs, checked with their roles — nothing is guessed in the browser.

---

## The person's menu \{#menu\}

The table **What … sees in …** lists the folders and entries of the person's menu, in menu order.

| Column | Shows |
|---|---|
| The entry | Its label, under its folder. |
| **Can this user use it** | *works · read*, *works · read and change*, *works · read, not change* (the entry opens, its changes are refused), or *shown, cannot read …* when the entry is in the menu but part of what it reads is refused — the first missing item named. A folder that only holds others says nothing of its own. |
| **Given by** | The roles that give the entry, those giving **Read and change** first. |

The entries the person is not shown are gathered on one line at the end, marked *not in this user's menu*: an entry hidden by a role, or one no role gives.

---

## An entry explained \{#detail\}

A click on an entry opens it beside the table: its label, its kind and id (`screen · sales_reps`), its verdict, then line by line:

- *Opens and reads* when it opens;
- in green, what the person may change through it;
- in red, what it cannot read; in orange, what it cannot change — each said in words: the screen and its query (`Sales reps (sales_reps_update)`), an endpoint's label, a function's description.

When something is missing, *To give more, open the role and set the entry to Read and change:* names the roles to open — a click opens one in **Roles**.

---

## Typical uses \{#uses\}

| Situation | What Check a user shows |
|---|---|
| A person says a screen is missing | Whether the entry is in their menu and, if not, that it is on the *not in this user's menu* line. |
| A person opens a screen but cannot save | *works · read, not change*, with the changes refused in orange and the role to set to **Read and change**. |
| A screen opens empty or a list stays blank | *shown, cannot read …*, naming the query, endpoint or function refused. |
| Two roles overlap | **Given by**, to see which role actually gives an entry. |

A change of role reaches a signed-in person when their session is renewed — within the hour, or at once after signing out and in —, while Check a user shows the new state at once.

---

## What's next

- [Roles and permissions](./roles-and-permissions.md) — the menus, the other access and the data scope of a role.
- [Users](./users.md) — give or take a role.
