---
title: Roles and permissions
description: "Liberty Next roles in Access → Roles: the roles grouped by application, each in four tabs — Menus (Hidden / Read / Read and change per folder or entry, a ticked page working with its functions), Other access, Data scope, People —, Duplicate and Delete, the predefined roles that follow the delivery, and the data scope that restricts which rows a role sees — by company, by any dictionary item, from a user attribute."
keywords: [Liberty Next, roles, permissions, Access, menu tree, read, read and change, hidden, other access, predefined roles, follow the delivery, duplicate role, delete role, liberty:develop, reader, liberty_reader, data scope, row-level security, dd_prefix, user attributes, "#USER", auth.toml]
---

# Roles and permissions

A role answers two questions: **what** its holders may open (menus, pages, queries, dashboards, the assistant) and **which rows** they see. Users receive roles; a user with several roles gets the sum of them. A role is mostly a few ticks on an application's menu — a folder in read, another in read and change —, and the applications ship ready-made ones.

Access: **Liberty Next → Administer → Access → Roles**. The roles are listed on the left, grouped by the application that ships them; the role picked opens beside it, in four tabs: **Menus**, **Other access**, **Data scope** and **People**. What one person can actually use is shown by the third view of the page, [Check a user](./check-a-user.md).

:::info[JD Edwards roles]
This page is about the roles of Liberty Next itself. JD Edwards EnterpriseOne roles and their security are managed in NomaJDE.
:::

---

## At a glance

