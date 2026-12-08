---
title: Users
description: "Liberty Next → Administer → Access → Users: add local users or accounts that sign in through single sign-on only, see the OpenID Connect accounts and the roles their provider gives, assign roles, duplicate, disable or remove an account, reset passwords."
keywords: [Liberty Framework, users, Access, local user, OIDC user, single sign-on, SSO, password, duplicate user, disable user, remove user, superuser, roles assignment]
---

# Users

A **user** in Liberty is the identity that signs in and carries roles. **Liberty Next → Administer → Access → Users** is where local users are created, where the accounts that sign in through OpenID Connect appear, where roles are assigned, and where an account is duplicated, disabled or removed.

The same page manages both identity stores (TOML / database) and both identity sources (local / OpenID Connect). The differences land on **what fields are editable**: an account that signs in through single sign-on has no password here (it is the provider's).

---

## The Users tab

<svg viewBox="0 0 1200 430" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="accu-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="accu-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="accu-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="accu-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="358" rx="14" fill="url(#accu-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Access</text>
  <rect x="854" y="32" width="106" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="907.0" y="46.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⟳ Reload config</text>
  <rect x="240.0" y="62" width="233.33333333333334" height="38" rx="8" fill="rgba(168,85,247,0.10)" stroke="#4a9eff" strokeWidth="1.2"/>
  <rect x="250.0" y="71" width="20" height="20" rx="5" fill="rgba(255,255,255,0.05)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="278.0" y="79" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Users</text>
  <text x="278.0" y="92" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Accounts, their roles and attributes</text>
  <rect x="483.33333333333337" y="62" width="233.33333333333334" height="38" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="493.33333333333337" y="71" width="20" height="20" rx="5" fill="rgba(255,255,255,0.05)" stroke="#a855f7" strokeWidth="1"/>
  <text x="521.3333333333334" y="79" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Roles</text>
  <text x="521.3333333333334" y="92" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">What each role may open…</text>
  <rect x="726.6666666666667" y="62" width="233.33333333333334" height="38" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="736.6666666666667" y="71" width="20" height="20" rx="5" fill="rgba(255,255,255,0.05)" stroke="#4ade80" strokeWidth="1"/>
  <text x="764.6666666666667" y="79" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Check a user</text>
  <text x="764.6666666666667" y="92" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">What a person can use…</text>
  <rect x="240" y="119" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M242.5,124.5 L244.8,126.8 L248.8,122" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="257" y="128" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Show the disabled users (1)</text>
  <rect x="864" y="114" width="96" height="22" rx="5" fill="url(#accu-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="912.0" y="128.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Add user</text>
  <rect x="240" y="146" width="720" height="50" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="256" y="166" fill="#e2e8f0" fontSize="10" fontFamily="ui-monospace, monospace">admin — Admin User</text>
  <rect x="256" y="174" width="55" height="15" rx="7.5" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="283.5" y="184.7" fill="#fb923c" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">superuser</text>
  <rect x="316" y="174" width="39" height="15" rx="7.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="335.5" y="184.7" fill="#4a9eff" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">admin</text>
  <rect x="240" y="202" width="720" height="50" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="256" y="222" fill="#e2e8f0" fontSize="10" fontFamily="ui-monospace, monospace">jsmith — John Smith</text>
  <rect x="256" y="230" width="72" height="15" rx="7.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="292.0" y="240.7" fill="#4a9eff" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">sales_manager</text>
  <text x="337" y="241" fill="#94a3b8" fontSize="8" fontFamily="ui-monospace, monospace">company=00001,00050</text>
  <rect x="240" y="258" width="720" height="50" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="256" y="278" fill="#e2e8f0" fontSize="10" fontFamily="ui-monospace, monospace">asmith — Ann Smith</text>
  <rect x="256" y="286" width="30" height="15" rx="7.5" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="271.0" y="296.7" fill="#94a3b8" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">SSO</text>
  <rect x="291" y="286" width="72" height="15" rx="7.5" fill="rgba(168,85,247,0.18)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="327.0" y="296.7" fill="#c084fc" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">auditor · SSO</text>
  <rect x="368" y="286" width="43" height="15" rx="7.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="389.5" y="296.7" fill="#4a9eff" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">reader</text>
  <rect x="240" y="314" width="720" height="50" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="256" y="334" fill="#e2e8f0" fontSize="10" fontFamily="ui-monospace, monospace">bmartin — Bob Martin</text>
  <rect x="256" y="342" width="51" height="15" rx="7.5" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="281.5" y="352.7" fill="#94a3b8" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">disabled</text>
  <rect x="312" y="342" width="43" height="15" rx="7.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="333.5" y="352.7" fill="#4a9eff" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">reader</text>
  <rect x="20" y="66" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="81" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Three tabs</text>
  <text x="30" y="94" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">users, roles, check a user</text>
  <line x1="200" y1="83.0" x2="240" y2="80" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accu-arrow)"/>
  <rect x="20" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Disabled users</text>
  <text x="30" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">listed, or hidden by a click</text>
  <line x1="200" y1="157.0" x2="240" y2="125" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accu-arrow)"/>
  <rect x="20" y="220" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="235" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A click on a row</text>
  <text x="30" y="248" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">opens the user</text>
  <line x1="200" y1="237.0" x2="256" y2="218" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accu-arrow)"/>
  <rect x="20" y="320" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="335" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Single sign-on</text>
  <text x="30" y="348" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a role from the provider</text>
  <line x1="200" y1="337.0" x2="310" y2="294" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accu-arrow)"/>
  <rect x="1000" y="130" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="145" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Add user</text>
  <text x="1010" y="158" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">local, or SSO only</text>
  <line x1="1000" y1="147.0" x2="960" y2="125" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accu-arrow)"/>
  <rect x="1000" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Roles, attributes</text>
  <text x="1010" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">under the name</text>
  <line x1="1000" y1="267.0" x2="560" y2="241" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accu-arrow)"/>
  <rect x="1000" y="350" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="365" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Disabled</text>
  <text x="1010" y="378" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">cannot sign in</text>
  <line x1="1000" y1="367.0" x2="310" y2="350" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accu-arrow)"/>