<svg viewBox="0 0 1320 676" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="accr-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="accr-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="accr-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="accr-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="640" rx="14" fill="url(#accr-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Access</text>
  <rect x="974" y="32" width="106" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1027.0" y="46.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⟳ Reload config</text>
  <rect x="922" y="32" width="44" height="22" rx="5" fill="url(#accr-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="944.0" y="46.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save</text>
  <rect x="853" y="32" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="883.5" y="46.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Discard</text>
  <rect x="240.0" y="66" width="273.3333333333333" height="38" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="250.0" y="75" width="20" height="20" rx="5" fill="rgba(255,255,255,0.05)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="278.0" y="83" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Users</text>
  <text x="278.0" y="96" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Accounts, their roles and attributes</text>
  <rect x="523.3333333333333" y="66" width="273.3333333333333" height="38" rx="8" fill="rgba(168,85,247,0.10)" stroke="#a855f7" strokeWidth="1.2"/>
  <rect x="533.3333333333333" y="75" width="20" height="20" rx="5" fill="rgba(255,255,255,0.05)" stroke="#a855f7" strokeWidth="1"/>
  <text x="561.3333333333333" y="83" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Roles</text>
  <text x="561.3333333333333" y="96" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">What each role may open and the data it sees</text>
  <rect x="806.6666666666666" y="66" width="273.3333333333333" height="38" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="816.6666666666666" y="75" width="20" height="20" rx="5" fill="rgba(255,255,255,0.05)" stroke="#4ade80" strokeWidth="1"/>
  <text x="844.6666666666666" y="83" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Check a user</text>
  <text x="844.6666666666666" y="96" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">What a person can use, entry by entry</text>
  <rect x="240" y="116" width="140" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="130.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">⌕ Search a role…</text>
  <rect x="388" y="116" width="82" height="22" rx="5" fill="url(#accr-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="429.0" y="130.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Add role</text>
  <rect x="240" y="146" width="230" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="160.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Add a predefined role…  ▾</text>
  <rect x="240" y="176" width="230" height="340" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="196" fill="#64748b" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">LIBERTY NEXT</text>
  <text x="460" y="196" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="system-ui, sans-serif">1</text>
  <rect x="248" y="204" width="214" height="38" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="256" y="219" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Liberty developer</text>
  <text x="256" y="233" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Builds the applications in Liber…</text>
  <text x="456" y="227" fill="#94a3b8" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">1 person</text>
  <text x="250" y="260" fill="#64748b" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">NOMASX1</text>
  <text x="460" y="260" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="system-ui, sans-serif">2</text>
  <rect x="248" y="268" width="214" height="38" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="256" y="283" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Auditor</text>
  <text x="256" y="297" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Reads the reviews and the licenc…</text>
  <text x="456" y="291" fill="#94a3b8" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">3 people</text>
  <rect x="248" y="312" width="214" height="38" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="256" y="327" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Security officer</text>
  <text x="256" y="341" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Reviews the security</text>
  <text x="456" y="335" fill="#94a3b8" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">1 person</text>
  <text x="250" y="368" fill="#64748b" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">YOUR OWN ROLES</text>
  <text x="460" y="368" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="system-ui, sans-serif">3</text>
  <rect x="248" y="376" width="214" height="38" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="256" y="391" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="ui-monospace, monospace">admin</text>
  <text x="256" y="405" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Full access · Full access (wildc…</text>
  <text x="456" y="399" fill="#94a3b8" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">2 people</text>
  <rect x="248" y="420" width="214" height="38" rx="7" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="256" y="435" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="ui-monospace, monospace">sales_manager</text>
  <text x="256" y="449" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Orders and customers: read and c…</text>
  <text x="456" y="443" fill="#94a3b8" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">4 people</text>
  <rect x="248" y="464" width="214" height="38" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="256" y="479" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="ui-monospace, monospace">reader</text>
  <text x="256" y="493" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Read-only users</text>
  <text x="456" y="487" fill="#94a3b8" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">—</text>
  <rect x="484" y="116" width="596" height="530" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="500" y="140" fill="#4a9eff" fontSize="12" fontFamily="system-ui, sans-serif">◈</text>
  <text x="516" y="140" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="ui-monospace, monospace">sales_manager</text>
  <rect x="1012" y="126" width="52" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1038.0" y="140.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Delete</text>
  <rect x="927" y="126" width="77" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="965.5" y="140.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">⧉ Duplicate</text>
  <text x="500" y="166" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DESCRIPTION</text>
  <rect x="500" y="172" width="564" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="510" y="186.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Orders and customers: read and change</text>
  <line x1="484" y1="206" x2="1080" y2="206" stroke="#1f2937" strokeWidth="1"/>
  <text x="500" y="224" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Menus</text>
  <line x1="500" y1="232" x2="525.2" y2="232" stroke="#4a9eff" strokeWidth="2"/>
  <text x="541.2" y="224" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Other access · 2</text>
  <text x="637.84" y="224" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Data scope · 1</text>
  <text x="724.4000000000001" y="224" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">People · 4</text>
  <text x="1064" y="224" fill="#94a3b8" fontSize="8" textAnchor="end" fontFamily="system-ui, sans-serif">Tick an entry: it works. more</text>
  <line x1="484" y1="233" x2="1080" y2="233" stroke="#1f2937" strokeWidth="1"/>
  <text x="500" y="258" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Baseline</text>
  <rect x="548" y="246" width="141" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="549" y="247" width="64" height="18" rx="4" fill="rgba(255,69,58,0.18)" stroke="#f87171" strokeWidth="1"/>
  <text x="581.0" y="259.0" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">⊘ No access</text>
  <line x1="614" y1="250" x2="614" y2="262" stroke="#334155" strokeWidth="1"/>
  <text x="651.5" y="259.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">✓ Full access</text>
  <text x="699" y="259" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">nothing, plus what you allow below</text>
  <rect x="500" y="276" width="564" height="302" rx="7" fill="#0a0e1a" stroke="#1f2937" strokeWidth="1"/>
  <rect x="500" y="276" width="564" height="28" rx="7" fill="#1e293b" stroke="#1f2937" strokeWidth="1"/>
  <text x="510" y="294" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">▾</text>
  <text x="522" y="294" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">crm</text>
  <text x="546" y="294" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">· the whole application · 5 of 7 shown</text>
  <rect x="863" y="281" width="193" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="886.5" y="293.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">By entry</text>
  <line x1="910" y1="285" x2="910" y2="295" stroke="#334155" strokeWidth="1"/>
  <text x="929.5" y="293.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Hidden</text>
  <rect x="950" y="282" width="28" height="16" rx="4" fill="rgba(50,215,75,0.18)" stroke="#4ade80" strokeWidth="1"/>
  <text x="964.0" y="293.0" fill="#4ade80" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Read</text>
  <line x1="979" y1="285" x2="979" y2="295" stroke="#334155" strokeWidth="1"/>
  <text x="1017.5" y="293.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Read and change</text>
  <rect x="501" y="306" width="562" height="30" fill="rgba(74,158,255,0.07)"/>
  <line x1="500" y1="336" x2="1064" y2="336" stroke="#1f2937" strokeWidth="1"/>
  <text x="510" y="325" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">▾</text>
  <text x="524" y="325" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Sales</text>
  <text x="853" y="325" fill="#94a3b8" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">3 of 3 shown</text>
  <rect x="863" y="312" width="193" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="886.5" y="324.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">By entry</text>
  <line x1="910" y1="316" x2="910" y2="326" stroke="#334155" strokeWidth="1"/>
  <text x="929.5" y="324.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Hidden</text>
  <line x1="949" y1="316" x2="949" y2="326" stroke="#334155" strokeWidth="1"/>
  <text x="964.0" y="324.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Read</text>
  <rect x="980" y="313" width="75" height="16" rx="4" fill="rgba(74,158,255,0.20)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1017.5" y="324.0" fill="#4a9eff" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Read and change</text>
  <rect x="501" y="336" width="562" height="30" fill="rgba(74,158,255,0.07)"/>
  <line x1="500" y1="366" x2="1064" y2="366" stroke="#1f2937" strokeWidth="1"/>
  <text x="542" y="355" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Customers</text>
  <rect x="778" y="343" width="56" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="806.0" y="354.2" fill="#4ade80" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✓ works</text>
  <rect x="842" y="342" width="214" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="843" y="343" width="66" height="16" rx="4" fill="rgba(255,255,255,0.08)" stroke="#64748b" strokeWidth="1"/>
  <text x="876.0" y="354.0" fill="#e2e8f0" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">As its folder</text>
  <line x1="910" y1="346" x2="910" y2="356" stroke="#334155" strokeWidth="1"/>
  <text x="929.5" y="354.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Hidden</text>
  <line x1="949" y1="346" x2="949" y2="356" stroke="#334155" strokeWidth="1"/>
  <text x="964.0" y="354.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Read</text>
  <line x1="979" y1="346" x2="979" y2="356" stroke="#334155" strokeWidth="1"/>
  <text x="1017.5" y="354.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Read and change</text>
  <rect x="501" y="366" width="562" height="30" fill="rgba(74,158,255,0.07)"/>
  <line x1="500" y1="396" x2="1064" y2="396" stroke="#1f2937" strokeWidth="1"/>
  <text x="542" y="385" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Orders</text>
  <rect x="778" y="373" width="56" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="806.0" y="384.2" fill="#4ade80" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✓ works</text>
  <rect x="842" y="372" width="214" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="843" y="373" width="66" height="16" rx="4" fill="rgba(255,255,255,0.08)" stroke="#64748b" strokeWidth="1"/>
  <text x="876.0" y="384.0" fill="#e2e8f0" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">As its folder</text>
  <line x1="910" y1="376" x2="910" y2="386" stroke="#334155" strokeWidth="1"/>
  <text x="929.5" y="384.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Hidden</text>
  <line x1="949" y1="376" x2="949" y2="386" stroke="#334155" strokeWidth="1"/>
  <text x="964.0" y="384.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Read</text>
  <line x1="979" y1="376" x2="979" y2="386" stroke="#334155" strokeWidth="1"/>
  <text x="1017.5" y="384.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Read and change</text>
  <rect x="501" y="396" width="562" height="30" fill="rgba(74,158,255,0.07)"/>
  <line x1="500" y1="426" x2="1064" y2="426" stroke="#1f2937" strokeWidth="1"/>
  <text x="542" y="415" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Sales overview</text>
  <rect x="778" y="403" width="56" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="806.0" y="414.2" fill="#4ade80" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✓ works</text>
  <rect x="842" y="402" width="214" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="843" y="403" width="66" height="16" rx="4" fill="rgba(255,255,255,0.08)" stroke="#64748b" strokeWidth="1"/>
  <text x="876.0" y="414.0" fill="#e2e8f0" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">As its folder</text>
  <line x1="910" y1="406" x2="910" y2="416" stroke="#334155" strokeWidth="1"/>
  <text x="929.5" y="414.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Hidden</text>
  <line x1="949" y1="406" x2="949" y2="416" stroke="#334155" strokeWidth="1"/>
  <text x="964.0" y="414.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Read</text>
  <line x1="979" y1="406" x2="979" y2="416" stroke="#334155" strokeWidth="1"/>
  <text x="1017.5" y="414.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Read and change</text>
  <rect x="501" y="426" width="562" height="30" fill="rgba(50,215,75,0.06)"/>
  <line x1="500" y1="456" x2="1064" y2="456" stroke="#1f2937" strokeWidth="1"/>
  <text x="510" y="445" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">▾</text>
  <text x="524" y="445" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Settings</text>
  <text x="853" y="445" fill="#94a3b8" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">1 of 2 shown</text>
  <rect x="863" y="432" width="193" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="864" y="433" width="45" height="16" rx="4" fill="rgba(255,255,255,0.08)" stroke="#64748b" strokeWidth="1"/>
  <text x="886.5" y="444.0" fill="#e2e8f0" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">By entry</text>
  <line x1="910" y1="436" x2="910" y2="446" stroke="#334155" strokeWidth="1"/>
  <text x="929.5" y="444.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Hidden</text>
  <line x1="949" y1="436" x2="949" y2="446" stroke="#334155" strokeWidth="1"/>
  <text x="964.0" y="444.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Read</text>
  <line x1="979" y1="436" x2="979" y2="446" stroke="#334155" strokeWidth="1"/>
  <text x="1017.5" y="444.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Read and change</text>
  <rect x="501" y="456" width="562" height="30" fill="rgba(50,215,75,0.06)"/>
  <line x1="500" y1="486" x2="1064" y2="486" stroke="#1f2937" strokeWidth="1"/>
  <text x="542" y="475" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Sales reps</text>
  <rect x="778" y="463" width="56" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="806.0" y="474.2" fill="#4ade80" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✓ works</text>
  <rect x="842" y="462" width="214" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="843" y="463" width="66" height="16" rx="4" fill="rgba(255,255,255,0.08)" stroke="#64748b" strokeWidth="1"/>
  <text x="876.0" y="474.0" fill="#e2e8f0" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">As its folder</text>
  <line x1="910" y1="466" x2="910" y2="476" stroke="#334155" strokeWidth="1"/>
  <text x="929.5" y="474.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Hidden</text>
  <line x1="949" y1="466" x2="949" y2="476" stroke="#334155" strokeWidth="1"/>
  <text x="964.0" y="474.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Read</text>
  <line x1="979" y1="466" x2="979" y2="476" stroke="#334155" strokeWidth="1"/>
  <text x="1017.5" y="474.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Read and change</text>
  <rect x="501" y="486" width="562" height="30" fill="rgba(255,69,58,0.08)"/>
  <line x1="500" y1="516" x2="1064" y2="516" stroke="#1f2937" strokeWidth="1"/>
  <text x="542" y="505" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Price lists</text>
  <rect x="842" y="492" width="214" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="876.0" y="504.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">As its folder</text>
  <rect x="911" y="493" width="37" height="16" rx="4" fill="rgba(255,69,58,0.18)" stroke="#f87171" strokeWidth="1"/>
  <text x="929.5" y="504.0" fill="#f87171" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Hidden</text>
  <line x1="949" y1="496" x2="949" y2="506" stroke="#334155" strokeWidth="1"/>
  <text x="964.0" y="504.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Read</text>
  <line x1="979" y1="496" x2="979" y2="506" stroke="#334155" strokeWidth="1"/>
  <text x="1017.5" y="504.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Read and change</text>
  <rect x="501" y="516" width="562" height="30" fill="rgba(50,215,75,0.06)"/>
  <line x1="500" y1="546" x2="1064" y2="546" stroke="#1f2937" strokeWidth="1"/>
  <text x="510" y="535" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">▾</text>
  <text x="524" y="535" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Jobs</text>
  <text x="853" y="535" fill="#94a3b8" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">0 of 2 shown</text>
  <rect x="863" y="522" width="193" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="864" y="523" width="45" height="16" rx="4" fill="rgba(255,255,255,0.08)" stroke="#64748b" strokeWidth="1"/>
  <text x="886.5" y="534.0" fill="#e2e8f0" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">By entry</text>
  <line x1="910" y1="526" x2="910" y2="536" stroke="#334155" strokeWidth="1"/>
  <text x="929.5" y="534.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Hidden</text>
  <line x1="949" y1="526" x2="949" y2="536" stroke="#334155" strokeWidth="1"/>
  <text x="964.0" y="534.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Read</text>
  <line x1="979" y1="526" x2="979" y2="536" stroke="#334155" strokeWidth="1"/>
  <text x="1017.5" y="534.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Read and change</text>
  <rect x="501" y="546" width="562" height="30" fill="rgba(50,215,75,0.06)"/>
  <line x1="500" y1="576" x2="1064" y2="576" stroke="#1f2937" strokeWidth="1"/>
  <text x="542" y="565" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Monthly close</text>
  <rect x="842" y="552" width="214" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="843" y="553" width="66" height="16" rx="4" fill="rgba(255,255,255,0.08)" stroke="#64748b" strokeWidth="1"/>
  <text x="876.0" y="564.0" fill="#e2e8f0" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">As its folder</text>
  <line x1="910" y1="556" x2="910" y2="566" stroke="#334155" strokeWidth="1"/>
  <text x="929.5" y="564.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Hidden</text>
  <line x1="949" y1="556" x2="949" y2="566" stroke="#334155" strokeWidth="1"/>
  <text x="964.0" y="564.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Read</text>
  <line x1="979" y1="556" x2="979" y2="566" stroke="#334155" strokeWidth="1"/>
  <text x="1017.5" y="564.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Read and change</text>
  <text x="500" y="602" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Show the 7 permission(s) it writes</text>
  <line x1="500" y1="604" x2="661.84" y2="604" stroke="#64748b" strokeWidth="0.8"/>
  <rect x="20" y="110" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="125" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Predefined roles</text>
  <text x="30" y="138" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">not yet added, by application</text>
  <line x1="200" y1="127.0" x2="240" y2="157" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accr-arrow)"/>
  <rect x="20" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Grouped by application</text>
  <text x="30" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Liberty Next first, yours last</text>
  <line x1="200" y1="217.0" x2="250" y2="196" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accr-arrow)"/>
  <rect x="20" y="380" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="395" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">How many hold it</text>
  <text x="30" y="408" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">open it: the People tab</text>
  <line x1="200" y1="397.0" x2="456" y2="443" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accr-arrow)"/>
  <rect x="1120" y="470" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="485" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Works</text>
  <text x="1130" y="498" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">what it gives, on hover</text>
  <line x1="1120" y1="487.0" x2="808" y2="479" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accr-arrow)"/>
  <rect x="20" y="530" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="545" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Hidden</text>
  <text x="30" y="558" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">taken out of an allowed folder</text>
  <line x1="200" y1="547.0" x2="560" y2="501" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accr-arrow)"/>
  <rect x="20" y="600" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="615" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Running a job</text>
  <text x="30" y="628" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">needs Read and change</text>
  <line x1="200" y1="617.0" x2="580" y2="561" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accr-arrow)"/>
  <rect x="1120" y="60" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="75" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Save · Discard</text>
  <text x="1130" y="88" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">in the page header</text>
  <line x1="1120" y1="77.0" x2="883" y2="54" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accr-arrow)"/>
  <rect x="1120" y="130" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="145" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Duplicate · Delete</text>
  <text x="1130" y="158" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">delete refused while held</text>
  <line x1="1120" y1="147.0" x2="1064" y2="137" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accr-arrow)"/>
  <rect x="1120" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Four tabs</text>
  <text x="1130" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">menus, other, scope, people</text>
  <line x1="1120" y1="217.0" x2="677.84" y2="214" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accr-arrow)"/>
  <rect x="1120" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Whole application</text>
  <text x="1130" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">what every folder follows</text>
  <line x1="1120" y1="307.0" x2="1050" y2="290" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accr-arrow)"/>
  <rect x="1120" y="380" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="395" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A folder in Read and change</text>
  <text x="1130" y="408" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">its entries follow it</text>
  <line x1="1120" y1="397.0" x2="1050" y2="321" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accr-arrow)"/>
  <rect x="1120" y="560" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="575" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">As its folder</text>
  <text x="1130" y="588" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">nothing of its own</text>
  <line x1="1120" y1="577.0" x2="902" y2="567" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accr-arrow)"/>