</svg>

Each line shows the username and the full name, then the chips and the data-scope attributes (`company=00001,00050`). A click on a line opens the user. Once an account is disabled, **Show the disabled users (n)** appears above the list, ticked: unticked, the disabled accounts leave the list.

| Chip | Meaning |
|---|---|
| **superuser** (orange) | Bypasses every permission check. |
| **disabled** | The account cannot sign in — see [Disable and enable](#deactivate). |
| **SSO** | The account signs in through single sign-on (OpenID Connect). |
| **role · SSO** (purple) | A role given by the identity provider, reviewed at each sign-in — see [Roles from the provider](./sign-in.md#oidc-roles). |
| **(no roles)** | No roles assigned and not a superuser — the user signs in but sees nothing. |
| **Role names** (blue) | Each role given in Liberty, one chip per role. |

---

## Add a local user

Click **＋ Add user**. The **Add user** dialog opens with every field empty: Username, then Full name and Email side by side, Roles, Data-scope attributes, the **Active** and **superuser** boxes, **Signs in through the SSO only (no password)**, Password and **Ask for a new password at the next sign-in**.

<svg viewBox="0 0 1200 480" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="accd-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="accd-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="accd-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="accd-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="440" rx="14" fill="url(#accd-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="280" y="50" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">◎ Add user</text>
  <line x1="220" y1="64" x2="980" y2="64" stroke="#1f2937" strokeWidth="1"/>
  <text x="280" y="84" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">USERNAME</text>
  <rect x="280" y="90" width="640" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="290" y="104.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">jsmith</text>
  <text x="280" y="130" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FULL NAME</text>
  <rect x="280" y="136" width="314.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="290" y="150.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">John Smith</text>
  <text x="606.0" y="130" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">EMAIL</text>
  <rect x="606.0" y="136" width="314.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="616.0" y="150.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">jsmith@example.com</text>
  <text x="280" y="176" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ROLES</text>
  <rect x="280" y="184" width="94" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="327.0" y="196.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">sales_manager  ×</text>
  <rect x="382" y="182" width="150" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="392" y="196.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Add role  ▾</text>
  <text x="280" y="222" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DATA-SCOPE ATTRIBUTES</text>
  <rect x="280" y="228" width="150" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="290" y="242.5" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">company</text>
  <rect x="438" y="228" width="450" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="448" y="242.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">00001, 00050</text>
  <text x="908" y="243" fill="#94a3b8" fontSize="11" textAnchor="middle" fontFamily="system-ui, sans-serif">×</text>
  <rect x="280" y="256" width="170" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="290" y="270.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Add an attribute…  ▾</text>
  <rect x="280" y="291" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M282.5,296.5 L284.8,298.8 L288.8,294" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="297" y="300" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Active</text>
  <rect x="354.6" y="291" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="371.6" y="300" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">superuser</text>
  <rect x="280" y="315" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="297" y="324" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Signs in through the SSO only (no password)</text>
  <text x="280" y="348" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PASSWORD</text>
  <rect x="280" y="354" width="640" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="290" y="368.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">••••••••••</text>
  <rect x="280" y="387" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M282.5,392.5 L284.8,394.8 L288.8,390" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="297" y="396" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Ask for a new password at the next sign-in (the password given here is a temporary one)</text>
  <line x1="220" y1="412" x2="980" y2="412" stroke="#1f2937" strokeWidth="1"/>
  <rect x="917" y="424" width="43" height="22" rx="5" fill="url(#accd-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="938.5" y="438.5" fill="#e2e8f0" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save</text>
  <rect x="856" y="424" width="53" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="882.5" y="438.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Cancel</text>
  <rect x="20" y="90" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="105" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Identity</text>
  <text x="30" y="118" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">username, full name, e-mail</text>
  <line x1="200" y1="107.0" x2="280" y2="101" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accd-arrow)"/>
  <rect x="20" y="180" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="195" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Roles</text>
  <text x="30" y="208" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">picked from the list</text>
  <line x1="200" y1="197.0" x2="280" y2="193" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accd-arrow)"/>
  <rect x="20" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Data-scope attributes</text>
  <text x="30" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">feed the roles' row rules</text>
  <line x1="200" y1="267.0" x2="280" y2="239" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accd-arrow)"/>
  <rect x="20" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">SSO only</text>
  <text x="30" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">linked at the first sign-in</text>
  <line x1="200" y1="347.0" x2="280" y2="320" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accd-arrow)"/>
  <rect x="1000" y="280" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="295" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Active, superuser</text>
  <text x="1010" y="308" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">sign in; every permission</text>
  <line x1="1000" y1="297.0" x2="426.0" y2="296" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accd-arrow)"/>
  <rect x="1000" y="380" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="395" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Temporary password</text>
  <text x="1010" y="408" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">changed at the next sign-in</text>
  <line x1="1000" y1="397.0" x2="739.48" y2="392" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accd-arrow)"/>
</svg>

### Fields

| Field | Required | Notes |
|---|---|---|
| **Username** | yes | Letters, digits, underscores, dots and hyphens. Used as the sign-in handle, the JWT subject, and the audit identity. **Immutable** after creation. |
| **Full name** | no | The display name shown in headers and audit columns. |
| **Email** | no | Where a *Forgot password?* link is mailed (see [below](#forgot)), and the notifications' address. |
| **Password** | yes (for new users, unless SSO only) | At least 8 characters. Stored as an Argon2id hash, never readable back. Leave blank on edit to keep the current password. |
| **Signs in through the SSO only (no password)** | new accounts only | No local password: the account is linked to the person at their first sign-in through OpenID Connect (same username). Password and the temporary-password box are then hidden. |
| **Ask for a new password at the next sign-in** | default on for a new user | The password given here is a temporary one: the user chooses their own at the first sign-in (see [below](#first-sign-in)). Local accounts only. |
| **Roles** | no | Chip picker — type or pick from the dropdown. The dropdown lists every role configured under the Roles tab. Several roles add up — see [Predefined roles](./roles-and-permissions.md#predefined). |
| **Active** | yes (default on) | Unticked, the user can't sign in — see [Disable and enable](#deactivate). |
| **Superuser** | no | When on, bypasses every permission check and every data scope. Use sparingly. |
| **Accounts on the applications** | no | Shown when an application's connector names its users to its server: the user's name there — see [below](#accounts). |
| **Data-scope attributes** | no | Key / value pairs read by the roles' data scope — see [below](#attributes). |

Click **Save** — the user is created and the modal closes. The new user appears at the top of the list.

### Endpoints behind the scenes

| Action | Endpoint |
|---|---|
| Create | `POST /admin/access/users` |
| Update | `PATCH /admin/access/users/{username}` |
| Password change | `POST /admin/access/users/{username}/password` |
| Duplicate | `POST /admin/access/users/{username}/duplicate` |
| Disable / enable | `PATCH /admin/access/users/{username}` with `is_active` |
| Remove | `DELETE /admin/access/users/{username}` |

The TOML backend writes to `config/auth.toml` atomically; the DB backend commits to `ly2_users` / `ly2_user_roles`. Either way, the change takes effect immediately — the user can sign in with the new password right away.

---

## Edit an existing user

Click any user row to open the editor with their current values; its header holds **Duplicate**, **Disable** (or **Enable**) and **Remove** — see [below](#duplicate).

| Field | Editable | Notes |
|---|---|---|
| **Username** | no | Pinned at creation. |
| **Full name** / **Email** | yes | Update freely — for a single sign-on account they are refreshed from the provider at each sign-in. |
| **New password (optional)** | yes (local users only) | Leave blank to keep the current password. Typing a new one (8+ chars) sets it on Save. |
| **Roles** | yes | Add / remove chips. |
| **Active** | yes | Unticked and saved, the account is disabled — as with **Disable**. |
| **Superuser** | yes | Tick or untick to grant or revoke superuser. |
| **Data-scope attributes** | yes | See [below](#attributes). |

Saves go through `PATCH /admin/access/users/{username}` for the property updates and `POST /admin/access/users/{username}/password` if a new password was typed.

:::tip[When the user is signed in]
New roles, attributes or a new password take effect at the next **renewal** of the session (within the access token's lifetime — one hour by default) or after signing out and in. A disabled account is refused at once wherever it presents a token — see [Disable and enable](#deactivate).
:::

---

## Duplicate, disable, remove \{#duplicate\}

<svg viewBox="0 0 1200 470" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="accm-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="accm-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="accm-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="accm-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="440" rx="14" fill="url(#accm-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <rect x="240" y="34" width="720" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="256" y="59" fill="#4a9eff" fontSize="11" fontFamily="system-ui, sans-serif">◎</text>
  <text x="272" y="59" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">jsmith</text>
  <rect x="891" y="43" width="53" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="917.5" y="57.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Remove</text>
  <rect x="814" y="43" width="69" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="848.5" y="57.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">⊘ Disable</text>
  <rect x="726" y="43" width="80" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="766.0" y="57.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">⧉ Duplicate</text>
  <rect x="340" y="92" width="520" height="356" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="356" y="116" fill="#e2e8f0" fontSize="11.5" fontWeight="700" fontFamily="system-ui, sans-serif">⧉ Duplicate jsmith</text>
  <line x1="340" y1="128" x2="860" y2="128" stroke="#1f2937" strokeWidth="1"/>
  <rect x="356" y="138" width="488" height="96" rx="7" fill="#0a0e1a" stroke="#1f2937" strokeWidth="1"/>
  <text x="368" y="156" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Copied from jsmith:</text>
  <text x="368" y="176" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Roles:</text>
  <rect x="402.56" y="165" width="72" height="15" rx="7.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="438.56" y="175.7" fill="#4a9eff" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">sales_manager</text>
  <text x="368" y="196" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Data-scope attributes:</text>
  <rect x="478.72" y="185" width="47" height="15" rx="7.5" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="502.22" y="195.7" fill="#94a3b8" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">company</text>
  <text x="368" y="214" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">Not copied: the password, the tokens and connected clients,</text>
  <text x="368" y="226" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">the saved views and notifications. The new account is enabled.</text>
  <text x="356" y="252" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">USERNAME</text>
  <rect x="356" y="258" width="488" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="366" y="272.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">mdupont</text>
  <text x="356" y="296" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FULL NAME</text>
  <rect x="356" y="302" width="238.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="366" y="316.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Marie Dupont</text>
  <text x="606.0" y="296" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">EMAIL</text>
  <rect x="606.0" y="302" width="238.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="616.0" y="316.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">mdupont@example.com</text>
  <text x="356" y="340" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PASSWORD (OPTIONAL)</text>
  <rect x="356" y="346" width="488" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="366" y="360.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif"></text>
  <text x="356" y="384" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Empty: no password here — the account signs in through single sign-on (OIDC).</text>
  <line x1="340" y1="400" x2="860" y2="400" stroke="#1f2937" strokeWidth="1"/>
  <rect x="700" y="414" width="53" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="726.5" y="428.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Cancel</text>
  <rect x="761" y="414" width="69" height="22" rx="5" fill="url(#accm-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="795.5" y="428.5" fill="#e2e8f0" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Duplicate</text>
  <rect x="20" y="6" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="21" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Duplicate</text>
  <text x="30" y="34" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">same roles, scope, superuser</text>
  <line x1="200" y1="23.0" x2="746.0" y2="43" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accm-arrow)"/>
  <rect x="20" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">What is copied</text>
  <text x="30" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">and what is not</text>
  <line x1="200" y1="177.0" x2="356" y2="186" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accm-arrow)"/>
  <rect x="20" y="260" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="275" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The new account</text>
  <text x="30" y="288" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">its own name and e-mail</text>
  <line x1="200" y1="277.0" x2="356" y2="270" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accm-arrow)"/>
  <rect x="20" y="360" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="375" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">No password</text>
  <text x="30" y="388" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">an SSO account</text>
  <line x1="200" y1="377.0" x2="356" y2="358" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accm-arrow)"/>
  <rect x="1000" y="110" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="125" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Disable · Enable</text>
  <text x="1010" y="138" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">every token refused</text>
  <line x1="1000" y1="127.0" x2="848.5" y2="65" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accm-arrow)"/>
  <rect x="1000" y="190" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="205" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Remove</text>
  <text x="1010" y="218" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">after a confirmation</text>
  <line x1="1000" y1="207.0" x2="927.5" y2="65" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accm-arrow)"/>
  <rect x="1000" y="280" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="295" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Not on your own account</text>
  <text x="1010" y="308" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">nor the last superuser</text>
  <line x1="1000" y1="297.0" x2="878.5" y2="65" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accm-arrow)"/>
</svg>

### Duplicate a user

**Duplicate** opens *Duplicate …*: the new account's **Username**, **Full name**, **Email** and **Password (optional)**. The dialog says what is copied — the roles (with the developer access they give), the data-scope attributes (the companies…, the accounts on the applications) and the superuser flag — and what is not: *the password, the tokens and connected clients, the saved views and notifications. The new account is enabled.* Without a password, the account signs in through single sign-on, as when adding one; with one, **Ask for a new password at the next sign-in** applies.

### Disable and enable \{#deactivate\}

**Disable** applies at once — the form's other changes are not saved by it. The account signs in no more: its password, single sign-on, a refresh token, a personal token (MCP), an API token and the clients connected through it are all refused at their next use, so an open session ends within the hour. Roles, attributes and history stay; the list marks the account *disabled*. **Enable** gives it back as it was.

### Remove \{#remove\}

**Remove**, once confirmed: *The account … is removed, with the clients it connected (MCP). Its saved views, notifications and the cutover tasks naming it stay. To keep the account, disable it instead.*

**Disable** and **Remove** are refused on one's own account (*Not on your own account.*) and on the last enabled superuser (*The last enabled superuser: the installation would have none.*); the server also refuses to take the superuser flag from the last one.

From the command line: `liberty-admin duplicate-user <source> <username>`, `liberty-admin disable-user`, `liberty-admin enable-user`, `liberty-admin delete-user` ([CLI](../../../references/cli.md#liberty-admin)).

### A name used again is another account \{#same-name\}

An account removed and created again under the same name is another account: each account carries a key of its own, and the tokens issued to the removed person — refresh, personal (MCP), API, password reset, connected clients — are refused for the new one. The new person creates their own.

---

## A new password at the first sign-in \{#first-sign-in\}

An account created — or reset by an administrator — with **Ask for a new password at the next sign-in** opens on *Choose your password*: the temporary password, the new one (8+ characters) and its confirmation. Until it's done, the server refuses every call but the change itself (HTTP 403 *password change required*), so the temporary password can't be used for anything else, through the page or the API. The new password takes effect at once — no new sign-in. The same from the command line: `liberty-admin create-user … --must-change`, `liberty-admin set-password … --must-change`. An OIDC account is never asked (its password is the identity provider's).

## Forgot password \{#forgot\}

When SMTP is configured (*Liberty Next → Administer → App*, notifications), the sign-in page shows **Forgot password?**. The user gives their **username and the account's e-mail**; when both match an active local account, a link is mailed to that address. The link works **once and for an hour** — it is bound to the password it was issued for, so any password change, the reset included, ends it. The page answers the same whether or not the two match, so it never tells who has an account; requests are limited per address. The link points at **Public address** (*App*, `[app] public_url`) — set it when users reach the server through a reverse proxy or another name; blank, the browser's address is used.

## Accounts on the applications \{#accounts\}

An application may call a server that works for each Liberty user under his own name — NomaUBL, through its connector's [acting-user header](../../connectors.md#api-acting-user), reads each user's inbox and rights that way. When a user is known there under another name, **Accounts on the applications**, in the user form, holds it: one field per application whose connector names its users (*The user’s name on the server each application calls, when it differs from his name here (the server must know it). Empty: his user name here.*). Left empty, the field shows the user name that is sent; for a connector that signs a token per user and has no such fallback, *none: this application cannot name him*.

The value is kept as one of the user's attributes, under the name the connector reads.

---

## Data-scope attributes \{#attributes\}

A role's [data scope](./roles-and-permissions.md#data-scope) can take its values from the user instead of listing them: a rule *Company (CO) = user.company* lets one role serve every subsidiary, each user seeing their own companies.

In the user form, **Data-scope attributes** holds one row per attribute: a key (`company`) and a value (`00001, 00050` — a comma makes a list). **Add an attribute…** suggests the keys the roles already use. A user who lacks the attribute a rule needs sees no row through that rule.

The users list shows the attributes on each card (`company=00001,00050`), and the user sees them, with their data scope in words, in their **Profile** window. A user holding `mcp:use` or `token:api` also finds an **Access tokens** tab there — see [Connect Claude (MCP)](../../mcp.md#token) and [A token for another system](./sign-in.md#api-token). From the command line: `liberty-admin set-attributes alice company=00001,00050`.

---

## Single sign-on accounts \{#sso\}

An account that signs in through OpenID Connect is found, linked or created at its first sign-in — see [Sign-in → What happens at an OIDC sign-in](./sign-in.md#oidc-account). Liberty keeps **one account per person**: a person who already has an account — the same username, else the same verified e-mail — is linked to it and signs in through single sign-on from then on; a local password it had is removed.

The list marks these accounts **SSO**, and each role the provider gives **role · SSO** (*given by the identity provider (single sign-on): changed at each sign-in*). Their editor is the same, but:

| Field | Notes |
|---|---|
| **Username** | Pinned, as for a local account. |
| **Full name** / **Email** | Refreshed from the provider's claims at each sign-in: change them at the provider. |
| **Password** | None here: the provider holds it. |
| **Roles** | The roles given here stay. The roles the provider gives are added at each sign-in, and taken away once it no longer sends them. |
| **Active** | Unticked, the sign-in is refused even with valid tokens from the provider: *Your account is disabled. Ask an administrator.* |
| **Superuser** | As for a local account. |

**Onboarding.** With roles from the provider or **Roles given to a created account** set (see [Sign-in](./sign-in.md#oidc-roles)), a new person lands with their roles. Otherwise their account is created without roles: they sign in but see nothing until a role is given here. To prepare an account before the first sign-in, add it with **Signs in through the SSO only (no password)**, the same username as the provider sends, and its roles: it is linked at the first sign-in.

---

## What you actually do — typical workflows

### Onboard a local hire

1. *Liberty Next → Administer → Access → Users → ＋ Add user*.
2. Username = corporate handle, password = a one-time string they'll change, email = their address.
3. Assign roles per their team (`analyst`, `reporter`, …).
4. Save.
5. Send them the temporary credentials through whatever channel your company uses.
6. They sign in with it and land on *Choose your password* — with **Ask for a new password at the next sign-in** ticked (the default), nothing else opens until they've set their own.

### Onboard a single sign-on hire

1. With roles mapped from the provider, nothing to do: they sign in and get their roles.
2. Otherwise, either prepare the account beforehand (**Signs in through the SSO only (no password)** and its roles), or let them sign in once and assign their roles in *Liberty Next → Administer → Access → Users*.
3. [Check a user](./check-a-user.md) shows what they can use.

### Onboard someone like a colleague

1. Open the colleague, **Duplicate**.
2. Give the username, name, e-mail — and a password, or none for single sign-on.
3. **Duplicate**: the new account has the colleague's roles, attributes and superuser flag.

### Change a user's password (you're the admin)

1. *Liberty Next → Administer → Access → Users*, click the user.
2. Type the new password in the **New password** field (8+ chars); tick **Ask for a new password at the next sign-in** to make it a temporary one.
3. Save.
4. Tell the user. They sign in with the new password (and, if temporary, choose their own); their existing session keeps working until the access token expires.

With SMTP configured, users can also reset it themselves — [Forgot password?](#forgot).

### Take an account away

1. Open the user, **Disable**: every token is refused at its next use and the open session ends within the hour.
2. To end every session at once, change the JWT signing secret (`LIBERTY_JWT_SECRET`) and restart: every token of every user is invalidated.
3. Once the account is no longer needed, **Remove** it.

---

## Common pitfalls

| Mistake | Symptom | Fix |
|---|---|---|
| A single sign-on account has no roles after its first sign-in. | Neither the provider's roles nor **Roles given to a created account** apply to it. | Assign roles here, or map the provider's groups — see [Sign-in](./sign-in.md#oidc-roles). |
| A role removed from a single sign-on account comes back. | The provider still sends it: it is given again at each sign-in. | Change the person's groups at the provider, or the mapping. |
| Editing a single sign-on account's email reverts on next sign-in. | The provider's claim wins at each sign-in. | Edit the email at the provider. |
| Changing a user's role doesn't take effect immediately. | The session still carries the old roles. | They sign out and in — or wait for the renewal, within the hour. |
| A user with an attribute-based scope sees nothing. | The user has no value for the attribute the rule reads. | Add it under **Data-scope attributes**. |
| **Disable** or **Remove** is greyed out. | It is your own account, or the last enabled superuser. | Another administrator does it, or another superuser is made first. |
| Marking a user superuser to fix a permission gap. | Works, but bypasses every check — including ones the user shouldn't be bypassing. | Add the missing permission to one of their roles instead — [Check a user](./check-a-user.md) names it. |

---

## What's next

- [Roles and permissions](./roles-and-permissions.md) — what to assign once a user is created.
- [Check a user](./check-a-user.md) — what a person can use, entry by entry.
- [Sign-in](./sign-in.md) — how users actually authenticate.
- [Encrypted secrets](./encrypted-secrets.md) — the 🔒 toggle for credentials elsewhere in the framework.