</svg>

---

## The roles list \{#list\}

| Element | What it does |
|---|---|
| **Search a role…** | Keeps the roles whose name, label, description or application hold every word typed. |
| **Add role** | Opens an empty role: its **Role name** is asked once and cannot change afterwards. |
| **Add a predefined role…** | The roles the installed applications ship and that are not added yet, by application — see [Predefined roles](#predefined). Not shown once all of them are added. |
| The groups | Liberty Next's own roles first, then each application's (`nomasx1`, `nomafile · Files`…), then **Your own roles**, each with how many roles it holds. |
| A role | Its label — a predefined role's, in the reader's language —, its description, preceded by *Full access* for a role that allows everything, and how many people hold it (*2 people*, or *—*). |

Opening another role, adding one or switching to another view with changes not saved asks first: *This role holds changes that are not saved. Leave it and lose them?*

---

## A role \{#role\}

The panel shows the role's label (and its name beside it for a predefined role), the mark *From the delivery · follows each upgrade* on a predefined role that follows the delivery, then the **Description**, the only field that changes once the role exists. **Save** and **Discard** are in the page header, as in every editor; *unsaved changes* shows beside them while the role holds edits.

| Button | Effect |
|---|---|
| **Duplicate** | A new role with the same rights and the same data scope, titled *Copy of …*, its role name left to fill in. Inactive while the role has unsaved changes. |
| **Delete** | Removes the role once confirmed (*The role … is removed.*). Refused while someone holds it, naming them: *Held by …: give them another role first.* |

| Tab | Holds |
|---|---|
| **Menus** | The baseline and the applications' menus — [below](#access). |
| **Other access** · n | What the menus do not say — [below](#other). |
| **Data scope** · n | The rules that restrict the rows — [Data scope](#data-scope). |
| **People** · n | Who holds the role. It is given or taken in **Users**. |

---

## The Menus tab \{#access\}

### Baseline

| Choice | Meaning |
|---|---|
| **No access** | Nothing, plus what the menus and the other access allow. |
| **Full access** | Everything: *With full access everything is already allowed: here, only "Hidden" changes something.* The role shows *Full access* in the list. |

### The menu tree

One block per application — `crm · the whole application · 5 of 7 shown` —, with the same folders and entries as its sidebar. Applications and folders start folded; the application a predefined role is made for comes first. Each line carries its choice in words:

| Choice | On an entry | On a folder, or the whole application |
|---|---|---|
| **As its folder** / **By entry** | **As its folder**: nothing of its own, the entry takes its folder's choice (its tooltip says which). | **By entry**: nothing of its own, each entry inside decides. |
| **Hidden** | The entry is taken away, even from a role with full access. | The folder and everything in it. |
| **Read** | The screen opens with what it reads: its read query, the lists behind its dropdowns, the tabs of its record form, its dashboards' queries. A page, and the screen's actions, are given the functions their application marks as reading only — a download, a preview, a check. | Every entry inside that has no choice of its own. |
| **Read and change** | Read, plus what writes or acts: the screen's update, insert and delete, the queries and endpoints that change data run by its actions, the other functions they call, every function of a page — and **running a job**. | Every entry inside that has no choice of its own. |

**works.** An entry the role's holders will see carries a green *works* tag; hovering it lists what the tick gives — *Read gives:* …, *Read and change adds:* …. A folder says how many of its entries are shown (`3 of 3 shown`).

The tab's line *Tick an entry: it works.* opens the rest of the help with **more**. Under the tree, **Show the N permission(s) it writes** lists what the role is saved with.

That is all the role stores: the node in read, or in read and change — so a role is a few lines whatever the size of the application, and **it follows its folder**: a screen an upgrade adds to a folder the role allows is covered without touching the role.

How the choices combine:

- **The nearest choice decides.** An entry set to **Read** inside a folder in **Read and change** stays read-only; a **Hidden** entry is taken out of an allowed folder.
- **A deny by name wins over everything**: a *Deny* rule on a query, under **Other access**, refuses that query whatever the menus give.
- **Following a row click to another screen gives that screen in read only**: changing it needs its own entry in **Read and change**.
- **Running a job is part of Read and change**: reading never starts anything. A job entry is shown to who may run it.

Typical roles:

- *Everything except the Security folder*: **Full access**, then **Hidden** on the Security folder.
- *Only the Reports folder*: **No access**, then **Read** on the Reports folder.
- *Orders and customers in change, the rest in read*: **Read** on the whole application, **Read and change** on the Sales folder.

A role written with one permission per entry and per query — by hand, with the CLI — is read as the same choices; saved from the editor, it is written in the short form.

### A page an application ships \{#pages\}

Ticking a page is enough for it to work. A page reads and acts through its application's functions, and its menu entry gives them, read from the page itself: in **Read**, the functions the application marks as reading only; in **Read and change**, all of them. A function the application does not mark as reading only needs **Read and change**: a page in **Read** never acts. A screen's actions follow the same rule: a function one of them calls that only reads — download a file, preview a document, run a check — is given by **Read**, so a reader may download, preview or open what the screen offers; its other functions need **Read and change**. A framework page asks its own permission, which the entry gives the same way — the Explorer on a model `explorer:<app>:<model>`, the jobs' pages `nomaflow:view`, the tests' pages `tests:view`.

---

## Other access \{#other\}

*What the menus do not say: a whole connector, a query, an endpoint, the assistant, the jobs, building the applications.* Pick **Allow** or **Deny**, the type, the item, then **Add**: each rule shows as a green (allow) or red (deny) chip, removed by its cross.

| Type | Grants |
|---|---|
| Connector (all queries) | Every query of a connector. |
| Query | One query — for a screen reached from a button or a link rather than from the menu. |
| API endpoint | One endpoint of an API connector. First in its list, **Call the /api routes from another system — create an API token** (`token:api`): see [A token for another system](./sign-in.md#api-token). |
| Dashboard | One dashboard. |
| Data Explorer | One explorer model, or every model of an app — see [Data Explorer](../../explorer/overview.md#access). |
| Job | One Nomaflow job, or **Every job (run)** (`job:*`), for a job no menu entry in **Read and change** covers: its menu item and its page — files, parameters, run, cancel, logs of every run. See [Run a job from an application's menu](../../../nomaflow/jobs/run-from-menu.md#access). |
| nomaflow | **Follow the jobs** (`nomaflow:view`) — the Jobs, Schedule and Job Runs pages, the runs and their logs; **Create and edit jobs** (`nomaflow:edit`) — create, change, pause and resume jobs; it runs SQL and Python without row scope. See [Nomaflow administration](../../../nomaflow/administration.md#permissions). |
| Tests | **See the test suites and their results** (`tests:view`), **Play the tests (and see them)** (`tests:run`), **Write the tests: suites, cases, steps (and play them)** (`tests:edit`) — each includes the one before. See [Tests](../tests.md#access). |
| AI assistant | **AI assistant** (`ai:chat`): the assistant, and the *Ask the assistant* buttons — on a screen's rows, a dashboard card, a failed job run. **AI tools from an external client (MCP) — create a personal access token** (`mcp:use`): see [Connect Claude (MCP)](../../mcp.md). **AI assistant — add, change or delete a record through its screen, run one of its actions, run a job (with the screen's or the job's own permissions)** (`ai:write`): see [Write through a screen](../../ai-assistant.md#write). What the assistant then reaches depends on the role's other rules — see [AI assistant](../../ai-assistant.md#access). |
| Liberty Next | **Build the applications in Liberty Next (connectors, screens, menus, actions, Studio, packages) — not Administer** (`liberty:develop`): see [Developers](./developers.md). |
| Pattern (expert) | A permission written by hand, such as `sql:sales:report_*`. |

---

## Predefined roles \{#predefined\}

The applications ship ready-made roles — NomaSX1 an *Auditor*, a *Security officer*, a *Licence manager*, an *Administrator*; NomaJDE a *Master data steward*, a *Security administrator*, a *Developer*, a *Platform operator*, a *Cutover lead*, a *Reader*, an *Administrator*; NomaUBL, NomaHub and Files theirs —, a reader of every application, *Reader, every application*, and Liberty Next one of its own, the *Liberty developer* (see [Developers](./developers.md#role)). **Add a predefined role…** lists those not added yet, by application; picking one opens it as a new role, its name, description and rights filled in, ready to **Save**. The list follows the applications installed and covered by the licence: an install or an upgrade brings their new predefined roles.

A predefined role names menu folders in **Read** or in **Read and change** — which give what their screens and pages need —, plus the few rights no menu entry gives, such as the notification bell or a report's files. It never takes anything away: a person may hold several roles — a security officer who is also the licence manager — and **their rights add up**.

### The readers \{#readers\}

**Reader, every application** (`liberty_reader`) reads NomaSX1, NomaJDE, NomaUBL and the jobs: every screen, page and dashboard, the Data Explorer, the pages' readings refreshed, the reports run — from the **Reports** page and the jobs that only produce a report. It changes nothing: no JD Edwards instance restarted, no INI read, no OMW project, no security plan applied, no database sampling, no NomaUBL status asked of the platform. NomaHub and Files are left out: their rights are their own. NomaJDE's *Reader* does the same on NomaJDE alone, and NomaSX1's *Auditor* is its reader, the *Licensing review* included. To let a reader do one more thing — start the database sampling —, **Duplicate** the role and add it to the copy.

### A predefined role follows the delivery \{#follow\}

Saved from the list, a predefined role carries the mark *From the delivery · follows each upgrade*: what a later upgrade adds to it or withdraws reaches the people who hold it, and what was changed here — a folder added, an entry hidden — is kept.

A predefined role that does not follow the delivery shows instead what following it would add and take away — **more** lists the permissions — and the button **Follow the delivery**. Once confirmed, the role becomes what the delivery ships today and follows each upgrade; what had been added to it is taken away.

An application removed from the installation leaves its predefined roles, and the roles of other applications that name it, as delivered: their rights on it give nothing while it is away and work again when it comes back.

---

## Data scope — which rows \{#data-scope\}

The **Data scope** tab restricts the rows a role sees, on every screen, export, dashboard, report and assistant answer that reads a SQL connector. A role without any rule sees every row.

<svg viewBox="0 0 1200 408" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="accs-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="accs-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="accs-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="accs-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="368" rx="14" fill="url(#accs-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <rect x="236" y="34" width="12" height="14" rx="3" fill="none" stroke="#4a9eff" strokeWidth="1.3"/>
  <text x="256" y="46" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="ui-monospace, monospace">sales</text>
  <line x1="220" y1="60" x2="980" y2="60" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="78" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Menus</text>
  <text x="320" y="78" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Data scope · 2</text>
  <line x1="306" y1="86" x2="460" y2="86" stroke="#4a9eff" strokeWidth="2"/>
  <line x1="220" y1="87" x2="980" y2="87" stroke="#1f2937" strokeWidth="1"/>
  <rect x="236" y="100" width="728" height="30" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="248" y="119" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Company (CO) = user.company</text>
  <rect x="790" y="107" width="80" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="830.0" y="118.2" fill="#f87171" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">deny if absent</text>
  <rect x="890" y="107" width="31" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="905.5" y="118.2" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">crm</text>
  <rect x="236" y="136" width="728" height="30" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="248" y="155" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">and MCU not in 00099</text>
  <text x="250" y="200" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">New rule</text>
  <rect x="310.81600000000003" y="186" width="178" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="311.81600000000003" y="187" width="97" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="360.31600000000003" y="200.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Dictionary item</text>
  <line x1="409.81600000000003" y1="191" x2="409.81600000000003" y2="203" stroke="#334155" strokeWidth="1"/>
  <text x="449.31600000000003" y="200.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Column name</text>
  <text x="250" y="222" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DICTIONARY ITEM</text>
  <rect x="250" y="228" width="344.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="260" y="242.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">CO — Company</text>
  <text x="582.0" y="242.5" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">▾</text>
  <text x="606.0" y="222" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CONNECTOR</text>
  <rect x="606.0" y="228" width="344.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="616.0" y="242.5" fill="#475569" fontSize="9.5" fontFamily="system-ui, sans-serif">Any connector</text>
  <text x="938.0" y="242.5" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">▾</text>
  <rect x="250" y="262" width="234" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="251" y="263" width="82" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="292.0" y="276.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Fixed values</text>
  <line x1="334" y1="267" x2="334" y2="279" stroke="#334155" strokeWidth="1"/>
  <text x="409.0" y="276.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">From the user's attribute</text>
  <rect x="606.0" y="268" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="623.0" y="277" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Exclude these values instead</text>
  <text x="250" y="296" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">VALUES</text>
  <rect x="250" y="302" width="700" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="260" y="317.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif"></text>
  <rect x="258" y="306" width="49" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="282.5" y="317.2" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">00001 ×</text>
  <rect x="313" y="306" width="49" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="337.5" y="317.2" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">00050 ×</text>
  <text x="250" y="353" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">A query without this item:</text>
  <rect x="391.04" y="338" width="198" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="392.04" y="339" width="97" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="440.54" y="352.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">is unrestricted</text>
  <line x1="490.04" y1="343" x2="490.04" y2="355" stroke="#334155" strokeWidth="1"/>
  <text x="539.54" y="352.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">returns nothing</text>
  <rect x="890" y="338" width="60" height="22" rx="5" fill="url(#accs-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="920.0" y="352.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Add</text>
  <rect x="236" y="180" width="728" height="192" rx="8" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <rect x="20" y="60" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="75" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">One line per rule</text>
  <text x="30" y="88" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a role's rules are ANDed</text>
  <line x1="200" y1="77.0" x2="236" y2="115" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accs-arrow)"/>
  <rect x="20" y="170" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Item or column</text>
  <text x="30" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">an item reaches every column</text>
  <line x1="200" y1="187.0" x2="310.81600000000003" y2="197" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accs-arrow)"/>
  <rect x="20" y="260" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="275" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Values or attribute</text>
  <text x="30" y="288" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">#USER.company# per user</text>
  <line x1="200" y1="277.0" x2="250" y2="273" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accs-arrow)"/>
  <rect x="1000" y="60" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="75" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Tags</text>
  <text x="1010" y="88" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">absent mode · connector</text>
  <line x1="1000" y1="77.0" x2="964" y2="115" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accs-arrow)"/>
  <rect x="1000" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Item absent</text>
  <text x="1010" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">unrestricted, or nothing</text>
  <line x1="1000" y1="347.0" x2="541.04" y2="360" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accs-arrow)"/>
</svg>

### A rule

| Field | Choice |
|---|---|
| **Dictionary item** or **Column name** | What to restrict. A dictionary item (`CO — Company`) reaches every column that carries it, in every query; a column name restricts that column only. |
| **Connector** | *Any connector*, or one connector — the rule then says nothing about the others. |
| **Fixed values** or **From the user's attribute** | The allowed values, picked from the item's list when it has one; or a user attribute (`company`), so that one role serves every company — each user carries their own value (see [Users](./users.md#attributes)). |
| **Exclude these values instead** | Turns the list into exclusions: `SY not in 00`. Empty values stay visible. |
| **A query without this item** | *is unrestricted*: a query that has no such column is not limited by this rule. *returns nothing*: such a query returns no row for this role (tag **deny if absent**). |

Each rule appears as one line: `Company (CO) in 00001, 00050`, `SY not in 00`, `Company (CO) = user.company`. Clicking a line loads it in the form; the bin removes it. Rules are saved with the role.

### How rules combine

- Within a role, rules add up: *company in 00001* **and** *SY not in 00*.
- Across a user's roles, the most open role wins: a user holding *subsidiary* and *group* sees what *group* sees.
- A role without rules removes every restriction for its holders.
- Superusers are never restricted.

### Where it applies

- **Reads**: every query of a SQL connector is filtered on the server, whatever calls it — screens, exports, dashboards, reports, the assistant.
- **Writes**: creating, changing or deleting a row outside the scope is refused (*403*).
- Not filtered: API connectors and Nomaflow jobs, which run without a user.

### Finding the column of an item

A query column carries a dictionary item when the screen says so, when it has the item's name, or — on a connector with a **Dd Prefix** (JD Edwards: `2`) — when its name without the table prefix is the item: `ABCO`, `MCCO` and `SDCO` all carry `CO`. A join of two tables restricts both columns. On a pool that trims fixed-length text (JD Edwards), values are compared trimmed.

### When a change takes effect

The scope is computed at sign-in and travels with the session. A change of role or of user attribute applies when the session is renewed — within the hour, or at once after signing out and in. The **Profile** window shows a user their attributes and their data scope in words.

### Without the editor

The same rules can be set with `liberty-admin set-scope` and `set-attributes` ([CLI](../../../references/cli.md#liberty-admin)), or in `auth.toml`:

```toml title="auth.toml"
[roles.subsidiary]
permissions = ["menu:sales:*", "sql:sales:*"]
scope = [
  { dd = "CO", source = "#USER.company#", mode = "deny" },
  { dd = "SY", values = ["00"], exclude = true },
]
```

---

## How permissions are checked \{#resolution\}

Every permission is a colon-separated string — `menu:sales:orders`, `sql:sales:orders_get`, `dashboard:sales_overview`, `ai:chat` — and the editor writes them for you. A menu choice is stored as `menu:<app>:<id>` (read) and `edit:<app>:<id>` (read and change), on the folder or entry ticked; `menu:<app>:*` and `edit:<app>:*` are the whole application. For a request, Liberty Next takes all the permissions of all the user's roles, then:

1. a superuser is always allowed;
2. a matching **deny** refuses — a deny in one role wins over an allow in another;
3. a matching **allow** grants;
4. otherwise, a menu choice grants it when the permission is one the screens or pages under an allowed folder or entry need — at the level chosen on the nearest node that has a choice; a choice on the whole application counts only when no node on the way has one;
5. otherwise, refused.

`*` matches one segment, or everything when it ends the string (`sql:sales:*`). `liberty:develop` is the exception: it is held by name only, never through `*` — see [Developers](./developers.md).

---

## Common pitfalls \{#pitfalls\}

| Situation | Explanation |
|---|---|
| A user still sees a menu after its role changed | The session carries the rights: sign out and in, or wait for the renewal (within the hour). |
| A deny meant for one role blocks another | Denies apply across all the user's roles. Prefer *No access* plus allows for narrow roles. |
| A user opens a screen but cannot save in it | The screen's entry or folder is in **Read**: set it, or its folder, to **Read and change**. |
| A screen reached by a row click is read-only | A row click gives the next screen in read only. Set that screen's own entry to **Read and change**. |
| A job entry is missing from a user's menu | The entry is in **Read**: running a job needs **Read and change** on the entry or its folder, or a **Job** rule under **Other access**. |
| A page of an application opens but one of its actions is refused | The page's entry is in **Read**, which gives only the functions marked as reading: set the entry, or its folder, to **Read and change**. |
| Not sure what a person can use | [Check a user](./check-a-user.md) shows their menu entry by entry, what is missing and which role gives what. |
| A query of the role returns nothing | A rule in *returns nothing* mode, and the query has no column carrying the item. Use *is unrestricted* or add the column. |
| A user with an attribute rule sees nothing | The user has no value for the attribute — see [Users](./users.md#attributes). |
| **Delete** refuses a role | Someone holds it: the refusal names them. Take the role from them in **Users** first. |
